# Factura con Percepción

> Las lineas resaltadas son propias de este modelo de factura.

## Código

```php hl_lines="9 24-30 54 55"
<?php
use Greenter\Model\Sale\FormaPagos\FormaPagoContado;
use Greenter\Model\Sale\Invoice;
use Greenter\Model\Sale\Legend;
use Greenter\Model\Sale\SaleDetail;
use Greenter\Model\Sale\SalePerception;

$invoice = new Invoice();
$invoice->setTipoOperacion('2001') // Percepciones
    ->setTipoDoc('01')
    ->setSerie('F001')
    ->setCorrelativo('123')
    ->setFechaEmision(new \DateTime())
    ->setFormaPago(new FormaPagoContado())
    ->setMoneda('PEN')
    ->setCliente($this->getClient())
    ->setEmisor($this->getCompany())
    ->setTotalGravadas(200)
    ->setIgv(36)
    ->setTotalImpuestos(36)
    ->setValorVenta(200)
    ->setPrecioVenta(236)
    ->setTotal(236)
    ->setPercepcion((new SalePerception())
        ->setRegimen('51')
        ->setTasa(0.02)
        ->setBase(200)
        ->setMonto(4.00)
        ->setTotal(204.00)
    )
    ->setOtrosCargos(4.00);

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
            ->setValor('SON DOSCIENTOS TREINTA Y SEIS CON 00/100 SOLES'),
        (new Legend())
            ->setCodigo('2000')
            ->setValor('COMPROBANTE DE PERCEPCIÓN')
    ]);
```
