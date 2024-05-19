# Selección y Gestión de Tarifas de Parking

* Status: proposed
* Date: 2024-05-19

## Context and Problem Statement

En el sistema de gestión de parking, es necesario establecer un mecanismo para gestionar la forma en que se aplican las tarifas de parking. Esto incluye la selección del tipo de tarifa, ya sea por hora, por minuto u otro método, y la implementación de un sistema que facilite la gestión de los diferentes tipos de tarifas creados. Es fundamental garantizar la flexibilidad y la facilidad de gestión de las tarifas para adaptarse a las necesidades cambiantes del parking.

## Considered Options

* Implementar el Patrón Strategy: Utilizar el patrón de diseño Strategy para gestionar la forma en que se aplican las tarifas de parking, lo que permite definir una familia de algoritmos, encapsular cada uno de ellos y hacerlos intercambiables según sea necesario
* Crear un Sistema de Gestión de Tipos de Tarifa: Desarrollar un sistema que facilite la gestión de los diferentes tipos de tarifas creados, permitiendo la creación, modificación y eliminación eficientes de los tipos de tarifa según las necesidades del parking.

## Decision Outcome

Chosen option: "Implementar el Patrón Strategy: Utilizar el patrón de diseño Strategy para gestionar la forma en que se aplican las tarifas de parking, lo que permite definir una familia de algoritmos, encapsular cada uno de ellos y hacerlos intercambiables según sea necesario", because La decisión de utilizar el Patrón Strategy permite una gestión flexible y modular de las tarifas de parking, lo que facilita la adaptación a diferentes necesidades y escenarios. Al encapsular cada algoritmo de tarifa dentro de una estrategia, se proporciona la capacidad de intercambiar fácilmente entre diferentes tipos de tarifas sin afectar el código existente. Además, la creación de un sistema de gestión de tipos de tarifa mejora la usabilidad y la eficiencia al proporcionar herramientas específicas para administrar las tarifas, como la creación, modificación y eliminación de tipos de tarifa de manera intuitiva y eficiente.