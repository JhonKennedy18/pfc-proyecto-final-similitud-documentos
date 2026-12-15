# Ejemplo de informe de corrección

Fundamentos de Programación Funcional y Concurrente.
Documento realizado por el docente Juan Francisco Díaz.

## 1. Argumentar la corrección de programas recursivos

Sea $f : A \to B$ una función, y $A$ un conjunto definido recursivamente
(recordar la definición de Matemáticas Discretas I), como por ejemplo los
naturales o las listas.

Sea $P_f$ un programa recursivo (lineal o en árbol) desarrollado en Scala (o en
cualquier lenguaje de programación) hecho para calcular $f$:

```scala
def Pf(a: A): B = { // Pf recibe a de tipo A, y devuelve f(a) de tipo B
  ...
}
```

¿Cómo argumentar que $P_f(a)$ siempre devuelve $f(a)$ como respuesta? Es decir,
¿cómo argumentar que $P_f$ es correcto con respecto a su especificación?

La respuesta es sencilla: demostrando el siguiente teorema.

```math
\forall a \in A : P_f(a) == f(a)
```

Cuando uno tiene que demostrar que algo se cumple para todos los elementos de
un conjunto definido recursivamente, es natural usar inducción estructural. En
términos prácticos, esto significa demostrar que:

- Para cada valor básico $a$ de $A$, se tiene que $P_f(a) == f(a)$.
- Para cada valor $a \in A$ construido recursivamente a partir de otro(s)
  valor(es) $a' \in A$, se tiene que
  $P_f(a') == f(a') \rightarrow P_f(a) == f(a)$. (Esta es la hipótesis de
  inducción).

### Ejemplo: factorial recursivo

Sea $f : \mathbb{N} \to \mathbb{N}$ la función que calcula el factorial de un
número natural, es decir, $f(n) = n!$. Y sea $P_f$ el siguiente programa en
Scala:

```scala
def Pf(n: Int): Int = { // Pf recibe n de tipo Int, y devuelve n! de tipo Int
  if (n == 0) 1 else n * Pf(n - 1)
}
```

Vamos a demostrar que $\forall n \in \mathbb{N} : P_f(n) == n!$

**Caso base:** $n = 0$

```math
P_f(0) \rightarrow \text{if } (0 == 0)\ 1 \text{ else } 0 \ast P_f(-1) \rightarrow 1
```

Por otro lado, $f(0) = 0! = 1$. Entonces $P_f(0) == f(0)$.

**Caso de inducción:** $n = k + 1$, $k \geq 0$. Hay que demostrar:
$P_f(k) == f(k) \rightarrow P_f(k + 1) == f(k + 1)$

```math
P_f(k+1) \rightarrow \text{if } (k+1 == 0)\ 1 \text{ else } (k+1) \ast P_f(k) \rightarrow (k+1) \ast P_f(k)
```

Usando la hipótesis de inducción (HI):

```math
\rightarrow (k+1) \ast k! = (k+1)!
```

Por lo tanto, $P_f(k + 1) == f(k + 1)$.

Concluimos por inducción que $\forall n \in \mathbb{N} : P_f(n) == n!$

### Ejemplo: el máximo de una lista

Sea $f : \text{List}[\mathbb{N}] \to \mathbb{N}$ la función que calcula el
máximo de una lista de enteros positivos, no vacía. Y sea $P_f$ el siguiente
programa en Scala:

```scala
def maxLin(l: List[Int]): Int = {
  if (l.tail.isEmpty) l.head
  else math.max(maxLin(l.tail), l.head)
}
```

Demostraremos que:

```math
\forall n \in \mathbb{N} \setminus \{0\} : P_f(\text{List}(a_1, a_2, \ldots, a_n)) == f(\text{List}(a_1, a_2, \ldots, a_n))
```

**Caso base:** $n = 1$

```math
P_f(\text{List}(a_1)) \rightarrow \text{if } \text{List}(a_1).\text{tail.isEmpty then } \text{List}(a_1).\text{head else } \ldots \rightarrow \text{List}(a_1).\text{head} \rightarrow a_1
```

Por otro lado, $f(\text{List}(a_1)) = a_1$. Entonces
$P_f(\text{List}(a_1)) == f(\text{List}(a_1))$.

**Caso de inducción:** $n = k + 1$, $k \geq 1$. Se debe demostrar:

```math
P_f(\text{List}(b_1, b_2, \ldots, b_k)) == f(\text{List}(b_1, b_2, \ldots, b_k)) \rightarrow P_f(\text{List}(a_1, a_2, \ldots, a_{k+1})) == f(\text{List}(a_1, a_2, \ldots, a_{k+1}))
```

Empecemos por calcular qué devuelve $P_f$ usando el modelo de sustitución:

```math
P_f(L) \rightarrow \text{if } L.\text{tail.isEmpty then } L.\text{head else math.max}(P_f(L.\text{tail}), L.\text{head})
```

```math
\rightarrow \text{math.max}(P_f(\text{List}(a_2, \ldots, a_{k+1})), a_1)
```

Sea $b = P_f(\text{List}(a_2, \ldots, a_{k+1}))$; por la hipótesis de
inducción, $b = f(\text{List}(a_2, \ldots, a_{k+1}))$. Hay dos posibilidades:

- Si $\text{math.max}(b, a_1) = b$, entonces $b \geq a_1$ y
 $b == f(\text{List}(a_1, a_2, \ldots, a_{k+1}))$.
- Si $\text{math.max}(b, a_1) = a_1$, entonces $a_1 \geq b$ y
 $a_1 == f(\text{List}(a_1, a_2, \ldots, a_{k+1}))$.

Por lo tanto, $P_f(L) == f(L)$.

Concluimos por inducción que:

```math
\forall n \in \mathbb{N} \setminus \{0\} : P_f(\text{List}(a_1, a_2, \ldots, a_n)) == f(\text{List}(a_1, a_2, \ldots, a_n))
```

## 2. Argumentar la corrección de programas iterativos

Para argumentar la corrección de programas iterativos, se debe formalizar cómo
es la iteración. Esto implica definir:

- Cómo se representa un estado de la iteración, $s$.
- Cuál es el estado inicial, $s_0$.
- Cuál es el estado final (o cómo se reconoce que un estado es final): $s_f$.
- Qué condición (o predicado) cumple todo estado: $\text{Inv}(s)$ (invariante
  de la iteración).
- El mecanismo para pasar de un estado al siguiente: $\text{transformar}(s)$.
  Si $s_i$ es el estado $i$, entonces $\text{transformar}(s_i) = s_{i+1}$.

Un programa iterativo tiene la siguiente forma:

```scala
def Pf(a: A): B = { // Pf recibe a de tipo A, y devuelve f(a) de tipo B
  def Pf_iter(s: Estado): B =
    if (esFinal(s)) respuesta(s) else Pf_iter(transformar(s))
  Pf_iter(s0)
}
```

Demostración de corrección:

- $\text{Inv}(s_0)$: el estado inicial cumple la condición invariante.
- Si $(s_i \neq s_f \land \text{Inv}(s_i)) \rightarrow \text{Inv}(\text{transformar}(s_i))$:
  el nuevo estado cumple la condición invariante si el estado anterior la
  cumplía.
- De lo anterior se concluye $\text{Inv}(s_f)$, es decir, el estado final
  cumple la condición invariante. Luego,
  $\text{Inv}(s_f) \rightarrow \text{respuesta}(s_f) == f(a)$.
- Finalmente, demostrar que siempre se llega al estado final $s_f$. Esto
  implica que
  $P_f(a) == \text{iter}(s_0) == \text{respuesta}(s_f) == f(a)$.

### Ejemplo: factorial iterativo

Considere el siguiente programa iterativo en Scala para calcular la función
factorial:

```scala
def Pf(n: Int): Int = { // Pf recibe n de tipo Int, y devuelve n! de tipo Int
  def Pf_iter(i: Int, n: Int, ac: Int): Int =
    if (i > n) ac else Pf_iter(i + 1, n, i * ac)
  Pf_iter(1, n, 1)
}
```

Este programa implementa el siguiente proceso iterativo:

- Un estado $s = (i, n, ac)$.
- El estado inicial es $s_0 = (1, n, 1)$.
- $(i, n, ac)$ es final si $i > n$, o lo que es lo mismo, si $i = n + 1$.
- La invariante de ciclo es
  $\text{Inv}(i, n, ac) \equiv i \leq n + 1 \land ac = (i-1)!$.
  La invariante de ciclo es una relación que SIEMPRE se cumple en el ciclo.
- $\text{transformar}((i, n, ac)) = (i+1, n, i \ast ac)$.

Ahora, demostramos los puntos mencionados:

**1.** $\text{Inv}(s_0)$: el estado inicial cumple la condición invariante.

```math
s_0 = (1, n, 1) \implies 1 \leq n + 1 \land 1 = 0!
```

**2.** La invariante se mantiene con la transformación de estados,
$(s_i \neq s_f \land \text{Inv}(s_i)) \rightarrow \text{Inv}(\text{transformar}(s_i))$:

1. Primer cambio, $i = i + 1$, lo que implica $ac = ((i+1) - 1)! = i!$.
2. Segundo cambio, $ac = i \ast ac$, entonces $ac = (i - 1)! \ast i = i!$.
3. Como se puede ver en ambos cambios indicados en la transformación, la
   invariante se mantiene.

**3.** $\text{Inv}(s_f) \rightarrow \text{respuesta}(s_f) == f(a)$

```math
(n + 1 \leq n + 1) \land ac = ((n+1)-1)! \rightarrow ac == n!
```

**4.** En cada paso, la componente $i$ del estado incrementa, acercándose a $n+1$.
Después de $n$ iteraciones, se alcanza $n+1$.

Esto implica que $P_f(n) == \text{iter}(1, n, 1) == n!$

### Ejemplo: el máximo de una lista

Se desea calcular el máximo de una lista de enteros positivos, no vacía. Sea
$f : \text{List}[\mathbb{N}] \to \mathbb{N}$ la función que calcula ese valor.
Y sea $P_f$ el siguiente programa en Scala:

```scala
def maxIt(l: List[Int]): Int = {
  def maxAux(max: Int, l: List[Int]): Int = {
    if (l.isEmpty) max
    else maxAux(math.max(max, l.head), l.tail)
  }
  maxAux(l.head, l.tail)
}
```

Este programa implementa el siguiente proceso iterativo:

- Un estado $s = (max, l)$ donde $l = \text{List}(a_i, a_{i+1}, \ldots, a_k)$
  es una cola de $L$.
- El estado inicial es
  $s_0 = (L.\text{head}, L.\text{tail}) = (a_1, \text{List}(a_2, \ldots, a_k))$.
- $s = (max, l)$ es final si $l$ es vacía.
- $\text{Inv}(max, l) \equiv l = \text{List}(a_i, a_{i+1}, \ldots, a_k) \land max = f(\text{List}(a_1, a_2, \ldots, a_{i-1}))$.
- $\text{transformar}((max, l)) = (nmax, l.\text{tail})$ donde $nmax = max$ si
  $max \geq l.\text{head}$, y $nmax = l.\text{head}$ si no.

Demostración de los puntos:

**1.** $\text{Inv}(s_0)$: el estado inicial cumple la condición invariante.

```math
s_0 = (a_1, \text{List}(a_2, \ldots, a_k)) \implies a_1 = f(\text{List}(a_1))
```

**2.** $(s_i \neq s_f \land \text{Inv}(s_i)) \rightarrow \text{Inv}(\text{transformar}(s_i))$

```math
\neg\, l.\text{isEmpty} \land l = \text{List}(a_i, a_{i+1}, \ldots, a_k) \land max = f(\text{List}(a_1, a_2, \ldots, a_{i-1}))
```

```math
\rightarrow l.\text{tail} = \text{List}(a_{i+1}, \ldots, a_k) \land nmax = f(\text{List}(a_1, \ldots, a_i))
```

**3.** $\text{Inv}(s_f) \rightarrow \text{respuesta}(s_f) == f(a)$

```math
\text{Inv}((max, \text{List}())) \rightarrow max = f(\text{List}(a_1, \ldots, a_k))
```

**4.** En cada paso, la lista $l$ se reduce, acercándose a ser vacía. Después de
$k$ iteraciones, $l = \text{List}()$.

Esto implica que $P_f(L) == \text{maxAux}(L.\text{head}, L.\text{tail}) == f(L)$















--------------------------------------------------------------------------------------------------------------------------------
# Corrección de los algoritmos

## 1. Corrección de `detectarDirecto` y `detectarConIndice`

### Propiedad fundamental: Las parejas no candidatas tienen similitud cero

Sea un corpus:

\[
C=\langle d_0,d_1,\ldots,d_{n-1}\rangle
\]

Y sea \(H_k(d_i)\) el conjunto de fragmentos del documento \(d_i\).

Si una pareja \((i,j)\) no aparece en `parejasCandidatas`, significa que ambos documentos no comparten ningún fragmento.

Por lo tanto:

\[
H_k(d_i)\cap H_k(d_j)=\emptyset
\]

### Demostración mediante Jaccard

La similitud de Jaccard se define como:

\[
J(A,B)=\frac{|A\cap B|}{|A\cup B|}
\]

Como no existen fragmentos compartidos:

\[
J(H_k(d_i),H_k(d_j))
=
\frac{0}{|H_k(d_i)\cup H_k(d_j)|}=0
\]

Si ambas huellas están vacías, la especificación también establece que su similitud es cero.

### Consecuencia sobre el ranking

Para cualquier umbral estrictamente positivo:

\[
\tau>0
\]

Las parejas con similitud cero son eliminadas porque no cumplen la condición:

\[
0\geq\tau
\]

Por lo tanto, `detectarDirecto` y `detectarConIndice` producen los mismos resultados para umbrales positivos.

Formalmente:

\[
\forall C,\ k\geq1,\ \tau\in(0,1],\ p\geq0:
\]

\[
detectarDirecto(C,k,\tau,p)
=
detectarConIndice(C,k,\tau,p)
\]

---

## 2. Corrección de `huellasPar` mediante inducción

### Objetivo

Demostrar que la función paralela produce exactamente el mismo resultado que su versión secuencial:

\[
huellasPar(c,k)=huellas(c,k)
\]

La demostración se realiza mediante inducción fuerte sobre el tamaño del vector.

### Caso base

Cuando el tamaño del subvector es menor o igual al corte:

```scala
if (sub.length <= corte)
  huellas(sub, k)
```

Se ejecuta directamente la función secuencial.

Por lo tanto:

\[
construir(sub)=huellas(sub,k)
\]

La propiedad se cumple.

### Paso inductivo

Supongamos que la igualdad se cumple para todos los subvectores de tamaño menor que \(m\).

Para un vector de tamaño \(m\) que supera el corte, se realiza la división:

```scala
val (izq, der) = sub.splitAt(sub.length / 2)
```

Se cumple que:

\[
sub=izq++der
\]

Ambas partes tienen un tamaño menor que \(m\). Por la hipótesis de inducción:

\[
construir(izq)=huellas(izq,k)
\]

\[
construir(der)=huellas(der,k)
\]

Al concatenar los resultados:

\[
\begin{aligned}
construir(izq)++construir(der)
&=huellas(izq,k)++huellas(der,k)\\
&=huellas(sub,k)
\end{aligned}
\]

Por lo tanto, queda demostrada la corrección de `huellasPar`.

---

## 3. Corrección de `similitudesPar` mediante inducción

### Objetivo

Demostrar que la función paralela conserva los resultados de la versión secuencial:

\[
similitudesPar(hs,ps,corte)
=
similitudes(hs,ps)
\]

### Caso base

Cuando el número de parejas es menor o igual al corte:

```scala
if (ps.length <= math.max(1, corte))
  similitudes(hs, ps)
```

Se ejecuta directamente la función secuencial, por lo que la igualdad se cumple.

### Paso inductivo

Supongamos que la propiedad se cumple para todos los vectores de parejas de tamaño menor que \(m\).

Para un vector que supera el corte, se divide en dos partes:

```scala
val (izq, der) = ps.splitAt(ps.length / 2)
```

Se cumple:

\[
ps=izq++der
\]

Por la hipótesis de inducción:

\[
similitudesPar(hs,izq,corte)=similitudes(hs,izq)
\]

\[
similitudesPar(hs,der,corte)=similitudes(hs,der)
\]

Como el cálculo de similitudes utiliza las huellas sin modificarlas, ambas partes pueden procesarse paralelamente.

Al concatenar:

\[
\begin{aligned}
similitudesPar(hs,ps,corte)
&=similitudes(hs,izq)++similitudes(hs,der)\\
&=similitudes(hs,ps)
\end{aligned}
\]

La concatenación conserva el orden original de las parejas.

Por lo tanto, queda demostrada la corrección de `similitudesPar`.

---

## 4. Casos de prueba unitarios

Las pruebas se implementaron en `SimilitudPropiosTest.scala` para verificar diferentes escenarios de funcionamiento.

| Función | Casos verificados |
|---|---|
| `detectarDirecto` | Corpus vacío y unitario, copias exactas, desempates, umbral inclusivo, fragmentos repetidos, similitud cero y corpus aleatorios. |
| `detectarConIndice` | Corpus vacío y unitario, parejas adyacentes, truncado a `p`, documentos disjuntos, eliminación de duplicados y equivalencia con el detector directo. |
| `huellasPar` | Corpus vacío y unitario, 40 documentos, tamaño impar de 27, documentos vacíos, documentos menores que `k` y palabras repetidas. |
| `similitudesPar` | Vector vacío, conservación del orden, cortes 1, 4, 16, 64 y 500, cortes no positivos y huellas vacías. |

Adicionalmente, se verificó la equivalencia entre `detectarDirecto` y `detectarConIndice` mediante 20 instancias aleatorias con umbrales positivos.

---

## 5. Conclusión

Las demostraciones por inducción establecen que las funciones paralelas conservan los resultados de sus versiones secuenciales.

Asimismo, la propiedad del índice invertido demuestra que las parejas sin fragmentos compartidos tienen similitud cero y pueden descartarse cuando el umbral es positivo.

Finalmente, las pruebas unitarias permiten comprobar el comportamiento de los algoritmos ante diferentes tamaños de corpus, valores de corte y casos especiales.