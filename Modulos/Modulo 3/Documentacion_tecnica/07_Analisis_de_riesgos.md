# Análisis de sensibilidad y riesgos

**IntegraFlux · Módulo 3 · Segunda entrega · Diciembre de 2026**

Modelo académico; fuente maestra: [IntegraFlux_M3_Sensibilidad.xlsx](../IntegraFlux_M3_Sensibilidad.xlsx). No sustituye cotizaciones ni validación industrial.

## 1. Resultados de sensibilidad
La hoja `Sensibilidad` mantiene la base esperada y varía beneficios, inversión y OPEX. Valores M COP.

| Beneficios/base | Inversión/base | OPEX/base | VPN |
| --- | --- | --- | --- |
| 50 % | 100 % | 100 % | -420,41 |
| 60 % | 100 % | 100 % | 52,71 |
| 70 % | 100 % | 100 % | 525,84 |
| 80 % | 100 % | 100 % | 998,96 |
| 90 % | 100 % | 100 % | 1.472,09 |
| 100 % | 100 % | 100 % | 1.945,21 |
| 110 % | 100 % | 100 % | 2.418,34 |
| 100 % | 110 % | 100 % | 1.728,58 |
| 100 % | 120 % | 100 % | 1.511,94 |
| 100 % | 130 % | 100 % | 1.295,30 |
| 100 % | 100 % | 110 % | 1.883,24 |
| 100 % | 100 % | 120 % | 1.821,28 |
| 100 % | 100 % | 130 % | 1.759,31 |
| 70 % | 120 % | 120 % | -31,37 |

Punto de equilibrio aproximado por bisección: 58,8858 % de beneficios (857,79 M COP/año), manteniendo OPEX y demás supuestos. Sin ventas adicionales: VPN 482,28 M COP. Caso combinado 70 % de beneficios, 120 % de inversión y 120 % de OPEX: VPN −31,37 M COP.

## 2. Precio fijo del integrador
Con precio esperado fijo y costos/calendario pesimistas, la hoja estima utilidad −700,72 M COP, financiación máxima 1.936,00 M e intereses 266,15 M. Este caso no es el mismo que vender al precio pesimista; muestra el riesgo de contratar sin cláusulas de ajuste.

## 3. Registro propuesto de riesgos (cualitativo, no probabilístico)

| Riesgo | Impacto | Respuesta propuesta | Verificación |
| --- | --- | --- | --- |
| TRM y arancel | Alto | Vigencia, revisión de TRM, cotizar origen | Compras / agencia |
| Fabricación y transporte | Alto | Confirmar 35 y 14 días; seguimiento de hitos | Compras |
| Beneficios no realizados | Alto | Validar KPI, demanda y ahorro efectivo | Procesos / cliente |
| Integración MES/SCADA | Alto | Pruebas de interfaz, fallos y recuperación | OT / software |
| FAT/SAT y sanidad | Alto | Protocolos de aceptación y ventanas de planta | Control / cliente |
| Maduración Sopó | Alto | Preservar 45 días y fecha límite de lote | Procesos |
| Financiación y cobros | Alto | Negociar anticipo y pagos a proveedor | Dirección |
| Licencias y alcance | Medio/alto | Confirmar derechos, renovaciones e inclusiones | OT / compras |
| Carga de ingeniería | Medio/alto | Revisar asignación y festivos antes de inicio | Dirección |

No se asignan probabilidades numéricas sin evidencia. Revisar riesgos en cada hito y recalcular escenarios ante cambios significativos.

