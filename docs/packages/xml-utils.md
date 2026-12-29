# Greenter XML Utils

Utilidades para leer los XML (UBL) de los comprobantes electrónicos. Lo instalan los demás paquetes de Greenter que leen XML.

## Instalar
```sh
composer require greenter/xml-utils:^6.0
```

!!! warning "Versión beta"

    Mientras la 6.0 esté en beta, permite su instalación en tu proyecto, ver [cómo instalarla](../starter.md#instalacion).
    Si no, Composer no encontrará esta versión.

## Clases

| Clase | Uso |
|---|---|
| `XmlLoader` | Carga un XML (texto o archivo) sin acceso a red. Lanza `InvalidXmlException` si no es válido |
| `XPathReader` | Consultas XPath con los prefijos UBL (`cac`, `cbc`, `ext`, `ds`, `sac`) registrados |
| `DocumentTypeDetector` | Tipo de comprobante: `01`, `03`, `04`, `07`, `08`, `09`, `20`, `40`, `RC`, `RA`, `RR` |
| `SignatureDigestReader` | Valor resumen (`DigestValue`) de la firma, usado en la representación impresa |
| `UblNs` | Namespaces UBL |

## Uso

```php
<?php

use Greenter\XmlUtils\DocumentTypeDetector;
use Greenter\XmlUtils\SignatureDigestReader;
use Greenter\XmlUtils\XmlLoader;
use Greenter\XmlUtils\XPathReader;

$doc = (new XmlLoader())->load($xml);

$type = (new DocumentTypeDetector())->detect($doc);       // '01'
$id = (new XPathReader($doc))->getValue('cbc:ID');         // 'F001-1'
$hash = (new SignatureDigestReader())->fromDocument($doc);
```
