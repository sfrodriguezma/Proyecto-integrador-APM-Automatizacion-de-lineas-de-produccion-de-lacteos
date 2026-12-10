# Lógica de la estación

**Estado:** descrita a partir del video. Dos conexiones están por confirmar.

## Información visible en la presentación

La presentación muestra un diagrama de Smart Components en RobotStudio.

![Lógica de estación](Evidencias/station_logic.png)

## Desarrollo técnico

La lógica de estación simula lo que haría la planta: crear las cajas, moverlas por la banda y detectarlas. El programa RAPID decide cuándo se mueve el robot, y la lógica de estación hace que el entorno responda.

### Smart Components

| Componente | Función |
|---|---|
| `SimulationEvents` | Avisa cuando empieza la simulación (`SimulationStarted`) |
| `Source` | Crea una copia de `Caja_Queso3` |
| `LogicSRLatch` | Memoria que mantiene activo el avance de la banda |
| `LinearMover` | Mueve la caja 2000 mm en −X a 500 mm/s |
| `PlaneSensor` | Plano de 100 × 300 mm que detecta la caja en el punto de recogida |
| `SC_GripperPrueba` | Ventosa del robot (ver abajo) |

### Señales con el controlador

| Señal | Dirección | Conexión | Qué significa |
|---|---|---|---|
| `entrada1` | Estación → robot | `PlaneSensor.SensorOut` → `entrada1` | Hay una caja lista para recoger |
| `di_Reset` | Estación → robot | `SimulationStarted` → `di_Reset` | Reinicia los contadores al iniciar la simulación |
| `salida1` | Robot → estación | `salida1` → `DI_Attach` del gripper | 1 sujeta la caja, 0 la suelta |
| `salida2` | Robot → estación | `salida2` → `Source` (por confirmar) | Pide una caja nueva |

Por confirmar: qué señal activa exactamente el `Execute` de `Source`, y si `SensorOut` también va al `Reset` de `LogicSRLatch` para detener la banda.

### Condiciones iniciales

- La simulación empieza con el robot en HOME y `cmdRun` en `FALSE`.
- `SimulationStarted` activa `di_Reset`, y `nCajas` y `cycleCount` vuelven a 0.
- El robot espera la orden START antes de moverse.

### Detección del producto

El `PlaneSensor` detecta la caja cuando llega al final de la banda y activa `entrada1`. El robot espera esa señal antes de bajar a recogerla.

### Agarre y liberación

![Gripper](Evidencias/sc_gripper.png)

El gripper tiene un `LineSensor` de 20 mm bajo la ventosa, un `Attacher`, un `Detacher` y una compuerta NOT.

- Con `DI_Attach = 1` y la caja bajo la ventosa, el `Attacher` pega la caja al gripper.
- Con `DI_Attach = 0`, la compuerta NOT activa el `Detacher` y la caja se suelta.

### Recuperación de fallas

- STOP desde Node-RED: el robot se congela y al dar START sigue desde el mismo punto.
- `di_Reset`: cancela el ciclo y el robot vuelve a HOME.
- Si el robot toca la zona de seguridad, se detiene (ver `05_Seguridad.md`).

### Decisión de diseño: sin compuerta AND

Se probó una compuerta AND entre `SensorOut` y `do_Running`. Con ella el programa se quedaba esperando `entrada1`, así que se quitó y `SensorOut` va directo a `entrada1`.

## Evidencias requeridas

Capturas legibles y exportación de la estación.

> **Subir:**
> - `Archivos_RobotStudio/Paletizado_Quesos1.rspag` (Pack & Go de la estación).
> - Una captura más grande de la pestaña *Lógica de estación*, si se puede, como `Evidencias/station_logic.png`.
> - `Evidencias/io_simulator.png`: ventana del simulador de E/S con `entrada1`, `salida1` y `salida2`.

## Registro de validación

| Prueba o revisión | Condición inicial | Resultado esperado | Resultado observado | Evidencia | Estado |
|---|---|---|---|---|---|
| Detección de la caja | Caja llega al final de la banda | `entrada1` pasa a 1 | Se ve en el video que el robot arranca el pick al llegar la caja | Video de simulación (por subir) | Observado en video, sin medición |
| Agarre y liberación | Robot en punto de recogida | La caja se sujeta y se suelta en el pallet | Se ve en el video | Video de simulación (por subir) | Observado en video, sin medición |
| Reinicio de contadores | Simulación con cajas colocadas | `nCajas` y `cycleCount` en 0 al reiniciar | Sin registro con Node-RED conectado | Pendiente | No verificado |
