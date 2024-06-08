# Objetivos del sistema
#### OBJ-0001
|  Título | Descripción |
| ------------- | ------------- |
|Gestionar los accesos  | El sistema deberá gestionar la información correspondiente a los accesos del parking: entradas, salidas y consulta de datos |
#### OBJ-0002
|  Título | Descripción |
| ------------- | ------------- |
|Gestionar los pagos  | El sistema deberá administrar de manera integral la información relativa a los pagos realizados por los clientes. |
#### OBJ-0003
|  Título | Descripción |
| ------------- | ------------- |
|Gestionar bonos| El sistema deberá gestionar la información correspondiente a los bonos: pagos y tarifas |

#### OBJ-004
|  Título | Descripción |
| ------------- | ------------- |
|Generación de informes| El sistema deberá gestionar los informes generados por el sistema |

# Requisitos de información
#### IRQ-0001
|  Título | Descripción  | Dependencias |
| ------------- | ------------- | ------------- | 
|Información sobre entradas | El sistema deberá almacenar la información correspondiente a las entradas. En concreto: el código QR y la fecha y hora de entrada | `OBJ-0001` `IRQ-0005`|
#### IRQ-0002
|  Título | Descripción  | Dependencias |
| ------------- | ------------- | ------------- | 
|Información sobre salidas | El sistema deberá almacenar la información correspondiente a las salidas. En concreto: la fecha y hora de salida y el tiempo acumulado. | `OBJ-0001` `IRQ-0005`|
#### IRQ-0003
|  Título | Descripción  | Dependencias |
| ------------- | ------------- | ------------- | 
|Información sobre parking | El sistema deberá almacenar la información correspondiente al parking para el que se implemente. En concreto: el nombre, dirección postal y número de plazas. | `OBJ-0004` |
#### IRQ-0004
|  Título | Descripción  | Dependencias |
| ------------- | ------------- | ------------- | 
|Información sobre vehículos | El sistema deberá almacenar la información correspondiente a los vehículos que acceden al parking. En concreto: la matrícula, si tiene bono y la fecha de acceso. | `OBJ-0004` `OBJ-0001` `OBJ-0002`|
#### IRQ-0005
|  Título | Descripción  | Dependencias |
| ------------- | ------------- | ------------- | 
|Información sobre QR | El sistema deberá almacenar la información correspondiente a los QRs generados. En concreto: la matrícula del vehículo  | `OBJ-0001` `OBJ-0002`|
#### IRQ-0006
|  Título | Descripción  | Dependencias |
| ------------- | ------------- | ------------- | 
|Información sobre tarifas | El sistema deberá almacenar la información correspondiente a las tarifas del parking. Incluye el precio por minuto del estacionamiento.   | `OBJ-0002`|
#### IRQ-0007
|  Título | Descripción  | Dependencias |
| ------------- | ------------- | ------------- | 
|Información sobre bonos | El sistema deberá almacenar la información correspondiente a los bonos disponibles. En concreto: precio de cada tipo de bono disponible, tipos bonos disponibles y la fecha de caducidad    | `OBJ-0002` `IRQ-0006` `IRQ-0004`|
#### IRQ-0008
|  Título | Descripción  | Dependencias |
| ------------- | ------------- | ------------- | 
|Historial de accesos | El sistema deberá almacenar la información correspondiente al historial de acceso. En concreto: Vehículo que ha estacionado, fecha de entrada y fecha de salida   | `OBJ-0004` `IRQ-0004` `IRQ-0001` `IRQ-0002`|
# Restricciones
#### CRQ-0001
|  Título | Descripción  | Dependencias |
| ------------- | ------------- | ------------- | 
|Unidad del código en vehículo | La información almacenada por el sistema deberá satisfacer la siguiente restricción: *todo vehículo registrado debe tener un único código, es decir, no puede haber un vehículo con dos matrículas* | `IRQ-0004`|

# Requisitos No funcionales

#### RNF-0001
|  Título | Descripción  | Justificación |
| ------------- | ------------- | ------------- | 
|Rendimiento | El sistema debe ser capaz de procesar y responder a las consultas de información de manera rápida.   | Garantizar una experiencia de usuario fluida y evitar retrasos innecesarios en la interacción con el sistema|

#### RNF-0002

|  Título | Descripción  | Justificación |
| ------------- | ------------- | ------------- | 
|Seguridad | El sistema debe implementar medidas de seguridad robustas para proteger la integridad y la confidencialidad de los datos almacenados, así como para prevenir accesos no autorizados.   | Salvaguardar la información sensible de los usuarios y evitar posibles brechas de seguridad que puedan comprometer la confianza en el sistema.|


#### RNF-0003
|  Título | Descripción  | Justificación |
| ------------- | ------------- | ------------- | 
|Escalabilidad | El sistema debe ser escalable y capaz de gestionar un aumento en el número de usuarios y transacciones sin degradación significativa del rendimiento.  | Garantizar que el sistema pueda crecer para adaptarse a las necesidades futuras sin comprometer su eficacia y funcionamiento.|

#### RNF-0004 
|  Título | Descripción  | Justificación |
| ------------- | ------------- | ------------- | 
|Fiabilidad | El sistema debe ser altamente confiable y estar disponible para su uso en todo momento, con un tiempo de inactividad mínimo planificado para mantenimiento y actualizaciones  | Asegurar que el sistema esté siempre disponible cuando los usuarios lo necesiten, minimizando interrupciones y pérdidas de servicio.|


#### RNF-0005
|  Título | Descripción  | Justificación |
| ------------- | ------------- | ------------- | 
|Mantenibilidad | El código del sistema debe estar bien estructurado, documentado y seguir buenas prácticas de desarrollo de software para facilitar su mantenimiento y evolución.  | Facilitar la identificación y corrección de errores, así como la incorporación de nuevas funcionalidades o mejoras en el futuro.|