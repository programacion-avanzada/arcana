---
title: Heap
tags:
  - data-structures
alias:
  - montículo
  - montículo binario
  - binary heap
---

## 1. Qué es y cómo funciona

### Intuición

Un heap es un árbol que no está ordenado del todo, pero siempre tiene el menor elemento arriba. Ese orden parcial alcanza para saber al instante cuál es el mínimo mientras se insertan y se sacan elementos.

Es la estructura con la que normalmente se implementa una **cola de prioridad**, el TDA donde siempre se atiende primero al más urgente: inserta y extrae en $O(\log n)$, mientras que una lista paga $O(n)$ en alguna de las dos operaciones.

### Definición / propiedades

Un **montículo binario** es un árbol binario que cumple **siempre** dos condiciones:

- **Forma:** es **completo**; el último nivel se llena de izquierda a derecha.
- **Orden:** cada nodo es menor o igual que sus hijos (*min-heap*); al revés en un *max-heap*.

Acá se usa min-heap, como `heapq` de Python. Consecuencias:

- El mínimo está en la **raíz**.
- Por ser completo, la altura es $\lfloor \log_2 n \rfloor$: un camino de la raíz a una hoja nunca degenera en una lista.
- Es un **orden parcial**: cada nodo se relaciona con sus descendientes, no con hermanos ni primos. Por eso no sirve para buscar un valor.
- Admite repetidos, pero **no es estable**: entre iguales no garantiza cuál sale primero.

### Representación

Por ser completo, el árbol se guarda en un [[array]] recorriéndolo por niveles. Con la raíz en $0$, los hijos de $i$ están en $2i + 1$ y $2i + 2$, y su padre en `(i - 1) // 2`.

![Montículo de mínimo como árbol y como vector](heap-arbol-vector.svg)

> **Nota:** las diapositivas ponen la raíz en $1$: hijos en $2i$ y $2i + 1$, padre en $\lfloor i/2 \rfloor$. No mezclar convenciones.

## 2. Operaciones y complejidad

### Operaciones principales

- `push(x)`: agrega al final y **flota** (*sift-up*): intercambia con su padre mientras sea menor.
- `pop()`: guarda la raíz, sube la última hoja a la raíz y la **hunde** (*sift-down*), intercambiando con el **menor** de sus hijos.
- `peek()`: devuelve la raíz.
- Construir (*heapify*): arma el heap de una vez con el algoritmo de Floyd; en el código, `MinHeap(lista)`.

**Insertar `6`:** entra en la posición 7 (la 8 en las diapositivas) y sube dos niveles.

![Inserción del 6 flotando dos niveles](heap-flotar.svg)

**Extraer el mínimo:** sale el `5` y el `20` pasa a la raíz.

![Extracción del mínimo hundiendo el 20](heap-hundir.svg)

Si el `20` bajara por el `15` en lugar del `7`, el `15` quedaría como padre del `7` y se rompería la propiedad.

Ver la animación paso a paso ([[heap.htm]])

### Complejidad

| Operación | Tiempo |
| :-- | :-- |
| `peek` | $O(1)$ |
| `push`, `pop` | $O(\log n)$ peor caso, $O(1)$ mejor caso |
| Construir con Floyd | $O(n)$ |
| $n$ veces `push` | $O(n \log n)$ |
| Buscar un valor | $O(n)$ |

Los peores casos recorren la altura del árbol, con $O(1)$ de espacio extra. Sobre un [[dynamic array]], el `push` que redimensiona cuesta $O(n)$, pero amortizado sigue siendo $O(\log n)$.

**Floyd es $O(n)$** porque hunde solo los nodos internos (desde `n // 2 - 1` hasta la raíz) y la mayoría está cerca de las hojas: con 15 nodos el peor caso es $8 \cdot 0 + 4 \cdot 1 + 2 \cdot 2 + 1 \cdot 3 = 11$ intercambios.

### Detalles operativos

- **Vacío:** `peek` y `pop` lanzan `IndexError`.
- **Max-heap:** negar los valores; desde Python 3.14, `heappush_max` y `heappop_max`.
- **Cambiar un valor:** el heap no sabe dónde quedó cada elemento. Se usa un heap indexado o se reinserta e ignora la entrada vieja al extraerla (lo usual en Dijkstra con `heapq`).

## 3. Implementación

### Idea de implementación

Cada operación respeta primero la **forma** (solo se agrega o quita en la última posición) y después repara el **orden**.

### Invariantes

- Posiciones $0$ a $n-1$ ocupadas sin huecos.
- Para todo `i > 0`: `datos[(i - 1) // 2] <= datos[i]`.
- Durante `_flotar` o `_hundir`, el orden solo puede estar roto donde se repara.

### Ejemplo de código

```python
class MinHeap:
    def __init__(self, datos=None):
        self.datos = list(datos) if datos else []
        # Floyd: hundir desde el último nodo con hijos hasta la raíz
        for i in range(len(self.datos) // 2 - 1, -1, -1):
            self._hundir(i)

    def __len__(self):
        return len(self.datos)

    def peek(self):
        if not self.datos:
            raise IndexError("peek sobre un heap vacío")
        return self.datos[0]

    def push(self, x):
        self.datos.append(x)               # forma: ocupa el primer hueco libre
        self._flotar(len(self.datos) - 1)  # orden: sube mientras sea menor que su padre

    def pop(self):
        if not self.datos:
            raise IndexError("pop sobre un heap vacío")
        minimo = self.datos[0]
        ultimo = self.datos.pop()          # forma: se quita la última hoja
        if self.datos:
            self.datos[0] = ultimo         # la última hoja pasa a la raíz...
            self._hundir(0)                # ...y baja hasta su lugar
        return minimo

    def _flotar(self, i):
        while i > 0:
            padre = (i - 1) // 2
            if self.datos[i] >= self.datos[padre]:
                break
            self.datos[i], self.datos[padre] = self.datos[padre], self.datos[i]
            i = padre

    def _hundir(self, i):
        n = len(self.datos)
        while True:
            menor = i
            izq, der = 2 * i + 1, 2 * i + 2
            if izq < n and self.datos[izq] < self.datos[menor]:
                menor = izq
            if der < n and self.datos[der] < self.datos[menor]:
                menor = der
            if menor == i:
                break
            self.datos[i], self.datos[menor] = self.datos[menor], self.datos[i]
            i = menor
```

Uso típico:

```python
h = MinHeap([9, 4, 7, 1, 8, 2])
print(h.datos)        # [1, 4, 2, 9, 8, 7]  -> es un heap, pero no está ordenado
h.push(3)
print(h.datos)        # [1, 4, 2, 9, 8, 7, 3]
print([h.pop() for _ in range(len(h))])  # [1, 2, 3, 4, 7, 8, 9]
```

Extraer todo devuelve los elementos ordenados: la idea de HeapSort.

Como cola de prioridad estable, con `heapq` y tuplas `(prioridad, contador, valor)`:

```python
import heapq
from itertools import count

cola, llegada = [], count()
for tarea, prioridad in [("D", 2), ("C", 1), ("B", 2), ("A", 1)]:
    heapq.heappush(cola, (prioridad, next(llegada), tarea))

print([heapq.heappop(cola)[2] for _ in range(len(cola))])  # ['C', 'A', 'D', 'B']
```

`C` sale antes que `A` porque llegó antes; sin contador el empate se resolvería por nombre. El contador también evita comparar valores que no son comparables.

## 4. Uso y criterio

### Casos de uso

- **Cola de prioridad:** planificación por urgencia, Prim, Huffman y *branch and bound*. En Dijkstra sobre un [[graph]], pasa de $O(V^2)$ a $O((V + E) \log V)$.
- **HeapSort.**
- **Mezclar secuencias ordenadas** o quedarse con los $k$ mejores.

### Cuándo NO usarlo

- Si se necesita el mínimo una sola vez: un recorrido $O(n)$ alcanza.
- Si los datos llegan ordenados y no entran nuevos: alcanza una [[queue]].
- Si hay que buscar o borrar cualquier valor: un [[avl tree]] o un [[red black tree]].

### Comparaciones

Para implementar una cola de prioridad (tabla de la cátedra):

| Implementación | Insertar | Obtener (extraer) el primero |
| :-- | :-: | :-: |
| Lista desordenada | $O(1)$ | $O(n)$ |
| Lista ordenada (primero al final) | $O(n)$ | $O(1)$ |
| Heap binario | $O(\log n)$ | $O(\log n)$ |

El heap conviene cuando inserciones y extracciones se **intercalan**. Un [[binary-search-tree]] balanceado también da $O(\log n)$ y además busca y recorre en orden, pero usa punteros y es más complejo.

### Ventajas / desventajas

| Ventajas | Desventajas |
| :-- | :-- |
| $O(\log n)$ para insertar y extraer, construcción $O(n)$ | No busca ni borra valores arbitrarios |
| Sin punteros, disponible en `heapq` | Cambiar un valor requiere un índice o reinserciones |

### Señales de reconocimiento

- "Atender siempre al más urgente" mientras llegan elementos.
- "Los $k$ mayores", "mezclar $k$ listas ordenadas".

## 5. Relaciones y extensiones

### Variantes

- **Heap $d$-ario:** más bajo; flotar es más barato y hundir más caro.
- **Heap indexado:** guarda posiciones para cambiar valores en $O(\log n)$.
- **Heap de Fibonacci:** *decrease-key* $O(1)$ amortizado; Dijkstra en $O(E + V \log V)$.

### Relación con otras estructuras

- **[[binary-search-tree]]:** orden total (sirve para buscar) frente al orden parcial del heap (sirve para el extremo).
- **[[treap]]:** BST por clave y heap por prioridad.
- **HeapSort:** max-heap con Floyd y $n$ extracciones. $O(n \log n)$ siempre (QuickSort puede degradar a $O(n^2)$) y $O(1)$ extra (MergeSort necesita $O(n)$), pero no es estable.

### Notas avanzadas

- **Concurrencia:** no admite escrituras simultáneas; `queue.PriorityQueue` de Python usa `heapq` con un lock.

## 6. Referencias y recursos

- Para practicar: [[la torre sin sueño]].
- [[COR2011]] - Chapter 6.
- [[SED2011]] - Section 2.4.
- [[KLE2005]] - Section 2.5.
- Neapolitan, R. E. (2015). *Foundations of Algorithms*, cap. 7.
- Williams, J. W. J. (1964). *Algorithm 232: Heapsort*. CACM 7(6).
- Floyd, R. W. (1964). *Algorithm 245: Treesort 3*. CACM 7(12).
- [Documentación de `heapq`](https://docs.python.org/3/library/heapq.html).
- [VisuAlgo - Binary Heap](https://visualgo.net/en/heap).
- [SortingAlgo - Montículo mínimo, paso a paso (en español)](https://sortingalgo.com/es/learn/binary-heap).
