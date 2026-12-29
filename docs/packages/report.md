# Greenter Report

Para elaborar una representación impresa se genera un reporte HTML, que puedes convertir a PDF.

## Instalar
```sh
composer require greenter/report:^6.0
```

!!! warning "Versión beta"

    Mientras la 6.0 esté en beta, permite su instalación en tu proyecto, ver [cómo instalarla](../starter.md#instalacion).
    Si no, Composer no encontrará esta versión.

## Documentos
Lista de documentos con reporte disponible.

- Factura  
- Boleta de Venta
- Nota de Crédito  
- Nota de Débito  
- Guía de Remisión  
- Comprobante de Retención  
- Comprobante de Percepción
- Resumen diario de Boletas
- Comunicación de Bajas
- Resumen diario de Reversiones

## Uso

Este ejemplo se base en el modelo de factura (`Invoice`), para generar un reporte HTML. 

```php
<?php

use Greenter\Model\Sale\Invoice;
use Greenter\Report\Resolver\DefaultTemplateResolver;
use Greenter\Report\HtmlReport;

$invoice = new Invoice();
$invoice->setSerie('F001');
$invoice->setCorrelativo('1');
// ...

$report = new HtmlReport();

$resolver = new DefaultTemplateResolver();
$report->setTemplate($resolver->getTemplate($invoice));

$params = [
    'system' => [
        'logo' => file_get_contents('logo.png'), // Logo de Empresa
        'hash' => 'qqnr2dN4p/HmaEA/CJuVGo7dv5g=', // Valor Resumen, ver abajo
    ],
    'user' => [
        'header'     => 'Telf: <b>(01) 123375</b>', // Texto que se ubica debajo de la dirección de empresa
        'extras'     => [
            // Leyendas adicionales
            ['name' => 'CONDICION DE PAGO', 'value' => 'Efectivo'     ],
            ['name' => 'VENDEDOR'         , 'value' => 'GITHUB SELLER'],
        ],
        'footer' => '<p>Nro Resolucion: <b>3232323</b></p>'
    ]
];

$html = $report->render($invoice, $params);

echo $html;
```

El valor resumen se obtiene al firmar con `greenter/cpe` (`$sunat->sign($invoice)->hash`), o desde un XML firmado:

```php
<?php

use Greenter\XmlUtils\SignatureDigestReader;

$hash = (new SignatureDigestReader())->fromString($xml);
```

## Personalizar

Puedes crear tus propios reportes usando [twig](https://twig.symfony.com/), puedes tener como base [invoice.html.twig](https://github.com/thegreenter/report/blob/master/src/Report/Templates/invoice.html.twig).

Las plantillas usan los campos del modelo (ejm: `doc.total`, `doc.emisor.razonSocial`). Si vienes de Greenter 5, revisa los [nombres que cambiaron](../migrate6.md#nombres-de-los-campos).

Necesitas crear un directorio con las nuevas plantillas, en este ejemplo el directorio se llama `custom`.

```text
│
├─/custom/
│     ├─ factura.html.twig
│     ├─ nota-credito.html.twig
│
│
```

Configuración de `HtmlReport`.

```php
<?php

use Greenter\Report\HtmlReport;

$twigOptions = [
    'cache' => __DIR__ . '/cache',
    'strict_variables' => true,
];

$report = new HtmlReport('/custom', $twigOptions);
$report->setTemplate('factura.html.twig');

$html = $report->render($invoice, $params);

echo $html;
```


## Rendimiento

De forma opcional, indica un directorio para las plantillas compiladas. Sin caché se compilan en cada proceso, lo que retrasa la primera representación.

```php
<?php

use Greenter\Report\HtmlReport;

$report = new HtmlReport('', ['cache' => '/ruta/cache']);
```

- Solo tu aplicación debe poder escribir en el directorio, porque contiene código PHP que se ejecuta.
- Vacía el directorio al actualizar Greenter o al modificar una plantilla propia.
- Para generar varios comprobantes en un mismo proceso, reutiliza la instancia de `HtmlReport`.

## Reporte en PDF

Convierte el HTML a PDF con la librería que prefieras. Este ejemplo usa [Dompdf](https://github.com/dompdf/dompdf).

!!! warning "greenter/htmltopdf"

    El paquete `greenter/htmltopdf` (`PdfReport`) se eliminó en la versión 6.0, porque `wkhtmltopdf` ya no tiene mantenimiento.

### Instalar
```sh
composer require dompdf/dompdf
```

### Uso

```php
<?php

use Dompdf\Dompdf;
use Greenter\Report\HtmlReport;

// Los mismos parámetros utilizados en el reporte HTML
$html = (new HtmlReport())->render($invoice, $params);

$dompdf = new Dompdf();
$dompdf->loadHtml($html);
$dompdf->render();

file_put_contents('invoice.pdf', $dompdf->output());
```

Cada librería interpreta el CSS a su manera: revisa el PDF generado y, si hace falta, usa una [plantilla propia](#personalizar).

!!! warning "Plantillas copiadas de Greenter 5"

    Dompdf no divide una celda de tabla entre páginas, y el PDF puede salir incompleto sin mostrar un error. Reemplaza la tabla exterior
    de la plantilla por un `div`, como se explica en la
    [guía de actualización](https://github.com/thegreenter/greenter/blob/master/UPGRADE-6.0.md#greenterhtmltopdf).

### wkhtmltopdf

Si necesitas seguir usando `wkhtmltopdf`, instala `mikehaertl/phpwkhtmltopdf` en tu proyecto:

```php
<?php

use Greenter\Report\HtmlReport;
use mikehaertl\wkhtmlto\Pdf;

$pdf = new Pdf(['no-outline', 'binary' => '/usr/local/bin/wkhtmltopdf']);
$pdf->addPage((new HtmlReport())->render($invoice, $params));

file_put_contents('invoice.pdf', $pdf->toString());
```

## Previsualización

[![greenter factura PDF](/img/greenter-factura-pdf.png)](/files/greenter-factura-preview.pdf)
