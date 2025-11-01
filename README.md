#include <iostream>
#include <iomanip>
#include <string>

using namespace std;

// Constante para el tamaño de la matriz
const int N = 3;

// Función para leer los elementos de una matriz NxN
void leerMatriz(int matriz[N][N], const string& nombre) {
    cout << "\n--- Ingrese los elementos de la Matriz " << nombre << " (" << N << "x" << N << ") ---" << endl;
    for (int i = 0; i < N; ++i) {
        for (int j = 0; j < N; ++j) {
            cout << "Elemento [" << i + 1 << "][" << j + 1 << "]: ";
            // Leer el valor del usuario y guardarlo en la posición [i][j]
            cin >> matriz[i][j];
        }
    }
}

// Función para imprimir una matriz NxN
void imprimirMatriz(int matriz[N][N], const string& nombre) {
    cout << "\nMatriz " << nombre << ":" << endl;
    for (int i = 0; i < N; ++i) {
        for (int j = 0; j < N; ++j) {
            // Usamos setw(5) para alinear la salida
            cout << setw(5) << matriz[i][j];
        }
        cout << endl;
    }
}

// Función principal
int main() {
    // Declaración de las matrices
    int A[N][N];
    int B[N][N];
    int C[N][N]; // Matriz resultante (A + B)

    // 1. Lectura de las matrices A y B
    leerMatriz(A, "A");
    leerMatriz(B, "B");

    // 2. Suma de matrices: C = A + B
    cout << "\n--- Calculando la Suma de Matrices: C = A + B ---" << endl;
    
    for (int i = 0; i < N; ++i) {
        for (int j = 0; j < N; ++j) {
            C[i][j] = A[i][j] + B[i][j];
        }
    }

    // 3. Impresión de las matrices y el resultado
    imprimirMatriz(A, "A (Ingresada)");
    imprimirMatriz(B, "B (Ingresada)");
    imprimirMatriz(C, "C (Resultado de A + B)");

    return 0;
}
