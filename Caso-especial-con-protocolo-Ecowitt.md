En determinados casos, el observador puede enviar los datos de su estación utilizando el protocolo Ecowitt.

Esto es especialmente útil, no solo para las estaciones Ecowitt, sino para aquellas estaciones especiales o autoconstruidas.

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
|dateutc| En formato AAAA-MM-DD HH:MM.SS|
|tempinf| Temperatura en Farenheit|tempinc|Temperatura en Celsius|

    [humidityin] => 54
    [baromrelin] => 29.985
    [baromabsin] => 29.521
    [tempf] => 68.18
    [humidity] => 90
    [vpd] => 0.069
    [winddir] => 236
    [winddir_avg10m] => 89
    [windspeedmph] => 0.00
    [windgustmph] => 0.00
    [maxdailygust] => 13.65
    [solarradiation] => 5.22
    [uv] => 0
    [rainratein] => 0.000
    [eventrainin] => 3.390
    [hourlyrainin] => 0.000
    [last24hrainin] => 3.390
    [dailyrainin] => 3.390
    [weeklyrainin] => 3.390
    [monthlyrainin] => 3.657
    [yearlyrainin] => 25.539
    [totalrainin] => 25.539
    [temp1f] => 74.48
    [humidity1] => 56
    [temp3f] => 73.40
    [humidity3] => 59
    [soil_ec_hum1] => 58
    [soil_ec_hum_ad1] => 1117
    [soil_ec_temp1] => 75.56
    [soil_ec1] => 610
    [soil_ec_ad1] => 593
    [console_batt] => 4.41
    [wh65batt] => 0
    [batt1] => 0
    [batt3] => 0
    [soil_ec_batt1] => 1.54
    [freq] => 868M
    [model] => WS3900A
    [interval] => 60

Los separadores decimales podrán ser el punto o la coma indiferentemente.