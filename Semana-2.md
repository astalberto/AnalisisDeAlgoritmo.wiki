## Analisis empirico
En la ejecucion del codigo se especifica formas de medir el tiempo de ejecucion, probando con distintas entradas de distintos tamaños y se representa los resultados
### Desventajas
Es necesario ya codificarlo lo cual si se requiere un cambio, es necesario cambiar el codigo y realizar nuevamente las pruebas
## Analisis teorico
Determinar de forma matematica la cantidad de recursos que utiliza en funcion del tiempo de ejecucion. A comparacion del analisis empirico este se lo puede realizar en pseudocodigo
## Eficiencia de algoritmos
Lo que importa no es solo que el algoritmo funcione, sino qué tan rápido y qué tantos recursos usa.
Para eso usamos la notación O grande:

O(1): súper rápido, no importa el tamaño de la entrada

O(n): crece lineal con la entrada

O(n2): ya se empieza a poner pesado con datos grandes

O(logn): muy eficiente (como en búsqueda binaria)

O(nlogn): típico de buenos algoritmos de ordenamiento (merge, quick)

O(n!): imprácticos si n crece (evitar)

Se analiza el peor caso, aunque también se puede utilizar el mejor y el promedio

## Caso medio
No siempre se da el peor caso. A veces el algoritmo se comporta mejor en promedio.
El caso medio es básicamente “¿cuánto tarda en una entrada cualquiera?”, asumiendo que todas son igual de probables
Ej: búsqueda lineal

En la práctica sirve para comparar algoritmos que son malos en el peor caso pero buenos en promedio

![image](https://github.com/user-attachments/assets/c6622716-c7d7-4c9d-9cb7-6c2dfa32e4dc) <br>
Toma un sub-arreglo A[p...r] y lo divide en dos sub-arreglos temporales, L  y R

Compara los elementos más pequeños de L y R y los coloca de forma ordenada de nuevo en el sub-arreglo original A[p...r]

Una vez que uno de los sub-arreglos temporales se vacía, copia los elementos restantes del otro sub-arreglo al final de A[p...r]
