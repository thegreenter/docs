# Boleta de Venta

Este ejemplo muestra la creación del XML para una boleta de venta electrónica, empleando el estándar UBL 2.1.
El archivo `config.php` es el de la [guía de inicio](../starter.md#configuracion).

!!! tip "Calcular los importes"

    En los ejemplos se indican todos los importes. Con [greenter/totals](../packages/totals.md) puedes calcularlos a partir
    del precio, la cantidad y la afectación al IGV de cada línea.

## Ejemplo
```php
<?php

use Greenter\Model\Client\Client;
use Greenter\Model\Company\Company;
use Greenter\Model\Company\Address;
use Greenter\Model\Sale\Invoice;
use Greenter\Model\Sale\SaleDetail;
use Greenter\Model\Sale\Legend;

require __DIR__.'/vendor/autoload.php';

$sunat = require __DIR__.'/config.php';

// Cliente
$client = new Client();
$client->setTipoDoc('1')
    ->setNumDoc('46712369')
    ->setRazonSocial('MARIA RAMOS ARTEAGA');

// Emisor
$address = new Address();
$address->setUbigeo('150101')
    ->setDepartamento('LIMA')
    ->setProvincia('LIMA')
    ->setDistrito('LIMA')
    ->setUrbanizacion('-')
    ->setDireccion('AV LOS GERUNDIOS');

$company = new Company();
$company->setRuc('20000000001')
    ->setRazonSocial('EMPRESA SAC')
    ->setNombreComercial('EMPRESA')
    ->setDomicilio($address);

// Venta
$invoice = (new Invoice())
    ->setTipoOperacion('0101') // Catalog. 51
    ->setTipoDoc('03')
    ->setSerie('B001')
    ->setCorrelativo('1')
    ->setFechaEmision(new DateTime())
    ->setMoneda('PEN')
    ->setCliente($client)
    ->setTotalGravadas(100.00)
    ->setIgv(18.00)
    ->setTotalImpuestos(18.00)
    ->setValorVenta(100.00)
    ->setPrecioVenta(118.00)
    ->setTotal(118.00)
    ->setEmisor($company);

$item = (new SaleDetail())
    ->setCodigo('P001')
    ->setUnidad('NIU')
    ->setCantidad(2)
    ->setDescripcion('PRODUCTO 1')
    ->setBaseIgv(100)
    ->setPorcentajeIgv(18.00) // 18%
    ->setIgv(18.00)
    ->setAfectacionIgv('10')
    ->setTotalImpuestos(18.00)
    ->setValorVenta(100.00)
    ->setValorUnitario(50.00)
    ->setPrecioUnitario(59.00);

$legend = (new Legend())
    ->setCodigo('1000')
    ->setValor('SON CIENTO DIECIOCHO CON 00/100 SOLES');

$invoice->setItems([$item])
        ->setLeyendas([$legend]);

$signed = $sunat->sign($invoice);

// Guardar XML
file_put_contents($signed->name.'.xml', $signed->xml);

// Enviar a SUNAT, o informarla después en el resumen diario
// $result = $sunat->send($signed);
```
