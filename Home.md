# Informe de Pruebas: Sistema de Clasificación de Tarifas Aéreas:
Asignatura: Ingeniería del Software II (Curso 2025/26)
Grupo de Prácticas: BC04
Autores:

Sergio Rojo Nielfa.

## 1. Introducción
Este documento presenta el informe de validación y verificación para el Problema 2: Algoritmo de Determinación de Tarifas. El objetivo principal ha sido asegurar la correcta aplicación de las reglas de negocio para la asignación de descuentos (tarifas "Pajarillo", "Gorrión", "Conoce Europa", entre otras) y garantizar la integridad del sistema mediante la validación de perfiles de usuario (clase PerfilPasajero) y la lógica de decisión (clase AlgoritmoTarifas)

## 2. Estrategia de Selección de Casos de Prueba
La complejidad del algoritmo de tarifas, que involucra 11 variables de entrada (edad, ingresos, frecuencia de vuelos, destino, etc.), genera un espacio de búsqueda teórico de 49.397.040 combinaciones posibles. Para asegurar la calidad sin comprometer la eficiencia, se han aplicado las siguientes técnicas:


Particiones de Equivalencia y Valores Límite: Se han identificado rangos críticos para variables como la edad (limites en 18 y 25 años) e ingresos (límites en 20.000€ y 35.000€).


Pairwise Testing: Se seleccionó esta técnica para cubrir todas las interacciones entre pares de variables, reduciendo el conjunto a 121 casos de prueba.



Cobertura de Decisiones y MC/DC: Se diseñaron casos específicos para asegurar que cada condición (como el destino "AS" o "AM") afecte de forma independiente al resultado de la tarifa.


ID	Tarifa Objetivo	Valores de Entrada Clave	Justificación Técnica
CP-01	Pajarillo	
Edad: 17, Vuelos Anuales: 6 

Valor límite (Menor de edad).

CP-02	Gorrión	
Edad: 20, Estudiante: T, Clase: Turista 

Cobertura de lógica AND múltiple.

CP-03	Viaja ahora...	
Edad: 22, Trabaja: T, Vive con padres: T 

Prueba de sub-decisión interna.

CP-04	Saltar del nido	
Edad: 23, Trabaja: T, Vive con padres: F 

Cambio de flujo por variable booleana.

CP-05	Conoce Europa	
Ingresos: 25.000, Destino: EU, Clase: Turista 

Rango de ingresos medios (20k-35k).

CP-06	Conoce el Mundo	
Ingresos: 40.000, Clase: Business, Destino: AS 

Lógica con sub-condición OR (Destino).

CP-07	Error (Excepción)	
Edad: -1 

Prueba de robustez y manejo de errores.

CP-08	Estándar	
Edad: 40, Ingresos: 15.000 

Caso de salida por defecto (Else final).



## 3. Herramientas y Configuración
El proyecto se gestiona con Maven y utiliza los siguientes plugins configurados en el pom.xml:

JUnit 5 (Jupiter 5.10.0): Framework de pruebas unitarias moderno que permite tests parametrizados (@ParameterizedTest).
Maven Surefire Plugin (3.2.2): Gestiona el ciclo de vida de los tests y genera reportes HTML.
JaCoCo Maven Plugin (0.8.11): Analiza la cobertura de código (instrucciones y ramas). Se ha configurado una regla de ejecución (check) que falla la build si la cobertura es inferior al 75%.

## Informe Jacoco
<img width="1299" height="313" alt="image" src="https://github.com/user-attachments/assets/178ca561-1f6a-4095-a8a0-dba020403310" />

## Informe Surefire
<img width="1694" height="841" alt="image" src="https://github.com/user-attachments/assets/0cc96e51-1765-482c-9f65-c2c4abdfdc07" />