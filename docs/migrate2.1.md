# Migrar a UBL 2.1

!!! warning "Versiones anteriores"

    Esta guía es para Greenter 3.x a 5.x. Desde la versión 6.0 los comprobantes se generan siempre en UBL 2.1 y `setUblVersion()` ya no
    existe, ver [Migrar a 6.0](migrate6.md).

En el archivo `composer.json`, ajustar la version de `greenter/greenter` a la version `3.0`.

```json
{
    "require": {
        "greenter/greenter": "^3.0"
    }
}
```

Luego ejecutar
```sh
composer update greenter/greenter
```

## Nuevos Campos

El principal cambio para indicar que el comprobante utilize **UBL 2.1**, es seteando el campo `ublVersion` que existe en `Invoice` y `Note`.
```php hl_lines="6 11"
<?php
use Greenter\Model\Sale\Invoice;
use Greenter\Model\Sale\Note;

$invoice = new Invoice();
$invoice->setUblVersion('2.1');

// ....

$note = new Note();
$note->setUblVersion('2.1');

// ...
```

!!! info "Ejemplo"

    En el [ejemplo](/starter/) de primeros pasos, verá los nuevos campos resaltados en el código.
    