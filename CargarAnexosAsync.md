Permite Cargar todo tipo de Anexos(PDF, ZIP, XLSX, MP3, MP4 etc) a las Facturas o Notas Débito/Crédito. Un anexo es una lista de adjuntos, los cuales pueden ser cargados en diferentes momentos del proceso. El método por cada llamado permite un máximo de 10MB, no hay limite en el número de adjuntos contenidos en la lista. Se requiere el FactId o NotaId retornado respectivamente por los Métodos `EmitirFacturaAsync` y `EmitirNotasAsync`.
***
* Para cargar anexos a una Factura o Nota Débito/Crédito: 
<br>`TuFacturaco tufactura = new TuFacturaco(Usuario, Pass, Suscriptor, Ambientes.Habilitacion);`
<br>`var AnexosFactura = tufactura.CargarAnexosAsync(facturaEmitida.FacturaGenerada.FactId, Adjuntos).Result;`
***
El método `CargarAnexosAsync` Recibe una `List<AdjuntoInput>` la cual puede ser generada con el método utilitario  **GenerarAdjunto** en el apartado  [Utilidades](https://github.com/tufactura-co/NugetTufactura.co/wiki/Utilidades).

> Los Adjuntos en nuestra plataforma están clasificados en tres tipos:
> 1. **TipoAdjunto.Representacion**: Este tipo de adjunto es usado para cargar la representación gráfica (PDF) de la Factura o nota Débito/Crédito. Este adjunto es enviado en el correo electrónico o mensaje de WhatsApp de notificación de la Factura o Nota Débito/Crédito. Solo se puede cargar este tipo de adjunto si el documento Electrónico no ha sido notificado al Adquirente. Se tomará el archivo más reciente en caso de haber cargado varios adjuntos de este tipo.
> 2. **TipoAdjunto.AdjuntoCorreo**: Son adjuntos que se incluirán en el correo de notificación de la Factura o nota Débito/Crédito. Se recomienda subirlos junto con los adjuntos **TipoAdjunto.Representacion** en la misma carga de Anexos. Es posible que si se carga primero los adjuntos **TipoAdjunto.Representacion** y luego los **TipoAdjunto.AdjuntoCorreo** el **`Micro Servicio Notificar`** realice la notificación del documento cuando  identifique que existe las representación Gráfica del documento, impidiendo la carga de este tipo de Adjunto. 
> 3. **TipoAdjunto.AdjuntoPortal**: Los adjuntos de este tipo son aquellos que solo van ha estar disponibles para ser descargados en el [Portal Web](http://portal.tufactura.co/) del obligado o del adquiriente. este tipo de adjuntos pueden ser cargados antes de que el documento electrónico sea: Auto aprobado, aprobado o rechazado.

> Todos los adjuntos quedan disponibles para su descarga en el [Portal Web](http://portal.tufactura.co/).
> los Adjuntos tipo **TipoAdjunto.AdjuntoCorreo** y **TipoAdjunto.AdjuntoPortal** Generan Costos Adicionales


El método retorna un Objeto **AnexoCargado** con las siguientes Propiedades: 
* **AnexoCargado:**
<br>` string DocId`
<br>` bool Estdo`
<br>` string EstadoDocumento`
<br>` int AdjuntosNotificadosCargados` **`TipoAdjunto.AdjuntoCorreo`**
<br>` int AdjuntosCargados`  **`TipoAdjunto.AdjuntoPortal`** 
<br>` int AdjuntosNotificadosTotales`
<br>` int AdjuntosTotales`
<br>` string Observacion`

  

> La clase se encuentra disponible en el apartado **[Modelo](https://github.com/tufactura-co/NugetTufactura.co/wiki/Modelo)**
<br> [Home](https://github.com/tufactura-co/NugetTufactura.co/wiki)
***

