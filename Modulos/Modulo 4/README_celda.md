# Módulo 4 — Celda robotizada | IntegraFlux

**Estado: documentación en construcción.** Lo que aparece como "No verificado" todavía no tiene una prueba registrada. No se certifica que las pruebas estén aprobadas.

Base: diapositivas 23–28 de la presentación final. La rúbrica pide diseño y justificación, alternativas, simulación en RobotStudio, RAPID y análisis de riesgos con mitigación.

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

| Archivo | Qué contiene | Estado |
|---|---|---|
| [Diseño y selección de la celda](01_Diseno_y_seleccion.md) | Componentes, flujo del producto, robot y gripper | Falta justificar y comparar alternativas |
| [Lógica de la estación](02_Logica_estacion.md) | Smart Components, señales y secuencia | Descrito; falta confirmar 2 conexiones |
| [RAPID y variables Node-RED](03_RAPID_y_variables.md) | Variables, señales, rutinas y estados | Falta subir el código |
| [Simulación funcional](04_Simulacion.md) | Cómo se corre y qué se observa | Falta medir el tiempo de ciclo |
| [Seguridad y riesgos](05_Seguridad.md) | Zona de seguridad, STOP, matriz de riesgos | Matriz inicial por revisar |
| [Comunicación Portátil 3](06_Comunicaciones.md) | Arquitectura y flujo de Node-RED | Falta subir el JSON |

## Carpetas

```
Archivos_RobotStudio/   estación (Pack & Go)
RAPID/                  código del controlador
Comunicaciones/         flujo de Node-RED (JSON)
Evidencias/             capturas, videos y registros
```

Las carpetas se crean al subir los archivos. Para videos grandes se usan enlaces de acceso autorizado. No se reemplazan archivos existentes sin revisarlos.

## Archivos por subir

| Subir en | Archivo | De dónde sale | Se usa en |
|---|---|---|---|
| `Archivos_RobotStudio/` | `Paletizado_Quesos1.rspag` | RobotStudio: *Archivo → Compartir → Empaquetar* (Pack & Go) | 01, 02, 04 |
| `RAPID/` | `Module1.mod` | Pestaña *RAPID* → clic derecho en `Module1` → *Guardar módulo como* | 03 |
| `RAPID/` | Configuración de E/S (`EIO.cfg`) | Pestaña *Controlador* → *Guardar parámetros del sistema* | 03 |
| `Comunicaciones/` | `flujo_nodered.json` | Node-RED: menú → *Exportar* → todos los flujos. Revisar que no tenga usuarios ni contraseñas | 06 |
| `Evidencias/` | Videos de la demostración (o enlace) | Los videos ya grabados | 04, 05, 06 |
| `Evidencias/` | Ficha técnica del IRB 460 y del gripper | Hoja de datos del fabricante | 01 |
| `Evidencias/` | Matriz de riesgos revisada | Se parte de la tabla de `05_Seguridad.md` | 05 |

## Capturas sugeridas

Ya hay cinco capturas en `Evidencias/`, sacadas de los videos. Si se pueden tomar mejores, se reemplazan con el mismo nombre.

| Archivo | Qué muestra | Estado |
|---|---|---|
| `layout_celda.png` | Vista de toda la celda | Hecha |
| `station_logic.png` | Lógica de estación | Hecha |
| `sc_gripper.png` | Interior del gripper | Hecha |
| `zona_seguridad.png` | Zona roja y trayectoria de seguridad | Hecha |
| `nodered_flujo.png` | Flujo de Node-RED | Hecha |
| `vista_planta.png` | Celda desde arriba, con medidas | Por tomar |
| `io_simulator.png` | Señales de E/S en el simulador | Por tomar |
| `arbol_rapid.png` | Árbol de rutinas con `main` como punto de entrada | Por tomar |
| `pallet_completo.png` | Pallet con las 12 cajas | Por tomar |
| `tiempo_ciclo.png` | Cronómetro de la simulación al terminar un ciclo | Por tomar |
