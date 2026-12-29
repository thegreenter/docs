# Grenter XML Parser

Esta libreria permite crear objetos PHP a partir de documentos XML.

!!! info "Formatos soportados"

    Desde la versión 6.0 se leen los formatos vigentes: factura, boleta y notas en `UBL 2.1`, y la guía de remisión 2022
    (remitente y transportista). Para leer XML en `UBL 2.0` o guías anteriores a 2022, sigue usando `greenter/xml-parser` `^5.5`.

## Instalar
```sh
composer require greenter/xml-parser:^6.0
```

!!! warning "Versión beta"

    Mientras la 6.0 esté en beta, permite su instalación en tu proyecto, ver [cómo instalarla](../starter.md#instalacion).
    Si no, Composer no encontrará esta versión.

## Documentos
Los documentos disponibles en este paquete son:

Documento UBL |       Parser       |     Comprobante                 |
--------------|--------------------|---------------------------------|
 Invoice      | `InvoiceParser`    | Factura, Boleta de venta        |
 CreditNote   | `NoteParser`       | Nota de Crédito                 |
 DebitNote    | `NoteParser`       | Nota de Débito                  |
 Summary      | `SummaryParser`    | Resumen diario                  |
 Voided       | `VoidedParser`     | Comunicación de Baja, Reversion |
 Despatch     | `DespatchParser`   | Guía de Remisión                |
 Retention    | `RetentionParser`  | Retención                       |
 Perception   | `PerceptionParser` | Percepción                      |


## Uso

Los archivo XML serán convertidos a modelos de documentos disponibles en [greenter/core](https://reference.greenter.dev/Greenter/Model.html), los cuales implementan `DocumentInterface`.

```php
<?php

use Greenter\XmlParser\InvoiceParser;
use Greenter\XmlParser\PerceptionParser;
require 'vendor/autoload.php';

$parser = new InvoiceParser();
$xml = file_get_contents('20000000001-01-F001-1.xml');
$factura = $parser->parse($xml);

var_dump($factura);

$parser = new InvoiceParser();
$xml = file_get_contents('20000000001-03-B001-1.xml');
$boleta = $parser->parse($xml);

var_dump($boleta);

$parser = new PerceptionParser();
$xml = file_get_contents('20000000001-40-P001-1.xml');
$percepcion = $parser->parse($xml);

var_dump($percepcion);

```

Si el XML no es válido, es de otro tipo de comprobante o de un formato no soportado, se lanza `Greenter\XmlParser\XmlParserException`.

Las fechas se leen en la hora de Perú (`America/Lima`), sin importar la zona horaria del servidor.

También puedes crear tu propia versión, implementando `DocumentParserInterface`.

```php
<?php

namespace Greenter\Parser;

use Greenter\Model\DocumentInterface;

interface DocumentParserInterface
{
    /**
     * @param mixed $value
     *
     * @return DocumentInterface
     */
    public function parse($value): ?DocumentInterface;
}
```
