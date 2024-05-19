# Separación de Responsabilidades entre Core y Spring Boot

* Status: proposed
* Date: 2024-05-19

## Context and Problem Statement

En el desarrollo de la biblioteca, nos enfrentamos al desafío de decidir si separar las responsabilidades entre el núcleo de la aplicación y el framework Spring Boot. La integración directa del código del núcleo con las operaciones específicas de persistencia proporcionadas por Spring Boot puede generar acoplamiento y complicar la evolución y el mantenimiento del sistema a largo plazo.

## Considered Options

* Función Intermedia (ComponenteJPA): Crear una función intermedia llamada ComponenteJPA que actúe como una capa de abstracción entre el núcleo de la aplicación y las operaciones específicas de persistencia proporcionadas por Spring Boot, siguiendo el patrón Adapter.
* Manejo Directo en el Núcleo: Integrar directamente las operaciones de persistencia en el código del núcleo de la aplicación.
* Utilización de Otras Capas de Abstracción: Emplear otras técnicas o patrones de diseño para separar las responsabilidades entre el núcleo y Spring Boot, como el patrón DAO (Data Access Object).

## Decision Outcome

Chosen option: "Función Intermedia (ComponenteJPA): Crear una función intermedia llamada ComponenteJPA que actúe como una capa de abstracción entre el núcleo de la aplicación y las operaciones específicas de persistencia proporcionadas por Spring Boot.", because El patrón Adapter permite adaptar la interfaz de una clase a otra interfaz que se espera, lo que facilita la integración de componentes que de otra manera no podrían trabajar juntos. En este caso, la creación de una Función Intermedia como ComponenteJPA siguiendo este patrón proporciona una capa de abstracción que permite al núcleo de la aplicación interactuar con las operaciones de persistencia de Spring Boot de manera transparente, sin acoplamiento directo.