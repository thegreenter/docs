# Greenter en Producción
En esta sección de indican los pasos para convertirse en Emisor Electrónico.

## Pasos
- Creación de usuario secundario con los permisos para Facturación Electrónica.
- Registrar el certificado digital en el portal de SUNAT, en formato `.cer` (Public key).
- Cargar el certificado digital en Greenter, en formato `.pem` (Private & Public Key) o `.pfx`.
- Cambiar `Sunat::beta()` por `Sunat::production()`.

```php hl_lines="4"
<?php
use Greenter\Cpe\{Certificate, ClaveSol, Sunat, XmlGenerator};

$sunat = Sunat::production(
    Certificate::fromPfx(file_get_contents(__DIR__.'/certificado.pfx'), 'clave'), // o Certificate::fromPem(...)
    new ClaveSol('20000000001', 'NOMBLOI', 'psdlbmrt'), // RUC, usuario secundario y contraseña
    new XmlGenerator(__DIR__.'/cache'), // Opcional: guarda las plantillas compiladas, mejora el rendimiento
);
```

!!! warning "Validez tributaria"

    Desde ese momento, cada comprobante aceptado tiene validez tributaria.

!!! warning "Directorio de caché"

    Contiene código PHP que se ejecuta: solo tu aplicación debe poder escribir en él.

!!! info "Usuario Secundario"

    Despues de crear el usuario secundario, tiene que esperar hasta un plazo de 24 horas para
    que este activo y pueda usarlo.

## Guia de Remisión

A partir de Diciembre de 2022, los documentos de _Guía de Remisión_ se envían a través de un servicio API, el cual es una forma distinta de enviar información en comparación con las facturas. Para utilizar este servicio, es necesario obtener unas credenciales que se generan en el portal de SUNAT.

```php hl_lines="6"
<?php
use Greenter\Cpe\{GreCredentials, Sunat};

$sunat = Sunat::production($certificate, $claveSol,
    // client_id y client_secret
    gre: new GreCredentials('aad1-85e5b0ae-255c-4891-a595-0b98c65c9854', 'Hty/M6QshYvPgItX2P0+Kw=='),
);

$result = $sunat->send($despatch);          // Pending, con un ticket
$result = $sunat->status($result->ticket);
```

!!! info "Pruebas"

    SUNAT no tiene un entorno de pruebas para guías de remisión. Genera el XML y revísalo antes de enviarlo.

## Rendimiento

Antes de salir a producción, activa la caché de plantillas y reutiliza el objeto `Sunat` entre envíos. Ver las
[recomendaciones de rendimiento](performance.md).

## Usar See y Api

Si tu proyecto usa `greenter/lite`, revisa su configuración en [greenter/lite](packages/lite.md).
