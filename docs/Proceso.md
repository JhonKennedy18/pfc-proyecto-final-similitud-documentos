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

**Nota sobre las secciones 7 a 11.** Describen los procesos de `normalizar`, `fragmentos`, `huella`, `huellas` y `jaccard`. Los valores de todos los ejemplos salen de ejecutar el código entregado. De estas cinco funciones solo `fragmentos` es recursiva, así que es la única con una pila de llamadas que mostrar paso a paso; la pila sale de una copia de la función a la que solo se le agregó una línea que imprime el estado en cada llamada, y esa copia dio el mismo resultado que la función entregada. En las otras cuatro el proceso es una composición de funciones de alto orden y se muestra con el valor que sale de cada etapa.

## 1. `normalizar`: una tubería de funciones de alto orden

```scala
def normalizar(texto: String): Vector[String] = {
  val enMinusculas = texto.toLowerCase(java.util.Locale.ROOT)
  val separado = enMinusculas.map(c => if (c.isLetterOrDigit) c else ' ')
  separado.split(' ').toVector.filter(_.nonEmpty)
}
```

La función no tiene estado ni ciclos. Es una tubería: cada etapa recibe un valor inmutable y produce otro nuevo. `map` y `filter` son las funciones de alto orden; reciben la regla como argumento (`c => if (c.isLetterOrDigit) c else ' '` y `_.nonEmpty`) y la aplican a cada elemento.

```mermaid
flowchart LR
    A["texto"] --> B["toLowerCase(Locale.ROOT)"]
    B --> C["map: lo que no es letra ni dígito pasa a espacio"]
    C --> D["split por espacio"]
    D --> E["toVector"]
    E --> F["filter: quita las cadenas vacías"]
    F --> G["Vector de palabras"]
```

Ejecución con el texto `"¡Hola,  Mundo! 2da-vez"` (hay dos espacios después de la coma):

| Etapa | Valor |
|---|---|
| `toLowerCase` | `[¡hola,  mundo! 2da-vez]` |
| `map` | `[ hola   mundo  2da vez]` |
| `split(' ')` | `Vector("", "hola", "", "", "mundo", "", "2da", "vez")` |
| `filter(_.nonEmpty)` | `Vector("hola", "mundo", "2da", "vez")` |

Hay tres decisiones de diseño que explican la forma de la función:

- **Convertir en espacio y luego partir.** Así hay una sola regla (qué es un carácter válido) y el separador es siempre el mismo. Es lo que dice el comentario del enunciado: reemplazar por espacio todo carácter que no sea letra o dígito y partir en palabras.
- **El `filter` final es necesario.** Como se ve en la tabla, `split` deja cadenas vacías cuando hay separadores seguidos o al comienzo del texto. Sin `filter` el resultado tendría palabras vacías.
- **`Locale.ROOT`.** Sin esa opción, `toLowerCase` depende del idioma del computador: en turco, por ejemplo, la `I` mayúscula se convierte en `ı`. Con `ROOT` el resultado es el mismo en todos los equipos.

La regla de qué es "letra o dígito" la define `isLetterOrDigit` de Java, no el enunciado. De eso se desprenden tres límites que se comprobaron ejecutando la función:

| Entrada | Resultado | Por qué |
|---|---|---|
| `"İstanbul"` | `Vector(i, stanbul)` | al pasar a minúscula, `İ` se convierte en `i` más un punto combinante, y ese punto no es letra |
| `"𝐀bc"` | `Vector(bc)` | `𝐀` está fuera del plano básico de Unicode y ocupa dos `Char`, ninguno de los cuales es letra |
| `"x² y3"` | `Vector(x, y3)` | `²` no es un dígito para Java |

## 2. `fragmentos`: recursión de cola

```scala
def fragmentos(ts: Vector[String], k: Int): Vector[Fragmento] = {
  @scala.annotation.tailrec
  def desde(i: Int, acc: Vector[Fragmento]): Vector[Fragmento] =
    if (ts.length - i < k) acc
    else desde(i + 1, acc :+ ts.slice(i, i + k))
  if (k < 1) Vector() else desde(0, Vector())
}
```

### 8.1 Por qué recursión de cola y qué casos tiene

El enunciado pide que `fragmentos` se resuelva "de forma recursiva". La función auxiliar `desde(i, acc)` lleva dos datos:

- `i`: la posición de la ventana que falta por tomar.
- `acc`: los fragmentos que ya se tomaron, en orden.

Tiene dos casos, que se excluyen entre sí:

| Caso | Condición | Qué hace |
|---|---|---|
| **Base** | `ts.length - i < k`: ya no cabe una ventana completa desde `i` | devuelve `acc` |
| **Recursivo** | `ts.length - i >= k`: todavía cabe una ventana | agrega la ventana `ts.slice(i, i + k)` al final de `acc` y se llama con `i + 1` |

La llamada recursiva es lo último que hace el caso recursivo: no queda ninguna operación pendiente con su resultado. Por eso la función es de cola, y el compilador, con `@tailrec`, comprueba esa condición y falla si no se cumple. Lo que se acumula en `acc` viaja como argumento en lugar de quedar pendiente en la pila.

La guarda `if (k < 1) Vector()` queda fuera de la recursión. El enunciado exige `k ≥ 1`; para valores menores la función devuelve el vector vacío en vez de fallar, y esto es una decisión propia, no del enunciado.

### 8.2 La pila de llamadas, paso a paso

Ejemplo: el documento $d_0$ del ejemplo 1 del enunciado, `Vector("el", "gato", "duerme", "en", "el", "sofa")`, con $k = 3$. Tiene $t = 6$ palabras, así que hay $t - k + 1 = 4$ fragmentos y la función se llama $5$ veces: cuatro con ventana y una de caso base.

Salida de la ejecución, con `t-i` el número de palabras que quedan desde `i`:

| Paso | Llamada activa | `t-i` | ¿`t-i < k`? | `acc` al entrar |
|---|---|---|---|---|
| 1 | `desde(0, ...)` | 6 | no | vacío |
| 2 | `desde(1, ...)` | 5 | no | `<el,gato,duerme>` |
| 3 | `desde(2, ...)` | 4 | no | `<el,gato,duerme>`, `<gato,duerme,en>` |
| 4 | `desde(3, ...)` | 3 | no | los dos anteriores y `<duerme,en,el>` |
| 5 | `desde(4, ...)` | 2 | **sí** | los tres anteriores y `<en,el,sofa>` |

En el paso 5 se cumple el caso base y la función devuelve `acc`:

```text
[<el,gato,duerme>, <gato,duerme,en>, <duerme,en,el>, <en,el,sofa>]
```

Estado de la pila. En una recursión de cola, la llamada nueva reemplaza a la anterior, porque la anterior ya no tiene nada pendiente. Por eso en cada paso hay un solo `desde` activo:

```mermaid
sequenceDiagram
    participant F as fragmentos(d0, 3)
    participant P1 as desde(0, acc vacío)
    participant P2 as desde(1, acc con 1 fragmento)
    participant P3 as desde(2, acc con 2 fragmentos)
    participant P4 as desde(3, acc con 3 fragmentos)
    participant P5 as desde(4, acc con 4 fragmentos)

    F->>P1: llamada inicial, k ≥ 1
    P1->>P2: cola: 6-0 ≥ 3, agrega la ventana 0
    P2->>P3: cola: 6-1 ≥ 3, agrega la ventana 1
    P3->>P4: cola: 6-2 ≥ 3, agrega la ventana 2
    P4->>P5: cola: 6-3 ≥ 3, agrega la ventana 3
    P5-->>F: caso base: 6-4 < 3, devuelve acc
```

Cada flecha de cola reemplaza el marco anterior en lugar de apilarse sobre él; no hay marcos pendientes que esperen un resultado.

### 8.3 Comprobación de que la pila no crece

Se midió la profundidad real de la pila de la JVM en cada llamada, y se comparó con una versión lineal (no de cola) que se escribió solo para contrastar y que no forma parte de la entrega:

```scala
// contraste, no entregada: la ventana queda pendiente de la llamada que sigue
def desde(i: Int): Vector[Fragmento] =
  if (ts.length - i < k) Vector() else ts.slice(i, i + k) +: desde(i + 1)
```

| Paso | Profundidad de la pila, versión de cola | Profundidad de la pila, versión lineal |
|---|---|---|
| 1 (`i = 0`) | 5 | 5 |
| 2 (`i = 1`) | 5 | 6 |
| 3 (`i = 2`) | 5 | 7 |
| 4 (`i = 3`) | 5 | 8 |
| 5 (`i = 4`) | 5 | 9 |

La versión de cola mantiene la profundidad constante, porque el compilador la convierte en un ciclo. La lineal agrega un marco por llamada: con $n$ fragmentos llega a $n + 1$ marcos pendientes. Con un documento de 200 000 palabras y $k = 3$, la versión lineal terminó con `StackOverflowError` y la entregada devolvió los 199 998 fragmentos (es una de las pruebas propias). Con documentos cortos las dos versiones devuelven el mismo vector.

### 8.4 Los otros dos casos

Documento más corto que $k$. Con `Vector("a", "b")` y $k = 3$ hay una sola llamada, que es de entrada y de caso base a la vez:

| Paso | Llamada activa | `t-i` | ¿`t-i < k`? | Resultado |
|---|---|---|---|---|
| 1 | `desde(0, vacío)` | 2 | sí | vector vacío |

Valor de $k$ fuera del dominio. Con $k = 0$ la guarda devuelve el vector vacío sin entrar a `desde`, es decir, sin ninguna llamada recursiva.

### 8.5 Costo

La función se llama $\max(0,\ t-k+1) + 1$ veces. Cada llamada agrega un elemento al final de un `Vector`, operación de costo efectivamente constante, y toma una ventana de a lo sumo $k$ palabras. El trabajo total es proporcional a $t \cdot k$.

## 3. `huella` y `huellas`: composición y `map`

```scala
def huella(d: Documento, k: Int): Huella =
  fragmentos(palabrasDoc(d), k).toSet

def huellas(c: Corpus, k: Int): Vector[Huella] =
  c.map(d => huella(d, k))
```

```mermaid
flowchart LR
    D["Documento: id y palabras"] --> P["palabrasDoc"]
    P --> F["fragmentos con k"]
    F --> S["toSet: quita los repetidos"]
    S --> H["Huella"]
    C["Corpus: n documentos"] --> M["map: aplica huella a cada documento"]
    M --> V["Vector de n huellas, en el mismo orden"]
```

`huella` no define un proceso propio: reutiliza `fragmentos` y deja que `toSet` haga el trabajo que pide el enunciado, que un fragmento repetido cuente una sola vez. `huellas` es un `map`: aplica `huella` a cada documento sin modificar el corpus y devuelve un vector nuevo del mismo tamaño y en el mismo orden. Como cada documento se resume sin mirar a los demás, esa misma estructura es la que `huellasPar` reparte entre tareas.

Ejecución sobre el ejemplo 1 del enunciado con $k = 3$:

| Documento | Fragmentos que genera `fragmentos` | Tamaño de la huella |
|---|---|---|
| `d0` | 4 | 4 |
| `d1` | 4 | 4 |
| `d2` | 3 | 3 |

Un caso donde `toSet` sí quita elementos: `Vector("a","b","a","b","a","b")` con $k = 2$ produce 5 fragmentos (`<a,b>`, `<b,a>`, `<a,b>`, `<b,a>`, `<a,b>`) pero la huella tiene tamaño 2.

## 4. `jaccard`: contar la intersección y obtener la unión por resta

```scala
def jaccard(h1: Huella, h2: Huella): Double = {
  val (menor, mayor) = if (h1.size <= h2.size) (h1, h2) else (h2, h1)
  val interseccion = menor.count(mayor.contains)
  val union = h1.size + h2.size - interseccion
  if (union == 0) 0.0 else interseccion.toDouble / union
}
```

```mermaid
flowchart LR
    A["h1 y h2"] --> B["elegir la huella menor"]
    B --> C["count: cuántos elementos de la menor están en la mayor"]
    C --> D["intersección"]
    D --> E["unión = |h1| + |h2| - intersección"]
    E --> F{"¿unión = 0?"}
    F -- sí --> G["0.0"]
    F -- no --> H["intersección / unión"]
```

El proceso hace tres cosas:

1. **`count(mayor.contains)`** es la función de alto orden: recibe como argumento la pregunta "¿está este fragmento en la otra huella?" y cuenta los elementos para los que la respuesta es sí. Se recorre la huella menor y se consulta en la mayor, así que el recorrido es proporcional al tamaño de la menor.
2. **La unión no se construye.** Como $|A \cup B| = |A| + |B| - |A \cap B|$, basta restar. Así se evita crear un conjunto nuevo.
3. **El caso vacío** se resuelve antes de dividir. La unión vale cero solo cuando las dos huellas están vacías, y en ese caso el resultado es `0.0`.

Ejecución sobre el ejemplo 2 del enunciado con $k = 3$:

| Pareja | $\lvert A \rvert$ | $\lvert B \rvert$ | `interseccion` | `union` | Resultado |
|---|---|---|---|---|---|
| $(H_0, H_1)$ | 7 | 7 | 6 | 8 | `0.75` |
| $(H_2, H_3)$ | 6 | 6 | 4 | 8 | `0.5` |
| $(H_0, H_2)$ | 7 | 6 | 0 | 13 | `0.0` |

Además, `jaccard(Set(), Set())` da `0.0` y `jaccard(H0, H0)` da `1.0`.

## 5. Análisis del proceso seguido

**Cómo se llegó a esta forma.** Primero se fijó, para cada función, la especificación del enunciado. Luego se eligió la técnica más simple que la cumpliera usando solo lo que permite el curso: valores inmutables, sin `var`, sin `while`, sin `return`. Las cuatro funciones que no piden recursión se resolvieron con funciones de alto orden de la biblioteca, que son más cortas y más fáciles de argumentar. La única que pide recursión explícita, `fragmentos`, se resolvió con recursión de cola.

**Alternativas que se descartaron.**

| Alternativa | Por qué no |
|---|---|
| `ts.sliding(k).toVector` para `fragmentos` | es más corta, pero el enunciado pide recursión |
| Recursión lineal para `fragmentos` | el marco pendiente crece con cada fragmento (tabla de la sección 8.3) |
| Recursión de cola que avanza con `tail` en lugar de un índice | funciona, pero con un índice el invariante se enuncia directamente en términos de $g_0, \ldots, g_{i-1}$ |
| Construir la unión en `jaccard` | se evita con la resta, que además es la fórmula que sugiere el enunciado |
| Solo ASCII en `normalizar` | el enunciado dice "letras y dígitos", y con ASCII la palabra "canción" se partiría en dos |

**Qué se comprobó.** Se contrastaron los valores con un cálculo independiente en otro lenguaje, tanto los de las tablas de este informe como 1200 casos al azar de `normalizar`, `fragmentos` y `jaccard`, sin ninguna diferencia. Las pruebas propias de estas cinco funciones, en `SimilitudPropiosTest.scala`, detectaron los 8 errores que se introdujeron a propósito en el código (por ejemplo, un desfase de uno en la condición de `fragmentos` o una `jaccard` que no resta la intersección).

**Conceptos del curso que aparecen aquí.**

- *Inmutabilidad:* ninguna función modifica su entrada; `:+`, `map`, `toSet` y `filter` devuelven colecciones nuevas.
- *Recursión de cola y modelo de sustitución:* `fragmentos` lleva su estado `(i, acc)` en los argumentos, y por eso cada llamada reemplaza a la anterior (sección 8.2).
- *Funciones de alto orden:* `map`, `filter`, `count` y `toSet` reciben el comportamiento como argumento; la lógica de cada función se reduce a elegir cuáles combinar.
- *Tipos como documentación:* `Fragmento`, `Huella` y `Documento` son alias de tipo, y las firmas dicen qué entra y qué sale de cada etapa.
- *Separación para paralelizar:* `huellas` es un `map` sin dependencias entre documentos, y eso es lo que permite repartirlo después.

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

---

## Complemento: proceso de los detectores completos y de la recursión paralela (`huellasPar` y `similitudesPar`)

### 1. Detectores completos (`detectarDirecto` y `detectarConIndice`)

#### Definición del algoritmo

Las funciones `detectarDirecto` y `detectarConIndice`, implementadas en `Similitud.scala`, utilizan composición funcional para calcular las similitudes entre documentos.

**detectarDirecto:**

```scala
def detectarDirecto(c: Corpus, k: Int, umbral: Double,
                    p: Int): Vector[Medicion] = {
  val hs = huellas(c, k)
  ranking(similitudes(hs, parejas(c.length)), umbral, p)
}
```

**detectarConIndice:**

```scala
def detectarConIndice(c: Corpus, k: Int, umbral: Double,
                      p: Int): Vector[Medicion] = {
  val hs = huellas(c, k)
  ranking(similitudes(hs, parejasCandidatas(indiceInvertido(hs))), umbral, p)
}
```

- `c`: corpus de documentos.
- `k`: tamaño de los fragmentos.
- `umbral`: similitud mínima requerida.
- `p`: cantidad máxima de resultados.
- `hs`: huellas calculadas para los documentos.

#### Explicación paso a paso

Ambas funciones realizan tres operaciones principales:

1. **Construcción de huellas:** `huellas(c, k)` obtiene los fragmentos de cada documento.
2. **Cálculo de similitudes:** `similitudes` calcula la similitud de Jaccard entre las parejas seleccionadas.
3. **Clasificación:** `ranking` filtra por umbral, ordena los resultados y selecciona los primeros `p`.

La diferencia está en la generación de parejas:

- `detectarDirecto` utiliza `parejas(c.length)` para generar todas las parejas posibles.
- `detectarConIndice` utiliza `indiceInvertido` y `parejasCandidatas` para seleccionar únicamente parejas que comparten fragmentos.

#### Ejemplo de ejecución

Consideremos tres documentos con `k = 3`, umbral `0.2` y máximo de resultados `p = 5`.

Las huellas obtenidas son:

```scala
hs(0) = {
  <el, gato, duerme>,
  <gato, duerme, en>,
  <duerme, en, el>,
  <en, el, sofa>
}

hs(1) = {
  <el, gato, duerme>,
  <gato, duerme, en>,
  <duerme, en, la>,
  <en, la, alfombra>
}

hs(2) = {
  <la, lluvia, moja>,
  <lluvia, moja, el>,
  <moja, el, parque>
}
```

**Ejecución de `detectarDirecto`:**

Primero genera todas las parejas:

```scala
Vector((0, 1), (0, 2), (1, 2))
```

Después calcula sus similitudes:

```scala
Vector(
  (0, 1, 0.3333...),
  (0, 2, 0.0),
  (1, 2, 0.0)
)
```

Finalmente, aplica el umbral y retorna:

```scala
Vector((0, 1, 0.3333...))
```

**Ejecución de `detectarConIndice`:**

El índice invertido identifica que los documentos `0` y `1` comparten fragmentos, por lo que genera:

```scala
Vector((0, 1))
```

Calcula su similitud y aplica el ranking:

```scala
Vector((0, 1, 0.3333...))
```

Ambas funciones producen el mismo resultado, pero `detectarConIndice` evita calcular las parejas que no comparten fragmentos.

---

### 2. Recursión paralela (`huellasPar` y `similitudesPar`)

#### Definición del algoritmo

Las funciones `huellasPar` y `similitudesPar`, implementadas en `SimilitudPar.scala`, utilizan **recursión en árbol mediante la estrategia divide y vencerás**.

Su objetivo es dividir el trabajo en partes más pequeñas y procesarlas paralelamente mediante la primitiva `parallel` del paquete `common`.

#### Funcionamiento de `huellasPar`

La función divide el corpus de documentos utilizando un corte interno:

$$
corte=\max(1,\lfloor |c|/8\rfloor)
$$

Su ejecución sigue estos pasos:

1. Comprueba el tamaño del subvector.
2. Si es menor o igual al corte, ejecuta `huellas(sub, k)`.
3. Si supera el corte, divide el vector en dos mitades mediante `splitAt`.
4. Procesa ambas mitades con `parallel`.
5. Une los resultados utilizando `++`, conservando el orden.

**Caso base:**

```scala
if (sub.length <= corte)
  huellas(sub, k)
```

Cuando se alcanza el tamaño establecido, termina la división y se ejecuta el cálculo secuencial.

**Caso recursivo:**

```scala
val (izq, der) = sub.splitAt(sub.length / 2)

val (hIzq, hDer) =
  parallel(construir(izq), construir(der))

hIzq ++ hDer
```

#### Funcionamiento de `similitudesPar`

Esta función aplica la misma estrategia sobre el vector de parejas `ps`.

**Caso base:**

```scala
if (ps.length <= math.max(1, corte))
  similitudes(hs, ps)
```

Cuando el número de parejas no supera el corte, se ejecuta directamente la versión secuencial.

**Caso recursivo:**

Se divide el vector en dos partes, se procesan paralelamente y se concatenan los resultados mediante `++`.

De esta manera, las operaciones continúan hasta alcanzar los casos base.

---

### 3. Árbol de llamados de `similitudesPar`

#### Ejemplo de ejecución

Consideremos seis parejas y un corte igual a `2`.

La función divide el vector hasta que cada subvector contiene como máximo dos parejas.

```mermaid
graph TD
    A["similitudesPar: 6 parejas"] --> B["Subvector izquierdo: 3"]
    A --> C["Subvector derecho: 3"]

    B --> D["Caso base: 1 pareja"]
    B --> E["Caso base: 2 parejas"]

    C --> F["Caso base: 1 pareja"]
    C --> G["Caso base: 2 parejas"]

    D --> H["Concatenación izquierda"]
    E --> H

    F --> I["Concatenación derecha"]
    G --> I

    H --> J["Resultado final"]
    I --> J
```

Las ramas se procesan paralelamente y posteriormente se concatenan, conservando el orden original de las parejas.

### 4. Diferencia entre ejecución secuencial y paralela

- **Secuencial:** procesa las operaciones una después de otra.
- **Paralela:** divide el trabajo y permite procesar diferentes partes simultáneamente.
- **Divide y vencerás:** reduce el problema mediante divisiones sucesivas.
- **Caso base:** detiene la división y ejecuta el procesamiento secuencial.

Las versiones paralelas buscan mejorar la distribución del trabajo sin modificar los resultados de las versiones secuenciales.

### 5. Conclusión

Los detectores utilizan diferentes estrategias para identificar documentos similares, mientras que las funciones paralelas distribuyen el procesamiento mediante recursión en árbol. Ambas estrategias permiten optimizar el cálculo conservando los resultados y el orden de las operaciones.
