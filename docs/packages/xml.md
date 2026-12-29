# Grenter XML

Esta libreria permite generar documentos XML siguiendo el estándar UBL, ademas de considerar las normas establecidas por SUNAT.

!!! info "Formatos vigentes"

    Desde la versión 6.0 las facturas, boletas y notas se generan siempre en `UBL 2.1`, y la guía de remisión en el formato 2022.
    Ya no es necesario indicar la versión.

## Instalar
```sh
composer require greenter/xml:^6.0
```

!!! warning "Versión beta"

    Mientras la 6.0 esté en beta, permite su instalación en tu proyecto, ver [cómo instalarla](../starter.md#instalacion).
    Si no, Composer no encontrará esta versión.

## Documentos
Los documentos disponibles en este paquete son:

Documento UBL |       Builder       |     Comprobante                 |
--------------|---------------------|---------------------------------|
 Invoice      | `InvoiceBuilder`    | Factura, Boleta de Venta        |
 CreditNote   | `NoteBuilder`       | Nota de Crédito                 |
 DebitNote    | `NoteBuilder`       | Nota de Débito                  |
 Summary      | `SummaryBuilder`    | Resumen diario                  |
 Voided       | `VoidedBuilder`     | Comunicación de Baja, Reversion |
 Despatch     | `DespatchBuilder`   | Guía de Remisión                |
 Retention    | `RetentionBuilder`  | Retención                       |
 Perception   | `PerceptionBuilder` | Percepción                      |

## Uso

Para generar el archivo XML nos basamos en modelos de documentos disponibles en [greenter/core](https://reference.greenter.dev/Greenter/Model.html), los cuales implementan `DocumentInterface`.

Para una factura el modelo a utilizar es `Invoice`, y para generar el XML debemos usar `InvoiceBuilder`.

```php
<?php

use Greenter\Model\Sale\Invoice;
use Greenter\Xml\Builder\InvoiceBuilder;

$invoice = new Invoice();
$invoice->setSerie('F001');
$invoice->setCorrelativo('1');
$invoice->setFechaEmision(new DateTime()); // obligatoria
// ...

$builder = new InvoiceBuilder();
$xml = $builder->build($invoice);

echo $xml;
```

Si falta una fecha obligatoria se lanza `Greenter\Exception\MissingDateException`.

Tener en cuenta que esto solo crea el XML pero no realiza la firma, para ello utilizar `greenter/xmldsig`.    
El siguiente fragmento es una previsualización del resultado:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Invoice xmlns="urn:oasis:names:specification:ubl:schema:xsd:Invoice-2" xmlns:cac="urn:oasis:names:specification:ubl:schema:xsd:CommonAggregateComponents-2" xmlns:cbc="urn:oasis:names:specification:ubl:schema:xsd:CommonBasicComponents-2" xmlns:ds="http://www.w3.org/2000/09/xmldsig#" xmlns:ext="urn:oasis:names:specification:ubl:schema:xsd:CommonExtensionComponents-2">
   <ext:UBLExtensions>
    <ext:UBLExtension>
      <ext:ExtensionContent>
      </ext:ExtensionContent>
    </ext:UBLExtension>
   </ext:UBLExtensions>
   <cbc:UBLVersionID>2.1</cbc:UBLVersionID>
   <cbc:CustomizationID>2.0</cbc:CustomizationID>
   <cbc:ID>F001-1</cbc:ID>
<!--....-->
</Invoice>
```

## Avanzado

Esta libreria para generar los XML emplea el motor de plantillas [twig](https://twig.symfony.com/), si necesitas cambiar algunos [parametros](https://twig.symfony.com/doc/3.x/api.html#environment-options) puedes hacerlo desde el constructor.

**Ejemplo**

```php
<?php

use Greenter\Xml\Builder\InvoiceBuilder;

$options = [
    'cache' => '/ruta/cache'
];

$builder = new InvoiceBuilder($options);
```

!!! tip "Rendimiento"

    En producción, indica siempre un directorio de caché: compilar las plantillas toma mucho más tiempo que generar el XML. El
    directorio contiene código PHP que se ejecuta, solo tu aplicación debe poder escribir en él.

También puedes crear tu propia versión, implementando [`BuilderInterface`](https://reference.greenter.dev/Greenter/Builder/BuilderInterface.html).
