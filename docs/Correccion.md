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
---
## Cota superior de la cardinalidad de la huella

> **Teorema 1.** Sea $d = \langle id, ts \rangle$ un documento con $ts = \langle w_0, w_1, \dots, w_{t-1} \rangle$ ($\vert{}ts\vert{} = t$) y sea $k \in \mathbb{Z}^+$ con $1 \le k \le t$. Entonces:
> $$\vert{}H_k(d)\vert{} \le t - k + 1$$
> con igualdad $\vert{}H_k(d)\vert{} = t - k + 1$ si y solo si todos los fragmentos $g_i$ de $d$ son distintos entre sí (es decir, $d$ no repite ningún fragmento).

### Demostración

Por definición, la secuencia de fragmentos generada sobre $ts$ es:
$$G_k(d) = \langle g_0, g_1, \dots, g_{t-k} \rangle$$
donde cada fragmento $g_i = \langle w_i, w_{i+1}, \dots, w_{i+k-1} \rangle$ está indexado por una posición inicial $i \in I = \{0, 1, \dots, t - k\}$. El número total de posiciones válidas en $I$ es:
$$\vert{}I\vert{} = (t - k) - 0 + 1 = t - k + 1$$

Definimos la función sobreyectiva $\phi : I \to H_k(d)$ dada por $\phi(i) = g_i$. Por definición de conjunto imagen (o principio del palomar en teoría de conjuntos finitos), la cardinalidad del conjunto imagen nunca excede la cardinalidad del dominio:
$$\vert{}H_k(d)\vert{} = \vert{}\phi(I)\vert{} \le \vert{}I\vert{} = t - k + 1$$

Para la condición de igualdad:
* **($\Rightarrow$)** Si $\vert{}H_k(d)\vert{} = t - k + 1 = \vert{}I\vert{}$, como $\phi$ es una función sobreyectiva entre dos conjuntos finitos de igual cardinalidad, $\phi$ es necesariamente inyectiva:
  $$\forall i, j \in I : i \neq j \implies g_i \neq g_j$$
  Por lo tanto, ningún fragmento se repite en $d$.
* **($\Leftarrow$)** Recíprocamente, si $d$ no repite ningún fragmento, entonces $\forall i \neq j \in I, g_i \neq g_j$, lo cual significa que $\phi$ es inyectiva y, al ser sobreyectiva sobre $H_k(d)$, constituye una biyección. En consecuencia, $\vert{}H_k(d)\vert{} = \vert{}I\vert{} = t - k + 1$. $\blacksquare$

*(Nota: Para $t < k$, $I = \emptyset \implies \vert{}H_k(d)\vert{} = 0$, mientras que para $k \ge 1$ la implementación `fragmentos(ts, k)` retorna `Vector()`, cumpliendo $0 \le 0$).*

---

## Equivalencia de rankings entre búsqueda directa e índice invertido

> **Teorema 2.** Sea $C = \langle d_0, \dots, d_{n-1} \rangle$ un corpus y sean $H_k(d_0), \dots, H_k(d_{n-1})$ sus huellas. Si una pareja $(i, j)$ con $0 \le i < j < n$ no es candidata según el índice invertido $I_k(C)$, entonces $J(H_k(d_i), H_k(d_j)) = 0$. En consecuencia, para todo umbral $\tau > 0$ y tope $p \ge 1$:
> $$\text{detectarDirecto}(C, k, \tau, p) == \text{detectarConIndice}(C, k, \tau, p)$$

### Demostración

Por definición del índice invertido:
$$I_k(C) = \{ g \mapsto \{ m \mid g \in H_k(d_m) \} \}$$

Una pareja $(i, j)$ con $i < j$ es candidata si y solo si:
$$\exists g : \{i, j\} \subseteq I_k(C)[g] \iff \exists g : (g \in H_k(d_i) \land g \in H_k(d_j)) \iff H_k(d_i) \cap H_k(d_j) \neq \emptyset$$

Por contraposición lógica, si $(i, j)$ no es candidata, entonces:
$$\neg (\exists g : \{i, j\} \subseteq I_k(C)[g]) \iff H_k(d_i) \cap H_k(d_j) = \emptyset \implies \vert{}H_k(d_i) \cap H_k(d_j)\vert{} = 0$$

Sustituyendo en la definición del Índice de Jaccard:
$$J(H_k(d_i), H_k(d_j)) = \frac{\vert{}H_k(d_i) \cap H_k(d_j)\vert{}}{\vert{}H_k(d_i) \cup H_k(d_j)\vert{}} = \frac{0}{\vert{}H_k(d_i) \cup H_k(d_j)\vert{}} = 0$$

Ahora, sea $P_{\text{all}} = \{ (i, j) \mid 0 \le i < j < n \}$ el conjunto de todas las parejas evaluadas por `detectarDirecto` y $P_{\text{cand}} \subseteq P_{\text{all}}$ el subconjunto de parejas candidatas evaluadas por `detectarConIndice`. Todo elemento en la diferencia $P_{\text{all}} \setminus P_{\text{cand}}$ posee similitud $0$.

Dado que el filtro de ranking exige la condición estricta $\text{sim} \ge \tau$ con $\tau > 0$:
$$\forall (i, j) \in P_{\text{all}} \setminus P_{\text{cand}} : J(H_k(d_i), H_k(d_j)) = 0 < \tau$$

Por tanto, el subconjunto de mediciones que superan el umbral $\tau > 0$ es idéntico en ambas funciones. Como `ranking` ordena de forma determinista mediante la clave total `(-sim, i, j)` y toma los primeros $p$ elementos, ambas funciones producen exactamente el mismo resultado. $\blacksquare$

```mermaid
graph LR
    A["Todas las parejas P_all<br/>n(n-1)/2"] --> B["Parejas Candidatas P_cand<br/>H_k(d_i) ∩ H_k(d_j) ≠ ∅"]
    A --> C["Parejas Descartadas<br/>H_k(d_i) ∩ H_k(d_j) = ∅"]
    C --> D["J = 0 < τ (para todo τ > 0)<br/>Filtradas en ranking"]
    B --> E["Filtro sim ≥ τ y orden (-sim, i, j)"]
    D -.->|"No aportan elementos"| E
    E --> F["Ranking R idéntico"]
```

---

## Corrección de `indiceInvertido` (Versión Secuencial)

La función `indiceInvertido` se implementa mediante dos ciclos iterativos anidados expresados con `foldLeft`:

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

---

def indiceInvertido(hs: Vector[Huella]): Indice =
  hs.indices.foldLeft(Map.empty[Fragmento, Set[Int]]) { (mapa, i) =>
    hs(i).foldLeft(mapa) { (acc, frag) =>
      val docs = acc.getOrElse(frag, Set.empty[Int]) + i
      acc.updated(frag, docs)
    }
  }
```

### Formalización Iterativa

Sea $hs = \langle H_0, H_1, \dots, H_{n-1} \rangle$ el vector de huellas de longitud $n$. Definimos la función especificación matemática:
$$f(hs) = \{ g \mapsto \{ m \in \{0, \dots, n-1\} \mid g \in H_m \} \}$$

Modelamos la ejecución como un proceso iterativo externo sobre el índice de documento $i \in \{0, \dots, n\}$:
* **Estado:** $s = (i, \text{mapa})$, donde $0 \le i \le n$ y $\text{mapa} : \text{Indice}$.
* **Estado inicial:** $s_0 = (0, \emptyset)$.
* **Estado final:** $s_f = (n, \text{mapa}_f)$ (cuando se agota el rango `0 until n`).
* **Invariante de ciclo $\text{Inv}(i, \text{mapa})$:**
  $$\text{Inv}(i, \text{mapa}) \equiv (0 \le i \le n) \land \forall g : \text{mapa}.\text{getOrElse}(g, \emptyset) = \{ m \in \{0, \dots, i-1\} \mid g \in H_m \}$$

### Demostración de Corrección

1. **Invariante en el estado inicial ($\text{Inv}(s_0)$):**
   Para $i = 0$ y $\text{mapa} = \emptyset$, el rango $\{0, \dots, -1\} = \emptyset$. Para todo fragmento $g$, $\emptyset.\text{getOrElse}(g, \emptyset) = \emptyset = \{ m \in \emptyset \mid g \in H_m \}$. Se cumple $\text{Inv}(s_0)$.

2. **Preservación de la invariante ($\text{Inv}(s_i) \implies \text{Inv}(s_{i+1})$):**
   Supóngase que $\text{Inv}(i, \text{mapa})$ se cumple antes de procesar el documento $i < n$. El ciclo interno `hs(i).foldLeft(mapa)` recorre cada fragmento $g \in H_i$ exactamente una vez (por ser $H_i$ un conjunto `Set[Fragmento]`) y actualiza:
   $$\text{acc}' = \text{acc}.\text{updated}(g, \; \text{acc}.\text{getOrElse}(g, \emptyset) \cup \{i\})$$
  * Si $g \in H_i$, se añade el índice $i$ al conjunto asociado a $g$, pasando de $\{ m < i \mid g \in H_m \}$ a $\{ m \le i \mid g \in H_m \}$.
  * Si $g \notin H_i$, el conjunto asociado a $g$ no se altera, manteniendo $\{ m \le i \mid g \in H_m \}$.

   Al terminar el recorrido finito de $H_i$, se alcanza el estado $s_{i+1} = (i + 1, \text{mapa}')$ que satisface $\text{Inv}(i+1, \text{mapa}')$.

3. **Conclusión en el estado final ($\text{Inv}(s_f) \implies \text{respuesta}(s_f) == f(hs)$):**
   Al finalizar las $n$ iteraciones ($i = n$), la invariante garantiza:
   $$\forall g : \text{mapa}_f.\text{getOrElse}(g, \emptyset) = \{ m \in \{0, \dots, n-1\} \mid g \in H_m \} = f(hs)[g]$$
   Dado que solo se insertan claves $g$ que pertenecen al menos a un $H_m$, no existen claves con conjuntos vacíos en $\text{mapa}_f$.

4. **Terminación:**
   Tanto `hs.indices` ($n$ elementos) como cada huella $H_i$ (finita por el Teorema 1) son colecciones finitas, garantizando la terminación en exactamente $\sum_{i=0}^{n-1} \vert{}H_i\vert{}$ pasos internos. Por tanto, `indiceInvertido` es correcta. $\blacksquare$

---

## Corrección de la Versión Paralela

Para demostrar la corrección de la versión paralela, probamos que cada función paralela es extensionalmente equivalente a su contraparte secuencial (referencialmente transparente y libre de condiciones de carrera gracias a estructuras inmutables).

### Corrección de `fusionar`

```scala
def fusionar(i1: Indice, i2: Indice): Indice = {
  val (mayor, menor) = if (i1.size >= i2.size) (i1, i2) else (i2, i1)
  menor.foldLeft(mayor) { case (acc, (frag, docs)) =>
    acc.updated(frag, acc.getOrElse(frag, Set.empty[Int]) ++ docs)
  }
}
```

* **Especificación matemática:**
  $$f_{\text{merge}}(I_1, I_2) = \{ g \mapsto I_1.\text{getOrElse}(g, \emptyset) \cup I_2.\text{getOrElse}(g, \emptyset) \mid g \in \text{dom}(I_1) \cup \text{dom}(I_2) \}$$
* **Demostración iterativa:**
  Por la conmutatividad de la unión de conjuntos ($A \cup B = B \cup A$), elegir `(mayor, menor)` es equivalente a fusionar cualquier par $(A, B)$ donde $A = \text{mayor}$ y $B = \text{menor}$.
  * **Estado:** $s = (R, \text{acc})$, donde $R \subseteq B$ son las parejas pendientes de procesar y $\text{acc}$ es el mapa acumulado.
  * **Estado inicial:** $s_0 = (B, A)$.
  * **Invariante $\text{Inv}(R, \text{acc})$:**
    $$\forall g : \text{acc}.\text{getOrElse}(g, \emptyset) = A.\text{getOrElse}(g, \emptyset) \cup (B \setminus R).\text{getOrElse}(g, \emptyset)$$
  * **Paso iterativo:** Al extraer $(g_0, D_0) \in R$, el nuevo acumulador asigna a $g_0$ el valor $\text{acc}.\text{getOrElse}(g_0, \emptyset) \cup D_0$, incorporando $g_0$ a $B \setminus R'$.
  * **Estado final ($R = \emptyset$):** $\text{acc}_f[g] = A.\text{getOrElse}(g, \emptyset) \cup B.\text{getOrElse}(g, \emptyset) = f_{\text{merge}}(I_1, I_2)[g]$. Como $B$ es finito, el ciclo termina. $\blacksquare$

### Corrección de `indiceInvertidoPar`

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

Demostramos por inducción fuerte sobre la longitud $m = \vert{}\text{sub}\vert{}$ que $\forall \text{sub} \in \text{Vector}[\text{Huella}] : \text{construir}(\text{sub}) == \text{indiceInvertido}(\text{sub})$.

* **Caso base ($m \le \text{corte}$):**
  Por definición de `construir`, cuando $\vert{}\text{sub}\vert{} \le \text{corte}$ se retorna directamente `indiceInvertido(sub)`. La igualdad se cumple trivialmente.
* **Paso inductivo ($m > \text{corte}$):**
  * **Hipótesis de Inducción (HI):** Para todo subvector $v$ con $\vert{}v\vert{} < m$, se cumple $\text{construir}(v) == \text{indiceInvertido}(v)$.
  * Como $m > \text{corte} \ge 16$, entonces $\text{mitad} = \lfloor m/2 \rfloor \ge 8$, por lo que $\vert{}\text{izq}\vert{} = \text{mitad} < m$ y $\vert{}\text{der}\vert{} = m - \text{mitad} < m$.
  * Dado que `izq` y `der` son estructuras inmutables y `construir` es pura, la ejecución concurrente `parallel(construir(izq), construir(der))` no presenta efectos secundarios ni interferencias de memoria (Prokopec, Cap. 4), retornando el mismo par que su evaluación secuencial.
  * Aplicando la HI sobre ambas mitades:
    1. $\text{idxIzq} = \text{indiceInvertido}(\text{izq}) = \{ g \mapsto \{ r \in [0, \text{mitad}-1] \mid g \in \text{sub}(r) \} \}$.
    2. $\text{idxDer} = \text{indiceInvertido}(\text{der}) = \{ g \mapsto \{ r \in [0, m - \text{mitad} - 1] \mid g \in \text{sub}(\text{mitad} + r) \} \}$.
  * Al aplicar el desplazamiento `docs.map(_ + mitad)` sobre `idxDer`, sustituimos $j = r + \text{mitad}$:
    $$\text{idxDerDesplazado} = \{ g \mapsto \{ j \in [\text{mitad}, m - 1] \mid g \in \text{sub}(j) \} \}$$
  * Finalmente, por la corrección demostrada de `fusionar`, para todo fragmento $g$:
    $$\begin{aligned} \text{fusionar}(\text{idxIzq}, \text{idxDerDesplazado})[g] &= \{ j \in [0, \text{mitad}-1] \mid g \in \text{sub}(j) \} \cup \{ j \in [\text{mitad}, m - 1] \mid g \in \text{sub}(j) \} \\  &= \{ j \in [0, m - 1] \mid g \in \text{sub}(j) \} \\  &= \text{indiceInvertido}(\text{sub})[g] \end{aligned}$$

Por inducción fuerte, `indiceInvertidoPar(hs) == indiceInvertido(hs)`.

```mermaid
graph TD
    Sub["sub[0 .. m-1]"] --> Split["splitAt(mitad)"]
    Split --> Izq["izq = sub[0 .. mitad-1]<br/>Índices locales: 0 .. mitad-1"]
    Split --> Der["der = sub[mitad .. m-1]<br/>Índices locales: 0 .. m-mitad-1"]
    Izq --> HI1["HI: indiceInvertido(izq)"]
    Der --> HI2["HI: indiceInvertido(der)"]
    HI2 --> Shift["Desplazamiento (+ mitad)<br/>Índices globales: mitad .. m-1"]
    HI1 --> Merge["fusionar(idxIzq, idxDerDesplazado)"]
    Shift --> Merge
    Merge --> Res["indiceInvertido(sub)<br/>Índices globales: 0 .. m-1"]
```

### Corrección de `detectarDirectoPar` y `detectarConIndicePar`

La corrección de las funciones de alto nivel se deduce por composición ecuacional de funciones puras:

1. **Lemas auxiliares de preservación de orden (Inducción estructural sobre vectores):**
  * `huellasPar(c, k) == huellas(c, k)`:
    * **Base ($|c| \le \text{corte}$):** Retorna `huellas(c, k)`.
    * **Inducción:** Si $c = \text{izq} \mathbin{+\!+} \text{der}$, por HI `construir(izq) == huellas(izq, k)` y `construir(der) == huellas(der, k)`. Dado que `map` es un homomorfismo respecto a la concatenación de vectores ($\text{map}(f, A \mathbin{+\!+} B) == \text{map}(f, A) \mathbin{+\!+} \text{map}(f, B)$), se cumple `hIzq ++ hDer == huellas(c, k)`.
  * `similitudesPar(hs, ps, corte) == similitudes(hs, ps)`:
    * **Base ($|ps| \le \max(1, \text{corte})$):** Retorna `similitudes(hs, ps)`.
    * **Inducción:** Si $ps = \text{izq} \mathbin{+\!+} \text{der}$, por HI ambas mitades producen `similitudes(hs, izq)` y `similitudes(hs, der)`. Por distributividad de `map` sobre `++`, la concatenación `mIzq ++ mDer` preserva exactamente el orden original de `ps`, igualando a `similitudes(hs, ps)`.

2. **Sustitución ecuacional en `detectarDirectoPar`:**
   $$\begin{aligned}
   \text{detectarDirectoPar}(c, k, \tau, p, \text{corte}) &= \text{ranking}(\text{similitudesPar}(\text{huellasPar}(c, k), \text{parejas}(|c|), \text{corte}), \tau, p) \\
   &= \text{ranking}(\text{similitudes}(\text{huellas}(c, k), \text{parejas}(|c|)), \tau, p) \\
   &= \text{detectarDirecto}(c, k, \tau, p) \quad \blacksquare
   \end{aligned}$$

3. **Sustitución ecuacional en `detectarConIndicePar`:**
   $$\begin{aligned}
   \text{detectarConIndicePar}(c, k, \tau, p, \text{corte}) &= \text{ranking}(\text{similitudesPar}(\text{huellasPar}(c, k), \text{parejasCandidatas}(\text{indiceInvertidoPar}(\text{huellasPar}(c, k))), \text{corte}), \tau, p) \\
   &= \text{ranking}(\text{similitudes}(\text{huellas}(c, k), \text{parejasCandidatas}(\text{indiceInvertido}(\text{huellas}(c, k)))), \tau, p) \\
   &= \text{detectarConIndice}(c, k, \tau, p) \quad \blacksquare
   \end{aligned}$$
