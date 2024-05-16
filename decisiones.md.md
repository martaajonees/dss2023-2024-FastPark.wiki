# Decisiones de Diseño (MADR)

## Patrón Strategy para los Pagos

Para gestionar los diferentes tipos de pagos en la aplicación, se ha aplicado el patrón de diseño Strategy. Este patrón permite definir una familia de algoritmos, encapsular cada uno de ellos y hacerlos intercambiables. En el contexto de nuestra aplicación, cada estrategia de pago representa un método de procesamiento de pagos, como tarjeta de crédito, efectivo, etc. Esto proporciona flexibilidad y extensibilidad al sistema, ya que nuevos métodos de pago pueden ser fácilmente agregados o modificados sin afectar el código existente.

## Uso de Optionals
Para manejar los casos en los que un valor puede estar presente o ausente, se ha utilizado el tipo Optional de Java. Los Optionals nos permiten expresar explícitamente la posibilidad de que un valor pueda ser nulo, lo que mejora la legibilidad y la seguridad del código. Además, al utilizar Optionals, se fomenta una programación más defensiva al obligar al desarrollador a manejar explícitamente los casos en los que un valor puede estar ausente.

## Función Intermedia entre el Core y Spring Boot llamada ComponenteJPA
Para separar las responsabilidades entre el núcleo de la aplicación y el framework Spring Boot, se ha creado una función intermedia llamada ComponenteJPA. Esta función actúa como una capa de abstracción entre el núcleo de la aplicación y las operaciones específicas de persistencia proporcionadas por Spring Boot, como el acceso a bases de datos a través de JPA. Esta separación de preocupaciones mejora la modularidad y la mantenibilidad del sistema, ya que permite que el núcleo de la aplicación sea independiente de los detalles de implementación específicos de Spring Boot.

## Uso de List en lugar de ArrayList
Se ha tomado la decisión de utilizar la interfaz List en lugar de la clase ArrayList para la gestión de colecciones en ciertas partes del código. Esta decisión se basa en el principio de diseño "Programar para una interfaz, no para una implementación". Utilizar la interfaz List en lugar de la clase ArrayList proporciona flexibilidad y facilita el cambio de implementación en el futuro si es necesario. Además, el código es más legible y mantenible al enfocarse en la funcionalidad proporcionada por la interfaz en lugar de los detalles de la implementación específica.

## Repositorios Vehiculos y Registros
Se ha creado un repositorio llamado "vehiculos" para almacenar los vehículos actuales que se encuentran en el parking. Este repositorio proporciona una forma de acceder y gestionar la información de los vehículos que están actualmente estacionados.

Además, se ha creado otro repositorio llamado "registros" para almacenar informes de todos los vehículos que han entrado y salido del parking en algún momento. Este repositorio registra información detallada sobre la entrada y salida de cada vehículo, lo que facilita el seguimiento y la generación de informes sobre la actividad del parking.

## Introducción de la Clase Periodo para manejar las fechas de caducidad de los Bonos
Se ha introducido la clase Periodo para manejar las distintas fechas de caducidad de los bonos en la aplicación. Anteriormente, los bonos se dividían en diferentes tipos (Anual, Mensual, Semestral, Trimestral), lo que podía generar una estructura de código rígida y propensa a cambios. 

Mediante la introducción de la clase Periodo, se ha mejorado la cohesión y la modularidad del sistema, reduciendo el acoplamiento entre las clases. Esto permite una mayor flexibilidad para manejar diferentes períodos de caducidad y simplifica la lógica de negocio relacionada con los bonos. Esto es una aplicación del principio de Responsabilidad Única (SRP), ya que la clase Periodo tiene la responsabilidad única de manejar las fechas de caducidad de los bonos, lo que mejora la cohesión y facilita el mantenimiento del código.

## Optimización en el Proceso de Entrada y Salida de Vehículos
El código tenía un fallo que era que cada vez que un vehículo entraba se creaba u nuevo vehículo por lo que podrían haber 3 instancias de vehículos con la misma matrícula algunos con bono y otros sin bonos que no estuvieran sincronizados. 

En esta nueva implementación, buscamos el vehículo en el historial para ver si existe y así tener que evitar crear una nueva instancia de vehículo. Buscando el Vehículo en el vector de vehículos actuales en el parking sería más eficiente y sería menos costoso. Además, de esta manera no se perderían los bonos desde una entrada y salida a otra. Lo que es crucial para el buen comportamiento del sistema.