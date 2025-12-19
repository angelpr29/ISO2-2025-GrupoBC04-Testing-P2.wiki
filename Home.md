# Informe de Pruebas: Sistema de Clasificación de Tarifas Aéreas:
Asignatura: Ingeniería del Software II (Curso 2025/26)
Grupo de Prácticas: BC04
Autores:

Sergio Rojo Nielfa.

## 1. Introducción
Este documento presenta el informe de validación y verificación para el Problema 2: Algoritmo de Determinación de Tarifas. El objetivo principal ha sido asegurar la correcta aplicación de las reglas de negocio para la asignación de descuentos (tarifas "Pajarillo", "Gorrión", "Conoce Europa", entre otras) y garantizar la integridad del sistema mediante la validación de perfiles de usuario (clase PerfilPasajero) y la lógica de decisión (clase AlgoritmoTarifas)

## 2. Estrategia de Selección de Casos de Prueba
La complejidad del algoritmo de tarifas, que involucra 11 variables de entrada (edad, ingresos, frecuencia de vuelos, destino, etc.), genera un espacio de búsqueda teórico de 49.397.040 combinaciones posibles. Para asegurar la calidad sin comprometer la eficiencia, se han aplicado técnicas como particiones de equivalencia y valores límites, pairwise testing, cobertua de decisiones...


## 3. Herramientas y Configuración
El proyecto se gestiona con Maven y utiliza los siguientes plugins configurados en el pom.xml:

JUnit 5 (Jupiter 5.10.0): Framework de pruebas unitarias moderno que permite tests parametrizados (@ParameterizedTest).
Maven Surefire Plugin (3.2.2): Gestiona el ciclo de vida de los tests y genera reportes HTML.
JaCoCo Maven Plugin (0.8.11): Analiza la cobertura de código (instrucciones y ramas). Solo se ha podido alcanzar una cobertura del 50%.

## Informe Jacoco
<img width="1299" height="313" alt="image" src="https://github.com/user-attachments/assets/178ca561-1f6a-4095-a8a0-dba020403310" />

## Informe Surefire
<img width="1694" height="841" alt="image" src="https://github.com/user-attachments/assets/0cc96e51-1765-482c-9f65-c2c4abdfdc07" />