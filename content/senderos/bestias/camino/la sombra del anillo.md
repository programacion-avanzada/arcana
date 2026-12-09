---
title: La Sombra del Anillo
tags:
  - dijkstra
  - desafio
  - resuelto
---

### Dificultad: ★★★☆☆

Cerca de Cirith Ungol, Gollum promete un atajo. Frodo, cada vez más rendido al peso del Anillo, siente que aceptarlo cuesta menos de lo que debería, y ese es exactamente el problema: en esta red, algunos tramos "restan" en lugar de sumar, y hay un rincón cerca del túnel de Ella-Laraña del que, una vez adentro, cuesta muchísimo salir.

### Enunciado

Se modela la situación como un grafo dirigido $G=(V,E)$ con pesos que pueden ser negativos: un peso negativo representa un tramo que el Anillo hace sentir "más liviano" de lo que en verdad es.

1. Sobre la siguiente red, intentar correr Dijkstra a mano desde las Escaleras de Cirith Ungol:

| Desde                     | Hasta                 | Peso |
| ------------------------- | --------------------- | ---- |
| Escaleras de Cirith Ungol | Túnel de Ella-Laraña  | 4    |
| Escaleras de Cirith Ungol | Paso de los Espías    | 10   |
| Túnel de Ella-Laraña      | Atajo de Gollum       | -3   |
| Atajo de Gollum           | Túnel de Ella-Laraña  | -2   |
| Túnel de Ella-Laraña      | Paso de los Espías    | 6    |
| Paso de los Espías        | Torre de Cirith Ungol | 3    |

![Red de caminos con cinco nodos: Escaleras de Cirith Ungol (0), Túnel de Ella-Laraña (1), Atajo de Gollum (2), Paso de los Espías (3) y Torre de Cirith Ungol (4), con el peso de cada arista](la-sombra-del-anillo-red.svg)

Indicar en qué punto exacto se rompe el argumento de la propiedad de corte: cuál sería el nodo $w$ que Dijkstra cerraría de más, y qué nodo $u$ tiene, en realidad, un camino más corto que Dijkstra nunca llegaría a encontrar.

2. Identificar el ciclo negativo de la red: cuáles son sus aristas y cuánto vale su peso total. Explicar, en términos de la historia, qué representa quedar atrapado en un ciclo negativo en este contexto.
3. ¿Qué algoritmo sí permite detectar este problema? Explicar a alto nivel, sin trazarlo a mano, qué tendría que hacer distinto de Dijkstra para lograrlo.
4. Si el ciclo negativo no existiera pero igual hubiera algún tramo con peso negativo, ¿alcanzaría con ignorar esos tramos y correr Dijkstra normalmente sobre el resto? Justificar.

---

<details>
    <summary>Ver solución</summary>

Numeramos los nodos para seguir la traza:

- 0: Escaleras de Cirith Ungol (origen)
- 1: Túnel de Ella-Laraña
- 2: Atajo de Gollum
- 3: Paso de los Espías
- 4: Torre de Cirith Ungol

### 1. Traza de Dijkstra y ruptura de la propiedad de corte

En cada fila, **[valor]** marca el nodo $w$ que queda cerrado en esa iteración, y ✓ indica que esa columna ya había quedado cerrada en una fila anterior (Dijkstra no vuelve a modificarla):

| Iteración | S | V-S | w | D[0]/P[0] | D[1]/P[1] | D[2]/P[2] | D[3]/P[3] | D[4]/P[4] |
|---|---|---|---|---|---|---|---|---|
| Inicial | {0} | {1,2,3,4} | 0 | **[0/−]** | 4/0 | ∞/− | 10/0 | ∞/− |
| 1 | {0,1} | {2,3,4} | 1 | 0/− ✓ | **[4/0]** | 1/1 | 10/0 | ∞/− |
| 2 | {0,1,2} | {3,4} | 2 | 0/− ✓ | 4/0 ✓ | **[1/1]** | 10/0 | ∞/− |
| 3 | {0,1,2,3} | {4} | 3 | 0/− ✓ | 4/0 ✓ | 1/1 ✓ | **[10/0]** | 13/3 |
| 4 | {0,1,2,3,4} | ∅ | 4 | 0/− ✓ | 4/0 ✓ | 1/1 ✓ | 10/0 ✓ | **[13/3]** |

En cada paso, Dijkstra elige entre los nodos todavía abiertos (en $V-S$) al que tiene menor distancia acumulada y lo cierra llamándolo $w$. Para cualquier otro nodo $u$ que siga abierto (sea vecino directo o no), necesariamente vale $d[u] \geq d[w]$, porque si tuviera menor distancia habríamos elegido a $u$ en lugar de $w$. Cuando todos los pesos son $\geq 0$, seguir avanzando por otras aristas siempre suma costo (nunca resta), así que ningún camino que pase por nodos abiertos puede llegar después a $w$ más barato que $D[w]$.

Con pesos negativos esa propiedad de corte se rompe: desde el nodo 1 se puede pasar por el 2 ($-3$) y volver al 1 ($-2$), restando $5$ en cada vuelta. Así, ya cuando Dijkstra cerró **$w = 1$** antes de tiempo con $4$, bastaba dar una vuelta por ese ciclo ($0 \to 1 \to 2 \to 1$) para bajar el costo a $4 - 3 - 2 = -1$ (y dando más vueltas sigue bajando a $-6$, $-11$, ..., por lo que en realidad ni siquiera existe una distancia mínima finita).

En las dos primeras iteraciones se ve cómo falla el algoritmo paso a paso:

- **Iteración 1:** entre los nodos abiertos (1 con $4$, 3 con $10$, y 2 y 4 con $\infty$), Dijkstra elige el menor: **$w = 1$ (Túnel de Ella-Laraña)** y lo cierra con $D[1] = 4$. Luego revisa sus salidas: por $1 \to 2$ (peso $-3$) llega al nodo 2 con $4 + (-3) = 1$ (por eso aparece 1/1 en la tabla), y por $1 \to 3$ (peso $6$) obtiene $4 + 6 = 10$, que no mejora el $10$ que ya tenía el nodo 3.
- **Iteración 2:** el menor nodo abierto ahora es el 2, así que Dijkstra lo cierra con $D[2] = 1$. Acá queda en evidencia la ruptura: al revisar su salida $2 \to 1$ (peso $-2$), aparece un camino de vuelta al nodo 1 con costo $1 + (-2) = -1$, mucho menor que $4$. Pero como el nodo 1 ya quedó cerrado en la iteración 1, Dijkstra descarta esa mejora y deja $D[1] = 4$.

Como el nodo 1 nunca se corrige, el error se propaga a todos los nodos alcanzables desde él. Con apenas una vuelta por el ciclo ya aparecen recorridos más baratos que los que devuelve Dijkstra (aunque **ninguno sea un mínimo definitivo** porque pueden seguir bajando sin tope): además del propio **nodo 1** ($4$ frente a $-1$), **$u = 3$ (Paso de los Espías)** queda con costo $10$ cuando el camino $0 \to 1 \to 2 \to 1 \to 3$ cuesta $5$ (porque la arista $1 \to 3$ se evaluó al principio, con $D[1] = 4$), **$u = 4$ (Torre de Cirith Ungol)** queda en $13$ frente a $8$, y **$u = 2$ (Atajo de Gollum)** queda en $1$ frente a $-4$ ($0 \to 1 \to 2 \to 1 \to 2$) (Aunque en realidad, como el ciclo es negativo, no hay un mínimo definitivo: se puede seguir bajando indefinidamente, como explicamos en el siguiente punto).

### 2. El ciclo negativo

El ciclo está formado por las aristas **Túnel de Ella-Laraña → Atajo de Gollum** (con peso $-3$) y **Atajo de Gollum → Túnel de Ella-Laraña** (con peso $-2$), con un peso total de $(-3) + (-2) = -5$.

En la historia, cada vuelta por el atajo le hace sentir a Frodo que puede acortar el camino, aunque en realidad sigue dando vueltas en el mismo lugar sin acercarse nunca a la Torre de Cirith Ungol. Por eso deja de existir un "camino más corto": según la red, con cada vuelta el costo baja un poco más, interminablemente hacia $-\infty$, y eso hace parecer que siempre conviene dar una vuelta más en lugar de salir y dirigirse hacia el destino buscado, provocando que el bucle infinito lo atrape y no llegue nunca a la Torre de Cirith Ungol.

### 3. ¿Qué algoritmo lo detecta y qué hace distinto?

El algoritmo que sirve para esto es **Bellman-Ford**. Hace dos cosas distintas de Dijkstra:

- **No cierra nodos como definitivos**. En lugar de elegir el más cercano y bloquearlo para siempre, si el grafo tiene $n$ nodos recorre todas las aristas en exactamente $n - 1$ pasadas completas (revisando cada arista una vez por pasada) para ver si alguna permite bajar una distancia ya calculada. Un camino sin repetir nodos puede tocar como mucho los $n$ lugares, y para unir $n$ lugares en fila hacen falta a lo sumo $n - 1$ tramos; como cada pasada completa propaga las mejoras al menos un tramo más, con $n - 1$ pasadas quedan cubiertos todos los caminos sin repetir nodos. De ese modo, si aparece un tramo negativo más adelante, sigue estando la posibilidad de corregirse las distancias anteriores
- **Hace una pasada extra para detectar ciclos negativos**. Después de esas $n - 1$ pasadas ya deberían haberse encontrado todos los mejores caminos sin repetir nodos. Entonces se hace una pasada más sobre todas las aristas (la pasada número $n$): si en esa vuelta alguna distancia todavía logra bajar, significa que para achicar el costo hubo que dar una vuelta que repite algún nodo, y eso solo puede bajar el total si la vuelta suma negativo, en ese caso, quedaría confirmado que hay un ciclo negativo alcanzable desde el origen

### 4. Sin ciclo negativo, ¿alcanza con ignorar los tramos negativos?

**No.** Ignorar esas aristas cambia el grafo original: si un tramo negativo forma parte del camino óptimo (o es el único acceso a cierto punto), sacarlo hace que Dijkstra devuelva un camino más caro o directamente no encuentre ninguno. Por ejemplo, en un grafo sin ciclos con $A \to B$ ($5$), $A \to C$ ($6$) y $C \to B$ ($-4$), el camino mínimo de $A$ a $B$ es $A \to C \to B$ con costo $2$; si se ignora $C \to B$, Dijkstra responde $5$ (porque en el grafo sin esa arista el único camino disponible a $B$ cuesta $5$).

Tampoco alcanza con dejar el tramo negativo y correr Dijkstra igualmente: como Dijkstra avanza eligiendo siempre el nodo abierto más cercano sin mirar caminos completos de antemano, desde $A$ ve $B$ ($5$) y $C$ ($6$), cierra primero $B$ con $5$, y cuando después procesa $C$ ya no actualiza $B$ a $2$. Cuando hay pesos negativos (haya o no ciclos negativos) hace falta un algoritmo que no asuma cierre definitivo, como Bellman-Ford.

</details>
