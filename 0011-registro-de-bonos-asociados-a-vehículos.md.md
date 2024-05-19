# Registro de Bonos Asociados a Vehículos

* Status: proposed
* Date: 2024-05-19

## Context and Problem Statement

En el sistema de gestión de parking, se requiere establecer un repositorio para registrar todos los bonos asociados a vehículos específicos. Este repositorio debe mantener un registro completo de todos los bonos que ha tenido o tiene un vehículo determinado, lo que permite un seguimiento preciso de la historia de bonos de cada vehículo.

## Considered Options

* Crear un Repositorio de Bonos: Establecer un repositorio dedicado para almacenar información sobre los bonos asociados a vehículos, incluyendo detalles como el tipo de bono, la fecha de inicio y fin, y cualquier otra información relevante.
* Utilizar un Registro Integrado: Incorporar la funcionalidad de registro de bonos dentro del repositorio principal de vehículos, lo que simplifica la estructura del sistema pero podría generar complejidad adicional en la gestión de los datos.

## Decision Outcome

Chosen option: "Crear un Repositorio de Bonos: Establecer un repositorio dedicado para almacenar información sobre los bonos asociados a vehículos, incluyendo detalles como el tipo de bono, la fecha de inicio y fin, y cualquier otra información relevante.", because La decisión de establecer un repositorio de bonos dedicado proporciona una estructura clara y organizada para gestionar la información sobre los bonos asociados a vehículos. Esto permite un seguimiento preciso de la historia de bonos de cada vehículo y facilita la gestión y el mantenimiento del sistema de gestión de parking. Al separar la funcionalidad de registro de bonos en un repositorio dedicado, se mejora la modularidad y la mantenibilidad del sistema.