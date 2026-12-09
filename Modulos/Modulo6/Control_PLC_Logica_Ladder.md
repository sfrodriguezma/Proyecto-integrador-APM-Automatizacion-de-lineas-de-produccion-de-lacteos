# Control PLC de la línea de quesos: GRAFCET, máquina de estados y Ladder

Documentación técnica del módulo 6 (Control PLC) de IntegraFlux. Explica la lógica que controla la empacadora de quesos en Logix Emulate / Studio 5000, desde el diseño en GRAFCET hasta cada rung del programa, y cómo se relaciona con el gemelo digital de Siemens NX y con el SCADA en Node-RED.

El proyecto de Studio 5000 acompaña este documento en el repositorio. Aquí se explica lo que contiene y por qué está escrito así.

## Contenido

1. [Visión general](#1-visión-general)
2. [Señales entre el PLC, NX y el SCADA](#2-señales-entre-el-plc-nx-y-el-scada)
3. [Tags del controlador](#3-tags-del-controlador)
4. [GRAFCET principal](#4-grafcet-principal)
5. [GRAFCET del sellado](#5-grafcet-del-sellado)
6. [Supervisión: marcha, paro, falla y watchdogs](#6-supervisión-marcha-paro-falla-y-watchdogs)
7. [La misma lógica como máquina de estados](#7-la-misma-lógica-como-máquina-de-estados)
8. [Del GRAFCET al Ladder: la técnica](#8-del-grafcet-al-ladder-la-técnica)
9. [Organización en rutinas y orden de ejecución](#9-organización-en-rutinas-y-orden-de-ejecución)
10. [Ladder rutina por rutina](#10-ladder-rutina-por-rutina)
11. [Recorrido de un ciclo, scan a scan](#11-recorrido-de-un-ciclo-scan-a-scan)
12. [Situaciones especiales](#12-situaciones-especiales)
13. [Interfaz con el SCADA](#13-interfaz-con-el-scada)
14. [Pruebas](#14-pruebas)
15. [Decisiones y notas de diseño](#15-decisiones-y-notas-de-diseño)
16. [Cómo adaptar el programa](#16-cómo-adaptar-el-programa)
17. [Cómo importar el código en Studio 5000](#17-cómo-importar-el-código-en-studio-5000)
18. [Glosario de instrucciones](#18-glosario-de-instrucciones)

---

## 1. Visión general

La máquina controlada es una **empacadora** con tres bandas, una estación de sellado, un pistón y una placa de retiro:

| Elemento | Función |
|---|---|
| Banda 1 (M1) | Lleva los quesos hasta la caja; el sensor S2 los cuenta. |
| Banda 2 (M2) | Trae la caja vacía hasta la posición de llenado (sensor S3). |
| Banda 3 (M3) | Lleva la caja llena hasta el final (sensor S5), donde un robot la toma. |
| Estación de sellado | Empaca el queso; el sensor S1 lo detecta. |
| Pistón | Empuja la caja llena de la banda 2 a la banda 3 (sensor S4 confirma que llegó). |
| Placa | Representa al robot: borra la caja llena de la banda 3. |

El ciclo es: llenar una caja con **20 quesos** → el pistón la empuja a la banda 3 → el robot la toma → la placa la borra → llega la siguiente caja vacía. Con un ciclo de unos 30 s, el objetivo es 20 quesos × 120 cajas por hora = **2.400 unidades/h**.

El programa se diseñó **primero como GRAFCET** y de él se escribió el Ladder con **un bit por paso**. Esa decisión organiza todo el documento: el GRAFCET describe qué debe pasar, el Ladder lo implementa de forma literal, y la máquina de estados (sección 7) muestra que ambos son la misma lógica.

Tres ideas sostienen el diseño:

- **Dos ramas en paralelo.** Mientras la rama A llena la siguiente caja, la rama B saca la caja llena. Se sincronizan en una convergencia AND que protege al pistón: no empuja una caja nueva sobre la banda 3 hasta que la anterior haya sido borrada.
- **Un solo lugar para cada cosa.** Las transiciones están juntas en una rutina, las salidas en otra, los temporizadores en otra. Si algo falla, se sabe dónde buscar.
- **Seguridad alrededor de la secuencia, no dentro.** MARCHA y FALLA se colocan en serie con cada transición y cada salida, de modo que congelan la máquina sin modificar los bits de paso.

---

## 2. Señales entre el PLC, NX y el SCADA

El contrato de señales con el gemelo digital (NX MCD, vía OPC DA con RSLinx) y con el SCADA (Node-RED) es el siguiente. Son 5 entradas y 8 salidas hacia NX.

### Sensores (NX → PLC)

| Tag | Significado |
|---|---|
| `S1_queso` | Queso dentro de la máquina empacadora (sellado). |
| `S2_final` | Queso al final de la banda 1; se cuentan hasta 20. |
| `S3_caja_pos` | Caja vacía en posición de llenado (final de la banda 2). |
| `S4_caja_b3` | Caja llena llegó a la banda 3. |
| `S5_caja_fin` | Caja llena al final de la banda 3. |

### Órdenes (PLC → NX)

| Tag | Significado |
|---|---|
| `M1_banda1`, `M2_banda2`, `M3_banda3` | Marcha de las bandas. La banda 3 corre a 250 mm/s. |
| `PIST_extender` | 1 extiende el pistón; 0 lo retrae. |
| `EMITIR_crudo` | Pulso que crea un queso sin empacar al inicio de la banda 1. |
| `EMITIR_empacado` | Pulso que crea el queso empacado a la salida del sellado. |
| `EMITIR_caja_vacia` | Pulso que crea una caja vacía al inicio de la banda 2. |
| `CAJA_desaparece` | Se mantiene 1 s: la placa borra la caja llena de la banda 3. |

Los pulsos hacia NX duran **al menos 0,2 s**: un solo scan del PLC es demasiado corto para que NX lo vea. NX debe crear un objeto por pulso, en el flanco de subida, no durante todo el pulso. `CAJA_desaparece` se mantiene 1 s para dar tiempo a que la placa toque la caja.

Las señales `EMITIR_*` y `CAJA_desaparece` existen solo porque el modelo es un gemelo digital: le piden a NX crear o borrar objetos. En una planta real no existirían.

### Comandos y estado (SCADA ↔ PLC)

| Tag | Sentido | Significado |
|---|---|---|
| `START`, `STOP`, `RESET` | SCADA → PLC | Habilitar, detener y reinicializar el ciclo. |
| `MARCHA`, `FALLA` | PLC → SCADA | Máquina habilitada; falla enclavada. |
| `ESTADO`, `ESTADO_B` | PLC → SCADA | Paso activo de la secuencia principal y de la rama B (sección 13). |
| `CONT_S2.ACC` | PLC → SCADA | Quesos contados en la caja actual. |
| `CAJAS_LLENAS.ACC` | PLC → SCADA | Cajas terminadas. |
| `FALLA_COD` | PLC → SCADA | Código del watchdog que venció (sección 6.4). |

`START`, `STOP` y `RESET` se leen **como niveles**, sin protección de un solo pulso. El SCADA debe devolverlos a 0 después de accionarlos.

---

## 3. Tags del controlador

Todos los tags son de **alcance de controlador**, de modo que cualquier rutina los ve.

### 3.1 BOOL

| Grupo | Tags |
|---|---|
| Desde NX | `S1_queso`, `S2_final`, `S3_caja_pos`, `S4_caja_b3`, `S5_caja_fin` |
| Desde el SCADA | `START`, `STOP`, `RESET` |
| Hacia NX | `M1_banda1`, `M2_banda2`, `M3_banda3`, `PIST_extender`, `EMITIR_crudo`, `EMITIR_empacado`, `EMITIR_caja_vacia`, `CAJA_desaparece` |
| Control general | `MARCHA`, `FALLA`, `Init_Cmd` |
| Pasos de la secuencia principal | `E0`, `E1`, `E2`, `E3`, `E4`, `A1`, `B1`, `B2`, `B3` |
| Pasos del sellado | `SE0`, `SE1`, `SE2` |
| Auxiliares | `PUL_CRUDO` (pulso interno de emisión de queso), `ONS_S1` (memoria del flanco de `S1_queso`) |

### 3.2 DINT

`ESTADO`, `ESTADO_B` y `FALLA_COD`.

### 3.3 Contadores

| Tag | Preset | Función |
|---|---|---|
| `CONT_S2` | 20 | Cuenta los quesos que llegan a S2 (una caja = 20). |
| `CAJAS_LLENAS` | 9999 | Cuenta las cajas terminadas. |

### 3.4 Temporizadores

**Retentivos (RTO)**: conservan su tiempo cuando la condición se pierde, y solo se borran con `RES`.

| Tag | Preset (ms) | Función |
|---|---|---|
| `T_CAIDA` | 1000 | En E2, tiempo que necesita el queso 20 para caer en la caja. |
| `T_EXT` | 1000 | En E3, tiempo de extensión del pistón. |
| `T_RET` | 1000 | En E4, tiempo de retracción del pistón. |
| `T_ROBOT` | 5000 | En B2, tiempo que el robot toma la caja. |
| `T_EMIT` | 1300 | Ritmo de emisión de quesos (1,3 s). |

**Con retardo a la conexión (TON)**: se borran en cuanto su condición cae.

| Tag | Preset (ms) | Función |
|---|---|---|
| `T_EC` | 200 | Duración del pulso `EMITIR_caja_vacia`. |
| `T_DES` | 1000 | Duración de `CAJA_desaparece` (placa). |
| `T_P1` | 200 | Duración del pulso `EMITIR_crudo`. |
| `T_SELLO` | 500 | Tiempo en el paso de sellado SE1. |
| `T_ESAL` | 200 | Duración del pulso `EMITIR_empacado`. |
| `WD_A1` | 10000 | Watchdog del paso A1. |
| `WD_E1` | 60000 | Watchdog del paso E1. |
| `WD_B1` | 15000 | Watchdog del paso B1. |
| `WD_E3` | 5000 | Watchdog del paso E3. |

Los valores son parámetros: se ajustan en el preset de cada temporizador sin tocar la lógica.

---

## 4. GRAFCET principal

![GRAFCET principal con supervisión](img/grafcet_principal.png)

La secuencia tiene **9 pasos** en **dos ramas paralelas**, más el paso inicial E0. La divergencia ocurre al salir de E4 (activa A1 y B1 a la vez) y la convergencia exige E2 y B3 activos.

```mermaid
stateDiagram-v2
    direction TB
    state f0 <<fork>>
    state f1 <<fork>>
    state j1 <<join>>
    [*] --> E0
    E0 --> f0 : START · S3 · MARCHA (primer ciclo)
    f0 --> E1
    f0 --> B3
    E1 --> E2 : CONT_S2 = 20
    E2 --> j1
    B3 --> j1
    j1 --> E3 : T_CAIDA.DN · T_DES.DN
    E3 --> E4 : T_EXT.DN · S4
    E4 --> f1 : T_RET.DN
    f1 --> A1
    f1 --> B1
    A1 --> E1 : S3
    B1 --> B2 : S5
    B2 --> B3 : T_ROBOT.DN
```

### 4.1 Pasos, acciones y transiciones

| Paso | Acciones (salidas) | Transición de salida | Siguiente |
|---|---|---|---|
| **E0** (inicial) | Ninguna | `START` en marcha (MARCHA) y caja en S3 (solo el primer ciclo) | E1 y B3 |
| **A1** (rama A) | M2 on: la banda 2 trae la caja vacía | S3 = 1 | E1 |
| **E1** | M1 on; un queso crudo cada 1,3 s; un pulso de 0,2 s de `EMITIR_caja_vacia` al entrar; S2 cuenta los quesos | `CONT_S2` llega a 20 | E2 |
| **E2** | M1 on solo hasta que `T_CAIDA` termina (1 s, cae el queso 20); luego M1 off mientras espera la convergencia | `T_CAIDA.DN` y `T_DES.DN`, con B3 activo (convergencia) | E3 |
| **B1** (rama B) | M3 on: la banda 3 lleva la caja llena | S5 = 1 | B2 |
| **B2** | M3 off: el robot toma la caja | `T_ROBOT` = 5 s | B3 |
| **B3** | `CAJA_desaparece` durante 1 s (la placa borra la caja); la banda 3 queda libre | Espera en la convergencia con E2 | E3 (por T2) |
| **E3** | `PIST_extender` on; `CONT_S2` se mantiene en 0 | `T_EXT` = 1 s y S4 = 1 | E4 |
| **E4** | `PIST_extender` off (el pistón se retrae); `CAJAS_LLENAS` + 1 | `T_RET` = 1 s | A1 y B1 (divergencia) |

Toda transición exige además `MARCHA = 1` (sección 6).

### 4.2 Por qué la convergencia es un seguro

La convergencia necesita **E2 y B3 activos a la vez**, más los temporizadores `T_CAIDA` y `T_DES` cumplidos. Eso garantiza dos cosas antes de que el pistón empuje una caja nueva sobre la banda 3:

1. La caja actual está llena (el queso 20 ya cayó).
2. La caja anterior ya fue **borrada** por la placa. `T_DES.DN` significa que la acción de 1 s terminó.

Si la rama B se atrasa (el robot o la caja tardan), B3 no se alcanza, la convergencia no se cruza y el pistón no empuja. Cuando B3 llega, T2 todavía espera el segundo de la placa, así que la caja vieja siempre se borra antes del siguiente empuje.

### 4.3 La banda 1 en E2

En E1 la banda 1 corre normalmente. En E2 corre **solo hasta que `T_CAIDA` termina**, y después se detiene aunque la máquina tenga que esperar en la convergencia. La razón: si la banda 3 se atrasa, E2 puede esperar mucho más del segundo que necesita el queso 20 para caer, y la banda 1 seguiría emitiendo queso hacia una caja que ya está llena. Esta corrección surgió en las pruebas con Studio 5000 (rung de `M1_banda1`, sección 10.4).

### 4.4 Ciclo en el tiempo

Con las duraciones de diseño, un ciclo se ve así desde la divergencia:

| Tiempo (s) | Evento |
|---|---|
| 0 | Arrancan las bandas 2 y 3 |
| ≈ 2 | La caja vacía llega a S3 y empieza E1 |
| ≈ 4 | La caja llena llega a S5 (rama B) |
| ≈ 10 | Termina la rama B: la banda 3 queda libre |
| ≈ 27 | Se cuentan 20 quesos en S2 (fin de E1) |
| ≈ 28 | Cae el queso 20 y se cruza la convergencia (fin de E2) |
| ≈ 29 | Pistón extendido (fin de E3) |
| ≈ 30 | Pistón retraído y nueva divergencia |

La rama A dura unos 28 s y la rama B unos 10 s, de modo que **B3 espera mucho antes** de que E2 termine. Por eso la banda 1 se reanuda en cuanto llega la caja vacía, sin esperar a la banda 3. Un ciclo de 30 s da 2.400 unidades/h (20 quesos × 120 cajas). El primer ciclo dura unos 6 s más, porque la banda 1 empieza vacía.

El ritmo de emisión (1,3 s por queso) es el que fija el ciclo: 20 quesos × 1,3 s = 26 s de llenado. Si NX mide algo distinto, `T_EMIT` es el parámetro que se ajusta para alcanzar el objetivo.

---

## 5. GRAFCET del sellado

![GRAFCET del sellado](img/grafcet_sellado.png)

Un segundo GRAFCET, de 3 pasos, corre **en paralelo** al principal mientras la máquina está en marcha. Está separado a propósito: un queso que se está sellando nunca se pierde cuando el GRAFCET principal cambia de paso.

| Paso | Acción | Transición de salida |
|---|---|---|
| **SE0** (espera) | Ninguna | Flanco de subida de `S1_queso` con `MARCHA` |
| **SE1** (sellado) | Ninguna: el eliminador físico de NX retira el queso crudo | `T_SELLO` = 0,5 s |
| **SE2** (salida) | Pulso `EMITIR_empacado`: nace el queso empacado | `T_ESAL` = 0,2 s, y vuelve a SE0 |

Este GRAFCET no tiene watchdog: sus pasos terminan por su propio temporizador. Es un ciclo simple de tres estados, así que aquí el GRAFCET y la máquina de estados son idénticos:

![Máquina de estados del sellado](img/fsm_sellado.png)

---

## 6. Supervisión: marcha, paro, falla y watchdogs

### 6.1 Los tres bits de control

| Bit | Se activa con | Se borra con | Efecto |
|---|---|---|---|
| `MARCHA` | `START` | `STOP`, `FALLA` o `Init_Cmd` | Habilita las bandas, el pistón y toda transición principal. |
| `FALLA` | Cualquier watchdog cumplido | `RESET` (a través de `Init_Cmd`) | Baja `MARCHA`: la máquina se congela y el SCADA muestra la falla. |
| `Init_Cmd` | Primer scan o `RESET` | Automáticamente (un scan en el arranque; con `RESET`, mientras se mantenga activo) | Borra pasos, pulsos, temporizadores y contadores, y activa E0 y SE0. |

### 6.2 Modos de operación

![Máquina de estados de los modos](img/fsm_modos.png)

| Modo | MARCHA | Secuencia | Cómo se sale |
|---|---|---|---|
| **INICIO** | 0 | E0 y SE0 activos | `START` → MARCHA |
| **MARCHA** | 1 | Avanzando paso a paso | `STOP` → DETENIDO; watchdog → FALLA; `RESET` → INICIO |
| **DETENIDO** | 0 | Congelada; los temporizadores RTO conservan su tiempo | `START` → MARCHA (continúa donde quedó); `RESET` → INICIO |
| **FALLA** | 0 | Congelada; `START` se ignora | Solo `RESET` → INICIO |

### 6.3 Por qué FALLA no es un paso del GRAFCET

En el Ladder, `FALLA` no apaga ni activa ningún bit de paso. La secuencia se queda donde estaba y solo `MARCHA` cae. Dibujar un paso "FALLA" en el GRAFCET sugeriría que los pasos se borran, que no es lo que hace el código. Por eso en el GRAFCET es una **capa global** (el recuadro rojo de la figura) y en la máquina de estados, que describe modos de operación, sí aparece como estado.

La consecuencia práctica es útil: tras una falla, `ESTADO` y `ESTADO_B` siguen mostrando **dónde se detuvo** cada rama.

### 6.4 Watchdogs

Cuatro pasos están vigilados. Cada watchdog es un **TON** que corre mientras su paso y `MARCHA` estén activos:

| Código (`FALLA_COD`) | Paso | Espera | Límite | Significado |
|---|---|---|---|---|
| 1 | A1 | `S3_caja_pos` | 10 s | La caja vacía no llegó. |
| 2 | E1 | Conteo de 20 quesos | 60 s | El conteo no llegó al límite. |
| 3 | B1 | `S5_caja_fin` | 15 s | La caja llena no llegó al final de la banda 3. |
| 4 | E3 | `S4_caja_b3` | 5 s | El pistón no completó el empuje. |

Los pasos E2, B2 y E4 no tienen watchdog porque terminan por su propio temporizador (`T_CAIDA`, `T_ROBOT`, `T_RET`). Si la rama B se atasca, `WD_B1` lo detecta; un E2 que esperara indefinidamente a B3 queda cubierto de forma indirecta por ese mismo watchdog.

### 6.5 El problema de la evidencia perdida y `FALLA_COD`

Hay un detalle de diseño que explica por qué existe `FALLA_COD`. Los watchdogs son TON habilitados por `MARCHA`. Cuando un watchdog vence, `FALLA` se enclava y **baja `MARCHA`**; en el siguiente scan el rung del watchdog ya no está habilitado, el TON se borra y su bit `.DN` vuelve a 0. La falla queda enclavada, pero **la evidencia de cuál watchdog venció desaparece**.

Para conservarla, el programa guarda el código del watchdog (tabla de arriba) en `FALLA_COD` en el instante en que vence. El SCADA lo traduce a una descripción y guarda el historial de fallas.

Esto también explica por qué la rung de `FALLA` incluye a `FALLA` misma en paralelo (sección 10.1): sin ese auto-sostén, la falla se apagaría sola en cuanto el watchdog se borrara.

---

## 7. La misma lógica como máquina de estados

Una máquina de estados finitos (FSM) describe la secuencia como una lista de estados y flechas. Como el GRAFCET tiene **dos ramas que corren a la vez**, la FSM necesita estados combinados: cada estado es una pareja (paso de la rama A, paso de la rama B).

![Máquina de estados de la secuencia](img/fsm_secuencia.png)

- Las **columnas** son la rama A (A1, E1, E2) y las **filas** la rama B (B1, B2, B3): moverse a la derecha avanza la rama A y bajar avanza la rama B.
- Las flechas **azules** son la ruta normal de un ciclo real: la rama B termina primero (hacia los 10 s) y espera en B3 mientras la rama A sigue contando quesos.
- Las flechas **grises** ocurren solo si una rama es más lenta de lo habitual.
- **M1\*** significa que la banda 1 corre solo durante el primer segundo de E2.
- La salida de cada estado se muestra debajo de su nombre (salidas tipo Moore: dependen solo del estado).

Dos ramas de tres pasos producen 3 × 3 = **9 estados combinados**, más E0, E3 y E4: **12 estados** de la secuencia, y `FALLA` como estado de modo. Por eso el GRAFCET es más compacto: una tercera rama de tres pasos llevaría la FSM a 27 estados combinados, y el GRAFCET solo crecería en tres pasos. La **convergencia** es la única flecha que sale de (E2, B3), y es exactamente la rung T2 del Ladder.

### 7.1 Equivalencias: GRAFCET, FSM y Ladder

| GRAFCET | Máquina de estados | Ladder |
|---|---|---|
| Paso (E1, B2…) | Estado, o una mitad de un estado combinado | Un BOOL por paso |
| Paso activo | Estado actual | Bit del paso = 1 |
| Transición con condición | Flecha con una guarda | Una rung: paso previo, condición y `MARCHA`; luego apagar el paso viejo y activar el nuevo |
| Divergencia AND (E4 → A1 + B1) | Flecha hacia el estado combinado (A1, B1) | Una rung con dos `OTL` (T4) |
| Convergencia AND (E2 + B3 → E3) | Una sola flecha de salida desde (E2, B3) | Una rung con dos `XIC` de paso y dos `OTU` (T2) |
| Acción de un paso | Salida del estado | Rung de salida que lee el bit del paso (R30) |
| Condición de tiempo | Guarda con temporizador | `RTO` o `TON` y su bit `.DN` |
| Paso inicial E0 | Estado inicial (borde doble) | La rung de inicialización activa E0 y SE0 |
| Paro y falla globales | Modos INICIO, MARCHA, DETENIDO y FALLA | Enclavamientos `MARCHA` y `FALLA` en serie con cada transición |

---

## 8. Del GRAFCET al Ladder: la técnica

El Ladder se escribe en formato de texto ASCII de Studio 5000 (`BST … NXB … BND` para ramas en paralelo). Cinco ideas bastan para entenderlo todo.

### 8.1 Un bit por paso

Cada paso es un BOOL (`E1`, `B2`, `SE0`…). Que el paso esté activo significa que su bit vale 1. Con un bit por paso, una divergencia o una convergencia se escribe en **una sola rung**, que apaga o activa dos pasos a la vez en el mismo scan.

### 8.2 Una rung por transición

Una transición es una rung con este patrón:

```
XIC <paso previo>  XIC <condición>  XIC MARCHA   OTU <paso previo>  OTL <paso siguiente>
```

Ejemplo, la transición de E1 a E2:

```
XIC E1 XIC CONT_S2.DN XIC MARCHA OTU E1 OTL E2
```

- `XIC E1`: el paso previo está activo.
- `XIC CONT_S2.DN`: se cumple la condición (el conteo llegó a 20).
- `XIC MARCHA`: la máquina está habilitada.
- `OTU E1` / `OTL E2`: se apaga el paso viejo y se activa el nuevo. Se usan `OTL`/`OTU` (con memoria) y no `OTE`, porque el paso debe **permanecer** activo después de que la condición deje de cumplirse.

![Rungs de transición](img/ladder_transiciones.png)

### 8.3 Las transiciones se escriben del último paso al primero

Las rungs se evalúan de arriba hacia abajo en cada scan. Si una rung activa un paso y una rung **posterior** lo examina, esa segunda rung ve el paso ya activo y podría avanzarlo en el **mismo scan**: un paso saltaría de largo. Escribir las transiciones del último paso al primero evita ese efecto: cuando una rung activa un paso, las rungs que lo examinan ya fueron evaluadas en ese scan. Así **una sola transición por paso y por scan**.

El orden es: TB2, TB1, T4, T3, T2, T1, TA, T0. La rutina de sellado sigue la misma regla (SE2, SE1, SE0).

### 8.4 Las salidas leen pasos, nunca transiciones

Las salidas dependen únicamente de los bits de paso y de `MARCHA`. Están todas en una rutina (R30). Si una salida está mal, se busca en un solo lugar, y como se evalúan después de las transiciones, muestran el paso que está activo **en este scan**.

### 8.5 Seguridad por enclavamiento global

`MARCHA` va en serie con toda transición y toda salida. Con `MARCHA = 0` ninguna transición dispara y todas las salidas caen, pero los **bits de paso no se tocan**. Por eso `STOP` y `FALLA` congelan la máquina y `START` la reanuda exactamente donde estaba.

---

## 9. Organización en rutinas y orden de ejecución

Las rungs se reparten en **siete rutinas** de `MainProgram`, llamadas en orden desde `MainRoutine`:

| Orden | Rutina | Contenido | Por qué está separada |
|---|---|---|---|
| 1 | `R00_Init` | `Init_Cmd`, `FALLA`, `MARCHA` e inicialización | Debe correr primero: todo lo demás lee sus bits |
| 2 | `R10_Transitions` | Todas las transiciones, del último paso al primero | El orden de las rungs mantiene una transición por scan |
| 3 | `R20_Timers` | Temporizadores de paso y watchdogs | Solo lógica de tiempo; las transiciones leen sus bits `.DN` |
| 4 | `R30_Outputs` | Bandas, pistón y pulsos a NX | Único lugar que maneja las salidas |
| 5 | `R40_Cheese` | Emisión de quesos cada 1,3 s y conteo | Proceso independiente que alimenta a S2 y al contador |
| 6 | `R50_Sealing` | GRAFCET del sellado | GRAFCET propio, en paralelo al principal |
| 7 | `R60_Status` | `ESTADO` y `ESTADO_B` para el SCADA | Copia de solo lectura del estado; corre al final |

`MainRoutine` los llama con una rung cada uno:

```
JSR R00_Init 0
JSR R10_Transitions 0
JSR R20_Timers 0
JSR R30_Outputs 0
JSR R40_Cheese 0
JSR R50_Sealing 0
JSR R60_Status 0
```

### 9.1 Reglas que no pueden cambiar

1. **`R00_Init` se llama primero**, para que `Init_Cmd`, `FALLA` y `MARCHA` estén actualizados antes de evaluar cualquier transición.
2. **Todas las transiciones permanecen en una rutina, del último paso al primero.** Separarlas cambiaría el orden de evaluación.
3. **Las salidas y el estado van después de las transiciones**, para mostrar los pasos activos en este scan.

La división en siete rutinas es una recomendación de orden, no un requisito: Studio 5000 ejecutaría igual la misma lógica en una sola rutina. Una alternativa más corta usa tres: secuencia principal (R00 a R30), quesos (R40) y sellado (R50), siempre que se respeten las tres reglas.

### 9.2 Retardo de un scan entre rutinas

Como `R10` (transiciones) corre antes que `R20` (temporizadores), una transición lee los bits `.DN` calculados en el **scan anterior**. Es un retardo de un scan (milisegundos), irrelevante frente a tiempos de 0,2 a 60 s. Lo contrario no ocurre: los temporizadores ven los pasos ya actualizados en el mismo scan, y las salidas también.

---

## 10. Ladder rutina por rutina

Las rungs se muestran en el formato de texto de Studio 5000. Los comentarios `//` explican cada una; no van en el editor.

### 10.1 `R00_Init`: arranque, falla y marcha

**R01: Init (debe ser la primera rung)**

```
BST XIC S:FS NXB XIC RESET BND OTE Init_Cmd
```

`Init_Cmd` es verdadero en el **primer scan** (`S:FS`, bit del sistema "first scan") o mientras `RESET` esté activo. Existe porque los bits de paso son retentivos: al pasar el controlador de Program a Run, una máquina detenida a mitad de ciclo reanudaría con E0 y otro paso activos a la vez. Un solo bit de inicialización resuelve ambos casos (arranque y reinicio).

**R02: Enclavamiento de falla**

```
BST XIC WD_A1.DN NXB XIC WD_E1.DN NXB XIC WD_B1.DN NXB XIC WD_E3.DN NXB XIC FALLA BND XIO Init_Cmd OTE FALLA
```

Cuatro watchdogs y la propia `FALLA` en paralelo: si cualquiera es verdadero, `FALLA` se activa y **se auto-sostiene**. Solo `Init_Cmd` (primer scan o `RESET`) la rompe, mediante el `XIO`.

![Enclavamientos de MARCHA y FALLA](img/ladder_enclavamientos.png)

**R03: Enclavamiento de MARCHA**

```
BST XIC START NXB XIC MARCHA BND XIO STOP XIO FALLA XIO Init_Cmd OTE MARCHA
```

`START` o la propia `MARCHA` (auto-sostén), y ni `STOP`, ni `FALLA`, ni `Init_Cmd`. Dos consecuencias:

- `START` se **ignora mientras `FALLA` = 1**: hace falta `RESET`.
- `RESET` no puede reiniciar la máquina de inmediato: `Init_Cmd` rompe `MARCHA` en el mismo scan del reinicio, así nada avanza durante él. Después de un `RESET` la máquina queda en reposo hasta un nuevo `START`.

**R04: Inicialización**

```
XIC Init_Cmd OTU E1 OTU E2 OTU E3 OTU E4 OTU A1 OTU B1 OTU B2 OTU B3 OTU SE1 OTU SE2 OTU PUL_CRUDO OTL E0 OTL SE0 RES CONT_S2 RES CAJAS_LLENAS RES T_EMIT
```

Con `Init_Cmd` activo, apaga todos los pasos, activa E0 y SE0, y reinicia los contadores y el temporizador de emisión. Los demás temporizadores no necesitan `RES` aquí: al desaparecer los pasos que los habilitan, sus rungs dejan de ser verdaderas y se borran solos (los de paso mediante sus rungs `XIO … RES`, y los TON porque su condición cae).

### 10.2 `R10_Transitions`: transiciones, del último paso al primero

```
// TB2   B2 → B3
XIC B2 XIC T_ROBOT.DN XIC MARCHA OTU B2 OTL B3

// TB1   B1 → B2
XIC B1 XIC S5_caja_fin XIC MARCHA OTU B1 OTL B2

// T4    E4 → A1 y B1 (divergencia AND)
XIC E4 XIC T_RET.DN XIC MARCHA OTU E4 OTL A1 OTL B1

// T3    E3 → E4
XIC E3 XIC T_EXT.DN XIC S4_caja_b3 XIC MARCHA OTU E3 OTL E4

// T2    E2 y B3 → E3 (convergencia AND; espera la acción de la placa)
XIC E2 XIC B3 XIC T_CAIDA.DN XIC T_DES.DN XIC MARCHA OTU E2 OTU B3 OTL E3

// T1    E1 → E2
XIC E1 XIC CONT_S2.DN XIC MARCHA OTU E1 OTL E2

// TA    A1 → E1
XIC A1 XIC S3_caja_pos XIC MARCHA OTU A1 OTL E1

// T0    E0 → E1 y B3 (solo el primer ciclo)
XIC E0 XIC S3_caja_pos XIC MARCHA OTU E0 OTL E1 OTL B3
```

Qué destacar de cada una:

- **TB2 y TB1** son la rama B. B2 espera 5 s (el robot toma la caja) y B1 espera la llegada a S5.
- **T4** es la divergencia: una condición, dos `OTL`. Arranca las dos ramas en el mismo scan.
- **T3** exige tiempo **y** sensor: `T_EXT.DN` (1 s de extensión) y `S4_caja_b3` (la caja llegó). Si el sensor no confirma, el watchdog `WD_E3` lo detecta a los 5 s.
- **T2** es la convergencia. Dos `XIC` de paso (E2 y B3), dos temporizadores (`T_CAIDA.DN` y `T_DES.DN`), `MARCHA`; apaga E2 y B3 y activa E3. `T_DES.DN` es la corrección que asegura que la placa terminó antes del siguiente empuje; sin ella, con una rama B lenta, B3 y E2 podrían estar activos a la vez y T2 dispararía en el mismo scan en que B3 recién se activó, antes de borrar la caja.
- **T0** solo se usa en el primer ciclo, desde E0. En los ciclos siguientes el recorrido es T4 → TA.

### 10.3 `R20_Timers`: temporizadores de paso y watchdogs

```
// Temporizadores de paso: retentivos, congelados por STOP, se borran al terminar el paso
XIC E2 XIC MARCHA RTO T_CAIDA 1000 0
XIO E2 RES T_CAIDA
XIC E3 XIC MARCHA RTO T_EXT 1000 0
XIO E3 RES T_EXT
XIC E4 XIC MARCHA RTO T_RET 1000 0
XIO E4 RES T_RET
XIC B2 XIC MARCHA RTO T_ROBOT 5000 0
XIO B2 RES T_ROBOT

// Watchdogs
XIC A1 XIC MARCHA TON WD_A1 10000 0
XIC E1 XIC MARCHA TON WD_E1 60000 0
XIC B1 XIC MARCHA TON WD_B1 15000 0
XIC E3 XIC MARCHA TON WD_E3 5000 0
```

![Temporizadores y watchdogs](img/ladder_temporizadores.png)

**Por qué RTO en los pasos.** Un `TON` pierde su tiempo en cuanto su condición cae. Con `STOP` (`MARCHA` = 0), un `TON` volvería a cero y, tras `START`, el paso empezaría su tiempo desde el inicio. Con `RTO`, el tiempo acumulado se conserva mientras `MARCHA` = 0 y el paso continúa exactamente donde estaba. El `RES` se coloca en una rung aparte con `XIO <paso>`: el temporizador se borra solo cuando **el paso termina**, nunca por un paro.

**Por qué TON en los watchdogs.** Un watchdog mide "este paso lleva demasiado tiempo en marcha". Si la máquina se detiene, esa cuenta no tiene sentido y debe reiniciarse al reanudar; para eso el `TON` es lo apropiado, y por eso se habilita también con `MARCHA`. La consecuencia, descrita en la sección 6.5, es que al caer `MARCHA` por una falla el TON se borra; de ahí `FALLA_COD`.

### 10.4 `R30_Outputs`: salidas hacia NX

```
// Bandas y pistón
XIC MARCHA BST XIC E1 NXB XIC E2 XIO T_CAIDA.DN BND OTE M1_banda1
XIC MARCHA XIC A1 OTE M2_banda2
XIC MARCHA XIC B1 OTE M3_banda3
XIC MARCHA XIC E3 OTE PIST_extender

// Pulso de caja vacía (0,2 s) al entrar a E1
XIC E1 XIO T_EC.DN OTE EMITIR_caja_vacia
XIC E1 TON T_EC 200 0

// Placa de retiro (1 s) en B3
XIC B3 XIO T_DES.DN OTE CAJA_desaparece
XIC B3 TON T_DES 1000 0
```

![Rungs de salida](img/ladder_salidas.png)

- **`M1_banda1`**: corre en E1; en E2 corre solo mientras `T_CAIDA.DN` sea falso (el segundo que necesita el queso 20 para caer). Después se detiene y no se reanuda hasta el siguiente ciclo. Es la rung corregida en pruebas (sección 4.3).
- **`M2_banda2`, `M3_banda3`, `PIST_extender`**: cada una es `MARCHA` en serie con su paso. Con `MARCHA` = 0 todas caen, incluido el pistón (ver sección 15).
- **Pulso de caja vacía**: el `TON T_EC` empieza a contar al entrar a E1; mientras `T_EC.DN` sea falso, `EMITIR_caja_vacia` vale 1. Resultado: un único pulso de 0,2 s por entrada a E1.
- **Placa**: mismo patrón en B3 con `T_DES` (1 s). Ese mismo `T_DES.DN` es el que exige la convergencia T2.

Los pulsos a NX **no** están condicionados por `MARCHA`: así un pulso ya iniciado nunca se corta ni se repite por un `STOP`.

### 10.5 `R40_Cheese`: emisión de quesos y conteo

```
XIC M1_banda1 RTO T_EMIT 1300 0
XIC T_EMIT.DN OTL PUL_CRUDO RES T_EMIT
XIC PUL_CRUDO TON T_P1 200 0
XIC T_P1.DN OTU PUL_CRUDO
XIC PUL_CRUDO OTE EMITIR_crudo
XIC S2_final CTU CONT_S2 20 0
XIC E3 RES CONT_S2
XIC E4 CTU CAJAS_LLENAS 9999 0
```

Línea por línea:

1. `T_EMIT` (RTO, 1,3 s) corre mientras la banda 1 está en marcha. Es retentivo: si la banda se detiene entre cajas, **el ritmo de 1,3 s no se pierde**.
2. Al cumplirse, activa `PUL_CRUDO` y **reinicia `T_EMIT` en la misma rung**. Reiniciar al *inicio* del pulso hace que el periodo sea exactamente 1,3 s. Si se reiniciara al final del pulso de 0,2 s, cada periodo sería 1,3 + 0,2 = 1,5 s y se perdería producción.
3. `T_P1` (TON, 0,2 s) mide la duración del pulso.
4. Al terminar, `T_P1.DN` apaga `PUL_CRUDO`.
5. `EMITIR_crudo` sigue a `PUL_CRUDO`: el pulso de 0,2 s hacia NX.
6. `CONT_S2` cuenta cada queso que llega a S2 (preset 20). Es un `CTU`, que cuenta en el flanco de subida de su rung.
7. El contador se **reinicia durante E3** (`XIC E3 RES CONT_S2`), con la caja ya llena camino a la banda 3. Así E1 empieza siempre en 0.
8. `CAJAS_LLENAS` cuenta una vez por entrada a E4, porque el `CTU` cuenta en el flanco de `E4`.

### 10.6 `R50_Sealing`: GRAFCET del sellado

```
XIC SE2 XIC T_ESAL.DN OTU SE2 OTL SE0
XIC SE1 XIC T_SELLO.DN OTU SE1 OTL SE2
XIC SE0 XIC MARCHA XIC S1_queso ONS ONS_S1 OTU SE0 OTL SE1
XIC SE1 TON T_SELLO 500 0
XIC SE2 XIO T_ESAL.DN OTE EMITIR_empacado
XIC SE2 TON T_ESAL 200 0
```

- Las tres primeras rungs son las transiciones, escritas del último paso al primero (SE2, SE1, SE0), igual que en la secuencia principal.
- La transición de SE0 usa `ONS` (one-shot) sobre `S1_queso`: solo el **flanco de subida** del sensor inicia el sellado, así un queso detenido frente al sensor no se cuenta dos veces. `ONS_S1` es la memoria del flanco.
- `T_SELLO` mide los 0,5 s de sellado. En SE1 el PLC no emite nada: el eliminador físico de NX retira el queso crudo.
- En SE2, `T_ESAL` + `EMITIR_empacado` repiten el patrón de pulso de 0,2 s: nace el queso empacado a la salida de la máquina.

### 10.7 `R60_Status`: estado para el SCADA

```
XIC E0 MOV 0 ESTADO
XIC A1 MOV 1 ESTADO
XIC E1 MOV 2 ESTADO
XIC E2 MOV 3 ESTADO
XIC E3 MOV 4 ESTADO
XIC E4 MOV 5 ESTADO

XIO B1 XIO B2 XIO B3 MOV 0 ESTADO_B
XIC B1 MOV 1 ESTADO_B
XIC B2 MOV 2 ESTADO_B
XIC B3 MOV 3 ESTADO_B
```

Convierte los bits de paso en números fáciles de leer para el SCADA (tabla en la sección 13). Corre al final para reflejar los pasos del scan actual. `ESTADO_B` vale 0 cuando la rama B no tiene ningún paso activo. Incluye A1, que el dashboard necesita para no seguir mostrando el número anterior durante ese paso.

### 10.8 `FALLA_COD`: qué venció

El código del watchdog que venció se guarda en `FALLA_COD` (1 = A1, 2 = E1, 3 = B1, 4 = E3) en el instante del vencimiento, porque el bit `.DN` desaparece cuando `MARCHA` cae (sección 6.5). Las rungs exactas de este mecanismo están en el proyecto de Studio 5000 que acompaña este documento.

---

## 11. Recorrido de un ciclo, scan a scan

### 11.1 Arranque y primer ciclo

1. **Descarga y Run.** En el primer scan, `S:FS` hace verdadero `Init_Cmd`. `R04` apaga todos los pasos y activa E0 y SE0. `MARCHA` no puede enclavarse en ese scan (`XIO Init_Cmd`).
2. **Preparación en NX.** Se coloca una caja vacía en S3 y se deja vacía la banda 3. La primera transición necesita la caja en S3.
3. **START.** `MARCHA` se enclava. Como E0 está activo, hay caja en S3 y `MARCHA` está activa, T0 apaga E0 y activa **E1 y B3 a la vez**. B3 significa "la banda 3 está libre", así la primera convergencia puede cruzarse.
4. **E1.** M1 arranca la banda 1. `T_EMIT` cuenta 1,3 s y dispara un pulso en `EMITIR_crudo`, que crea un queso en NX; se repite cada 1,3 s. Al entrar a E1 un pulso de 0,2 s en `EMITIR_caja_vacia` crea la siguiente caja vacía al inicio de la banda 2. Cada queso que llega al final de la banda 1 lo cuenta S2.
5. **En paralelo (sellado).** Los quesos que cruzan S1 recorren SE0, SE1 y SE2, lo que hace aparecer el queso empacado a la salida del empacador.
6. **Cuenta 20.** `CONT_S2.DN` pasa la secuencia a E2. La banda 1 sigue 1 s (`T_CAIDA`) para que el queso 20 caiga en la caja; luego M1 se detiene.
7. **Convergencia.** E2 y B3 están activos, `T_CAIDA` y `T_DES` cumplidos: T2 apaga E2 y B3 y activa E3.
8. **E3.** El pistón se extiende. Tras 1 s y con S4 = 1 (la caja llegó a la banda 3) pasa a E4. El contador permanece en 0 durante E3.
9. **E4.** El pistón se retrae y `CAJAS_LLENAS` aumenta en uno. Tras 1 s dispara la divergencia.

### 11.2 Ciclos siguientes

1. **Divergencia.** T4 apaga E4 y activa A1 y B1 **en el mismo scan**.
2. **Rama A.** A1 enciende la banda 2, que lleva la caja vacía a S3; cuando S3 se activa, A1 pasa a E1 y el llenado recomienza.
3. **Rama B.** B1 enciende la banda 3 y lleva la caja llena a S5. En S5, B2 detiene la banda 5 s (el robot toma la caja); luego B3 activa la placa 1 s y borra la caja. La rama B queda esperando en B3.
4. **Convergencia.** La rama A necesita unos 28 s y la rama B unos 10 s: B3 espera mucho antes de que E2 termine.

### 11.3 Estado de los bits en un instante típico

Ejemplo a los ≈ 15 s de un ciclo normal (rama B ya terminada, rama A contando quesos):

| Bit / tag | Valor | Por qué |
|---|---|---|
| `MARCHA` | 1 | Máquina en marcha |
| `E1` | 1 | Llenando la caja |
| `B3` | 1 | Rama B terminó y espera la convergencia |
| `A1`, `B1`, `B2`, `E2`, `E3`, `E4` | 0 | Pasos no activos |
| `M1_banda1` | 1 | E1 activo |
| `M2_banda2`, `M3_banda3`, `PIST_extender` | 0 | Sus pasos no están activos |
| `CAJA_desaparece` | 0 | `T_DES.DN` ya terminó (la caja fue borrada) |
| `ESTADO` / `ESTADO_B` | 2 / 3 | E1 en la rama A, B3 en la rama B |
| `T_DES.DN` | 1 | Listo para la convergencia |

---

## 12. Situaciones especiales

**STOP.** `MARCHA` cae. Las bandas y el pistón se apagan y toda transición principal queda bloqueada. Los temporizadores de paso (RTO) conservan su tiempo, así que `START` continúa exactamente donde estaba. Los pulsos a NX que ya habían empezado terminan con normalidad.

**FALLA.** Si un paso espera demasiado (A1: 10 s, E1: 60 s, B1: 15 s, E3: 5 s), `FALLA` se enclava y baja `MARCHA`. `START` se ignora hasta que se haga `RESET`. Los pasos quedan congelados, de modo que `ESTADO` y `ESTADO_B` muestran dónde se detuvo cada rama, y `FALLA_COD` indica cuál watchdog venció.

**RESET.** `Init_Cmd` borra todos los bits de paso, los pulsos, los temporizadores y los contadores, y vuelve a E0 y SE0. `MARCHA` queda apagada, así que la máquina permanece en reposo hasta `START`. El operador debe retirar cualquier caja que haya quedado en la banda 3 y colocar una caja en S3. `CAJAS_LLENAS` también se reinicia.

**Rama B lenta.** Si el robot o la caja se atrasan, B3 no se alcanza, la convergencia no se cruza y el pistón no empuja. Cuando B3 finalmente llega, T2 todavía espera el segundo de la placa, de modo que la caja vieja siempre se borra antes del siguiente empuje. La banda 1 se detiene 1 s después de entrar a E2, así que no se emite más queso hacia una caja llena mientras la máquina espera.

**Sensor que nunca cambia.** Sin watchdogs la máquina esperaría para siempre. Con ellos, A1, E1, B1 y E3 llevan la máquina a FALLA y la dejan congelada, con el punto exacto de la falla visible en el SCADA.

---

## 13. Interfaz con el SCADA

### 13.1 Códigos de estado

| `ESTADO` (secuencia principal) | Paso |
|---|---|
| 0 | E0 |
| 1 | A1 |
| 2 | E1 |
| 3 | E2 |
| 4 | E3 |
| 5 | E4 |

| `ESTADO_B` (rama B) | Paso |
|---|---|
| 0 | Ninguno |
| 1 | B1 |
| 2 | B2 |
| 3 | B3 |

### 13.2 Qué debe hacer el SCADA

- Escribir `START`, `STOP` y `RESET` y **devolverlos a 0** (se leen como niveles).
- Mostrar `MARCHA`, `FALLA`, `ESTADO`, `ESTADO_B`, `CONT_S2.ACC` y `CAJAS_LLENAS.ACC`.
- Traducir `FALLA_COD` a una descripción (tabla de la sección 6.4) y guardar el historial de fallas.

---

## 14. Pruebas

### 14.1 Prueba manual sin NX

Se puede probar toda la secuencia desde Monitor Tags, escribiendo 1 o 0 en las entradas, y observando los bits de paso:

1. Descargar, pasar a Run y confirmar que E0 y SE0 están activos y `MARCHA` apagada.
2. Poner `S3_caja_pos = 1` y pulsar `START`. Esperado: E1 y B3 activos y `M1_banda1` encendida.
3. Cambiar `S2_final` 20 veces. Esperado: E2 y, 1 s después, E3 (B3 y el temporizador de la placa deben estar cumplidos). Si la rama B está retenida, `M1_banda1` debe detenerse 1 s después de empezar E2 y la máquina debe esperar en E2.
4. Poner `S4_caja_b3 = 1`. Esperado: E4 y, 1 s después, A1 y B1 a la vez.
5. Poner `S3_caja_pos = 0` primero (el pistón movió la caja) y luego 1 de nuevo para simular la siguiente caja. Esperado: E1.
6. Pulsar `STOP` a mitad de E2: el temporizador debe congelarse y `START` debe continuar desde el mismo tiempo.
7. Pulsar `RESET` durante un ciclo: todos los pasos se borran, E0 y SE0 quedan activos y `MARCHA` apagada.
8. Dejar E3 sin `S4_caja_b3` durante 5 s: `FALLA` se enclava y solo `RESET` la borra.

### 14.2 Resultados

Las pruebas se hicieron en Studio 5000 con los sensores simulados a mano, antes de conectar NX y el SCADA. Cubrieron la inicialización, `START` y el arranque del primer ciclo, el ritmo de emisión de quesos, el conteo hasta 20, el pistón y la divergencia, las ramas en paralelo, un segundo ciclo completo y la convergencia con la rama B retenida. Después se verificó el conjunto: `STOP`, `START` y `RESET` durante el ciclo, el GRAFCET del sellado, cada watchdog y la conexión con NX y el SCADA.

### 14.3 Hallazgos durante las pruebas

| Hallazgo | Corrección |
|---|---|
| La banda 1 seguía llenando una caja ya llena mientras se esperaba en la convergencia. | M1 en E2 corre solo hasta que `T_CAIDA` termina (sección 4.3). |
| Una falla borraba su propia evidencia al reiniciarse los temporizadores. | Se agregó `FALLA_COD` (sección 6.5). |

### 14.4 Correcciones respecto a la primera versión de la rutina

La rutina de partida era una buena base: modelaba la máquina real y definía el contrato de señales. La revisión la mejoró en estos puntos:

| # | Problema | Corrección |
|---|---|---|
| 1 | La rung de primer scan solo activaba E0 y SE0 y no borraba los demás pasos; los bits de paso son retentivos. | Un solo `Init_Cmd` (primer scan o RESET) borra todo y luego activa E0 y SE0. |
| 2 | El periodo del queso era de ~1,5 s, no 1,3 s: `T_EMIT` se reiniciaba al terminar el pulso. | `T_EMIT` se reinicia al **inicio** del pulso (periodo exacto de 1,3 s). |
| 3 | RESET podía reiniciar la máquina de inmediato. | La rung de MARCHA incluye `XIO Init_Cmd` y la inicialización corre antes que las transiciones. |
| 4 | STOP no era un congelamiento real: los temporizadores de paso eran TON y reiniciaban. | Son RTO: conservan el tiempo y se borran solo al terminar el paso. |
| 5 | No había manejo de fallas: con un sensor que no cambia, la máquina esperaba para siempre. | Cuatro watchdogs y un bit `FALLA` enclavado, visible en el SCADA. |
| 6 | Las rungs de `ESTADO` omitían el paso A1. | A1 está incluido y numerado. |
| 7 | La convergencia T2 no comprobaba que la placa hubiera terminado. | T2 exige también `T_DES.DN`. |
| 8 | Las transiciones del sellado estaban de primero a último. | Reordenadas de último a primero (SE2, SE1, SE0). |
| 9 | La banda 1 seguía llenando una caja llena mientras se esperaba en la convergencia (hallado en pruebas). | M1 en E2 se detiene cuando `T_CAIDA.DN` se activa. |

---

## 15. Decisiones y notas de diseño

- **Pistón por tiempo más sensor.** El pistón se controla por tiempo (1 s de ida y 1 s de vuelta) más el sensor S4. Si el modelo de NX expone finales de carrera, se pueden usar como transiciones de E3 y E4 en lugar de los temporizadores.
- **STOP retrae el pistón.** Como `PIST_extender` está en serie con `MARCHA`, un `STOP` retrae el pistón aunque la caja esté a medio empujar. Es una decisión de diseño a tener presente al operar.
- **Queso 21.** Si el queso 21 pasa por S2 durante E2, el contador lo borra en E3 y la siguiente caja empieza con 19 contados. En ese caso conviene bajar `T_CAIDA` a 0,8 s.
- **Niveles, no pulsos.** `START`, `STOP` y `RESET` se leen como niveles: el SCADA debe devolverlos a 0.
- **Vuelta de T4 a TA.** T4 se evalúa antes que TA dentro del scan; el ciclo se apoya en que S3 ya es falso tras el empuje del pistón (la caja salió de la posición de llenado). Es la secuencia normal.
- **STOP no es parada de emergencia.** Es un paro operativo y no sustituye una parada de seguridad.
- **Un bit por paso.** Es una traducción literal del GRAFCET a Ladder. Alternativas como SFC de Studio 5000 son válidas; el Ladder con bit por paso se eligió por ser simple, auditable y portable a cualquier PLC.

---

## 16. Cómo adaptar el programa

La lógica se puede ajustar al gemelo sin cambiar el modelo de NX. Esta tabla resume los casos:

| Si el modelo de NX… | Cambio en el Ladder |
|---|---|
| tiene finales de carrera del pistón | Usarlos como transiciones de E3 y E4 en lugar de los temporizadores de 1 s. |
| tiene dos señales de pistón (extender y retraer) | Manejar una segunda salida desde E4 y dejar `PIST_extender` para E3. |
| crea los quesos por sí mismo | Quitar `EMITIR_crudo` y sus temporizadores (sección 10.5). |
| no tiene sensor de sellado | Quitar el GRAFCET del sellado (sección 10.6). |
| usa nombres de señal distintos | Renombrar solo los tags; la lógica no cambia. |
| no tiene la caja en S3 al inicio | Añadir un pulso de `EMITIR_caja_vacia` antes del primer ciclo. |

### 16.1 Comportamiento que NX debe tener

- Cada pulso `EMITIR_*` dura 0,2 s y NX crea **un objeto por pulso**, en el flanco de subida.
- `CAJA_desaparece` se mantiene 1 s y la placa debe borrar la caja llena de la banda 3 en ese tiempo.
- El eliminador del sellado retira el queso crudo físicamente; el PLC no envía una señal para borrarlo.
- La banda 3 corre a 250 mm/s y el pistón empuja la caja los 370 mm completos para que S4 se active.
- Al inicio hay una caja vacía en S3 y la banda 3 está vacía (si hay una caja llena, se retira).
- `PIST_extender` = 1 extiende y 0 retrae, con unos 1 s de recorrido en cada sentido.

### 16.2 De la primera versión a la actual

La primera propuesta usaba un GRAFCET simplificado, con dos bandas, finales de carrera del pistón y un temporizador en lugar de la banda de cajas vacías. La versión actual sigue el dibujo de la máquina: tres bandas, el pistón controlado por tiempo más S4, y las señales de creación y borrado que necesita un gemelo digital. Los nombres de señal cambiaron de forma coherente (`S_Count` → `S2_final`, `S_Box2Arrived` → `S4_caja_b3`, `S_Box2End` → `S5_caja_fin`, `Conv_Vert` → `M1_banda1`, `Conv_Box` → `M3_banda3`).

---

## 17. Cómo importar el código en Studio 5000

1. Crear el controlador y, en `MainProgram`, siete rutinas con los nombres de la sección 9 (`R00_Init`, `R10_Transitions`, `R20_Timers`, `R30_Outputs`, `R40_Cheese`, `R50_Sealing`, `R60_Status`).
2. Crear los tags de la sección 3 con alcance de **controlador**, con los tipos y presets indicados.
3. En cada rutina, pegar **una línea por rung, sin comentarios**, en la barra de entrada de rungs con el editor en modo texto ASCII, y pulsar Enter. Mantener el orden mostrado.
4. En `MainRoutine`, crear las siete rungs `JSR` en el orden de la sección 9.
5. Descargar, pasar a Run y seguir la prueba manual de la sección 14.1.

El proyecto de Studio 5000 del repositorio ya trae todo esto montado.

---

## 18. Glosario de instrucciones

| Instrucción | Significado |
|---|---|
| `XIC` | Examinar si cerrado: verdadero cuando el bit vale 1 (contacto normalmente abierto). |
| `XIO` | Examinar si abierto: verdadero cuando el bit vale 0 (contacto normalmente cerrado). |
| `OTE` | Energizar salida: el bit sigue a la rung (1 si verdadera, 0 si falsa). |
| `OTL` / `OTU` | Enclavar / desenclavar salida: el bit conserva su valor hasta que se cambie. |
| `TON` | Temporizador con retardo a la conexión: se borra cuando su condición cae. |
| `RTO` | Temporizador retentivo: conserva el tiempo acumulado; solo `RES` lo borra. |
| `RES` | Reinicia un temporizador o contador. |
| `CTU` | Contador ascendente: cuenta cada flanco de subida de su rung. |
| `ONS` | Un disparo: verdadero un solo scan en el flanco de subida. |
| `MOV` | Copia un valor a un tag. |
| `JSR` | Salto a subrutina. |
| `BST` / `NXB` / `BND` | Inicio de rama / siguiente rama / fin de rama (contactos en paralelo, en texto ASCII). |
| `S:FS` | Bit de sistema "primer scan": verdadero en el primer scan tras pasar a Run. |
| `.DN` | Bit "hecho" de un temporizador o contador. |
| `.ACC` | Valor acumulado de un temporizador o contador. |
| GRAFCET | Diagrama funcional de pasos y transiciones (norma IEC 60848). |
| Convergencia/divergencia AND | Sincronización/arranque de ramas paralelas: se cruza solo con todas las ramas listas. |
