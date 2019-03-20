> ### ConsultarTrazabilidadNotaAsync
Permite Consultar el último estado y todo el histórico de trazabilidad de la Nota Débito/Crédito. Se requiere el NotaId retornado por el Método `EmitirNotasAsync`.
***
* Para Consultar la Trazabilidad de una Nota Débito/Crédito: 
<br>`TuFacturaco tufactura = new TuFacturaco(Usuario, Pass, Suscriptor, Ambientes.Habilitacion);`
<br>`var TrazaNota = tufactura.ConsultarTrazabilidadNotaAsync(notaCreditoEmitida.NotaGenerada.NotaId).Result;`
***
El método retorna un Objeto **_NotaTraza_** con las siguientes Propiedades: 
* **NotaTraza:**
<br>`string FactId`
<br>`string NotaId`
<br>`DateTime? NotaFechaRecibida`
<br>`DateTime? NotaFecha`
<br>`string NotaNumero`
<br>`long TrazaCodigo`
<br>`string TrazaNombre`
<br>`string TrazaDescripcion`
<br>`long NotauraResolucion`
<br>`DateTime? NotaFechaRechazoAceptacion`
<br>`string NotaMotivoRechazo`
<br>`long Tercero`
<br>`DateTime? NotaFechaCambio`
<br>`string NotaReferencia1`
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

