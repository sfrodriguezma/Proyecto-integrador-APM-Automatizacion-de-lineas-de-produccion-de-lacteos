# KPI antes y después — línea de quesos

Comparación oficial del Módulo 2. **Antes:** 3 empacadoras dedicadas (600 / 720 / 450 un/h) con encajonado manual. **Después:** 1 empacadora compartida a 20 quesos cada 35 s (≈ 2.057 un/h) con encajonado automático. El resto de la línea no cambia.

Las cifras salen del modelo de indicadores (`../01_Indicadores/`) y del cálculo del equipo en el documento *Panorama General*. Son las mismas que se sustentaron.

## Tabla oficial (35 s)

| KPI | Antes (3 empacadoras) | Después (1 empacadora a 35 s) |
|---|---|---|
| Empaque por lote (campesino / mozzarella / Sopó) | 216 / 165 / 333 min | 63 / 57,75 / 72,9 min |
| Desempeño del empaque | 81 % | 85,7 % (30 s ÷ 35 s) |
| OEE | 67,1 %* | 71,1 % (disponibilidad 84,6 % × desempeño 85,7 % × calidad 98 %) |
| Carga de las empacadoras | 98 % / 50 % / 101 % | 55 % con disponibilidad (47 % sin ella) |
| Horas-máquina de empaque | 27,4 h/día | 7,5 h/día |
| Takt time de la línea | 94,7 min/lote | 94,7 min/lote; el empaque promedia 64,3 min/lote (margen 32 %) |
| Capacidad de la línea | ≈ 3.460 kg/día | ≈ 4.075 kg/día (+18 %) |
| Throughput planeado | 219 kg/h | 219 kg/h (la línea produce a demanda) |
| MLT (campesino / mozzarella / Sopó) | 4,34 / 3,86 / 158,1 d | 4,23 / 3,78 / 157,9 d |
| Empacadoras / encajonado | 3 / 9 personas | 1 / automático |

\* El 67,1 % es el OEE global del modelo de indicadores. Se usa como referencia de las empacadoras viejas porque comparte sus factores (disponibilidad 84,6 %, desempeño 81 %, calidad 98 %).

## Supuestos

- **Disponibilidad de la empacadora nueva:** se toma igual a la del modelo (84,6 %) y se confirma con la cotización del fabricante. Con 80 % o más, el OEE ya supera la base; con 90 % da 75,6 %.
- **Cambios de formato:** 20 min, ≈ 4,4 al día. Se tratan como paradas planificadas, igual que en el Excel, y no cuentan como pérdida de disponibilidad.
- **Ciclo de 35 s:** el gemelo digital da 40 s y corre más lento que el equipo real; la velocidad de diseño es 30 s (2.400 un/h). Se toma 35 s como valor intermedio conservador.
- **Calidad:** 98 % en ambos escenarios (2 % de rechazo del modelo de indicadores).

## Cómo se calculan

- **Empaque por lote:** quesos por lote ÷ 20 por caja × 35 s. Campesino: 2.160 ÷ 20 × 35 s = 63 min.
- **Horas-máquina:** (3 × 63 + 2 × 57,75 + 2 × 72,9) min ÷ 60 = 7,5 h/día. Antes: (3 × 216 + 2 × 165 + 2 × 333) ÷ 60 = 27,4 h/día.
- **Takt del empaque:** 450,3 min ÷ 7 lotes = 64,3 min/lote, frente a un takt de 94,7 min/lote → margen de 32 %.
- **MLT:** lead time del VSM (`../03_VSM/`). Baja en lo que se acorta el empaque; en el Sopó casi no se nota por los 150 días de maduración.

## Simulación en Tecnomatix (referencia)

La simulación (`../02_Simulacion_Tecnomatix/`) confirma el comportamiento de la línea, no las cifras oficiales:

- El Source entrega 84 lotes en 12 días hábiles (7 por día) en ambos escenarios; el throughput lo fija la demanda.
- Tinas, prensa y tratamiento térmico trabajan ≈ 50 % del turno en ambos escenarios: el cambio solo afecta el empaque.
- En el escenario base el cuello de botella son las empacadoras de campesino y Sopó, con cola antes del empaque.
- Las capturas son de una corrida anterior a los tiempos finales guardados en los modelos (la propuesta corrió a 40 s). Por eso el OEE oficial no se toma de la simulación.
