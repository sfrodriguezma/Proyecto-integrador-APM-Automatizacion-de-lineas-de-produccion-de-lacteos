# Seguridad y riesgos

![Zona de seguridad](Evidencias/zona_seguridad.png)

## Desarrollo técnico

Esta celda es una simulación con fines académicos. Las medidas de abajo son una demostración y no reemplazan un análisis de riesgos formal.

### Medidas que hay en la celda

| Medida | Qué es | Estado |
|---|---|---|
| Cerramiento y puertas | Cercas y dos puertas (`Gate`, `Gate_2`) alrededor del robot | Modelo 3D |
| Zona de seguridad | Volumen rojo `World_Zone`, creado en `my_power_on` con `WZLimSup` | Se muestra en el video de seguridad |
| STOP operativo | `cmdRun = FALSE`: el robot se detiene en el aire | Probada por el equipo |
| Botón de emergencia | Modelos `emergency` y `emergency_boton` | Solo modelo 3D|
| Torre de luz | Modelo `torre_luz` | Solo modelo 3D |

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

### Matriz de riesgos

Los niveles son una estimación inicial del equipo y se deben revisar. B = baja, M = media, A = alta.

| Peligro a evaluar | Situación | Probabilidad | Severidad | Riesgo inicial | Medida propuesta/implementada | Riesgo residual |
|---|---|---|---|---|---|---|
| Movimiento del robot | Persona entra a la celda con el robot en marcha | M | A | A | Cerramiento con puertas, zona de seguridad y STOP; falta enclavar las puertas | M |
| Pérdida de vacío / caída de producto | La caja se cae durante el traslado | M | B | B | Revisar la presión de vacío y dejar la zona de caída libre | B |
| Acceso a la celda | Puerta abierta con la celda energizada | M | A | A | Puertas con interruptor de seguridad ligado a la parada | M |
| Choque con el límite | El TCP llega a la zona prohibida | B | M | B | `WZLimSup` detiene el robot | B |
| Banda y puntos de atrapamiento | Mano cerca de la banda | B | M | B | Guardas y distancia a la banda | B |

### Normas de referencia

Como guía para el análisis se usaron las siguientes normas:

- ISO 10218-1 e ISO 10218-2 (robots industriales y celdas robotizadas).
- ISO 13850 (parada de emergencia).
- IEC 60204-1 (equipo eléctrico de máquinas).
- ISO 12100 (evaluación de riesgos).

## Registro de validación

| Prueba o revisión | Condición inicial | Resultado esperado | Resultado observado | Evidencia |
|---|---|---|---|---|
| TCP toca la zona roja | Se ejecuta `Path_Seguridad` | El robot se detiene | Se ve en el video que se detiene | Video de seguridad |
| Recuperación tras la zona | Robot detenido por la zona | PP to Main, Play y vuelve a HOME | Cuando se simule de forma manual | --- |
| STOP desde Node-RED | Robot en movimiento | Se detiene en el aire y sigue con START | Funcionó en las pruebas del equipo | Video de comunicaciones |
