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
| Permutaciones circulares | Sí (relativo) | $$PC(n) = (n - 1)!$$ |
| Combinaciones sin repetición | No | $$C(n, r) = \frac{n!}{r! \cdot (n - r)!}$$ |
| Combinaciones con repetición | No | $$CR(n, r) = \frac{(n + r - 1)!}{r! \cdot (n - 1)!}$$ |

### Relación entre permutaciones y combinaciones

$$C(n, r) = \frac{P(n, r)}{r!} = \frac{n!}{r! \cdot (n - r)!}$$
