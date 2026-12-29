# Empezando con Greenter

En este primero ejemplo, veremos el flujo básico del proceso de facturación electrónica, desde la elaboración del comprobante electrónico (archivo XML), la inclusión de la firma digital, y posterior envió a SUNAT, además de la lectura del CDR[^1].

!!! info "Greenter 6.0 (beta)"

    Esta documentación es para la versión 6.0, que está en beta. Para producción usa la versión estable,
    [Greenter 5.5](https://github.com/thegreenter/greenter/tree/5.x). Si ya usas Greenter 5, lee cómo [migrar a 6.0](migrate6.md).

## Instalación
La forma mas fácil de instalar greenter es utilizando [composer](https://getcomposer.org/). En una carpeta vacía:

```bash
composer init --no-interaction --stability=beta
```
```bash
composer config prefer-stable true
```
```bash
composer require greenter/cpe:^6.0 greenter/totals:^6.0
```

- [`greenter/cpe`](packages/cpe.md) genera, firma, envía y consulta los comprobantes.
- [`greenter/totals`](packages/totals.md) calcula los importes e impuestos. Es opcional.

??? info "Instalar en un proyecto existente"

    Permite las versiones beta en tu proyecto. Con `prefer-stable`, las demás dependencias siguen en su versión estable.

    ```bash
    composer config minimum-stability beta
    ```
    ```bash
    composer config prefer-stable true
    ```

## Requerimientos

=== "Técnico"

    - PHP `8.1` o superior
    - Certificado en formato PEM
    - Credenciales Clave SOL

    Se necesita tener las siguientes extensiones habilitadas en `php.ini`.

    ```ini
    extension=soap
    extension=openssl
    ```

    También se usan `dom` y `zlib`, y `curl` para enviar guías de remisión.

=== "Bases"
    Para conocer más detalles sobre el proceso de Facturación Electrónica, puede consultar.

    - [FE Primer](https://fe-primer.greenter.dev/) - Guía de inicio hecho por Greenter
    - [cpe.sunat.gob.pe](https://cpe.sunat.gob.pe/) - Página oficial de SUNAT

## Configuración
Para firmar nuestro comprobante electrónico utilizaremos este [certificado de prueba](https://raw.githubusercontent.com/thegreenter/xmldsig/master/tests/certificate.pem) (guárdalo como `certificate.pem`), y para conectarnos a los servicios `BETA` de SUNAT, usaremos las credenciales **Clave SOL** por defecto.

- RUC: `20000000001`
- Usuario: `MODDATOS`
- Contraseña: `moddatos`
    
Crearemos el archivo `config.php` donde configuraremos el certificado digital y las credenciales (Clave SOL) a utilizar:
```php title="config.php"
<?php
use Greenter\Cpe\{Certificate, ClaveSol, Sunat};

return Sunat::beta(
    Certificate::fromPem(file_get_contents(__DIR__.'/certificate.pem')),
    new ClaveSol('20000000001', 'MODDATOS', 'moddatos'),
);
```

No es necesario indicar la ruta del servicio: `Sunat` la elige según el comprobante.

??? info "Certificado .PFX - PKCS#12"

    Si cuentas con un certificado `.p12` ó `.pfx`, puedes cargarlo con el siguiente código:

    ```php
    <?php
    use Greenter\Cpe\Certificate;

    $certificate = Certificate::fromPfx(file_get_contents('mycert.pfx'), 'YOUR-PASSWORD');
    ```

    OpenSSL 3 no abre los que usan un cifrado antiguo; el error indica cómo convertirlos a PEM.

??? info "Usar See (greenter/lite)"

    La clase `See` de las versiones anteriores sigue disponible en [greenter/lite](packages/lite.md).

## Definición del comprobante

Para el ejemplo, el comprobante a utilizar será una factura gravada, con la siguiente definición.

```text
La empresa GREEN SAC, identificada con RUC 20123456789; desea emitir 
su primera factura electrónica N° F001-1 con la siguiente información:
```


| Global                 |              |
|------------------------|-------------:|
| Numero                 | F001-1       |
| Fecha de Emisión       | Fecha actual |
| Hora de Emisión        | Hora actual  |
| Forma de Pago          | Contado      |
| Moneda                 | Sol (PEN)    |
| RUC de Emisor          | 20123456789  |
| RUC de Receptor        | 20000000001  |
| Operaciones Gravadas   | S/ 100.00    |
| Valor Venta            | S/ 100.00    |
| IGV                    | S/ 18.00     |
| Total Impuestos        | S/ 18.00     |
| Importe Total          | S/ 118.00    |


| Detalle                |                    |
|------------------------|-------------------:|
| Codigo                 | P001               |
| Descripcíon            | Tijeras            |
| Unidad de Medida       | Unidad (NIU)       |
| Cantidad               | 2                  |
| Valor unitario         | S/ 50.00           |
| Valor venta            | S/ 100.00          |
| Tipo de afectación IGV | Gravado (10)       |
| IGV                    | S/ 18.00           |
| Total Impuestos        | S/ 18.00           |
| Precio unitario        | S/ 59.00           |

## Factura Electrónica

Crearemos nuestra primera factura electrónica siguiendo el estándar UBL 2.1, en un nuevo archivo `factura.php` agregaremos el siguiente código:
```php title="factura.php"
<?php

use Greenter\Cpe\Status;
use Greenter\Model\Client\Client;
use Greenter\Model\Company\Address;
use Greenter\Model\Company\Company;
use Greenter\Model\Sale\FormaPagos\FormaPagoContado;
use Greenter\Model\Sale\Invoice;
use Greenter\Model\Sale\SaleDetail;
use Greenter\Totals\TotalsCalculator;

require __DIR__.'/vendor/autoload.php';

$sunat = require __DIR__.'/config.php';

// Cliente
$cliente = (new Client())
    ->setTipoDoc('6') // RUC - Catalog. 06
    ->setNumDoc('20000000001')
    ->setRazonSocial('EMPRESA X');

// Emisor
$domicilio = (new Address())
    ->setUbigeo('150101')
    ->setDepartamento('LIMA')
    ->setProvincia('LIMA')
    ->setDistrito('LIMA')
    ->setUrbanizacion('-')
    ->setDireccion('Av. Villa Nueva 221')
    ->setCodLocal('0000'); // Codigo de establecimiento asignado por SUNAT, 0000 por defecto.

$emisor = (new Company())
    ->setRuc('20123456789')
    ->setRazonSocial('GREEN SAC')
    ->setNombreComercial('GREEN')
    ->setDomicilio($domicilio);

// Venta
$item = (new SaleDetail())
    ->setCodigo('P001')
    ->setDescripcion('TIJERAS')
    ->setUnidad('NIU') // Unidad - Catalog. 03
    ->setCantidad(2)
    ->setAfectacionIgv('10') // Gravado Op. Onerosa - Catalog. 07
    ->setPrecioUnitario(59.00); // Incluye IGV

$invoice = (new Invoice())
    ->setTipoOperacion('0101') // Venta - Catalog. 51
    ->setTipoDoc('01') // Factura - Catalog. 01
    ->setSerie('F001')
    ->setCorrelativo('1')
    ->setFechaEmision(new DateTime('now', new DateTimeZone('America/Lima')))
    ->setFormaPago(new FormaPagoContado()) // FormaPago: Contado
    ->setMoneda('PEN') // Sol - Catalog. 02
    ->setEmisor($emisor)
    ->setCliente($cliente)
    ->setItems([$item]);

// Calcula el IGV, los totales y el monto en letras
$invoice = (new TotalsCalculator())->calculate($invoice);
```

??? info "Indicar los importes manualmente"

    `TotalsCalculator` es opcional. Si tu sistema ya calcula los importes, puedes asignarlos al comprobante:

    ```php
    <?php

    use Greenter\Model\Sale\Legend;

    $item = (new SaleDetail())
        ->setCodigo('P001')
        ->setDescripcion('TIJERAS')
        ->setUnidad('NIU')
        ->setCantidad(2)
        ->setValorUnitario(50.00)
        ->setValorVenta(100.00)
        ->setBaseIgv(100.00)
        ->setPorcentajeIgv(18.00) // 18%
        ->setIgv(18.00)
        ->setAfectacionIgv('10')
        ->setTotalImpuestos(18.00) // Suma de impuestos en el detalle
        ->setPrecioUnitario(59.00);

    $legend = (new Legend())
        ->setCodigo('1000') // Monto en letras - Catalog. 52
        ->setValor('SON CIENTO DIECIOCHO CON 00/100 SOLES');

    $invoice->setTotalGravadas(100.00)
        ->setIgv(18.00)
        ->setTotalImpuestos(18.00)
        ->setValorVenta(100.00)
        ->setPrecioVenta(118.00)
        ->setTotal(118.00)
        ->setItems([$item])
        ->setLeyendas([$legend]);
    ```

Los catálogos que se mencionan en los comentarios del código se encuentran en la _Reglas de Validaciones de SUNAT_, puedes obtener la última versión en la [página oficial de SUNAT](https://cpe.sunat.gob.pe/guias-y-manuales).

## Envío a SUNAT

En el mismo archivo `factura.php` agregaremos el código de abajo, el método `send` envuelve varios procesos en si, primero genera el XML, lo firma digitalmente, lo envía al servició de SUNAT y procesa la respuesta (CDR[^1]).

```php
$result = $sunat->send($invoice);

// Guardar siempre el XML firmado: es el comprobante, y sirve para reintentar el envío.
file_put_contents(__DIR__.'/'.$invoice->getName().'.xml', $result->xml);
```

Para saber como actuar según el código de error que SUNAT devuelve, es muy importante revisar las [Reglas de Validación](https://cpe.sunat.gob.pe/node/88#item-1), allí encontraremos todas las validaciones que SUNAT aplica a los diferentes comprobantes electrónicos disponibles, además de lista de catálogos y la lista completa de codigos de error.

## Resultado
Finalmente para saber si nuestro comprobante ha sido aceptado por SUNAT, revisamos el estado del resultado.

```php
switch ($result->status) {
    case Status::Accepted:
        // Guardamos el CDR
        file_put_contents(__DIR__.'/R-'.$invoice->getName().'.zip', $result->cdrZip);
        echo 'ESTADO: ACEPTADA'.PHP_EOL;
        echo $result->cdr->getDescription().PHP_EOL;
        // Corregir estas observaciones en siguientes emisiones.
        foreach ($result->observations as $observacion) {
            echo 'OBSERVACION: '.$observacion.PHP_EOL;
        }
        break;
    case Status::Rejected:
        echo 'ESTADO: RECHAZADA'.PHP_EOL;
        echo $result->error->code.': '.$result->error->message.PHP_EOL;
        break;
    default:
        // No se procesó: sin conexión, credenciales inválidas, etc.
        echo 'ERROR '.$result->error->code.': '.$result->error->message.PHP_EOL;
        echo $result->error->retryable ? 'Puedes reintentar el envío.' : 'Corrige el error antes de reintentar.';
}
```

Las facturas, boletas y notas se responden de inmediato. Otros documentos devuelven un ticket (`Status::Pending`), ver [detalles de uso](usage.md#resumen-diario).

> Más detalles sobre que hacer si una factura fue observada o rechazada, [aquí](faq.md#facturas). 

## Ejecutar
Finalmente ejecutaremos el script desde la linea de comandos.
```bash
php factura.php
```
y si todo sale bien obtendremos como respuesta.  

!!! success "Exito!"

    ESTADO: ACEPTADA     
    La Factura numero F001-1, ha sido aceptada

Estructura final del proyecto de ejemplo:

```text
/
├── vendor/
├── certificate.pem
├── composer.json
├── config.php
├── factura.php
├── 20123456789-01-F001-1.xml
├── R-20123456789-01-F001-1.zip

```

!!! info "Ejemplo con la versión 5"

    El repositorio [@thegreenter/firststeps](https://github.com/thegreenter/firststeps) contiene este ejemplo con Greenter 5.

## ¿Que sigue?
- [Detalles de uso de greenter](usage.md)
- [Paso a producción](production.md)
- [Ejemplos de comprobantes electrónicos](examples/boleta.md)
- [Referencia de greenter/cpe](packages/cpe.md)

## Comentarios

Pueden unirse a 👋 [Greenter Community](https://community.greenter.dev/).

[^1]:
    Comprobante de Recepción (CDR), es un archivo xml que contiene la respuesta de SUNAT, al envío previo de un comprobante electrónico, en ella se indica si un comprobante ha sido aceptado, aceptado con observaciones o rechazado.
