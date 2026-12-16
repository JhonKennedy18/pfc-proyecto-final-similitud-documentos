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

---

## Función `fusionar`

### Definición del Algoritmo

```scala
def fusionar(i1: Indice, i2: Indice): Indice = {
  val (mayor, menor) = if (i1.size >= i2.size) (i1, i2) else (i2, i1)
  menor.foldLeft(mayor) { case (acc, (frag, docs)) =>
    acc.updated(frag, acc.getOrElse(frag, Set.empty[Int]) ++ docs)
  }
}
```

* **Naturaleza del proceso:** Aunque `fusionar` no declara una llamada recursiva explícita por nombre, delega su control de flujo a la función de alto orden `foldLeft` sobre la colección inmutable `menor`. Internamente, `foldLeft` ejecuta un proceso iterativo (recursión de cola interna) que acumula las inserciones sobre el mapa `mayor` sin hacer crecer la pila de llamados ($O(1)$ en espacio de pila).
* **Optimización estructural:** Al seleccionar `menor` como colección a recorrer y `mayor` como acumulador base, se minimiza el número de pasos de reducción y asignaciones de nodos en el `Map` inmutable, acotando las operaciones a $O(\min(|i_1|, |i_2|))$.

### Ejemplo Paso a Paso y Estado de la Pila

Considere dos índices invertidos parciales con fragmentos de tamaño $k=2$:
* $i_1 = \{ \text{g}_1 \mapsto \{0, 1\}, \; \text{g}_2 \mapsto \{0\} \}$ ($|i_1| = 2$)
* $i_2 = \{ \text{g}_1 \mapsto \{2\}, \; \text{g}_3 \mapsto \{2, 3\} \}$ ($|i_2| = 2$)

1. **Paso 1: Selección de acumulador e iterador**
  * Como $|i_1| \ge |i_2|$, se asigna $\text{mayor} = i_1$ y $\text{menor} = i_2$.
  * **Estado de la pila:** `[fusionar(i1, i2)]`
2. **Paso 2: Llamada inicial a `foldLeft`**
  * Se invoca `i2.foldLeft(i1)(op)` con el acumulador inicial $acc_0 = i_1$.
  * **Estado de la pila:** `[fusionar -> foldLeft(acc_0)]`
3. **Paso 3: Iteración 1 — Procesamiento de $(\text{g}_1 \mapsto \{2\})$**
  * Se consulta $acc_0.\text{getOrElse}(\text{g}_1, \emptyset) = \{0, 1\}$.
  * Se calcula la unión de conjuntos: $\{0, 1\} \cup \{2\} = \{0, 1, 2\}$.
  * Se genera un nuevo mapa inmutable $acc_1 = \{ \text{g}_1 \mapsto \{0, 1, 2\}, \; \text{g}_2 \mapsto \{0\} \}$.
  * **Estado de la pila (marco reutilizado):** `[fusionar -> foldLeft(acc_1)]`
4. **Paso 4: Iteración 2 — Procesamiento de $(\text{g}_3 \mapsto \{2, 3\})$**
  * Se consulta $acc_1.\text{getOrElse}(\text{g}_3, \emptyset) = \emptyset$.
  * Se calcula la unión: $\emptyset \cup \{2, 3\} = \{2, 3\}$.
  * Se genera $acc_2 = \{ \text{g}_1 \mapsto \{0, 1, 2\}, \; \text{g}_2 \mapsto \{0\}, \; \text{g}_3 \mapsto \{2, 3\} \}$.
  * **Estado de la pila (marco reutilizado):** `[fusionar -> foldLeft(acc_2)]`
5. **Paso 5: Finalización y retorno**
  * La colección `menor` se agota y `foldLeft` retorna $acc_2$.
  * **Estado de la pila:** `[]` (pila vacía).

### Diagrama de Secuencia del Proceso

```mermaid
sequenceDiagram
    participant Caller as Invocador
    participant F as fusionar(i1, i2)
    participant FL as foldLeft (Iterativo)

    Caller->>F: fusionar(i1, i2)
    Note over F: mayor = i1, menor = i2
    F->>FL: foldLeft(acc0 = i1)
    Note over FL: Elemento 1: (g1 -> {2})<br/>acc1 = acc0.updated(g1, {0,1,2})
    Note over FL: Elemento 2: (g3 -> {2,3})<br/>acc2 = acc1.updated(g3, {2,3})
    FL-->>F: retorna acc2
    F-->>Caller: retorna Indice fusionado
```

---

## Función `indiceInvertidoPar`

### Definición del Algoritmo

```scala
def indiceInvertidoPar(hs: Vector[Huella]): Indice = {
  val corte = math.max(16, hs.length / 8)

  def construir(sub: Vector[Huella]): Indice =
    if (sub.length <= corte) indiceInvertido(sub)
    else {
      val mitad = sub.length / 2
      val (izq, der) = sub.splitAt(mitad)
      val (idxIzq, idxDer) = parallel(construir(izq), construir(der))
      val idxDerDesplazado = idxDer.map {
        case (frag, docs) => (frag, docs.map(_ + mitad))
      }
      fusionar(idxIzq, idxDerDesplazado)
    }

  construir(hs)
}
```

* **Naturaleza del proceso:** La función interna `construir` genera un proceso recursivo en árbol binario bajo el paradigma Dividir y Vencerás. No es recursiva de cola porque tras retornar las llamadas paralelas `parallel(construir(izq), construir(der))`, el marco actual debe permanecer en pila para ejecutar dos operaciones pendientes: el desplazamiento de índices (`idxDer.map`) y la combinación (`fusionar`).
* **Invariante de desplazamiento:** Dado que `sub.splitAt(mitad)` crea un subvector `der` cuyos índices locales comienzan en $0$, todo documento $j \in [0, |der|-1]$ corresponde en realidad a la posición $j + \text{mitad}$ dentro de `sub`.
* **Profundidad de pila:** Para un vector de tamaño $n$ y umbral $c = \max(16, \lfloor n/8 \rfloor)$, la altura del árbol de recursión es $h = \lceil \log_2(n / c) \rceil \le 3$ niveles paralelos.

### Ejemplo Paso a Paso y Despliegue de Pila

Para ilustrar el despliegue arbóreo completo de manera trazable, supóngase un vector de huellas $hs = \langle H_0, H_1, H_2, H_3 \rangle$ ($n = 4$) ajustando conceptualmente el umbral `corte = 1` (en producción con $n \le 16$, `construir` entra directamente al caso base en 1 nivel).

Sean:
* $H_0 = \{ \text{g}_a \}$
* $H_1 = \{ \text{g}_a, \text{g}_b \}$
* $H_2 = \{ \text{g}_b \}$
* $H_3 = \{ \text{g}_c \}$

1. **Paso 1: Llamada raíz (Nivel 0)**
  * Se invoca `construir(hs[0..3])`. Como $4 > 1$, se calcula $\text{mitad} = 2$.
  * Se divide en `izq = [H0, H1]` y `der = [H2, H3]`.
  * Se lanza `parallel(construir([H0, H1]), construir([H2, H3]))`.
  * **Pila Hilo Principal:** `[construir([H0..H3]) -> esperando parallel]`
2. **Paso 2: Bifurcación paralela (Nivel 1)**
  * **Hilo A (Rama Izquierda):** Ejecuta `construir([H0, H1])`. Como $2 > 1$, $\text{mitad} = 1$, divide en `[H0]` y `[H1]` y lanza `parallel(construir([H0]), construir([H1]))`.
  * **Hilo B (Rama Derecha):** Ejecuta `construir([H2, H3])`. Como $2 > 1$, $\text{mitad} = 1$, divide en `[H2]` y `[H3]` y lanza `parallel(construir([H2]), construir([H3]))`.
  * **Estado de Pilas:**
    * **Hilo A:** `[construir([H0, H1]) -> esperando parallel]`
    * **Hilo B:** `[construir([H2, H3]) -> esperando parallel]`
3. **Paso 3: Casos base en las hojas (Nivel 2)**
  * Todas las subllamadas tienen longitud $1 \le \text{corte}$, ejecutando `indiceInvertido` secuencialmente:
    * **Hoja 1:** `construir([H0])` $\rightarrow \{ \text{g}_a \mapsto \{0\} \}$
    * **Hoja 2:** `construir([H1])` $\rightarrow \{ \text{g}_a \mapsto \{0\}, \text{g}_b \mapsto \{0\} \}$ (índice local `0`)
    * **Hoja 3:** `construir([H2])` $\rightarrow \{ \text{g}_b \mapsto \{0\} \}$
    * **Hoja 4:** `construir([H3])` $\rightarrow \{ \text{g}_c \mapsto \{0\} \}$ (índice local `0`)
4. **Paso 4: Recombinación y desplazamiento en Nivel 1**
  * **En Hilo A:** Recibe $idxIzq = \{ \text{g}_a \mapsto \{0\} \}$ y $idxDer = \{ \text{g}_a \mapsto \{0\}, \text{g}_b \mapsto \{0\} \}$.
    * Desplaza $idxDer$ con $+\text{mitad}$ ($+1$): $\{ \text{g}_a \mapsto \{1\}, \text{g}_b \mapsto \{1\} \}$.
    * Ejecuta `fusionar` $\rightarrow \{ \text{g}_a \mapsto \{0, 1\}, \text{g}_b \mapsto \{1\} \}$.
    * Libera marco `construir([H0, H1])`.
  * **En Hilo B:** Recibe $idxIzq = \{ \text{g}_b \mapsto \{0\} \}$ y $idxDer = \{ \text{g}_c \mapsto \{0\} \}$.
    * Desplaza $idxDer$ con $+\text{mitad}$ ($+1$): $\{ \text{g}_c \mapsto \{1\} \}$.
    * Ejecuta `fusionar` $\rightarrow \{ \text{g}_b \mapsto \{0\}, \text{g}_c \mapsto \{1\} \}$.
    * Libera marco `construir([H2, H3])`.
5. **Paso 5: Recombinación y desplazamiento final en Raíz (Nivel 0)**
  * El Hilo Principal despierta con:
    * $idxIzq = \{ \text{g}_a \mapsto \{0, 1\}, \text{g}_b \mapsto \{1\} \}$
    * $idxDer = \{ \text{g}_b \mapsto \{0\}, \text{g}_c \mapsto \{1\} \}$
  * Desplaza $idxDer$ sumando $\text{mitad} = 2$ a cada índice:
    * $idxDerDesplazado = \{ \text{g}_b \mapsto \{2\}, \text{g}_c \mapsto \{3\} \}$.
  * Ejecuta `fusionar(idxIzq, idxDerDesplazado)`:
    * **Resultado final:** $\{ \text{g}_a \mapsto \{0, 1\}, \; \text{g}_b \mapsto \{1, 2\}, \; \text{g}_c \mapsto \{3\} \}$.
  * **Estado de la pila:** `[]` (pila vacía).

### Diagrama de Árbol de Llamados y Despliegue

```mermaid
graph TD
    Root["construir([H0, H1, H2, H3])<br/>mitad = 2"]
    L["construir([H0, H1])<br/>mitad = 1"]
    R["construir([H2, H3])<br/>mitad = 1"]
    LL["Caso Base: [H0]<br/>{ga -> {0}}"]
    LR["Caso Base: [H1]<br/>{ga -> {0}, gb -> {0}}"]
    RL["Caso Base: [H2]<br/>{gb -> {0}}"]
    RR["Caso Base: [H3]<br/>{gc -> {0}}"]

    Root -->|parallel izq| L
    Root -->|parallel der| R
    L -->|parallel izq| LL
    L -->|parallel der| LR
    R -->|parallel izq| RL
    R -->|parallel der| RR

    LR -.->|"desplaza (+1) y fusiona"| L
    LL -.-> L
    RR -.->|"desplaza (+1) y fusiona"| R
    RL -.-> R
    R -.->|"desplaza (+2) y fusiona<br/>{ga->{0,1}, gb->{1,2}, gc->{3}}"| Root
    L -.-> Root
```

---

## Función `detectarDirectoPar`

### Definición del Algoritmo

```scala
def detectarDirectoPar(c: Corpus, k: Int, umbral: Double, p: Int,
                       corte: Int): Vector[Medicion] = {
  val hs = huellasPar(c, k)
  val ps = parejas(c.length)
  val ss = similitudesPar(hs, ps, corte)
  ranking(ss, umbral, p)
}
```

* **Naturaleza del proceso:** `detectarDirectoPar` actúa como un coordinador secuencial de etapas paralelas . Su ejecución consiste en una composición estricta de cuatro transformaciones donde cada etapa actúa como barrera de sincronización antes de iniciar la siguiente.
* **Subprocesos recursivos internos:** Aunque `detectarDirectoPar` mantiene un único marco en la pila principal durante su vida útil, delega dos subprocesos recursivos en árbol binario:
  * `huellasPar(c, k)`: Divide recursivamente el corpus $C$ en mitades hasta alcanzar `math.max(1, c.length / 8)` y concatena con `++`.
  * `similitudesPar(hs, ps, corte)`: Divide recursivamente el vector de $\frac{n(n-1)}{2}$ parejas hasta `math.max(1, corte)` y calcula los coeficientes de Jaccard en paralelo.

### Ejemplo Paso a Paso y Estado de la Pila

Considere el `ejemplo2` de `App.scala` con $n = 4$ documentos ($e_0, e_1, e_2, e_3$), $k = 3$, $\text{umbral} = 0.1$, $p = 10$ y $\text{corte} = 2$.

1. **Paso 1: Entrada a `detectarDirectoPar`**
  * **Pila Principal:** `[detectarDirectoPar(c, 3, 0.1, 10, 2)]`
2. **Paso 2: Etapa 1 — Cálculo paralelo de huellas (`val hs = huellasPar(c, k)`)**
  * Con $n = 4$, `corte = math.max(1, 4 / 8) = 1`.
  * Se despliega un árbol binario de profundidad $\log_2(4) = 2$:
    * `construir([e0..e3])` $\rightarrow$ `parallel(construir([e0, e1]), construir([e2, e3]))` $\rightarrow$ 4 hojas secuenciales `huellas([ei], 3)`.
  * Al sincronizarse las ramas, se concatenan los vectores de huellas: $hs = \langle H_0, H_1, H_2, H_3 \rangle$.
  * **Pila Principal:** `[detectarDirectoPar (hs listo)]`
3. **Paso 3: Etapa 2 — Generación secuencial de parejas (`val ps = parejas(4)`)**
  * Se generan las $\frac{4(3)}{2} = 6$ parejas con $i < j$:
    $$ps = \langle (0,1), (0,2), (0,3), (1,2), (1,3), (2,3) \rangle$$
  * **Pila Principal:** `[detectarDirectoPar (hs, ps listos)]`
4. **Paso 4: Etapa 3 — Evaluación paralela de similitudes (`val ss = similitudesPar(hs, ps, 2)`)**
  * Como $|ps| = 6 > 2$, `similitudesPar` despliega su árbol de tareas:
    * **Raíz:** `similitudesPar(ps[0..5], corte=2)` divide en `izq = [(0,1), (0,2), (0,3)]` ($|izq|=3$) y `der = [(1,2), (1,3), (2,3)]` ($|der|=3$).
    * **Nivel 1 (Izq):** $|izq| = 3 > 2 \implies$ divide en `[(0,1)]` ($|1| \le 2$, caso base $\rightarrow (0, 1, 0.75)$) y `[(0,2), (0,3)]` ($|2| \le 2$, caso base $\rightarrow (0, 2, 0.0), (0, 3, 0.0)$).
    * **Nivel 1 (Der):** $|der| = 3 > 2 \implies$ divide en `[(1,2)]` ($|1| \le 2$, caso base $\rightarrow (1, 2, 0.0)$) y `[(1,3), (2,3)]` ($|2| \le 2$, caso base $\rightarrow (1, 3, 0.0), (2, 3, 0.5)$).
  * Se concatenan todas las mediciones en $ss$.
  * **Pila Principal:** `[detectarDirectoPar (hs, ps, ss listos)]`
5. **Paso 5: Etapa 4 — Filtrado y ordenamiento (`ranking(ss, 0.1, 10)`)**
  * Filtra mediciones con $\text{sim} \ge 0.1$: quedan $(0, 1, 0.75)$ y $(2, 3, 0.5)$.
  * Ordena por `(-sim, i, j)` y toma los primeros $10$:
    $$\text{Retorno} = \langle (0, 1, 0.75), (2, 3, 0.5) \rangle$$
  * **Estado de la pila:** `[]` (pila vacía).

### Diagrama de Flujo y Subárboles de Ejecución

```mermaid
sequenceDiagram
  participant Main as detectarDirectoPar
  participant HP as huellasPar (Árbol)
  participant P as parejas(4)
  participant SP as similitudesPar (Árbol)
  participant Rk as ranking

  Main->>HP: huellasPar(c, 3)
  activate HP
  Note over HP: Divide en [e0,e1] || [e2,e3]<br/>Luego en 4 hojas
  HP-->>Main: hs = Vector(H0, H1, H2, H3)
  deactivate HP

  Main->>P: parejas(4)
  P-->>Main: ps = Vector((0,1), (0,2), (0,3), (1,2), (1,3), (2,3))

  Main->>SP: similitudesPar(hs, ps, corte=2)
  activate SP
  Note over SP: Divide ps (6) en mitades (3 || 3)<br/>Subdivide en hojas de tamaño <= 2
  SP-->>Main: ss = Vector((0,1,0.75), ..., (2,3,0.5))
  deactivate SP

  Main->>Rk: ranking(ss, 0.1, 10)
  Rk-->>Main: Vector((0,1,0.75), (2,3,0.5))
```

---

## Función `detectarConIndicePar`

### Definición del Algoritmo

```scala
def detectarConIndicePar(c: Corpus, k: Int, umbral: Double, p: Int,
                         corte: Int): Vector[Medicion] = {
  val hs = huellasPar(c, k)
  val idx = indiceInvertidoPar(hs)
  val ps = parejasCandidatas(idx)
  val ss = similitudesPar(hs, ps, corte)
  ranking(ss, umbral, p)
}
```

* **Naturaleza del proceso:** Al igual que `detectarDirectoPar`, es un coordinador secuencial de cinco etapas con barreras de sincronización explícitas entre cada transformación. La diferencia estructural radica en la reducción drástica del espacio de búsqueda antes de invocar `similitudesPar`.
* **Composición de árboles paralelos:** Encadena tres árboles de recursión de dividir y vencerás (`huellasPar`, `indiceInvertidoPar` y `similitudesPar`) intercalados con la extracción secuencial de parejas candidatas (`parejasCandidatas`).

### Ejemplo Paso a Paso y Estado de la Pila

Utilizando el mismo `ejemplo2` ($n = 4$, $k = 3$, $\text{umbral} = 0.1$, $p = 10$, $\text{corte} = 2$):

1. **Paso 1: Entrada a `detectarConIndicePar`**
  * **Pila Principal:** `[detectarConIndicePar(c, 3, 0.1, 10, 2)]`
2. **Paso 2: Etapa 1 — Huellas en paralelo (`val hs = huellasPar(c, 3)`)**
  * Despliega el árbol binario sobre $c$ y retorna $hs = \langle H_0, H_1, H_2, H_3 \rangle$.
  * **Pila Principal:** `[detectarConIndicePar (hs listo)]`
3. **Paso 3: Etapa 2 — Construcción paralela del índice invertido (`val idx = indiceInvertidoPar(hs)`)**
  * Como $|hs| = 4 \le \max(16, 4/8) = 16$, la función interna `construir` entra directamente en el caso base `indiceInvertido(hs)` sin crear subhilos innecesarios (evitando *overhead* de calendarización).
  * Retorna $idx$, donde los fragmentos compartidos apuntan a $\{0, 1\}$ y $\{2, 3\}$, y los fragmentos únicos apuntan a conjuntos unitarios $\{i\}$.
  * **Pila Principal:** `[detectarConIndicePar (hs, idx listos)]`
4. **Paso 4: Etapa 3 — Filtrado de parejas candidatas (`val ps = parejasCandidatas(idx)`)**
  * Descarta todas las entradas de $idx$ con $|docs| < 2$.
  * De las $6$ parejas teóricas posibles, únicamente sobreviven aquellas que comparten al menos un fragmento:
    $$ps = \langle (0, 1), (2, 3) \rangle \quad (|ps| = 2)$$
  * **Pila Principal:** `[detectarConIndicePar (hs, idx, ps listos)]`
5. **Paso 5: Etapa 4 — Similitudes en paralelo (`val ss = similitudesPar(hs, ps, 2)`)**
  * Se invoca `similitudesPar` con $|ps| = 2$ y $\text{corte} = 2$.
  * Dado que $|ps| \le \text{corte}$, la condición base se cumple inmediatamente en la raíz del árbol y ejecuta `similitudes(hs, ps)` sin bifurcar hilos adicionales:
    $$ss = \langle (0, 1, 0.75), (2, 3, 0.5) \rangle$$
  * **Pila Principal:** `[detectarConIndicePar (hs, idx, ps, ss listos)]`
6. **Paso 6: Etapa 5 — Ranking final (`ranking(ss, 0.1, 10)`)**
  * Filtra por $\text{umbral} = 0.1$, ordena descendentemente y retorna:
    $$\text{Retorno} = \langle (0, 1, 0.75), (2, 3, 0.5) \rangle$$
  * **Estado de la pila:** `[]` (pila vacía).

### Diagrama de Secuencia Comparativo del Pipeline

```mermaid
sequenceDiagram
    participant Main as detectarConIndicePar
    participant HP as huellasPar
    participant IIP as indiceInvertidoPar
    participant PC as parejasCandidatas
    participant SP as similitudesPar
    participant Rk as ranking

    Main->>HP: huellasPar(c, 3)
    HP-->>Main: hs (4 huellas)

    Main->>IIP: indiceInvertidoPar(hs)
    Note over IIP: |hs| = 4 <= corte (16)<br/>Ejecuta caso base directo
    IIP-->>Main: idx (Mapa invertido)

    Main->>PC: parejasCandidatas(idx)
    Note over PC: Poda parejas disjuntas<br/>Reduce de 6 a 2 parejas
    PC-->>Main: ps = Vector((0,1), (2,3))

    Main->>SP: similitudesPar(hs, ps, corte=2)
    Note over SP: |ps| = 2 <= corte (2)<br/>Calcula Jaccard solo en candidatas
    SP-->>Main: ss = Vector((0,1,0.75), (2,3,0.5))

    Main->>Rk: ranking(ss, 0.1, 10)
    Rk-->>Main: Vector((0,1,0.75), (2,3,0.5))
```