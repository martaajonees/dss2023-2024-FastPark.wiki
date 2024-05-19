# Elección de la Implementación de Colecciones

* Status: proposed
* Date: 2024-05-19

## Context and Problem Statement

Durante el desarrollo de la biblioteca, surge la necesidad de decidir qué implementación utilizar para la gestión de colecciones en ciertas partes del código. La elección entre la interfaz List y la clase ArrayList es crucial, ya que afecta la flexibilidad, la legibilidad y la mantenibilidad del código. Se debe tener en cuenta el principio de diseño "Programar para una interfaz, no para una implementación".

## Considered Options

* Interfaz List: Utilizar la interfaz List para representar colecciones, permitiendo flexibilidad en la elección de la implementación concreta en tiempo de ejecución.
* Clase ArrayList: Utilizar la clase ArrayList como implementación concreta para la gestión de colecciones en el código.
* Interfaz Collection: Utilizar la interfaz Collection en lugar de List para una mayor generalización y flexibilidad en el manejo de colecciones.
* Combinar el Uso de List y Collection: Utilizar tanto la interfaz List como la interfaz Collection según sea apropiado en diferentes partes del código, priorizando la flexibilidad y la funcionalidad adecuada para cada situación.

## Decision Outcome

Chosen option: "Combinar el Uso de List y Collection: Utilizar tanto la interfaz List como la interfaz Collection según sea apropiado en diferentes partes del código, priorizando la flexibilidad y la funcionalidad adecuada para cada situación.", because Esta decisión permite aprovechar las ventajas de ambas interfaces según las necesidades específicas de cada situación. El uso de la interfaz List proporciona una estructura de datos ordenada con acceso por índice, que puede ser necesario en ciertas partes del código. Por otro lado, el uso de la interfaz Collection ofrece una mayor generalización y flexibilidad, lo que puede ser útil en situaciones donde no se requiere un orden específico o acceso por índice.