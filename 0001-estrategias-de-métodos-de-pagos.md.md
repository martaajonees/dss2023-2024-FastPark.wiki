# Estrategias de métodos de pagos

* Status: proposed
* Date: 2024-05-19

## Context and Problem Statement

La aplicación requiere gestionar diferentes tipos de pagos, como tarjeta de crédito, efectivo, entre otros. Se necesita un enfoque flexible y extensible que permita incorporar nuevos métodos de pago sin afectar el código existente.

## Considered Options

* Patrón Strategy. Utilizar el patrón de diseño Strategy para manejar los diferentes métodos de pago.
* Patrón Factory: Emplear el patrón de diseño Factory para crear instancias de objetos de pago según el tipo requerido.
* Programación Procedural: Implementar cada método de pago de forma independiente, sin utilizar un patrón de diseño específico.

## Decision Outcome

Chosen option: "Patrón Strategy. Utilizar el patrón de diseño Strategy para manejar los diferentes métodos de pago.", because El Patrón Strategy permite definir una familia de algoritmos, encapsular cada uno de ellos y hacerlos intercambiables. En este contexto, cada estrategia de pago representa un método de procesamiento de pagos, como tarjeta de crédito, efectivo, etc. Esta elección proporciona flexibilidad y extensibilidad al sistema, permitiendo la fácil incorporación o modificación de nuevos métodos de pago sin afectar el código existente.