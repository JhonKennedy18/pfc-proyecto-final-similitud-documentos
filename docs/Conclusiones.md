# Conclusiones

## Integrantes

| Nombre completo | Código |
|---|---|
| Jhon Kennedy Isaza Velez | 2559887 |
| Emerson Erney Cuarán Lagos | 2559806 |
| Juan Pablo Pillimue Hurtado | 2477332 |
| Jhon Alex Rodríguez Benítez | 2669388 |

---

Lo que más nos enseñó el proyecto es que las dos ganancias no se suman solas. En la máquina de 12 núcleos, con $n = 400$, paralelizar la solución directa bajó el tiempo de 5927 ms a 1020 ms, y cambiar al índice invertido sin paralelizar lo bajó a 961 ms. Aplicar ambas cosas apenas llegó a 847 ms, y con $n \le 200$ la versión paralela con índice fue más lenta que la secuencial. La causa es `indiceInvertidoPar`, que tardó 624 ms frente a 253 ms de `indiceInvertido`: como casi todos los fragmentos son distintos, desplazar posiciones y fusionar mapas grandes cuesta más que construir un solo índice. Dividir un problema solo conviene si juntar los resultados es barato; concatenar mediciones lo es, fusionar mapas inmutables grandes no.

Si empezáramos de nuevo, no daríamos por hecho que toda etapa debe paralelizarse. Combinaríamos huellasPar, el índice secuencial y similitudesPar; sumando los tiempos medidos por etapa, esa mezcla rondaría los 397 ms, aunque no la ejecutamos completa. El límite de la solución está en que el índice reduce las parejas pero no cambia su crecimiento: con $v = 40$ y $k = 4$ sobrevive cerca del 9 %, y ese 9 % sigue creciendo con $n^2$. Extrapolando desde $n = 400$ (escalando la parte cuadrática de $\sim 521\text{ ms}$ por $n^2$ y la lineal de $\sim 345\text{ ms}$ por $n$), la versión secuencial con índice tardaría unos 36 s con $n = 3200$ y unos 9 minutos con $n = 12800$. Para pasar de ahí habría que dejar de comparar de forma exacta todas las candidatas, por ejemplo con firmas MinHash y locality-sensitive hashing, aceptando resultados aproximados.

Quedan varios puntos abiertos para una versión posterior: `indiceInvertidoPar` aún no logra acelerar por el costo secuencial de fusionar mapas en la raíz (una alternativa sería particionar por hash de fragmento para evitar fusiones de claves solapadas), y `parejasCandidatas` permanece secuencial acumulando en un único `Set[Pareja]`. Tampoco medimos el consumo de memoria ni evaluamos corpus de textos reales, donde la distribución desigual del vocabulario (palabras y conectores muy frecuentes) aumentaría el tamaño de los conjuntos del índice y reduciría la poda esperada frente a entradas uniformes al azar. Por último, detectamos que `normalizar` divide incorrectamente palabras con tilde cuando el texto llega en forma Unicode descompuesta (NFD): «canción» se separa en «cancio» y «n» porque la marca diacrítica combinante (`U+0301`) no cuenta como letra; aplicar normalización a NFC (`java.text.Normalizer`) antes de filtrar resolvería el problema.
