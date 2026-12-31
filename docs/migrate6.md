# Migrar a Greenter 6.0

Esta página resume qué cambiar en un proyecto que usa Greenter 5.x. Hay dos cambios principales:

- **Los modelos** usan [nombres nuevos](#nombres-de-los-campos).
- **`greenter/cpe` es el paquete principal** y reemplaza a `greenter/lite`: la clase `Sunat` hace el trabajo de `See` y `Api`, ver
  [de `See` y `Api` a `Sunat`](#de-see-y-api-a-sunat).

La lista completa de cambios está en
[UPGRADE-6.0.md](https://github.com/thegreenter/greenter/blob/master/UPGRADE-6.0.md).

## Pasos

1. **Requisitos:** PHP `8.1` o superior y `twig/twig` `^3.31.1`.
2. **Quitar los [paquetes eliminados](#paquetes-eliminados)** de `composer.json`.
3. **Reemplazar `greenter/lite` por `greenter/cpe`** en `composer.json`, cambiar la versión de los demás paquetes de Greenter que uses
   y ejecutar `composer update`:

    ```json
    {
        "require": {
            "greenter/cpe": "^6.0",
            "greenter/report": "^6.0"
        }
    }
    ```

4. **Cambiar los nombres** de las [clases](#namespaces) y de los [campos](#nombres-de-los-campos). PHPStan encuentra los que falten:

    ```bash
    vendor/bin/phpstan analyse --level 2 src
    ```

    No revisa las plantillas Twig propias, busca en ellas los nombres antiguos.

5. **Cambiar `See` y `Api` por [`Sunat`](#de-see-y-api-a-sunat)**.
6. **Revisar los [cambios de comportamiento](#cambios-de-comportamiento)**.
7. **Probar en SUNAT beta** un comprobante de cada tipo que emitas.

!!! tip "Migrar por partes"

    `See` y `Api` siguen disponibles en `greenter/lite` `^6.0`. Si tu proyecto es grande, primero actualiza los nombres con
    `greenter/lite` y después cambia a `greenter/cpe`. Ambos paquetes pueden estar instalados a la vez.

## De See y Api a Sunat

`Sunat` elige el servicio según el comprobante, también para retenciones, percepciones y guías de remisión, y devuelve siempre el mismo
tipo de resultado.

_Antes_
```php
use Greenter\See;
use Greenter\Ws\Services\SunatEndpoints;

$see = new See();
$see->setService(SunatEndpoints::FE_BETA);
$see->setCertificate($pem);
$see->setClaveSOL('20000000001', 'MODDATOS', 'moddatos');

$result = $see->send($invoice);
$xml = $see->getFactory()->getLastXml();

if (!$result->isSuccess()) {
    echo $result->getError()->getMessage();
} elseif ($result->getCdrResponse()->isAccepted()) {
    $cdrZip = $result->getCdrZip();
}
```

_Ahora_
```php
use Greenter\Cpe\{Certificate, ClaveSol, Sunat};

$sunat = Sunat::beta( // o Sunat::production(...)
    Certificate::fromPem($pem),
    new ClaveSol('20000000001', 'MODDATOS', 'moddatos'),
);

$result = $sunat->send($invoice);
$xml = $result->xml;

if ($result->isAccepted()) {
    $cdrZip = $result->cdrZip;
} else {
    echo $result->error->message;
}
```

### Equivalencias

| `greenter/lite` | `greenter/cpe` |
|---|---|
| `setService(SunatEndpoints::FE_PRODUCCION)` | `Sunat::production(...)` |
| `setService()` con la url de un OSE | `Sunat::ose(...)` |
| `setCertificate($pem)` | `Certificate::fromPem($pem)` o `Certificate::fromPfx($pfx, $clave)` |
| `setClaveSOL($ruc, $user, $password)` | `new ClaveSol($ruc, $user, $password)` |
| `setCachePath($dir)` | `new XmlGenerator($dir)`, tercer parámetro de `Sunat::beta()` y `Sunat::production()` |
| `Api::setApiCredentials($id, $secret)` | `new GreCredentials($id, $secret)`, parámetro `gre` |
| `getXmlSigned($invoice)` | `sign($invoice)->xml` |
| `sendXmlFile($xml)` | `send($xml)` |
| `getFactory()->getLastXml()` | `$result->xml` |
| `getStatus($ticket)` | `status($ticket)` |
| Firmador propio | Implementar `Greenter\Cpe\Signer` |

### Resultado

| `greenter/lite` | `greenter/cpe` |
|---|---|
| `isSuccess()` y CDR aceptado | `isAccepted()` |
| `isSuccess()` y CDR rechazado, o error con código 2000 a 3999 | `isRejected()` |
| `isSuccess()` con un ticket, o código `98` al consultarlo | `isPending()` |
| Los demás errores | `isFailed()`, con `$result->error->retryable` para saber si se puede reintentar |
| `getCdrResponse()` | `$result->cdr` |
| `getCdrResponse()->getNotes()` | `$result->observations` |
| `getCdrZip()` | `$result->cdrZip` |
| `getError()->getCode()`, `getMessage()` | `$result->error->code`, `$result->error->message` |

!!! warning "isSuccess() no equivale a isAccepted()"

    `isSuccess()` también es `true` si SUNAT rechazó el comprobante en el CDR. `isAccepted()` solo es `true` si fue aceptado.

### Tickets guardados

El ticket de `Sunat` incluye su servicio (`fe:1700000000001`). Para consultar uno que guardaste con la versión 5, agrega el prefijo:

| Prefijo | Comprobante |
|---|---|
| `fe:` | Resumen diario y comunicación de baja |
| `otros:` | Reversión de retenciones y percepciones |
| `gre:` | Guía de remisión |

```php
$result = $sunat->status('fe:'.$ticketAnterior);
```

## Nombres de los campos

Los modelos usan nombres cortos y en español. Cambian la propiedad, su getter, su setter y el atributo en las plantillas Twig, sin alias de
los anteriores. El XML generado no cambia.

_Antes_
```php
$invoice->setUblVersion('2.1')
    ->setTipoMoneda('PEN')
    ->setCompany($company)
    ->setClient($client)
    ->setMtoOperGravadas(100)
    ->setMtoIGV(18)
    ->setMtoImpVenta(118)
    ->setDetails([$detail])
    ->setLegends([(new Legend())->setCode('1000')->setValue('SON CIENTO DIECIOCHO CON 00/100 SOLES')]);
```

_Ahora_
```php
$invoice->setMoneda('PEN')
    ->setEmisor($company)
    ->setCliente($client)
    ->setTotalGravadas(100)
    ->setIgv(18)
    ->setTotal(118)
    ->setItems([$detail])
    ->setLeyendas([(new Legend())->setCodigo('1000')->setValor('SON CIENTO DIECIOCHO CON 00/100 SOLES')]);
```

Los campos de `BaseSale` aplican a `Invoice` y `Note`, y los de `Voided` a `Reversion`.

### Factura, boleta y notas

??? info "Ver nombres"

    | Modelo | Antes | Ahora |
    |---|---|---|
    | `BaseSale` | `company` | `emisor` |
    | `BaseSale` | `client` | `cliente` |
    | `BaseSale` | `tipoMoneda` | `moneda` |
    | `BaseSale` | `sumOtrosCargos` | `otrosCargos` |
    | `BaseSale` | `mtoOperGravadas` | `totalGravadas` |
    | `BaseSale` | `mtoOperInafectas` | `totalInafectas` |
    | `BaseSale` | `mtoOperExoneradas` | `totalExoneradas` |
    | `BaseSale` | `mtoOperExportacion` | `totalExportacion` |
    | `BaseSale` | `mtoOperGratuitas` | `totalGratuitas` |
    | `BaseSale` | `mtoIGVGratuitas` | `igvGratuitas` |
    | `BaseSale` | `mtoIGV` | `igv` |
    | `BaseSale` | `mtoBaseIvap` | `baseIvap` |
    | `BaseSale` | `mtoIvap` | `ivap` |
    | `BaseSale` | `mtoBaseIsc` | `baseIsc` |
    | `BaseSale` | `mtoISC` | `isc` |
    | `BaseSale` | `mtoBaseOth` | `baseOtros` |
    | `BaseSale` | `mtoOtrosTributos` | `otrosTributos` |
    | `BaseSale` | `mtoImpVenta` | `total` |
    | `BaseSale` | `details` | `items` |
    | `BaseSale` | `legends` | `leyendas` |
    | `BaseSale` | `relDocs` | `docsRelacionados` |
    | `BaseSale` | `compra` | `ordenCompra` |
    | `Invoice` | `fecVencimiento` | `fechaVencimiento` |
    | `Invoice` | `sumOtrosDescuentos` | `otrosDescuentos` |
    | `Invoice` | `perception` | `percepcion` |
    | `Invoice` | `seller` | `vendedor` |
    | `Invoice` | `subTotal` | `precioVenta` |
    | `Note` | `desMotivo` | `motivo` |
    | `Note` | `perception` | `percepcion` |
    | `Note` | `subTotal` | `precioVenta` |
    | `SaleDetail` | `codProducto` | `codigo` |
    | `SaleDetail` | `codProdSunat` | `codSunat` |
    | `SaleDetail` | `codProdGS1` | `gtin` |
    | `SaleDetail` | `mtoValorUnitario` | `valorUnitario` |
    | `SaleDetail` | `mtoPrecioUnitario` | `precioUnitario` |
    | `SaleDetail` | `mtoValorVenta` | `valorVenta` |
    | `SaleDetail` | `mtoValorGratuito` | `valorGratuito` |
    | `SaleDetail` | `mtoBaseIgv` | `baseIgv` |
    | `SaleDetail` | `mtoBaseIsc` | `baseIsc` |
    | `SaleDetail` | `mtoBaseOth` | `baseOtros` |
    | `SaleDetail` | `tipAfeIgv` | `afectacionIgv` |
    | `SaleDetail` | `tipSisIsc` | `sistemaIsc` |
    | `SaleDetail` | `porcentajeOth` | `porcentajeOtros` |
    | `SaleDetail` | `otroTributo` | `otrosTributos` |
    | `Charge` | `codTipo` | `codigo` |
    | `Charge` | `montoBase` | `base` |
    | `Legend` | `code` | `codigo` |
    | `Legend` | `value` | `valor` |
    | `DetailAttribute` | `code` | `codigo` |
    | `DetailAttribute` | `name` | `nombre` |
    | `DetailAttribute` | `value` | `valor` |
    | `DetailAttribute` | `fecInicio` | `fechaInicio` |
    | `DetailAttribute` | `fecFin` | `fechaFin` |
    | `Prepayment` | `tipoDocRel` | `tipo` |
    | `Prepayment` | `nroDocRel` | `numero` |
    | `Detraction` | `percent` | `porcentaje` |
    | `Detraction` | `mount` | `monto` |
    | `Detraction` | `ctaBanco` | `cuenta` |
    | `Detraction` | `codMedioPago` | `medioPago` |
    | `Detraction` | `codBienDetraccion` | `codBien` |
    | `SalePerception` | `codReg` | `regimen` |
    | `SalePerception` | `porcentaje` | `tasa` |
    | `SalePerception` | `mtoBase` | `base` |
    | `SalePerception` | `mto` | `monto` |
    | `SalePerception` | `mtoTotal` | `total` |
    | `Document` | `tipoDoc` | `tipo` |
    | `Document` | `nroDoc` | `numero` |

### Emisor, cliente y dirección

??? info "Ver nombres"

    | Modelo | Antes | Ahora |
    |---|---|---|
    | `Client` | `rznSocial` | `razonSocial` |
    | `Client` | `telephone` | `telefono` |
    | `Client` | `address` | `domicilio` |
    | `Company` | `telephone` | `telefono` |
    | `Company` | `address` | `domicilio` |
    | `Address` | `ubigueo` | `ubigeo` |
    | `Address` | `codigoPais` | `pais` |

### Resumen diario y comunicación de baja

??? info "Ver nombres"

    | Modelo | Antes | Ahora |
    |---|---|---|
    | `Summary` | `fecGeneracion` | `fechaDocumentos` |
    | `Summary` | `fecResumen` | `fechaEmision` |
    | `Summary` | `company` | `emisor` |
    | `Summary` | `details` | `items` |
    | `SummaryDetail` | `serieNro` | `numero` |
    | `SummaryDetail` | `docReferencia` | `docAfectado` |
    | `SummaryDetail` | `estado` | `operacion` |
    | `SummaryDetail` | `mtoOperGravadas` | `totalGravadas` |
    | `SummaryDetail` | `mtoOperInafectas` | `totalInafectas` |
    | `SummaryDetail` | `mtoOperExoneradas` | `totalExoneradas` |
    | `SummaryDetail` | `mtoOperExportacion` | `totalExportacion` |
    | `SummaryDetail` | `mtoOperGratuitas` | (eliminado, usar `gratuitas`) |
    | `SummaryDetail` | `mtoOtrosCargos` | `otrosCargos` |
    | `SummaryDetail` | `mtoIGV` | `igv` |
    | `SummaryDetail` | `mtoIvap` | `ivap` |
    | `SummaryDetail` | `mtoISC` | `isc` |
    | `SummaryDetail` | `mtoOtrosTributos` | `otrosTributos` |
    | `SummaryDetail` | `mtoIcbper` | `icbper` |
    | `SummaryGratuitas` | `mtoGravadas` | `gravadas` |
    | `SummaryGratuitas` | `mtoExoneradas` | `exoneradas` |
    | `SummaryGratuitas` | `mtoInafectas` | `inafectas` |
    | `SummaryGratuitas` | `mtoExportacion` | `exportacion` |
    | `SummaryGratuitas` | `mtoIgv` | `igv` |
    | `SummaryPerception` | `codReg` | `regimen` |
    | `SummaryPerception` | `mtoBase` | `base` |
    | `SummaryPerception` | `mto` | `monto` |
    | `SummaryPerception` | `mtoTotal` | `total` |
    | `Voided` | `fecGeneracion` | `fechaDocumentos` |
    | `Voided` | `fecComunicacion` | `fechaEmision` |
    | `Voided` | `company` | `emisor` |
    | `Voided` | `details` | `items` |
    | `VoidedDetail` | `desMotivoBaja` | `motivo` |

### Retención y percepción

??? info "Ver nombres"

    | Modelo | Antes | Ahora |
    |---|---|---|
    | `Retention` | `company` | `emisor` |
    | `Retention` | `impRetenido` | `totalRetenido` |
    | `Retention` | `impPagado` | `totalPagado` |
    | `Retention` | `details` | `items` |
    | `RetentionDetail` | `numDoc` | `numero` |
    | `RetentionDetail` | `impTotal` | `total` |
    | `RetentionDetail` | `impRetenido` | `retenido` |
    | `RetentionDetail` | `impPagar` | `netoPagar` |
    | `Perception` | `company` | `emisor` |
    | `Perception` | `proveedor` | `cliente` |
    | `Perception` | `impPercibido` | `totalPercibido` |
    | `Perception` | `impCobrado` | `totalCobrado` |
    | `Perception` | `details` | `items` |
    | `PerceptionDetail` | `numDoc` | `numero` |
    | `PerceptionDetail` | `impTotal` | `total` |
    | `PerceptionDetail` | `impPercibido` | `percibido` |
    | `PerceptionDetail` | `impCobrar` | `netoCobrar` |
    | `ExchangeRate` | `monedaRef` | `monedaOrigen` |
    | `ExchangeRate` | `monedaObj` | `monedaDestino` |
    | `Payment` | `importe` | `monto` |

### Guía de remisión

??? info "Ver nombres"

    | Modelo | Antes | Ahora |
    |---|---|---|
    | `Despatch` | `company` | `emisor` |
    | `Despatch` | `tercero` | `proveedor` |
    | `Despatch` | `addDocs` | `docsRelacionados` |
    | `Despatch` | `details` | `items` |
    | `Shipment` | `codTraslado` | `codMotivo` |
    | `Shipment` | `desTraslado` | `motivo` |
    | `Shipment` | `modTraslado` | `modalidad` |
    | `Shipment` | `fecTraslado` | `fechaTraslado` |
    | `Shipment` | `fecEntregaBienes` | `fechaEntrega` |
    | `Shipment` | `undPesoTotal` | `unidadPeso` |
    | `Shipment` | `numBultos` | `bultos` |
    | `Shipment` | `choferes` | `conductores` |
    | `Shipment` | `autorizacion` | `autorizacionRemitente` |
    | `Transportist` | `rznSocial` | `razonSocial` |
    | `Transportist` | `nroMtc` | `registroMtc` |
    | `Vehicle` | `nroCirculacion` | `tarjetaCirculacion` |
    | `Autorizacion` | `codEmisor` | `entidad` |
    | `Driver` | `nroDoc` | `numDoc` |
    | `Location` | `ubigueo` | `ubigeo` |
    | `AdditionalDoc` | `nro` | `numero` |
    | `AdditionalDoc` | `emisor` | `rucEmisor` |
    | `DespatchDetail` | `codProdSunat` | `codSunat` |
    | `DespatchDetail` | `codProdGS1` | `gtin` |

### Campos que pasan a un objeto

| Modelo | Antes | Ahora |
|---|---|---|
| `Note` | `tipDocAfectado`, `numDocfectado` | `docAfectado` (`Document`: `tipo`, `numero`) |
| `SummaryDetail` | `clienteTipo`, `clienteNro`, `clienteNombre` | `cliente` (`Client`: `tipoDoc`, `numDoc`, `razonSocial`) |
| `Vehicle` | `codEmisor`, `nroAutorizacion` | `autorizacion` (`Autorizacion`: `entidad`, `numero`) |

```php
$note->setDocAfectado((new Document())->setTipo('01')->setNumero('F001-111'));
```

### Campos eliminados

Solo los usaban los formatos que SUNAT ya no acepta (UBL 2.0 y la guía anterior a 2022).

| Modelo | Campo eliminado | Usar |
|---|---|---|
| `BaseSale` (factura, boleta y notas) | `ublVersion` | (siempre UBL 2.1, quitar `setUblVersion()`) |
| `Invoice` | `sumDsctoGlobal`, `mtoDescuentos` | `otrosDescuentos`, `descuentos` (`Charge`) |
| `Invoice` | `mtoCargos` | `otrosCargos`, `cargos` (`Charge`) |
| `Invoice` | `guiaEmbebida` (y la clase `EmbededDespatch`) | `guias` (guía de remisión relacionada) |
| `SaleDetail` | `descuento` | `descuentos` (`Charge`) |
| `Detraction` | `valueRef` | - |
| `Despatch` | `version` | (siempre formato 2022, quitar `setVersion()`) |
| `Despatch` | `docBaja`, `relDoc` | `docsRelacionados` (`AdditionalDoc`) |
| `Shipment` | `numContenedor` | `contenedores` (`Contenedor`) |
| `Shipment` | `codPuerto` | `puerto` (`Puerto`) |
| `Shipment` | `indTransbordo` | `indicadores` |
| `Transportist` | `placa` | `Shipment::vehiculo` (`Vehicle`) |
| `Transportist` | `choferTipoDoc`, `choferDoc` | `Shipment::conductores` (`Driver`) |

## Namespaces

Los modelos (`Greenter\Model\*`) no cambian de namespace, salvo dos clases renombradas:
`Despatch\Direction` pasa a `Despatch\Location` y `Retention\Exchange` a `Retention\ExchangeRate`.

| Paquete | Antes | Ahora |
|---|---|---|
| `greenter/core` | `Greenter\Validator\ErrorCodeProviderInterface` | `Greenter\Core\Validator\ErrorCodeProviderInterface` |
| `greenter/core` | `Greenter\Report\ReportInterface` | `Greenter\Core\Report\ReportInterface` |
| `greenter/cpe-validator` | `Greenter\Validator\Xml\*`, `Resolver\*`, `Entity\*`, `Parser\*` | `Greenter\CpeValidator\Xml\*`, `Resolver\*`, `Entity\*`, `Parser\*` |
| `greenter/xml-parser` | `Greenter\Xml\Parser\*Parser`, `Greenter\Xml\XmlReader` | `Greenter\XmlParser\*Parser`, `Greenter\XmlUtils\XPathReader` |
| `greenter/ws` | `Greenter\Zip\*` | `Greenter\Ws\Zip\*` |
| `greenter/ws` | `Greenter\Api\ApiFactory`, `GreSender`, `InMemoryStore` | `Greenter\Ws\Api\ApiFactory`, `GreSender`, `InMemoryStore` |
| `greenter/xml-utils` | `Greenter\Ws\Reader\XmlReader`, `Greenter\XmlParser\XmlReader` | `Greenter\XmlUtils\XPathReader`  |
| `greenter/xml-utils` | `Greenter\Ws\Reader\UblNs` | `Greenter\XmlUtils\UblNs` |
| `greenter/xml-utils` | `Greenter\Report\XmlUtils` | `Greenter\XmlUtils\SignatureDigestReader` |

## Cambios de comportamiento

| Caso | Ahora |
|---|---|
| Falta una fecha obligatoria, como `fechaEmision` | Se lanza `MissingDateException`; antes se usaba la fecha actual |
| Certificado TLS del servidor | Se verifica por defecto. Con una CA propia: `new Connection(caFile: '/ruta/cacert.pem')`, parámetro `connection` de `Sunat` |
| Clave SOL con `&` o `<` | Pasarla sin escapar |
| API de guías con credenciales inválidas | Error `0102` en el resultado; ya no se lanza `ApiException` |
| API de guías sin conexión | Error `HTTP` (antes `API`) |
| `GreSender::status()` | Renombrado a `getStatus()` |
| `Shipment::setContenedores()` | Solo acepta objetos `Contenedor` |
| `RetentionDetail::setPagos([$pago])` | `setPago($pago)`: un solo pago por documento relacionado |
| `PerceptionDetail::setCobros([$cobro])` | `setCobro($cobro)`: un solo cobro por documento relacionado |
| `SummaryDetail::setMtoOperGratuitas()` | `setGratuitas()` con `SummaryGratuitas`, el monto por tipo de operación |
| XML vacío o mal formado | Se lanza una excepción que extiende `InvalidXmlException` |
| Plantilla `invoice2.html.twig` | Eliminada: usar `invoice.html.twig` |
| `greenter/xml-parser` | Lee UBL 2.1 y la guía 2022. Para UBL 2.0, seguir con `^5.5` |

### Si sigues usando greenter/lite

| Caso | Ahora |
|---|---|
| `See::getFactory()` y `FeFactory` | Eliminados: usar `See::getLastXml()` y `See::getProcessor()` |
| Certificado TLS con una CA propia | `new See(SoapClient::createSecure('', ['cafile' => '/ruta/cacert.pem']))` |
| Firmador propio en `See` o `Api` | Debe implementar `XmlSignerInterface`; un `SignedXml` se envuelve en `SignedXmlSigner` |

Más detalles en [greenter/lite](packages/lite.md).

## Paquetes eliminados

| Paquete | Usar |
|---|---|
| `greenter/validator` | [greenter/cpe-validator](packages/cpe-validator.md), que aplica las reglas de SUNAT al XML |
| `greenter/htmltopdf` | El HTML de `greenter/report` con [Dompdf u otra librería](packages/report.md#reporte-en-pdf) |
| `greenter/xcodes` | [greenter/sunat-catalog](https://github.com/thegreenter/sunat-catalog), con los códigos de retorno vigentes |
| `greenter/data` | Ya no se distribuye, solo contenía documentos de ejemplo |

## Paquetes nuevos

- [greenter/cpe](packages/cpe.md): el paquete principal, reemplaza a `greenter/lite`.
- [greenter/totals](packages/totals.md): calcula los importes e impuestos. Es opcional.
- [greenter/xml-utils](packages/xml-utils.md): utilidades para leer los XML, lo instalan los demás paquetes.
