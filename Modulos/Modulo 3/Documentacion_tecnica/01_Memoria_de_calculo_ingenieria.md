# Memoria de cálculo de ingeniería

**IntegraFlux · Módulo 3 · Segunda entrega · Diciembre de 2026**

Modelo académico; fuente maestra: [IntegraFlux_M3_Sensibilidad.xlsx](../IntegraFlux_M3_Sensibilidad.xlsx). No sustituye cotizaciones ni validación industrial.

## 1. Método de estimación
Se parte de los 70 entregables de la EDT, con una estimación por actividad y disciplina. Se reutilizan caracterización, modelos ISA-88/95, diseños y simulaciones académicas existentes; el trabajo industrial exige revisión, adaptación, programación, pruebas y aceptación. La hoja `Detalle EDT` registra alcance, predecesoras, HH y justificación por actividad. `Cronograma 7m` conserva HH originales y revisadas; `Asignacion semanal` reparte las HH en las ventanas de ejecución. Las referencias docentes (Resumen Tareas Automatización PLC ATOS y Propuesta Técnico-Económica PLC vAcadémica) orientan el desglose por tareas, no aportan tarifas verificadas para este proyecto.

Para una actividad i, HH_i = suma de HH de los seis perfiles; costo asignado_i = HH_i × tarifa interna. No se trata de horas medidas. Las cantidades de E/S, lazos PID, recetas, pantallas, interfaces, FAT/SAT y capacitación deben confirmarse para ajustar las estimaciones.

## 2. Costo laboral mensual

| Concepto | Valor | Criterio |
| --- | --- | --- |
| Pensión | 12,000 % | Base laboral aprobada |
| ARL | 2,436 % | Riesgo III supuesto, verificar clasificación |
| Caja compensación | 4,000 % | Base laboral aprobada |
| Prima | 8,333 % | Base laboral aprobada |
| Cesantías | 8,333 % | Base laboral aprobada |
| Intereses cesantías | 1,000 % | Provisión mensual aproximada |
| Vacaciones | 4,167 % | Base laboral aprobada |
| Salud + SENA + ICBF | 0,000 % | Exoneración asumida; validar requisitos |
| Factor laboral | 40,269 % | Suma de cargas |
| Costo mensual individual | 6.312.120,00 | Salario y cargas |

Salario base: COP 4.500.000. Factor de cargas: 40,269333 %; costo mensual = 4.500.000 × (1 + 0,40269333) = COP 6.312.120. Tarifa = 6.312.120 / 160 = COP 39.450,75/HH. ARL III y exoneración de salud patronal, SENA e ICBF son hipótesis, no determinaciones jurídicas.

## 3. Conciliación de horas y nómina

| Concepto | 7 meses | 9 meses |
| --- | --- | --- |
| Capacidad HH | 6720 | 8640 |
| EDT HH | 4592 | 4592 |
| MES HH | 856 | 856 |
| Total asignado | 5448 | 5448 |
| Reserva HH | 1272 | 3192 |
| Nómina COP | 265.109.040 | 340.854.480 |

La utilización esperada es 81,07 %. El costo asignado de la EDT es COP 181.157.844; el MES representa COP 33.769.842 y las HH restantes COP 50.181.354. La suma coincide con nómina. La nómina de seis ingenieros de tiempo completo es fija; no se añade el costo asignado del MES al presupuesto. No equivale a tarifa comercial.

## 4. Carga por perfil (plan de 30 semanas)

| Perfil | HH asignadas | Pico semanal HH | Reserva en 1.110 HH |
| --- | --- | --- | --- |
| Dirección | 534,62 | 37,00 | 575,38 |
| Procesos | 933,45 | 37,00 | 176,55 |
| Control PLC | 937,80 | 37,00 | 172,20 |
| Robótica / NX | 957,78 | 37,00 | 152,22 |
| OT / SCADA | 1.008,37 | 37,00 | 101,63 |
| Software MES | 1.075,97 | 37,00 | 34,03 |

Se presupuestan 1.120 HH/persona (7 × 160), pero el plan de 30 semanas utiliza un límite de 37 HH/semana/persona, equivalente a 1.110 HH. La diferencia de 10 HH por persona está fuera del calendario nivelado. No se ha calendarizado el escenario de nueve meses por separado.

## 5. Desarrollo incremental MES

| Código | Entregable | HH | COP asignado |
| --- | --- | --- | --- |
| MES01 | Requisitos, historias y aceptación | 80 | 3.156.060 |
| MES02 | Arquitectura, base de datos y modelo de lotes | 88 | 3.471.666 |
| MES03 | Órdenes, recetas y estados de producción | 128 | 5.049.696 |
| MES04 | Trazabilidad de lotes y genealogía | 96 | 3.787.272 |
| MES05 | OEE, paradas e indicadores | 96 | 3.787.272 |
| MES06 | Interfaz web, roles y auditoría | 80 | 3.156.060 |
| MES07 | Interfaces SCADA/PLC y manejo de fallos | 128 | 5.049.696 |
| MES08 | Pruebas unitarias, integración y seguridad | 104 | 4.102.878 |
| MES09 | Despliegue, respaldo y manuales MES | 56 | 2.209.242 |

Los entregables incrementales deben separarse de la integración, FAT/SAT y documentación ya presupuestadas. La hoja `Desarrollo MES` cuantifica el incremento; la hoja `Asignacion semanal` contiene la nivelación vigente.

## 6. Controles antes de contratar
Confirmar calendario, disponibilidad de especialistas, régimen laboral, alcance de software y pruebas; actualizar el Excel antes de emitir una oferta vinculante.

