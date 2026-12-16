# Informe de Paralelización

## Integrantes

| Nombre completo | Código |
|---|---|
| Jhon Kennedy Isaza Velez | 2559887 |
| Emerson Erney Cuarán Lagos | 2559806 |
| Juan Pablo Pillimue Hurtado | 2477332 |
| Jhon Alex Rodríguez Benítez | 2669388 |

---

## 1. Qué se paralelizó

Toda la paralelización se implementó exclusivamente mediante `parallel` del paquete `common` (respaldado por `ForkJoinPool`), diferenciando paralelismo de datos y paralelismo de tareas:

- **Paralelismo de datos (`huellasPar`):** cada documento del corpus produce su huella de forma independiente. Se divide recursivamente el vector de documentos por mitades con un umbral interno (`corte = math.max(1, c.length / 8)`), calculando ambas mitades en paralelo con `parallel` y concatenando los resultados al regreso (`hIzq ++ hDer`), preservando el orden original del corpus.
- **Paralelismo de tareas — dividir y vencer (`similitudesPar`):** sobre el vector de parejas `ps`, si `ps.length <= math.max(1, corte)` se resuelve secuencialmente con `similitudes(hs, ps)`; en caso contrario, se divide en dos mitades que se calculan en paralelo con `parallel` y se concatenan en orden (`mIzq ++ mDer`).
- **Paralelismo de tareas — construcción y fusión del índice (`indiceInvertidoPar` y `fusionar`):** se parte el vector de huellas en mitades hasta un umbral interno (`corte = math.max(16, hs.length / 8)`), se construyen en paralelo los sub-índices, se corrige el desplazamiento de los índices de la mitad derecha (`docs.map(_ + mitad)`) y se combinan los mapas con `fusionar`, que une los conjuntos cuando un fragmento aparece en ambos sub-índices.
- **Etapas que se mantuvieron secuenciales y por qué:**
   - `parejas(n)`: generar las tuplas `(i, j)` toma apenas $1{,}52\text{ ms}$ en $n = 400$ ($0{,}03\%$ del tiempo total); repartirlo en tareas añadiría sobrecarga sin beneficio apreciable.
   - `parejasCandidatas(idx)`: acumula y deduplica parejas en un `Set[Pareja]` recorriendo los valores del índice; paralelizarlo obligaría a construir y fusionar múltiples conjuntos intermedios costosos en memoria.
   - `ranking(ss, umbral, p)`: filtra, ordena deterministamente por `(-sim, i, j)` y trunca a `p`; en $n = 400$ consume solo $1{,}26\text{ ms}$ en la solución directa y $0{,}17\text{ ms}$ en la solución con índice.

---

## 2. Condiciones de la medición

| Parámetro | Valor |
|---|---|
| Palabras por documento, `t` | `500` *(y ensayos adicionales con `300` y `1000`)* |
| Vocabulario, `v` | `40` *(calibrado en el rango `20` a `400`)* |
| Tamaño de fragmento, `k` | `4` *(calibrado con `3` y `4`)* |
| Umbral `umbral` y tope `p` | `0.05` y `20` |
| Corte óptimo elegido | `32` |
| Núcleos lógicos de la máquina | `12` |
| Versión de la JVM | `OpenJDK 64-Bit Server VM 17.0.21.0.2` |
| Metodología de medición | `org.scalameter` con calentamiento previo `Warmer.Default` y **mediana** de `5` corridas independientes por punto. |

No se usa una sola corrida porque la primera ejecución paga la carga de clases y la compilación JIT de la JVM; `Warmer.Default` estabiliza la compilación y la mediana descarta picos aislados del recolector de basura (GC).

La aceleración porcentual y el factor de aceleración (*speedup*) se calculan como:

$$\text{Aceleración (\%)} = \frac{T_{\text{seq}} - T_{\text{par}}}{T_{\text{seq}}} \times 100, \qquad S = \frac{T_{\text{seq}}}{T_{\text{par}}}.$$

---

## 3. Calibración experimental: supervivencia según $(v, k)$ y curva de `corte`

### 3.1 Fracción de supervivencia de parejas candidatas ($n = 200$, $t = 500$)

| Vocabulario `v` | Fragmento `k` | Parejas totales | Candidatas | Supervivencia (%) |
|---|---|---|---|---|
| 20 | 3 | 19900 | 19900 | 100.00% |
| 40 | 3 | 19900 | 19462 | 97.80% |
| 40 | 4 | 19900 | 1762 | 8.85% |
| 60 | 4 | 19900 | 379 | 1.90% |
| 100 | 4 | 19900 | 55 | 0.28% |
| 400 | 4 | 19900 | 0 | 0.00% |

### 3.2 Curva de desempeño por valor de `corte` (factor $\times 4$; $n = 200$, $t = 500$, $v = 40$, $k = 4$)

| Valor de `corte` | `detectarDirectoPar` (ms) | `detectarConIndicePar` (ms) |
|---|---|---|
| 8 | 260.07 | 390.63 |
| **32** | **250.70** | **388.09** |
| 128 | 253.06 | 391.79 |
| 512 | 264.27 | 403.15 |
| 2048 | 294.26 | 481.41 |

---

## 4. Tablas de desempeño

### Tabla 1: la solución directa contra su versión paralela (`t = 500`, `v = 40`, `k = 4`, `corte = 32`)

| Docs `n` | Secuencial (ms) | Paralela (ms) | Aceleración (%) |
|---|---|---|---|
| 50 | 97.72 | 18.50 | 81.1 |
| 100 | 360.18 | 68.49 | 81.0 |
| 200 | 1467.79 | 242.89 | 83.5 |
| 400 | 5927.45 | 1019.93 | 82.8 |

### Tabla 2: los dos algoritmos secuenciales, y cuántas parejas sobreviven (`t = 500`, `v = 40`, `k = 4`)

| Docs `n` | Parejas totales | Candidatas | Directo (ms) | Con índice (ms) |
|---|---|---|---|---|
| 50 | 1225 | 107 | 97.72 | 57.47 |
| 100 | 4950 | 451 | 360.18 | 134.74 |
| 200 | 19900 | 1729 | 1467.79 | 321.58 |
| 400 | 79800 | 7187 | 5927.45 | 961.31 |

### Tabla 3: la solución con índice, secuencial contra paralela (`t = 500`, `v = 40`, `k = 4`, `corte = 32`)

| Docs `n` | Con índice (ms) | Con índice paralela (ms) | Aceleración (%) |
|---|---|---|---|
| 50 | 57.47 | 77.20 | -34.3 |
| 100 | 134.74 | 188.87 | -40.2 |
| 200 | 321.58 | 385.15 | -19.8 |
| 400 | 961.31 | 847.25 | 11.9 |

### Tabla 4: desglose medido por etapa en $n = 400$ (`t = 500`, `v = 40`, `k = 4`, `corte = 32`)

| Etapa | Secuencial (ms) | Paralela (ms) | Aceleración (%) | ¿Paralelizada? |
|---|---|---|---|---|
| `huellas` / `huellasPar` | 92.33 | 21.48 | 76.7 | Sí (datos) |
| `parejas` | 1.52 | — | — | No |
| `similitudes` (todas) / `similitudesPar` | 5199.04 | 779.78 | 85.0 | Sí (tareas) |
| `indiceInvertido` / `indiceInvertidoPar` | 253.36 | 624.03 | -146.3 | Sí (tareas) |
| `parejasCandidatas` | 39.01 | — | — | No |
| `similitudes` (candidatas) / `similitudesPar` | 482.19 | 82.86 | 82.8 | Sí (tareas) |
| `ranking` (directo / índice) | 1.26 / 0.17 | — | — | No |

### Tabla 5: sensibilidad al tamaño de entrada $(n, t)$ en la solución directa (`v = 40`, `k = 4`, `corte = 32`)

| `n` | `t` | Directo seq (ms) | Directo par (ms) | Aceleración (%) |
|---|---|---|---|---|
| 10 | 300 | 2.90 | 2.42 | 16.6 |
| 20 | 300 | 9.94 | 3.02 | 69.7 |
| 50 | 300 | 46.73 | 10.27 | 78.0 |
| 100 | 500 | 354.43 | 60.22 | 83.0 |
| 200 | 1000 | 3768.49 | 634.84 | 83.2 |

---

## 5. Análisis de resultados

### 1. En qué tamaños $(n, t)$ gana el paralelismo y dónde pesa la sobrecarga
En la **Tabla 5**, para entradas muy pequeñas como $(n = 10, t = 300)$ ($45$ parejas), el tiempo secuencial es de apenas $2{,}90\text{ ms}$ y el paralelismo solo ahorra $0{,}48\text{ ms}$ ($16{,}6\%$), porque la planificación en el `ForkJoinPool` y la concatenación de vectores compiten con el cálculo útil. A partir de $(n = 20, t = 300)$ la aceleración salta a $69{,}7\%$, y para $n \ge 50$ con $t \ge 500$ (**Tabla 1**) se estabiliza entre **$81{,}0\%$ y $83{,}5\%$** ($5{,}26\text{x}$ a $6{,}04\text{x}$), donde el costo cuadrático $O(n^2)$ de evaluar Jaccard amortiza por completo la creación de tareas. En contraste, en la solución con índice (**Tabla 3**), la sobrecarga paralela supera al trabajo repartido para todo $n \le 200$ (aceleración negativa de $-34{,}3\%$ a $-19{,}8\%$) y solo empieza a ofrecer una ligera ganancia en $n = 400$ ($+11{,}9\%$).

### 2. Qué valor de `corte` funciona mejor en esta máquina y por qué
En la curva de la **Sección 3.2**, el mínimo en ambas versiones paralelas se obtiene en **`corte = 32`** ($250{,}70\text{ ms}$ en `detectarDirectoPar` y $388{,}09\text{ ms}$ en `detectarConIndicePar`), muy cerca de `128` ($253{,}06\text{ ms}$):
- Con `corte = 8` se crean demasiadas hojas pequeñas ($\approx 2500$ tareas para $19900$ parejas), elevando la sobrecarga de *fork/join* y concatenación (`++`) hasta $260{,}07\text{ ms}$.
- Con `corte = 512` y especialmente `2048`, el árbol genera muy pocas tareas (en `2048` solo $\sim 16$ hojas para $12$ hilos), produciendo desbalanceo de carga y núcleos ociosos ($294{,}26\text{ ms}$ en directo y $481{,}41\text{ ms}$ con índice).
- `corte = 32` logra el equilibrio entre granularidad suficiente para mantener los $12$ hilos ocupados y un costo de cómputo por hoja mucho mayor que el costo de bifurcación.

### 3. Efecto del vocabulario `v` y del tamaño de fragmento `k` sobre las candidatas
La **Sección 3.1** confirma empíricamente la ley de escala $O(t^2 / v^k)$:
- Con $v = 20, k = 3$ ($v^k = 8000$) sobrevive el **$100{,}00\%$** ($19900 / 19900$); con $v = 40, k = 3$ ($v^k = 64000$) sigue sobreviviendo el **$97{,}80\%$**. En ambos casos el índice no logra podar el espacio de búsqueda.
- Al subir a $k = 4$ con $v = 40$ ($v^k = 2{,}56 \times 10^6$), la supervivencia cae abruptamente a **$8{,}85\%$** ($1762 / 19900$), eliminando más del $91\%$ de las parejas sin calcular Jaccard.
- Al seguir subiendo $v$ ($60, 100, 400$), la supervivencia se desploma a $1{,}90\%$, $0{,}28\%$ y **$0{,}00\%$** (ninguna pareja comparte un fragmento de 4 palabras). Por ello $(t = 500, v = 40, k = 4)$ se ubica exactamente en el régimen útil ($5\%$–$80\%$).

### 4. Qué rinde más: el índice invertido o el paralelismo
Comparando las **Tablas 1 y 2** sobre la solución directa secuencial:
- Para $n = 50$ y $n = 100$, el paralelismo sobre la fuerza bruta ($18{,}50\text{ ms}$ y $68{,}49\text{ ms}$) supera al índice secuencial ($57{,}47\text{ ms}$ y $134{,}74\text{ ms}$) porque el costo fijo de construir el índice aún pesa frente a pocas parejas.
- Para $n = 200$, ambos ya quedan cerca ($242{,}89\text{ ms}$ paralelo directo vs. $321{,}58\text{ ms}$ índice secuencial).
- **En $n = 400$, el índice invertido secuencial ($961{,}31\text{ ms}$, $6{,}17\text{x}$, $-83{,}8\%$) supera al paralelismo directo sobre 12 núcleos ($1019{,}93\text{ ms}$, $5{,}81\text{x}$, $-82{,}8\%$).** A medida que $n$ crece, mejorar el algoritmo (podar $\sim 91\%$ de las $O(n^2)$ comparaciones) escala mejor que agregar núcleos sobre fuerza bruta, cuyo techo está fijo por el hardware.

### 5. ¿Se acumulan las dos ganancias? Explicación de la sorpresa en la Tabla 3
**No se acumulan de forma multiplicativa.** Mientras paralelizar `detectarDirecto` produce $5{,}81\text{x}$ ($82{,}8\%$) en $n = 400$, paralelizar `detectarConIndice` empeora el tiempo en $n = 50$ ($-34{,}3\%$), $n = 100$ ($-40{,}2\%$) y $n = 200$ ($-19{,}8\%$), y apenas gana un **$11{,}9\%$** ($1{,}13\text{x}$) en $n = 400$ ($961{,}31\text{ ms} \to 847{,}25\text{ ms}$).

La **Tabla 4** muestra exactamente a dónde se fue el tiempo en $n = 400$:
1. Cuando el índice descarta $90{,}99\%$ de las parejas ($79800 \to 7187$), la etapa `similitudes` se reduce de $5199{,}04\text{ ms}$ a $482{,}19\text{ ms}$. Paralelizarla sigue funcionando muy bien (`similitudesPar`: $482{,}19\text{ ms} \to 82{,}86\text{ ms}$, **$82{,}8\%$**), y `huellasPar` también acelera bien ($92{,}33\text{ ms} \to 21{,}48\text{ ms}$, **$76{,}7\%$**).
2. Sin embargo, **`indiceInvertidoPar` es $2{,}46\text{x}$ más lenta que `indiceInvertido` secuencial ($253{,}36\text{ ms} \to 624{,}03\text{ ms}$, $-146{,}3\%$)** y termina consumiendo el **$81{,}3\%$ del tiempo total de las etapas paralelas** ($624{,}03 / 767{,}55\text{ ms}$).
3. **Causa estructural:** con $v = 40, k = 4$ ($v^k = 2{,}56 \times 10^6$), casi todos los fragmentos de cada mitad son distintos; los sub-índices parciales son mapas inmutables muy grandes con claves casi disjuntas. Al regresar de `parallel`, cada nivel del árbol recorre completo el mapa derecho con `.map` para desplazar los índices (`+ mitad`) creando un `Map` nuevo, y luego ejecuta `fusionar` insertando clave por clave de forma **estrictamente secuencial en el nodo raíz** (`menor.foldLeft(mayor)`). Ese trabajo secuencial de reconstrucción de `HashMap` inmutables más la presión sobre el recolector de basura cuesta más ($+370{,}67\text{ ms}$) que construir un único índice secuencialmente, devorando casi toda la ganancia que aportaron `huellasPar` y `similitudesPar`. A esto se suma `parejasCandidatas` ($39{,}01\text{ ms}$), que tampoco se reparte.

### 6. Techo de aceleración según la Ley de Amdahl (con fracción secuencial medida)
Según la Ley de Amdahl, dada una fracción secuencial medida $s \in [0, 1]$ y $P = 12$ núcleos lógicos:

$$S_{\max}(P) = \frac{1}{s + \dfrac{1 - s}{P}}, \qquad S_{\max}(\infty) = \frac{1}{s}.$$

Las fracciones secuenciales se obtuvieron directamente de las mediciones por etapa de la **Tabla 4** en $n = 400$:

- **Solución directa (`detectarDirecto`):**
   - Suma de etapas secuenciales: $T_{\text{tot}} = 92{,}33 + 1{,}52 + 5199{,}04 + 1{,}26 = 5294{,}15\text{ ms}$.
   - Fracción no paralelizada (`parejas` + `ranking`):
     $$s_{\text{dir}} = \frac{1{,}52 + 1{,}26}{5294{,}15} = 0{,}000525 \approx 0{,}05\%.$$
   - Techo teórico con $P = 12$: $S_{\max}(12) = \mathbf{11{,}93\text{x}}$ ($91{,}6\%$ de reducción; techo con $\infty$ núcleos: $1904\text{x}$).
   - **Contraste con lo medido:** en la Tabla 1 se obtuvo **$5{,}81\text{x}$** ($82{,}8\%$). La diferencia frente a $11{,}93\text{x}$ se explica porque los $12$ núcleos lógicos provienen de $6$ núcleos físicos con *hyper-threading* (SMT), además del *overhead* de `ForkJoinPool`, el tráfico de caché sobre los `Set[Fragmento]` y las pausas de GC.

- **Solución con índice (`detectarConIndice`):**
   - Suma de etapas secuenciales: $T_{\text{tot}} = 92{,}33 + 253{,}36 + 39{,}01 + 482{,}19 + 0{,}17 = 867{,}06\text{ ms}$.
   - **Cota optimista (solo etapas no paralelizadas: `parejasCandidatas` + `ranking`):**
     $$s_{\text{estricto}} = \frac{39{,}01 + 0{,}17}{867{,}06} = 0{,}0452 \approx 4{,}52\% \implies S_{\max}(12) = \mathbf{8{,}02\text{x}} \;(87{,}5\%), \quad S_{\max}(\infty) = 22{,}13\text{x}.$$
   - **Cota realista (incorporando `indiceInvertido`, cuya fusión en la raíz es secuencial y no escala en la práctica):**
     $$s_{\text{efectivo}} = \frac{253{,}36 + 39{,}01 + 0{,}17}{867{,}06} = 0{,}3374 \approx 33{,}74\% \implies S_{\max}(12) = \mathbf{2{,}55\text{x}} \;(60{,}7\%), \quad S_{\max}(\infty) = 2{,}96\text{x}.$$
   - **Contraste con lo medido:** en la Tabla 3 se midió apenas **$1{,}13\text{x}$** ($+11{,}9\%$) en $n = 400$, por debajo incluso de la cota realista ($2{,}55\text{x}$) porque `indiceInvertidoPar` no solo dejó de escalar, sino que introdujo una penalización neta de $+370{,}67\text{ ms}$ por las copias y fusiones secuenciales de mapas inmutables. En consecuencia, con la arquitectura actual la opción más rápida para $n = 400$ sería combinar **`huellasPar` + `indiceInvertido` secuencial + `similitudesPar`** (tiempo estimado $\approx 21{,}48 + 253{,}36 + 39{,}01 + 82{,}86 + 0{,}17 \approx 397\text{ ms}$, es decir $\sim 2{,}42\text{x}$, casi pegado al techo de Amdahl de $2{,}55\text{x}$).
