En determinados casos, el observador puede enviar los datos de su estación utilizando el protocolo Ecowitt.

Esto es especialmente útil para estaciones especiales o autoconstruidas.

Endpoint: **https://api.ecowitt.net/api/v3/station/wxupdate/COD/APIkey**

Siendo:

* COD = El código de estación Meteoclimatic
* APIkey = La APIkey del observador/propietario de la estación.

Tipo de solicitud: POST

## Cabeceras del POST

En este caso no hay cabeceras en el POST

Esto está motivado por el protocolo Ecowitt, cuyas estaciones envían datos con dicho protocolo como POST pero no tienen espacio en sus consolas/pasarelas para indicar estos dos datos.

## Cuerpo del POST

Todos los datos meteorológicos irán en el cuerpo del POST e irán codificados en url-encode

## Datos meteorológicos del protocolo Ecowitt

|Clave|Explicación|Alternativa|Explicación|
|:--:|:--:|:--:|:--:|
|dateutc|En formato AAAA-MM-DD HH:MM.SS|
|tempf|Temperatura en Farenheit|tempc|Temperatura en Celsius|
|humidity|Humedad relativa del aire en %|
|baromrelin|Presión relativa en InHg|baromrelhpa|Presión relativa en hPa|
|baromabsin|Presión absoluta en InHg|baromabshpa|Presión Absoluta en hPa|
|winddir|Dirección del viento en grados sexagesimales azimutales|
|windspeedmph|Velocidad del viento en millas a la hora|windspeedkph|Velocidad del viento en kilómetros a la hora|
|windgustmph|Velocidad racha de viento en millas a la hora|windgustkph|Velocidad de racha de viento en kilómetros a la hora|
|maxdailygust|Máxima racha de viento del día en millas por hora|maxdailygustkph|Máxima racha de viento del día en kilómetros por hora
|solarradiation|Radiación solar en W/metro cuadrado|
|uv|Índice de radiación UV|
|dailyrainin|Precipitación acumulada en el día actual en pulgadas|dailyrainmm|Precipitación acumulada en el día actual en milímetros|
|monthlyrainin|Precipitación acumulada en el mes actual en pulgadas|monthlyrainmm|Precipitación acumulada en el mes actual en milímetros|
|yearlyrainin|Precipitación acumulada en el año actual en pulgadas|yearlyrainmm|Precipitación acumulada en el año actual en milímetros|


Los separadores decimales podrán ser el punto o la coma indiferentemente.

La dirección del viento puede ser informada con los puntos cardiles: N, NE, NNE, etc, etc, pero es preferible el envío de grados azimutales

### IMPORTANTE: Las estaciones Ecowitt ya tienen integrado esta API en su firmware. Solo tendrás que rellenar los datos en la APP WSView+ o en la APP Ecowitt tal como se indica en la sección de la configuración de la estación en Meteoclimatic, en la pestaña API, protocolo Ecowitt.