## Divide y vencerás

El problema se va dividiendo para encontrar una solución óptima.


**Código del método secuencial (de la imagen):**
```java
public static int Secuencial(int[] T, int x) {
    int Encontrado = -1;
    int i = 0;
    while (Encontrado == -1 && i < T.length) {
        if (T[i] == x) {
            Encontrado = 1;
        }
        i++;
    }
    return Encontrado;
}
```
## Búsqueda Binaria

La Búsqueda Binaria es un algoritmo eficiente para encontrar un elemento específico en una lista o arreglo **ordenado**. Su estrategia se basa en el principio de "Divide y Vencerás", reduciendo repetidamente a la mitad la porción de la lista donde se busca el elemento.

**Funcionamiento:**
1.  Se compara el elemento buscado con el elemento central del arreglo.
2.  Si son iguales, el elemento ha sido encontrado.
3.  Si el elemento buscado es menor que el central, la búsqueda continúa solo en la mitad izquierda del arreglo.
4.  Si el elemento buscado es mayor que el central, la búsqueda continúa solo en la mitad derecha del arreglo.
5.  Este proceso se repite hasta encontrar el elemento o hasta que el rango de búsqueda se reduzca a cero (lo que significa que el elemento no está presente).

### Complejidad y Eficiencia

La eficiencia de la búsqueda binaria es significativamente superior a la de la búsqueda secuencial, especialmente en arreglos grandes. Su rendimiento se analiza en términos de la cantidad de comparaciones necesarias:

* **Mejor Caso:** $O(1)$
    * El elemento buscado se encuentra exactamente en la posición central del arreglo en la primera comparación. Solo se requiere una única comparación.

* **Peor Caso:** $O(\log_2 n)$
    * El elemento buscado se encuentra en uno de los extremos del arreglo, o no está presente. En este escenario, el algoritmo divide el arreglo repetidamente a la mitad hasta aislar la posición, lo que implica aproximadamente $\log_2 n$ comparaciones.

* **Caso Promedio:** $O(\log_2 n)$
    * En promedio, la cantidad de comparaciones también se acerca a $\log_2 n$. Aunque la fórmula $\log_2(n/2)$ se menciona, en el contexto de la notación de la complejidad asintótica (Big O), tanto $\log_2 n$ como $\log_2(n/2)$ se simplifican a $O(\log n)$ ya que las constantes multiplicativas y aditivas se ignoran.

