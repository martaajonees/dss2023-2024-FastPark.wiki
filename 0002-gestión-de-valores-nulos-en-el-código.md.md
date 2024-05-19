# Gestión de Valores Nulos en el Código

* Status: proposed
* Date: 2024-05-19

## Context and Problem Statement

En el desarrollo de la aplicación, surge la necesidad de manejar casos en los que un valor puede estar presente o ausente, lo que puede conducir a errores de NullPointerException si no se manejan adecuadamente.

## Considered Options

* Manejo Manual de Valores Nulos: Implementar una lógica manual para verificar la presencia o ausencia de valores nulos en el código.
* Validación de Valores en Tiempo de Ejecución: Realizar validaciones en tiempo de ejecución para evitar valores nulos en el código.
* Uso de Optional de Java: Utilizar el tipo Optional de Java para manejar valores que pueden estar ausentes de manera explícita.

## Decision Outcome

Chosen option: "Uso de Optional de Java: Utilizar el tipo Optional de Java para manejar valores que pueden estar ausentes de manera explícita.", because El uso de Optional de Java expresa claramente la posibilidad de que un valor pueda ser nulo y fomenta una programación más defensiva al obligar al desarrollador a manejar explícitamente los casos en los que un valor puede estar ausente, reduciendo la probabilidad de errores de NullPointerException.