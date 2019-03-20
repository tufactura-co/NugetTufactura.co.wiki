> ### EmitirFacturaAsync
Permite Emitir una factura de Venta según modelo 2242. Para poder emitir una factura de venta se debe crear primero el adquirente. 
***
* Para Emitir Una Factura Electrónica: 
<br>`TuFacturaco tufactura = new TuFacturaco(Usuario, Pass, Suscriptor, Ambientes.Habilitacion);`
<br>`FacturaVenta Factura = new FacturaVenta();`
<br>`var facturaEmitida = tufactura.EmitirFacturaAsync(Factura).Result;`
<br>En el proceso de Emisión de la factura Electrónica manejamos dos momentos: 
1. **Recepción de información:** Se almacena la información entregada por el obligado a facturar al  _micro servicio_ de **integrador**. Cuando Confirmamos la recepción de la información inicia  nuestra responsabilidad como proveedores autorizados de generar, emitir y notificar los documentos electrónicos. Cuando la información es confirmada, el Objeto `FacturaRecibida  ` en su propiedad `Estado` es igual a **true**. La información es almacenada sólo cuando ha pasado todas las validaciones quedando lista para la generación del XML. En este punto es donde se asigna el folio o número del documento.   
2. **Generación:** Se Consulta la información del documento electrónico, se generar el XML y se firma el documento por parte del _micro servicio_ de **Facturar**. Cuando El Documento es generado, el Objeto `FacturaGenerada` en su propiedad `Estado` es igual a **true**. En este momento el documento electrónico (Factura, Nota Débito/Crédito) contiene todas las propiedades y requisitos que trata el decreto 2242. La fecha y hora de este momento es la fecha del documento electrónico. Siendo esta fecha la fecha que tiene los efectos tributarios y de título Valor para las facturas.

Para obtener información detallada de los campos del objeto  [**_FacturaVenta_**](http://integradordemo.tufactura.co/Help/ResourceModel?modelName=FacturaVenta) [ir Ayuda API](http://integradordemo.tufactura.co/Help/ResourceModel?modelName=FacturaVenta)
> <br>Par ver un ejemplo del uso del objeto **FacturaVenta** ver el apartado [Utilidades](https://github.com/tufactura-co/NugetTufactura.co/wiki/Utilidades)

El método retorna un Objeto **_FacturaEmitida_** con las siguientes Propiedades:
<br>`FacturaRecibida` 
<br>`FacturaGenerada`
* FacturaRecibida:
<br>`string Consecutivo`
<br>`string FactId`
<br>`string NonceInterno`
<br>`string EstadoTrazabilidad`
<br>`bool Estado` 
* FacturaGenerada:
<br>`bool Estado`
<br>`string EstadoTrazabilidad`
<br>`string FactQRBase64`
<br>`string FactNombreArchivo`
<br>`string FactXMLBase64`
<br>`string FactPdfBase64`
<br>`string DocumentoEstado`
<br>`string Observacion`
<br>`DateTime? DocumentoCambio`
<br>`string NotaBase64`
<br>`string FacturaCufe`
<br>`string FacturaNumero`
<br>`string Suscriptor`
<br>`string NonceInterno`
<br>`string DocumentoTipo`
<br>`string FactId`
<br>`DateTime? DocumentoCreado`
<br>`string FacturaPrefijo`
***
La librería valida que los objetos utilizados cumplan con los requisitos mínimos ([Ver Validaciones](http://integradordemo.tufactura.co/Help/ResourceModel?modelName=FacturaVenta)) antes de enviar las informacíon al servicio. Si el Objeto tiene uno o varios errores, en el mensaje de la excepción se detallará cada uno   

> La clase se encuentra disponible en el apartado **[Modelo](https://github.com/tufactura-co/NugetTufactura.co/wiki/Modelo)**
<br> [Home](https://github.com/tufactura-co/NugetTufactura.co/wiki)
***

