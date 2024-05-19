# Asociación Obligatoria de Bonos a Vehículos

* Status: proposed
* Date: 2024-05-19

## Context and Problem Statement

En el sistema de gestión de parking, se debe abordar el requisito de que un bono no puede existir si no está asociado a un vehículo. Es crucial garantizar que todos los bonos estén vinculados a un vehículo específico para mantener la integridad de los datos.

## Considered Options

* Permitir Bonos Independientes: Mantener la posibilidad de crear bonos que no estén asociados a ningún vehículo en particular, lo que brinda flexibilidad pero podría generar inconsistencias en los datos.
* Requerir Asociación con Vehículo: Hacer obligatoria la asociación de cada bono con un vehículo específico para asegurar que todos los bonos estén vinculados a un vehículo y evitar inconsistencias en los datos.

## Decision Outcome

Chosen option: "Requerir Asociación con Vehículo: Hacer obligatoria la asociación de cada bono con un vehículo específico para asegurar que todos los bonos estén vinculados a un vehículo y evitar inconsistencias en los datos.", because La decisión de requerir la asociación de bonos con vehículos específicos es fundamental para mantener la coherencia de los datos y asegurar que el sistema refleje con precisión la relación entre bonos y vehículos. Al hacer obligatoria esta asociación, se evitan posibles inconsistencias y se facilita la gestión y el mantenimiento del sistema.