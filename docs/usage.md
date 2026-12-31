# Uso de Greenter

Más opciones que tenemos al utilizar **Greenter**.

## Generar XML firmado

El ejemplo básico nos mostró como realizar todo el proceso de facturacion con un solo método `send()`, pero si necesitamos generar solo el XML firmado, lo cual seria útil para **Boletas de Venta** que se informan en un resumen diario, usamos `sign()`.

```php
<?php

use Greenter\Model\Sale\Invoice;

$sunat = require __DIR__.'/config.php';

$boleta = (new Invoice())
    ->setTipoOperacion('0101')
    ->setTipoDoc('03') // Código para Boletas, ver Catalog. 01
    ->setSerie('B001')
    ->setCorrelativo('1')
    ->setFechaEmision(new DateTime())
    // ...
    ;

$signed = $sunat->sign($boleta);

file_put_contents($signed->name.'.xml', $signed->xml); // 20000000001-03-B001-1.xml
echo $signed->hash; // Valor resumen, para la representación impresa
```

## Enviar XML generado
Si necesitas enviar un XML previamente firmado, pasa su contenido a `send()`.

```php
<?php

require __DIR__.'/vendor/autoload.php';

$sunat = require __DIR__.'/config.php';

$xmlSigned = file_get_contents('20000000001-01-F001-1.xml');

$result = $sunat->send($xmlSigned);
```

## XML sin firmar
Para enviar el comprobante a un PSE que firma por su cuenta.

```php
<?php

use Greenter\Cpe\XmlGenerator;

$xml = (new XmlGenerator())->build($invoice);
```

## Reintentar un envío
Si no se obtuvo la respuesta de SUNAT, `$result->error->retryable` es `true`. El comprobante pudo haberse recibido, por eso debes
reenviar el mismo XML y no generar uno nuevo.

```php
<?php

if ($result->error?->retryable) {
    $result = $sunat->send($result->xml);
}
```

En producción, para facturas y sus notas, puedes consultar antes si SUNAT ya lo registró, ver
[recuperar el CDR](packages/cpe.md#recuperar-el-cdr).

## Notas de crédito y débito
El documento que se modifica se indica en `docAfectado`.

```php
<?php

use Greenter\Model\Sale\Document;
use Greenter\Model\Sale\Note;

$note = (new Note())
    ->setTipoDoc('07') // Nota de Crédito
    ->setSerie('FF01')
    ->setCorrelativo('1')
    ->setFechaEmision(new DateTime())
    ->setDocAfectado((new Document())
        ->setTipo('01') // Factura
        ->setNumero('F001-1'))
    ->setCodMotivo('01') // Catalog. 09
    ->setMotivo('ANULACION DE LA OPERACION')
    // ... moneda, emisor, cliente e items, igual que en una factura
    ;
```

## Resumen diario
Para comunicar las boletas de ventas emitidas o anuladas, así como las notas de crédito/débito releacionadas, necesita hacerlo mediante un _resumen diario_. A diferencia del envío de una factura, donde la respuesta es inmediata, en este documento debemos hacer un consulta adicional para conocer su estado utilizando el numero de _ticket_.

```php
<?php

use Greenter\Cpe\TicketWaiter;
use Greenter\Model\Client\Client;
use Greenter\Model\Company\Company;
use Greenter\Model\Company\Address;
use Greenter\Model\Sale\Document;
use Greenter\Model\Summary\Summary;
use Greenter\Model\Summary\SummaryDetail;

$company = new Company();
$company->setRuc('20000000001')
    ->setRazonSocial('EMPRESA SAC')
    ->setNombreComercial('EMPRESA')
    ->setDomicilio((new Address())
        ->setUbigeo('150101')
        ->setDepartamento('LIMA')
        ->setProvincia('LIMA')
        ->setDistrito('LIMA')
        ->setUrbanizacion('Albar')
        ->setDireccion('AV ROSALES'));

$detail = new SummaryDetail();
$detail->setTipoDoc('07') // Nota de Credito
    ->setNumero('B001-4')
    ->setDocAfectado((new Document()) // Documento relacionado (Boleta)
        ->setTipo('03')
        ->setNumero('B001-1'))
    ->setOperacion('1') // Emisión
    ->setCliente((new Client())
        ->setTipoDoc('1') // Tipo documento identidad: DNI
        ->setNumDoc('00000000')) // Nro de documento identidad
    ->setTotal(200)
    ->setTotalGravadas(40)
    ->setTotalExoneradas(50)
    ->setTotalInafectas(100)
    ->setIgv(7.2)
    ->setIsc(2.8);

$detail2 = new SummaryDetail();
$detail2->setTipoDoc('03') // Boleta
    ->setNumero('B001-2')
    ->setOperacion('3') // Anulación
    ->setCliente((new Client())
        ->setTipoDoc('1')
        ->setNumDoc('00000000'))
    ->setTotal(119)
    ->setTotalGravadas(20)
    ->setTotalInafectas(24.4)
    ->setTotalExoneradas(50)
    ->setOtrosCargos(21)
    ->setIgv(3.6);

$resumen = new Summary();
$resumen->setFechaDocumentos(new \DateTime('2020-08-01')) // Fecha de emisión de las boletas.
    ->setFechaEmision(new \DateTime('2020-08-02')) // Fecha de envío del resumen diario.
    ->setCorrelativo('001') // Correlativo, necesario para diferenciar de otros Resumen diario del mismo día.
    ->setEmisor($company)
    ->setItems([$detail, $detail2]);

$result = $sunat->send($resumen);
// Guardar XML
file_put_contents($resumen->getName().'.xml', $result->xml);

if (!$result->isPending()) {
    // SUNAT no recibió el documento.
    echo $result->error->code.': '.$result->error->message;
    exit();
}

// Guardar el ticket, servirá para consultar el estado del documento.
$ticket = (string)$result->ticket; // fe:1700000000001

// Consulta cada 3 segundos hasta obtener el resultado, o hasta un minuto.
$result = (new TicketWaiter($sunat))->wait($ticket);

if ($result->isAccepted()) {
    echo $result->cdr->getDescription();
    // Guardar CDR
    file_put_contents('R-'.$resumen->getName().'.zip', $result->cdrZip);
} elseif ($result->isPending()) {
    echo 'En proceso, consultar el ticket más tarde.';
} else {
    echo $result->error->code.': '.$result->error->message;
}
```

!!! tip "Consultar desde otro proceso"

    `TicketWaiter` detiene el proceso mientras espera, no lo uses en una petición web. En su lugar guarda el ticket y consúltalo
    después con `$sunat->status($ticket)`.

### Operaciones gratuitas
Se informan por tipo de operación en `gratuitas`. SUNAT desactiva el código consolidado `05` a partir del 01-01-2027.

```php
<?php

use Greenter\Model\Summary\SummaryGratuitas;

$detail->setGratuitas((new SummaryGratuitas())
    ->setGravadas(100)
    ->setIgv(18));
```

## Comunicacion de Baja
Para comunicar a SUNAT las anulaciones de facturas y sus notas de crédito/débito releacionadas, necesita hacerlo mediante el documento de _comunicación de baja_.   

El envío a los servicios de SUNAT se maneja de la misma forma que el _resumen diario_.

```php
<?php

use Greenter\Model\Voided\Voided;
use Greenter\Model\Voided\VoidedDetail;

$detail1 = new VoidedDetail();
$detail1->setTipoDoc('01') // Factura
    ->setSerie('F001')
    ->setCorrelativo('1')
    ->setMotivo('ERROR EN CÁLCULOS'); // Motivo por el cual se da de baja.

$detail2 = new VoidedDetail();
$detail2->setTipoDoc('07') // Nota de Crédito
    ->setSerie('FC01')
    ->setCorrelativo('2')
    ->setMotivo('ERROR DE RUC');

$cDeBaja = new Voided();
$cDeBaja->setCorrelativo('00001') // Correlativo, necesario para diferenciar c. de baja de en un mismo día.
    ->setFechaDocumentos(new \DateTime('2020-08-01')) // Fecha de emisión de los comprobantes a dar de baja
    ->setFechaEmision(new \DateTime('2020-08-02')) // Fecha de envio de la C. de baja
    ->setEmisor($company)
    ->setItems([$detail1, $detail2]);

$result = $sunat->send($cDeBaja);
// Guardar XML
file_put_contents($cDeBaja->getName().'.xml', $result->xml);

if (!$result->isPending()) {
    // SUNAT no recibió el documento.
    echo $result->error->code.': '.$result->error->message;
    exit();
}

// Guardar el ticket, servirá para consultar el estado del documento.
$ticket = (string)$result->ticket; // fe:1700000000001

$result = $sunat->status($ticket); // o TicketWaiter, como en el resumen diario

if ($result->isAccepted()) {
    echo $result->cdr->getDescription();
    // Guardar CDR
    file_put_contents('R-'.$cDeBaja->getName().'.zip', $result->cdrZip);
}
```

!!! warning "Anulación de Boletas"
    Para anular boletas y NCR, NDB relacionadas, se utiliza el resumen diario indicando 
    el campo `operacion=3`

## Probar tu aplicación
`FakeSunat` simula las respuestas de SUNAT, sin conexión ni certificado, ver [greenter/cpe](packages/cpe.md#probar-tu-aplicacion).
