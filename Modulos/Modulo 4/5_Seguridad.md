# Seguridad y riesgos

**Estado:** matriz inicial hecha; falta revisarla y probar las medidas.

## Información visible en la presentación

La imagen muestra cerramiento perimetral y zonas representadas en RobotStudio. No demuestra por sí sola funciones de seguridad validadas.

![Zona de seguridad](Evidencias/zona_seguridad.png)

## Desarrollo técnico

Esta celda es una simulación con fines académicos. Las medidas de abajo son una demostración y no reemplazan un análisis de riesgos formal.

### Medidas que hay en la celda

| Medida | Qué es | Estado |
|---|---|---|
| Cerramiento y puertas | Cercas y dos puertas (`Gate`, `Gate_2`) alrededor del robot | Modelo 3D; no se ve un enclavamiento conectado |
| Zona de seguridad | Volumen rojo `World_Zone`, creado en `my_power_on` con `WZLimSup` | Se muestra en el video de seguridad |
| STOP operativo | `cmdRun = FALSE`: el robot se detiene en el aire | Probada por el equipo |
| Botón de emergencia | Modelos `emergency` y `emergency_boton` | Solo modelo; no hay señal conectada confirmada |
| Torre de luz | Modelo `torre_luz` | Solo modelo; no se confirma conexión con `do_Ready`, `do_Running` o `do_Stopped` |

### Cómo funciona la zona de seguridad

Al encender el controlador, la rutina `my_power_on` define una caja virtual y la activa como zona estacionaria. La trayectoria `Path_Seguridad` lleva el robot hasta esa zona. Cuando el TCP la toca, el robot se detiene.

Como la zona es estacionaria, el programa se detiene con un error. Para recuperarlo: reconocer el error, poner el puntero en `main` (*PP to Main*) y dar Play. Así el robot vuelve a HOME.

### STOP operativo y parada de emergencia

| | STOP operativo | Parada de emergencia |
|---|---|---|
| Quién lo da | Node-RED (`cmdRun = FALSE`) | Botón físico de emergencia |
| Cómo detiene | Por software, con `StopMove` | Corta la energía o frena por hardware |
| Para qué sirve | Operación normal | Peligro para personas o equipo |
| Cómo se sigue | START | Rearme manual y revisión |

El STOP de Node-RED no es una parada de emergencia.

### Matriz de riesgos (formato)

Los niveles son una estimación inicial del equipo y se deben revisar. B = baja, M = media, A = alta.

| Peligro a evaluar | Situación | Probabilidad | Severidad | Riesgo inicial | Medida propuesta/implementada | Riesgo residual | Verificación |
|---|---|---|---|---|---|---|---|
| Movimiento del robot | Persona entra a la celda con el robot en marcha | M | A | A | Cerramiento con puertas, zona de seguridad y STOP; falta enclavar las puertas | M | Pendiente |
| Pérdida de vacío / caída de producto | La caja se cae durante el traslado | M | B | B | Revisar la presión de vacío y dejar la zona de caída libre | B | Pendiente |
| Acceso a la celda | Puerta abierta con la celda energizada | M | A | A | Puertas con interruptor de seguridad ligado a la parada | M | Pendiente |
| Choque con el límite | El TCP llega a la zona prohibida | B | M | B | `WZLimSup` detiene el robot | B | Se muestra en el video de seguridad |
| Banda y puntos de atrapamiento | Mano cerca de la banda | B | M | B | Guardas y distancia a la banda | B | Pendiente |

### Normas de referencia

Solo como guía para el análisis, sin afirmar que la celda las cumple:

- ISO 10218-1 e ISO 10218-2 (robots industriales y celdas robotizadas).
- ISO 13850 (parada de emergencia).
- IEC 60204-1 (equipo eléctrico de máquinas).
- ISO 12100 (evaluación de riesgos).

## Evidencias requeridas

Matriz de riesgos, planos y pruebas de medidas implementadas.

> **Subir:**
> - `Evidencias/matriz_riesgos.xlsx` o `.pdf`: la matriz de arriba, revisada.
> - `Evidencias/video_seguridad.mp4`: el video de la zona de seguridad (o enlace).
> - `Evidencias/zona_seguridad.png`: captura de la zona roja (ya está una).
> - Una nota o captura que diga dónde están el botón de emergencia y la torre de luz, y si están conectados.

## Registro de validación

| Prueba o revisión | Condición inicial | Resultado esperado | Resultado observado | Evidencia | Estado |
|---|---|---|---|---|---|
| TCP toca la zona roja | Se ejecuta `Path_Seguridad` | El robot se detiene | Se ve en el video que se detiene | Video de seguridad (por subir) | Observado en video, sin medición |
| Recuperación tras la zona | Robot detenido por la zona | PP to Main, Play y vuelve a HOME | Sin registro | Pendiente | No verificado |
| STOP desde Node-RED | Robot en movimiento | Se detiene en el aire y sigue con START | Funcionó en las pruebas del equipo | Pendiente de grabar | Observado por el equipo |
| Botón de emergencia | Robot en movimiento | Se detiene y exige rearme | Sin registro | Pendiente | No verificado |
| Torre de luz | Robot en marcha y detenido | Cambia de luz según el estado | Sin registro | Pendiente | No verificado |
