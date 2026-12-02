# Tarea-Recursion-y-Combinatoria

# Factorial, Permutaciones y Combinaciones con Recursión

En esta actividad se implementan y analizan tres algoritmos fundamentales: factorial, permutaciones y combinaciones.
El trabajo se desarrolla en Python y contiene explicaciones, pseudocódigo, implementaciones, ejemplos, árboles de búsqueda y comprobaciones mediante fórmulas matemáticas.

## Objetivo

Comprender cómo funciona la recursión e implementarla para calcular factoriales, generar permutaciones y obtener combinaciones, identificando cuándo el orden de los elementos importa y cuándo no.

## Comparación y fórmulas

| Concepto | ¿Importa el orden? | Fórmula principal |
| :--- | :---: | :--- |
| Factorial | — | $$n!$$ |
| Permutaciones completas | Sí | $$P(n) = n!$$ |
| Permutaciones parciales | Sí | $$P(n, r) = \frac{n!}{(n - r)!}$$ |
| Permutaciones con repetición | Sí | $$PR = \frac{n!}{a! \cdot b! \cdot c! \cdots}$$ |
| Combinaciones sin repetición | No | $$C(n, r) = \frac{n!}{r! \cdot (n - r)!}$$ |
| Combinaciones con repetición | No | $$CR(n, r) = \frac{(n + r - 1)!}{r! \cdot (n - 1)!}$$ |

### Relación entre permutaciones y combinaciones

$$C(n, r) = \frac{P(n, r)}{r!} = \frac{n!}{r! \cdot (n - r)!}$$

## Cómo ejecutar la actividad
1. Abre el archivo Recursion_y_combinatoria_desarrollado.ipynb en Google Colab 
2. Ejecuta las celdas en orden, de arriba hacia abajo.
3. Revisa las explicaciones y los resultados que aparecen debajo de cada bloque de código.
4. Modifica los valores de prueba para observar cómo cambian los resultados.

## Cómo consultar el programa
- **Google Colab:** [Ver y ejecutar el programa](https://colab.research.google.com/drive/11ZLuS-4Z9xlIY5WRF7cPPZAvfE2LrQKR#scrollTo=9d70489e).
- **Archivo IPYNB:** También puedes consultar y ejecutar el programa desde `Recursion_y_combinatoria_desarrollado.ipynb`, incluido en este repositorio.
- **Archivo PY:** Para consultar únicamente el código fuente, abre el archivo `Recursion_y_combinatoria.py`.
