En determinados casos, el observador puede enviar los datos de su estación utilizando el protocolo Ecowitt.

Esto es especialmente útil, no solo para las estaciones Ecowitt, sino para aquellas estaciones especiales o autoconstruidas.

Endpoint: **https://api.ecowitt.net/api/v3/station/wxupdate/COD/APIkey**

Siendo:

> COD = El código de estación Meteoclimatic
> APIkey = La APIkey del observador/propietario de la estación.

Tipo de solicitud: POST

## Cabeceras del POST

En este caso no hay cabeceras en el POST

Esto está motivado por el protocolo Ecowitt, cuyas estaciones envían datos con dicho protocolo como POST pero no tienen espacio en sus consolas/pasarelas para indicar estos dos datos.

## Cuerpo del POST

Todos los datos meteorológicos irán en el cuerpo del POST e irán codificados en url-encode


