# RAPID y variables Node-RED

## Desarrollo técnico

El programa está en el módulo `Module1`, tarea `T_ROB1` del controlador `Controlador_PalletQ`, con la herramienta `TCP_Gripper_Quesos`. El punto de entrada es `main`.

### Variables

Son variables persistentes (PERS). Los nombres no se cambian porque Node-RED los usa.

| Variable | Función | Tipo | Dirección | Evidencia |
|---|---|---|---|---|
| `cmdRun` | Orden de marcha: TRUE = START, FALSE = STOP | bool | Node-RED → robot | Se ve como `Boolean` en Node-RED |
| `robotBusy` | El robot está haciendo un ciclo | bool | Robot → Node-RED | Se lee en Node-RED |
| `robotReady` | El robot está listo y espera START | bool | Robot → Node-RED | Se lee en Node-RED |
| `cycleCount` | Pallets completados | num (por confirmar) | Robot → Node-RED | Se lee en Node-RED |
| `nCajas` | Cajas puestas en el pallet actual (0 a 12) | num (por confirmar) | Solo en el robot | No se lee en el flujo actual |

### Señales de entrada y salida

| Señal | Tipo | Para qué sirve |
|---|---|---|
| `entrada1` | Entrada | Caja lista en el punto de recogida |
| `entrada2` | Entrada | Si vale 1, deja correr `Path_10` a mano |
| `salida1` | Salida | Ventosa: 1 sujeta, 0 suelta |
| `salida2` | Salida | Pulso para pedir otra caja |
| `do_Ready` | Salida | Robot listo |
| `do_Running` | Salida | Robot en marcha |
| `do_Stopped` | Salida | Robot detenido |
| `di_Start`, `di_Stop` | Entrada | Arranque y parada |
| `di_Reset` | Entrada | Reinicia contadores y vuelve a HOME |

### Estados del programa

| Estado | Valor | Qué pasa |
|---|---|---|
| `ST_IDLE` | 0 | Espera START |
| `ST_RUN` | 1 | Ejecuta el paletizado |
| `ST_PAUSA` | 2 | Detenido en el aire por STOP |

### Rutinas

| Rutina | Función |
|---|---|
| `main` | Programa principal; atiende los estados |
| `ConfigurarInterrupciones` | Conecta las interrupciones de `cmdRun`, `di_Stop` y `di_Reset` |
| `Inicializar` | Pone variables en 0 y manda el robot a HOME |
| `Correr_Ciclo` | Ejecuta el ciclo de paletizado |
| `ProcesarPausa` | Maneja la pausa y la reanudación |
| `AbortarCiclo` | Cancela el ciclo y vuelve a reposo |
| `Path_10` | Trayectoria de recoger y colocar |
| `Path_Seguridad` | Trayectoria de la demo de seguridad |
| `my_power_on` | Define la zona de seguridad al encender el controlador |

### Posiciones

`HOME`, `Inicio_Pick`, `Target_10` (recogida), `Inicio_Place` y `Target_20` (depósito base). A `Target_20` se le suma un desplazamiento con `Offs` según el piso y la posición, usando `nCajas`. Las cajas avanzan hacia −Y y los pisos suben en +Z. Los valores de cada punto están en el código.

### Condiciones de arranque y detención

- **Arranque:** con `cmdRun = TRUE` y el robot en reposo, empieza el ciclo.
- **STOP:** con `cmdRun = FALSE`, el robot se detiene en el aire con `StopMove` y guarda `nCajas`.
- **START otra vez:** `StartMove` lo hace seguir desde el mismo punto.
- **Reset:** `di_Reset` cancela el ciclo y vuelve a HOME.
- **Fin:** al completar 12 cajas termina el ciclo.

### Punto de entrada

El punto de entrada debe ser `main`. Si queda en `Path_10`, el robot se mueve solo al dar Play sin esperar a Node-RED. Esto se vio en las pruebas y se corrigió.
