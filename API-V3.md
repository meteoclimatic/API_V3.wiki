## URL

La URL de la API V3 de Meteoclimatic es:

**https://api.m11c.net/v3/station/**

De esta URL dependerán los diferentes endpoint en función de lo que vayamos a hacer con la API.

En el caso especial de los envíos con protocolos Ecowitt y Wunderground, no se usará https://api.m11c.net/v3/station sino http://api.m11c.net/v3/station

LA API funciona con un sistema combinado de código de estación y APIkey

## Funciones
|Función|Estado|Enlace|
|:-----:|:----:|:-----------:|
|Enviar datos de una estación|Disponible|[API Envío de Datos](https://github.com/meteoclimatic/API_V3/wiki/Env%C3%ADo-de-datos)|
|Obtener datos actuales de una estación|Disponible|[Consulta Datos Actuales](https://github.com/meteoclimatic/API_V3/wiki/Consulta-de-datos-actuales)|
|Obtener datos últimas 24 horas de una estación|Disponible|[Consulta Datos 24 horas](https://github.com/meteoclimatic/API_V3/wiki/Consulta-de-datos-24-horas)|
|Obtener datos de un conjunto de estaciones|En Desarrollo||

## Códigos de Error
|Código|Explicación|
|:----:|:---------:|
|200|Aceptado|
|401|Error en la identificación. La APIkey, el código de estación, o ambos a la vez, son incorrectos|
|429|Número de intentos excedido. Has enviado demasiadas veces una petición a la API y has superado el límite temporal|