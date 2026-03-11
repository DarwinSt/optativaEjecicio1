# Taller: Concurrencia y Paralelismo en Java

Proyecto Spring Boot (Java 21) con arquitectura en capas para el **Ejercicio 1 – Paralelismo**.

## Ejercicio 1 – Paralelismo

- Calcula la **suma de 1 a 1.000.000** usando **4 hilos** en paralelo.
- División del trabajo:
  - **Hilo 1:** 1 – 250.000  
  - **Hilo 2:** 250.001 – 500.000  
  - **Hilo 3:** 500.001 – 750.000  
  - **Hilo 4:** 750.001 – 1.000.000  
- Se usa `Runnable` y `Thread`; el hilo principal espera con `join()` antes de mostrar el resultado.
- Resultado esperado: **500.000.500.000** (fórmula n(n+1)/2).

## Estructura (arquitectura en capas)

```
src/main/java/com/fet/optativa/concurrencia/
├── ConcurrenciaApplication.java    # Entrada Spring Boot
├── controller/
│   └── SumaParalelaRunner.java     # Capa presentación: ejecuta al arrancar y muestra en consola
├── service/
│   └── SumaParalelaService.java    # Capa servicio: reparte trabajo en 4 hilos y suma total
└── domain/
    └── SumaRangoTask.java          # Tarea Runnable: suma un rango [inicio, fin]
```

## Cómo ejecutar

- **Con Maven** (en la raíz del proyecto, es decir dentro de `ejercicio1`):
  ```bash
  mvn spring-boot:run
  ```
- **Desde el IDE**: abrir la carpeta `ejercicio1` como proyecto y ejecutar la clase `ConcurrenciaApplication` (main).

En consola verás la suma total y el tiempo de ejecución.
