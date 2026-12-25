# Recorridos iterativos de árboles binarios y algoritmo de Huffman

## Descripción

Este proyecto desarrolla e ilustra diferentes algoritmos para el recorrido y procesamiento de árboles binarios mediante Python, como parte de la asignatura **Programación Científica y HPC**.

El trabajo aborda tres tareas principales: recorridos iterativos en profundidad, recorrido iterativo en amplitud y construcción y recorrido de árboles de Huffman. Se presentan las estructuras de datos utilizadas, su justificación, funcionamiento, complejidad computacional y ejemplos de ejecución.

## Algoritmos implementados

### 1. Recorridos iterativos en profundidad

Se implementan dos modalidades de recorrido sobre árboles binarios:

- **Preorden:** visita primero la raíz, después el subárbol izquierdo y finalmente el derecho.
- **En orden:** visita primero el subárbol izquierdo, después la raíz y finalmente el derecho.

Ambos recorridos utilizan una estructura de tipo pila para gestionar los nodos pendientes de procesamiento.

### 2. Recorrido iterativo en amplitud

Se implementa el recorrido por niveles (*Breadth-First Search* o BFS), utilizando una cola para procesar los nodos en el orden en que se descubren.

### 3. Algoritmo de Huffman

Se desarrolla una implementación de árboles de Huffman para la generación de códigos binarios a partir de las frecuencias de los símbolos.

Se incluyen las siguientes funcionalidades:

- Construcción del árbol a partir de frecuencias.
- Generación de códigos binarios para cada símbolo.
- Consulta de códigos asociados a símbolos.
- Codificación de cadenas de texto.
- Decodificación de secuencias binarias.

## Estructuras de datos utilizadas

- **Pilas:** para los recorridos iterativos en profundidad.
- **Colas:** para el recorrido en amplitud.
- **Montículos mínimos (`heapq`):** para construir eficientemente el árbol de Huffman.
- **Diccionarios:** para almacenar los códigos y facilitar las operaciones de consulta y decodificación.

## Análisis computacional

El notebook incorpora el análisis de complejidad temporal de los algoritmos implementados. Entre los resultados analizados se encuentran:

- Recorridos en profundidad: \(O(n)\).
- Recorrido en amplitud: \(O(n)\).
- Consulta de códigos Huffman mediante diccionarios: \(O(1)\).
- Decodificación Huffman: depende de la longitud de la secuencia binaria procesada.

## Tecnologías utilizadas

- Python 3.
- Jupyter Notebook.
- `collections.deque`.
- `heapq`.

## Estructura del proyecto

```text
recorridos-arboles-binarios-huffman/
├── README.md
├── LICENSE
└── recorridos_arboles_binarios_huffman.ipynb
```

## Ejecución

1. Clonar o descargar este repositorio.
2. Abrir el archivo `recorridos_arboles_binarios_huffman.ipynb` mediante Jupyter Notebook, JupyterLab o Google Colab.
3. Ejecutar las celdas en orden para reproducir las implementaciones y ejemplos.

## Autor

Leonel Antonio Prudencio Castro

## Licencia

Este proyecto se distribuye bajo la licencia MIT.
