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

```scala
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