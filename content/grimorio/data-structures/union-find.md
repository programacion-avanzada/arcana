---
title: Union-Find
tags:
  - data-structures
alias:
  - Disjoint Set Union
  - DSU
---

## 1. Qué es y cómo funciona

### Intuición

Supongamos ocho computadoras desconectadas. Al conectar 0 con 1 y 1 con 2, 0 y 2 quedan comunicadas a través de 1. ¿Cómo saber si dos computadoras están conectadas a medida que se agregan enlaces?

Este problema se conoce como **conectividad incremental**. Union-Find mantiene las componentes conexas y responde si dos elementos están conectados sin recorrer el [[graph|grafo]] cada vez.

### Definición / propiedades

**Union-Find**, también conocida como *Disjoint Set Union* (DSU), es una estructura de datos que mantiene una partición de un conjunto en subconjuntos no vacíos y disjuntos. Cada elemento pertenece a exactamente uno de ellos.

Cada subconjunto tiene un **representante** elegido entre sus elementos. Dos elementos comparten subconjunto si y solo si tienen el mismo representante. Si se ejecuta una unión por cada arista de un grafo no dirigido, estos subconjuntos coinciden con las componentes conexas porque la conectividad es reflexiva, simétrica y transitiva.

### Representación

Para elementos numerados de $0$ a $n-1$, un [[array|arreglo]] permite utilizar el índice de cada uno como posición.

- **Representación directa.** Cada posición guarda el identificador del conjunto.
- **Bosque de árboles.** Cada posición guarda el índice del padre. Cada árbol corresponde a un conjunto y su raíz es el representante.

Con las conexiones 0–1 y 1–2, los tres primeros elementos forman una componente y el resto queda aislado:

![Grafo con 0-1 y 1-2, bosque de padres y arreglos grupo y padre](union-find-representacion.svg)

Ambas representaciones pueden elegir representantes distintos; el enlace de 2 a 0 es un puntero interno, no una arista del grafo.

## 2. Operaciones y complejidad

### Operaciones principales

- **Inicialización.** Crea $n$ conjuntos, cada uno con un elemento que es su propio representante.
- **`find(x)`.** Devuelve el representante del conjunto de $x$.
- **`union(x, y)`.** Fusiona los conjuntos de $x$ e $y$ si son distintos.

**Operaciones auxiliares:**

- **`connected(x, y)`.** Evalúa `find(x) == find(y)` con la misma cota que `find`.
- **`count()`.** Devuelve en $O(1)$ los conjuntos activos decrementando un contador por fusión efectiva.

### Complejidad

Sea $n$ la cantidad de elementos y $h$ la altura máxima del bosque. Las cotas de la tabla son de peor caso, salvo las marcadas como amortizadas.

| Implementación | Inicialización | `find` | `union` |
| --- | --- | --- | --- |
| Quick-find | $O(n)$ | $O(1)$ | $O(n)$ |
| Quick-union | $O(n)$ | $O(h+1)$ | $O(h+1)$ |
| Weighted quick-union (tamaño o rango) | $O(n)$ | $O(\log n)$ | $O(\log n)$ |
| Weighted quick-union con compresión de caminos | $O(n)$ | $O(\alpha(n))$ amortizado | $O(\alpha(n))$ amortizado |

Quick-union puede alcanzar $h=n-1$, llevando ambas operaciones a $O(n)$. Con ponderación y compresión, $m$ operaciones insumen $O(m\,\alpha(n))$ en total, aunque una llamada individual puede tardar más. Como la inversa de Ackermann $\alpha(n)$ crece muy lentamente, el costo amortizado resulta prácticamente constante. Las cuatro variantes ocupan $O(n)$ de espacio.

### Detalles operativos

- Hay como máximo $n-1$ fusiones efectivas ($n \geq 1$), y cada una puede cambiar el representante.
- Con compresión de caminos, `find` modifica enlaces del bosque pero conserva la partición y el representante.

## 3. Implementación

### Idea de implementación

#### Quick-find

`grupo[i]` guarda el representante de $i$. `find` lee una posición. Al fusionar dos conjuntos, `union` recorre el arreglo y reemplaza todas las apariciones de uno de los representantes por el otro.

#### Quick-union

`find` sigue los enlaces de `padre` hasta llegar a la raíz. Para evitar el recorrido completo de Quick-find, `union` conecta ambas raíces con una sola escritura. Si siempre se cuelga la primera raíz de la segunda, `union(0, 1)`, `union(1, 2)` y `union(2, 3)` producen la cadena `0 → 1 → 2 → 3`.

#### Weighted quick-union

Para evitar cadenas largas, la ponderación decide qué raíz queda arriba.

- **Unión por tamaño.** Cada raíz lleva la cantidad de elementos de su árbol; se cuelga el más pequeño bajo el más grande y se suman ambos valores.
- **Unión por rango.** Cada raíz guarda una cota superior de su altura, iniciada en cero. Se cuelga la de menor rango bajo la otra; en caso de empate, se elige una y se incrementa su valor.

**¿Por qué la altura es logarítmica?** Con unión por tamaño, la profundidad de un nodo solo crece cuando su conjunto queda debajo de otro igual o mayor, duplicando al menos su cantidad de elementos; si crece $k$ veces, $2^k \leq n$ y por tanto $k \leq \log_2 n$.

Con unión por rango, colgar una raíz menor bajo otra de valor $r$ mantiene la altura acotada por $r$, ya que el subárbol que baja tenía altura a lo sumo $r-1$. Solo ante empate la altura puede aumentar en uno, y el rango se incrementa para reflejarlo. Por inducción, una raíz de rango $r$ abarca al menos $2^r$ elementos: parte de $2^0 = 1$ y para alcanzar $r$ se fusionan dos árboles de valor $r-1$, cada uno con al menos $2^{r-1}$. Como $2^r \leq n$ y el rango acota la altura, resulta $O(\log n)$.

#### Weighted quick-union con compresión de caminos

Aunque la altura ya es logarítmica, búsquedas sucesivas recorren los mismos caminos. Se conserva la unión por rango y, tras hallar la raíz, `find` hace que los nodos visitados apunten directamente a ella.

### Invariantes

- En Quick-find, dos elementos comparten identificador si y solo si pertenecen al mismo conjunto.
- En el bosque, seguir los padres siempre lleva a una raíz `r` con `padre[r] == r`. Enlazar solo raíces distintas evita ciclos.
- El rango de una raíz sigue acotando su altura tras comprimir caminos, porque las profundidades solo pueden disminuir.

### Ejemplo de código

Los índices van de $0$ a $n-1$. Cada clase agrega solo lo que cambia respecto de la anterior: la última variante hereda `union` y redefine `find`.

**Quick-find**

```python
class QuickFind:
    def __init__(self, n):
        self.grupo = list(range(n))

    def find(self, x):
        return self.grupo[x]

    def union(self, x, y):
        origen = self.find(x)
        destino = self.find(y)

        if origen == destino:
            return

        for i in range(len(self.grupo)):
            if self.grupo[i] == origen:
                self.grupo[i] = destino
```

**Quick-union**

```python
class QuickUnion:
    def __init__(self, n):
        self.padre = list(range(n))

    def find(self, x):
        while self.padre[x] != x:
            x = self.padre[x]
        return x

    def union(self, x, y):
        raiz_x = self.find(x)
        raiz_y = self.find(y)

        if raiz_x != raiz_y:
            self.padre[raiz_x] = raiz_y
```

**Weighted quick-union (unión por rango)**

<a href="../../attachments/visualizaciones/union-find-por-rango.htm" data-router-ignore="true" data-no-popover="true">Ver la unión por rango paso a paso</a>

```python
class UnionPorRango(QuickUnion):
    def __init__(self, n):
        super().__init__(n)
        self.rango = [0] * n

    def union(self, x, y):
        raiz_x = self.find(x)
        raiz_y = self.find(y)

        if raiz_x == raiz_y:
            return

        if self.rango[raiz_x] < self.rango[raiz_y]:
            raiz_x, raiz_y = raiz_y, raiz_x

        self.padre[raiz_y] = raiz_x

        if self.rango[raiz_x] == self.rango[raiz_y]:
            self.rango[raiz_x] += 1
```

**Weighted quick-union con compresión de caminos**

```python
class UnionPorRangoConCompresion(UnionPorRango):
    def find(self, x):
        raiz = super().find(x)

        while x != raiz:
            siguiente = self.padre[x]
            self.padre[x] = raiz
            x = siguiente

        return raiz
```

**Ejemplo de uso**

```python
uf = UnionPorRangoConCompresion(8)

uf.union(0, 1)
uf.union(2, 3)
uf.union(0, 2)
uf.union(4, 5)
uf.union(6, 7)
uf.union(4, 6)
uf.union(0, 4)

print(uf.padre)
# [0, 0, 0, 2, 0, 4, 4, 6]

print(uf.find(7))
# 0

print(uf.padre)
# [0, 0, 0, 2, 0, 4, 0, 0]
```

Antes de `find(7)`, el camino es `7 → 6 → 4 → 0`. Después, 7 y 6 apuntan a 0; el resto conserva su padre.

![Compresión de caminos antes y después de find(7)](union-find-compresion.svg)

## 4. Uso y criterio

### Casos de uso

- Conectividad incremental en redes.
- Detección de ciclos al incorporar aristas en grafos no dirigidos.
- Identificación de regiones conexas en imágenes o matrices.

#### Aplicación en el algoritmo de Kruskal

Kruskal construye un árbol generador mínimo (o abarcador mínimo) recorriendo las aristas de un grafo no dirigido ponderado por peso creciente. Para cada arista $(u,v)$:

- Si `find(u) != find(v)`, conecta dos componentes distintas: se incorpora y se ejecuta `union(u, v)`.
- Si no, ya existe un camino entre sus extremos y se descarta para evitar ciclos.

Union-Find mantiene las componentes del bosque de aristas aceptadas, no las del grafo original. Con ponderación y compresión sobre $V$ vértices y $E$ aristas, la inicialización cuesta $O(V)$, las operaciones de Union-Find $O(E\,\alpha(V))$ en total y domina el ordenamiento en $O(E\log E)$.

#### Aplicación en ejercicios

En [[creando-un-emporio|Creando un emporio]], las dos soluciones usan Union-Find con fines distintos:

- [[creando-un-emporio-fuerza-bruta|Fuerza bruta]]: verifica si cada subconjunto de rutas deja conectado el grafo.
- [[creando-un-emporio-greedy|Greedy]]: adapta Kruskal y acepta rutas rentables aunque formen ciclos; Union-Find detecta el ciclo, pero la decisión depende del problema.

### Cuándo NO usarlo

- Si se necesitan caminos concretos o distancias entre vértices.
- Si se eliminan conexiones y hay que detectar si una componente se divide.
- Si interesa la alcanzabilidad en grafos dirigidos.

### Comparaciones

- **vs [[graph|grafo]] con listas de adyacencia + DFS/BFS:** conviene en grafos estáticos; halla las componentes en $O(V+E)$ y responde consultas posteriores en $O(1)$.
- **Union-Find:** conviene cuando se agregan conexiones y se intercalan consultas de conectividad.

### Ventajas / desventajas

- **Ventajas:** bajo costo amortizado, implementación sencilla y espacio lineal.
- **Desventajas:** no conserva las aristas originales ni separa conjuntos en su versión convencional.

### Señales de reconocimiento

- ¿Estos dos elementos ya están conectados?
- ¿Cuántos grupos independientes quedan?
- ¿Agregar esta conexión produciría un ciclo?

## 5. Relaciones y extensiones

### Variantes

Como alternativa a la compresión completa, *path halving* hace que cada nodo visitado en `find` apunte a su abuelo (`padre[x] = padre[padre[x]]`), acortando caminos sin llevarlos directo a la raíz.

### Relación con otras estructuras

Al apoyarse en un [[array|arreglo]], requiere índices consecutivos; si no lo están, una [[hash table|tabla hash]] puede mapearlos a enteros. A diferencia de un [[binary-search-tree|árbol binario de búsqueda]], sus árboles no mantienen orden entre claves.

### Notas avanzadas

Cada representante puede guardar datos del conjunto, como su tamaño. *DSU with rollback* registra cambios en una [[stack|pila]] para deshacer uniones, omitiendo habitualmente la compresión de caminos.

## 6. Referencias y recursos

- [[SED2011]]: §1.5, Case Study: Union-Find; §4.3, Minimum Spanning Trees.
- [[COR2011]] — §§21.1, 21.3–21.4 y 23.2.
- Programación Avanzada, UNLaM. GR: Árboles Abarcadores, diapositivas 17–23.
- [Disjoint Set Union - CP-Algorithms](https://cp-algorithms.com/data_structures/disjoint_set_union.html).
- [Minimum Spanning Trees - Princeton University](https://algs4.cs.princeton.edu/43mst/).
- [Deleting from a data structure - CP-Algorithms](https://cp-algorithms.com/data_structures/deleting_in_log_n.html).
