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
  <img src="https://github.com/martaajonees/dss2023-2024-FastPark/assets/100365874/1d89d19f-59b6-4b95-a95b-c02510038503" alt="Descripción opcional de la imagen">
</p>
<p align="center">Figura 3. Diagrama de Subsistema de Gestión de Pagos</p>



# Casos de uso
### 1. Gestión de Accesos
**Actores principales**: Sistema, Cliente.

**Objetivo**: Permitir a los clientes acceder al estacionamiento de manera adecuada y registrar la información relevante sobre sus entradas y salidas.

**Precondiciones**: El sistema debe estar operativo y los clientes deben poseer un vehículo registrado.

**Flujo Básico**:

1. El cliente se acerca a la entrada del estacionamiento.
2. El sistema genera un código QR único para el vehículo del cliente.
3. El cliente escanea el código QR en la entrada del estacionamiento.
4. El sistema registra la entrada del vehículo, almacenando la matrícula del vehículo, la fecha y hora de entrada, y asigna un código único al vehículo.
5. El cliente estaciona su vehículo.
6. Cuando el cliente sale del estacionamiento, escanea nuevamente el código QR en la salida.
7. El sistema registra la salida del vehículo, almacenando la fecha y hora de salida, y calcula el tiempo acumulado de estacionamiento.
8. El cliente realiza el pago correspondiente según las tarifas establecidas.

**Restricciones**:

Todo vehículo registrado debe tener un único código, es decir, no puede haber un vehículo con dos matrículas.
