# Proceso de Registro de Vehículos en el Parking

* Status: proposed
* Date: 2024-05-19

## Context and Problem Statement

En el sistema de gestión de parking, se enfrenta el desafío de establecer un proceso claro para el registro de vehículos en el parking. Este proceso debe abordar dos posibles situaciones: cuando un vehículo ha entrado al parking en algún momento y cuando un vehículo va a comprar un bono sin haber entrado nunca. Es esencial garantizar que todos los vehículos estén debidamente registrados y asociados con la información relevante, ya sea que hayan entrado al parking o estén adquiriendo un bono.

## Considered Options

* Registro Automático al Entrar al Parking: Implementar un sistema que registre automáticamente un vehículo cuando entra al parking por primera vez, asociando la información necesaria, como la matrícula y los detalles del propietario.
* Registro al Comprar un Bono: Establecer un proceso de registro cuando un vehículo va a comprar un bono sin haber entrado nunca al parking, capturando la información requerida durante el proceso de compra del bono.
* Combinar Ambos Enfoques: Implementar un sistema que permita el registro automático al entrar al parking y también ofrezca la opción de registro al comprar un bono, garantizando una cobertura completa de todas las situaciones.

## Decision Outcome

Chosen option: "Combinar Ambos Enfoques: Implementar un sistema que permita el registro automático al entrar al parking y también ofrezca la opción de registro al comprar un bono, garantizando una cobertura completa de todas las situaciones.", because La decisión de combinar ambos enfoques asegura que todos los vehículos estén debidamente registrados en el sistema, independientemente de si han entrado alguna vez al parking o van a adquirir un bono sin haber entrado nunca. Esto garantiza una cobertura completa de todas las situaciones y facilita la gestión eficiente de los registros de vehículos en el sistema de gestión de parking.