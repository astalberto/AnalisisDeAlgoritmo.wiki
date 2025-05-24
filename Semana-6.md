# Recurrencias
Los algoritmos recursivos se expresan por medio de una expresion recursiva
Se define una funcion mediante una expresion que incluye una o mas instancias Ejemplo: n!

Sirven para determinan cotas asintoticas en algoritmos que presentan recursividad

## Soluciones
### Suposiciones inteligentes
* Calcular los primeros valores de la recurrencias
* Buscar una regularidad
* Inventar una forma general 
* Demostrar por induccion matematica u otro metodo

                n=0
t(n)={t(n-1)+1  n>0

## Estructuras de Control Fundamentales en Programación

### 1. Secuencial
Las instrucciones se ejecutan una tras otra en el orden en que están escritas. Es la forma básica de ejecución.

### 2. Condicional (if, if-else, switch)
Permite tomar decisiones: una parte del código se ejecuta solo si se cumple cierta condición.

### 3. Repetitiva (bucles)
Permite repetir un bloque de código varias veces:
- **while**: repite mientras la condición sea verdadera.
- **for**: repite un número determinado de veces.
- **do-while**: similar a `while`, pero garantiza al menos una ejecución.

### 4. Iterativa
Se refiere al uso de bucles (for/while) para repetir acciones. Muy útil para recorrer estructuras como listas o arreglos.

### 5. Llamadas Recursivas
Una función se llama a sí misma para resolver un problema dividiéndolo en subproblemas más pequeños. Necesita una condición base para terminar.

---

## Notación Big O

La **Notación Big O** describe cómo crece el tiempo de ejecución o el uso de memoria de un algoritmo en función del tamaño de entrada (`n`). Es fundamental para analizar y comparar la **eficiencia algorítmica**.

- **O(1)**: tiempo constante.
- **O(log n)**: tiempo logarítmico.
- **O(n)**: tiempo lineal.
- **O(n²)**: tiempo cuadrático.
- **O(2ⁿ)**: tiempo exponencial.
## Ejemplo en clases
![Imagen de WhatsApp 2025-05-24 a las 15 46 41_edadc702](https://github.com/user-attachments/assets/319ce417-803f-4fd6-b12c-ff3328314663)

## Obtenga el t(n) del siguiente algoritmo

```pascal
Procedure misterio(n: integer);
Var
  contador, i, j, k: integer;
Begin
  contador := 0;
  
  for i := 1 to n - 1 do
    for j := i + 1 to n do
      for k := 1 to j do
        contador := contador + 1;

End
```

![Imagen de WhatsApp 2025-05-24 a las 17 09 01_570a6ef4](https://github.com/user-attachments/assets/09dd18c6-86fc-4f87-9274-d040aef76cf5)
![Imagen de WhatsApp 2025-05-24 a las 17 08 37_c9dfa60b](https://github.com/user-attachments/assets/466ed947-8cb2-4dca-bf80-03d268edabe8)
