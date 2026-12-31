# Factura con Detracciones

> Las lineas resaltadas son propias de este modelo de factura.

## Código

```php hl_lines="10 27-34 58 59"
<?php
use Greenter\Model\Sale\Detraction;
use Greenter\Model\Sale\FormaPagos\FormaPagoContado;
use Greenter\Model\Sale\Invoice;
use Greenter\Model\Sale\Legend;
use Greenter\Model\Sale\SaleDetail;

$invoice = new Invoice();
$invoice
    ->setTipoOperacion('1001') // Catalogo 51: Detracción
    ->setTipoDoc('01')
    ->setSerie('F001')
    ->setCorrelativo('127')
    ->setFechaEmision(new DateTime())
    ->setFormaPago(new FormaPagoContado())
    ->setMoneda('PEN')
    ->setCliente($this->getClient())
    ->setEmisor($this->getCompany())
    ->setTotalGravadas(800)
    ->setIgv(144)
    ->setTotalImpuestos(144)
    ->setValorVenta(800)
    ->setPrecioVenta(944)
    ->setTotal(944)
    ->setDetraccion(
    // MONEDA SIEMPRE EN SOLES
        (new Detraction())
            // Carnes y despojos comestibles
            ->setCodBien('014') // catalog. 54
            // Deposito en cuenta
            ->setMedioPago('001') // catalog. 59
            ->setCuenta('0004-3342343243')
            ->setPorcentaje(4.00)
            ->setMonto(37.76)
    );

$detail = new SaleDetail();
$detail->setCodigo('P001')
    ->setUnidad('ZZ')
    ->setDescripcion('PROD 1')
    ->setCantidad(4)
    ->setValorUnitario(200)
    ->setValorVenta(800)
    ->setBaseIgv(800)
    ->setPorcentajeIgv(18)
    ->setIgv(144)
    ->setAfectacionIgv('10') // Catalogo 07 - Gravado
    ->setTotalImpuestos(144)
    ->setPrecioUnitario(236)
;

$invoice->setItems([$detail])
    ->setLeyendas([
        (new Legend())
            ->setCodigo('1000')
            ->setValor('SON NOVECIENTOS CUARENTA Y CUATRO CON 00/100 SOLES'),
        (new Legend())
            ->setCodigo('2006')
            ->setValor('Operación sujeta a detracción')
    ]);

```