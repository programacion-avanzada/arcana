---
title: El Destierro del Horror Mayor
tags:
  - heaps
  - desafio
  - resuelto
---

### Dificultad: ★★☆☆☆

Cuando se acerca el amanecer, la Orden debe enfrentar a la amenaza más peligrosa registrada hasta el momento y desterrarla, para que la Torre pueda respirar un día más. Pero el Registro no puede quedar vacío en su cima: algo debe ocupar ese lugar, y ese algo tiene que abrirse paso hacia abajo hasta encontrar su verdadero sitio.

### Enunciado

1. Describir en palabras el algoritmo de extracción del máximo (`extract-max`): qué se hace con el último elemento del arreglo y cómo se restaura la propiedad de montículo mediante descenso (*sift-down* / *heapify-down*).
2. Trazar a mano `extract-max` sobre el montículo `[30, 21, 15, 4, 8, 12, 9]`, mostrando el arreglo completo después de cada paso del descenso.
3. Determinar y justificar la complejidad de una extracción, relacionándola con la altura del árbol (de la misma forma que analizaste la inserción en el Ejercicio 1, pero ahora para el descenso).
4. Completar la siguiente tabla con la complejidad de cada operación para tres estructuras distintas, y estar preparado para justificar cada celda:

   | Estructura            | Encontrar el máximo | Insertar | Extraer el máximo |
   |------------------------|:---:|:---:|:---:|
   | Arreglo sin ordenar    |     |     |     |
   | Arreglo ordenado       |     |     |     |
   | Montículo (heap)       |     |     |     |

> **Susurro del Archivista Insomne.** El descenso no es solo "bajar": en cada nivel hay que elegir con cuál de los dos hijos comparar. Si el nodo es menor que alguno de sus hijos, tiene que intercambiar con el **mayor** de los dos... si intercambiara con el menor, la propiedad de montículo podría quedar rota un nivel más abajo.

> **Reflexión.** Si la Orden necesitara encontrar la amenaza más peligrosa **una sola vez**, sin volver a insertar ni a extraer nada más, ¿seguiría siendo el montículo la mejor estructura para el trabajo? ¿Por qué sí o por qué no?

<details>
    <summary>Ver solución</summary>

### 1. Descripción del problema

En un montículo máximo (max-heap), el elemento más grande siempre está en la raíz (posición `0` del arreglo). Para extraerlo sin romper la estructura de árbol binario casi completo:

1. Guardar y extraer la raíz: se guarda el valor de la raíz (el máximo) para devolverlo al final.
2. Subir el último elemento a la raíz: se toma el último elemento del arreglo (la última hoja del nivel más profundo), se coloca en la posición de la raíz y se reduce el tamaño activo del montículo en `1`.
3. Restaurar la propiedad de montículo mediante descenso (`sift-down` / `heapify-down`):
   - Se compara el nodo actual con sus hijos (izquierdo y derecho, si existen).
   - Si el nodo es menor que alguno de sus hijos, se intercambian con el hijo mayor (nunca con el menor, para no violar la condición de padre mayor o igual que sus hijos en esa rama).
   - Se repite este descenso desde la nueva posición del nodo hasta que sea mayor o igual que ambos hijos o llegue a una hoja.

### 2. Traza

Al comenzar, el montículo tiene $n = 7$ elementos. Se extrae el máximo ($30$), el último elemento ($9$, en el índice $6$) pasa a ocupar la raíz (índice $0$) y el tamaño del arreglo se reduce a $n = 6$. Luego comienza el descenso:

| Nodo procesado (índice : valor) | Hijos comparados | Arreglo resultante |
| :--- | :--- | :--- |
| `montículo original` | $\emptyset$ | `[30, 21, 15, 4, 8, 12, 9]` |
| `inicial` (sale `30`, sube `9` a `0`) | $\emptyset$ | `[9, 21, 15, 4, 8, 12]` |
| `0 : 9` | `hijos(1)=21, (2)=15` $\rightarrow$ `baja con 21` | `[21, 9, 15, 4, 8, 12]` |
| `1 : 9` | `hijos(3)=4, (4)=8` $\rightarrow$ `no baja` ($9 \ge 4$ y $9 \ge 8$) | `[21, 9, 15, 4, 8, 12]` |

- Valor devuelto (amenaza desterrada): $30$
- Montículo resultante: `[21, 9, 15, 4, 8, 12]`

### 3. Complejidad de `extract-max`

Un montículo binario con $n$ elementos es un árbol binario casi completo, por lo que su altura $h$ está dada por:

$$h = \lfloor \log_2 n \rfloor$$

- Análisis del descenso (peor caso, $O(\log n)$): extraer la raíz y subir el último elemento toma tiempo constante $O(1)$. Luego, durante `sift-down`, en cada nivel del árbol se realizan a lo sumo $2$ comparaciones (para hallar el mayor de los hijos y compararlo con el nodo) y $1$ intercambio, lo cual cuesta $O(1)$ por nivel. En el peor caso, el elemento que subió a la raíz debe descender desde el nivel $0$ hasta una hoja en el nivel más profundo, recorriendo como máximo $h$ aristas. Por lo tanto, la cantidad de pasos está acotada por la altura del árbol:

  $$T(n) = O(h) = O(\log n)$$

- Mejor caso ($O(1)$): si el elemento movido a la raíz ya es mayor o igual que sus dos hijos directos, el descenso termina tras la primera comparación sin hacer intercambios.

### 4. Tabla de complejidad de operaciones

Considerando una colección de $n$ elementos y asumiendo en el segundo caso un arreglo ordenado de menor a mayor (donde el máximo se ubica al final, en el índice $n - 1$):

| Estructura | Encontrar el máximo | Insertar | Extraer el máximo |
| :--- | :---: | :---: | :---: |
| Arreglo sin ordenar | $O(n)$ | $O(1)$ (amortizado) | $O(n)$ |
| Arreglo ordenado (ascendente) | $O(1)$ | $O(n)$ | $O(1)$ |
| Montículo (heap) (max-heap) | $O(1)$ | $O(\log n)$ | $O(\log n)$ |

### Justificación de cada celda

- Arreglo sin ordenar:
  - Encontrar el máximo ($O(n)$): al no haber ningún criterio de orden, es obligatorio inspeccionar los $n$ elementos para asegurar cuál es el mayor.
  - Insertar ($O(1)$ amortizado): basta con agregar el nuevo elemento al final del arreglo dinámico.
  - Extraer el máximo ($O(n)$): requiere $O(n)$ para buscar la posición del máximo; luego se puede eliminar en $O(1)$ sobrescribiéndolo con el último elemento (o en $O(n)$ si se desplazan los restantes), dominando el costo lineal $O(n)$ de la búsqueda.
- Arreglo ordenado (ascendente):
  - Encontrar el máximo ($O(1)$): el elemento mayor siempre está en la última posición (`arreglo[n - 1]`).
  - Insertar ($O(n)$): aunque se puede encontrar su posición con búsqueda binaria en $O(\log n)$, es necesario desplazar en el peor caso hasta $n$ elementos hacia la derecha para abrir espacio y mantener el orden.
  - Extraer el máximo ($O(1)$): como el máximo está al final del arreglo, alcanza con devolverlo y decrementar el tamaño lógico sin desplazar elementos. (Nota: si estuviera ordenado de forma descendente con el máximo en el índice $0$, consultar sería $O(1)$ pero extraer costaría $O(n)$ por el corrimiento).
- Montículo (`max-heap`):
  - Encontrar el máximo ($O(1)$): la propiedad de montículo garantiza que el máximo siempre está en la raíz (`arreglo[0]`).
  - Insertar ($O(\log n)$): se inserta al final en $O(1)$ y se restaura el orden subiendo por los ancestros (`sift-up`) a lo sumo $h = \lfloor \log_2 n \rfloor$ niveles.
  - Extraer el máximo ($O(\log n)$): se reemplaza la raíz con el último elemento en $O(1)$ y se restaura el orden bajando (`sift-down`) a lo sumo $h = \lfloor \log_2 n \rfloor$ niveles.

### 5. Reflexión: encontrar la amenaza más peligrosa una sola vez

No, el montículo no sería la mejor estructura si solo se necesita encontrar el máximo una única vez sin insertar ni extraer después.

- Por qué: construir un montículo desde cero (heapify / build-max-heap) toma tiempo $O(n)$ (y si se insertara uno por uno, $O(n \log n)$). Para obtener el máximo una sola vez, bastaría con hacer un único recorrido lineal sobre los datos sin ordenar en tiempo $O(n)$ y con espacio adicional $O(1)$, ahorrándose el trabajo de estructurar todo el montículo.
- Cuándo sí conviene el montículo: cuando hay múltiples consultas/extracciones mezcladas con inserciones a lo largo del tiempo, donde mantener un arreglo totalmente ordenado es demasiado caro al insertar y un arreglo sin ordenar es demasiado caro al extraer.

</details>
