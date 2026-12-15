# Informe de Corrección

## Integrantes

| Nombre completo | Código |
|---|---|
| Jhon Kennedy Isaza Velez | 2559887 |
| Emerson Erney Cuarán Lagos | 2559806 |
| Juan Pablo Pillimue Hurtado | 2477332 |
| Jhon Alex Rodríguez Benítez | 2669388 |

---

## 1. Argumentación de corrección por función

### 1.1 Función `parejas`

**Especificación formal:** Sea $f_{\text{par}} : \mathbb{Z} \to \text{Vector}[\mathbb{N} \times \mathbb{N}]$ definida por:
$$f_{\text{par}}(n) = \langle (i, j) \mid 0 \le i < j < n \rangle$$
ordenada lexicográficamente, con longitud $\frac{n(n-1)}{2}$ si $n \ge 2$ y vector vacío $\langle \rangle$ si $n \le 1$.

**Implementación:**
```scala
def parejas(n: Int): Vector[Pareja] =
  (for {
    i <- 0 until n
    j <- (i + 1) until n
  } yield (i, j)).toVector
```

**Demostración:**
1. **Caso $n \le 1$:** Si $n \le 0$, el rango `0 until n` es vacío y `flatMap` devuelve $\langle \rangle$. Si $n = 1$, el único valor es $i = 0$, cuyo rango interno `1 until 1` es vacío; luego `flatMap` devuelve $\langle \rangle$. En ambos casos coincide con $f_{\text{par}}(n)$.
2. **Caso $n \ge 2$:** Por la traducción del `for ... yield` a `flatMap` y `map`:
   - Para cada $i \in \{0, \dots, n - 1\}$ en orden creciente, se generan exactamente las parejas $(i, j)$ con $j \in \{i + 1, \dots, n - 1\}$ en orden creciente.
   - Toda pareja generada satisface $0 \le i < j < n$, por lo que nunca incluye $(i, i)$ ni duplica pares simétricos $(j, i)$.
   - Recíprocamente, cualquier $(i, j)$ con $0 \le i < j < n$ aparece exactamente cuando el generador externo toma el valor $i$ y el interno toma $j$.
   - **Cardinalidad:** Para cada $i$, el rango interno tiene $(n - 1) - i$ elementos. Por tanto:
     $$|\texttt{parejas}(n)| = \sum_{i=0}^{n-1} (n - 1 - i) = \sum_{m=0}^{n-1} m = \frac{n(n - 1)}{2}.$$
   - **Orden:** Como $i$ crece externamente y $j$ crece internamente, para cualesquiera dos posiciones $a < b$ en el vector resultante con parejas $(i_a, j_a)$ y $(i_b, j_b)$, se cumple $(i_a < i_b) \lor (i_a = i_b \land j_a < j_b)$, que es exactamente el orden lexicográfico.

Por tanto, $\forall n \in \mathbb{Z}:\; \texttt{parejas}(n) = f_{\text{par}}(n)$. $\blacksquare$

---

### 1.2 Función `similitudes`

**Especificación formal:** Dado un vector de huellas $H = \langle H_0, \dots, H_{n-1} \rangle$ y un vector de parejas válidas $P = \langle (i_0, j_0), \dots, (i_{m-1}, j_{m-1}) \rangle$ con $0 \le i_r, j_r < n$:
$$f_{\text{sim}}(H, P) = \langle (i_r, j_r, J(H_{i_r}, H_{j_r})) \mid 0 \le r < m \rangle.$$

**Implementación:**
```scala
def similitudes(hs: Vector[Huella], ps: Vector[Pareja]): Vector[Medicion] =
  ps.map { case (i, j) => (i, j, jaccard(hs(i), hs(j))) }
```

**Demostración:**
Por la semántica de la función de alto orden `map` sobre un `Vector` de longitud $m$:
1. $|\texttt{similitudes}(H, P)| = |P| = m$. En particular, si $P = \langle \rangle$, devuelve $\langle \rangle$.
2. Para cada índice $0 \le r < m$, el elemento en la posición $r$ es el resultado de aplicar la función anónima a $P(r) = (i_r, j_r)$, es decir, $(i_r, j_r, \texttt{jaccard}(H(i_r), H(j_r)))$.
3. Asumiendo la corrección de `jaccard` ($\texttt{jaccard}(A, B) = J(A, B)$, incluso cuando $A = \emptyset$ o $B = \emptyset$, caso en el cual devuelve $0{,}0$), se obtiene:
   $$\texttt{similitudes}(H, P)(r) = (i_r, j_r, J(H_{i_r}, H_{j_r})) = f_{\text{sim}}(H, P)(r).$$
4. El orden de las parejas en $P$ se preserva intacto.

Por tanto, $\texttt{similitudes}(H, P) = f_{\text{sim}}(H, P)$. $\blacksquare$

---

### 1.3 Función `indiceInvertido`

**Especificación formal:** Dado $H = \langle H_0, \dots, H_{n-1} \rangle$, el índice invertido es el mapa $I_k(C) : \text{Fragmento} \rightharpoonup \mathcal{P}(\{0, \dots, n-1\})$ tal que:
$$\forall g \in \text{Fragmento}:\quad \big(g \in \text{dom}(I_k(C)) \iff \exists i \in \{0, \dots, n-1\} : g \in H_i\big)$$
y para todo $g \in \text{dom}(I_k(C))$:
$$I_k(C)[g] = \{ i \in \{0, \dots, n-1\} \mid g \in H_i \}.$$
Equivalentemente, la propiedad fundamental de equivalencia es:
$$\forall g,\; \forall i \in \{0, \dots, n-1\}:\quad g \in H_i \iff i \in I_k(C).\text{getOrElse}(g, \emptyset).$$

**Implementación:**
```scala
def indiceInvertido(hs: Vector[Huella]): Indice =
  hs.indices.foldLeft(Map.empty[Fragmento, Set[Int]]) { (mapa, i) =>
    hs(i).foldLeft(mapa) { (acc, frag) =>
      val docs = acc.getOrElse(frag, Set.empty[Int]) + i
      acc.updated(frag, docs)
    }
  }
```

**Demostración mediante estado, invariante y transformación:**
El `foldLeft` externo implementa un proceso iterativo sobre los índices $0, 1, \dots, n - 1$:

- **Estado:** $s = (r, M)$, donde $r \in \{0, \dots, n\}$ es la cantidad de documentos ya procesados y $M : \text{Indice}$ es el mapa acumulado.
- **Estado inicial:** $s_0 = (0, \emptyset)$.
- **Condición de finalización:** $r = n$.
- **Invariante $\text{Inv}(r, M)$:**
  $$0 \le r \le n \;\land\; \forall g \in \text{Fragmento}:\; M.\text{getOrElse}(g, \emptyset) = \{ i \in \{0, \dots, r-1\} \mid g \in H_i \}$$
  y ninguna clave en $M$ mapea al conjunto vacío ($\forall g \in \text{dom}(M): M[g] \neq \emptyset$).
- **Transformación:** $\text{transformar}(r, M) = (r + 1, M')$, donde $M'$ es el resultado del `foldLeft` interno que agrega el índice $r$ a `acc.getOrElse(frag, Set.empty) + r` para cada `frag` $\in H_r$.

Verificación de las cuatro condiciones:
1. **$\text{Inv}(s_0)$:** Para $r = 0$, el conjunto $\{0, \dots, -1\} = \emptyset$ y $M = \emptyset$, por lo que $\forall g:\; M.\text{getOrElse}(g, \emptyset) = \emptyset$ y $\text{dom}(M) = \emptyset$. Se cumple trivialmente.
2. **Preservación $(\text{Inv}(r, M) \land r < n) \implies \text{Inv}(r+1, M')$:**
   Al recorrer cada $g \in H_r$ en el `foldLeft` interno (que visita cada elemento del conjunto $H_r$ exactamente una vez):
   - Si $g \in H_r$, la actualización produce $M'[g] = M.\text{getOrElse}(g, \emptyset) \cup \{r\} = \{i < r \mid g \in H_i\} \cup \{r\} = \{i < r + 1 \mid g \in H_i\}$, que además es no vacío porque contiene a $r$.
   - Si $g \notin H_r$, la entrada para $g$ no se modifica, luego $M'.\text{getOrElse}(g, \emptyset) = \{i < r \mid g \in H_i\} = \{i < r + 1 \mid g \in H_i\}$.
   Por tanto, $\text{Inv}(r + 1, M')$ se mantiene.
3. **Al terminar ($\text{Inv}(s_f) \implies \text{respuesta} = I_k(C)$):** Cuando $r = n$, la invariante garantiza directamente:
   $$\forall g:\quad M.\text{getOrElse}(g, \emptyset) = \{i \in \{0, \dots, n-1\} \mid g \in H_i\},$$
   y las claves de $M$ son exactamente los fragmentos que aparecen en al menos una huella.
4. **Terminación:** En cada iteración externa $r$ aumenta en $1$ desde $0$ hasta $n$ (finito), y cada iteración interna recorre el conjunto finito $H_r$. El algoritmo siempre termina en $r = n$.

**Observación sobre independencia de orden (puente con la versión paralela):** Como cada entrada $I[g]$ es la unión de conjuntos unitarios $\bigcup_{i : g \in H_i} \{i\}$ y la unión de conjuntos $(\cup)$ es **asociativa y conmutativa**, el mapa final no depende del orden en que se recorran las huellas ni de cómo se particione el corpus al paralelizar. $\blacksquare$

---

### 1.4 Función `parejasCandidatas`

**Especificación formal:** Dado un índice invertido $I$, devolver el vector ordenado lexicográficamente y sin duplicados del conjunto:
$$C(I) = \{ (i, j) \in \mathbb{N} \times \mathbb{N} \mid i < j \;\land\; \exists g \in \text{dom}(I) : \{i, j\} \subseteq I[g] \}.$$

**Implementación:**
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

**Demostración:**
Sean $D_1, D_2, \dots, D_m$ los conjuntos de documentos en `idx.values`.
- **Estado del `foldLeft`:** $(r, S)$ con $0 \le r \le m$ y $S \subseteq \mathbb{N} \times \mathbb{N}$.
- **Invariante $\text{Inv}(r, S)$:**
  $$S = \bigcup_{q=1}^{r} \{ (i, j) \mid i < j \land \{i, j\} \subseteq D_q \}.$$
- **Estado inicial ($r = 0, S = \emptyset$):** La unión vacía es $\emptyset$; cumple $\text{Inv}(0, \emptyset)$.
- **Paso de transformación ($r \to r + 1$):**
  - Si $|D_{r+1}| < 2$, no existen $i, j \in D_{r+1}$ distintos con $i < j$, luego el aporte de $D_{r+1}$ es $\emptyset$ y $S' = S \cup \emptyset = S$ conserva la invariante.
  - Si $|D_{r+1}| \ge 2$, como $D_{r+1}$ es un `Set[Int]`, sus elementos son todos distintos. Al convertirlo en `ordenados = D_{r+1}.toVector.sorted`, se cumple $\text{ordenados}(0) < \text{ordenados}(1) < \dots < \text{ordenados}(|D_{r+1}| - 1)$. Entonces la comprensión genera exactamente todas las parejas $(i, j)$ con $i < j$ y $\{i, j\} \subseteq D_{r+1}$. La unión de conjuntos `acc ++ nuevos` elimina cualquier pareja repetida que ya hubiera sido producida por otro fragmento.
- **Al terminar ($r = m$):** `conjParejas` es exactamente el conjunto $C(I)$, sin duplicados y con $i < j$ en todos sus elementos.
- **Salida final:** `conjParejas.toVector.sorted` convierte el conjunto en `Vector` y aplica el orden lexicográfico estándar de tuplas `(Int, Int)` en Scala, produciendo un resultado único y determinista. $\blacksquare$

---

### 1.5 Función `ranking`

**Especificación formal:** Dado un vector de mediciones $S$, un umbral $\tau \in [0, 1]$ y un tope $p \in \mathbb{Z}$, devolver el prefijo de a lo sumo $\max(0, p)$ elementos del subconjunto:
$$F = \{ (i, j, s) \in S \mid s \ge \tau \}$$
ordenado de mayor a menor similitud $s$, rompiendo empates por $i$ ascendente y luego por $j$ ascendente.

**Implementación:**
```scala
def ranking(ss: Vector[Medicion], umbral: Double, p: Int): Vector[Medicion] =
  ss.filter(_._3 >= umbral)
    .sortBy { case (i, j, sim) => (-sim, i, j) }
    .take(p)
```

**Demostración:**
1. **Filtrado exacto:** `ss.filter(_._3 >= umbral)` conserva una medición $(i, j, s)$ si y solo si $s \ge \tau$, incluyendo el borde exacto $s = \tau$.
2. **Ordenamiento determinista:** La función clave $\phi(i, j, s) = (-s, i, j)$ induce una relación de orden total sobre tuplas distintas:
   $$(-s_1, i_1, j_1) < (-s_2, i_2, j_2) \iff (s_1 > s_2) \lor (s_1 = s_2 \land i_1 < i_2) \lor (s_1 = s_2 \land i_1 = i_2 \land j_1 < j_2).$$
   Como todas las parejas válidas $(i, j)$ provenientes de `parejas` o `parejasCandidatas` son únicas, $\phi$ es **inyectiva** sobre $F$: el orden resultante es único e independiente del orden en que ingresaron las mediciones en `ss` (requisito crítico para que las versiones secuencial y paralela coincidan exactamente).
3. **Truncamiento seguro:** `.take(p)` devuelve los primeros $\min(|F|, \max(0, p))$ elementos del vector ordenado. Si $F = \emptyset$ o $p \le 0$, retorna `Vector()`.

Por tanto, `ranking` satisface completamente su especificación. $\blacksquare$

---

## 2. Propiedad Obligatoria 2: Equivalencia entre `detectarDirecto` y `detectarConIndice`

Esta propiedad sostiene la validez de toda la optimización mediante índice invertido.

### Teorema 2.1 (Similitud nula de parejas no candidatas)

> Sea $C = \langle d_0, \dots, d_{n-1} \rangle$ un corpus, $k \ge 1$, $H_i = H_k(d_i)$ para cada $0 \le i < n$, y $I = I_k(C)$ su índice invertido. Si una pareja $(i, j)$ con $0 \le i < j < n$ **no es candidata** (es decir, $(i, j) \notin C(I)$), entonces:
> $$J(H_i, H_j) = 0.$$

**Demostración (por contradicción):**
Supongamos que $(i, j)$ con $0 \le i < j < n$ no es candidata, pero $J(H_i, H_j) > 0$.
1. Por definición del índice de Jaccard:
   $$J(H_i, H_j) = \begin{cases} 0 & \text{si } H_i \cup H_j = \emptyset \\ \dfrac{|H_i \cap H_j|}{|H_i \cup H_j|} & \text{en caso contrario.} \end{cases}$$
2. Como $J(H_i, H_j) > 0$, necesariamente $H_i \cup H_j \neq \emptyset$ y $|H_i \cap H_j| \ge 1$.
3. Luego existe al menos un fragmento $g$ tal que $g \in H_i \cap H_j$, es decir, $g \in H_i$ y $g \in H_j$.
4. Por la corrección demostrada de `indiceInvertido` (Sección 1.3), $g \in H_i \implies i \in I[g]$ y $g \in H_j \implies j \in I[g]$; por lo tanto $\{i, j\} \subseteq I[g]$.
5. Por la corrección demostrada de `parejasCandidatas` (Sección 1.4), al existir $g \in \text{dom}(I)$ con $\{i, j\} \subseteq I[g]$ y $i < j$, se cumple $(i, j) \in C(I)$, lo cual contradice que $(i, j)$ no sea candidata.

En consecuencia, toda pareja no candidata cumple $J(H_i, H_j) = 0$. $\blacksquare$

### Teorema 2.2 (Igualdad de rankings para umbral positivo)

> Para todo corpus $C$, tamaño de fragmento $k \ge 1$, umbral **$\tau > 0$** y tope $p \ge 1$:
> $$\texttt{detectarDirecto}(C, k, \tau, p) = \texttt{detectarConIndice}(C, k, \tau, p).$$

**Demostración:**
Sea $H = \texttt{huellas}(C, k)$, $P_{\text{all}} = \texttt{parejas}(|C|)$ y $P_{\text{cand}} = \texttt{parejasCandidatas}(\texttt{indiceInvertido}(H))$.
1. Toda pareja en $P_{\text{cand}}$ cumple $0 \le i < j < |C|$, luego como conjuntos se tiene $P_{\text{cand}} \subseteq P_{\text{all}}$.
2. Sea $M_{\text{all}} = \texttt{similitudes}(H, P_{\text{all}})$ y $M_{\text{cand}} = \texttt{similitudes}(H, P_{\text{cand}})$. Como `similitudes` evalúa la misma función determinista `jaccard(H(i), H(j))` para cada pareja, el subconjunto de mediciones que supera el umbral $\tau$ es:
   $$F_{\text{all}} = \{ (i, j, J(H_i, H_j)) \mid (i, j) \in P_{\text{all}} \land J(H_i, H_j) \ge \tau \},$$
   $$F_{\text{cand}} = \{ (i, j, J(H_i, H_j)) \mid (i, j) \in P_{\text{cand}} \land J(H_i, H_j) \ge \tau \}.$$
3. Evidentemente $F_{\text{cand}} \subseteq F_{\text{all}}$ porque $P_{\text{cand}} \subseteq P_{\text{all}}$.
4. Recíprocamente, sea $(i, j, s) \in F_{\text{all}}$. Entonces $s = J(H_i, H_j) \ge \tau > 0$. Por la contrapositiva del **Teorema 2.1**, $J(H_i, H_j) > 0 \implies (i, j) \in P_{\text{cand}}$. Por tanto, $(i, j, s) \in F_{\text{cand}}$, lo que demuestra $F_{\text{all}} = F_{\text{cand}}$.
5. Finalmente, ambas funciones aplican `ranking(_, umbral, p)`. Dado que `ranking` ordena mediante la clave total e inyectiva $(-s, i, j)$ y toma los primeros $p$ elementos, al recibir el mismo conjunto de mediciones filtradas ($F_{\text{all}} = F_{\text{cand}}$) producen exactamente el mismo `Vector[Medicion]`.

> **Nota sobre el caso frontera $\tau = 0$:** Cuando $\tau = 0$, la desigualdad $s \ge 0$ es satisfecha también por parejas no candidatas (cuya similitud es $0$). Por ello, `detectarDirecto` incluye las parejas con similitud $0$, mientras que `detectarConIndice` las descarta de entrada al no estar en $P_{\text{cand}}$. Por eso la condición $\tau > 0$ en el teorema es necesaria y ajustada. $\blacksquare$

---

## 3. Casos de prueba propios implementados (25 pruebas en `SimilitudPropiosTest.scala`)

Todas las pruebas se ejecutan automáticamente mediante `./gradlew test` y son distintas de las pruebas de contrato y de los ejemplos 1 y 2 del enunciado:

| Función | Casos propios implementados | Propiedades verificadas |
|---|---|---|
| `parejas` | `parejas 1` a `parejas 5` | Casos borde $n \in \{0, 1, -3\}$, $n = 2$, orden lexicográfico en $n = 4$, invariante $0 \le i < j < n$ y cardinalidad $\frac{n(n-1)}{2}$ en $n = 20$, ausencia de duplicados en $n = 12$. |
| `similitudes` | `similitudes 1` a `similitudes 5` | Vector de parejas vacío, preservación exacta del orden de `ps`, subconjunto de candidatas, huellas vacías sin `NaN`, rango acotado $[0.0, 1.0]$ en corpus aleatorio. |
| `indiceInvertido` | `indiceInvertido 1` a `indiceInvertido 5` | Vector vacío, documentos con huellas vacías, fragmento común a todo el corpus, huellas disjuntas (conjuntos unitarios), invariante $g \in H_i \iff i \in I[g]$ en corpus aleatorio. |
| `parejasCandidatas` | `parejasCandidatas 1` a `parejasCandidatas 5` | Índice vacío, fragmentos en un solo documento, deduplicación de múltiples fragmentos compartidos, 4 documentos compartiendo un fragmento ($\binom{4}{2} = 6$ parejas), combinación disjunta y solapada en orden lexicográfico. |
| `ranking` | `ranking 1` a `ranking 5` | Borde inclusivo $\ge \tau$, desempate determinista por $(i, j)$ e invarianza ante `ms.reverse`, truncamiento a $p$, resultado vacío si nadie alcanza $\tau$ o $p \le 0$, entrada vacía. |
