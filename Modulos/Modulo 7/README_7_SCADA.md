# Módulo 7 · SCADA, MES y ERP (prototipo)

Equipo INTEGRAFLUX · APM 2026-2 · Línea de quesos (empaque)

Interfaz hecha en **Node-RED + FlowFuse Dashboard 2.0** que supervisa y opera la línea de empaque. Incluye además prototipos de **MES** y **ERP** con datos de ejemplo. Es el **portátil 3** de la arquitectura del reto (ver carpeta 8).

## Contenido de la carpeta

| Archivo / carpeta | Qué es |
|---|---|
| `1_INTERFAZ_SCADA_MES_ERP.json` | Flujo de Node-RED con todo el SCADA, MES y ERP |
| `NUCLEO_FUNCION_COMPLETO.js` | Código del nodo función "Núcleo" (toda la lógica), para leerlo sin abrir Node-RED |
| `vue/` | Plantillas de las pantallas (`hdr.vue`, `op.vue`, `sec.vue`, `ind.vue`, `alm.vue`, `tags.vue`, `mes.vue`, `erp.vue`) |
| `capturas/` | Una captura por pestaña |
| `simuladores/` | `3_SIMULADOR_PLC.json` y `2_SIMULADOR_ROBOT_STUDIO.json`, solo para pruebas sin los equipos reales |

## Requisitos

- Node-RED 5.0.10
- `@flowfuse/node-red-dashboard` (Dashboard 2.0)
- Acceso al broker MQTT configurado en el nodo `integra flux MQTT` (ver carpeta 8)

## Cómo usarlo

1. En Node-RED: menú → **Import** → pegar `1_INTERFAZ_SCADA_MES_ERP.json`.
2. Abrir el nodo de configuración `integra flux MQTT` y revisar servidor y puerto.
3. **Deploy**.
4. Abrir `http://<ip-del-portátil>:1880/dashboard`.

## Pestañas y qué se ve

| Pestaña | Contenido |
|---|---|
| Cabecera (siempre) | Enlace con el PLC y el ABB, latido, estado de la línea, reloj y franja con la alarma principal |
| Proceso | Sinóptico de la línea y del robot, START, STOP y RESET, quesos por caja, testigos y eventos |
| Secuencia | Pasos del Grafcet (rama principal y rama B) con qué pasó, qué pasa si falla y su estado |
| Indicadores | OEE, A·P·Q, MTBF y MTTR, ciclo por caja con tendencia, Pareto de paros y paros recientes |
| Alarmas | Activas con prioridad y acción, reconocer, las más frecuentes e historial de eventos |
| Tags | Lista de tags con grupo, dirección, tipo, valor, último dato y descripción |
| MES | Órdenes · Nueva orden · Insumos · Trazabilidad · Turnos y mantenimiento |
| ERP | Clientes · Proveedores · Orden de venta · Orden de compra · Inventario · Historial |

## Cómo funciona (lógica en Node-RED)

1. **Entrada:** 14 nodos `mqtt in`, uno por señal. Cada nodo `change` siguiente pone `msg.topic = nombre del tag`.
2. **Núcleo:** un único nodo `function` con 4 salidas. Guarda el último valor de cada tag y se activa también con un `inject` cada 1 s. Calcula estado, secuencia, alarmas, indicadores, MES y ERP.
3. **Salida 1 (vista):** un solo paquete que reciben los 14 nodos `ui-template` (cabecera y pantalla de cada pestaña). Las pantallas solo dibujan; no calculan.
4. **Salida 2 (mandos):** un `switch` separa por `msg.topic` hacia 5 nodos `mqtt out`: START, STOP, RESET, CONT_S2.PRE y el comando del robot.
5. **Salidas 3 y 4:** alarmas y eventos se guardan en `alarmas_linea.ndjson` y `eventos_linea.ndjson`.

Al pulsar START el núcleo deja en cero el robot y la estiba. Los mandos tienen enclavamientos y levantan una alarma si el equipo no responde.

## Indicadores

- **Ter** = tiempo con MARCHA y sin FALLA (PLC) · **Tpr** = turno menos paros planificados
- **Disponibilidad (A)** = Ter ÷ Tpr
- **Rendimiento (P)** = cajas × ciclo ideal ÷ Ter, máximo 100 %. El ciclo ideal es 30 s por caja y se puede cambiar en la pestaña Indicadores.
- **Calidad (Q)** = (cajas − rechazos) ÷ cajas
- **OEE** = A × P × Q
- **Ciclo promedio** = promedio del tiempo de cada caja
- **Quesos por hora** = quesos por caja × 3600 ÷ ciclo promedio
- **MTBF** = Ter ÷ número de fallas · **MTTR** = tiempo total en falla ÷ número de fallas

**Datos del PLC:** MARCHA y FALLA (Ter), CAJAS_LLENAS.ACC (cajas y ciclo), CONT_S2.PRE (quesos por caja), FALLA y FALLA_COD (fallas).
**Datos del operador o del MES:** rechazos, turno y paros planificados.

Ejemplo: 81,8 % × 88,9 % × 95 % = OEE 69,1 %.

## MES y ERP

- **MES:** órdenes con lote, meta y avance; insumos plan contra consumo real; trazabilidad por caja; turnos, paros planificados y mantenimiento (alimentan el OEE).
- **ERP:** clientes, proveedores, ventas, compras e inventario. Un pedido baja como orden al MES y la producción real sube al inventario de producto terminado.
- **Alcance:** son prototipos del flujo de información entre los niveles ISA-95 (SCADA N3, MES N4, ERP N5). Usan datos de ejemplo guardados en memoria. No son un MES comercial ni SAP.

## Nota de diseño

La guía del Proyecto Integrador menciona Ignition y OPC. Usamos **Node-RED** porque es la herramienta de los talleres del curso; Ignition y OPC UA quedan como mejora.

## Limitaciones y mejoras

- Probado solo con simuladores y con un broker público de pruebas; falta probar con los equipos reales.
- Mejoras del SCADA: OPC UA directo al PLC, usuarios y permisos, histórico en base de datos, revisión formal de ISA-101 e ISA-18.2, receta y estado del lote en pantalla.
- Mejoras de MES y ERP: base de datos y tableros en Power BI; mapeo de datos hacia SAP y costos por orden; recetas ISA-88.
