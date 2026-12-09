# Gemelo digital de la línea de quesos (Siemens NX MCD)

Módulo 05 · Digital Factory · Equipo INTEGRAFLUX

Este documento describe lo que se construyó en NX MCD: las tres máquinas modeladas, el inventario de sensores y actuadores, las señales, la física, el ciclo de la empacadora y la conexión con el control. La lógica del PLC y el SCADA se documentan en sus propios módulos.

---

## 1. Resumen

| Elemento | Detalle |
|---|---|
| Software | Siemens NX con Mechatronics Concept Designer (MCD) |
| Máquinas modeladas | 3: empacadora (funcional), moldeadora y prensadora |
| Sensores | 5 (empacadora) |
| Actuadores | 4: 3 bandas y 1 pistón (empacadora) |
| Señales NX | 13: 5 salen de NX y 8 entran a NX |
| Conexión con el control | OPC DA mediante RSLinx (Signal Mapping) |
| Capacidad de referencia | 2.400 quesos/hora, 20 quesos por caja |

**Alcance.** Es un modelo académico. Las dimensiones, tiempos y masas no son las de un equipo real; los datos de origen y los supuestos se indican en cada tabla.

---

## 2. Arquitectura del gemelo

```mermaid
flowchart LR
    A["Controlador<br/>(PLC)"] -- "RSLinx · OPC DA" --> B["Signal Mapping<br/>13 señales"]
    B --> C["NX MCD<br/>modelo físico"]
    C -- "5 sensores" --> B
    B -- "8 órdenes" --> C
```

- **NX MCD** simula la física (cuerpos, colisiones, bandas, pistón) y publica el estado de los sensores.
- **RSLinx** hace de servidor OPC DA entre NX y el controlador.
- El **Signal Mapping** enlaza cada señal de NX con una variable del controlador (13 con 13).

---

## 3. Empacadora (máquina funcional)

Máquina de la línea no continua: cada caja es un ciclo. Recibe el queso por la banda 1, lo cuenta y llena cajas de 20 unidades que avanzan por las bandas 2 y 3.

### 3.1 Qué exige el proceso

| Dato | Valor | Origen |
|---|---|---|
| Capacidad | 2.400 unidades/hora | Enunciado |
| Quesos por caja | 20 | Enunciado |
| Permanencia de la caja llena en la banda 3 | 5 s | Enunciado |
| Ciclo objetivo | 30 s por caja (2.400 ÷ 20 = 120 cajas/h) | Calculado |

### 3.2 Producto

| Elemento | Medidas | Masa | Origen |
|---|---|---|---|
| Queso | 100 × 60 × 40 mm | 0,25 kg | Propuesto (presentación típica de 250 g) |
| Caja | 400 × 300 × 100 mm | 0,5 kg | Propuesto |
| Caja llena | n/a | 5,5 kg | Calculado (20 × 0,25 + 0,5) |

La caja sale del queso: en un fondo de 400 × 300 mm caben 4 a lo largo y 5 a lo ancho, es decir, 20 quesos exactos en una sola capa.

### 3.3 Bandas

| Banda | Función | Largo × ancho | Altura | Velocidad |
|---|---|---|---|---|
| 1 | Quesos | 1.600 × 150 mm | z = 900 mm | 250 mm/s |
| 2 | Cajas vacías | n/a × 350 mm | z = 600 mm | 300 mm/s |
| 3 | Cajas llenas | n/a × 350 mm | z = 600 mm | 250 mm/s |

- La banda 1 queda más alta para que el queso caiga dentro de la caja (≈ 200 mm sobre su borde).
- Un queso nace cada 1,3 s a 250 mm/s: quedan 325 mm entre quesos y un hueco de 225 mm, suficiente para que el sensor S2 los cuente uno por uno.
- El desnivel entre bandas permite ubicar el pistón debajo del extremo de la banda 1.

### 3.4 Ciclo de operación

```mermaid
flowchart TD
    A["1. Se genera un queso crudo<br/>(EMITIR_crudo)"] --> B["2. S1 lo detecta<br/>y la banda 1 lo lleva al sellado"]
    B --> C["3. Sale el queso empacado<br/>(EMITIR_empacado)"]
    C --> D["4. S2 cuenta cada queso<br/>y cae en la caja"]
    D --> E{"¿20 quesos?"}
    E -- "No" --> C
    E -- "Sí" --> F["5. Pistón empuja la caja<br/>hacia la banda 3 (PIST_extender)"]
    F --> G["6. S4 confirma la llegada<br/>y la banda 3 la lleva a S5"]
    G --> H["7. A los 5 s una placa que representa<br/>al robot la retira (CAJA_desaparece)"]
    H --> I["8. Nace una caja vacía en la banda 2<br/>(EMITIR_caja_vacia) y S3 la detecta"]
    I --> A
```

### 3.5 Pistón y placa de retiro

| Dato | Valor | Origen |
|---|---|---|
| Carrera del pistón | 380 mm | Calculado (≈ 370 mm entre ejes de banda + 10 mm de margen) |
| Velocidad del pistón | 400 mm/s (recorre la carrera en ≈ 0,95 s) | Propuesto |
| Masa pistón / placa | 2 kg / 1 kg | Propuesto |
| Carrera de la placa de retiro | 100 mm | Calculado |
| Velocidad de la placa | 300 mm/s | Propuesto |

**Por qué la placa.** En la planta real un robot toma la caja a los 5 s. En el gemelo, la placa lo representa: al tocar la caja, un sensor de colisión activa su eliminación. Así la banda 3 solo se mueve cuando el pistón empuja una caja llena.

---

## 4. Sensores y actuadores

### 4.1 Sensores (5)

| Sensor | Tipo | Qué detecta |
|---|---|---|
| S1 | Haz pasante | Queso entrando a la empacadora |
| S2 | Haz pasante | Queso en el extremo de la banda 1 (cuenta hasta 20) |
| S3 | Difuso | Caja vacía en la posición de llenado |
| S4 | Difuso | Caja llena que llegó a la banda 3 |
| S5 | Haz pasante | Caja llena al final de la banda 3 |

El haz pasante se usa para contar objetos pequeños que cruzan una línea; el difuso, para confirmar la presencia de un objeto grande en un punto.

### 4.2 Actuadores (4)

| Actuador | Función |
|---|---|
| M1 · banda 1 | Transporta los quesos |
| M2 · banda 2 | Lleva la caja vacía a la posición de llenado |
| M3 · banda 3 | Lleva la caja llena al final |
| Pistón | Empuja la caja de la banda 2 a la banda 3 |

La placa de retiro representa al robot y los generadores de objetos son artificios del gemelo; ninguno se cuenta como actuador de la máquina real.

---

## 5. Señales en NX (Symbol Table)

| Señal | Sentido (desde NX) | Tipo | Función |
|---|---|---|---|
| `S1_queso` | Sale | int | Sensor S1 |
| `S2_final` | Sale | int | Sensor S2 |
| `S3_caja_pos` | Sale | int | Sensor S3 |
| `S4_caja_b3` | Sale | int | Sensor S4 |
| `S5_caja_fin` | Sale | int | Sensor S5 |
| `M1_banda1` | Entra | int | Marcha de la banda 1 |
| `M2_banda2` | Entra | int | Marcha de la banda 2 |
| `M3_banda3` | Entra | int | Marcha de la banda 3 |
| `PIST_extender` | Entra | int | Extiende el pistón |
| `EMITIR_crudo` | Entra | int | Genera un queso crudo |
| `EMITIR_empacado` | Entra | int | Genera un queso empacado |
| `EMITIR_caja_vacia` | Entra | int | Genera una caja vacía |
| `CAJA_desaparece` | Entra | int | Elimina la caja llena |

**Tipo entero.** RSLinx entrega los datos por OPC DA como enteros (0 y 1), aunque en el controlador sean booleanos. El gemelo se adaptó a ese tipo para no modificar la lógica del control.

**Pulsos.** Las señales de generación de objetos son pulsos, no niveles: un solo ciclo de scan del controlador es demasiado corto para que NX lo lea.

---

## 6. Conexión con el control (Signal Mapping)

1. En NX, el Signal Mapping usa el tipo **OPC DA** con el servidor **RSLinx Remote OPC Server**.
2. Se enlazan las 13 señales de MCD con las 13 variables externas del proyecto del controlador (mapeo uno a uno).
3. Cada señal de sensor (Output en NX) se escribe hacia el controlador; cada orden (Input en NX) se lee desde él.

El detalle del programa del controlador se documenta en el módulo de PLC.

---

## 7. Física del modelo

| Elemento | Configuración |
|---|---|
| Quesos | Cuerpo rígido con colisión; masa 0,25 kg; material cuajada (fricción ≈ 0,5, rebote ≈ 0) |
| Cajas | Cuerpo rígido con colisión; masa 0,5 kg; material cartón (fricción ≈ 0,6, rebote ≈ 0) |
| Bandas | Cuerpos fijos con colisión y superficie de transporte |
| Pistón y placa | Cuerpos con movimiento lineal controlado por señal |
| Sensores | Sensores de colisión (haz pasante y difuso) que disparan las señales S1 a S5 |
| Generación de objetos | Generadores de objetos accionados por pulsos de las señales `EMITIR_*` |
| Eliminación de objetos | Eliminadores en el sellado, sobre la caja y en la placa de retiro |

**Decisiones de modelado**

- **El queso empacado es un objeto distinto del crudo.** Permite cambiar su apariencia al salir del sellado; en el proceso real es el mismo queso, ya envuelto.
- **La caja llena no contiene 20 quesos físicos.** El conteo lo hace S2 y la caja se considera llena al llegar a 20. Simular 20 cuerpos apilados por caja hacía inestable la simulación.
- **Rebote casi nulo** para que los quesos no reboten al caer en la caja.
- **Pulsos de 0,5 s e intervalo de generación de 0,6 s.** Con pulsos de 0,2 s, NX perdía alguno cuando iba lento; el intervalo debe ser mayor que el pulso para que cada pulso cree una sola copia.

---

## 8. Tiempos y capacidad

| Tiempo | Valor | Origen |
|---|---|---|
| Emisión de quesos | cada 1,3 s | Calculado: (30 s − ≈ 4 s no productivos) ÷ 20 |
| Caída del último queso | 1 s | Supuesto |
| Extensión y retorno del pistón | 1 s y 1 s | Supuesto |
| Retiro por robot | 5 s | Enunciado |
| Sellado | 0,5 s | Supuesto |

| Ciclo | Valor |
|---|---|
| Objetivo | 30 s por caja (2.400 u/h) |
| Teórico del gemelo | ≈ 31 a 37 s (≈ 1.950 a 2.300 u/h) |
| Observado en la simulación | ≈ 35 a 40 s en el llenado |

**Por qué el ciclo observado supera el objetivo**

1. Los 30 s son un ideal: la lógica con bandas agrega tiempos que el cálculo base no cuenta (tránsito del primer empacado hasta S2, llegada de la caja vacía, arranque de cada ciclo).
2. NX corre más lento que el tiempo real en la máquina virtual, mientras el controlador cuenta en tiempo real.

La lógica y los datos son coherentes con 2.400 u/h. La diferencia viene del rendimiento del simulador y de los tiempos no productivos, no de un error de diseño.

---

## 9. Moldeadora

Operación de moldeado, previa al prensado. Modelo académico: solo se conoce un dato real, 250 g por pieza.

| Parámetro | Valor | Origen |
|---|---|---|
| Pieza moldeada | 100 × 60 × 40 mm, ≈ 252 g | Supuesto y calculado |
| Piezas por ciclo | 30 (6 filas de 5) | Supuesto |
| Bloque de cuajada | 600 × 300 × 40 mm, 7,5 kg | Calculado |
| Ancho útil de banda | 420 mm | Supuesto |
| Velocidad de banda | 0,30 m/s | Supuesto |
| Tiempo de moldeo (banda detenida) | 10 s | Supuesto |
| Intervalo entre filas | 1 s | Supuesto |

**Sensores.** Tres barreras fotoeléctricas (emisor y receptor sobre los rieles): llegada del bloque, posición en la estación y salida de piezas, que cuenta una fila por vez.

**Secuencia.**

1. Nace un bloque de cuajada en la banda y esta avanza.
2. Al llegar a la posición de la estación, la banda se detiene y se moldea durante 10 s (luz amarilla).
3. Se elimina el bloque y la banda avanza; salen 6 filas de 5 piezas, una cada segundo.
4. Un eliminador en el final de la banda retira las piezas y el ciclo se reinicia.

| Resultado | Valor |
|---|---|
| Tiempo de ciclo | ≈ 20,8 s |
| Capacidad nominal | ≈ 1.296 kg/h |

Son resultados de los supuestos anteriores, no de un equipo real.

---

## 10. Prensadora

Operación de prensado, a continuación del moldeado. Recibe las 30 piezas que entrega la moldeadora, las prensa y las entrega por su banda de salida.

| Componente | Función |
|---|---|
| Dos cilindros hidráulicos | Están sobre la prensadora y bajan la platina para prensar las piezas |
| Dos tuberías hidráulicas | Llevan el aceite entre la unidad hidráulica y los cilindros |
| Unidad hidráulica (caja azul en el piso) | Tanque de aceite, motor con bomba y manómetro; da la fuerza de prensado |
| Platina | Baja sobre las 30 piezas y las prensa |

En el modelo, la unidad hidráulica va en el piso y se conecta con los dos cilindros mediante las tuberías, como en la máquina real.

---

## 11. Supuestos pendientes de confirmar

- Tiempos de caída, sellado y retorno del pistón: valores razonables, no medidos.
- Posición donde nace la caja vacía: define el tiempo de llegada a S3 (≈ 2 s si nace cerca, ≈ 6 s si nace al inicio de la banda 2).
- Masas y fricciones: valores típicos, ajustables si el modelo reacciona mal.
- Medidas reales de la moldeadora y de la prensadora (fuerza, carrera y tiempo de prensado).
