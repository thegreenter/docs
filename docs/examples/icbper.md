# Factura con ICBPER

> Las lineas resaltadas son propias de este modelo de factura.

## Código

```php hl_lines="20 55 56"
<?php
use Greenter\Model\Sale\FormaPagos\FormaPagoContado;
use Greenter\Model\Sale\Invoice;
use Greenter\Model\Sale\Legend;
use Greenter\Model\Sale\SaleDetail;

$invoice = new Invoice();
$invoice
    ->setTipoOperacion('0101')
    ->setTipoDoc('01')
    ->setSerie('F001')
    ->setCorrelativo('129')
    ->setFechaEmision(new \DateTime())
    ->setFormaPago(new FormaPagoContado())
    ->setMoneda('PEN')
    ->setCliente($this->getClient())
    ->setEmisor($this->getCompany())
    ->setTotalGravadas(200.20)
    ->setIgv(36.04)
    ->setIcbper(0.80)
    ->setTotalImpuestos(36.84)
    ->setValorVenta(200.20)
    ->setPrecioVenta(237.04)
    ->setRedondeo(0.04)
    ->setTotal(237);

$detail = new SaleDetail();
$detail
    ->setCodigo('P001')
    ->setUnidad('NIU')
    ->setCantidad(2)
    ->setDescripcion('PRODUCTO 1')
    ->setBaseIgv(200.00)
    ->setPorcentajeIgv(18.0)
    ->setIgv(36)
    ->setTotalImpuestos(36)
    ->setAfectacionIgv('10')
    ->setValorVenta(200)
    ->setValorUnitario(100)
    ->setPrecioUnitario(118);

$detailBolsa = new SaleDetail();
$detailBolsa
    ->setCodigo('P002')
    ->setUnidad('NIU')
    ->setCantidad(4)
    ->setDescripcion('BOLSA DE PLASTICO')
    ->setValorUnitario(0.05)
    ->setPrecioUnitario(0.059)
    ->setValorVenta(0.20)
    ->setAfectacionIgv('10')
    ->setBaseIgv(0.20)
    ->setPorcentajeIgv(18.0)
    ->setIgv(0.04)
    ->setIcbper(0.80) // (cantidad)*(factor ICBPER)
    ->setFactorIcbper(0.20)
    ->setTotalImpuestos(0.84)
;

$invoice->setItems([$detail, $detailBolsa])
    ->setLeyendas([
        (new Legend())
            ->setCodigo('1000')
            ->setValor('SON DOSCIENTOS TREINTA Y SIETE CON 00/100 SOLES')
    ]);
```


## Factor ICBPER

Desde la versión 5.5, `factorIcbper` tiene por defecto el valor vigente (`0.50`). El ejemplo indica `0.20`, el factor del
año 2020.

La cuantía del impuesto al consumo de las bolsas de plástico es gradual y se aplica por la adquisición unitaria de bolsas de plástico, de acuerdo con el siguiente cronograma: 

Monto   | Año   |
--------|-------|
S/ 0.10 | 2019  |
S/ 0.20 | 2020  |
S/ 0.30 | 2021  |
S/ 0.40 | 2022  |
S/ 0.50 | 2023+ |
