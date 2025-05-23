**Algoritmo: Multiplicación de Matrices**

a[m][n] <br>
b[n][p] <br>
c[m][p] <br>

for i = 1 to i <= m <br>
for j = 1 to j <= p <br>
c[i, j] = 0  <br>
for k = 1 to k <= n <br>
c[i, j] = c[i, j] + a[i, k] * b[k, j] <br> 

**Matrices de Entrada:**
* $A[2][2]$:
    ```
    [1, 3]
    [3, 4]
    ```
* $B[2][2]$:
    ```
    [2, 1]
    [2, 2]
    ```
* $C[2][2]$ (Matriz resultante, inicializada con ceros)

**Dimensiones:**
* $m = 2$ (filas de A)
* $n = 2$ (columnas de A / filas de B)
* $p = 2$ (columnas de B)

---

**Prueba de Escritorio Detallada:**

**Bucle Exterior (for i = 1 to m):**

**i = 1:** (Calculando la primera fila de la matriz $C$)
    * **Bucle Medio (for j = 1 to p):**

    * **j = 1:** (Calculando el elemento $C[1,1]$)
        * `C[1,1] = 0` (Inicialización)
        * **Bucle Interior (for k = 1 to n):**
            * **k = 1:** `C[1,1] = C[1,1] + A[1,1] * B[1,1]`
                `C[1,1] = 0 + 1 * 2 = 2`
            * **k = 2:** `C[1,1] = C[1,1] + A[1,2] * B[2,1]`
                `C[1,1] = 2 + 3 * 2 = 2 + 6 = 8`
        * **Valor final para `C[1,1]` es 8.**

    * **j = 2:** (Calculando el elemento $C[1,2]$)
        * `C[1,2] = 0` (Inicialización)
        * **Bucle Interior (for k = 1 to n):**
            * **k = 1:** `C[1,2] = C[1,2] + A[1,1] * B[1,2]`
                `C[1,2] = 0 + 1 * 1 = 1`
            * **k = 2:** `C[1,2] = C[1,2] + A[1,2] * B[2,2]`
                `C[1,2] = 1 + 3 * 2 = 1 + 6 = 7`
        * **Valor final para `C[1,2]` es 7.**

**i = 2:** (Calculando la segunda fila de la matriz $C$)
    * **Bucle Medio (for j = 1 to p):**

    * **j = 1:** (Calculando el elemento $C[2,1]$)
        * `C[2,1] = 0` (Inicialización)
        * **Bucle Interior (for k = 1 to n):**
            * **k = 1:** `C[2,1] = C[2,1] + A[2,1] * B[1,1]`
                `C[2,1] = 0 + 3 * 2 = 6`
            * **k = 2:** `C[2,1] = C[2,1] + A[2,2] * B[2,1]`
                `C[2,1] = 6 + 4 * 2 = 6 + 8 = 14`
        * **Valor final para `C[2,1]` es 14.**

    * **j = 2:** (Calculando el elemento $C[2,2]$)
        * `C[2,2] = 0` (Inicialización)
        * **Bucle Interior (for k = 1 to n):**
            * **k = 1:** `C[2,2] = C[2,2] + A[2,1] * B[1,2]`
                `C[2,2] = 0 + 3 * 1 = 3`
            * **k = 2:** `C[2,2] = C[2,2] + A[2,2] * B[2,2]`
                `C[2,2] = 3 + 4 * 2 = 3 + 8 = 11`
        * **Valor final para `C[2,2]` es 11.**

---

**Resultado Final (Matriz C):**

    [8 ,  7]
    [14, 11]

