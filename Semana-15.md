# Algoritmo probabilista
Fabula: Tesoro, dragón y elfo
## Contexto de la algoritmia
Cuando en la algoritmia se enfrenta a una decisión, a veces es necesario seguir un curso de acción aleatorio, El algoritmo puede comportarse diferente con el mismo set de datos

A un algoritmo determinista no se le puede hacer que no acabe su ejecución
Se le puede permitir que ocurra con una probabilidad muy pequeña, si ocurre aborta la ejecución
Puede encontrar varias soluciones con distintos datos
Puede equivocarse con una probabilidad pequeña 
El análisis de estos datos es muy difícil

Tiempo esperado de ejecución de un algoritmo probabilista, sobre una entrada fija considerando el promedio de las distintas elecciones aleatorias

Variabilidad, lo que varia es el comportamiento interno
Su uso es para evaluar el comportamiento esperado con aleatoriedad

## CASOS
Generacion de numeros pseudoaleatorios // Son valores generados que simulan un comportamiento aleatorio
Algoritmos proabilistas
Algoritmos de montecarlo
Algoritmos de las vegas

Probabilidad

## Taller: Implementar 
```java
public class CongruenciaLineal {

 public static void main(String[] args) {
     
        long m = 4294967296L;
        long a = 1664525L;
        long c = 1013904223L;
        long x = 1537L; // Semilla dada x el estudiante
        int cantidad = 100;

        double[] secuencia = new double[cantidad];

        // Generar secuencia de números normalizados
        for (int i = 0; i < cantidad; i++) {
            x = (a * x + c) % m;
            secuencia[i] = x / (double) m;
        }

        // Mostrar los primeros 10 números generados
        System.out.println("Primeros 10 valores generados:");
        for (int i = 0; i < 10; i++) {
            System.out.printf("%.4f%n", secuencia[i]);
        }

        // Contar cuántos números caen en cada intervalo
        int[] intervalos = new int[5];

        for (double num : secuencia) {
            if (num >= 0.0 && num < 0.2) intervalos[0]++;
            else if (num >= 0.2 && num < 0.4) intervalos[1]++;
            else if (num >= 0.4 && num < 0.6) intervalos[2]++;
            else if (num >= 0.6 && num < 0.8) intervalos[3]++;
            else if (num >= 0.8 && num < 1.0) intervalos[4]++;
        }

        // Mostrar distribución
        System.out.println("\nDistribución de números:");
        System.out.println("[0.0, 0.2): " + intervalos[0]);
        System.out.println("[0.2, 0.4): " + intervalos[1]);
        System.out.println("[0.4, 0.6): " + intervalos[2]);
        System.out.println("[0.6, 0.8): " + intervalos[3]);
        System.out.println("[0.8, 1.0): " + intervalos[4]);


    }
}
```
Responder:<br>
¿La distribución es aproximadamente uniforme?<br>
La distribución al ser aleatoria no es 100% uniforme pero no hay un rango de números donde hay muy pocos o uno donde hay demasiados a comparación <br><br>
¿Qué efecto tiene cambiar la semilla?<br>
Cambiar la semilla cambia los valores que el programa genera en el caso de cambiar la semilla de 1537 a 1522 veo que la distribución de números es mas uniforme de un promedio de 14-25 a un promedio de 18-21