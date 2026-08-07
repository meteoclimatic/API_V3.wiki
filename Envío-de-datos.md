El observador puede enviar los datos de su estación.

Endpoint: **https://api.m11c.net/v3/station/wxupdate**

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

# Variables admitidas

<table>
<tr>
<th>Variable<th>Unidades<th>Rango<th>Actual<th>Máx.Diaria<th>Mín Diaria<th>Máx.Mensual<th>Mín.Mensual<th>Máx.Anual<th>Mín.Anual
<tr>
<tr><td>Temperatura<td>°C<td>-35 a +55°C<td>TMP<td>DHTM<td>DLTM<td>MHTM<td>MLTM<td>YHTM<td>YLTM</tr>
<tr><td>Humedad<td>% (int)<td>1 al 100%<td>HUM<td>DHHM<td>DLHM<td>MHHM<td>MLHM<td>YHHM<td>YLHM</tr>
<tr><td>Presión<td>hPa<td>700 a 1.060<td>BAR<td>DHBR<td>DLBR<td>MHBR<td>MLBR<td>YHBR<td>YLBR</tr>
<tr><td>Dirección Viento<td>° (int)<td>0 a 360<td>AZI</tr>
<tr><td>Velocidad Viento<td>kmh<td>0 a 250<td>WND<td>DGST<td><td>MGST<td><td>YGST</tr>
<tr><td>Precipitación<td>mm<td>0 a 9999<td>PCP<td>DPCP<td><td>MPCP<td><td>YPCP</tr>
<TR><TD>Radiación Solar<td>Wm<sup>2</sup> (int)<td>0 a 1.380<td>SUN<td>DSUN<td><td>MSUN<td><td>YSUN</tr>
<tr><td>Radiación UV<td>(int)<td>0 a 9999<td>UVI<td>DUVI<td><td>MUVI<td><td>YUVI</tr>
<tr><td>Partículas PM1<td>µg/m<sup>3</sup> (int)<td>0 a 500<td>PM1<td>DHPM1<td>DLPM1<td>MHPM1<td>MLPM1<td>YHPM1<td>YLPM1</tr>
<tr><td>Partículas PM2.5<td>µg/m<sup>3</sup> (int)<td>0 a 500<td>PM25<td>DHPM25<td>DLPM25<td>MHPM25<td>MLPM25<td>YHPM25<td>YLPM25</tr>
<tr><td>Partículas PM10<td>µg/m<sup>3</sup> (int)<td>0 a 500<td>PM10<td>DHPM10<td>DLPM10<td>MHPM10<td>MLPM10<td>YHPM10<td>YLPM10</tr>
<tr><td>Índice Calidad Aire<td><td><td>AQI<td>DHAQI<td>DLAQI<td>MHAQI<td>MLAQI<td>YHAQI<td>YLAQI</tr>
</table>

* (int) = Número entero