> ### Se incluyen algunos métodos que hacen uso de las clases del modelo y simulan la carga de datos en dichos Objetos.
***
* **Clase Persona:**
<br>`Persona Tercero = new Persona();`
<br>`//simulamos datos del tercero`
<br>`Tercero = ObetenerPersona();`
* **ObetenerPersona();**
<br>` static private Persona ObetenerPersona()`
<br>`        {`
<br>`            Persona Tercero = new Persona();`
<br>`            Tercero.TipoPersona = 3;`
<br>`            Tercero.Documento = 123;`
<br>`            Tercero.PDireccion = "Cra 63 ";`
<br>`            Tercero.PEmail = "correouno@gmail.com;otrocorreo@otro.com";`
<br>`            Tercero.PTelefono = 4444;`
<br>`            Tercero.DCodigoDocumento = "31";`
<br>`            Tercero.RCodigoTributario = 0;`
<br>`            Tercero.JRazonSocial = "INDUSTRIA COLOMBIANA";`
<br>`            Tercero.DNombreDepartamento = "ANTIOQUIA";`
<br>`            Tercero.CNombreCiudad = "MEDELLIN";`
<br>`            Tercero.CodigoPais = "CO";`
<br>`            Tercero.PersReferencia1 = "Zona 1";`
<br>`            Tercero.PersReferencia2 = "Aasesor 12145";`
<br>`            Tercero.PersReferencia3 = "Ruta 20";`
<br>`            return Tercero;`
<br>`        }`

* [Ver Persona.cs](https://github.com/tufactura-co/NugetTufactura.co/blob/6e1f2b3d7171b7e978de9c975be3ce9a9482269c/Modelo/Persona.cs)
* [Ver Clase](http://integradordemo.tufactura.co/Help/ResourceModel?modelName=Persona)
***
* **Clase FacturaVenta**
<br>`FacturaVenta Factura = new FacturaVenta();`
<br>`/// simulamos datos de Factura`
<br>`Factura = ObtenerFacturaVenta();`
* **ObtenerFacturaVenta();**


<br>`static private FacturaVenta ObtenerFacturaVenta()`
<br>`        {`
<br>`            FacturaVenta Factura = new FacturaVenta();`
<br>`            Cabecera CabeceraFactura = new Cabecera();`

           CabeceraFactura.DocumentoReferencia10 = Guid.NewGuid().ToString(); 
            CabeceraFactura.Subtotal = 457500;
            CabeceraFactura.Base = 456500;
            CabeceraFactura.Descuentos = 0;
            CabeceraFactura.Abonos = 0;
            CabeceraFactura.Cargos = 0;
            CabeceraFactura.ImpuestosRetenidos = 0;
            CabeceraFactura.Total= 543080;
            CabeceraFactura.CodigoMonedaFactura = "COP";
            CabeceraFactura.CodigoEstablecimiento = "E-11";
            CabeceraFactura.Documento = 89090;
            CabeceraFactura.TiempoEsperaEmision = 0;
            CabeceraFactura.TipoFactura = "V";
            CabeceraFactura.NumeroResolucion = "9000000106802688";

            Observaciones Observacion= new Observaciones();
            Observacion.Lista.Add("Observacion 1");
            Observacion.Lista.Add("Observacion 2");
            Observacion.Lista.Add("Observacion 3");

            List<Item> DetalleFactura = new List<Item>();

            DetalleFactura.Add(new Item
            {
                IdItems = "1",
                Cantidad = 10,
                Descripcion = "Pqtes de Lana Roja",
                EanUpc = "931804231236",
                Presentacion = "Docena",
                Referencia = "RTF15B20",
                ValorUnitario = 100,
                SubTotal = 1000,
                ValorTotal = 1000
            });
            DetalleFactura.Add(new Item
            {
                IdItems = "2",
                Cantidad = 1,
                Descripcion = "Smart Phone samsung",
                EanUpc = "931804231236",
                Presentacion = "Unidad",
                Referencia = "Galaxy S10+",
                ValorUnitario = 450000,
                Serial="39000000014521",
                SubTotal = 450000,
                ValorTotal = 450000
            });
            DetalleFactura.Add(new Item
            {
                IdItems = "3",
                Cantidad = 1,
                Descripcion = "Cubeta x 30 huevos",              
                Presentacion = "Panal",
                Referencia = "HAA30",
                ValorUnitario = 6500,           
                SubTotal = 6500,
                ValorTotal = 6500
            });

            List<ItmsImpuesto> Impuestos = new List<ItmsImpuesto>();

            Impuestos.Add(new ItmsImpuesto
            {
                IdItems = "1",
                CodigoImpuesto="01",
                BaseImpuesto=450000,
                TarifaImpuesto="19",
                ValorImpuesto=85500
            });
            Impuestos.Add(new ItmsImpuesto
            {
                IdItems = "2",
                CodigoImpuesto = "01",
                BaseImpuesto = 1000,
                TarifaImpuesto = "8",
                ValorImpuesto = 80
            });

            Factura.Cabecera = CabeceraFactura;
            Factura.Observaciones = Observacion;
            Factura.Items = DetalleFactura;
            Factura.ItmsImpuestos = Impuestos;
            return Factura;

        }
* [Ver FacturaVenta.cs](https://github.com/tufactura-co/NugetTufactura.co/blob/master/Modelo/FacturaVenta.cs)
* [Ver Clase](http://integradordemo.tufactura.co/Help/ResourceModel?modelName=FacturaVenta)
***
* **Clase NotaVenta**
<br>`NotaVenta NotaCredito = new NotaVenta();`
<br>`//Simulamos los datos de la Nota`
<br>`NotaCredito = ObtenerNotaVenta(facturaEmitida);`
* **ObtenerNotaVenta(facturaEmitida);**

<br>`static private NotaVenta ObtenerNotaVenta(FacturaEmitida facturaaplicar)`
<br>`  {`
<br>`            NotaVenta Nota = new NotaVenta();` 
<br>`            CabeceraNota CabeceraNota = new CabeceraNota();` 

            CabeceraNota.DocumentoReferencia1 = Guid.NewGuid().ToString();
            CabeceraNota.DocumentoReferencia2 = null;
            CabeceraNota.DocumentoReferencia3 = null;
            CabeceraNota.DocumentoReferencia4 = null;
            CabeceraNota.NotaTipo = "C";
            CabeceraNota.Subtotal = 520;
            CabeceraNota.Base = 468;
            CabeceraNota.Descuentos = 52;
            CabeceraNota.Abonos = 0;
            CabeceraNota.Cargos = 1710077;
            CabeceraNota.ImpuestosRetenidos = 11.7M;
            CabeceraNota.Total = 545.22M;
            CabeceraNota.NumeroResolucionNota = null;
            CabeceraNota.ConsecutivoFactura = facturaaplicar.FacturaGenerada.FacturaNumero;
            CabeceraNota.CodigoMonedaNota = "USD";
            CabeceraNota.CodigoEstablecimiento = "E-02";
            CabeceraNota.TiempoEsperaEmision = 0;
            CabeceraNota.CodigoNotificacionAdicional = "";
            CabeceraNota.CodigoConceptoNota = "2";
            CabeceraNota.TotalCop = 1710077;         
            

            Observaciones Observacion = new Observaciones();
            Observacion.Lista.Add("Observacion 1");
            Observacion.Lista.Add("Observacion 2");
            Observacion.Lista.Add("Observacion 3");

            List<ItemNota> DetalleNota = new List<ItemNota>();

            DetalleNota.Add(new ItemNota
            {
                IdItems = "1",
                Cantidad = 10,
                Descripcion = "Pqtes de Lana Roja",
                EanUpc = "931804231236",
                Presentacion = "Docena",
                Referencia = "RTF15B20",
                ValorUnitario = 100,
                SubTotal = 1000,
                ValorTotal = 1000
            });
            DetalleNota.Add(new ItemNota
            {
                IdItems = "2",
                Cantidad = 1,
                Descripcion = "Smart Phone samsung",
                EanUpc = "931804231236",
                Presentacion = "Unidad",
                Referencia = "Galaxy S10+",
                ValorUnitario = 450000,
                Serial = "39000000014521",
                SubTotal = 450000,
                ValorTotal = 450000
            });
            DetalleNota.Add(new ItemNota
            {
                IdItems = "3",
                Cantidad = 1,
                Descripcion = "Cubeta x 30 huevos",
                Presentacion = "Panal",
                Referencia = "HAA30",
                ValorUnitario = 6500,
                SubTotal = 6500,
                ValorTotal = 6500
            });

            List<ItmsImpuesto> Impuestos = new List<ItmsImpuesto>();

            Impuestos.Add(new ItmsImpuesto
            {
                IdItems = "1",
                CodigoImpuesto = "01",
                BaseImpuesto = 450000,
                TarifaImpuesto = "19",
                ValorImpuesto = 85500
            });
            Impuestos.Add(new ItmsImpuesto
            {
                IdItems = "2",
                CodigoImpuesto = "01",
                BaseImpuesto = 1000,
                TarifaImpuesto = "8",
                ValorImpuesto = 80
            });

            Nota.Cabecera = CabeceraNota;
            Nota.Observaciones = Observacion;
            Nota.Items = DetalleNota;
            Nota.ItmsImpuestos = Impuestos;
            return Nota;

       }

* [Ver NotaVenta.cs](https://github.com/tufactura-co/NugetTufactura.co/blob/master/Modelo/NotaVenta.cs)
* [Ver Clase](http://integradordemo.tufactura.co/Help/ResourceModel?modelName=NotaVenta)
***
* **`List<AdjuntoInput>`**
<br>`List<AdjuntoInput> Adjuntos = new List<AdjuntoInput>();`
<br>`//simulamos los adjuntos a cargar como anexos`
<br>`Adjuntos =ObtenerAdjuntos(tufactura);`
* **ObtenerAdjuntos(tufactura);**
<br>`static private List<AdjuntoInput> ObtenerAdjuntos(TuFacturaco tufactura)`
<br>`{`

<br>   _//El método tiene sobrecargas para recibir un Stream o MemoryStream_
<br>  _/*tufactura.GenerarAdjunto(Stream stream, TipoAdjunto tipo, string NombreArchivo)_
<br>  _tufactura.GenerarAdjunto(MemoryStream memoryStream, TipoAdjunto tipo, string NombreArchivo)*/_

<br>`  List<AdjuntoInput> Adjuntos = new List<AdjuntoInput>();`
<br>`       var archivo = tufactura.GenerarAdjunto(@"C:\Temp\02_nov._2018_10_57_4.pdf", TipoAdjunto.Representacion);`
<br>`       Adjuntos.Add(archivo);`
<br>`       archivo = tufactura.GenerarAdjunto(@"C:\Temp\face_f081102337100000005CF.zip", TipoAdjunto.AdjuntoCorreo);`
<br>`       Adjuntos.Add(archivo);`
<br>`       archivo = tufactura.GenerarAdjunto(@"C:\Temp\Reporte-811023371.xlsx", TipoAdjunto.AdjuntoCorreo);`
<br>`       Adjuntos.Add(archivo);`
<br>`       archivo = tufactura.GenerarAdjunto(@"C:\Temp\Braveheart Remix [Tiesto].mp3", TipoAdjunto.AdjuntoPortal);`
<br>`       Adjuntos.Add(archivo);`
<br>`       archivo = tufactura.GenerarAdjunto(@"C:\Temp\ImpresionFinal.mp4", TipoAdjunto.AdjuntoPortal);`
<br>`       Adjuntos.Add(archivo);`
<br>`       return Adjuntos;`
<br>`      }`

* [Ver NotaVenta.cs](https://github.com/tufactura-co/NugetTufactura.co/blob/master/Modelo/NotaVenta.cs)
* [Ver AdjuntoInput](http://integradordemo.tufactura.co/Help/ResourceModel?modelName=AdjuntoInput)
***         

### [**Ver todos los .cs**](https://github.com/tufactura-co/NugetTufactura.co/tree/6e1f2b3d7171b7e978de9c975be3ce9a9482269c/Modelo)