# Análisis de la función de Fibonacci en Java

## 1. Identificar las concurrencias

La función `fibonacci(n)` definida recursivamente genera un **árbol de llamadas**. Cada llamada a `fibonacci(n)` invoca **dos subllamadas**:

```java
public static int fibonacci(int n) {
    if (n <= 1) {
        return n;
    } else {
        return fibonacci(n - 1) + fibonacci(n - 2);
    }
}
```

Esto produce una gran cantidad de llamadas repetidas, especialmente para valores grandes de `n`.  
La **complejidad temporal** es:

```
T(n) = T(n - 1) + T(n - 2) + O(1)
```

Lo que implica que el número total de llamadas crece de forma exponencial:

```
T(n) ∈ O(2^n)
```

## 2. Ecuación de recurrencia

La función `fibonacci(n)` implementa la siguiente **ecuación de recurrencia**:

```
F(n) =
  0                       si n = 0
  1                       si n = 1
  F(n - 1) + F(n - 2)     si n > 1
```

## 3. Ecuación general y demostración

La ecuación de recurrencia:

```
F(n) = F(n - 1) + F(n - 2)
```

tiene una solución cerrada llamada **fórmula de Binet**:

```
F(n) = (φ^n - ψ^n) / √5
```

donde:

- φ = (1 + √5) / 2 ≈ 1.61803 (número áureo)
- ψ = (1 - √5) / 2 ≈ -0.61803

---

### Demostración paso a paso

1. Suponemos una solución de la forma:

```
F(n) = r^n
```

2. Sustituimos en la ecuación de recurrencia:

```
r^n = r^{n-1} + r^{n-2}
```

Dividimos ambos lados entre `r^{n-2}`:

```
r^2 = r + 1
```

3. Resolvemos la ecuación cuadrática:

```
r^2 - r - 1 = 0
```

Usando la fórmula general:

```
r = (1 ± √5) / 2
```

Por tanto, las raíces son:

```
r₁ = φ = (1 + √5) / 2
r₂ = ψ = (1 - √5) / 2
```

##  Resultados
![image](https://github.com/user-attachments/assets/ccfc9a06-de8c-4219-b919-78b721fc972b)
