# Greenter Lite

Incluye `See` y `Api`, las clases para enviar comprobantes de las versiones anteriores. Siguen disponibles en la versión 6.0.

!!! tip "Proyectos nuevos"

    Usa [greenter/cpe](cpe.md), que reemplaza a `See` y `Api` con una sola clase.

## Instalar
```sh
composer require greenter/lite:^6.0
```

!!! warning "Versión beta"

    Mientras la 6.0 esté en beta, permite su instalación en tu proyecto, ver [cómo instalarla](../starter.md#instalacion).
    Si no, Composer no encontrará esta versión.

## Configuración

```php title="config.php"
<?php
use Greenter\See;
use Greenter\Ws\Services\SunatEndpoints;

$see = new See();
$see->setCertificate(file_get_contents(__DIR__.'/certificate.pem'));
$see->setService(SunatEndpoints::FE_BETA);
$see->setClaveSOL('20000000001', 'MODDATOS', 'moddatos');
$see->setCachePath(__DIR__.'/cache'); // Opcional, recomendado en producción

return $see;
```

En producción usa `SunatEndpoints::FE_PRODUCCION`, o `SunatEndpoints::RETENCION_PRODUCCION` para retenciones y percepciones.

??? info "Certificado .PFX - PKCS#12"

    ```php
    <?php
    use Greenter\XMLSecLibs\Certificate\X509Certificate;
    use Greenter\XMLSecLibs\Certificate\X509ContentType;

    $certificate = new X509Certificate(file_get_contents('mycert.pfx'), 'YOUR-PASSWORD');

    $see->setCertificate($certificate->export(X509ContentType::PEM));
    ```

## Enviar una factura

`send()` genera el XML, lo firma, lo envía y procesa la respuesta (CDR).

```php
<?php

$result = $see->send($invoice);

// Guardar el XML firmado
file_put_contents($invoice->getName().'.xml', $see->getLastXml());

if (!$result->isSuccess()) {
    // SUNAT no procesó el comprobante, o no hubo conexión
    echo $result->getError()->getCode().': '.$result->getError()->getMessage();
    exit();
}

// Guardar el CDR
file_put_contents('R-'.$invoice->getName().'.zip', $result->getCdrZip());

$cdr = $result->getCdrResponse();
$code = (int)$cdr->getCode();

if ($code === 0) {
    echo 'ESTADO: ACEPTADA'.PHP_EOL;
    // Observaciones por corregir en las siguientes emisiones
    print_r($cdr->getNotes());
} elseif ($code >= 2000 && $code <= 3999) {
    echo 'ESTADO: RECHAZADA'.PHP_EOL;
}

echo $cdr->getDescription().PHP_EOL;
```

Los errores técnicos o de uso (un XML inválido, una fecha obligatoria que falta) lanzan excepciones que implementan
`Greenter\Exception\GreenterException`.

## Otras operaciones

```php
<?php

// Generar el XML firmado, sin enviarlo
$xml = $see->getXmlSigned($invoice);

// Enviar un XML firmado previamente
$result = $see->sendXmlFile($xml);

// Generar el XML sin firmar, para un PSE que firma por su cuenta
$xml = $see->getProcessor()->build($invoice);
```

## Resumen diario y comunicación de baja

La respuesta es un ticket, que se consulta después.

```php
<?php

$result = $see->send($resumen);

if (!$result->isSuccess()) {
    var_dump($result->getError());
    exit();
}

$ticket = $result->getTicket();
$status = $see->getStatus($ticket);

if ($status->isSuccess()) {
    echo $status->getCdrResponse()->getDescription();
    file_put_contents('R-'.$resumen->getName().'.zip', $status->getCdrZip());
}
```

## Guías de remisión

Se envían por un API REST, con credenciales que se generan en el portal de SUNAT.

```php
<?php

$api = new \Greenter\Api();
$api->setCertificate(file_get_contents(__DIR__.'/valid-cer.pem'));
$api->setClaveSOL('20000000001', 'NOMBLOI', 'psdlbmrt');
$api->setApiCredentials('client_id', 'client_secret');

$result = $api->send($despatch);

if (!$result->isSuccess()) {
    // '0102': credenciales inválidas. Desde la versión 6.0 ya no se lanza ApiException
    echo $result->getError()->getCode().': '.$result->getError()->getMessage();
    exit();
}

$status = $api->getStatus($result->getTicket());
```

Para reutilizar el token de acceso entre peticiones, implementa `Greenter\Services\Api\TokenStoreInterface`:

```php
<?php

$api = new \Greenter\Api(tokenStore: new MiTokenStore());
```

## Otro firmador

`See` y `Api` aceptan cualquier `Greenter\Processor\XmlSignerInterface`, por ejemplo para firmar con un HSM o un servicio externo:

```php
<?php

use Greenter\See;

$see = new See(null, new MiFirmador()); // implementa XmlSignerInterface
```

Con un firmador propio no se usa `setCertificate()`: lanza `SignerNotConfigurableException`.
