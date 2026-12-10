# Modelo Plant Simulation — línea de quesos, 3 recetas (v3.1)

Modelos en `modelos/` (Plant Simulation 2404, licencia de estudiante, máx. 80 objetos, vista 2D):

| Archivo | Escenario | Empaque |
|---|---|---|
| `Quesos_2D_base.spp` | Planta original | 3 empacadoras dedicadas, encajonado manual |
| `Quesos_2D_propuesta.spp` | Propuesta IntegraFlux | 1 empacadora compartida, 20 quesos cada 35 s |

Base del modelo: `Version_preliminar_quesos.spp` de Sergio (campesino, parámetros v1.2, ver `Parametros_simulacion_v1_2.md`). Tiempos en formato `días:horas:minutos:segundos`. Valores `ASSUMED` o `CALCULATED` de las 12 capas de la línea de quesos, del modelo de indicadores (`../01_Indicadores/`) y del documento *Panorama General*.

> **Nota 40 s / 35 s.** Los dos `.spp` tienen guardados los tiempos finales (propuesta a 35 s). Las capturas de `capturas/` son de una corrida anterior a esos tiempos, en la que la propuesta corría a 40 s. Los KPI oficiales son los de 35 s y salen del cálculo del equipo: ver `../04_Resultados/KPI_antes_despues.md`.

## 1. Decisiones de modelamiento

- Cada MU es un lote de 4.500 kg de leche. Tipos de MU (en `UserObjects`, copias de `Part`): `Campesino`, `Mozzarella`, `Sopo`, `Sopo_madurado`.
- Plan diario: 3 campesino + 2 mozzarella + 2 Sopó, en campañas (C, C, C, M, M, S, S) con la tabla `Secuencia_lotes`.
- Tramo común hasta el desuerado: 3 tinas compartidas y prensa compartida (campesino y Sopó). Equipos propios por receta: hiladora para mozzarella; salmuera y cámara de maduración para Sopó.
- El Sopó fresco termina en `Camara_maduracion` (Drain). Un segundo Source genera **Sopó madurado** (régimen estable: la cámara ya tiene inventario), que pasa por acondicionamiento y empaque.
- **Los Source no llevan calendario.** Con `ShiftCalendar`, el Source reinicia el intervalo al comenzar cada turno y genera de más. Se usan intervalos de calendario continuo, y la cisterna absorbe la leche que llega de noche y el domingo.
- *Setup*: tinas y prensa 30 min (cambian de producto). Empacadoras dedicadas: 0, porque nunca cambia el producto y el *setup* no se activaría. Empacadora única: 20 min. El tiempo va en **Times → Set-up time**; la pestaña Set-Up solo define cuándo se activa (Automatic, MU Name).
- Enrutamiento por receta con salida *MU Attribute* (Name). Plant Simulation muestra `Name` solo en la primera fila de la tabla; el enrutamiento funciona igual.
- La celda robotizada de paletizado no se modela: su tiempo es despreciable y trabaja en paralelo.

## 2. Objetos comunes a ambos modelos

| Objeto | Tipo | Parámetros |
|---|---|---|
| `ShiftCalendar` | ShiftCalendar | 2 turnos de 8 h (6:00–14:00 y 14:00–22:00), lunes a sábado, sin pausas. No incluye los Source |
| `Source` | Source | Intervalo `4:00:00` (168 h / 42 lotes por semana), sin calendario; *Sequence Cyclical* con `Secuencia_lotes`; Blocking |
| `Sisterna_espera` | Buffer | Cap. 10 |
| `Recepcion` | Station | `0:50:00` · disp. 93 % · MTTR `1:00:00` |
| `Silo_leche` | Buffer | Cap. 7 · `12:00:00` |
| `Tratamiento_termico` | Station | `1:07:00` · disp. 91 % · MTTR `2:00:00` |
| `Traslado_tina` | Buffer | Cap. 1 · `0:03:00` · salida Cyclic sin Blocking |
| `Tina_1..3` | Station ×3 | List(Type) `Tiempos_tina`: Campesino y Mozzarella `2:50:00`, Sopo `3:20:00` · *setup* `30:00` · disp. 90 % · MTTR `1:30:00` |
| `Reposo_traslado_cuajada` | Buffer | Cap. 3 · `0:10:00` · MU Attribute: Campesino → 1, Mozzarella → 2, Sopo → 1 |
| `Moldeo_prensado` | Station | List(Type) `Tiempos_prensa`: Campesino `1:15:00`, Sopo `1:40:00` · *setup* `30:00` · disp. 91 % · MTTR `1:06:00` · MU Attribute: Campesino → 1, Sopo → 2 |
| `Camara_enfriamiento` | Buffer | Cap. 4 · `12:00:00` |
| `Enfriamiento` | Station | `0:05:00` · disp. 94 % · MTTR `2:00:00` |
| `Estirado_moldeo` | Station | `1:00:00` · disp. 91 % · MTTR `1:06:00` |
| `Enfriamiento_mozz` | Station | `1:15:00` · disp. 94 % · MTTR `2:00:00` |
| `Espera_mozz` | Buffer | Cap. 2 · `0:30:00` (reposo antes del empaque) |
| `Salmuera` | Buffer | Cap. 4 · `1:12:00:00` |
| `Oreo` | Buffer | Cap. 2 · `12:00:00` |
| `Camara_maduracion` | Drain | Sopó fresco |
| `Source_sopo_madurado` | Source | MU `Sopo_madurado` · `14:00:00`, sin calendario |
| `Acondicionamiento_sopo` | Station | `2:30:00` · disp. 94 % · MTTR `2:00:00` · sin calendario |
| `Retencion_frescos` | Buffer | Cap. 20 · `3:00:55:00` |
| `Retencion_sopo` | Buffer | Cap. 14 · `5:00:55:00` |
| `Drain_PT` | Drain | Producto terminado y despacho |

## 3. Empaque por escenario (tiempos guardados en los `.spp`)

**Base (`Quesos_2D_base.spp`)**

| Objeto | Parámetros |
|---|---|
| `Buffer_pre_empaque` (campesino) | Cap. 10 · Dwell 0 |
| `Empaque_campesino` | Const `4:26:40` · *setup* 0 · disp. 88 % · MTTR `1:30:00` → `Retencion_frescos` |
| `Buffer_emp_mozz` (después de `Espera_mozz`) | Cap. 4 · Dwell 0 |
| `Empaque_mozzarella` | Const `3:23:42` · igual → `Retencion_frescos` |
| `Buffer_emp_sopo` | Cap. 10 · Dwell 0 |
| `Empaque_sopo` | Const `6:51:31` · igual → `Retencion_sopo` |

**Propuesta (`Quesos_2D_propuesta.spp`)**

| Objeto | Parámetros |
|---|---|
| `Buffer_pre_empaque` | Cap. 10 · recibe de `Enfriamiento`, `Espera_mozz` y `Acondicionamiento_sopo` |
| `Empaque` | List(Type) `Tiempos_empaque`: Campesino `1:03:00`, Mozzarella `0:57:45`, Sopo_madurado `1:12:55` (20 quesos cada 35 s) · *setup* `0:20:00` · disp. 88 % · MTTR `1:30:00` · MU Attribute: Campesino → 1, Mozzarella → 1, Sopo_madurado → 2 |

## 4. Corrida

- `EventController`: Statistics (calentamiento) `5:00:00:00`, End `19:00:00:00` → 14 días de estadística (12 días hábiles, 192 h de turno). Inicio 2024-01-01 06:00 (lunes). Una réplica.
- `Unplanned` = 42,86 % en las estaciones con calendario = noches y domingos. Para leer los porcentajes sobre el tiempo de turno, se dividen entre 0,5714.

## 5. Resultados

KPI oficiales (35 s), del cálculo del equipo:

| KPI | Antes | Después |
|---|---|---|
| Empaque por lote (C / M / S) | 216 / 165 / 333 min | 63 / 57,75 / 72,9 min |
| OEE | 67,1 % | 71,1 % |
| Carga de las empacadoras | 98 / 50 / 101 % | 55 % |
| Capacidad de la línea | ≈ 3.460 kg/día | ≈ 4.075 kg/día |
| MLT (C / M / S) | 4,34 / 3,86 / 158,1 d | 4,23 / 3,78 / 157,9 d |

Tabla completa y supuestos en `../04_Resultados/KPI_antes_despues.md`.

Lo que muestra la corrida de referencia (capturas):

- El Source entrega 84 lotes en 12 días hábiles (7 por día) en ambos escenarios; el Drain recibe 77–78 lotes porque al final quedan lotes en retención.
- Tinas, prensa y tratamiento térmico trabajan ≈ 50 % del turno y salen iguales en los dos escenarios.
- En el base, las empacadoras de campesino y Sopó son el cuello de botella, con cola antes del empaque.

## 6. Hallazgos de las pruebas

- Silo con cap. 3: bloqueaba recepción y cisterna → cap. 7.
- `Source_sopo_madurado` con calendario: generaba el doble de lotes → sin calendario, 14 h.
- `Source` principal con calendario: 110 lotes en vez de ≈ 84 → sin calendario, 4 h, cisterna cap. 10.
- Plant Simulation reparte las fallas sobre todo el tiempo (*Simulation time*), también cuando la máquina espera. En una máquina poco cargada eso baja la disponibilidad medida; para medir el OEE en la simulación conviene cambiarlas a *Operating time*.
