# Factura Exonerada

> Las lineas resaltadas son propias de este modelo de factura.

## Código

```php hl_lines="18 35"
<?php
use Greenter\Model\Sale\FormaPagos\FormaPagoContado;
use Greenter\Model\Sale\Invoice;
use Greenter\Model\Sale\Legend;
use Greenter\Model\Sale\SaleDetail;

$invoice = new Invoice();
$invoice->setFechaVencimiento(new \DateTime())
    ->setTipoOperacion('0101')
    ->setTipoDoc('01')
    ->setSerie('F001')
    ->setCorrelativo('123')
    ->setFechaEmision(new \DateTime())
    ->setFormaPago(new FormaPagoContado())
    ->setMoneda('PEN')
    ->setCliente($this->getClient())
    ->setEmisor($this->getCompany())
    ->setTotalExoneradas(200)
    ->setIgv(0)
    ->setTotalImpuestos(0)
    ->setValorVenta(200)
    ->setPrecioVenta(200)
    ->setTotal(200);

$detail = new SaleDetail();
$detail->setCodigo('P001')
    ->setUnidad('NIU')
    ->setDescripcion('PROD 1')
    ->setCantidad(2)
    ->setValorUnitario(100)
    ->setValorVenta(200)
    ->setBaseIgv(200)
    ->setPorcentajeIgv(18)
    ->setIgv(0)
    ->setAfectacionIgv('20')
    ->setTotalImpuestos(0)
    ->setPrecioUnitario(100)
;

$invoice->setItems([$detail])
    ->setLeyendas([
        (new Legend())
            ->setCodigo('1000')
            ->setValor('SON DOSCIENTOS CON 00/100 SOLES')
    ]);
```