# Factura Gratuita

> Las lineas resaltadas son propias de este modelo de factura.

## Código

```php hl_lines="18 19 31 36 44 45"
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
    ->setCorrelativo('123')
    ->setFechaEmision(new \DateTime())
    ->setFormaPago(new FormaPagoContado())
    ->setMoneda('PEN')
    ->setCliente($this->getClient())
    ->setEmisor($this->getCompany())
    ->setTotalGratuitas(200)
    ->setIgvGratuitas(36)
    ->setTotalImpuestos(0)
    ->setValorVenta(0)
    ->setPrecioVenta(0)
    ->setTotal(0);

$detail = new SaleDetail();
$detail->setCodigo('P001')
    ->setUnidad('NIU')
    ->setDescripcion('PROD 1')
    ->setCantidad(2)
    ->setValorUnitario(0)
    ->setValorGratuito(100)
    ->setValorVenta(200)
    ->setBaseIgv(200)
    ->setPorcentajeIgv(18)
    ->setIgv(36)
    ->setAfectacionIgv('11')
    ->setTotalImpuestos(36)
    ->setPrecioUnitario(0)
;

$invoice->setItems([$detail])
    ->setLeyendas([
        (new Legend())
            ->setCodigo('1002')
            ->setValor('TRANSFERENCIA GRATUITA DE UN BIEN Y/O SERVICIO PRESTADO GRATUITAMENTE')
    ]);
```