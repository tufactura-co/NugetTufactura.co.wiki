> ### CrearActualizarPersonaAsync
Permite crear o actualizar el adquirente o tercero de la factura  de venta. Para poder emitir una factura de venta se debe crear primero el adquirente. Cuando el adquirente ya existe el método actualiza la información no sensible del adquirente.
***
* Para Crear o Actualizar el adquirente: 
<br>`TuFacturaco tufactura = new TuFacturaco(Usuario, Pass, Suscriptor, Ambientes.Habilitacion);`
<br>`Persona Tercero = new Persona();`
<br>`var persona =  tufactura.CrearActualizarPersonaAsync(Tercero).Result.Persona.FirstOrDefault();`

Para obtener información detallada de los campos del objeto  [**_Persona_**](http://integradordemo.tufactura.co/Help/ResourceModel?modelName=Persona) [ir Ayuda API](http://integradordemo.tufactura.co/Help/ResourceModel?modelName=Persona)
***
El método retorna un Objeto [**_Persona_**](http://integradordemo.tufactura.co/Help/ResourceModel?modelName=Persona) con la información almacenada en https://Tufactura.co. 

La librería valida que los objetos utilizados cumplan con los requisitos mínimos ([Ver Validaciones](http://integradordemo.tufactura.co/Help/ResourceModel?modelName=Persona)) antes de enviar las informacíon al servicio. Si el Objeto tiene uno o varios errores, en el mensaje de la excepción se detallará cada uno   

> La clase se encuentra disponible en el apartado **[Modelo](https://github.com/tufactura-co/NugetTufactura.co/wiki/Modelo)**
<br> [Home](https://github.com/tufactura-co/NugetTufactura.co/wiki)
***

