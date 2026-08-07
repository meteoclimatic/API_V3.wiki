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

</table>


    },
    "AZI": {
        "label": "Dirección del viento",
        "type": "int",
        "units": "º",
        "range": {
            "min": 0,
            "max": 360
        },
        "current": {
            "sensor": "AZI"
        }
    },
    "WND": {
        "label": "Velocidad del viento",
        "type": "float",
        "units": "m/s",
        "range": {
            "min": 0,
            "max": 70
        },
        "current": {
            "sensor": "WND"
        },
        "extremes": {
            "daily": {
                "max": {
                    "sensor": "DGST",
                    "label": "Racha máxima"
                }
            },
            "monthly": {
                "max": {
                    "sensor": "MGST",
                    "label": "Racha máxima"
                }
            },
            "yearly": {
                "max": {
                    "sensor": "YGST",
                    "label": "Racha máxima"
                }
            }
        }
    },
    "PCP": {
        "label": "Precipitación",
        "type": "float",
        "units": "mm",
        "range": {
            "min": 0,
            "max": 9999
        },
        "current": {
            "sensor": "PCP"
        },
        "extremes": {
            "daily": {
                "max": {
                    "sensor": "DPCP",
                    "label": "Precipitación acumulada"
                },
                "range": {
                    "min": 0,
                    "max": 9999
                }
            },
            "monthly": {
                "max": {
                    "sensor": "MPCP",
                    "label": "Precipitación acumulada"
                },
                "range": {
                    "min": 0,
                    "max": 9999
                }
            },
            "yearly": {
                "max": {
                    "sensor": "YPCP",
                    "label": "Precipitación acumulada"
                },
                "range": {
                    "min": 0,
                    "max": 9999
                }
            }
        }
    },
    "SUN": {
        "label": "Radiación solar",
        "type": "int",
        "units": "W/m2",
        "range": {
            "min": 0,
            "max": 1380
        },
        "current": {
            "sensor": "SUN"
        },
        "extremes": {
            "daily": {
                "max": {
                    "sensor": "DSUN",
                    "label": "Radiación solar máxima"
                }
            },
            "monthly": {
                "max": {
                    "sensor": "MSUN",
                    "label": "Radiación solar máxima"
                }
            },
            "yearly": {
                "max": {
                    "sensor": "YSUN",
                    "label": "Radiación solar máxima"
                }
            }
        }
    },
    "UVI": {
        "label": "Índice UV",
        "type": "int",
        "units": "/6",
        "range": {
            "min": 0,
            "max": 9999
        },
        "current": {
            "sensor": "UVI"
        },
        "extremes": {
            "daily": {
                "max": {
                    "sensor": "DUVI",
                    "label": "Índice UV máximo"
                }
            },
            "monthly": {
                "max": {
                    "sensor": "MUVI",
                    "label": "Índice UV máximo"
                }
            },
            "yearly": {
                "max": {
                    "sensor": "YUVI",
                    "label": "Índice UV máximo"
                }
            }
        }
    },
    "PM1": {
        "label": "Partículas PM1",
        "type": "int",
        "units": "µg/m3",
        "range": {
            "min": 0,
            "max": 500
        },
        "current": {
            "sensor": "PM1"
        },
        "extremes": {
            "daily": {
                "max": {
                    "sensor": "DHPM1",
                    "label": "PM1 máximo"
                },
                "min": {
                    "sensor": "DLPM1",
                    "label": "PM1 mínimo"
                }
            },
            "monthly": {
                "max": {
                    "sensor": "MHPM1",
                    "label": "PM1 máximo"
                },
                "min": {
                    "sensor": "MLPM1",
                    "label": "PM1 mínimo"
                }
            },
            "yearly": {
                "max": {
                    "sensor": "YHPM1",
                    "label": "PM1 máximo"
                },
                "min": {
                    "sensor": "YLPM1",
                    "label": "PM1 mínimo"
                }
            }
        }
    },
    "PM25": {
        "label": "Partículas PM2.5",
        "type": "int",
        "units": "µg/m3",
        "range": {
            "min": 0,
            "max": 500
        },
        "current": {
            "sensor": "PM25"
        },
        "extremes": {
            "daily": {
                "max": {
                    "sensor": "DHPM25",
                    "label": "PM2.5 máximo"
                },
                "min": {
                    "sensor": "DLPM25",
                    "label": "PM2.5 mínimo"
                }
            },
            "monthly": {
                "max": {
                    "sensor": "MHPM25",
                    "label": "PM2.5 máximo"
                },
                "min": {
                    "sensor": "MLPM25",
                    "label": "PM2.5 mínimo"
                }
            },
            "yearly": {
                "max": {
                    "sensor": "YHPM25",
                    "label": "PM2.5 máximo"
                },
                "min": {
                    "sensor": "YLPM25",
                    "label": "PM2.5 mínimo"
                }
            }
        }
    },
    "PM10": {
        "label": "Partículas PM10",
        "type": "int",
        "units": "µg/m3",
        "range": {
            "min": 0,
            "max": 500
        },
        "current": {
            "sensor": "PM10"
        },
        "extremes": {
            "daily": {
                "max": {
                    "sensor": "DHPM10",
                    "label": "PM10 máximo"
                },
                "min": {
                    "sensor": "DLPM10",
                    "label": "PM10 mínimo"
                }
            },
            "monthly": {
                "max": {
                    "sensor": "MHPM10",
                    "label": "PM10 máximo"
                },
                "min": {
                    "sensor": "MLPM10",
                    "label": "PM10 mínimo"
                }
            },
            "yearly": {
                "max": {
                    "sensor": "YHPM10",
                    "label": "PM10 máximo"
                },
                "min": {
                    "sensor": "YLPM10",
                    "label": "PM10 mínimo"
                }
            }
        }
    },
    "AQI": {
        "label": "Índice de calidad del aire (AQI)",
        "type": "int",
        "units": "/6",
        "range": {
            "min": 0,
            "max": 6
        },
        "current": {
            "sensor": "AQI"
        },
        "extremes": {
            "daily": {
                "max": {
                    "sensor": "DHAQI",
                    "label": "AQI máxima"
                },
                "min": {
                    "sensor": "DLAQI",
                    "label": "AQI mínima"
                }
            },
            "monthly": {
                "max": {
                    "sensor": "MHAQI",
                    "label": "AQI máxima"
                },
                "min": {
                    "sensor": "MLAQI",
                    "label": "AQI mínima"
                }
            },
            "yearly": {
                "max": {
                    "sensor": "YHAQI",
                    "label": "AQI máxima"
                },
                "min": {
                    "sensor": "YLAQI",
                    "label": "AQI mínima"
                }
            }
        }
    }
}


