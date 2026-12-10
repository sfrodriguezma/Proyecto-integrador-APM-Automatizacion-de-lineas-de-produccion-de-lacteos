# Módulo 2 · Gestión y evaluación de la producción

Línea de quesos (campesino, mozzarella y Sopó). Compara la planta original con la propuesta de IntegraFlux: VSM antes y después, simulación en Tecnomatix, capacidad y cuellos de botella, y KPI (OEE, takt time, throughput y MLT).

**Lo que cambia entre los dos escenarios es el empaque:** 3 empacadoras dedicadas (600 / 720 / 450 un/h) con encajonado manual de 9 personas pasan a 1 empacadora compartida de 20 quesos cada 35 s (≈ 2.057 un/h) con encajonado automático. Recepción, tinas, prensa y recetas no cambian.

## Contenido

| Carpeta o archivo | Qué hay |
|---|---|
| Archivos en esta carpeta | Situación inicial del proceso: diagramas de flujo general y por referencia (`12_Capa3_*.png`), comparativo de las 3 referencias, diagramas de operaciones (`09_Diagramas_operaciones_proceso_quesos (1).pdf`), diagrama de análisis de proceso (`Diagrama_de_analisis_proceso - Final.xlsx`) y VSM de la primera entrega (`VSM_Linea_de_Quesos_7lotes_3tinas.pdf`) |
| [`01_Indicadores/`](01_Indicadores/) | Modelo de indicadores: `Indicadores_quesos.md` y el Excel `modelo_indicadores_quesos.xlsx` (OEE base 67,1 %, takt, capacidad, MLT) |
| [`02_Simulacion_Tecnomatix/`](02_Simulacion_Tecnomatix/) | Modelos `.spp` de base y propuesta, documentación del modelo, parámetros y capturas de Plant Simulation |
| [`03_VSM/`](03_VSM/) | VSM del estado actual y del estado futuro: `VSM_antes_despues.html` y dos PNG |
| [`04_Resultados/`](04_Resultados/) | `KPI_antes_despues.md`: tabla oficial de KPI y sus supuestos |

## Resultados principales (35 s)

| KPI | Antes | Después |
|---|---|---|
| Empaque por lote (C / M / S) | 216 / 165 / 333 min | 63 / 57,75 / 72,9 min |
| OEE | 67,1 % | 71,1 % |
| Capacidad de la línea | ≈ 3.460 kg/día | ≈ 4.075 kg/día (+18 %) |
| Horas-máquina de empaque | 27,4 h/día | 7,5 h/día |
| MLT (C / M / S) | 4,34 / 3,86 / 158,1 d | 4,23 / 3,78 / 157,9 d |

El cuello de botella de la planta original son las empacadoras de campesino y Sopó (98 % y 101 % de carga). Con la empacadora única el empaque queda al 55 %.

## Notas

- **Ciclo de 35 s:** el gemelo digital da 40 s y corre más lento que el equipo real; la velocidad de diseño es 30 s. Se toma 35 s como valor intermedio conservador.
- **OEE de la base:** el 67,1 % es el OEE global del modelo de indicadores; se usa como referencia porque las empacadoras viejas comparten sus factores.
- **Disponibilidad de la empacadora nueva:** supuesto a confirmar con la cotización. Con 80 % o más, el OEE supera la base; con 90 % da 75,6 %.
- **Cambios de formato:** 20 min, ≈ 4,4 al día, tratados como paradas planificadas, igual que en el Excel.
- **Simulación:** los `.spp` tienen guardados los tiempos finales (35 s). Las capturas son de una corrida anterior, con la propuesta a 40 s. Los KPI oficiales salen del cálculo del equipo, no de esa corrida.

## Herramientas

Plant Simulation 2404 (Tecnomatix, licencia de estudiante) y Excel. Para abrir los `.spp` se necesita Plant Simulation 2404 o posterior.
