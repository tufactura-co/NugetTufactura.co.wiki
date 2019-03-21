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

### [**Ver todos los .cs**](https://github.com/tufactura-co/NugetTufactura.co/tree/6e1f2b3d7171b7e978de9c975be3ce9a9482269c/Modelo)