> ### EstadoAsync:
Permite consultar el estado de los microservicios: Integración y Facturación. Adicionalmente retorna la información del Suscriptor(Obligado a Facturar) e información de las resoluciones de facturación asignadas al suscriptor.
***
* Para Conocer El estado
<br>`TuFacturaco tufactura = new TuFacturaco(Usuario, Pass, Suscriptor, Ambientes.Habilitacion);`
<br>`var resul = tufactura.EstadoAsync().Result;`
***
* La respuesta del método es un objeto de tipo _Suscriptor_ con las siguientes propiedades:
<br>`string ServicioIntegrador`
<br>`string GenerarPdf`
<br>`string CodigoArea`
<br>`string CodigoPais`
<br>`string Ciudad`
<br>`string CodigoCiudad`
<br>`string Departamento`
<br>`string ServicioFacturar`
<br>`string CodigoDepartamento`
<br>`string Id`
<br>`string Div`
<br>`string Documento`
<br>`string NombreComercial`
<br>`string RazonSocial`
<br>`string CodigoTipo`
<br>`string Tipo`
<br>`string Direccion`
<br>`List<Resoluciones> Resoluciones`
***
* _Resoluciones_ es una lista con las siguientes propiedades:
<br>`long ResolucionNumero`
<br>`string ResolucionFecha`
<br>`string ResolucionPrefijo`
<br>`int ReslucionDesde`
<br>`int ReslucionHasta`
<br>`int ResolucionActual`
<br>`string ResolucionFechaDesde`
<br>`string ReslucionFechaHasta`
<br>`string ResolucionTipo`
***
> La clase se encuentra disponible en el apartado **[Modelo](https://github.com/tufactura-co/NugetTufactura.co/wiki/Modelo)**
<br> [Home](https://github.com/tufactura-co/NugetTufactura.co/wiki)
***
