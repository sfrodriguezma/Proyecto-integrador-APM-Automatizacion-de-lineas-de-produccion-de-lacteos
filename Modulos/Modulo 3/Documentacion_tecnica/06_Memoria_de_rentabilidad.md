# Memoria de rentabilidad y flujo de caja

**IntegraFlux · Módulo 3 · Segunda entrega · Diciembre de 2026**

Modelo académico; fuente maestra: [IntegraFlux_M3_Sensibilidad.xlsx](../IntegraFlux_M3_Sensibilidad.xlsx). No sustituye cotizaciones ni validación industrial.

## 1. Construcción del precio
Valores en millones de COP (M COP). El costo directo incluye ingeniería, equipos, licencias, instalación y logística; el IVA recuperable se excluye. Administración se calcula por mes, pólizas sobre costo directo (1 %/1,5 %), contingencia sobre subtotal con administración y pólizas (10 %/15 %). Recargo comercial 15 % sobre costo equivale a margen de 13,04 % sobre ventas antes de financiación.

| Concepto | Esperado M COP | Pesimista M COP |
| --- | --- | --- |
| Ingeniería | 265,11 | 340,85 |
| Hardware | 1.365,65 | 1.638,78 |
| Software e instalación | 261,53 | 313,83 |
| Logística e IVA no recuperable | 140,39 | 278,35 |
| Costo directo | 2.032,68 | 2.571,81 |
| Administración | 42,00 | 72,00 |
| Pólizas y garantía | 20,33 | 38,58 |
| Subtotal antes de contingencia | 2.095,01 | 2.682,39 |
| Contingencia | 209,50 | 402,36 |
| Costo antes de financiación | 2.304,51 | 3.084,75 |
| Financiación provisional | 0,00 | 0,00 |
| Costo total provisional | 2.304,51 | 3.084,75 |
| Utilidad presupuestal | 345,68 | 462,71 |
| Precio antes de IVA | 2.650,18 | 3.547,46 |
| IVA de venta supuesto | 503,53 | 674,02 |
| Precio con IVA | 3.153,72 | 4.221,48 |
| IVA importación recuperable (caja) | 199,01 | 258,15 |

## 2. Beneficios del cliente
Base: 1.053.000 kg/año, COP 34.220/kg. Ahorro de operarios = número liberado × COP 2.715.497 × 12. Sobrepeso, rendimiento y rechazo = producción × precio × fracción evitada × factor de recuperación 0,9. Ventas adicionales = producción × precio × incremento de ventas × margen de contribución. Las hipótesis de volumen, precio, personal y rendimiento proceden de la primera entrega; requieren validación con planta y simulación.

| Concepto | Esperado | Pesimista | Criterio |
| --- | --- | --- | --- |
| Ahorro operarios | 195,52 | 130,34 | Supuesto de reducción real de costo, no solo reasignación |
| Sobrepeso evitado | 324,30 | 162,15 | Valor recuperado |
| Rendimiento | 324,30 | 97,29 | Evitar doble conteo con volumen vendido |
| Rechazos | 162,15 | 81,08 | Validar con KPI |
| Ventas adicionales | 450,42 | 0,00 | Sujeto a demanda; marginal |
| Total beneficios | 1.456,69 | 470,86 | No validado con simulación final |
| Mantenimiento | 53,97 | 97,54 | Celda USD 200.000 del presupuesto; otros equipos al porcentaje menor |
| Soporte software | 30,00 | 45,00 | Supuesto nuevo; cotizar renovación y soporte MES |
| Técnico | 49,80 | 49,80 | Preliminar |
| Energía | 49,00 | 49,00 | Preliminar |
| Total OPEX | 182,77 | 241,34 | Anual |
| Beneficio operativo neto | 1.273,92 | 229,52 | Antes de impuestos |

## 3. Flujo cliente y métricas
Inversión I0 = oferta sin IVA. Horizonte 10 años desde operación; descuento 14 %/18 %, depreciación lineal I0/10, renta supuesta 35 %, sin monetizar pérdidas fiscales. Año 1 realiza 75 %/50 % de beneficios; años siguientes 100 %.

- EBIT = beneficios − OPEX − depreciación.
- Impuesto = max(EBIT, 0) × 35 %.
- Flujo libre = EBIT − impuesto + depreciación.
- VPN = −I0 + suma de FC_t/(1+r)^t.
- TIR: tasa que hace VPN = 0.
- ROI acumulado = (suma de flujos operativos − I0)/I0.
- Payback simple: año anterior al cruce + saldo pendiente / flujo del año de cruce.

Ejemplo año 1 esperado: beneficio 1.092,520413; OPEX 182,7695; depreciación 265,0183602; EBIT 644,7325528; impuesto 225,65639348; flujo 684,09451952 M COP.


| Año | Flujo esperado | Acumulado esperado | Flujo pesimista | Acumulado pesimista |
| --- | --- | --- | --- | --- |
| 0 | -2.650,18 | -2.650,18 | -3.547,46 | -3.547,46 |
| 1 | 684,09 | -1.966,09 | -5,91 | -3.553,37 |
| 2 | 920,81 | -1.045,28 | 229,52 | -3.323,85 |
| 3 | 920,81 | -124,47 | 229,52 | -3.094,32 |
| 4 | 920,81 | 796,33 | 229,52 | -2.864,80 |
| 5 | 920,81 | 1.717,14 | 229,52 | -2.635,28 |
| 6 | 920,81 | 2.637,95 | 229,52 | -2.405,76 |
| 7 | 920,81 | 3.558,75 | 229,52 | -2.176,23 |
| 8 | 920,81 | 4.479,56 | 229,52 | -1.946,71 |
| 9 | 920,81 | 5.400,37 | 229,52 | -1.717,19 |
| 10 | 920,81 | 6.321,18 | 229,52 | -1.487,66 |

## 4. Caja del integrador
Se consideran cobros por hitos, desembolsos de suministro, nómina, gastos, IVA importación y recuperación. Interés del mes = max(0, −saldo anterior) × 1,9 %. Financiación máxima = mayor déficit de cierre mensual. La oferta esperada prevé 30/40/20/10 %; el estrés pesimista usa otros hitos y condiciones de cobro, no modifica automáticamente el contrato. El interés se absorbe por el integrador.

| Indicador | Esperado | Pesimista |
| --- | --- | --- |
| Oferta sin IVA | 2.650,18 | 3.547,46 |
| Financiación máxima | 908,09 | 1.559,29 |
| Intereses | 53,01 | 166,11 |
| Utilidad integrador antes de renta | 292,67 | 296,60 |
| Beneficios anuales | 1.456,69 | 470,86 |
| OPEX anual | 182,77 | 241,34 |
| VPN cliente | 1.945,21 | -2.715,48 |
| TIR cliente | 30,19 % | -8,27 % |
| ROI acumulado | 238,52 % | -41,94 % |
| Payback simple (años) | 3,14 | No recupera |
| Margen integrador después de interés | 11,04 % | 8,36 % |

La utilidad integrador es antes de renta; el escenario pesimista del cliente tiene VPN negativo y no recupera en diez años. El flujo mensual se consulta en `Caja Esperado` y `Caja Pesimista`. El modelo no incorpora todos los impuestos, reposiciones ni valor residual.

