> ### EmitirNotasAsync
Permite Emitir una Nota Débito/Crédito De Venta según modelo 2242. Las notas electrónicas deben ser generadas solo para las Facturas Procesadas por www.Tufactura.co. 
***
* Para Emitir Una Nota Débito/Crédito Electrónica: 
<br>`TuFacturaco tufactura = new TuFacturaco(Usuario, Pass, Suscriptor, Ambientes.Habilitacion);`
<br>`NotaVenta NotaCredito = new NotaVenta();`
<br>`var notaCreditoEmitida = tufactura.EmitirNotasAsync(NotaCredito).Result;`
<br>En el proceso de Emisión de la Nota Electrónica manejamos dos momentos: 
1. **Recepción de información:** Se almacena la información entregada por el obligado a facturar al  _micro servicio_ de **integrador**. Cuando Confirmamos la recepción de la información inicia  nuestra responsabilidad como proveedores autorizados de generar, emitir y notificar los documentos electrónicos. Cuando la información es confirmada, el Objeto `FacturaRecibida  ` en su propiedad `Estado` es igual a **true**. La información es almacenada sólo cuando ha pasado todas las validaciones quedando lista para la generación del XML. En este punto es donde se asigna el folio o número del documento.   
2. **Generación:** Se Consulta la información del documento electrónico, se generar el XML y se firma el documento por parte del _micro servicio_ de **Facturar**. Cuando El Documento es generado, el Objeto `FacturaGenerada` en su propiedad `Estado` es igual a **true**. En este momento el documento electrónico (Factura, Nota Débito/Crédito) contiene todas las propiedades y requisitos que trata el decreto 2242. La fecha y hora de este momento es la fecha del documento electrónico. Siendo esta fecha la fecha que tiene los efectos tributarios y de título Valor para las facturas.

Para obtener información detallada de los campos del objeto  [**_NotaVenta_**](http://integradordemo.tufactura.co/Help/ResourceModel?modelName=NotaVenta) [ir Ayuda API](http://integradordemo.tufactura.co/Help/ResourceModel?modelName=NotaVenta)
> <br>Par ver un ejemplo del uso del objeto **NotaVenta** ver el apartado [Utilidades](https://github.com/tufactura-co/NugetTufactura.co/wiki/Utilidades)

El método retorna un Objeto **_NotaEmitida_** con las siguientes Propiedades:
<br>`NotaRecibida NotaRecibida` 
<br>`NotaGenerada NotaGenerada`
* NotaRecibida:
<br>`string NotaId`
<br>`string NottId`
<br>`string NotaConsecutivo`
<br>`string Nonce`
<br>`string EstadoTrazabilidad`
<br>`bool Estado`
<br>`string Observacion` 
* NotaGenerada:
<br>`string NotaId`
<br>`string DocumentoTipo`
<br>`string NonceInterno`
<br>`string Suscriptor`
<br>`string NotaNumero`
<br>`string FacturaNumero`
<br>`string FacturaCufe`
<br>`DateTime DocumentoCreado`
<br>`DateTime DocumentoCambio`
<br>`string DocumentoEstado`
<br>`string EstadoTrazabilidad`
<br>`bool Estado`
<br>`string Observacion`
<br>`string NotaPrefijo`
***
La librería valida que los objetos utilizados cumplan con los requisitos mínimos ([Ver Validaciones](http://integradordemo.tufactura.co/Help/ResourceModel?modelName=FacturaVenta)) antes de enviar las informacíon al servicio. Si el Objeto tiene uno o varios errores, en el mensaje de la excepción se detallará cada uno   

> La clase se encuentra disponible en el apartado **[Modelo](https://github.com/tufactura-co/NugetTufactura.co/wiki/Modelo)**
<br> [Home](https://github.com/tufactura-co/NugetTufactura.co/wiki)
***

