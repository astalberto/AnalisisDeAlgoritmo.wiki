# Multiplicacion de matrices 
## Algoritmo de Strassen - Codificar de manera recursiva
```java
public class AlgoritmoStrassen {

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        Random rand = new Random();

        System.out.print("Ingrese el tamaño de la matriz (n x n): ");
        int n = scanner.nextInt();
        int tamano = nextPowerOfTwo(n);

        int[][] A = new int[tamano][tamano];
        int[][] B = new int[tamano][tamano];

        // Llenar las matrices con números aleatorios entre 1 y 20
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                A[i][j] = rand.nextInt(20) + 1;
                B[i][j] = rand.nextInt(20) + 1;
            }
        }

        System.out.println("\nMatriz A:");
        printMatrix(A, n);
        System.out.println("\nMatriz B:");
        printMatrix(B, n);

        int[][] C = strassen(A, B);

        System.out.println("\nResultado A x B:");
        printMatrix(C, n);
    }

    public static int[][] strassen(int[][] A, int[][] B) {
        int n = A.length;

        // Caso base: matrices de 1x1
        if (n == 1) {
            int[][] result = new int[1][1];
            result[0][0] = A[0][0] * B[0][0];
            return result;
        }

        int newSize = n / 2;

        // Dividir matrices A y B en 4 submatrices cada una
        int[][] A11 = new int[newSize][newSize];
        int[][] A12 = new int[newSize][newSize];
        int[][] A21 = new int[newSize][newSize];
        int[][] A22 = new int[newSize][newSize];
        int[][] B11 = new int[newSize][newSize];
        int[][] B12 = new int[newSize][newSize];
        int[][] B21 = new int[newSize][newSize];
        int[][] B22 = new int[newSize][newSize];

        // Copiar valores a las submatrices correspondientes
        for (int i = 0; i < newSize; i++) {
            for (int j = 0; j < newSize; j++) {
                A11[i][j] = A[i][j];
                A12[i][j] = A[i][j + newSize];
                A21[i][j] = A[i + newSize][j];
                A22[i][j] = A[i + newSize][j + newSize];

                B11[i][j] = B[i][j];
                B12[i][j] = B[i][j + newSize];
                B21[i][j] = B[i + newSize][j];
                B22[i][j] = B[i + newSize][j + newSize];
            }
        }
        // Aplicar las 7 multiplicaciones recursivas de Strassen
        int[][] M1 = strassen(sumaMatriz(A11, A22), sumaMatriz(B11, B22));
        int[][] M2 = strassen(sumaMatriz(A21, A22), B11);
        int[][] M3 = strassen(A11, restarMatriz(B12, B22));
        int[][] M4 = strassen(A22, restarMatriz(B21, B11));
        int[][] M5 = strassen(sumaMatriz(A11, A12), B22);
        int[][] M6 = strassen(restarMatriz(A21, A11), sumaMatriz(B11, B12));
        int[][] M7 = strassen(restarMatriz(A12, A22), sumaMatriz(B21, B22));

        // Combinar resultados para formar las submatrices del resultado final
        int[][] C11 = sumaMatriz(restarMatriz(sumaMatriz(M1, M4), M5), M7);
        int[][] C12 = sumaMatriz(M3, M5);
        int[][] C21 = sumaMatriz(M2, M4);
        int[][] C22 = sumaMatriz(restarMatriz(sumaMatriz(M1, M3), M2), M6);
        
        // Unir submatrices en una sola matriz de tamaño n x n
        int[][] C = new int[n][n];
        for (int i = 0; i < newSize; i++) {
            for (int j = 0; j < newSize; j++) {
                C[i][j] = C11[i][j];
                C[i][j + newSize] = C12[i][j];
                C[i + newSize][j] = C21[i][j];
                C[i + newSize][j + newSize] = C22[i][j];
            }
        }

        return C;
    }

    public static int[][] sumaMatriz(int[][] A, int[][] B) {
        int n = A.length;
        int[][] result = new int[n][n];
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                result[i][j] = A[i][j] + B[i][j];
            }
        }
        return result;
    }

    public static int[][] restarMatriz(int[][] A, int[][] B) {
        int n = A.length;
        int[][] result = new int[n][n];
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                result[i][j] = A[i][j] - B[i][j];
            }
        }
        return result;
    }

    public static void printMatrix(int[][] matrix, int tamanioReal) {
        for (int i = 0; i < tamanioReal; i++) {
            for (int j = 0; j < tamanioReal; j++) {
                System.out.printf("%4d", matrix[i][j]);
            }
            System.out.println();
        }
    }

    // Retorna la siguiente potencia de 2 mayor o igual a n
    public static int nextPowerOfTwo(int n) {
        int power = 1;
        while (power < n) {
            power *= 2;
        }
        return power;
    }
}
```
## Resultado Ejecucion

<img width="431" height="322" alt="image" src="https://github.com/user-attachments/assets/ea6ace73-7764-4ddf-8d12-c83099b33617" />


