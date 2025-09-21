parcial1.c
#include <stdio.h>

#define NUM_ESTUDIANTES 5

typedef struct {
    int codigo;
    float nota;
} Estudiante;

// Datos predefinidos
Estudiante estudiantes[NUM_ESTUDIANTES] = {
    {2024103, 3.5},
    {2024101, 4.5},
    {2024105, 2.8},
    {2024102, 3.9},
    {2024104, 4.2}
};

// Función recursiva para encontrar la nota máxima
float nota_maxima(Estudiante est[], int n) {
    if (n == 1)
        return est[0].nota;

    float max_restante = nota_maxima(est, n - 1);
    return (est[n - 1].nota > max_restante) ? est[n - 1].nota : max_restante;
}

// Función recursiva para calcular el promedio
float promedio(Estudiante est[], int n) {
    if (n == 1)
        return est[0].nota;

    return ((promedio(est, n - 1) * (n - 1)) + est[n - 1].nota) / n;
}

// Función auxiliar para encontrar el índice del mínimo
int indice_minimo(Estudiante est[], int inicio, int n) {
    if (inicio == n - 1)
        return inicio;

    int min_index = indice_minimo(est, inicio + 1, n);
    return (est[inicio].codigo < est[min_index].codigo) ? inicio : min_index;
}

// Función recursiva para ordenar con selection sort
void ordenar_por_codigo(Estudiante est[], int inicio, int n) {
    if (inicio >= n - 1)
        return;

    int min_index = indice_minimo(est, inicio, n);

    // Intercambiar
    if (min_index != inicio) {
        Estudiante temp = est[inicio];
        est[inicio] = est[min_index];
        est[min_index] = temp;
    }

    ordenar_por_codigo(est, inicio + 1, n);
}

// Función para mostrar estudiantes
void mostrar_estudiantes(Estudiante est[], int n) {
    printf("Lista de Estudiantes:\n");
    for (int i = 0; i < n; i++) {
        printf("Código: %d, Nota: %.2f\n", est[i].codigo, est[i].nota);
    }
}

int main() {
    int opcion;

    do {
        printf("\n--- Menú ---\n");
        printf("1. Buscar la Nota Máxima del Curso\n");
        printf("2. Calcular el Promedio del Curso\n");
        printf("3. Ordenar Códigos de Estudiantes (Selection Sort Recursivo)\n");
        printf("4. Salir\n");
        printf("Seleccione una opción: ");
        scanf("%d", &opcion);

        switch (opcion) {
            case 1:
                printf("Nota máxima: %.2f\n", nota_maxima(estudiantes, NUM_ESTUDIANTES));
                break;
            case 2:
                printf("Promedio del curso: %.2f\n", promedio(estudiantes, NUM_ESTUDIANTES));
                break;
            case 3:
                ordenar_por_codigo(estudiantes, 0, NUM_ESTUDIANTES);
                printf("Estudiantes ordenados por código:\n");
                mostrar_estudiantes(estudiantes, NUM_ESTUDIANTES);
                break;
            case 4:
                printf("Saliendo...\n");
                break;
            default:
                printf("Opción inválida.\n");
        }
    } while (opcion != 4);./parcial1


    return 0;
    
}



