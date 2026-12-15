# Informe de Procesos

## Integrantes

| Nombre completo | Código |
|---|---|
| Jhon Kennedy Isaza Velez | 2559887 |
| Emerson Erney Cuarán Lagos | 2559806 |
| Juan Pablo Pillimue Hurtado | 2477332 |
| Jhon Alex Rodríguez Benítez | 2669388 |

---

## 1. Enfoque funcional y uso de funciones de alto orden

Las cinco funciones encargadas de construir parejas, calcular similitudes, indexar fragmentos, filtrar candidatas y generar el ranking se diseñaron bajo programación funcional pura:

- **Inmutabilidad total:** no se emplean variables mutables (`var`), ciclos imperativos (`while`) ni sentencias `return`. Todas las colecciones intermedias y finales son inmutables (`Vector`, `Set`, `Map`).
- **Funciones de alto orden:** se utilizan `flatMap`, `map`, `foldLeft`, `filter`, `sortBy` y `take` para expresar transformaciones declarativas sobre colecciones en lugar de controlar índices manualmente con mutación de estado.
- **Comprensiones `for ... yield`:** en Scala, toda expresión `for` con `yield` es azúcar sintáctico que el compilador traduce exactamente a composiciones de `flatMap`, `map` y `withFilter`. A continuación se muestra el desazucarado exacto y el proceso paso a paso de cada función.

---

## 2. Traducción de expresiones `for ... yield` y proceso de `parejas`

### 2.1 Implementación

```scala
def parejas(n: Int): Vector[Pareja] =
  (for {
    i <- 0 until n
    j <- (i + 1) until n
  } yield (i, j)).toVector
```

### 2.2 Traducción exacta a funciones de alto orden

El compilador de Scala traduce el `for ... yield` con dos generadores anidados a una llamada a `flatMap` sobre el primer rango y una llamada a `map` sobre el segundo:

```scala
def parejasDesazucarado(n: Int): Vector[Pareja] =
  (0 until n).flatMap(i =>
    ((i + 1) until n).map(j => (i, j))
  ).toVector
```

- El generador externo `i <- 0 until n` produce el `Range` inmutable $0, 1, \dots, n - 1$.
- Para cada $i$, el generador interno `j <- (i + 1) until n` produce únicamente los índices estrictamente mayores que $i$, garantizando $i < j$ y evitando pares simétricos o diagonales $(i, i)$.
- `flatMap` aplana en un solo flujo los bloques generados por cada $i$ preservando el orden lexicográfico.

### 2.3 Traza paso a paso con $n = 4$

1. Rango externo: `0 until 4` $\to \langle 0, 1, 2, 3 \rangle$.
2. Evaluaciones del cuerpo de `flatMap`:
   - Para $i = 0$: `(1 until 4).map(j => (0, j))` $\to \langle (0, 1), (0, 2), (0, 3) \rangle$.
   - Para $i = 1$: `(2 until 4).map(j => (1, j))` $\to \langle (1, 2), (1, 3) \rangle$.
   - Para $i = 2$: `(3 until 4).map(j => (2, j))` $\to \langle (2, 3) \rangle$.
   - Para $i = 3$: `(4 until 4).map(j => (3, j))` $\to \langle \rangle$.
3. Concatenación de `flatMap` y conversión `.toVector`:
   $$\langle (0, 1), (0, 2), (0, 3), (1, 2), (1, 3), (2, 3) \rangle$$
   Total: $\frac{4 \cdot 3}{2} = 6$ parejas.

```mermaid
flowchart TD
    A["Entrada: n = 4"] --> B["0 until 4 -> 0, 1, 2, 3"]
    B --> C0["i = 0: map sobre 1..3 -> (0,1), (0,2), (0,3)"]
    B --> C1["i = 1: map sobre 2..3 -> (1,2), (1,3)"]
    B --> C2["i = 2: map sobre 3..3 -> (2,3)"]
    B --> C3["i = 3: rango vacio -> ()"]
    C0 --> D["flatMap + toVector"]
    C1 --> D
    C2 --> D
    C3 --> D
    D --> E["Resultado: Vector((0,1), (0,2), (0,3), (1,2), (1,3), (2,3))"]
```

---

## 3. Proceso de `similitudes`

### 3.1 Implementación

```scala
def similitudes(hs: Vector[Huella], ps: Vector[Pareja]): Vector[Medicion] =
  ps.map { case (i, j) => (i, j, jaccard(hs(i), hs(j))) }
```

### 3.2 Proceso paso a paso

`similitudes` aplica la función de alto orden `map` con reconocimiento de patrones (`case (i, j)`) sobre el vector de parejas `ps`. Como `hs` es un `Vector`, el acceso `hs(i)` y `hs(j)` toma tiempo efectivamente constante $O(1)$ (árbol 32-ario).

**Ejemplo corto:** con $H_0 = \{f_a, f_b\}$, $H_1 = \{f_b, f_c\}$, $H_2 = \{f_a, f_b\}$ y `ps = Vector((0, 2), (0, 1))`:
1. Elemento 0: `(0, 2)` $\to$ `jaccard(H_0, H_2) = 2 / 2 = 1.0` $\to (0, 2, 1.0)$.
2. Elemento 1: `(0, 1)` $\to$ `jaccard(H_0, H_1) = 1 / 3 \approx 0.3333` $\to (0, 1, 0.3333\dots)$.
3. Resultado: `Vector((0, 2, 1.0), (0, 1, 0.3333...))`, conservando exactamente el orden de `ps`.

---

## 4. Proceso de `indiceInvertido` (acumulación funcional con `foldLeft`)

### 4.1 Implementación

```scala
def indiceInvertido(hs: Vector[Huella]): Indice =
  hs.indices.foldLeft(Map.empty[Fragmento, Set[Int]]) { (mapa, i) =>
    hs(i).foldLeft(mapa) { (acc, frag) =>
      val docs = acc.getOrElse(frag, Set.empty[Int]) + i
      acc.updated(frag, docs)
    }
  }
```

### 4.2 Proceso iterativo funcional (sin pila creciente)

`foldLeft` expresa un proceso iterativo con estado explícito inmutable: en cada paso produce una nueva versión estructuralmente compartida del `Map` sin acumular marcos en la pila de llamadas (equivale a una recursión de cola sobre los elementos de la colección).

**Ejemplo corto:** $H_0 = \{g_1, g_2\}$, $H_1 = \{g_2, g_3\}$, $H_2 = \{g_1\}$.

| Paso externo ($i$) | Fragmento ($g$) | Estado previo del mapa | Estado nuevo del mapa |
|---|---|---|---|
| Inicio | — | $\emptyset$ | $\emptyset$ |
| $i = 0$ | $g_1$ | $\emptyset$ | $\{g_1 \mapsto \{0\}\}$ |
| $i = 0$ | $g_2$ | $\{g_1 \mapsto \{0\}\}$ | $\{g_1 \mapsto \{0\},\; g_2 \mapsto \{0\}\}$ |
| $i = 1$ | $g_2$ | $\{g_1 \mapsto \{0\},\; g_2 \mapsto \{0\}\}$ | $\{g_1 \mapsto \{0\},\; g_2 \mapsto \{0, 1\}\}$ |
| $i = 1$ | $g_3$ | $\{g_1 \mapsto \{0\},\; g_2 \mapsto \{0, 1\}\}$ | $\{g_1 \mapsto \{0\},\; g_2 \mapsto \{0, 1\},\; g_3 \mapsto \{1\}\}$ |
| $i = 2$ | $g_1$ | $\{g_1 \mapsto \{0\},\; g_2 \mapsto \{0, 1\},\; g_3 \mapsto \{1\}\}$ | $\{g_1 \mapsto \{0, 2\},\; g_2 \mapsto \{0, 1\},\; g_3 \mapsto \{1\}\}$ |

```mermaid
sequenceDiagram
    participant F as foldLeft externo
    participant M as Mapa inmutable (Indice)
    F->>M: Estado inicial = Map.empty
    F->>M: i = 0, agrega g1 -> Set(0) y g2 -> Set(0)
    F->>M: i = 1, actualiza g2 -> Set(0,1) y agrega g3 -> Set(1)
    F->>M: i = 2, actualiza g1 -> Set(0,2)
    M-->>F: Indice final = {g1->{0,2}, g2->{0,1}, g3->{1}}
```

---

## 5. Traducción de `for ... yield` y proceso de `parejasCandidatas`

### 5.1 Implementación

```scala
def parejasCandidatas(idx: Indice): Vector[Pareja] = {
  val conjParejas = idx.values.foldLeft(Set.empty[Pareja]) { (acc, docs) =>
    if (docs.size < 2) acc
    else {
      val ordenados = docs.toVector.sorted
      val nuevos = for {
        a <- ordenados.indices
        b <- (a + 1) until ordenados.length
      } yield (ordenados(a), ordenados(b))
      acc ++ nuevos
    }
  }
  conjParejas.toVector.sorted
}
```

### 5.2 Traducción exacta del `for ... yield` interno

```scala
val nuevos = ordenados.indices.flatMap(a =>
  ((a + 1) until ordenados.length).map(b => (ordenados(a), ordenados(b)))
)
```

### 5.3 Proceso paso a paso

1. Se recorren los conjuntos de documentos `docs` en `idx.values` con `foldLeft`, acumulando en un `Set[Pareja]` para eliminar automáticamente parejas duplicadas que comparten más de un fragmento.
2. Si `docs.size < 2`, esa entrada no genera parejas y se omite sin trabajo adicional.
3. Si `docs.size >= 2`, se ordena `docs` en un `Vector` ascendente (`ordenados`); así, para todo $a < b$, se garantiza `ordenados(a) < ordenados(b)`.
4. Al finalizar la acumulación, `conjParejas.toVector.sorted` produce un orden lexicográfico determinista.

**Ejemplo corto:** con $I = \{g_1 \mapsto \{2, 0\},\; g_2 \mapsto \{0, 3, 2\},\; g_3 \mapsto \{1\}\}$:
- Entrada $\{2, 0\}$: `ordenados = Vector(0, 2)` $\to$ `nuevos = Vector((0, 2))` $\to$ `acc = {(0, 2)}`.
- Entrada $\{0, 3, 2\}$: `ordenados = Vector(0, 2, 3)` $\to$ `nuevos = Vector((0, 2), (0, 3), (2, 3))` $\to$ `acc = {(0, 2), (0, 3), (2, 3)}` (la pareja `(0, 2)` no se duplica por ser un `Set`).
- Entrada $\{1\}$: tamaño $< 2$ $\to$ se descarta.
- Ordenamiento final: `Vector((0, 2), (0, 3), (2, 3))`.

```mermaid
flowchart LR
    A["idx.values"] --> B["docs = {2, 0} -> (0, 2)"]
    A --> C["docs = {0, 3, 2} -> (0,2), (0,3), (2,3)"]
    A --> D["docs = {1} -> descartado (size < 2)"]
    B --> E["foldLeft en Set[Pareja] (deduplicacion)"]
    C --> E
    D --> E
    E --> F["toVector.sorted -> Vector((0,2), (0,3), (2,3))"]
```

---

## 6. Proceso de `ranking`

### 6.1 Implementación

```scala
def ranking(ss: Vector[Medicion], umbral: Double, p: Int): Vector[Medicion] =
  ss.filter(_._3 >= umbral)
    .sortBy { case (i, j, sim) => (-sim, i, j) }
    .take(p)
```

### 6.2 Pipeline funcional paso a paso

`ranking` compone tres funciones de alto orden encadenadas sobre colecciones inmutables:

1. **`filter(_._3 >= umbral)`:** conserva únicamente las mediciones cuya similitud alcanza o supera el umbral $\tau$.
2. **`sortBy { case (i, j, sim) => (-sim, i, j) }`:** ordena por tupla clave con orden total estricto: primero `-sim` ascendente (es decir, `sim` descendente), luego `i` ascendente y finalmente `j` ascendente. Esto rompe empates de forma 100% determinista sin depender del orden en que llegaron las mediciones.
3. **`take(p)`:** trunca a los primeros $p$ elementos (si hay menos de $p$ elementos o si $p \le 0$, devuelve respectivamente todos los filtrados o un vector vacío sin lanzar excepciones).

**Ejemplo corto:** `ss = Vector((1, 2, 0.5), (0, 3, 0.2), (0, 1, 0.5), (0, 2, 0.8))`, $\tau = 0.5$, $p = 2$:
- Tras `filter(_._3 >= 0.5)`: `Vector((1, 2, 0.5), (0, 1, 0.5), (0, 2, 0.8))`.
- Tras `sortBy((-sim, i, j))`: `Vector((0, 2, 0.8), (0, 1, 0.5), (1, 2, 0.5))`.
- Tras `take(2)`: `Vector((0, 2, 0.8), (0, 1, 0.5))`.



