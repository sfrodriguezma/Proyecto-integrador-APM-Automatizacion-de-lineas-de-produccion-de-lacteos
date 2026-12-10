# Diseño y selección de la celda

## Información visible en la presentación

Robot ABB IRB 460: capacidad de carga 110 kg y alcance 2,4 m. 
Gripper de vacío: capacidad de carga 20 kg y 0,84 m de longitud.
## Desarrollo técnico

### Qué hace la celda

Recibe cajas de queso ya empacadas por una banda y las apila en un pallet. Cada pallet lleva 3 pisos de 4 cajas, es decir 12 cajas. Antes este trabajo era manual.

### Componentes de la estación

La estación de RobotStudio se llama `Paletizado_Quesos1`.

| Componente | Nombre en RobotStudio | Para qué sirve |
|---|---|---|
| Robot | `IRB460_110_240__01_2` | Mueve las cajas de la banda al pallet |
| Base | `Base_Robot` | Soporte del robot |
| Controlador | `Controlador_PalletQ` (IRC5) | Ejecuta el programa RAPID |
| Gripper | `TCP_Gripper_Quesos` | Ventosa que sujeta la caja |
| Producto | `Caja_Queso3` | Caja que se genera en la banda |
| Banda y guías | `LinearMover`, `Guia`, `400_guide` | Llevan la caja al punto de recogida |
| Sensor | `PlaneSensor` | Detecta que la caja llegó |
| Pallet | `Euro Pallet` | Donde se arma la carga |
| Cerramiento | `Fence_740` y otras cercas, `Gate`, `Gate_2` | Cierran la celda |
| Emergencia y luz | `emergency`, `emergency_boton`, `torre_luz` | Botón y torre de luz (modelos 3D) |
| Zona de seguridad | `World_Zone` | Volumen rojo que el robot no debe tocar |


![Layout de la celda](Evidencias/layout_celda.png)

### Flujo del producto

1. La caja aparece al inicio de la banda.
2. La banda la mueve hasta el punto de recogida.
3. El sensor avisa al robot que la caja llegó.
4. El robot baja, activa la ventosa y levanta la caja.
5. El robot la lleva a la posición que le toca en el pallet y la suelta.
6. Se pide una caja nueva y se repite hasta completar las 12.

### Alternativas y criterios de selección

| Elemento | Elegido | Por qué se eligió |
|---|---|---|
| Robot | ABB IRB 460 | Robot comercial, que cumple con el alcance y capacidad de carga necesaria. |
| Herramienta | Ventosa de vacío | Gripper comercial, además de que no tiene una geometría compleja que haga difícil su uso. |
| Patrón de paletizado | 3 pisos × 4 cajas (simuladas) | Un total de 36 cajas, cada una con 20 unidades de queso(250 g) |

### Carga total

| Dato | Valor | Observación |
|---|---|---|
| Peso de la caja | ~15 kg | Recordar que cada caja simulada son 3 cajas que llegan juntas |
| Peso del gripper | 8 kg | --- |
| Carga total | ~23 kg | Debe ser menor a 110 kg |

## Registro de validación

| Prueba o revisión | Condición inicial | Resultado esperado | Resultado observado | Evidencia | Estado |
|---|---|---|---|---|---|
| Robot alcanza recogida y pallet | Estación abierta, robot en HOME | Llega a todos los puntos sin errores de alcance | Se observa en el video que completa el recorrido | Video de simulación (por subir) | Observado en video, sin medición |
| Carga total menor que la capacidad | Peso de caja y gripper conocidos | Carga total < 110 kg | Sin registro | Pendiente | No verificado |
