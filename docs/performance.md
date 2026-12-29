# Rendimiento

Recomendaciones para producción, ordenadas por impacto. La idea principal es crear los objetos de Greenter **una sola vez** y reutilizarlos.

| Qué hacer | Qué evita | Cuándo importa |
|---|---|---|
| [Reutilizar la conexión](#reutilizar-la-conexion-con-sunat) | Abrir una conexión segura en cada envío | Lotes y colas |
| [Activar la caché de plantillas](#cache-de-plantillas) | Compilar las plantillas Twig en cada proceso | Siempre |
| [Guardar el token de guías](#token-de-guias-de-remision) | Pedir un token en cada petición | Guías de remisión |
| [Enviar en segundo plano](#enviar-en-segundo-plano) | Que el usuario espere la respuesta de SUNAT | Aplicaciones web |
| [Reutilizar el certificado](#reutilizar-el-certificado) | Abrir y validar el certificado otra vez | Lotes y colas |

## Reutilizar la conexión con SUNAT

Abrir la conexión puede tardar más que la propia petición. `Sunat` la mantiene abierta entre envíos: crea un solo objeto por emisor,
fuera del bucle.

```php
<?php

$sunat = require __DIR__.'/config.php';

foreach ($invoices as $invoice) {
    $result = $sunat->send($invoice); // solo el primero abre la conexión
}
```

- Si la conexión se cerró por inactividad, se vuelve a abrir en el siguiente envío.
- No se comparte entre procesos, ni pasa de una petición web a la siguiente.
- Lo mismo aplica a `See` ([greenter/lite](packages/lite.md)) y a `SoapClient` ([greenter/ws](packages/ws.md)).

En un framework, registra `Sunat` como un servicio compartido (_singleton_) en el contenedor de dependencias. Si emites para varias
empresas, usa una instancia por cada una, porque contiene su certificado y su Clave SOL.

### Tiempos de espera

Sin configurarlos, un proceso puede quedar detenido hasta 60 segundos (`default_socket_timeout` de PHP) si SUNAT no responde.

```php
<?php

use Greenter\Cpe\{Connection, Sunat};

$sunat = Sunat::production($certificate, $claveSol, connection: new Connection(
    timeout: 30,        // segundos de espera de la respuesta
    connectTimeout: 10, // segundos de espera para conectar
));
```

Si se agota la espera, SUNAT pudo haber recibido el comprobante: ver [reintentar un envío](usage.md#reintentar-un-envio).

## Caché de plantillas

El XML se genera con plantillas [Twig](https://twig.symfony.com/). Sin caché se compilan en cada proceso, lo que toma mucho más
tiempo que generar el XML. Indica un directorio para guardarlas:

=== "greenter/cpe"

    ```php
    <?php

    use Greenter\Cpe\{Sunat, XmlGenerator};

    $generator = new XmlGenerator('/ruta/cache/xml');
    $sunat = Sunat::production($certificate, $claveSol, $generator);
    ```

=== "greenter/lite"

    ```php
    <?php

    $see->setCachePath('/ruta/cache/xml'); // Greenter\See
    $api->setBuilderOptions(['cache' => '/ruta/cache/xml']); // Greenter\Api
    ```

=== "greenter/report"

    ```php
    <?php

    use Greenter\Report\HtmlReport;

    $report = new HtmlReport('', ['cache' => '/ruta/cache/report']);
    ```

!!! warning "Seguridad"

    El directorio contiene código PHP que se ejecuta. Solo tu aplicación debe poder escribir en él: no uses uno compartido, como `/tmp`,
    ni uno accesible desde la web.

Al actualizar Greenter:

- **XML:** puedes conservar el directorio, las plantillas que cambian se vuelven a compilar.
- **Representación impresa (`HtmlReport`):** vacía el directorio, también al modificar una plantilla propia. Si no, se seguirá usando la
  versión anterior.

!!! tip "OPcache"

    Activa [OPcache](https://www.php.net/manual/es/book.opcache.php) en el servidor web, así PHP tampoco vuelve a compilar Greenter
    ni las plantillas guardadas. Si usas `opcache.validate_timestamps=0`, reinicia PHP en cada despliegue.

## Token de guías de remisión

El API de guías usa un token que sirve hasta que vence. Por defecto se guarda en memoria, por eso en una aplicación web se pide uno
nuevo en cada petición. Para reutilizarlo, implementa `TokenStoreInterface`. Este ejemplo usa cualquier caché compatible con
[PSR-16](https://www.php-fig.org/psr/psr-16/), como Redis:

```php
<?php

use Greenter\Services\Api\BasicToken;
use Greenter\Services\Api\TokenStoreInterface;
use Psr\SimpleCache\CacheInterface;

final class CacheTokenStore implements TokenStoreInterface
{
    public function __construct(private readonly CacheInterface $cache)
    {
    }

    public function get(?string $id): ?BasicToken
    {
        $data = $this->cache->get($this->key($id));

        return $data === null
            ? null
            : new BasicToken($data['token'], new DateTimeImmutable('@'.$data['expire']));
    }

    public function set(?string $id, BasicToken $token): void
    {
        $expire = $token->getExpire()->getTimestamp();

        // Un token ya vencido se elimina: Greenter lo envía así cuando SUNAT lo rechaza
        $this->cache->set($this->key($id), [
            'token' => $token->getValue(),
            'expire' => $expire,
        ], $expire - time());
    }

    private function key(?string $id): string
    {
        return 'greenter_gre_'.hash('sha256', (string)$id);
    }
}
```

```php
<?php

use Greenter\Cpe\{GreCredentials, Sunat};

$sunat = Sunat::production($certificate, $claveSol,
    gre: new GreCredentials('client_id', 'client_secret', new CacheTokenStore($cache)),
);
```

Greenter renueva el token antes de que venza. Protege la caché: el token permite enviar guías a nombre del emisor.

Con `Greenter\Api`: `new Api(tokenStore: new CacheTokenStore($cache))`.

## Enviar en segundo plano

La respuesta de SUNAT puede tardar varios segundos. En una aplicación web, firma el comprobante durante la petición y envíalo desde una cola:

```php
<?php

// En la petición: el comprobante ya tiene XML y valor resumen, y se puede imprimir
$signed = $sunat->sign($invoice);
$storage->save($signed->name, $signed->xml);

// En el proceso de la cola
$result = $sunat->send($storage->get($name));
```

- Un proceso que sigue en ejecución aprovecha mejor la conexión, las plantillas y el certificado ya cargados.
- Los tickets (resúmenes, bajas y guías) también se consultan desde la cola. No uses `TicketWaiter` en una petición web, porque detiene el proceso.

## Reutilizar el certificado

Al cargar el certificado, Greenter lo abre y comprueba que corresponda a la clave privada. Con `Sunat` se hace una sola vez, al crear el objeto.

- **Prefiere PEM a PFX** si creas el objeto en cada petición: abrir un PFX requiere descifrarlo.
- **Protege la clave privada:** el PEM no lleva contraseña, solo tu aplicación debe poder leerlo.

Si firmas directamente con [greenter/xmldsig](packages/sign.md), configura el firmador una vez:

```php
<?php

use Greenter\XMLSecLibs\Sunat\SignedXml;

$signer = new SignedXml();
$signer->setCertificateFromFile('certificate.pem');

foreach ($xmls as $xml) {
    $signed = $signer->signXml($xml);
}
```

## Representación impresa

Reutiliza la instancia de `HtmlReport` al generar varios comprobantes. Si los conviertes a PDF, guarda el archivo en lugar de generarlo en
cada descarga.

## Ejemplo completo

```php title="config.php"
<?php

use Greenter\Cpe\{Certificate, ClaveSol, Connection, Sunat, XmlGenerator};

return Sunat::production(
    Certificate::fromPem(file_get_contents('/ruta/segura/certificado.pem')),
    new ClaveSol('20000000001', 'USUARIO', 'contraseña'),
    new XmlGenerator(__DIR__.'/cache/xml'),
    new Connection(timeout: 30, connectTimeout: 10),
);
```

Usa `require` una sola vez por proceso: cada `require` de este archivo crea un objeto nuevo.
