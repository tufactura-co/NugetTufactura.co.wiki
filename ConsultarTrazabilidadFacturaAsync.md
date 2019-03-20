> ### ConsultarTrazabilidadFacturaAsync
Permite Consultar el último estado y todo el histórico de trazabilidad de la factura. Se requiere el FactId retornado por el Método `EmitirFacturaAsync`.
***
* Para Consultar la Trazabilidad de una Factura: 
<br>`TuFacturaco tufactura = new TuFacturaco(Usuario, Pass, Suscriptor, Ambientes.Habilitacion);`
<br>`var TrazaFactura = tufactura.ConsultarTrazabilidadFacturaAsync(facturaEmitida.FacturaGenerada.FactId).Result;`
***
El método retorna un Objeto **_FacturaTraza_** con las siguientes Propiedades: 
* **FacturaTraza:**
<br>`string FactId`
<br>`DateTime? FacturaFechaRecibida`
<br>`DateTime? FacturaFecha`
<br>`string FacturaNumero`
<br>`long TrazaCodigo`
<br>`string TrazaNombre`
<br>`string TrazaDescripcion`
<br>`long FacturaResolucion`
<br>`DateTime? FacturaFechaRechazoAceptacion`
<br>`string FacturaMotivoRechazo`
<br>`long Tercero`
<br>`DateTime? FacturaFechaCambio`
<br>`string FacturaReferencia10`
<br>`List<FacturaTrazabilidad> FacturaTrazabilidad`
* **FacturaTrazabilidad** Retorna una lista con las siguientes propiedades:
<br>`DateTime? FechaTrazabilidad`
<br>`long CodigoTrazabilidad`
<br>`string NombreTrazabilidad`
<br>`string DescripcionTrazabilidad`
<br>`string NonceClienteTrazabilidad`

  

> La clase se encuentra disponible en el apartado **[Modelo](https://github.com/tufactura-co/NugetTufactura.co/wiki/Modelo)**
<br> [Home](https://github.com/tufactura-co/NugetTufactura.co/wiki)
***

