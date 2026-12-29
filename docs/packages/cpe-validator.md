# Greenter CPE Validator

Valida el XML de un comprobante con las reglas (XSL) de SUNAT, antes de enviarlo.

!!! info "Reemplaza a greenter/validator"

    El paquete `greenter/validator` se eliminó en la versión 6.0. Este paquete valida el XML generado y devuelve los
    códigos de error de SUNAT.

## Instalar
```sh
composer require greenter/cpe-validator:^6.0
```

!!! warning "Versión beta"

    Mientras la 6.0 esté en beta, permite su instalación en tu proyecto, ver [cómo instalarla](../starter.md#instalacion).
    Si no, Composer no encontrará esta versión.

!!! warning "Requerimientos"

    - La extensión `xsl` de PHP.
    - Los XSL de [thegreenter/sunat-xsl-reglas](https://github.com/thegreenter/sunat-xsl-reglas), que no se incluyen en el paquete.

## Uso

Indica la ruta de la carpeta `validation` de los XSL. Conserva la estructura de `sunat_archivos`, porque los XSL cargan los
catálogos con rutas relativas.

```php
<?php

use Greenter\CpeValidator\Entity\ErrorLevel;
use Greenter\CpeValidator\Parser\ErrorResultParser;
use Greenter\CpeValidator\Resolver\XmlTypeResolver;
use Greenter\CpeValidator\Resolver\XslPathResolver;
use Greenter\CpeValidator\Xml\CpeValidator;
use Greenter\CpeValidator\Xml\XslValidator;

$validator = new CpeValidator(
    new XmlTypeResolver(),
    new XslPathResolver('/ruta/sunat_archivos/sfs/VALI/commons/xsl/validation'),
    new XslValidator(new ErrorResultParser())
);

$xml = file_get_contents('20123456789-01-F001-1.xml');
$errors = $validator->validateFromXml('20123456789-01-F001-1.xml', $xml);

foreach ($errors as $error) {
    $tipo = $error->getLevel() === ErrorLevel::EXCEPTION ? 'ERROR' : 'OBSERVACION';
    echo $tipo.' '.$error->getCode().' '.$error->getNodePath().' '.$error->getNodeValue().PHP_EOL;
}
```

- Si el XSL no existe, no compila o falla al ejecutarse, se lanza `XslException`.
- Si el XML no es válido, se lanza `Greenter\XmlUtils\InvalidXmlException`.

### Ver todos los errores

Por defecto la validación se detiene en el primer error, como SUNAT. Para obtener todos los errores y observaciones:

```php
<?php

use Greenter\CpeValidator\Parser\ErrorResultParser;
use Greenter\CpeValidator\Xml\XslValidator;

$xslValidator = new XslValidator(new ErrorResultParser(), stopOnFirstError: false);
```

Consulta el significado de cada código en las [Reglas de validación SUNAT](https://thegreenter.github.io/reglas-validacion-sunat/).
