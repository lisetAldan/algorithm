# Algoritmos de Ordenamiento - Implementación Stepper

## Integrantes
- Sanchez, Rocio Micaela
- Aldana, Lisette angeles 

## Algoritmos implementados
- Bubble Sort 
- Selection Sort
- Insertion Sort 
- Plantilla base para algoritmos de ordenamiento (sort_template.py)

## Decisiones de implementación
Se utilizó un enfoque *stepper*, donde cada algoritmo avanza un solo paso por llamada a `step()`.  
Esto permite visualizar comparaciones, intercambios y cambios de estado de forma precisa.  
Cada algoritmo mantiene su propio conjunto de punteros (`i`, `j`, `min_idx`, etc.) para simular el comportamiento de los bucles internos de manera manual.  
Se optó por intercambios directos con asignación paralela y por evitar estructuras auxiliares para mantener claridad y simplicidad.

---
