# Factura Exportación

> Las lineas resaltadas son propias de este modelo de factura.

## Código

```php hl_lines="11 19 20 21 22 24 33 42"
<?php

use Greenter\Model\Client\Client;
use Greenter\Model\Sale\FormaPagos\FormaPagoContado;
use Greenter\Model\Sale\Invoice;
use Greenter\Model\Sale\Legend;
use Greenter\Model\Sale\SaleDetail;

$invoice = new Invoice();
$invoice
    ->setTipoOperacion('0200') // Tipo Operacion: exportaction
    ->setTipoDoc('01')
    ->setSerie('F001')
    ->setCorrelativo('123')
    ->setFechaEmision(new \DateTime())
    ->setFormaPago(new FormaPagoContado())
    ->setMoneda('USD')
    ->setEmisor($this->getCompany())
    ->setCliente((new Client()) // Cliente: extranjeria o sin documentos
        ->setTipoDoc('0')
        ->setNumDoc('-')
        ->setRazonSocial('EXTRANJERO')
    )
    ->setTotalExportacion(100)
    ->setIgv(0)
    ->setTotalImpuestos(0)
    ->setValorVenta(100)
    ->setPrecioVenta(100)
    ->setTotal(100);

$detail = new SaleDetail();
$detail->setCodigo('P001')
    ->setCodSunat('43231513') // Codigo Producto Sunat, requerido.
    ->setUnidad('KG')
    ->setDescripcion('PROD 1')
    ->setCantidad(2)
    ->setValorUnitario(50)
    ->setValorVenta(100)
    ->setBaseIgv(100)
    ->setPorcentajeIgv(0)
    ->setIgv(0)
    ->setAfectacionIgv('40')
    ->setTotalImpuestos(0)
    ->setPrecioUnitario(50)
;

$invoice->setItems([$detail])
    ->setLeyendas([
        (new Legend())
            ->setCodigo('1000')
            ->setValor('SON CIEN CON 00/100 SOLES')
    ]);
```