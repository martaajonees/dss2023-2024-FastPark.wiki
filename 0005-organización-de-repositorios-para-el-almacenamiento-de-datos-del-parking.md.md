# Organización de Repositorios para el Almacenamiento de Datos del Parking

* Status: proposed
* Date: 2024-05-19

## Context and Problem Statement

En el contexto del desarrollo del sistema de gestión de parking, surge la necesidad de organizar los repositorios para el almacenamiento de datos relacionados con los vehículos y las actividades de entrada y salida del parking. Se requiere una estructura clara y eficiente que facilite el seguimiento y la generación de informes sobre la actividad del parking.

## Considered Options

* Creación de Repositorio VehiculoRepositorio: Establecer un repositorio dedicado, denominado VehiculoRepositorio, para almacenar información sobre los vehículos registrados en el parking y sus entradas y salidas.
* Implementación de Repositorio Registros y Vehiculo Repositorio: Desarrollar un repositorio adicional, denominado Registros, para almacenar informes detallados sobre la actividad de entrada y salida de los vehículos en el parking. Además el Vehiculo Repositorio solo servirá como almacenaje de los vehiculos registrados en el parking

## Decision Outcome

Chosen option: "Implementación de Repositorio Registros y Vehiculo Repositorio: Desarrollar un repositorio adicional, denominado Registros, para almacenar informes detallados sobre la actividad de entrada y salida de los vehículos en el parking. Además el Vehiculo Repositorio solo servirá como almacenaje de los vehiculos registrados en el parking", because La creación de un Repositorio VehiculoRepositorio permite un almacenamiento organizado y accesible de la información sobre los vehículos registrados en el parking. Por otro lado, la implementación del Repositorio Registros ofrece un mecanismo para almacenar informes detallados sobre la actividad de entrada y salida de los vehículos, lo que facilita el seguimiento y la generación de informes sobre la actividad del parking.