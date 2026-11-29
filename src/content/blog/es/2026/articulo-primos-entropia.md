---
title: "El desorden de los primos"
date: 2026-11-29
slug: "el-desorden-de-los-primos"
translation_key: "el-desorden-de-los-primos"
lang: "es"
categories: ["Matemáticas","Ciencia"]
tags: ["Entropía","Claude Shannon","Bernhard Riemann"]
---

*Qué mide la entropía cuando se la aplica a algo que no tiene nada de azar*

*Este texto dialoga con mi serie sobre la entropía. El caso es matemático y no físico, y sirve para ver dónde una analogía se sostiene y dónde empieza a prometer de más. Escribo cerca del borde de lo que sé: lo que es opinión o inferencia mía lo marco como tal.*

## La pregunta incómoda

En 1972, según la versión que más se cuenta, el matemático Hugh Montgomery tomaba el té en el Instituto de Estudios Avanzados de Princeton cuando le presentaron a Freeman Dyson. Montgomery acababa de obtener una fórmula sobre la distancia entre los ceros de la función zeta de Riemann. Dyson, que trabajaba en física nuclear, la reconoció de inmediato: era la fórmula que describe cómo se separan los niveles de energía de un núcleo pesado.

Esa coincidencia obliga a una pregunta incómoda. Los números primos son el objeto más rígido que conocemos, y en ellos no hay una sola decisión tomada al azar. La entropía, en cambio, mide desorden e incertidumbre. ¿Qué sentido tiene medir entropía donde todo está determinado?

La respuesta rápida es que ninguno. Pero esa respuesta confunde el mecanismo con la descripción. Un sistema determinista puede ser tan difícil de anticipar en detalle que, visto desde afuera, se comporta como uno aleatorio sometido a ciertas reglas, y la entropía mide justamente la distancia entre lo que sabemos de esas reglas y lo que podemos predecir. En este artículo recorro tres lugares donde la entropía aparece en los primos y los ordeno según cuánto aguanta cada uno. Mi tesis es que los dos primeros aguantan bien, y que el tercero es una metáfora que conviene usar con cuidado.

## Qué mide la entropía

En 1948 Claude Shannon definió la entropía de una distribución de probabilidad como la sorpresa promedio de sus resultados:

$$H=-\sum_{k}P(k)\ln P(k)$$

Con logaritmo natural la unidad es el nat; con base 2 sería el bit. Una moneda cargada que casi siempre sale cara sorprende poco y tiene entropía baja. Una moneda justa sorprende al máximo.

Para los primos el punto de partida es el teorema de los números primos: la probabilidad de que un entero grande $n$ sea primo ronda $1/\ln n$. Los primos se enrarecen, y lo hacen con tanta regularidad que el hueco promedio alrededor de $n$ vale casi exactamente $\ln n$. Ese promedio es todo lo que el azar puro necesita para describir la densidad. Lo que sigue consiste en comparar la ubicación exacta de cada primo contra ese azar.

## Un gas hecho de primos

Euler descubrió en el siglo XVIII que la función zeta se escribe de dos maneras equivalentes, una suma sobre todos los enteros y un producto sobre los primos:

$$\zeta(s)=\sum_{n=1}^{\infty}\frac{1}{n^{s}}=\prod_{p\ \text{primo}}\frac{1}{1-p^{-s}}$$

En 1990 Bernard Julia y, de manera independiente, Donald Spector leyeron esa igualdad con ojos de físicos. Imaginaron un gas cuántico de bosones libres, uno por cada primo, donde la partícula $p$ tiene energía $\ln p$ (en unidades con $\hbar\omega_0=k_B=1$). Un estado con varias partículas es un producto de primos con multiplicidades, $n=p_1^{k_1}\cdots p_r^{k_r}$, y su energía total es la suma de las energías, es decir $\ln n$. La función de partición, que en mecánica estadística contiene toda la termodinámica del sistema, resulta ser:

$$Z(\beta)=\sum_{n=1}^{\infty}e^{-\beta\ln n}=\sum_{n=1}^{\infty}n^{-\beta}=\zeta(\beta)$$

Aquí $\beta=1/T$. La igualdad es exacta, y la unicidad de la factorización en primos es lo que permite tratar a las partículas como independientes.

Con $Z$ en la mano, la entropía se obtiene como en cualquier sistema:

$$S(\beta)=k_B\left(\ln\zeta(\beta)-\beta\,\frac{\zeta'(\beta)}{\zeta(\beta)}\right)$$

Lo notable ocurre cuando $\beta$ se acerca a 1. La serie armónica diverge, $\zeta(\beta)$ crece como $1/(\beta-1)$ y la entropía se va a infinito. La temperatura $T=1$ funciona como una temperatura de Hagedorn: hay unos $e^{E}$ enteros con $\ln n\le E$, de modo que la cantidad de estados crece exponencialmente con la energía, y agregar energía crea combinaciones nuevas de primos en lugar de calentar el gas. Por encima de esa temperatura la función de partición deja de existir. Dicho de otro modo, la divergencia de $\sum 1/n$ que se enseña en el primer curso de análisis es, vista desde la física, el límite de estabilidad de un gas aritmético.

Conviene precisar el estatus de este objeto. Es una construcción matemática exacta, pero sus partículas no interactúan y no existe en ningún laboratorio. Existe además un primo hermano más sofisticado, el sistema de Bost y Connes (1995), que tiene la misma función de partición y sí presenta una transición de fase con ruptura espontánea de simetría en $\beta=1$. Hasta donde sé, ninguno de los dos produjo un resultado nuevo sobre la distribución de los primos. Su valor ha sido darle un vocabulario físico a lo que ya se sabía y sugerir preguntas.

## Ceros que se repelen

La segunda aparición de la entropía es más indirecta y más profunda. Los primos están codificados en los ceros no triviales de la función zeta: la fórmula explícita de Riemann y von Mangoldt expresa las fluctuaciones del conteo de primos como una suma de ondas, una por cada cero. La hipótesis de Riemann afirma que todos esos ceros tienen la forma $1/2+it$ con $t$ real.

Lo que Montgomery calculó fue la estadística de las distancias entre ceros consecutivos. Si los ceros fueran puntos lanzados al azar sobre una recta, un proceso de Poisson, se juntarían en racimos con frecuencia. No lo hacen. La probabilidad de encontrar dos ceros muy cerca tiende a cero, un fenómeno que los físicos llaman repulsión de niveles. La fórmula coincide con la del ensamble unitario gaussiano de matrices aleatorias, el que describe los niveles de energía de núcleos pesados. En los años ochenta Andrew Odlyzko comprobó con cálculos masivos que el acuerdo se mantiene con una precisión notable en regiones muy lejanas de la recta.

La conjetura de Hilbert y Pólya, nunca demostrada, dice que existe un operador autoadjunto cuyo espectro son esos ceros. Berry y Keating propusieron en 1999 que ese operador sería la cuantización de un sistema clásico caótico. Es la pista más seria que hay, y también un buen ejemplo de lo que quiero distinguir: los ceros se comportan como los niveles de un sistema caótico, y nadie ha demostrado que lo sean. Además, este resultado habla de los ceros y no de los huecos entre primos, que es el tema de lo que sigue.

## Medir el desorden de los huecos

Si queremos medir el desorden de los propios primos, el objeto natural son los huecos $g_n=p_{n+1}-p_n$. El modelo de referencia lo propuso Harald Cramér en 1936: cada entero $n$ es primo con probabilidad $1/\ln n$, independientemente de los demás. Bajo ese modelo, una vez normalizados por el hueco medio local, los huecos siguen una distribución exponencial. La exponencial de media 1 es la de máxima entropía entre las distribuciones positivas con esa media, y su entropía diferencial vale exactamente 1 nat. Ese es el techo: el desorden de un gas de primos sin ninguna regla aritmética.

Hay una complicación. Los huecos reales solo toman valores pares, porque todo primo mayor que 2 es impar. Para comparar de manera limpia conviene trabajar con los huecos como enteros, y usar como techo la distribución de máxima entropía sobre los pares $2,4,6,\dots$ con la misma media $\bar g$, que es una geométrica. Con $q=1-2/\bar g$, su entropía vale:

$$H_{\text{ref}}=\frac{-q\ln q-(1-q)\ln(1-q)}{1-q}$$

Como las medias coinciden y el logaritmo de una geométrica es lineal en $g$, la diferencia con la entropía empírica es exactamente la divergencia de Kullback y Leibler:

$$D_{\mathrm{KL}}(P\,\|\,\text{geom})=H_{\text{ref}}-H_{\text{emp}}$$

Es la cantidad de información determinista que sobrevive en la sucesión de huecos, medida contra el azar sin reglas.

Hice el cálculo con una criba segmentada en Python (el [código está disponible](https://gist.github.com/dagorret/b4878808f271ed1e001786ff6fcfa1bd) para quien quiera repetirlo), sobre todos los primos hasta $10^8$ (5 761 454 huecos) y sobre dos ventanas de entre siete y nueve millones de primos cerca de $10^{10}$ y de $10^{12}$. El déficit resultó de 0,059 nats para los primos menores que $10^6$, de 0,057 para los menores que $10^8$, de 0,057 cerca de $10^{10}$ y de 0,058 cerca de $10^{12}$. Es poco más de un 1,5 % de la entropía total, unos 0,08 bits.

Lo que llama la atención es que casi no cambia. La expectativa natural era que el déficit se achicara hacia cero a medida que subimos, como si la aritmética fuera olvidando sus reglas. No ocurre.

![Frecuencia de cada hueco entre primos consecutivos cerca de 10^12, contra la curva del azar sin reglas](/images/2026/huecos_1e12.png)

La curva negra es lo que daría un gas de primos sin ninguna regla aritmética. Las barras son los huecos reales cerca de $10^{12}$, y la diferencia entre unas y otra es el déficit. Se ve a simple vista dónde se concentra: las barras azules, los huecos múltiplos de 6, sobresalen por encima de la curva, con picos en 6, 12 y 18, y las grises quedan por debajo. Los huecos de 2 y de 4, los más famosos, están muy por debajo del azar. A $10^{12}$ el hueco medio es de casi 28, y aun así la sucesión sigue prefiriendo los múltiplos de 6.

A escala gruesa sí hay convergencia. La entropía diferencial de los huecos normalizados, estimada con intervalos de 0,25, sube de 0,85 para los primos menores que $10^6$ a 0,98 cerca de $10^{12}$, y se acerca al techo de 1. (Con intervalos más anchos el estimador supera 1 en la última ventana, algo imposible para el valor verdadero, así que los decimales finales de esta estimación son un sesgo del método y no una medida.) Los dos resultados no se contradicen. A escala gruesa los primos se acercan al azar, y a escala fina conservan una huella que no se borra.

## La huella que no se borra

La causa principal está en los primos más chicos. Después del 3, un primo es de la forma $3k+1$ o $3k+2$. Si es $3k+1$, un hueco de 2 lo llevaría a $3k+3$, un múltiplo de 3 que no puede ser primo. Esa restricción favorece los huecos múltiplos de 3, y algo parecido, más débil, ocurre con el 5, el 7 y los que siguen. Hardy y Littlewood cuantificaron el efecto en 1923 con lo que se llama la serie singular, y su conjetura predice que, en el límite, un hueco de 6 es el doble de frecuente que uno de 2. Las frecuencias medidas se acercan a ese cociente muy despacio: 1,66 hasta $10^6$, 1,75 hasta $10^8$, 1,81 cerca de $10^{10}$ y 1,84 cerca de $10^{12}$. Por eso el 6 es el hueco más común durante un tramo enorme de la recta, hasta el orden de $10^{35}$, donde según el trabajo de Odlyzko, Rubinstein y Wolf sobre los campeones de saltos lo reemplaza el 30.

Hay un cálculo que me parece iluminador, y lo presento como una inferencia mía. Si se promedia sobre todos los huecos pares el término $s\ln s$, con $s$ la serie singular normalizada, sale un déficit del orden de 0,07 nats, la misma magnitud que el medido. No es un resultado, porque ignora que los huecos son entre primos consecutivos y no entre cualquier par de primos. Sugiere, sin embargo, que la huella es estructural y no un accidente de los rangos que pude calcular.

En 1976 Gallagher demostró que la conjetura de las k-tuplas de Hardy y Littlewood implica que, a la escala del hueco medio, los primos se distribuyen como un proceso de Poisson. Conviene fijarse en el condicional: la conjetura no está demostrada y, por lo tanto, tampoco lo está el carácter poissoniano de los huecos. Lo que el resultado deja ver es una coexistencia, Poisson a escala gruesa y aritmética a escala fina.

Los huecos vecinos tampoco son independientes. La correlación entre huecos consecutivos es negativa y pequeña: $-0{,}043$ para los primos menores que $10^6$ y $-0{,}021$ cerca de $10^{12}$. La información mutua entre un hueco y el siguiente ronda los 0,2 nats (0,245 en el primer rango y 0,212 en el último) y baja muy lentamente. Comprobé que no es un artefacto del tamaño de la muestra: con la corrección de Miller y Madow el valor casi no se mueve, y si se baraja el orden de los huecos la información mutua cae por debajo de 0,001. Casi todo se explica con una regla elemental. Un primo mayor que 3 deja resto 1 o 2 al dividirlo por 3, de modo que dos huecos seguidos no pueden dejar ambos resto 1 ni ambos resto 2, porque el segundo llevaría a un múltiplo de 3. Mirando solo el resto de cada hueco módulo 3 ya se recuperan unos 0,20 de los 0,21 nats. Es el mismo mecanismo del sesgo que Lemke Oliver y Soundararajan descubrieron en 2016: un primo que termina en 1 tiene menos probabilidad de ser seguido por otro que termine en 1 de lo que sugeriría el azar. Ellos miden últimos dígitos y no huecos, pero ambos apuntan al fenómeno.

## Tres preguntas para ordenar la evidencia

Hasta aquí hay afirmaciones de distinto peso, y para ordenarlas uso el test de tres preguntas que desarrollo al final de mi [serie sobre la entropía](https://dagorret.com.ar/tags/entropia/) y que me sirve con cualquier analogía entre disciplinas: si hay una homología formal, si hay una identidad física acotada y si hay una extrapolación que nadie garantiza.

El gas de primones pasa la primera con nota máxima, porque $Z=\zeta$ es una igualdad, y pasa la segunda a medias, porque es un sistema bien definido pero sin interacciones y sin realización material. Los ceros y las matrices aleatorias pasan la primera con evidencia numérica abrumadora y sin demostración. El déficit de los huecos es una medición y no una analogía, y su interpretación, restricciones aritméticas que no se disipan, tiene detrás la teoría heurística de Hardy y Littlewood.

Distinto es el paso que a veces se agrega. Se dice que un primo es información pura, el átomo que resiste toda compresión, y que la densidad $1/\ln N$ es la tasa mínima de entropía que la aritmética necesita para no caer en ciclos finitos. Mi opinión es que eso funciona como imagen y falla como afirmación. Un número compuesto no es más comprimible por tener factores: describir $n=pq$ con $p$ y $q$ grandes requiere casi tantos bits como describir un primo del mismo tamaño. Y el $n$-ésimo primo se obtiene a partir de su índice $n$, de modo que su complejidad de Kolmogorov no supera la de ese índice más una constante. Un primo, para la teoría de la información algorítmica, no es más incompresible que un entero cualquiera de su tamaño. Hasta donde sé, tampoco hay una derivación informacional de por qué la aritmética necesitaría esa tasa de primos.

## Lo que queda abierto

Quedan dos cosas sin resolver, y creo que están relacionadas. La repulsión de los ceros y el déficit persistente de los huecos pueden ser dos maneras de decir lo mismo, o no tener nada que ver. Si el operador de Hilbert y Pólya existe, lo que uno querría es que su espectro explique, a través de la fórmula explícita, por qué los huecos recuerdan a los primos pequeños y se vuelven poissonianos a escala gruesa. Eso es un deseo y no una consecuencia demostrada.

Mientras tanto queda la cifra: unos 0,057 nats, que no se achican entre un millón y un billón. Es lo que cuesta pensar que los primos son azar, medido en la unidad con la que Shannon mide el azar. ¿Y si el déficit no se va nunca? Entonces la aritmética sería, a toda escala finita, un poco menos libre de lo que parece, y nuestra intuición de que los primos se comportan como dados cargados por una regla sencilla habría acertado más de lo que hoy podemos probar.

## Fuentes

- Shannon, C. E. (1948). “A Mathematical Theory of Communication”. *Bell System Technical Journal*, 27.
- Julia, B. L. (1990). “Statistical theory of numbers”. En *Number Theory and Physics*, Springer Proceedings in Physics 47.
- Spector, D. (1990). “Supersymmetry and the Möbius inversion function”. *Communications in Mathematical Physics*, 127, 239–252.
- Bost, J.-B. y Connes, A. (1995). “Hecke algebras, type III factors and phase transitions with spontaneous symmetry breaking in number theory”. *Selecta Mathematica*, 1, 411–457.
- Montgomery, H. L. (1973). “The pair correlation of zeros of the zeta function”. *Proceedings of Symposia in Pure Mathematics*, 24, 181–193.
- Odlyzko, A. M. (1987). “On the distribution of spacings between zeros of the zeta function”. *Mathematics of Computation*, 48, 273–308.
- Berry, M. V. y Keating, J. P. (1999). “The Riemann zeros and eigenvalue asymptotics”. *SIAM Review*, 41, 236–266.
- Cramér, H. (1936). “On the order of magnitude of the difference between consecutive prime numbers”. *Acta Arithmetica*, 2, 23–46.
- Hardy, G. H. y Littlewood, J. E. (1923). “Some problems of ‘Partitio numerorum’ III: On the expression of a number as a sum of primes”. *Acta Mathematica*, 44, 1–70.
- Gallagher, P. X. (1976). “On the distribution of primes in short intervals”. *Mathematika*, 23, 4–9.
- Odlyzko, A., Rubinstein, M. y Wolf, M. (1999). “Jumping champions”. *Experimental Mathematics*, 8, 107–118.
- Lemke Oliver, R. J. y Soundararajan, K. (2016). “Unexpected biases in the distribution of consecutive primes”. *Proceedings of the National Academy of Sciences*, 113, E4446–E4454.
- Cálculos propios: [entropia_huecos.py](https://gist.github.com/dagorret/b4878808f271ed1e001786ff6fcfa1bd), criba segmentada en Python con primos hasta $10^8$ y ventanas cerca de $10^{10}$ y $10^{12}$.
