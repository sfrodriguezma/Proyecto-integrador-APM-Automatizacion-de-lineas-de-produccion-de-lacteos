# Diseño y selección de la celda

**Estado:** en desarrollo. Faltan las alternativas, la carga total y las fichas técnicas.

## Información visible en la presentación

Robot ABB IRB 460; capacidad indicada 110 kg y alcance 2,4 m. Gripper de vacío: 20 kg y 0,84 m según la presentación. Falta confirmar qué representa cada dato del gripper.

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

Falta explicar para qué sirve el componente `SMS_PB` que aparece en el árbol de la estación.

![Layout de la celda](Evidencias/layout_celda.png)

### Flujo del producto

1. La caja aparece al inicio de la banda.
2. La banda la mueve hasta el punto de recogida (500 mm/s).
3. El sensor avisa al robot que la caja llegó.
4. El robot baja, activa la ventosa y levanta la caja.
5. El robot la lleva a la posición que le toca en el pallet y la suelta.
6. Se pide una caja nueva y se repite hasta completar las 12.

### Alternativas y criterios de selección

| Elemento | Elegido | Alternativas consideradas | Por qué se eligió |
|---|---|---|---|
| Robot | ABB IRB 460 | Pendiente | Pendiente |
| Herramienta | Ventosa de vacío | Pendiente | Pendiente |
| Patrón de paletizado | 3 pisos × 4 cajas | Pendiente | Pendiente |

### Carga total y alcance

| Dato | Valor | Observación |
|---|---|---|
| Peso de la caja | Pendiente | |
| Peso del gripper | Pendiente | Confirmar si es el valor de 20 kg de la presentación |
| Carga total | Pendiente | Debe ser menor a 110 kg |
| Distancia máxima que debe alcanzar | Pendiente | Debe ser menor a 2,4 m |

## Evidencias requeridas

Tabla comparativa de alternativas, ficha técnica y plano final.

> **Subir:**
> - `Evidencias/ficha_IRB460.pdf` y `Evidencias/ficha_gripper.pdf` (hojas de datos del fabricante).
> - `Evidencias/vista_planta.png`: captura de la celda desde arriba, con medidas.
> - `Archivos_RobotStudio/Paletizado_Quesos1.rspag`: estación completa (Pack & Go).

## Registro de validación

| Prueba o revisión | Condición inicial | Resultado esperado | Resultado observado | Evidencia | Estado |
|---|---|---|---|---|---|
| Robot alcanza recogida y pallet | Estación abierta, robot en HOME | Llega a todos los puntos sin errores de alcance | Se observa en el video que completa el recorrido | Video de simulación (por subir) | Observado en video, sin medición |
| Carga total menor que la capacidad | Peso de caja y gripper conocidos | Carga total < 110 kg | Sin registro | Pendiente | No verificado |
