El observador puede enviar los datos de su estación.

Endpoint: **https://api.ecowitt.net/api/v3/station/wxupdate**

Tipo de solicitud: POST

## Cabeceras del POST

Solo es necesaria una cabecera en el POST

|Cabecera|Explicación|
|:---:|:---:|
|APIkey|APIkey del observador|propietario|

## Cuerpo del POST

Además de las variables a transmitir, como temperatura actual, humedad, etc, así como datos diarios, mensuales y anuales, **se enviará el código de estación Meteoclimatic**

El código de estación debe ir con el nombre stationcode

Si no se transmite correctamente el código de estación se puede recibir el error "missing stationcode"

Todos los datos del cuerpo irán codificados en url-encode


