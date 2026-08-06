Actualmente hay 2 endpoint para consultar datos a la API V3 de Meteoclimatic:

* Datos actuales de una estación
* Datos de las últimas 24 horas de una estación

### IMPORTANTE: EL APIKEY DEBE SER EL DE UN USUARIO REGISTRADO, PERO NO TIENE QUE SER NECESARIAMENTE EL APIKEY DEL PROPIETARIO DE LA ESTACIÓN

# Consulta de los datos actuales de una estación

Con este endpoint, la API V3 nos facilitará los datos de la última actualización de una estación

Endpoint: **https://api.m11c.net/v3/station/currentdata?stationcode=XXXXXX**

Donde XXXXXX debe sustituirse por el código de estación en Meteoclimatic

**Admite los tipos de solicitud: POST y GET**

## POST

Solo es necesaria una cabecera en el POST

|Cabecera|Explicación|
|:---:|:---:|
|APIkey|APIkey del observador|propietario|

## GET

En el caso de enviar un QUERY GET el APIkey debe incluirse en el cuerpo del QUERY

`https://api.m11c.net/v3/station/currentdata?stationcode=XXXXXX&apikey=yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy`

## Respuesta

La respuesta se recibirá en formato JSON

<br><br>
`
{
    "status": 200,
    "error": false,
    "message": "OK",
    "data": {
        "ID": 3337,
        "stationCode": "M1950",
        "name": "Test GW2000",
        "coord_X": -3.00,
        "coord_Y": 40.00,
        "elevation": 622,
        "updated": "2026-04-29 16:29:23",
        "mainQuality": 0,
        "transitionalQuality": 0,
        "additionalQuality": 0,
        "meteor": "",
        "webcam": {
            "URL": "",
            "show": false
        },
        "robertsson": {
            "A": 771,
            "B": 32,
            "C": 182,
            "D": 16
        },
        "extra": {
            "sunrise": "2026-04-29T05:15:42+00:00",
            "sunset": "2026-04-29T19:07:10+00:00",
            "sunlength": "13 hrs. 51 min.",
            "forecast": "Estable (62 %)\u003Cbr \/\u003E\u003Ci class=\u0022bi bi-info-circle\u0022\u003E\u003C\/i\u003E Cambio de tiempo probable (65 %) Tendencia barométrica negativa"
        },
        "sensors": {
            "AQI": {
                "status": true,
                "quality": false,
                "params": null
            },
            "AZI": {
                "status": true,
                "quality": false,
                "params": null
            },
            "BAR": {
                "status": true,
                "quality": false,
                "params": {
                    "offset": 0
                }
            },
            "DAQI": {
                "status": true,
                "quality": false,
                "params": null
            },
            "DGST": {
                "status": true,
                "quality": false,
                "params": {
                    "units": "km\/h"
                }
            },
            "DHBR": {
                "status": true,
                "quality": false,
                "params": {
                    "offset": 0
                }
            },
            "DHHM": {
                "status": true,
                "quality": false,
                "params": null
            },
            "DHTM": {
                "status": true,
                "quality": false,
                "params": null
            },
            "DLBR": {
                "status": true,
                "quality": false,
                "params": {
                    "offset": 0
                }
            },
            "DLHM": {
                "status": true,
                "quality": false,
                "params": null
            },
            "DLTM": {
                "status": true,
                "quality": false,
                "params": null
            },
            "DPCP": {
                "status": true,
                "quality": false,
                "params": null
            },
            "DPM25": {
                "status": true,
                "quality": false,
                "params": null
            },
            "DSUN": {
                "status": true,
                "quality": false,
                "params": null
            },
            "DUVI": {
                "status": true,
                "quality": false,
                "params": null
            },
            "HUM": {
                "status": true,
                "quality": false,
                "params": null
            },
            "MAQI": {
                "status": true,
                "quality": false,
                "params": null
            },
            "MGST": {
                "status": true,
                "quality": false,
                "params": {
                    "units": "km\/h"
                }
            },
            "MHBR": {
                "status": true,
                "quality": false,
                "params": {
                    "offset": 0
                }
            },
            "MHHM": {
                "status": true,
                "quality": false,
                "params": null
            },
            "MHTM": {
                "status": true,
                "quality": false,
                "params": null
            },
            "MLBR": {
                "status": true,
                "quality": false,
                "params": {
                    "offset": 0
                }
            },
            "MLHM": {
                "status": true,
                "quality": false,
                "params": null
            },
            "MLTM": {
                "status": true,
                "quality": false,
                "params": null
            },
            "MPCP": {
                "status": true,
                "quality": false,
                "params": null
            },
            "MPM25": {
                "status": true,
                "quality": false,
                "params": null
            },
            "MSUN": {
                "status": true,
                "quality": false,
                "params": null
            },
            "MUVI": {
                "status": true,
                "quality": false,
                "params": null
            },
            "PCP": {
                "status": true,
                "quality": false,
                "params": null
            },
            "PM25": {
                "status": true,
                "quality": false,
                "params": null
            },
            "SUN": {
                "status": true,
                "quality": false,
                "params": null
            },
            "TMP": {
                "status": true,
                "quality": false,
                "params": null
            },
            "UVI": {
                "status": true,
                "quality": false,
                "params": null
            },
            "WND": {
                "status": true,
                "quality": false,
                "params": {
                    "units": "km\/h"
                }
            },
            "YAQI": {
                "status": true,
                "quality": false,
                "params": null
            },
            "YGST": {
                "status": true,
                "quality": false,
                "params": {
                    "units": "km\/h"
                }
            },
            "YHBR": {
                "status": true,
                "quality": false,
                "params": {
                    "offset": 0
                }
            },
            "YHHM": {
                "status": true,
                "quality": false,
                "params": null
            },
            "YHTM": {
                "status": true,
                "quality": false,
                "params": null
            },
            "YLBR": {
                "status": true,
                "quality": false,
                "params": {
                    "offset": 0
                }
            },
            "YLHM": {
                "status": true,
                "quality": false,
                "params": null
            },
            "YLTM": {
                "status": true,
                "quality": false,
                "params": null
            },
            "YPCP": {
                "status": true,
                "quality": false,
                "params": null
            },
            "YPM25": {
                "status": true,
                "quality": false,
                "params": null
            },
            "YSUN": {
                "status": true,
                "quality": false,
                "params": null
            },
            "YUVI": {
                "status": true,
                "quality": false,
                "params": null
            }
        },
        "wxdata": {
            "timestamp": "2026-04-29T16:29:23",
            "TMP": 21.5,
            "HUM": 52,
            "BAR": 1008.5,
            "WND": 0.9,
            "AZI": 254,
            "PCP": 0,
            "SUN": 194,
            "UVI": 1,
            "PM1": null,
            "PM25": 22,
            "PM10": null,
            "AQI": null,
            "pcp_int_max": 13.2,
            "DHTM": 21.7,
            "DLTM": 13.8,
            "DHHM": 89,
            "DLHM": 52,
            "DHBR": 1011.1,
            "DLBR": 1008.2,
            "DGST": 3.9,
            "DPCP": 2.6,
            "DSUN": 908,
            "DUVI": 8,
            "DPM1": null,
            "DPM25": null,
            "DPM10": null,
            "DAQI": null,
            "MHTM": 27,
            "MLTM": 12,
            "MHHM": 91,
            "MLHM": 16,
            "MHBR": 1020.6,
            "MLBR": 1007,
            "MGST": 8.1,
            "MPCP": 11.9,
            "MSUN": 908,
            "MUVI": 8,
            "MPM1": null,
            "MPM10": null,
            "MPM25": null,
            "MAQI": null,
            "YHTM": 27,
            "YLTM": 12,
            "YHHM": 91,
            "YLHM": 16,
            "YHBR": 1020.6,
            "YLBR": 1007,
            "YGST": 8.1,
            "YPCP": 268.5,
            "YSUN": 908,
            "YUVI": 8,
            "YPM1": null,
            "YPM25": null,
            "YPM10": null,
            "YAQI": null,
            "avg_DTMP": 16.9,
            "avg_DHUM": 72,
            "avg_DBAR": 1009.6,
            "avg_DWND": 1.2338,
            "avg_DAZI": 234,
            "avg_DPCP": 2.6,
            "avg_DSUN": 209,
            "avg_DUVI": 2,
            "avg_DPM1": null,
            "avg_DPM25": 21,
            "avg_DPM10": null,
            "avg_DAQI": null,
            "avg_MTMP": 18.9,
            "avg_MHUM": 56,
            "avg_MBAR": 1013.6,
            "avg_MWND": 4.87,
            "avg_MAZI": null,
            "avg_MPCP": 8.7,
            "avg_MSUN": 744,
            "avg_MUVI": 7,
            "avg_MPM1": null,
            "avg_MPM25": null,
            "avg_MPM10": null,
            "avg_MAQI": null,
            "avg_YTMP": 19.5,
            "avg_YHUM": 54,
            "avg_YBAR": 1013.8,
            "avg_YWND": 8.1,
            "avg_YAZI": null,
            "avg_YPCP": 11.9,
            "avg_YSUN": 908,
            "avg_YUVI": 8,
            "avg_YPM1": null,
            "avg_YPM25": null,
            "avg_YPM10": null,
            "avg_YAQI": null,
            "humidity_delta_3h": -10,
            "temperature_delta_3h": 1,
            "pressure_delta_3h": -0.7,
            "pressure_delta_6h": -2.4,
            "pressure_mean_6h": 1009.4,
            "bar_trend": "Falling",
            "droughtdays": 0
        },
        "ttl": 181
    }
}
`

# Consulta últimas 24 horas

Con este endpoint, la API V3 de Meteoclimatic nos facilita la información de cada una de las actualizaciones de las últimas 24 horas de una estación.

Endpoint: **https://api.m11c.net/v3/station/last24h?stationcode=XXXXXX**

Donde XXXXXX debe sustituirse por el código de estación en Meteoclimatic

**Admite los tipos de solicitud: POST y GET**

## POST

Solo es necesaria una cabecera en el POST

|Cabecera|Explicación|
|:---:|:---:|
|APIkey|APIkey del observador|propietario|

## GET

En el caso de enviar un QUERY GET el APIkey debe incluirse en el cuerpo del QUERY

`https://api.m11c.net/v3/station/last24h?stationcode=XXXXXX&apikey=yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy`

## Respuesta

La respuesta se recibirá en formato JSON

<br><br>

`{"status":200,"error":false,"message":"OK","data":{"stationID":1095,"stationCode":"M720","name":"Rivas - Bellavista (Meteobot)","coord_X":-3.52,"coord_Y":40.356,"elevation":622,"updated":"2026-08-06 21:40:00","mainQuality":2,"transitionalQuality":0,"additionalQuality":0,"private":0,"active":1,"locked":0,"sunrise":"2026-08-06T07:16:28+02:00","sunset":"2026-08-06T21:23:31+02:00","sunlength":"15 hrs. 07 min.","wxrun":{"2026-08-06T01:55:00+02:00":{"time":"2026-08-06T01:55:00+02:00","timekey":2026,"DPCP":0,"TMP":26.8,"HUM":41,"BAR":1013.6,"AZI":0,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T02:00:00+02:00":{"time":"2026-08-06T02:00:00+02:00","timekey":2026,"DPCP":0,"TMP":26.9,"HUM":40,"BAR":1013.6,"AZI":0,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T02:05:00+02:00":{"time":"2026-08-06T02:05:00+02:00","timekey":2026,"DPCP":0,"TMP":26.9,"HUM":40,"BAR":1013.5,"AZI":0,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T02:10:00+02:00":{"time":"2026-08-06T02:10:00+02:00","timekey":2026,"DPCP":0,"TMP":26.9,"HUM":40,"BAR":1013.5,"AZI":0,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T02:15:00+02:00":{"time":"2026-08-06T02:15:00+02:00","timekey":2026,"DPCP":0,"TMP":27,"HUM":41,"BAR":1013.6,"AZI":0,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T02:25:00+02:00":{"time":"2026-08-06T02:25:00+02:00","timekey":2026,"DPCP":0,"TMP":26.6,"HUM":41,"BAR":1013.6,"AZI":45,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T02:30:00+02:00":{"time":"2026-08-06T02:30:00+02:00","timekey":2026,"DPCP":0,"TMP":26.5,"HUM":41,"BAR":1013.6,"AZI":0,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T02:35:00+02:00":{"time":"2026-08-06T02:35:00+02:00","timekey":2026,"DPCP":0,"TMP":26.4,"HUM":42,"BAR":1013.5,"AZI":0,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T02:40:00+02:00":{"time":"2026-08-06T02:40:00+02:00","timekey":2026,"DPCP":0,"TMP":26.3,"HUM":43,"BAR":1013.5,"AZI":0,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T02:45:00+02:00":{"time":"2026-08-06T02:45:00+02:00","timekey":2026,"DPCP":0,"TMP":26.2,"HUM":43,"BAR":1013.5,"AZI":0,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T02:50:00+02:00":{"time":"2026-08-06T02:50:00+02:00","timekey":2026,"DPCP":0,"TMP":26.2,"HUM":42,"BAR":1013.5,"AZI":0,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T02:55:00+02:00":{"time":"2026-08-06T02:55:00+02:00","timekey":2026,"DPCP":0,"TMP":26.3,"HUM":42,"BAR":1013.5,"AZI":239,"WND":1.08,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T03:00:00+02:00":{"time":"2026-08-06T03:00:00+02:00","timekey":2026,"DPCP":0,"TMP":26.5,"HUM":41,"BAR":1013.5,"AZI":236,"WND":1.08,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T03:05:00+02:00":{"time":"2026-08-06T03:05:00+02:00","timekey":2026,"DPCP":0,"TMP":26.5,"HUM":41,"BAR":1013.5,"AZI":237,"WND":1.08,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T03:10:00+02:00":{"time":"2026-08-06T03:10:00+02:00","timekey":2026,"DPCP":0,"TMP":26.5,"HUM":41,"BAR":1013.6,"AZI":238,"WND":2.8800000000000003,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T03:15:00+02:00":{"time":"2026-08-06T03:15:00+02:00","timekey":2026,"DPCP":0,"TMP":26.5,"HUM":41,"BAR":1013.6,"AZI":238,"WND":2.8800000000000003,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T03:20:00+02:00":{"time":"2026-08-06T03:20:00+02:00","timekey":2026,"DPCP":0,"TMP":26.5,"HUM":41,"BAR":1013.6,"AZI":235,"WND":1.08,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T03:25:00+02:00":{"time":"2026-08-06T03:25:00+02:00","timekey":2026,"DPCP":0,"TMP":26.4,"HUM":42,"BAR":1013.7,"AZI":135,"WND":2.16,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T03:30:00+02:00":{"time":"2026-08-06T03:30:00+02:00","timekey":2026,"DPCP":0,"TMP":26.4,"HUM":42,"BAR":1013.8,"AZI":92,"WND":2.16,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T03:35:00+02:00":{"time":"2026-08-06T03:35:00+02:00","timekey":2026,"DPCP":0,"TMP":26,"HUM":42,"BAR":1013.8,"AZI":68,"WND":2.16,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T03:40:00+02:00":{"time":"2026-08-06T03:40:00+02:00","timekey":2026,"DPCP":0,"TMP":25.7,"HUM":43,"BAR":1013.8,"AZI":70,"WND":1.08,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T03:45:00+02:00":{"time":"2026-08-06T03:45:00+02:00","timekey":2026,"DPCP":0,"TMP":25.5,"HUM":44,"BAR":1013.8,"AZI":244,"WND":2.16,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T03:50:00+02:00":{"time":"2026-08-06T03:50:00+02:00","timekey":2026,"DPCP":0,"TMP":25.6,"HUM":44,"BAR":1013.8,"AZI":236,"WND":3.9600000000000004,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T03:55:00+02:00":{"time":"2026-08-06T03:55:00+02:00","timekey":2026,"DPCP":0,"TMP":25.6,"HUM":44,"BAR":1013.7,"AZI":237,"WND":3.9600000000000004,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T04:00:00+02:00":{"time":"2026-08-06T04:00:00+02:00","timekey":2026,"DPCP":0,"TMP":25.5,"HUM":44,"BAR":1013.7,"AZI":231,"WND":2.8800000000000003,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T04:05:00+02:00":{"time":"2026-08-06T04:05:00+02:00","timekey":2026,"DPCP":0,"TMP":25.4,"HUM":45,"BAR":1013.7,"AZI":242,"WND":2.8800000000000003,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T04:10:00+02:00":{"time":"2026-08-06T04:10:00+02:00","timekey":2026,"DPCP":0,"TMP":25.3,"HUM":45,"BAR":1013.8,"AZI":242,"WND":3.9600000000000004,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T04:15:00+02:00":{"time":"2026-08-06T04:15:00+02:00","timekey":2026,"DPCP":0,"TMP":25.2,"HUM":45,"BAR":1013.8,"AZI":252,"WND":1.08,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T04:20:00+02:00":{"time":"2026-08-06T04:20:00+02:00","timekey":2026,"DPCP":0,"TMP":25.2,"HUM":45,"BAR":1013.9,"AZI":107,"WND":1.08,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T04:25:00+02:00":{"time":"2026-08-06T04:25:00+02:00","timekey":2026,"DPCP":0,"TMP":25.1,"HUM":45,"BAR":1014,"AZI":108,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T04:30:00+02:00":{"time":"2026-08-06T04:30:00+02:00","timekey":2026,"DPCP":0,"TMP":25.1,"HUM":45,"BAR":1014,"AZI":108,"WND":2.16,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T04:35:00+02:00":{"time":"2026-08-06T04:35:00+02:00","timekey":2026,"DPCP":0,"TMP":25,"HUM":46,"BAR":1014.1,"AZI":108,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T04:40:00+02:00":{"time":"2026-08-06T04:40:00+02:00","timekey":2026,"DPCP":0,"TMP":24.8,"HUM":46,"BAR":1014,"AZI":108,"WND":1.08,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T04:45:00+02:00":{"time":"2026-08-06T04:45:00+02:00","timekey":2026,"DPCP":0,"TMP":24.7,"HUM":46,"BAR":1014,"AZI":0,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T04:50:00+02:00":{"time":"2026-08-06T04:50:00+02:00","timekey":2026,"DPCP":0,"TMP":24.6,"HUM":47,"BAR":1014,"AZI":0,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T04:55:00+02:00":{"time":"2026-08-06T04:55:00+02:00","timekey":2026,"DPCP":0,"TMP":24.5,"HUM":47,"BAR":1014,"AZI":0,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T05:05:00+02:00":{"time":"2026-08-06T05:05:00+02:00","timekey":2026,"DPCP":0,"TMP":24.6,"HUM":46,"BAR":1014,"AZI":0,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T05:10:00+02:00":{"time":"2026-08-06T05:10:00+02:00","timekey":2026,"DPCP":0,"TMP":24.6,"HUM":46,"BAR":1014,"AZI":0,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T05:15:00+02:00":{"time":"2026-08-06T05:15:00+02:00","timekey":2026,"DPCP":0,"TMP":24.5,"HUM":48,"BAR":1014.2,"AZI":108,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T05:20:00+02:00":{"time":"2026-08-06T05:20:00+02:00","timekey":2026,"DPCP":0,"TMP":24.4,"HUM":48,"BAR":1014.4,"AZI":231,"WND":2.8800000000000003,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T05:25:00+02:00":{"time":"2026-08-06T05:25:00+02:00","timekey":2026,"DPCP":0,"TMP":24.3,"HUM":48,"BAR":1014.3,"AZI":269,"WND":2.16,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T05:30:00+02:00":{"time":"2026-08-06T05:30:00+02:00","timekey":2026,"DPCP":0,"TMP":24.3,"HUM":48,"BAR":1014.1,"AZI":276,"WND":1.08,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T05:35:00+02:00":{"time":"2026-08-06T05:35:00+02:00","timekey":2026,"DPCP":0,"TMP":24.2,"HUM":48,"BAR":1014,"AZI":0,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T05:40:00+02:00":{"time":"2026-08-06T05:40:00+02:00","timekey":2026,"DPCP":0,"TMP":24.2,"HUM":48,"BAR":1014,"AZI":275,"WND":1.08,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T05:45:00+02:00":{"time":"2026-08-06T05:45:00+02:00","timekey":2026,"DPCP":0,"TMP":24.2,"HUM":48,"BAR":1013.9,"AZI":117,"WND":1.08,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T05:50:00+02:00":{"time":"2026-08-06T05:50:00+02:00","timekey":2026,"DPCP":0,"TMP":24.1,"HUM":48,"BAR":1013.8,"AZI":66,"WND":2.16,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T05:55:00+02:00":{"time":"2026-08-06T05:55:00+02:00","timekey":2026,"DPCP":0,"TMP":24,"HUM":48,"BAR":1013.8,"AZI":49,"WND":2.8800000000000003,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T06:00:00+02:00":{"time":"2026-08-06T06:00:00+02:00","timekey":2026,"DPCP":0,"TMP":23.9,"HUM":48,"BAR":1013.8,"AZI":49,"WND":2.8800000000000003,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T06:05:00+02:00":{"time":"2026-08-06T06:05:00+02:00","timekey":2026,"DPCP":0,"TMP":23.7,"HUM":49,"BAR":1013.9,"AZI":41,"WND":3.9600000000000004,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T06:10:00+02:00":{"time":"2026-08-06T06:10:00+02:00","timekey":2026,"DPCP":0,"TMP":23.4,"HUM":50,"BAR":1013.9,"AZI":40,"WND":2.8800000000000003,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T06:15:00+02:00":{"time":"2026-08-06T06:15:00+02:00","timekey":2026,"DPCP":0,"TMP":23.2,"HUM":51,"BAR":1013.9,"AZI":40,"WND":2.8800000000000003,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T06:20:00+02:00":{"time":"2026-08-06T06:20:00+02:00","timekey":2026,"DPCP":0,"TMP":23.1,"HUM":51,"BAR":1014,"AZI":40,"WND":1.08,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T06:25:00+02:00":{"time":"2026-08-06T06:25:00+02:00","timekey":2026,"DPCP":0,"TMP":23.1,"HUM":51,"BAR":1014,"AZI":0,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T06:30:00+02:00":{"time":"2026-08-06T06:30:00+02:00","timekey":2026,"DPCP":0,"TMP":23,"HUM":51,"BAR":1013.9,"AZI":0,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T06:35:00+02:00":{"time":"2026-08-06T06:35:00+02:00","timekey":2026,"DPCP":0,"TMP":22.9,"HUM":51,"BAR":1014,"AZI":40,"WND":1.08,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T06:40:00+02:00":{"time":"2026-08-06T06:40:00+02:00","timekey":2026,"DPCP":0,"TMP":22.9,"HUM":51,"BAR":1014,"AZI":40,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T06:45:00+02:00":{"time":"2026-08-06T06:45:00+02:00","timekey":2026,"DPCP":0,"TMP":23,"HUM":52,"BAR":1014,"AZI":40,"WND":2.8800000000000003,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T06:50:00+02:00":{"time":"2026-08-06T06:50:00+02:00","timekey":2026,"DPCP":0,"TMP":23.1,"HUM":51,"BAR":1014,"AZI":40,"WND":1.08,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T06:55:00+02:00":{"time":"2026-08-06T06:55:00+02:00","timekey":2026,"DPCP":0,"TMP":23.2,"HUM":50,"BAR":1014,"AZI":0,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T07:00:00+02:00":{"time":"2026-08-06T07:00:00+02:00","timekey":2026,"DPCP":0,"TMP":23.2,"HUM":50,"BAR":1014,"AZI":40,"WND":1.08,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T07:05:00+02:00":{"time":"2026-08-06T07:05:00+02:00","timekey":2026,"DPCP":0,"TMP":23.1,"HUM":50,"BAR":1013.9,"AZI":42,"WND":2.8800000000000003,"PCP":0,"SUN":1,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T07:10:00+02:00":{"time":"2026-08-06T07:10:00+02:00","timekey":2026,"DPCP":0,"TMP":23.1,"HUM":49,"BAR":1014.1,"AZI":44,"WND":2.16,"PCP":0,"SUN":1,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T07:15:00+02:00":{"time":"2026-08-06T07:15:00+02:00","timekey":2026,"DPCP":0,"TMP":23,"HUM":49,"BAR":1014.2,"AZI":44,"WND":1.08,"PCP":0,"SUN":2,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T07:20:00+02:00":{"time":"2026-08-06T07:20:00+02:00","timekey":2026,"DPCP":0,"TMP":22.9,"HUM":49,"BAR":1014.3,"AZI":44,"WND":2.8800000000000003,"PCP":0,"SUN":4,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T07:25:00+02:00":{"time":"2026-08-06T07:25:00+02:00","timekey":2026,"DPCP":0,"TMP":22.9,"HUM":50,"BAR":1014.3,"AZI":44,"WND":1.08,"PCP":0,"SUN":6,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T07:30:00+02:00":{"time":"2026-08-06T07:30:00+02:00","timekey":2026,"DPCP":0,"TMP":22.8,"HUM":50,"BAR":1014.3,"AZI":44,"WND":1.08,"PCP":0,"SUN":8,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T07:35:00+02:00":{"time":"2026-08-06T07:35:00+02:00","timekey":2026,"DPCP":0,"TMP":22.8,"HUM":50,"BAR":1014.4,"AZI":0,"WND":0,"PCP":0,"SUN":11,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T07:40:00+02:00":{"time":"2026-08-06T07:40:00+02:00","timekey":2026,"DPCP":0,"TMP":22.7,"HUM":50,"BAR":1014.5,"AZI":44,"WND":1.08,"PCP":0,"SUN":15,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T07:45:00+02:00":{"time":"2026-08-06T07:45:00+02:00","timekey":2026,"DPCP":0,"TMP":22.6,"HUM":51,"BAR":1014.5,"AZI":44,"WND":0,"PCP":0,"SUN":18,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T07:50:00+02:00":{"time":"2026-08-06T07:50:00+02:00","timekey":2026,"DPCP":0,"TMP":22.6,"HUM":51,"BAR":1014.5,"AZI":44,"WND":1.08,"PCP":0,"SUN":21,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T07:55:00+02:00":{"time":"2026-08-06T07:55:00+02:00","timekey":2026,"DPCP":0,"TMP":22.6,"HUM":51,"BAR":1014.6,"AZI":44,"WND":3.9600000000000004,"PCP":0,"SUN":24,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T08:00:00+02:00":{"time":"2026-08-06T08:00:00+02:00","timekey":2026,"DPCP":0,"TMP":22.7,"HUM":51,"BAR":1014.6,"AZI":44,"WND":2.8800000000000003,"PCP":0,"SUN":27,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T08:05:00+02:00":{"time":"2026-08-06T08:05:00+02:00","timekey":2026,"DPCP":0,"TMP":22.7,"HUM":51,"BAR":1014.6,"AZI":44,"WND":2.8800000000000003,"PCP":0,"SUN":30,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T08:10:00+02:00":{"time":"2026-08-06T08:10:00+02:00","timekey":2026,"DPCP":0,"TMP":22.8,"HUM":51,"BAR":1014.5,"AZI":44,"WND":3.9600000000000004,"PCP":0,"SUN":32,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T08:15:00+02:00":{"time":"2026-08-06T08:15:00+02:00","timekey":2026,"DPCP":0,"TMP":22.9,"HUM":51,"BAR":1014.5,"AZI":48,"WND":2.16,"PCP":0,"SUN":34,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T08:20:00+02:00":{"time":"2026-08-06T08:20:00+02:00","timekey":2026,"DPCP":0,"TMP":23,"HUM":51,"BAR":1014.6,"AZI":87,"WND":2.8800000000000003,"PCP":0,"SUN":36,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T08:25:00+02:00":{"time":"2026-08-06T08:25:00+02:00","timekey":2026,"DPCP":0,"TMP":23.1,"HUM":51,"BAR":1014.7,"AZI":86,"WND":2.8800000000000003,"PCP":0,"SUN":38,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T08:30:00+02:00":{"time":"2026-08-06T08:30:00+02:00","timekey":2026,"DPCP":0,"TMP":23.3,"HUM":51,"BAR":1014.6,"AZI":85,"WND":3.9600000000000004,"PCP":0,"SUN":45,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T08:35:00+02:00":{"time":"2026-08-06T08:35:00+02:00","timekey":2026,"DPCP":0,"TMP":23.6,"HUM":50,"BAR":1014.6,"AZI":74,"WND":3.9600000000000004,"PCP":0,"SUN":84,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T08:40:00+02:00":{"time":"2026-08-06T08:40:00+02:00","timekey":2026,"DPCP":0,"TMP":23.8,"HUM":50,"BAR":1014.7,"AZI":65,"WND":3.9600000000000004,"PCP":0,"SUN":93,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T08:45:00+02:00":{"time":"2026-08-06T08:45:00+02:00","timekey":2026,"DPCP":0,"TMP":23.9,"HUM":50,"BAR":1014.8,"AZI":43,"WND":5.04,"PCP":0,"SUN":102,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T08:50:00+02:00":{"time":"2026-08-06T08:50:00+02:00","timekey":2026,"DPCP":0,"TMP":24,"HUM":49,"BAR":1014.9,"AZI":42,"WND":5.04,"PCP":0,"SUN":113,"UVI":1,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T08:55:00+02:00":{"time":"2026-08-06T08:55:00+02:00","timekey":2026,"DPCP":0,"TMP":24.1,"HUM":49,"BAR":1014.9,"AZI":66,"WND":3.9600000000000004,"PCP":0,"SUN":124,"UVI":1,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T09:00:00+02:00":{"time":"2026-08-06T09:00:00+02:00","timekey":2026,"DPCP":0,"TMP":24.3,"HUM":48,"BAR":1014.9,"AZI":57,"WND":3.9600000000000004,"PCP":0,"SUN":135,"UVI":1,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T09:05:00+02:00":{"time":"2026-08-06T09:05:00+02:00","timekey":2026,"DPCP":0,"TMP":24.4,"HUM":48,"BAR":1014.9,"AZI":43,"WND":3.9600000000000004,"PCP":0,"SUN":144,"UVI":1,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T09:10:00+02:00":{"time":"2026-08-06T09:10:00+02:00","timekey":2026,"DPCP":0,"TMP":24.6,"HUM":47,"BAR":1014.9,"AZI":44,"WND":3.9600000000000004,"PCP":0,"SUN":155,"UVI":1,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T09:15:00+02:00":{"time":"2026-08-06T09:15:00+02:00","timekey":2026,"DPCP":0,"TMP":24.7,"HUM":47,"BAR":1015,"AZI":45,"WND":3.9600000000000004,"PCP":0,"SUN":168,"UVI":1,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T09:20:00+02:00":{"time":"2026-08-06T09:20:00+02:00","timekey":2026,"DPCP":0,"TMP":25,"HUM":46,"BAR":1015,"AZI":36,"WND":3.9600000000000004,"PCP":0,"SUN":181,"UVI":1,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T09:25:00+02:00":{"time":"2026-08-06T09:25:00+02:00","timekey":2026,"DPCP":0,"TMP":25,"HUM":46,"BAR":1015.1,"AZI":25,"WND":3.9600000000000004,"PCP":0,"SUN":194,"UVI":1,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T09:30:00+02:00":{"time":"2026-08-06T09:30:00+02:00","timekey":2026,"DPCP":0,"TMP":25.1,"HUM":45,"BAR":1015.2,"AZI":43,"WND":5.04,"PCP":0,"SUN":209,"UVI":1,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T09:35:00+02:00":{"time":"2026-08-06T09:35:00+02:00","timekey":2026,"DPCP":0,"TMP":25.2,"HUM":46,"BAR":1015.2,"AZI":49,"WND":2.8800000000000003,"PCP":0,"SUN":221,"UVI":2,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T09:40:00+02:00":{"time":"2026-08-06T09:40:00+02:00","timekey":2026,"DPCP":0,"TMP":25.5,"HUM":46,"BAR":1015.2,"AZI":57,"WND":3.9600000000000004,"PCP":0,"SUN":234,"UVI":2,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T09:45:00+02:00":{"time":"2026-08-06T09:45:00+02:00","timekey":2026,"DPCP":0,"TMP":25.5,"HUM":46,"BAR":1015.2,"AZI":46,"WND":5.04,"PCP":0,"SUN":241,"UVI":2,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T09:50:00+02:00":{"time":"2026-08-06T09:50:00+02:00","timekey":2026,"DPCP":0,"TMP":25.5,"HUM":45,"BAR":1015.2,"AZI":38,"WND":5.04,"PCP":0,"SUN":211,"UVI":2,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T09:55:00+02:00":{"time":"2026-08-06T09:55:00+02:00","timekey":2026,"DPCP":0,"TMP":25.7,"HUM":45,"BAR":1015.2,"AZI":43,"WND":5.04,"PCP":0,"SUN":143,"UVI":1,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T10:00:00+02:00":{"time":"2026-08-06T10:00:00+02:00","timekey":2026,"DPCP":0,"TMP":25.8,"HUM":45,"BAR":1015.2,"AZI":56,"WND":3.9600000000000004,"PCP":0,"SUN":166,"UVI":1,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T10:05:00+02:00":{"time":"2026-08-06T10:05:00+02:00","timekey":2026,"DPCP":0,"TMP":25.9,"HUM":45,"BAR":1015.2,"AZI":44,"WND":6.12,"PCP":0,"SUN":270,"UVI":2,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T10:10:00+02:00":{"time":"2026-08-06T10:10:00+02:00","timekey":2026,"DPCP":0,"TMP":26,"HUM":44,"BAR":1015.2,"AZI":48,"WND":5.04,"PCP":0,"SUN":317,"UVI":2,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T10:15:00+02:00":{"time":"2026-08-06T10:15:00+02:00","timekey":2026,"DPCP":0,"TMP":26.2,"HUM":44,"BAR":1015.2,"AZI":72,"WND":3.9600000000000004,"PCP":0,"SUN":340,"UVI":3,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T10:20:00+02:00":{"time":"2026-08-06T10:20:00+02:00","timekey":2026,"DPCP":0,"TMP":26.6,"HUM":44,"BAR":1015.2,"AZI":99,"WND":2.8800000000000003,"PCP":0,"SUN":360,"UVI":3,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T10:25:00+02:00":{"time":"2026-08-06T10:25:00+02:00","timekey":2026,"DPCP":0,"TMP":27.1,"HUM":42,"BAR":1015.3,"AZI":109,"WND":2.8800000000000003,"PCP":0,"SUN":374,"UVI":3,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T10:30:00+02:00":{"time":"2026-08-06T10:30:00+02:00","timekey":2026,"DPCP":0,"TMP":27.3,"HUM":42,"BAR":1015.3,"AZI":80,"WND":2.16,"PCP":0,"SUN":389,"UVI":3,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T10:35:00+02:00":{"time":"2026-08-06T10:35:00+02:00","timekey":2026,"DPCP":0,"TMP":27.4,"HUM":41,"BAR":1015.3,"AZI":80,"WND":2.16,"PCP":0,"SUN":403,"UVI":3,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T10:40:00+02:00":{"time":"2026-08-06T10:40:00+02:00","timekey":2026,"DPCP":0,"TMP":27.8,"HUM":41,"BAR":1015.3,"AZI":80,"WND":0,"PCP":0,"SUN":415,"UVI":3,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T10:45:00+02:00":{"time":"2026-08-06T10:45:00+02:00","timekey":2026,"DPCP":0,"TMP":28.2,"HUM":40,"BAR":1015.3,"AZI":81,"WND":1.08,"PCP":0,"SUN":429,"UVI":3,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T10:50:00+02:00":{"time":"2026-08-06T10:50:00+02:00","timekey":2026,"DPCP":0,"TMP":28.2,"HUM":39,"BAR":1015.3,"AZI":112,"WND":2.16,"PCP":0,"SUN":443,"UVI":4,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T10:55:00+02:00":{"time":"2026-08-06T10:55:00+02:00","timekey":2026,"DPCP":0,"TMP":28.5,"HUM":39,"BAR":1015.2,"AZI":145,"WND":0,"PCP":0,"SUN":455,"UVI":4,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T11:00:00+02:00":{"time":"2026-08-06T11:00:00+02:00","timekey":2026,"DPCP":0,"TMP":28.7,"HUM":39,"BAR":1015.2,"AZI":145,"WND":1.08,"PCP":0,"SUN":469,"UVI":4,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T11:05:00+02:00":{"time":"2026-08-06T11:05:00+02:00","timekey":2026,"DPCP":0,"TMP":29.1,"HUM":38,"BAR":1015.3,"AZI":79,"WND":2.16,"PCP":0,"SUN":484,"UVI":4,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T11:10:00+02:00":{"time":"2026-08-06T11:10:00+02:00","timekey":2026,"DPCP":0,"TMP":29.3,"HUM":37,"BAR":1015.2,"AZI":56,"WND":2.8800000000000003,"PCP":0,"SUN":499,"UVI":4,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T11:15:00+02:00":{"time":"2026-08-06T11:15:00+02:00","timekey":2026,"DPCP":0,"TMP":29,"HUM":38,"BAR":1015.3,"AZI":14,"WND":2.8800000000000003,"PCP":0,"SUN":511,"UVI":4,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T11:20:00+02:00":{"time":"2026-08-06T11:20:00+02:00","timekey":2026,"DPCP":0,"TMP":29,"HUM":38,"BAR":1015.3,"AZI":275,"WND":1.08,"PCP":0,"SUN":522,"UVI":4,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T11:25:00+02:00":{"time":"2026-08-06T11:25:00+02:00","timekey":2026,"DPCP":0,"TMP":29.4,"HUM":37,"BAR":1015.3,"AZI":273,"WND":1.08,"PCP":0,"SUN":536,"UVI":4,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T11:30:00+02:00":{"time":"2026-08-06T11:30:00+02:00","timekey":2026,"DPCP":0,"TMP":29.8,"HUM":37,"BAR":1015.2,"AZI":216,"WND":2.16,"PCP":0,"SUN":549,"UVI":5,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T11:35:00+02:00":{"time":"2026-08-06T11:35:00+02:00","timekey":2026,"DPCP":0,"TMP":30.4,"HUM":35,"BAR":1015.3,"AZI":215,"WND":2.16,"PCP":0,"SUN":563,"UVI":5,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T11:40:00+02:00":{"time":"2026-08-06T11:40:00+02:00","timekey":2026,"DPCP":0,"TMP":30.5,"HUM":35,"BAR":1015.3,"AZI":215,"WND":1.08,"PCP":0,"SUN":575,"UVI":5,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T11:45:00+02:00":{"time":"2026-08-06T11:45:00+02:00","timekey":2026,"DPCP":0,"TMP":30.7,"HUM":34,"BAR":1015.3,"AZI":216,"WND":2.8800000000000003,"PCP":0,"SUN":589,"UVI":5,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T11:50:00+02:00":{"time":"2026-08-06T11:50:00+02:00","timekey":2026,"DPCP":0,"TMP":30.6,"HUM":35,"BAR":1015.2,"AZI":279,"WND":2.16,"PCP":0,"SUN":600,"UVI":5,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T11:55:00+02:00":{"time":"2026-08-06T11:55:00+02:00","timekey":2026,"DPCP":0,"TMP":30.6,"HUM":35,"BAR":1015.2,"AZI":304,"WND":2.8800000000000003,"PCP":0,"SUN":609,"UVI":5,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T12:00:00+02:00":{"time":"2026-08-06T12:00:00+02:00","timekey":2026,"DPCP":0,"TMP":30.7,"HUM":35,"BAR":1015.1,"AZI":252,"WND":3.9600000000000004,"PCP":0,"SUN":622,"UVI":5,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T12:05:00+02:00":{"time":"2026-08-06T12:05:00+02:00","timekey":2026,"DPCP":0,"TMP":30.8,"HUM":35,"BAR":1015.2,"AZI":246,"WND":5.04,"PCP":0,"SUN":633,"UVI":5,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T12:15:00+02:00":{"time":"2026-08-06T12:15:00+02:00","timekey":2026,"DPCP":0,"TMP":31.2,"HUM":34,"BAR":1015.1,"AZI":188,"WND":2.8800000000000003,"PCP":0,"SUN":653,"UVI":6,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T12:20:00+02:00":{"time":"2026-08-06T12:20:00+02:00","timekey":2026,"DPCP":0,"TMP":31.3,"HUM":34,"BAR":1015.1,"AZI":270,"WND":5.04,"PCP":0,"SUN":664,"UVI":6,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T12:25:00+02:00":{"time":"2026-08-06T12:25:00+02:00","timekey":2026,"DPCP":0,"TMP":31.3,"HUM":34,"BAR":1015,"AZI":270,"WND":2.8800000000000003,"PCP":0,"SUN":676,"UVI":6,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T12:30:00+02:00":{"time":"2026-08-06T12:30:00+02:00","timekey":2026,"DPCP":0,"TMP":31.6,"HUM":34,"BAR":1015,"AZI":239,"WND":2.8800000000000003,"PCP":0,"SUN":685,"UVI":6,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T12:35:00+02:00":{"time":"2026-08-06T12:35:00+02:00","timekey":2026,"DPCP":0,"TMP":32,"HUM":33,"BAR":1014.9,"AZI":281,"WND":3.9600000000000004,"PCP":0,"SUN":692,"UVI":6,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T12:40:00+02:00":{"time":"2026-08-06T12:40:00+02:00","timekey":2026,"DPCP":0,"TMP":31.8,"HUM":33,"BAR":1014.9,"AZI":261,"WND":3.9600000000000004,"PCP":0,"SUN":703,"UVI":6,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T12:45:00+02:00":{"time":"2026-08-06T12:45:00+02:00","timekey":2026,"DPCP":0,"TMP":32,"HUM":33,"BAR":1014.9,"AZI":271,"WND":3.9600000000000004,"PCP":0,"SUN":712,"UVI":6,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T12:50:00+02:00":{"time":"2026-08-06T12:50:00+02:00","timekey":2026,"DPCP":0,"TMP":32,"HUM":33,"BAR":1014.9,"AZI":271,"WND":3.9600000000000004,"PCP":0,"SUN":722,"UVI":6,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T12:55:00+02:00":{"time":"2026-08-06T12:55:00+02:00","timekey":2026,"DPCP":0,"TMP":32.2,"HUM":33,"BAR":1014.9,"AZI":291,"WND":2.16,"PCP":0,"SUN":730,"UVI":6,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T13:00:00+02:00":{"time":"2026-08-06T13:00:00+02:00","timekey":2026,"DPCP":0,"TMP":32.3,"HUM":33,"BAR":1014.9,"AZI":357,"WND":2.16,"PCP":0,"SUN":737,"UVI":6,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T13:05:00+02:00":{"time":"2026-08-06T13:05:00+02:00","timekey":2026,"DPCP":0,"TMP":32.8,"HUM":32,"BAR":1014.9,"AZI":231,"WND":2.16,"PCP":0,"SUN":748,"UVI":6,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T13:10:00+02:00":{"time":"2026-08-06T13:10:00+02:00","timekey":2026,"DPCP":0,"TMP":33.3,"HUM":31,"BAR":1014.8,"AZI":283,"WND":3.9600000000000004,"PCP":0,"SUN":755,"UVI":7,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T13:15:00+02:00":{"time":"2026-08-06T13:15:00+02:00","timekey":2026,"DPCP":0,"TMP":33.1,"HUM":31,"BAR":1014.8,"AZI":284,"WND":2.8800000000000003,"PCP":0,"SUN":762,"UVI":7,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T13:20:00+02:00":{"time":"2026-08-06T13:20:00+02:00","timekey":2026,"DPCP":0,"TMP":33.1,"HUM":31,"BAR":1014.8,"AZI":282,"WND":2.8800000000000003,"PCP":0,"SUN":769,"UVI":7,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T13:25:00+02:00":{"time":"2026-08-06T13:25:00+02:00","timekey":2026,"DPCP":0,"TMP":33.3,"HUM":30,"BAR":1014.7,"AZI":12,"WND":2.8800000000000003,"PCP":0,"SUN":774,"UVI":7,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T13:30:00+02:00":{"time":"2026-08-06T13:30:00+02:00","timekey":2026,"DPCP":0,"TMP":33.3,"HUM":30,"BAR":1014.6,"AZI":277,"WND":3.9600000000000004,"PCP":0,"SUN":781,"UVI":7,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T13:35:00+02:00":{"time":"2026-08-06T13:35:00+02:00","timekey":2026,"DPCP":0,"TMP":33.6,"HUM":30,"BAR":1014.6,"AZI":309,"WND":2.16,"PCP":0,"SUN":786,"UVI":7,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T13:40:00+02:00":{"time":"2026-08-06T13:40:00+02:00","timekey":2026,"DPCP":0,"TMP":34.4,"HUM":29,"BAR":1014.5,"AZI":292,"WND":2.16,"PCP":0,"SUN":788,"UVI":7,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T13:45:00+02:00":{"time":"2026-08-06T13:45:00+02:00","timekey":2026,"DPCP":0,"TMP":34.5,"HUM":29,"BAR":1014.4,"AZI":185,"WND":2.8800000000000003,"PCP":0,"SUN":790,"UVI":7,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T13:50:00+02:00":{"time":"2026-08-06T13:50:00+02:00","timekey":2026,"DPCP":0,"TMP":34.3,"HUM":28,"BAR":1014.4,"AZI":325,"WND":5.04,"PCP":0,"SUN":795,"UVI":7,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T13:55:00+02:00":{"time":"2026-08-06T13:55:00+02:00","timekey":2026,"DPCP":0,"TMP":34.2,"HUM":29,"BAR":1014.3,"AZI":350,"WND":3.9600000000000004,"PCP":0,"SUN":798,"UVI":7,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T14:00:00+02:00":{"time":"2026-08-06T14:00:00+02:00","timekey":2026,"DPCP":0,"TMP":34.3,"HUM":29,"BAR":1014.3,"AZI":326,"WND":3.9600000000000004,"PCP":0,"SUN":802,"UVI":7,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T14:05:00+02:00":{"time":"2026-08-06T14:05:00+02:00","timekey":2026,"DPCP":0,"TMP":34.2,"HUM":29,"BAR":1014.2,"AZI":60,"WND":3.9600000000000004,"PCP":0,"SUN":802,"UVI":7,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T14:10:00+02:00":{"time":"2026-08-06T14:10:00+02:00","timekey":2026,"DPCP":0,"TMP":34.3,"HUM":28,"BAR":1014.2,"AZI":45,"WND":3.9600000000000004,"PCP":0,"SUN":800,"UVI":7,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T14:15:00+02:00":{"time":"2026-08-06T14:15:00+02:00","timekey":2026,"DPCP":0,"TMP":34.5,"HUM":29,"BAR":1014.1,"AZI":26,"WND":5.04,"PCP":0,"SUN":800,"UVI":7,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T14:20:00+02:00":{"time":"2026-08-06T14:20:00+02:00","timekey":2026,"DPCP":0,"TMP":34.4,"HUM":28,"BAR":1014.1,"AZI":2,"WND":6.84,"PCP":0,"SUN":800,"UVI":7,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T14:25:00+02:00":{"time":"2026-08-06T14:25:00+02:00","timekey":2026,"DPCP":0,"TMP":34.5,"HUM":28,"BAR":1014,"AZI":300,"WND":5.04,"PCP":0,"SUN":796,"UVI":7,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T14:30:00+02:00":{"time":"2026-08-06T14:30:00+02:00","timekey":2026,"DPCP":0,"TMP":34.4,"HUM":28,"BAR":1014,"AZI":16,"WND":6.12,"PCP":0,"SUN":792,"UVI":7,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T14:35:00+02:00":{"time":"2026-08-06T14:35:00+02:00","timekey":2026,"DPCP":0,"TMP":34.4,"HUM":27,"BAR":1013.9,"AZI":150,"WND":2.16,"PCP":0,"SUN":775,"UVI":7,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T14:40:00+02:00":{"time":"2026-08-06T14:40:00+02:00","timekey":2026,"DPCP":0,"TMP":35,"HUM":27,"BAR":1013.9,"AZI":341,"WND":2.8800000000000003,"PCP":0,"SUN":787,"UVI":7,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T14:45:00+02:00":{"time":"2026-08-06T14:45:00+02:00","timekey":2026,"DPCP":0,"TMP":35.1,"HUM":26,"BAR":1013.9,"AZI":341,"WND":5.04,"PCP":0,"SUN":782,"UVI":7,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T14:50:00+02:00":{"time":"2026-08-06T14:50:00+02:00","timekey":2026,"DPCP":0,"TMP":34.9,"HUM":26,"BAR":1013.9,"AZI":37,"WND":5.04,"PCP":0,"SUN":761,"UVI":7,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T14:55:00+02:00":{"time":"2026-08-06T14:55:00+02:00","timekey":2026,"DPCP":0,"TMP":34.8,"HUM":26,"BAR":1013.8,"AZI":55,"WND":3.9600000000000004,"PCP":0,"SUN":771,"UVI":7,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T15:00:00+02:00":{"time":"2026-08-06T15:00:00+02:00","timekey":2026,"DPCP":0,"TMP":34.9,"HUM":26,"BAR":1013.8,"AZI":50,"WND":3.9600000000000004,"PCP":0,"SUN":775,"UVI":7,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T15:05:00+02:00":{"time":"2026-08-06T15:05:00+02:00","timekey":2026,"DPCP":0,"TMP":35.2,"HUM":26,"BAR":1013.7,"AZI":23,"WND":6.12,"PCP":0,"SUN":767,"UVI":7,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T15:10:00+02:00":{"time":"2026-08-06T15:10:00+02:00","timekey":2026,"DPCP":0,"TMP":34.9,"HUM":26,"BAR":1013.7,"AZI":34,"WND":5.04,"PCP":0,"SUN":765,"UVI":7,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T15:15:00+02:00":{"time":"2026-08-06T15:15:00+02:00","timekey":2026,"DPCP":0,"TMP":35,"HUM":26,"BAR":1013.7,"AZI":4,"WND":2.8800000000000003,"PCP":0,"SUN":757,"UVI":7,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T15:20:00+02:00":{"time":"2026-08-06T15:20:00+02:00","timekey":2026,"DPCP":0,"TMP":35.3,"HUM":26,"BAR":1013.7,"AZI":47,"WND":2.8800000000000003,"PCP":0,"SUN":757,"UVI":7,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T15:25:00+02:00":{"time":"2026-08-06T15:25:00+02:00","timekey":2026,"DPCP":0,"TMP":35.5,"HUM":26,"BAR":1013.6,"AZI":358,"WND":6.12,"PCP":0,"SUN":752,"UVI":6,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T15:30:00+02:00":{"time":"2026-08-06T15:30:00+02:00","timekey":2026,"DPCP":0,"TMP":35.2,"HUM":26,"BAR":1013.6,"AZI":19,"WND":6.84,"PCP":0,"SUN":760,"UVI":7,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T15:35:00+02:00":{"time":"2026-08-06T15:35:00+02:00","timekey":2026,"DPCP":0,"TMP":35.1,"HUM":26,"BAR":1013.5,"AZI":38,"WND":5.04,"PCP":0,"SUN":759,"UVI":7,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T15:40:00+02:00":{"time":"2026-08-06T15:40:00+02:00","timekey":2026,"DPCP":0,"TMP":35.1,"HUM":27,"BAR":1013.5,"AZI":342,"WND":5.04,"PCP":0,"SUN":749,"UVI":6,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T15:45:00+02:00":{"time":"2026-08-06T15:45:00+02:00","timekey":2026,"DPCP":0,"TMP":35,"HUM":27,"BAR":1013.4,"AZI":359,"WND":5.04,"PCP":0,"SUN":739,"UVI":6,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T15:50:00+02:00":{"time":"2026-08-06T15:50:00+02:00","timekey":2026,"DPCP":0,"TMP":35.5,"HUM":26,"BAR":1013.3,"AZI":256,"WND":2.8800000000000003,"PCP":0,"SUN":743,"UVI":6,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T15:55:00+02:00":{"time":"2026-08-06T15:55:00+02:00","timekey":2026,"DPCP":0,"TMP":35.9,"HUM":25,"BAR":1013.3,"AZI":263,"WND":6.12,"PCP":0,"SUN":743,"UVI":6,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T16:00:00+02:00":{"time":"2026-08-06T16:00:00+02:00","timekey":2026,"DPCP":0,"TMP":35.9,"HUM":25,"BAR":1013.2,"AZI":257,"WND":5.04,"PCP":0,"SUN":731,"UVI":6,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T16:05:00+02:00":{"time":"2026-08-06T16:05:00+02:00","timekey":2026,"DPCP":0,"TMP":36,"HUM":25,"BAR":1013.2,"AZI":291,"WND":5.04,"PCP":0,"SUN":711,"UVI":6,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T16:10:00+02:00":{"time":"2026-08-06T16:10:00+02:00","timekey":2026,"DPCP":0,"TMP":36,"HUM":25,"BAR":1013.2,"AZI":220,"WND":6.12,"PCP":0,"SUN":702,"UVI":6,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T16:15:00+02:00":{"time":"2026-08-06T16:15:00+02:00","timekey":2026,"DPCP":0,"TMP":36.1,"HUM":24,"BAR":1013.1,"AZI":268,"WND":6.12,"PCP":0,"SUN":681,"UVI":6,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T16:20:00+02:00":{"time":"2026-08-06T16:20:00+02:00","timekey":2026,"DPCP":0,"TMP":35.7,"HUM":25,"BAR":1013,"AZI":279,"WND":2.16,"PCP":0,"SUN":540,"UVI":5,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T16:25:00+02:00":{"time":"2026-08-06T16:25:00+02:00","timekey":2026,"DPCP":0,"TMP":35.8,"HUM":25,"BAR":1012.9,"AZI":200,"WND":3.9600000000000004,"PCP":0,"SUN":682,"UVI":6,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T16:30:00+02:00":{"time":"2026-08-06T16:30:00+02:00","timekey":2026,"DPCP":0,"TMP":36.1,"HUM":25,"BAR":1012.8,"AZI":72,"WND":2.8800000000000003,"PCP":0,"SUN":676,"UVI":6,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T16:35:00+02:00":{"time":"2026-08-06T16:35:00+02:00","timekey":2026,"DPCP":0,"TMP":36.6,"HUM":24,"BAR":1012.7,"AZI":278,"WND":2.8800000000000003,"PCP":0,"SUN":670,"UVI":6,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T16:40:00+02:00":{"time":"2026-08-06T16:40:00+02:00","timekey":2026,"DPCP":0,"TMP":36.8,"HUM":23,"BAR":1012.7,"AZI":273,"WND":7.920000000000001,"PCP":0,"SUN":666,"UVI":6,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T16:45:00+02:00":{"time":"2026-08-06T16:45:00+02:00","timekey":2026,"DPCP":0,"TMP":36.6,"HUM":23,"BAR":1012.7,"AZI":283,"WND":7.920000000000001,"PCP":0,"SUN":656,"UVI":6,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T16:50:00+02:00":{"time":"2026-08-06T16:50:00+02:00","timekey":2026,"DPCP":0,"TMP":36.3,"HUM":23,"BAR":1012.7,"AZI":280,"WND":6.12,"PCP":0,"SUN":638,"UVI":5,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T16:55:00+02:00":{"time":"2026-08-06T16:55:00+02:00","timekey":2026,"DPCP":0,"TMP":36.3,"HUM":22,"BAR":1012.6,"AZI":298,"WND":5.04,"PCP":0,"SUN":623,"UVI":5,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T17:00:00+02:00":{"time":"2026-08-06T17:00:00+02:00","timekey":2026,"DPCP":0,"TMP":36.4,"HUM":21,"BAR":1012.6,"AZI":347,"WND":3.9600000000000004,"PCP":0,"SUN":606,"UVI":5,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T17:05:00+02:00":{"time":"2026-08-06T17:05:00+02:00","timekey":2026,"DPCP":0,"TMP":36.4,"HUM":21,"BAR":1012.5,"AZI":306,"WND":3.9600000000000004,"PCP":0,"SUN":596,"UVI":5,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T17:10:00+02:00":{"time":"2026-08-06T17:10:00+02:00","timekey":2026,"DPCP":0,"TMP":36.4,"HUM":22,"BAR":1012.5,"AZI":270,"WND":6.12,"PCP":0,"SUN":588,"UVI":5,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T17:15:00+02:00":{"time":"2026-08-06T17:15:00+02:00","timekey":2026,"DPCP":0,"TMP":36.5,"HUM":22,"BAR":1012.4,"AZI":279,"WND":6.84,"PCP":0,"SUN":575,"UVI":5,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T17:20:00+02:00":{"time":"2026-08-06T17:20:00+02:00","timekey":2026,"DPCP":0,"TMP":36.7,"HUM":22,"BAR":1012.4,"AZI":285,"WND":7.920000000000001,"PCP":0,"SUN":562,"UVI":5,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T17:25:00+02:00":{"time":"2026-08-06T17:25:00+02:00","timekey":2026,"DPCP":0,"TMP":36.7,"HUM":22,"BAR":1012.4,"AZI":283,"WND":2.8800000000000003,"PCP":0,"SUN":547,"UVI":5,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T17:30:00+02:00":{"time":"2026-08-06T17:30:00+02:00","timekey":2026,"DPCP":0,"TMP":36.7,"HUM":21,"BAR":1012.3,"AZI":6,"WND":2.8800000000000003,"PCP":0,"SUN":529,"UVI":4,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T17:35:00+02:00":{"time":"2026-08-06T17:35:00+02:00","timekey":2026,"DPCP":0,"TMP":36.8,"HUM":21,"BAR":1012.3,"AZI":250,"WND":5.04,"PCP":0,"SUN":515,"UVI":4,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T17:40:00+02:00":{"time":"2026-08-06T17:40:00+02:00","timekey":2026,"DPCP":0,"TMP":37,"HUM":21,"BAR":1012.3,"AZI":272,"WND":5.04,"PCP":0,"SUN":506,"UVI":4,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T17:45:00+02:00":{"time":"2026-08-06T17:45:00+02:00","timekey":2026,"DPCP":0,"TMP":37.1,"HUM":21,"BAR":1012.2,"AZI":4,"WND":2.8800000000000003,"PCP":0,"SUN":480,"UVI":4,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T17:50:00+02:00":{"time":"2026-08-06T17:50:00+02:00","timekey":2026,"DPCP":0,"TMP":36.9,"HUM":21,"BAR":1012.1,"AZI":345,"WND":5.04,"PCP":0,"SUN":454,"UVI":4,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T17:55:00+02:00":{"time":"2026-08-06T17:55:00+02:00","timekey":2026,"DPCP":0,"TMP":36.8,"HUM":22,"BAR":1012.1,"AZI":332,"WND":3.9600000000000004,"PCP":0,"SUN":437,"UVI":4,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T18:00:00+02:00":{"time":"2026-08-06T18:00:00+02:00","timekey":2026,"DPCP":0,"TMP":36.7,"HUM":22,"BAR":1012,"AZI":2,"WND":2.16,"PCP":0,"SUN":427,"UVI":3,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T18:05:00+02:00":{"time":"2026-08-06T18:05:00+02:00","timekey":2026,"DPCP":0,"TMP":36.9,"HUM":21,"BAR":1011.9,"AZI":18,"WND":2.16,"PCP":0,"SUN":416,"UVI":3,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T18:10:00+02:00":{"time":"2026-08-06T18:10:00+02:00","timekey":2026,"DPCP":0,"TMP":37.3,"HUM":21,"BAR":1012,"AZI":30,"WND":3.9600000000000004,"PCP":0,"SUN":407,"UVI":3,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T18:15:00+02:00":{"time":"2026-08-06T18:15:00+02:00","timekey":2026,"DPCP":0,"TMP":37.1,"HUM":22,"BAR":1011.9,"AZI":311,"WND":6.12,"PCP":0,"SUN":394,"UVI":3,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T18:20:00+02:00":{"time":"2026-08-06T18:20:00+02:00","timekey":2026,"DPCP":0,"TMP":37.2,"HUM":21,"BAR":1011.9,"AZI":295,"WND":2.8800000000000003,"PCP":0,"SUN":385,"UVI":3,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T18:25:00+02:00":{"time":"2026-08-06T18:25:00+02:00","timekey":2026,"DPCP":0,"TMP":37.2,"HUM":22,"BAR":1011.9,"AZI":274,"WND":3.9600000000000004,"PCP":0,"SUN":368,"UVI":3,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T18:30:00+02:00":{"time":"2026-08-06T18:30:00+02:00","timekey":2026,"DPCP":0,"TMP":37.4,"HUM":21,"BAR":1011.8,"AZI":312,"WND":2.16,"PCP":0,"SUN":357,"UVI":3,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T18:35:00+02:00":{"time":"2026-08-06T18:35:00+02:00","timekey":2026,"DPCP":0,"TMP":37.8,"HUM":21,"BAR":1011.8,"AZI":240,"WND":5.04,"PCP":0,"SUN":348,"UVI":3,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T18:40:00+02:00":{"time":"2026-08-06T18:40:00+02:00","timekey":2026,"DPCP":0,"TMP":37.6,"HUM":21,"BAR":1011.8,"AZI":262,"WND":5.04,"PCP":0,"SUN":337,"UVI":3,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T18:45:00+02:00":{"time":"2026-08-06T18:45:00+02:00","timekey":2026,"DPCP":0,"TMP":37.2,"HUM":22,"BAR":1011.7,"AZI":310,"WND":5.04,"PCP":0,"SUN":322,"UVI":3,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T18:50:00+02:00":{"time":"2026-08-06T18:50:00+02:00","timekey":2026,"DPCP":0,"TMP":37.1,"HUM":21,"BAR":1011.7,"AZI":332,"WND":2.8800000000000003,"PCP":0,"SUN":311,"UVI":2,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T18:55:00+02:00":{"time":"2026-08-06T18:55:00+02:00","timekey":2026,"DPCP":0,"TMP":37.2,"HUM":21,"BAR":1011.6,"AZI":131,"WND":2.16,"PCP":0,"SUN":294,"UVI":2,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T19:00:00+02:00":{"time":"2026-08-06T19:00:00+02:00","timekey":2026,"DPCP":0,"TMP":37.6,"HUM":21,"BAR":1011.6,"AZI":251,"WND":5.04,"PCP":0,"SUN":286,"UVI":2,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T19:05:00+02:00":{"time":"2026-08-06T19:05:00+02:00","timekey":2026,"DPCP":0,"TMP":37.6,"HUM":21,"BAR":1011.6,"AZI":257,"WND":3.9600000000000004,"PCP":0,"SUN":271,"UVI":2,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T19:10:00+02:00":{"time":"2026-08-06T19:10:00+02:00","timekey":2026,"DPCP":0,"TMP":37.5,"HUM":21,"BAR":1011.6,"AZI":280,"WND":2.8800000000000003,"PCP":0,"SUN":258,"UVI":2,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T19:15:00+02:00":{"time":"2026-08-06T19:15:00+02:00","timekey":2026,"DPCP":0,"TMP":37.4,"HUM":21,"BAR":1011.5,"AZI":284,"WND":3.9600000000000004,"PCP":0,"SUN":246,"UVI":2,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T19:20:00+02:00":{"time":"2026-08-06T19:20:00+02:00","timekey":2026,"DPCP":0,"TMP":37.2,"HUM":21,"BAR":1011.6,"AZI":268,"WND":5.04,"PCP":0,"SUN":232,"UVI":2,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T19:25:00+02:00":{"time":"2026-08-06T19:25:00+02:00","timekey":2026,"DPCP":0,"TMP":37.3,"HUM":21,"BAR":1011.5,"AZI":252,"WND":2.8800000000000003,"PCP":0,"SUN":220,"UVI":2,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T19:30:00+02:00":{"time":"2026-08-06T19:30:00+02:00","timekey":2026,"DPCP":0,"TMP":37.5,"HUM":21,"BAR":1011.5,"AZI":225,"WND":3.9600000000000004,"PCP":0,"SUN":201,"UVI":1,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T19:35:00+02:00":{"time":"2026-08-06T19:35:00+02:00","timekey":2026,"DPCP":0,"TMP":37.6,"HUM":21,"BAR":1011.5,"AZI":255,"WND":5.04,"PCP":0,"SUN":188,"UVI":1,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T19:40:00+02:00":{"time":"2026-08-06T19:40:00+02:00","timekey":2026,"DPCP":0,"TMP":37.4,"HUM":21,"BAR":1011.5,"AZI":267,"WND":6.12,"PCP":0,"SUN":173,"UVI":1,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T19:45:00+02:00":{"time":"2026-08-06T19:45:00+02:00","timekey":2026,"DPCP":0,"TMP":37.2,"HUM":22,"BAR":1011.5,"AZI":259,"WND":6.12,"PCP":0,"SUN":147,"UVI":1,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T19:50:00+02:00":{"time":"2026-08-06T19:50:00+02:00","timekey":2026,"DPCP":0,"TMP":37.2,"HUM":21,"BAR":1011.5,"AZI":269,"WND":2.8800000000000003,"PCP":0,"SUN":106,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T19:55:00+02:00":{"time":"2026-08-06T19:55:00+02:00","timekey":2026,"DPCP":0,"TMP":37.1,"HUM":21,"BAR":1011.5,"AZI":230,"WND":3.9600000000000004,"PCP":0,"SUN":87,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T20:00:00+02:00":{"time":"2026-08-06T20:00:00+02:00","timekey":2026,"DPCP":0,"TMP":37.1,"HUM":21,"BAR":1011.5,"AZI":260,"WND":3.9600000000000004,"PCP":0,"SUN":99,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T20:05:00+02:00":{"time":"2026-08-06T20:05:00+02:00","timekey":2026,"DPCP":0,"TMP":36.9,"HUM":22,"BAR":1011.6,"AZI":263,"WND":5.04,"PCP":0,"SUN":106,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T20:10:00+02:00":{"time":"2026-08-06T20:10:00+02:00","timekey":2026,"DPCP":0,"TMP":36.9,"HUM":22,"BAR":1011.6,"AZI":272,"WND":2.8800000000000003,"PCP":0,"SUN":99,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T20:15:00+02:00":{"time":"2026-08-06T20:15:00+02:00","timekey":2026,"DPCP":0,"TMP":37,"HUM":22,"BAR":1011.6,"AZI":282,"WND":6.12,"PCP":0,"SUN":90,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T20:20:00+02:00":{"time":"2026-08-06T20:20:00+02:00","timekey":2026,"DPCP":0,"TMP":36.6,"HUM":22,"BAR":1011.6,"AZI":274,"WND":3.9600000000000004,"PCP":0,"SUN":79,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T20:25:00+02:00":{"time":"2026-08-06T20:25:00+02:00","timekey":2026,"DPCP":0,"TMP":36.5,"HUM":22,"BAR":1011.7,"AZI":274,"WND":3.9600000000000004,"PCP":0,"SUN":70,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T20:30:00+02:00":{"time":"2026-08-06T20:30:00+02:00","timekey":2026,"DPCP":0,"TMP":36.4,"HUM":22,"BAR":1011.7,"AZI":273,"WND":2.8800000000000003,"PCP":0,"SUN":61,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T20:35:00+02:00":{"time":"2026-08-06T20:35:00+02:00","timekey":2026,"DPCP":0,"TMP":36.4,"HUM":22,"BAR":1011.7,"AZI":269,"WND":3.9600000000000004,"PCP":0,"SUN":53,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T20:40:00+02:00":{"time":"2026-08-06T20:40:00+02:00","timekey":2026,"DPCP":0,"TMP":36.3,"HUM":22,"BAR":1011.7,"AZI":263,"WND":2.8800000000000003,"PCP":0,"SUN":43,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T20:45:00+02:00":{"time":"2026-08-06T20:45:00+02:00","timekey":2026,"DPCP":0,"TMP":36.3,"HUM":22,"BAR":1011.8,"AZI":256,"WND":2.8800000000000003,"PCP":0,"SUN":36,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T20:50:00+02:00":{"time":"2026-08-06T20:50:00+02:00","timekey":2026,"DPCP":0,"TMP":36.3,"HUM":22,"BAR":1011.8,"AZI":251,"WND":2.8800000000000003,"PCP":0,"SUN":29,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T20:55:00+02:00":{"time":"2026-08-06T20:55:00+02:00","timekey":2026,"DPCP":0,"TMP":36.2,"HUM":22,"BAR":1011.8,"AZI":257,"WND":3.9600000000000004,"PCP":0,"SUN":24,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T21:00:00+02:00":{"time":"2026-08-06T21:00:00+02:00","timekey":2026,"DPCP":0,"TMP":36,"HUM":23,"BAR":1011.9,"AZI":265,"WND":2.16,"PCP":0,"SUN":20,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T21:05:00+02:00":{"time":"2026-08-06T21:05:00+02:00","timekey":2026,"DPCP":0,"TMP":35.8,"HUM":23,"BAR":1011.9,"AZI":239,"WND":2.8800000000000003,"PCP":0,"SUN":16,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T21:10:00+02:00":{"time":"2026-08-06T21:10:00+02:00","timekey":2026,"DPCP":0,"TMP":35.4,"HUM":23,"BAR":1011.9,"AZI":257,"WND":3.9600000000000004,"PCP":0,"SUN":13,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T21:15:00+02:00":{"time":"2026-08-06T21:15:00+02:00","timekey":2026,"DPCP":0,"TMP":35.1,"HUM":23,"BAR":1012,"AZI":270,"WND":2.8800000000000003,"PCP":0,"SUN":10,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T21:20:00+02:00":{"time":"2026-08-06T21:20:00+02:00","timekey":2026,"DPCP":0,"TMP":34.8,"HUM":23,"BAR":1012.1,"AZI":277,"WND":2.16,"PCP":0,"SUN":7,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T21:25:00+02:00":{"time":"2026-08-06T21:25:00+02:00","timekey":2026,"DPCP":0,"TMP":34.6,"HUM":24,"BAR":1012.1,"AZI":271,"WND":2.8800000000000003,"PCP":0,"SUN":4,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T21:30:00+02:00":{"time":"2026-08-06T21:30:00+02:00","timekey":2026,"DPCP":0,"TMP":34.4,"HUM":24,"BAR":1012.1,"AZI":253,"WND":3.9600000000000004,"PCP":0,"SUN":2,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T21:35:00+02:00":{"time":"2026-08-06T21:35:00+02:00","timekey":2026,"DPCP":0,"TMP":34.2,"HUM":24,"BAR":1012.2,"AZI":252,"WND":2.16,"PCP":0,"SUN":1,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T21:40:00+02:00":{"time":"2026-08-06T21:40:00+02:00","timekey":2026,"DPCP":0,"TMP":34,"HUM":24,"BAR":1012.2,"AZI":256,"WND":2.16,"PCP":0,"SUN":1,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T21:45:00+02:00":{"time":"2026-08-06T21:45:00+02:00","timekey":2026,"DPCP":0,"TMP":33.8,"HUM":24,"BAR":1012.3,"AZI":259,"WND":2.8800000000000003,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T21:50:00+02:00":{"time":"2026-08-06T21:50:00+02:00","timekey":2026,"DPCP":0,"TMP":33.7,"HUM":24,"BAR":1012.3,"AZI":259,"WND":2.8800000000000003,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T21:55:00+02:00":{"time":"2026-08-06T21:55:00+02:00","timekey":2026,"DPCP":0,"TMP":33.5,"HUM":24,"BAR":1012.4,"AZI":254,"WND":2.8800000000000003,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T22:00:00+02:00":{"time":"2026-08-06T22:00:00+02:00","timekey":2026,"DPCP":0,"TMP":33.4,"HUM":24,"BAR":1012.4,"AZI":246,"WND":2.16,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T22:05:00+02:00":{"time":"2026-08-06T22:05:00+02:00","timekey":2026,"DPCP":0,"TMP":33.2,"HUM":25,"BAR":1012.4,"AZI":253,"WND":2.16,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T22:10:00+02:00":{"time":"2026-08-06T22:10:00+02:00","timekey":2026,"DPCP":0,"TMP":33.1,"HUM":25,"BAR":1012.4,"AZI":256,"WND":1.08,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T22:15:00+02:00":{"time":"2026-08-06T22:15:00+02:00","timekey":2026,"DPCP":0,"TMP":33,"HUM":26,"BAR":1012.5,"AZI":257,"WND":1.08,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T22:20:00+02:00":{"time":"2026-08-06T22:20:00+02:00","timekey":2026,"DPCP":0,"TMP":32.9,"HUM":26,"BAR":1012.6,"AZI":257,"WND":1.08,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T22:25:00+02:00":{"time":"2026-08-06T22:25:00+02:00","timekey":2026,"DPCP":0,"TMP":32.8,"HUM":27,"BAR":1012.6,"AZI":257,"WND":1.08,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T22:30:00+02:00":{"time":"2026-08-06T22:30:00+02:00","timekey":2026,"DPCP":0,"TMP":32.7,"HUM":25,"BAR":1012.7,"AZI":257,"WND":1.08,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T22:35:00+02:00":{"time":"2026-08-06T22:35:00+02:00","timekey":2026,"DPCP":0,"TMP":32.6,"HUM":26,"BAR":1012.7,"AZI":257,"WND":2.16,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T22:40:00+02:00":{"time":"2026-08-06T22:40:00+02:00","timekey":2026,"DPCP":0,"TMP":32.4,"HUM":26,"BAR":1012.8,"AZI":256,"WND":2.8800000000000003,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T22:45:00+02:00":{"time":"2026-08-06T22:45:00+02:00","timekey":2026,"DPCP":0,"TMP":32.2,"HUM":26,"BAR":1012.8,"AZI":227,"WND":2.8800000000000003,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T22:50:00+02:00":{"time":"2026-08-06T22:50:00+02:00","timekey":2026,"DPCP":0,"TMP":32.1,"HUM":26,"BAR":1012.9,"AZI":224,"WND":1.08,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T23:00:00+02:00":{"time":"2026-08-06T23:00:00+02:00","timekey":2026,"DPCP":0,"TMP":31.9,"HUM":27,"BAR":1012.9,"AZI":224,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T23:05:00+02:00":{"time":"2026-08-06T23:05:00+02:00","timekey":2026,"DPCP":0,"TMP":31.7,"HUM":27,"BAR":1013,"AZI":224,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T23:10:00+02:00":{"time":"2026-08-06T23:10:00+02:00","timekey":2026,"DPCP":0,"TMP":31.5,"HUM":28,"BAR":1013,"AZI":224,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T23:15:00+02:00":{"time":"2026-08-06T23:15:00+02:00","timekey":2026,"DPCP":0,"TMP":31.2,"HUM":29,"BAR":1013,"AZI":224,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T23:20:00+02:00":{"time":"2026-08-06T23:20:00+02:00","timekey":2026,"DPCP":0,"TMP":31,"HUM":31,"BAR":1013,"AZI":224,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T23:25:00+02:00":{"time":"2026-08-06T23:25:00+02:00","timekey":2026,"DPCP":0,"TMP":30.8,"HUM":31,"BAR":1013,"AZI":224,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T23:30:00+02:00":{"time":"2026-08-06T23:30:00+02:00","timekey":2026,"DPCP":0,"TMP":30.6,"HUM":32,"BAR":1013,"AZI":224,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T23:35:00+02:00":{"time":"2026-08-06T23:35:00+02:00","timekey":2026,"DPCP":0,"TMP":30.4,"HUM":32,"BAR":1013.1,"AZI":224,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null},"2026-08-06T23:40:00+02:00":{"time":"2026-08-06T23:40:00+02:00","timekey":2026,"DPCP":0,"TMP":30.3,"HUM":32,"BAR":1013.1,"AZI":224,"WND":0,"PCP":0,"SUN":0,"UVI":0,"PM1":null,"PM25":null,"PM10":null,"AQI":null}}}}`