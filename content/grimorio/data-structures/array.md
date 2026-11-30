---
title: Array
tags:
  - data-structures
alias:
  - arreglo
  - static array
  - arreglo estático
---
## 1. Qué es y cómo funciona

### Intuición

Un **array** es una **colección de elementos contiguos de datos del mismo tipo**. Es como una fila de cajas, donde cada caja tiene una dirección, contiene un elemento y está alineada con las demás cajas.

Resuelve el problema de tener que crear muchas variables individuales. Por ejemplo, en lugar de tener `amigo1`, `amigo2`, `amigo3`, podemos tener una sola lista de `amigos` que almacene todos los valores.

### Definición / propiedades

- **Estructura de datos lineal**: Los elementos están organizados en una secuencia.
- **Tamaño Fijo**: Una vez que un array es creado, su tamaño no puede ser cambiado. Esto significa que debemos saber el número máximo de elementos que necesitaremos almacenar en el momento de la creación del array.  
- **Homogeneidad de tipos**: Todos los elementos de un array deben ser del mismo tipo de datos, ya sea primitivo (como *int*, *char*, *double*) o referencias de objetos.  
- **Acceso Indexado**: Cada elemento en un array es accesible a través de su índice, comenzando por el índice 0 para el primer elemento. Esta característica permite la rápida recuperación y actualización de elementos dentro del array.  
- **Memoria contigua**: Los elementos se almacenan en posiciones adyacentes.

Internamente, la posición de cada elemento se determina por su índice y el tamaño del tipo de datos en bytes.

### Representación

Un **array** se representa internamente como un **bloque contiguo de memoria**, donde todos los elementos:

- Ocupan el mismo tamaño

- Están almacenados uno a continuación del otro

El acceso a un elemento se realiza calculando su dirección de memoria a partir de una dirección base  y un desplazamiento fijo (stride) multiplicado por el índice. Esta organización es la que permite que el acceso por índice tenga complejidad $O(1)$.

![Array de 8 enteros con índices y el cálculo de la dirección de A[3] como base + 3 x tamaño](array.svg)

Se observa una estructura lineal donde cada elemento es accesible directamente mediante su índice. El cálculo de indexación es $\text{Dirección}(A[i]) = \text{base} + i \times \text{tamaño}$.

## 2. Operaciones y complejidad

### Operaciones principales
- Acceder al elemento en la posición `i`: `algunValor = numeros[i]`
- Sobrescriber/Actualizar el valor en la posición `i`: `numeros[i] = 100;`

### Complejidad
- Acceso y actualización por índice: $O(1)$ (tiempo constante)
- Búsqueda por valor: $O(n)$ en el peor caso (debe recorrer el array).
- Búsqueda en arrays ordenados: la búsqueda desciende a $O(\log n)$ si se utilizan algoritmos como **búsqueda binaria**.
- Inserción y eliminación al inicio o en el medio: $O(n)$ en el peor caso, porque hay que desplazar elementos (ver "Inserción y eliminación").

Es requerido que el array respete estas complejidades debido a su representación contigua en memoria.

### Inserción y eliminación

Un array de tamaño fijo no tiene inserción ni eliminación nativas, porque su tamaño no puede cambiar. Lo que sí puede hacerse es simularlas sobre un array con lugar libre, y eso obliga a **desplazar elementos** para mantener la contigüidad.

Por ejemplo, para insertar el 15 en el índice 1 de `[10, 20, 30, _]` (capacidad 4, con un lugar libre al final), hay que correr primero el 30 al índice 3, después el 20 al índice 2, y recién ahí escribir el 15:

```text
[10, 20, 30, _]    estado inicial
[10, 20, 30, 30]   el 30 pasa del índice 2 al 3
[10, 20, 20, 30]   el 20 pasa del índice 1 al 2
[10, 15, 20, 30]   se escribe el 15 en el índice 1
```

![Insertar el 15 en el índice 1 de un array: se desplazan el 30 y el 20 antes de escribirlo|560](array-insercion.svg)

La eliminación es simétrica: al quitar el 15 del índice 1, el 20 y el 30 se corren un lugar hacia la izquierda para cerrar el hueco.

En el peor caso (insertar o eliminar al inicio) se desplazan los $n$ elementos, por eso el costo es $O(n)$. Al final del array no hace falta desplazar nada, así que insertar o eliminar ahí cuesta $O(1)$ siempre que haya lugar libre.

### Detalles operativos

Como se detalló en la sección anterior, modificar la estructura interna es costoso debido a la naturaleza contigua de elementos en memoria.

En implementaciones estáticas de arrays, hay que cuidar el acceso fuera de rango, porque puede producir errores o dar lugar a vulnerabilidades como suele suceder con los arrays en lenguaje de programación C (out of range).

Por otra parte, si la implementación es dinámica, el cambio es notorio ya que requieren de realloc y copia de elementos cuando el array se llena.  

## 3. Implementación

### Idea de implementación

- Un bloque de memoria contigua  
- Un índice base  
- Cálculo directo de posiciones

### Invariantes

- Contigüidad de memoria (los elementos permanecen contiguos)  
- Homogeneidad de tipo de dato
- Tamaño consistente  
- Los índices deben mantenerse válidos (0 <= i < logitud-array)

### Ejemplo de código

Los ejemplos en Python usan la lista y el módulo `array`, que son **arreglos dinámicos**: se redimensionan solos, por lo que `insert`, `append` y `pop` cambian la cantidad de elementos. Un array de tamaño fijo, como el descripto en esta página, no ofrece esas operaciones de forma nativa. Cada vez que se inserta o elimina en el medio o al inicio, hay que desplazar los elementos siguientes (ver "Inserción y eliminación").

```python
# Crear un arreglo en Python usando lista
# (una lista de Python es un arreglo dinámico: crece y se achica sola)

arr = [10, 20, 30]

# Acceso
print(arr[1])  # 20

# Inserción (desplaza los elementos siguientes: O(n))
arr.insert(1, 15)  # [10, 15, 20, 30]

# Eliminación (desplaza los elementos siguientes: O(n))
arr.pop(2)  # [10, 15, 30]
```

```python
# Ejemplo usando el módulo array (colección homogénea y eficiente en memoria)

from array import array

a = array('i', [10, 20, 30])  # 'i' = signed int
print(a[1])  # 20

a.insert(1, 15)  # array('i', [10, 15, 20, 30]): el array crece
a.append(40)     # agrega al final: el array crece de nuevo
removed = a.pop(2)  # devuelve 20

print(a, removed)

# Nota: `array` solo admite tipos básicos de C (enteros, como 'i', y decimales,
# como 'f' y 'd') y usa un typecode fijo, por lo que es más compacto que una
# lista para datos homogéneos.
```

```python
# Ejemplo usando numpy (arrays numéricos multidimensionales y operaciones vectorizadas)

import numpy as np

na = np.array([10, 20, 30], dtype=np.int32)
print(na[1])  # 20

# Operaciones vectorizadas (sumar 1 a todos los elementos)
print(na + 1)  # [11 21 31]

# Arrays 2D / matrices
mat = np.array([[1, 2, 3], [4, 5, 6]], dtype=np.float64)
print(mat.shape)  # (2, 3)

# Acceso y slicing eficiente
print(mat[:, 1])  # columna 1 -> [2. 5.]
```

Es necesario recordar que para programar de forma segura, los índices deben de cuidarse para evitar accesos fuera de rango y tener en cuenta el costo de inserciones/eliminaciones para grandes conjuntos de datos.

## 4. Uso y criterio

### Casos de uso

- **Listas de datos fijos:** Ideal para días de la semana, meses del año o configuraciones que no cambian.  
- **Acceso frecuente a elementos por índice**  
- **Procesamiento matemático:** Matrices y vectores (muy comunes en gráficos 2D/3D y Machine Learning).  
- **Implementación de otras estructuras:** Son la base para construir Pilas (Stacks), Colas (Queues) o Tablas Hash.  
- **Buffer de datos:** Para almacenar temporalmente paquetes de datos que llegan a través de una red o lectura de archivos

### Cuándo NO usarlo

- **Cuando el tamaño es desconocido:** Si no sabes cuántos elementos tendrás y estos crecen constantemente, un array estático generará problemas.  
- **Inserciones/Eliminaciones frecuentes:** Si necesitas meter o sacar elementos en medio de la lista constantemente, el rendimiento será pobre.  
- **Datos heterogéneos:** Si necesitas mezclar diferentes datos (strings, ints y objetos) en un lenguaje de tipado fuerte, el array no es la mejor opción.

### Comparaciones

**Comparación con Listas Enlazadas (Linked Lists)**: Mientras que el array permite acceso directo a los elementos en tiempo $O(1)$, una lista enlazada requiere recorrer los nodos secuencialmente para acceder a una posición determinada.
Por lo tanto, operar sobre una posición arbitraria dentro de una lista enlazada tiene un costo $O(n)$.
Además, las listas enlazadas utilizan memoria dinámica, lo que les permite ajustar su tamaño según sea necesario, a diferencia de los arrays que requieren memoria contigua.

### Ventajas / desventajas

| Ventajas | Desventajas |
| ----- | ----- |
| **Acceso rápido:** Podes acceder a cualquier elemento instantáneamente si conoces su índice (Complejidad $O(1)$ ). | **Tamaño fijo:** Una vez definido el tamaño, no se puede cambiar. Tienes que crear uno nuevo y copiar los datos. |
| **Eficiencia de memoria:** No desperdician espacio en punteros o metadatos adicionales (como las listas enlazadas). | **Costo de inserción/borrado:** Para insertar un elemento al inicio, es inevitable "empujar" todos los demás hacia adelante (Complejidad $O(n)$ ). |
| **Simplicidad:** Son fáciles de entender y están disponibles en prácticamente todos los lenguajes de programación. | **Memoria contigua:** Requieren un bloque de memoria ininterrumpido; si la memoria está muy fragmentada, es posible que la creación del array falle. |

### Señales de reconocimiento

- Se necesita acceso por índice  
- Los datos tienen tamaño conocido  
- Se realizan muchas lecturas y pocas modificaciones

## 5. Relaciones y extensiones

### Variantes

- Vectores (Arreglos dinámicos): Clases que encapsulan un array y se redimensionan automáticamente cuando se llenan.  
- Matrices: Arreglos multidimensionales (arreglos de arreglos) para representar datos tabulares o espaciales.

### Relación con otras estructuras

El array es base para matrices, [[dynamic array]], heaps binarios (representados implícitamente en arrays mediante índices), [[stack]], queues (implementables sobre arrays) y [[hash table]]. También aparece como soporte en algoritmos de ordenamiento y búsqueda.

### Notas avanzadas

En arquitecturas modernas, el array se beneficia enormemente del caché de la CPU debido a la localidad de los datos; al estar contiguos, el procesador puede precargar bloques enteros, acelerando el procesamiento secuencial.

**Persistencia**: no es una buena base para estructuras persistentes. Modificar una versión sin destruir la anterior implica copiar el array completo $O(n)$, ya que no permite compartir eficientemente partes de la estructura entre versiones.

**Concurrencia**: escribir el mismo elemento desde varios hilos sin sincronización produce una condición de carrera que puede corromper el dato. Incluso escribir elementos distintos pero vecinos tiene costo: por la misma localidad de caché que acelera el acceso secuencial, los hilos terminan compitiendo por la misma línea de caché aunque no compartan ningún dato. Esto se conoce como false sharing y degrada el rendimiento aunque el resultado siga siendo correcto.

**Aleatoriedad**: el acceso en $O(1)$ hace del array la estructura ideal cuando un algoritmo necesita acceder o intercambiar posiciones elegidas al azar.

## 6. Referencias y recursos

- [[COR2011]] - Chapter 10.
- [[LAF2002]] - Chapter 2.
