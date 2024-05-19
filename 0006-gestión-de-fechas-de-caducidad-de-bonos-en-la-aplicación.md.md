# Gestión de Fechas de Caducidad de Bonos en la Aplicación

* Status: proposed
* Date: 2024-05-19

## Context and Problem Statement

En el desarrollo de la aplicación de gestión de bonos, surge la necesidad de manejar las fechas de caducidad de manera eficiente y flexible. La división de los bonos en diferentes tipos con fechas de caducidad específicas podría generar una estructura de código rígida y propensa a cambios, lo que dificultaría la adaptación a futuras modificaciones.

## Considered Options

* Continuar con la estructura existente de división de bonos en diferentes tipos, con fechas de caducidad específicas para cada uno.
* Introducir la Clase Periodo: Implementar una nueva clase llamada Periodo para manejar las fechas de caducidad de los bonos, proporcionando una mayor flexibilidad y modularidad al sistema.

## Decision Outcome

Chosen option: "Introducir la Clase Periodo: Implementar una nueva clase llamada Periodo para manejar las fechas de caducidad de los bonos, proporcionando una mayor flexibilidad y modularidad al sistema.", because La introducción de la Clase Periodo mejora la cohesión y la modularidad del sistema al proporcionar una solución más flexible y adaptable para manejar diferentes períodos de caducidad. Esto reduce el acoplamiento entre las clases y simplifica la lógica de negocio relacionada con los bonos. Además, esta decisión es una aplicación del principio de Responsabilidad Única (SRP), ya que la clase Periodo tiene la responsabilidad única de manejar las fechas de caducidad y precio de los bonos