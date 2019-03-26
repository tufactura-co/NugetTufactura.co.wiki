> ### Se incluyen los métodos que permiten obtener la Imagen(.JPG) del código QR para ser agregado a la representación Gráfica(PDF) de la Factura Electrónica.
***

            //Obtenemos el arreglo de byte
            var imagen1 = tufactura.ObtenerImagenQr(facturaEmitida);

            //Guardamos la Imagen en disco y obtenemos la ruta de la imagen
            var imagen2 = tufactura.ObtenerImagenQr(facturaEmitida, @"C:\Temp\");

            //Obtenemos el MemoryStream de la Imagen JPG del QR de la factura.
            var imagen3 = tufactura.ObtenerImagenQr(facturaEmitida.FacturaGenerada.FactQRBase64);