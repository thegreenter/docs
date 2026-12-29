# Factura con Deducción de Anticipos

> Las lineas resaltadas son propias de este modelo de factura.

## Código

```php hl_lines="23 24 25 26 27 28 29"
<?php
use Greenter\Model\Sale\Invoice;
use Greenter\Model\Sale\Legend;
use Greenter\Model\Sale\Prepayment;
use Greenter\Model\Sale\SaleDetail;

$invoice = new Invoice();
$invoice
    ->setTipoOperacion('0101')
    ->setTipoDoc('01')
    ->setSerie('F001')
    ->setCorrelativo('123')
    ->setFechaEmision(new \DateTime())
    ->setMoneda('PEN')
    ->setCliente($this->getClient())
    ->setEmisor($this->getCompany())
    ->setTotalGravadas(200)
    ->setIgv(36)
    ->setValorVenta(200)
    ->setTotalImpuestos(36)
    ->setPrecioVenta(236)
    ->setTotal(136) // Disminución por anticipo
    ->setAnticipos([
        (new Prepayment())
            ->setTipo('02') // catalog. 12
            ->setNumero('F001-111')
            ->setTotal(100)
    ])
    ->setTotalAnticipos(100);

$detail = new SaleDetail();
$detail->setCodigo('P001')
    ->setUnidad('NIU')
    ->setDescripcion('PROD 1')
    ->setCantidad(2)
    ->setValorUnitario(100)
    ->setValorVenta(200)
    ->setBaseIgv(200)
    ->setPorcentajeIgv(18)
    ->setIgv(36)
    ->setAfectacionIgv('10')
    ->setTotalImpuestos(36)
    ->setPrecioUnitario(118)
;

$invoice->setItems([$detail])
    ->setLeyendas([
        (new Legend())
            ->setCodigo('1000')
            ->setValor('SON CIENTO DIECIOCHO CON 00/100 SOLES')
    ]);
```