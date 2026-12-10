# Simulación funcional

## Desarrollo técnico

### Programas usados

| Programa |
|---|
| ABB RobotStudio |
| RobotWare |
| ABB IoT Gateway |
| Node-RED |

### Cómo se corre

1. Abrir la estación `Paletizado_Quesos1` en RobotStudio.
2. Revisar que en *Trayectorias y puntos* el punto de entrada sea `main`.
3. Dar Play a la simulación. El robot debe quedar quieto con `do_Ready = 1`.
4. Enviar START (desde Node-RED o poniendo `cmdRun = TRUE` en el simulador de E/S).
5. El robot recoge y coloca cajas hasta completar las 12.
6. STOP detiene el robot en el aire y START lo hace seguir.
7. Para repetir, se restablece la simulación y los contadores vuelven a 0.

### Descripción del ciclo

Por cada caja: la banda la trae, el sensor avisa, el robot la recoge con la ventosa, la lleva al pallet, la suelta y pide la siguiente. Después de 12 cajas (simuladas) el pallet está completo.

### Condiciones de ensayo

- Estación `Paletizado_Quesos1` con controlador virtual `Controlador_PalletQ`.
- Programa en `main` y robot en HOME al empezar.
- Pruebas con y sin IoT Gateway y Node-RED conectados.

### Problemas que se encontraron

| Problema | Causa | Solución |
|---|---|---|
| El robot arrancaba solo sin orden de Node-RED | El punto de entrada estaba en `Path_10` | Se dejó `main` como punto de entrada |
| El FlexPendant decía que el puntero de programa no estaba disponible | El puntero no estaba en una rutina | Usar *PP to Main* y luego Play |
| Los contadores no se reiniciaban | `SimulationStarted` no estaba conectado a `di_Reset` | Se conectó y `Inicializar` pone los contadores en 0 |
