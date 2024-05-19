# Optimización del Proceso de Entrada y Salida de Vehículos en el Parking

* Status: proposed
* Date: 2024-05-19

## Context and Problem Statement

Durante el desarrollo del sistema de gestión de parking, se identificó un problema en el proceso de entrada y salida de vehículos. Se observó que cada vez que un vehículo entraba, se creaba una nueva instancia del mismo, lo que podía resultar en la existencia de múltiples instancias de vehículos con la misma matrícula, algunas con bono y otras sin bonos, sin estar sincronizadas entre sí. Esto generaba inconsistencias en el sistema y podría llevar a un comportamiento no deseado.

## Considered Options

* Mantener el Proceso Actual: Continuar con el proceso actual de creación de nuevas instancias de vehículos cada vez que un vehículo entra al parking.
* Optimizar la Búsqueda del Vehículo en el Historial: Modificar el proceso para buscar el vehículo en el historial antes de crear una nueva instancia, evitando la duplicación de vehículos y garantizando la sincronización de la información, especialmente en relación con los bonos.

## Decision Outcome

Chosen option: "Optimizar la Búsqueda del Vehículo en el Historial: Modificar el proceso para buscar el vehículo en el historial antes de crear una nueva instancia, evitando la duplicación de vehículos y garantizando la sincronización de la información, especialmente en relación con los bonos.", because Esta decisión se basa en la necesidad de mejorar la eficiencia y la integridad del sistema al evitar la creación innecesaria de nuevas instancias de vehículos. Al buscar el vehículo en el historial antes de crear una nueva instancia, se asegura que la información de los bonos y otras características del vehículo esté sincronizada correctamente.