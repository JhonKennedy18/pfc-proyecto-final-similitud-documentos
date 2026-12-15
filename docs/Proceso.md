# Algoritmo Factorial con Recursión de Cola

## Definición del Algoritmo

```Scala
def factorial(n: Int): BigInt = {
  @annotation.tailrec
  def loop(x: Int, acumulador: BigInt): BigInt = {
    if (x <= 1) acumulador
    else loop(x - 1, acumulador * x)
  }
  loop(n, 1)
}
```

* La función `factorial` calcula el factorial de un número `n` utilizando **recursión de cola**.
* La función interna `loop` es la que hace la recursión:

  * Recibe dos parámetros:

    * `x`: el valor actual decreciente hasta llegar a 1.
    * `acumulador`: donde se guarda el resultado parcial en cada paso.
* El decorador `@annotation.tailrec` obliga a que la función sea optimizada como recursión de cola, es decir, **no se acumulan llamados en la pila**.

## Explicación paso a paso

### Caso base

```Scala
if (x <= 1) acumulador
```

Cuando `x` llega a `1`, la función retorna directamente el valor acumulado, evitando más llamadas.

### Caso recursivo

```Scala
loop(x - 1, acumulador * x)
```

En cada llamada:

* Se reduce el valor de `x` en 1.
* Se multiplica el acumulador por `x` y se pasa a la siguiente iteración.
* Como es recursión de cola, la llamada recursiva es la **última instrucción** en ejecutarse, lo que permite a Scala optimizar la pila.

---

## Llamados de pila en recursión de cola

Ejemplo:

```Scala
factorial(5)
```

### Paso 1: Llamada inicial

```Scala
loop(5, 1)
```

### Paso 2: Primera iteración

```Scala
loop(4, 5)   // acumulador = 1 * 5
```

### Paso 3: Segunda iteración

```Scala
loop(3, 20)  // acumulador = 5 * 4
```

### Paso 4: Tercera iteración

```Scala
loop(2, 60)  // acumulador = 20 * 3
```

### Paso 5: Cuarta iteración

```Scala
loop(1, 120) // acumulador = 60 * 2
```

### Paso 6: Caso base

```Scala
return 120
```

---

## Diferencia con recursión normal

* En **recursión normal** cada llamada queda en la pila esperando a que termine la siguiente, lo que puede causar desbordamiento si `n` es muy grande.
* En **recursión de cola**, el compilador transforma el proceso en un **bucle optimizado**, por lo que no se guarda cada llamada en la pila y el algoritmo puede ejecutarse para valores muy grandes sin problema.

---

## Ejemplo de uso

```Scala
val resultado = factorial(5)
println(resultado)  // 120
```

El resultado de `factorial(5)` es `120`.


## Diagrama de llamados de pila con recursión de cola

```mermaid
sequenceDiagram
    participant Main as factorial(5)
    participant L1 as loop(5, 1)
    participant L2 as loop(4, 5)
    participant L3 as loop(3, 20)
    participant L4 as loop(2, 60)
    participant L5 as loop(1, 120)

    Main->>L1: llamada inicial
    L1->>L2: tail call con (4, 5)
    L2->>L3: tail call con (3, 20)
    L3->>L4: tail call con (2, 60)
    L4->>L5: tail call con (1, 120)
    L5-->>Main: return 120
```


-------------------------------------------------------------------------------------------------
# Proceso de ejecución de los algoritmos

## 1. Detectores completos (`detectarDirecto` y `detectarConIndice`)

### Definición del algoritmo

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

### Explicación paso a paso

Ambas funciones realizan tres operaciones principales:

1. **Construcción de huellas:** `huellas(c, k)` obtiene los fragmentos de cada documento.
2. **Cálculo de similitudes:** `similitudes` calcula la similitud de Jaccard entre las parejas seleccionadas.
3. **Clasificación:** `ranking` filtra por umbral, ordena los resultados y selecciona los primeros `p`.

La diferencia está en la generación de parejas:

- `detectarDirecto` utiliza `parejas(c.length)` para generar todas las parejas posibles.
- `detectarConIndice` utiliza `indiceInvertido` y `parejasCandidatas` para seleccionar únicamente parejas que comparten fragmentos.

### Ejemplo de ejecución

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

## 2. Recursión paralela (`huellasPar` y `similitudesPar`)

### Definición del algoritmo

Las funciones `huellasPar` y `similitudesPar`, implementadas en `SimilitudPar.scala`, utilizan **recursión en árbol mediante la estrategia divide y vencerás**.

Su objetivo es dividir el trabajo en partes más pequeñas y procesarlas paralelamente mediante la primitiva `parallel` del paquete `common`.

### Funcionamiento de `huellasPar`

La función divide el corpus de documentos utilizando un corte interno:

\[
corte=\max(1,\lfloor |c|/8\rfloor)
\]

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

### Funcionamiento de `similitudesPar`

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

## 3. Árbol de llamados de `similitudesPar`

### Ejemplo de ejecución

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

## 4. Diferencia entre ejecución secuencial y paralela

- **Secuencial:** procesa las operaciones una después de otra.
- **Paralela:** divide el trabajo y permite procesar diferentes partes simultáneamente.
- **Divide y vencerás:** reduce el problema mediante divisiones sucesivas.
- **Caso base:** detiene la división y ejecuta el procesamiento secuencial.

Las versiones paralelas buscan mejorar la distribución del trabajo sin modificar los resultados de las versiones secuenciales.

## 5. Conclusión

Los detectores utilizan diferentes estrategias para identificar documentos similares, mientras que las funciones paralelas distribuyen el procesamiento mediante recursión en árbol. Ambas estrategias permiten optimizar el cálculo conservando los resultados y el orden de las operaciones.