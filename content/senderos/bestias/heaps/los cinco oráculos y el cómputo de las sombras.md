---
title: Los Cinco Oráculos y el Cómputo de las Sombras
tags:
  - heaps
  - desafio
  - resuelto
---

### Dificultad: ★★★★☆

Cinco oráculos ciegos susurran presagios sin parar, cada uno en su propio orden creciente de espanto, cada uno ajeno a los demás. La Orden necesita una única secuencia que combine las cinco, sin detener a ningún oráculo y sin volver a ordenar lo que ya venía ordenado. El desorden total sería intolerable; pero reordenar todo desde cero, una herejía innecesaria.

### Enunciado

Hay `k` secuencias, cada una ya ordenada de forma creciente, con `n` elementos en total entre todas.

1. Explicar por qué concatenar las `k` secuencias y volver a ordenar todo con un algoritmo de comparación general no es la mejor estrategia. ¿Cuál sería la complejidad de hacerlo así, en función de `k` y de `n`?
2. Diseñar un algoritmo que combine las `k` secuencias en una sola, ordenada, usando una cola de prioridad de tamaño `k`, donde en cada paso se extrae el mínimo actual y se inserta el siguiente elemento de la secuencia de la que provino. Describir el algoritmo paso a paso.
3. ¿Qué información hay que guardar en cada elemento de la cola de prioridad, además del valor del presagio, para saber de qué secuencia vino y cuál es su próximo elemento? Proponer una estructura concreta (por ejemplo, una tupla) para representarlo.
4. Determinar la complejidad total del algoritmo en función de `k` y `n`, y compararla con la del método ingenuo del punto 1.
5. Trazar a mano el algoritmo con estas tres secuencias:
   - Oráculo A: `[2, 9, 14]`
   - Oráculo B: `[4, 5, 20]`
   - Oráculo C: `[1, 8, 11, 30]`

   mostrando el estado de la cola de prioridad y la secuencia de salida generada en cada paso.

> **Susurro del Archivista Insomne.** Cada elemento que sacás de la cola te dice de qué secuencia vino. Apenas lo sacás, insertá el siguiente elemento de esa misma secuencia (si le queda alguno). La cola nunca crece más allá de `k` elementos, y ahí está la clave de por qué esto sale más barato que juntar y ordenar todo de una vez.

> **Reflexión.** Ahora supongamos que la Orden no necesita las amenazas combinadas y ordenadas por completo, sino solamente **las `m` amenazas más peligrosas de todo el conjunto** (con `m` mucho menor que `n`), sin importar el orden del resto. ¿Convendría usar una cola de prioridad de tamaño `n`? ¿De qué tamaño convendría que fuera, y por qué eso cambia el resultado?

<details>
    <summary>Ver solución</summary>

### 1. Método ingenuo y su complejidad
Concatenar todas las secuencias y volverlas a ordenar no es la mejor estrategia, debido
a que la menor complejidad que podemos obtener ordenando es O(n log n). Además,
con este método estaríamos desaprovechando el hecho de que todas las secuencias vengan
ordenadas de por sí, porque no se diferencia en nada a ordenar secuencias desordenadas. Al concatenarlas todas, se pierde el orden. Por lo tanto, la complejidad computacional de este algoritmo resulta en:
**O(n log n)**

### 2. Implementación del algoritmo

#### Implementacion de heap en python

```python
from abc import ABCMeta
from abc import abstractmethod

class Heap(metaclass=ABCMeta):
    def __init__(self):
        self.array = list()
        self.array.append(None) # indice 0 ocupado por none para insertar desde el indice 1 y facilitar futuras operaciones
        
    def intercambiar_valores(self, pos_1, pos_2): # complejidad computacional = O(1)
        aux = self.array[pos_1]
        self.array[pos_1] = self.array[pos_2]
        self.array[pos_2] = aux
    
    @abstractmethod
    def flotar_elemento(self, pos : int): # complejidad computacional = O(log n)
        pass
        
    @abstractmethod
    def hundir_elemento(self, pos : int): # complejidad computacional = O(log n)
        pass
        
    def insertar(self, elemento): # complejidad computacional = O(log n)
        self.array.append(elemento) 
        self.flotar_elemento(len(self.array) - 1)
        
    def extraer_raiz(self): # complejidad computacional = O(log n)
        long_heap = len(self.array)
        
        if long_heap <= 1:
            return None
        
        raiz = self.array[1]
        self.array[1] = self.array[-1]
        self.array.pop()
        self.hundir_elemento(1)
        return raiz
    
    def ver_raiz(self): # complejidad computacional = O(1)
        if len(self.array) <= 1:
            return None
        return self.array[1]
    
    def __bool__(self): #equivalente a is empty en Java
        return len(self.array) > 1
    
    def __repr__(self): # complejidad computacional = O(n)
        long_heap = len(self.array) 
        return repr(self.array[1:long_heap])
        
class MinHeap(Heap):
    
    def __init__(self):
        super().__init__()
    
    def flotar_elemento(self, pos : int):
            actual = pos
            while actual > 1 and self.array[actual] < self.array[actual // 2]:
                self.intercambiar_valores(actual, actual // 2)
                actual = actual // 2
          
    def hundir_elemento(self, pos : int):
        long_heap = len(self.array)
        izq = pos * 2
        der = pos * 2 + 1
        menor = pos
        if izq < long_heap and self.array[izq] < self.array[menor]:
            menor = izq
        if der < long_heap and self.array[der] < self.array[menor]:
            menor = der
        if menor != pos:
            self.intercambiar_valores(pos, menor)
            self.hundir_elemento(menor)
```

#### Algoritmo propuesto

```python
from heap import MinHeap

class ColaElemento():
    # clase para almacenar elemento, secuencia e indice en la
    # cola de prioridad. Decidi implementarlo como clase y no
    # como tupla, para no modificar las primitivas de heap
    
    def __init__(self, elemento, secuencia, indice):
        self.elemento = elemento
        self.secuencia = secuencia
        self.indice = indice
    
    # comparamos por elementos
    def __lt__(self, other : ColaElemento):
        return self.elemento < other.elemento
    
    def __le__(self, other : ColaElemento):
        return self.elemento <= other.elemento
    
    def __gt__(self, other : ColaElemento):
        return self.elemento > other.elemento
    
    def __ge__(self, other : ColaElemento):
        return self.elemento >= other.elemento

def ordenar_secuencias(secuencias : list[list[int]]) -> list[int]:
    cola_prioridad = MinHeap()
    secuencias_ordenadas = list()
    
    for i, secuencia in enumerate(secuencias):
        menor = secuencia[0]
        cola_prioridad.insertar(ColaElemento(menor, i, 0))
        
    while cola_prioridad:
        raiz : ColaElemento = cola_prioridad.extraer_raiz()
        secuencias_ordenadas.append(raiz.elemento)
        
        proximo_indice = raiz.indice + 1
        if proximo_indice < len(secuencias[raiz.secuencia]):
            proximo_elemento = secuencias[raiz.secuencia][proximo_indice]
            cola_prioridad.insertar(ColaElemento(proximo_elemento, raiz.secuencia, proximo_indice))
            
    return secuencias_ordenadas
```

### 3. Informacion almacenada en la cola de prioridad

En la cola de prioridad deberíamos almacenar el valor del presagio, el número de
secuencia y el índice del presagio dentro de dicha secuencia. De esta forma, al extraer la raíz de la cola, podremos saber de qué secuencia vino e incrementar en 1 su índice para
obtener el siguiente elemento. Como estructura, podemos plantear una clase ColaElemento que posea 3 atributos: elemento, secuencia e índice. También podría implementarse como una tupla, pero para el código propuesto es más conveniente realizar una clase y codificar
sus métodos de comparación, para no tener que modificar el código del heap.

### 4. Complejidad Computacional

El algoritmo termina recorriendo los elementos de todas las secuencias (n elementos en total), debido a que por cada raíz, va a insertar el siguiente elemento de la secuencia correspondiente.

Cada elemento deberemos insertarlo en la cola de prioridad, la cual tiene un
total de k elementos (y nunca crece). Teniendo en cuenta que la inserción en una cola de
prioridad posee una complejidad de O(log k), la CC total del algoritmo nos queda en:

**O(n log k)**

A diferencia del otro método, en este el logaritmo será menor debido a que está en función de las k secuencias. Mientras menor cantidad de secuencias hayan y mayor sea
la longitud de las mismas, mejor será este nuevo algoritmo en comparación con el anterior, debido a que insertará mucho más rápido en el heap al tener este una longitud
de k. Si utilizáramos heapsort para ordenar todas las secuencias, el montículo usado en
este método de ordenamiento sería de n elementos, porque tendríamos que construirlo con
todos los elementos en total.

### 5. Traza de ejecución
![Ejecución](los-cinco-oraculos-ejecucion.png)

### Respuesta a la reflexión

No, no convendría que la cola de prioridad fuera de tamaño n. Lo más conveniente es usar
una **cola de prioridad estática de máximos** la cual tenga como tamaño m. Esto sucede debido a que sólo necesitamos **las m amenazas más peligrosas**, por lo que es mucho más
eficiente armar una cola de prioridad de m (debido a que es mucho menor que n) y recorrerla para mostrar las amenazas. Este algoritmo tendría una complejidad de **O(n log m)**, debido a que deberíamos recorrer todos los n elementos e insertar en la cola de prioridad de tamaño m.

</details>
