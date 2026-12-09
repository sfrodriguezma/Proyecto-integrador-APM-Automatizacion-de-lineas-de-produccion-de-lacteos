# Módulo 8 · Comunicaciones

Equipo INTEGRAFLUX · APM 2026-2 · Línea de quesos (empaque)

Arquitectura de comunicaciones de los **tres portátiles** del reto SCADA. Dentro de cada portátil los programas se hablan con protocolos industriales; **entre portátiles todo viaja por MQTT**, con Node-RED como traductor.

## Contenido de la carpeta

| Archivo / carpeta | Qué es |
|---|---|
| `arquitectura_comunicaciones.jpg` | Diagrama de los tres portátiles con sus protocolos |
| `flujos/` | Flujos de Node-RED de cada portátil (PLC con NX, robot ABB, SCADA) |
| `simuladores/` | `3_SIMULADOR_PLC.json` y `2_SIMULADOR_ROBOT_STUDIO.json`: publican los mismos topics, **solo para pruebas** sin equipos reales |
| `evidencias/` | Capturas del broker o del debug y el video de la prueba |

## Arquitectura

**Portátil 1 · PLC + gemelo digital**
- Studio 5000 y Logix Emulate (PLC virtual) ⇄ RSLinx por el **protocolo interno de Rockwell**
- Siemens NX (gemelo digital) ⇄ RSLinx por **OPC DA**
- RSLinx ⇄ Node-RED por **Ethernet**

**Portátil 2 · Robot ABB**
- RobotStudio y robot ABB ⇄ IoT Gateway por el **protocolo interno de ABB**
- IoT Gateway (servidor OPC UA) ⇄ Node-RED por **OPC UA**

**Portátil 3 · SCADA (Node-RED + Dashboard)**
- Se suscribe por **MQTT** a los tags de los portátiles 1 y 2 y publica los mandos hacia ellos.

## Protocolos

| Enlace | Protocolo |
|---|---|
| Logix Emulate ⇄ RSLinx | Protocolo interno de Rockwell |
| Siemens NX ⇄ RSLinx | OPC DA |
| RSLinx ⇄ Node-RED | Ethernet |
| RobotStudio / robot ⇄ IoT Gateway | Protocolo interno de ABB |
| IoT Gateway ⇄ Node-RED | OPC UA |
| Entre portátiles | MQTT |

## Broker MQTT

- Servidor: `broker.hivemq.com` · puerto `1883` · sin TLS · MQTT 3.1.1 · QoS 1 · sin retain
- **Es un broker público de pruebas, sin seguridad.** No usar con datos reales.

## Topics: el SCADA lee 14 señales

| Tag / topic | Origen | Tipo | Descripción |
|---|---|---|---|
| `MARCHA` | PLC | BOOL | 1 = línea en marcha |
| `FALLA` | PLC | BOOL | 1 = falla enclavada (queda hasta RESET) |
| `FALLA_COD` | PLC | DINT | 0 sin falla · 1 A1 · 2 E1 · 3 B1 · 4 E3 |
| `ESTADO` | PLC | DINT | Paso de la rama principal: 0 E0 · 1 A1 · 2 E1 · 3 E2 · 4 E3 · 5 E4 |
| `ESTADO_B` | PLC | DINT | Paso de la rama B: 0 ninguno · 1 B1 · 2 B2 · 3 B3 |
| `M1_banda1` | PLC | BOOL | Banda 1 en marcha (quesos) |
| `M2_banda2` | PLC | BOOL | Banda 2 en marcha (cajas vacías) |
| `M3_banda3` | PLC | BOOL | Banda 3 en marcha (cajas llenas) |
| `PIST_extender` | PLC | BOOL | Pistón extendido |
| `CONT_S2.ACC` | PLC | DINT | Quesos contados en la caja actual |
| `CAJAS_LLENAS.ACC` | PLC | DINT | Cajas llenas contadas |
| `unal/apm2026-2/abb/ready` | Robot | BOOL | Robot listo |
| `unal/apm2026-2/abb/busy` | Robot | BOOL | Robot ocupado (rutina en curso) |
| `unal/apm2026-2/abb/cycles` | Robot | DINT | Ciclos del robot |

Los tags del PLC se publican con su **nombre simple** como topic. Los del robot llevan el prefijo `unal/apm2026-2/abb/`.

## Topics: el SCADA escribe 5 mandos

| Tag / topic | Destino | Tipo | Descripción |
|---|---|---|---|
| `START` | PLC | BOOL | Pulso: 1 al pulsar, 0 al soltar |
| `STOP` | PLC | BOOL | Pulso: 1 al pulsar, 0 al soltar |
| `RESET` | PLC | BOOL | Pulso: 1 al pulsar, 0 al soltar |
| `CONT_S2.PRE` | PLC | DINT | Quesos por caja (preset) |
| `unal/apm2026-2/abb/command` | Robot | BOOL | Comando de ciclo al robot |

## Coordinación con el robot

El SCADA pone `command = 1` cuando la rama B llega al paso B2 (`ESTADO_B = 2`). Lo regresa a 0 al terminar la ventana de espera (5 s, configurable) o cuando termina B2. Cada START deja en cero el robot y la estiba.

## Cómo probar

1. Importar el flujo de cada portátil y configurar el mismo broker.
2. **Sin equipos reales:** importar los simuladores. Publican los mismos topics.
3. En el portátil 3, abrir el Dashboard y confirmar que el PLC y el ABB aparecen en verde en la cabecera.
4. Pulsar START o STOP y comprobar la respuesta en NX o en RobotStudio.

## Seguridad

- El STOP del SCADA es una **parada operativa**. No reemplaza la seguridad de la celda ABB.
- Antes de subir los flujos al repositorio, revisar que no contengan usuarios ni contraseñas del broker.

## Limitaciones y mejoras

- Probado solo con simuladores y con un broker público de pruebas.
- Mejoras: broker propio con usuario y cifrado (TLS), OPC UA directo con el PLC, un latido para detectar enlaces caídos y prueba con los equipos reales.
