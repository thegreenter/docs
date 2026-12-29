# Factura con Descuentos

> Las lineas resaltadas son propias de este modelo de factura.

## Código

```php hl_lines="31 32 33 34 35 36 37"
<?php
use Greenter\Model\Sale\Charge;
use Greenter\Model\Sale\FormaPagos\FormaPagoContado;
use Greenter\Model\Sale\Invoice;
use Greenter\Model\Sale\Legend;
use Greenter\Model\Sale\SaleDetail;

$invoice = new Invoice();
$invoice->setTipoOperacion('0101')
    ->setTipoDoc('01')
    ->setSerie('F001')
    ->setCorrelativo('123')
    ->setFechaEmision(new \DateTime())
    ->setFormaPago(new FormaPagoContado())
    ->setMoneda('PEN')
    ->setCliente($this->getClient())
    ->setEmisor($this->getCompany())
    ->setTotalGravadas(180)
    ->setIgv(32.40)
    ->setTotalImpuestos(32.40)
    ->setValorVenta(180)
    ->setPrecioVenta(212.40)
    ->setTotal(212.40);

$detail = new SaleDetail();
$detail->setCodigo('P001')
    ->setUnidad('NIU')
    ->setDescripcion('PROD 1')
    ->setCantidad(2)
    ->setValorUnitario(100)
    ->setDescuentos([
        (new Charge())
            ->setCodigo('00') // Catalog. 53
            ->setBase(200)
            ->setFactor(0.10)
            ->setMonto(20)
    ])
    ->setValorVenta(180)
    ->setBaseIgv(180)
    ->setPorcentajeIgv(18)
    ->setIgv(32.40)
    ->setAfectacionIgv('10')
    ->setTotalImpuestos(32.40)
    ->setPrecioUnitario(106.3)
;

$invoice->setItems([$detail])
    ->setLeyendas([
        (new Legend())
            ->setCodigo('1000')
            ->setValor('SON DOSCIENTOS DOCE CON 40/100 SOLES')
    ]);
```