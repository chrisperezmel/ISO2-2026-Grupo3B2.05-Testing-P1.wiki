# ISO2-2026-Grupo3B2.05-Testing-P1

Problema 1 del segundo trabajo de teoría de Ingeniería del Software II (curso 2026/27): cálculo de tarifas de aparcamiento.

## Descripción

Proyecto Maven organizado bajo el paquete `esi.uclm.iso2.aparcamiento` con las clases `Principal`, `dominio.CalculadoraTarifa`, `ui.IUConsola` y las excepciones personalizadas `excepciones.ValorNuloException`, `excepciones.HorasIncoherentesException` y `excepciones.FormatoFechaException`. A partir de la fecha y hora de entrada y salida, `CalculadoraTarifa.calcularTarifa(entrada, salida)` calcula el importe aplicando los tramos gratuitos, tarifas por minuto, topes diarios y estancias multidía, lanzando las excepciones correspondientes ante valores nulos o intervalos incoherentes.

## Reparto de pasos

| Paso | Descripción | Pareja |
|---|---|---|
| 1 | Implementación del programa | Samuel y Miguel Ángel |
| 2 | Ejercicio teórico (casos de prueba) | Irene y Christian |
| 3 | Implementación de las pruebas JUnit | Álvaro y Zhibin |

## Equipo

Grupo 3B2.05: Samuel Alcalá Serrano, Miguel Ángel Cano Medina, Álvaro Díaz Muñoz, Zhibin Zheng, Irene Gil Ruiz y Christian Pérez Melinte.
