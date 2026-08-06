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

