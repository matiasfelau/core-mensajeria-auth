# core-mensajeria-auth

Paquete de Python para el módulo de autenticación del [Core de mensajería](https://github.com/matiasfelau/core-mensajeria), el servicio que comunicaba los módulos de un proyecto académico construido por varios equipos (UADE, 2024). Antes de entregar cada mensaje, el Core pregunta por RPC si el token es válido; este paquete recibe esas consultas y las responde.

> **In English:** Python package used by the authentication module of a RabbitMQ-based messaging hub. It receives token checks over RPC and answers them. Published on PyPI.

## Instalación

Publicado en [PyPI](https://pypi.org/project/Squad1CoreAuthenticator/):

```bash
pip install Squad1CoreAuthenticator
```

## Uso

```python
import json

import authenticator
import pika


def al_consultar(channel, method, headers, body):
    consulta = json.loads(body)

    if consulta['case'] == 'verify':            # el Core verifica el token de un mensaje
        valido = consulta['token'] == 'token-de-prueba'
        respuesta = 'True'
    else:                                       # un módulo o el panel inician sesión
        valido = consulta['password'] == 'demo'
        respuesta = 'token-de-prueba'

    if valido:
        authenticator.confirm(channel, method, headers, respuesta)
    else:
        authenticator.deny(channel, method, headers)


conexion = pika.BlockingConnection(pika.ConnectionParameters(
    host='localhost',
    credentials=pika.PlainCredentials('autenticacion', 'autenticacion-dev')))

authenticator.callback = al_consultar
authenticator.start_authenticator(conexion)
```

El ejemplo alcanza para probar el Core en tu máquina: usa las credenciales de desarrollo de [core-mensajeria](https://github.com/matiasfelau/core-mensajeria).

| Función | Qué hace |
|---|---|
| `start_authenticator(connection)` | Empieza a escuchar las consultas en otro hilo |
| `callback(channel, method, headers, body)` | Se reemplaza por la función que resuelve cada consulta |
| `confirm(channel, method, headers, body)` | Responde que es válida. Para una verificación, `body` tiene que ser `True` |
| `deny(channel, method, headers)` | La rechaza: responde un texto vacío |

## Licencia

[MIT](LICENSE). Proyecto finalizado en noviembre de 2024; el repositorio queda archivado como referencia.
