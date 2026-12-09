---
title: AVL Tree
tags:
  - data-structures
alias:
  - avl
  - árbol avl
  - árbol binario balanceado
---
## 1. Qué es y cómo funciona

### Intuición
El **Árbol AVL** es un árbol de búsqueda binaria ([[binary-search-tree]]) que se balancea automáticamente al insertar o eliminar nodos. Así la altura se mantiene acotada, y la búsqueda, la inserción y la eliminación se resuelven de manera eficiente.

![Las claves 10 a 50 insertadas en orden en un BST común y en un AVL|674](avl-vs-bst.svg)

*Figura 1. Poniendo las claves 10 a 50 en orden, el BST degenera en una cadena de altura 4; el AVL rota y queda en altura 2.*

### Definición / propiedades

- Al igual que en un [[binary-search-tree]], los nodos menores al padre van a la izquierda y los mayores a la derecha.
- **Factor de Balance** (*Balance Factor*) de un nodo $v$: la diferencia entre la altura del subárbol izquierdo y la del derecho.

$$FB(v) = \text{altura}(\text{v.izq}) - \text{altura}(\text{v.der})$$

- $|FB(v)| \le 1$ en todos los nodos.
- **Balanceo automático:** si una operación hace que un nodo termine con $FB(v) = \pm 2$, se realizan las rotaciones necesarias para cumplir con la propiedad anterior.
- **Altura acotada:** $h < 1{,}4405 \cdot \log_2(n+2)$, siendo $n$ la cantidad de nodos.

La cota sale de una recurrencia similar a la sucesión de Fibonacci, $N(h) = 1 + N(h-1) + N(h-2)$, que describe al AVL más alto posible.

### Representación

Cada nodo almacena la **clave**, la **altura** de su subárbol y un **puntero a cada hijo**.

![Estructura interna de un AVL de seis claves](avl-representacion.svg)

*Figura 2. El árbol es un puntero a la raíz; a la derecha, el nodo 40 por dentro.*

## 2. Operaciones y complejidad

### Operaciones principales

- `insert(tree, key, compare)`: inserta un nodo, comparando la clave con el criterio `compare`.
- `delete(tree, key, compare)`: elimina el nodo de la clave buscada, si existe.
- `find(tree, key, compare)`: devuelve el nodo de la clave, si la encuentra.

### Complejidad
Las tres operaciones son $O(\log n)$ en el peor caso, en el promedio y en el amortizado, lo que convierte al AVL en una estructura predecible.

| Operación | Complejidad Temporal | Espacio Adicional | Descripción |
| :--- | :---: | :---: | :--- |
| **Búsqueda** | $O(\log n)$ | $O(1)$ | El peor caso es descender hasta el último nivel del árbol; jamás se recorren todos los nodos linealmente. |
| **Inserción** | $O(\log n)$ | $O(\log n)$ | En el peor caso, se inserta en el nivel más profundo y se realizan hasta dos rotaciones (además del espacio de recursión). |
| **Eliminación** | $O(\log n)$ | $O(\log n)$ | En el peor caso, se elimina en el último nivel y se pueden propagar rotaciones hacia la raíz. |

### Detalles operativos

- **Inserción duplicada:** si la clave ya existe, no se inserta.
- **Eficiencia de las búsquedas:** depende de la altura del árbol; en el peor caso, la cantidad de nodos examinados es igual a esa altura.

## 3. Implementación

### Idea de implementación

Cuando una operación deja un nodo en $FB = \pm 2$, se realizan rotaciones para volver a dejar todos los $FB$ entre -1 y 1. Hay cuatro casos, según de qué lado pesa el nodo y de qué lado está su hijo:

- **LL** (los dos a la izquierda): rotación derecha.
- **RR** (los dos a la derecha): rotación izquierda.
- **LR** (el nodo a la izquierda, el hijo a la derecha): rotación izquierda sobre el hijo y después derecha sobre el nodo.
- **RL**: (el nodo a la derecha, el hijo a la izquierda): rotación derecha sobre el hijo y después izquierda sobre el nodo.

El caso se determina por el **factor de balance del hijo** del lado pesado:

| $FB(\text{nodo})$ | $FB(\text{hijo})$ | Caso | Rotación |
| :---: | :---: | :---: | :--- |
| $+2$ | $+1$ o $0$ | LL | simple derecha |
| $+2$ | $-1$ | LR | doble (izquierda sobre el hijo, derecha sobre el nodo) |
| $-2$ | $-1$ o $0$ | RR | simple izquierda |
| $-2$ | $+1$ | RL | doble (derecha sobre el hijo, izquierda sobre el nodo) |

El caso $FB(\text{hijo}) = 0$ **solo aparece en la eliminación** (al insertar, el hijo del lado pesado siempre queda inclinado hacia algún lado) y se resuelve con la rotación simple: con la doble, algún nodo podría seguir desbalanceado.

![Rotación derecha sobre un nodo desbalanceado (caso LL)|665](avl-rotacion.svg)

*Figura 3. Caso LL: la Z queda en $FB = +2$ y su hijo Y en $+1$; la rotación derecha sube el Y y baja la Z, que recibe el subárbol del T3.*

### Algoritmos

- **`insert(tree, key, compare)`:**
  1. Busca la posición de inserción comparando la clave con la almacenada en cada nodo.
  2. Dependiendo de si la clave es mayor o menor, desciende por la derecha o izquierda.
  3. Si la clave es igual a una existente, no la inserta y retorna.
  4. Si llega a una hoja vacía, agrega el nuevo nodo.
  5. Al retornar de la recursión, actualiza la altura y calcula el factor de balance. Si algún nodo queda desbalanceado ($|FB(v)| > 1$), ejecuta las rotaciones correspondientes de acuerdo al caso.

- **`delete(tree, key, compare)`:**
  1. Busca el nodo a eliminar comparando la clave.
  2. Si no lo encuentra, retorna.
  3. Si lo encuentra y tiene cero o un hijo, lo reemplaza por ese hijo. Si tiene dos, copia la clave de su sucesor inorden (el menor del subárbol derecho) y elimina el sucesor.
  4. Al retornar de la recursión, actualiza la altura y, si algún nodo queda desbalanceado, elige la rotación según el factor de balance del hijo (ver la tabla de arriba).
  5. A diferencia de la inserción, donde una rotación (simple o doble) alcanza para dejar todo el árbol balanceado, al borrar **puede hacer falta rebalancear varios nodos hasta llegar a la raíz**: la rotación puede dejar el subárbol un nivel más bajo que antes, y ese cambio de altura desbalancea al ancestro. En el peor caso hay una rotación por nivel, $O(\log n)$.

- **`find(tree, key, compare)`:**
  1. Compara la clave buscada con el nodo actual.
  2. Desciende hacia la izquierda si es menor, o hacia la derecha si es mayor.
  3. Si coincide, devuelve el nodo; si alcanza un puntero nulo (`NULL`), concluye que no existe.

### Invariantes
- Las claves son únicas: las del subárbol izquierdo son menores y las del derecho mayores.
- El recorrido inorden es estrictamente creciente.
- Para todo nodo $N$ se cumple que $FB(N) \in \{-1, 0, 1\}$.
- $\text{altura}(N) = 1 + \max(\text{altura}(\text{izq}), \text{altura}(\text{der}))$.

### Ejemplo de código

```python
class NodoAVL:
    def __init__(self, clave):
        self.clave = clave
        self.izq = self.der = None
        self.altura = 1


class ArbolAVL:
    def altura(self, nodo):
        return nodo.altura if nodo else 0

    def balance(self, nodo):
        return self.altura(nodo.izq) - self.altura(nodo.der) if nodo else 0

    def actualizar(self, nodo):
        nodo.altura = 1 + max(self.altura(nodo.izq), self.altura(nodo.der))

    def rotar_derecha(self, y):
        x = y.izq
        y.izq, x.der = x.der, y
        self.actualizar(y)      # primero el que quedó abajo
        self.actualizar(x)
        return x                # nueva raíz del subárbol

    def rotar_izquierda(self, x):
        y = x.der
        x.der, y.izq = y.izq, x
        self.actualizar(x)
        self.actualizar(y)
        return y

    def insertar(self, raiz, clave, comparacion):
        # 1. Inserción normal de un BST
        if not raiz:
            return NodoAVL(clave)
        if comparacion(clave, raiz.clave) < 0:
            raiz.izq = self.insertar(raiz.izq, clave, comparacion)
        elif comparacion(clave, raiz.clave) > 0:
            raiz.der = self.insertar(raiz.der, clave, comparacion)
        else:
            return raiz         # no se permiten claves duplicadas

        # 2. Actualizar la altura y rebalancear
        self.actualizar(raiz)
        balance = self.balance(raiz)
        if balance > 1:                             # pesa a la izquierda
            if comparacion(clave, raiz.izq.clave) > 0:
                raiz.izq = self.rotar_izquierda(raiz.izq)   # caso LR
            return self.rotar_derecha(raiz)                 # caso LL

        if balance < -1:                            # pesa a la derecha
            if comparacion(clave, raiz.der.clave) < 0:
                raiz.der = self.rotar_derecha(raiz.der)     # caso RL
            return self.rotar_izquierda(raiz)               # caso RR
        return raiz

    def eliminar(self, raiz, clave, comparacion):
        # 1. Eliminación normal de un BST
        if not raiz:
            return None         # la clave no existe
        if comparacion(clave, raiz.clave) < 0:
            raiz.izq = self.eliminar(raiz.izq, clave, comparacion)
        elif comparacion(clave, raiz.clave) > 0:
            raiz.der = self.eliminar(raiz.der, clave, comparacion)
        else:
            if not raiz.izq or not raiz.der:        # cero o un hijo
                return raiz.izq or raiz.der
            sucesor = raiz.der                      # dos hijos: sucesor inorden
            while sucesor.izq:
                sucesor = sucesor.izq
            raiz.clave = sucesor.clave
            raiz.der = self.eliminar(raiz.der, sucesor.clave, comparacion)

        # 2. Actualizar la altura y rebalancear según el FB del hijo
        self.actualizar(raiz)
        balance = self.balance(raiz)
        if balance > 1:                             # pesa a la izquierda
            if self.balance(raiz.izq) < 0:
                raiz.izq = self.rotar_izquierda(raiz.izq)   # caso LR
            return self.rotar_derecha(raiz)                 # caso LL (FB del hijo +1 o 0)

        if balance < -1:                            # pesa a la derecha
            if self.balance(raiz.der) > 0:
                raiz.der = self.rotar_derecha(raiz.der)     # caso RL
            return self.rotar_izquierda(raiz)               # caso RR (FB del hijo -1 o 0)
        return raiz

    def preorden(self, raiz):
        """Imprime el árbol en recorrido preorden: [nodo, izq, der]"""
        if not raiz:
            return
        print(f"{raiz.clave} (h={raiz.altura})", end=" ")
        self.preorden(raiz.izq)
        self.preorden(raiz.der)
```

En `insertar`, comparar con la clave recién insertada da el mismo resultado que mirar el FB del hijo, porque la clave nueva siempre está del lado que creció. En `eliminar` eso no sirve: la clave borrada está en el subárbol **opuesto** al que quedó más pesado, así que comparar contra ella elegiría siempre la rotación doble. Por ejemplo, si se insertan 20, 10, 30 y 5 y se borra el 30, el 20 queda con $FB = +2$ y su hijo 10 con $FB = +1$: corresponde LL, pero comparando con el 30 se entraría a LR y se llamaría a `rotar_izquierda(10)`, que no tiene hijo derecho. Por eso `eliminar` decide con `self.balance(...)` del hijo.

Un uso típico de la inserción:

```python
avl = ArbolAVL()
raiz = None
valores = [10, 20, 30, 40, 50, 25]

def compEnteros(a, b):
	return a - b;

for v in valores:
    raiz = avl.insertar(raiz, v, compEnteros)

print("Recorrido Preorden del árbol balanceado:")
avl.preorden(raiz)
```

**Salida esperada:**
```text
30 (h=3) 20 (h=2) 10 (h=1) 25 (h=1) 40 (h=2) 50 (h=1)
```

![Las seis claves insertadas en orden en un AVL|667](avl-traza.svg)

*Figura 4. El árbol final es el que imprime el preorden de arriba con su estado tras las rotaciones.*

Sobre ese mismo árbol, una eliminación:

```python
for v in [40, 50]:
    raiz = avl.eliminar(raiz, v, compEnteros)

print("Recorrido Preorden tras eliminar 40 y 50:")
avl.preorden(raiz)
```

**Salida esperada:**
```text
20 (h=3) 10 (h=1) 30 (h=2) 25 (h=1)
```

Al borrar el 40, su único hijo (50) ocupa su lugar y no hace falta rotar. Al borrar el 50, el 30 queda con $FB = +2$ y su hijo 20 con $FB = 0$, el caso que solo aparece al eliminar: se resuelve con una rotación derecha simple sobre el 30, que deja al 20 como raíz.

## 4. Uso y criterio

Conviene usar un AVL cuando se quiere **optimizar los tiempos de búsqueda** sobre información ordenada y **no se realizan muchas modificaciones**.

### Casos de uso

- Conjuntos ([[set]]) y diccionarios ([[map]]) ordenados en memoria, con muchas búsquedas y pocas escrituras.
- Cuando además de la clave se necesita el orden: intervalos, sucesor o recorrido ordenado.
- Enrutadores de red con tablas de lookup en memoria.

### Cuándo NO usarlo

- Escenarios con alta frecuencia de inserciones y eliminaciones, ya que las rotaciones continuas degradan el rendimiento general.
- Cuando el orden de los elementos no es relevante.
- Almacenamiento en disco: son preferibles estructuras con mayor cantidad de hijos por nodo.

### Comparaciones

| Estructura                               | Caso ideal                                                | Ventajas respecto a AVL                               | Desventajas respecto a AVL                             |
| :--------------------------------------- | :-------------------------------------------------------- | :---------------------------------------------------- | :----------------------------------------------------- |
| **Árbol Rojo-Negro ([[red black tree]])** | Mapas ([[map]]) o conjuntos ([[set]]) con muchas escrituras | Menos rotaciones al insertar y borrar                 | Búsqueda más lenta ya que su altura está menos acotada |
| **Árbol B ([[b-tree]])**                  | Bases de datos y archivos en disco                        | Menos accesos a disco al tener varias claves por nodo | Más complejo cuando hay pocos elementos                |
| **Tabla Hash ([[hash table]])**           | Búsqueda por clave exacta sin orden                       | Búsqueda en $O(1)$ promedio                           | Sin recorridos ordenados ni búsquedas por intervalos   |

### Ventajas / desventajas

| Ventajas                                                     | Desventajas                                                                                           |
| :----------------------------------------------------------- | :---------------------------------------------------------------------------------------------------- |
| $O(\log n)$ garantizado aun en el peor caso.                 | Más difícil de implementar que un [[binary-search-tree]] estándar, sobre todo en la eliminación. |
| Altura balanceada que permite menos comparaciones al buscar. | Overhead en cada escritura por el balanceo.                                                           |
|                                                              | Gasto adicional de memoria para almacenar la altura en cada nodo.                                     |

### Señales de reconocimiento

Un árbol AVL suele ser adecuado cuando en el problema se menciona:
- *"No se pueden repetir elementos."*
- *"Las modificaciones son poco frecuentes"* / *"Buscar después de una carga inicial."*
- *"Se necesitan búsquedas con tiempo de respuesta acotado."*
- *"Mantener los datos ordenados en todo momento."*
- *"El tamaño del conjunto varía dinámicamente en memoria."*

## 5. Relaciones y extensiones

### Variantes

- **Factor de balance:** almacenarlo usando solo 2 bits en vez de guardar la altura.
- **Estadísticas de orden:** un atributo `tamaño` por subárbol permite obtener el k-ésimo elemento en $O(\log n)$.
- **Puntero al padre:** un puntero al padre en cada nodo simplifica los recorridos ascendentes y los algoritmos iterativos.

### Relación con otras estructuras
- Es una optimización del árbol binario de búsqueda ([[binary-search-tree]]) con un invariante extra y el rebalanceo que lo sostiene.
- El árbol rojo-negro ([[red black tree]]) resuelve el mismo problema con una regla más laxa mientras que el árbol B ([[b-tree]]) generaliza la idea a nodos que pueden tener más de una clave.
- Se suele utilizar dentro de tablas hash ([[hash table]]) para evitar degradación en colisiones.
- Combinado con una lista doblemente enlazada ([[doubly linked list]]), se puede utilizar como base para estructuras ordenadas como la caché LRU ([[cache lru]]).

### Notas avanzadas

- **Persistencia funcional pura:** como las operaciones solo alteran el camino desde la raíz hasta el nodo modificado (*path copying*), se pueden compartir los nodos no afectados sin duplicar todo el árbol.
- **Concurrencia:** la eliminación puede propagar rotaciones en cascada hacia la raíz. Algunas variantes posponen las rotaciones mediante etiquetas de *limpiar después*.
- **Tuning de parámetros:** se puede aumentar el umbral de desbalanceo ($|\text{FB(v)}| > k$) para disminuir la frecuencia de rotaciones, a cambio de una cota de altura mayor.

## 6. Referencias y recursos

- **W3Schools** - *DSA AVL Trees*: [https://www.w3schools.com/dsa/dsa_data_avltrees.php](https://www.w3schools.com/dsa/dsa_data_avltrees.php)
- **EnjoyAlgorithms** - *AVL Tree Data Structure*: [https://www.enjoyalgorithms.com/blog/avl-tree-data-structure](https://www.enjoyalgorithms.com/blog/avl-tree-data-structure)
- **DataCamp** - *AVL Tree*: [https://www.datacamp.com/tutorial/avl-tree](https://www.datacamp.com/tutorial/avl-tree)
- **Larsen, K. S. (2000)** - *AVL Trees with Relaxed Balance*. Journal of Computer and System Sciences, 61(3), 508-522. [https://doi.org/10.1006/jcss.2000.1705](https://doi.org/10.1006/jcss.2000.1705)
- **SortingAlgo** - *Árbol AVL paso a paso*: [https://sortingalgo.com/es/learn/avl-tree](https://sortingalgo.com/es/learn/avl-tree)
