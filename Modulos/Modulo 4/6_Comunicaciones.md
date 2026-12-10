# Comunicación Portátil 3

**Estado:** arquitectura descrita a partir del video. Falta el JSON exportado y los datos de conexión.

## Información visible en la presentación

La diapositiva muestra RobotStudio y un flujo Node-RED.

![Flujo de Node-RED](Evidencias/nodered_flujo.png)

## Desarrollo técnico

### Arquitectura

```
Panel / SCADA  <--MQTT-->  Node-RED  <--OPC UA-->  ABB IoT Gateway  <-->  RobotStudio
                          (127.0.0.1:1880)                               (Controlador_PalletQ)
```

- **ABB IoT Gateway** publica las variables del controlador por OPC UA.
- **Node-RED** lee esas variables y escribe `cmdRun`.
- **MQTT** lleva los datos hacia el SCADA y trae los comandos de START y STOP.

En Node-RED hay dos brokers configurados: `Mosquitto Local` y `HiveMQ Public`. Falta anotar cuál se usa.

### Variables y sentido de la comunicación

| Variable | Sentido | Operación |
|---|---|---|
| `cmdRun` | Node-RED → robot | Escritura (1 = START, 0 = STOP) |
| `robotReady` | Robot → Node-RED | Lectura |
| `robotBusy` | Robot → Node-RED | Lectura |
| `cycleCount` | Robot → Node-RED | Lectura |
| `nCajas` | — | No se lee en el flujo actual |

Las variables se identifican en OPC UA así (por confirmar el número `ns`):

```
ns=3;s=Controlador_PalletQ/RAPID/T_ROB1/Module1/<variable>
```

### Flujo de Node-RED

| Parte del flujo | Nodos | Qué hace |
|---|---|---|
| Explorar el servidor | `Explorar servidor`, `OPC UA Browser`, `Listar objetos OPC UA`, `Respuesta OPC UA` | Lista los objetos que ofrece el servidor OPC UA |
| Leer el estado | `Leer robotReady`, `Leer robotBusy`, `Leer cycleCount`, `Leer variables ABB` | Lee las variables del robot |
| Publicar datos | `Preparar datos MQTT`, `Publicar datos ABB` | Da formato a los datos y los publica por MQTT |
| START y STOP | `START ABB`, `STOP ABB`, `Control ABB`, `Respuesta START STOP` | Botones que escriben `cmdRun` |
| Comandos remotos | `Recibir comandos SCADA`, `Convertir comandos SCADA`, `Control ABB` | Reciben un comando por MQTT y escriben `cmdRun` |

### Datos de conexión

| Dato | Valor |
|---|---|
| Panel de Node-RED | `http://127.0.0.1:1880` |
| Endpoint OPC UA | Pendiente |
| Broker MQTT en uso | Pendiente |
| Tópico de datos del robot | Pendiente |
| Tópico de comandos | Pendiente |
| Formato del comando | Pendiente |

No se publican contraseñas ni direcciones internas en el repositorio.

### Orden para arrancar

1. Abrir la estación y dar Play. El robot queda en `do_Ready = 1`.
2. Iniciar ABB IoT Gateway.
3. Iniciar Node-RED y revisar que los nodos OPC UA digan *active reading* y *session active*.
4. Enviar START.

### Notas

- No hay que tener dos IoT Gateway ni dos Node-RED apuntando al mismo controlador.
- No se renombran las variables ni las señales, porque el flujo depende de esos nombres.
- Con IoT Gateway apagado el robot no debe moverse solo.

## Evidencias requeridas

JSON exportado, diagrama y evidencia de comunicación extremo a extremo.

> **Subir:**
> - `Comunicaciones/flujo_nodered.json`: en Node-RED, menú → *Exportar* → *todos los flujos*. Antes de subirlo, buscar `user` y `password` para no publicar credenciales.
> - `Evidencias/nodered_flujo.png`: captura del flujo (ya está una).
> - `Evidencias/comunicacion_extremo_a_extremo.mp4`: video donde se envía START desde Node-RED y el robot responde (o enlace).

## Registro de validación

| Prueba o revisión | Condición inicial | Resultado esperado | Resultado observado | Evidencia | Estado |
|---|---|---|---|---|---|
| Lectura de variables | IoT Gateway y Node-RED activos | Node-RED muestra `robotReady`, `robotBusy` y `cycleCount` | Se ve en el video que Node-RED lee `robotBusy` | Video de simulación (por subir) | Observado en video, sin medición |
| Escritura de `cmdRun` | Robot en reposo | START y STOP cambian `cmdRun` | El nodo `Control ABB` muestra *value written* | Video de simulación (por subir) | Observado en video, sin medición |
| START hace mover al robot | Robot en `do_Ready = 1` | El robot empieza el ciclo | Sin registro del recorrido completo | Pendiente | No verificado |
| Publicación MQTT | Broker en línea | Los datos llegan al SCADA | El nodo `Publicar datos ABB` aparece conectado | Pendiente | No verificado |
| Reinicio con conexión activa | Contadores con valor | Vuelven a 0 sin perder la conexión | Sin registro | Pendiente | No verificado |
