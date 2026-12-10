# Simulación funcional

**Estado:** la simulación corre. Falta medir el tiempo de ciclo y registrar los ensayos.

## Información visible en la presentación

Se observa una estación virtual con robot, banda, cerramiento y zona de descarga.

## Desarrollo técnico

### Programas usados

| Programa | Versión |
|---|---|
| ABB RobotStudio | Pendiente |
| RobotWare | Pendiente |
| ABB IoT Gateway | Pendiente |
| Node-RED | Pendiente |

### Cómo se corre

1. Abrir la estación `Paletizado_Quesos1` en RobotStudio.
2. Revisar que en *Trayectorias y puntos* el punto de entrada sea `main`.
3. Dar Play a la simulación. El robot debe quedar quieto con `do_Ready = 1`.
4. Enviar START (desde Node-RED o poniendo `cmdRun = TRUE` en el simulador de E/S).
5. El robot recoge y coloca cajas hasta completar las 12.
6. STOP detiene el robot en el aire y START lo hace seguir.
7. Para repetir, se restablece la simulación y los contadores vuelven a 0.

### Descripción del ciclo

Por cada caja: la banda la trae, el sensor avisa, el robot la recoge con la ventosa, la lleva al pallet, la suelta y pide la siguiente. Después de 12 cajas el pallet está completo.

### Condiciones de ensayo

- Estación `Paletizado_Quesos1` con controlador virtual `Controlador_PalletQ`.
- Programa en `main` y robot en HOME al empezar.
- Pruebas con y sin IoT Gateway y Node-RED conectados.

### Resultados por medir

| Dato | Valor | Cómo se mide |
|---|---|---|
| Tiempo de ciclo por caja | Pendiente | Con el tiempo de simulación que muestra RobotStudio abajo, o con el cronómetro de la pestaña *Simulación* |
| Tiempo de un pallet (12 cajas) | Pendiente | Igual, desde START hasta la última caja |
| Número de ciclos probados | Pendiente | Anotar cuántos pallets se completaron |
| Colisiones | Pendiente | Activar la detección de colisiones y registrar si hay avisos |

### Problemas que se encontraron

| Problema | Causa | Solución |
|---|---|---|
| El robot arrancaba solo sin orden de Node-RED | El punto de entrada estaba en `Path_10` | Se dejó `main` como punto de entrada |
| El FlexPendant decía que el puntero de programa no estaba disponible | El puntero no estaba en una rutina | Usar *PP to Main* y luego Play |
| Los contadores no se reiniciaban | `SimulationStarted` no estaba conectado a `di_Reset` | Se conectó y `Inicializar` pone los contadores en 0 |

## Evidencias requeridas

Video definitivo y registro de resultados.

> **Subir:**
> - `Evidencias/video_simulacion.mp4`, o un enlace de acceso autorizado si pesa mucho.
> - `Evidencias/pallet_completo.png`: pallet con las 12 cajas.
> - `Evidencias/tiempo_ciclo.png`: tiempo de simulación al terminar un ciclo.

## Registro de validación

| Prueba o revisión | Condición inicial | Resultado esperado | Resultado observado | Evidencia | Estado |
|---|---|---|---|---|---|
| Ciclo completo | Play y START con robot en HOME | 12 cajas colocadas | Se ve el paletizado en el video | Video de simulación (por subir) | Observado en video, sin medición |
| Tiempo de ciclo | Ciclo completo | Valor medido | Sin registro | Pendiente | No verificado |
| Colisiones | Detección activada | Sin colisiones | Sin registro | Pendiente | No verificado |
| Varios ciclos seguidos | Reinicio entre pallets | Mismo comportamiento | Sin registro | Pendiente | No verificado |
