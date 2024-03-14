# Diagramas de caso de uso 
<p align="center">
  <img src="https://github.com/martaajonees/dss2023-2024-FastPark/assets/100365874/8e6007df-7dcd-4d84-9226-b8f2c8953fee" alt="Descripción opcional de la imagen">
</p>
<p align="center">Figura 1. Diagrama de Subsistemas</p>

<p align="center">
  <img src="https://github.com/martaajonees/dss2023-2024-FastPark/assets/100365874/1b6d016a-f899-4783-bd1a-a778d9727d6d" alt="Descripción opcional de la imagen">
</p>
<p align="center">Figura 2. Diagrama de Subsistema de Gestión de Acceso</p>


<p align="center">
  <img src="https://github.com/martaajonees/dss2023-2024-FastPark/assets/100365874/dfc65029-74e8-4ca6-b2c1-4cd3cb34bfba" alt="Descripción opcional de la imagen">
</p>
<p align="center">Figura 3. Diagrama de Subsistema de Gestión de Pagos</p>

<p align="center">
  <img src="https://github.com/martaajonees/dss2023-2024-FastPark/assets/100365874/b866e1cc-374e-4684-93e3-5c4407963318" alt="Descripción opcional de la imagen">
</p>
<p align="center">Figura 4. Diagrama de Subsistema de Gestión de Bonos</p>

<p align="center">
  <img src="https://github.com/martaajonees/dss2023-2024-FastPark/assets/100365874/581fd69d-7c9f-43e7-85fc-f19f35861a1e" alt="Descripción opcional de la imagen">
</p>
<p align="center">Figura 5. Diagrama de Subsistema de Gestión de Informes</p>

# Casos de uso
### 1. Gestión de Accesos
**Actor principal**: Cliente.

**Objetivo**: Permitir a los clientes acceder al estacionamiento de manera adecuada y registrar la información relevante sobre sus entradas y salidas.

**Precondiciones**: El sistema debe estar operativo y los clientes deben poseer un vehículo registrado.

**Flujo Básico**:

1. El cliente se acerca a la entrada del estacionamiento.
2. El sistema genera un código QR único para el vehículo del cliente a partir de su matrícula.
4. El sistema registra la entrada del vehículo, almacenando su matrícula, la fecha y hora de entrada, y asigna un código único al vehículo.
5. El cliente estaciona su vehículo.
6. Cuando el cliente sale del estacionamiento, escanea nuevamente el código QR en la salida.
7. El sistema registra la salida del vehículo, almacenando la fecha y hora de salida, y calcula el tiempo acumulado de estacionamiento.

**Restricciones**:

Todo vehículo registrado debe tener un único código, es decir, no puede haber un vehículo con dos matrículas.

### 2. Gestión de Pagos

**Actor principal**: Sistema.

**Objetivo**: Permitir a los clientes realizar pagos por el tiempo de estacionamiento en el parking de manera eficiente y segura.

**Precondiciones**: El cliente ha ingresado al estacionamiento y ha recibido la información sobre el costo del estacionamiento.

**Flujo Básico**:

1. El cliente se acerca a la salida del estacionamiento después de haber escaneado el código QR para registrar su salida.
2. El sistema calcula el costo del estacionamiento según el tiempo acumulado de estacionamiento y las tarifas establecidas.
3. El sistema muestra al cliente el costo del estacionamiento y las opciones de pago disponibles.
4. El cliente elige el pago mediante efectivo.
5. El cliente realiza el pago .
6. El sistema confirma el pago y registra la transacción como completada.

**Flujo Alternativo**:

4b. El usuario elige el pago mediante bono
    
  1. Incluye el caso de uso "Gestión de bonos" (ver caso de uso Pago con Bonos).

### 3. Gestión de Bonos

**Actores principales**: Administrador del sistema, Cliente.

**Objetivo**: Permitir a los clientes gestionar sus bonos para pagar el estacionamiento de manera eficiente.

**Precondiciones**: El cliente tiene bonos disponibles en su cuenta.

**Flujo Básico**:

1. El cliente accede a la sección de "Gestión de Bonos" en el sistema.
2. El sistema muestra al cliente una lista de los bonos disponibles en su cuenta, incluyendo información como el tipo de bono y el saldo actual.
3. El cliente selecciona el bono que desea utilizar para el pago del estacionamiento.
4. El sistema verifica que el bono no ha llegado a su fecha de caducidad
5. El sistema registra la transacción como completada.

**Flujo Alternativo**:
4b. El sistema verifica que el bono ha llegado a su fecha de caducidad
   1. El sistema da la opción de comprar un nuevo bono
   2. El usuario realiza la compra de manera correcta
   3. Se reanuda el flujo básico en el paso 5.

### 4. Gestión de informes

**Actores principales**: Administrador del sistema.

**Objetivo**: Permitir al administrador del sistema generar informes sobre el funcionamiento y las estadísticas del estacionamiento.

**Precondiciones**: El administrador tiene acceso al sistema de gestión de estacionamiento.

**Flujo Básico**:

1. El administrador accede al sistema de gestión de estacionamiento.
2. El administrador selecciona la opción de "Gestión de Informes".
3. El sistema muestra al administrador el historial de accesos al parking.
4. El administrador elige el tipo de filtro que desea aplicar.
5. El sistema aplica dichos filtros y muestra los resultados.

