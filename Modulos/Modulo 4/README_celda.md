# Módulo 4 — Celda robotizada | IntegraFlux

## ¿Qué es esta celda?

Es la celda de paletizado de la línea de quesos. Antes el paletizado se hacía a mano. Ahora un robot ABB IRB 460 toma cada caja de queso al final de una banda y arma el pallet, que lleva 3 pisos de 4 cajas (12 cajas). La celda se simula en ABB RobotStudio y se arranca y se detiene desde Node-RED.

![Celda en RobotStudio](Evidencias/layout_celda.png)

| Dato | Valor |
|---|---|
| Robot | ABB IRB 460 (110 kg, alcance 2,4 m) |
| Herramienta | Gripper de vacío (ventosa) |
| Pallet | 3 pisos × 4 cajas = 12 cajas |
| Software | ABB RobotStudio, IoT Gateway, Node-RED |
| Control | START / STOP desde Node-RED por OPC UA y MQTT |

## Índice

| Archivo | Qué contiene |
|---|---|
| [Diseño y selección de la celda](01_Diseno_y_seleccion.md) | Componentes, flujo del producto, robot y gripper |
| [Lógica de la estación](02_Logica_estacion.md) | Smart Components, señales y secuencia |
| [RAPID y variables Node-RED](03_RAPID_y_variables.md) | Variables, señales, rutinas y estados |
| [Simulación funcional](04_Simulacion.md) | Cómo se corre y qué se observa |
| [Seguridad y riesgos](05_Seguridad.md) | Zona de seguridad, STOP, matriz de riesgos |
| [Comunicación Portátil 3](06_Comunicaciones.md) | Arquitectura y flujo de Node-RED |

## Carpetas

```
Archivos_RobotStudio/   estación (Pack & Go)
RAPID/                  código del controlador
Comunicaciones/         flujo de Node-RED (JSON)
Evidencias/             capturas, videos y registros
```
