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