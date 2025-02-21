## Lista de Participantes
* Manuel Menéndez Valledor
* Adrián Dumitru
* Alejandro Rivada Rodríguez
* Emilio Izquierdo Fernández
* Iyan Solís Rodríguez

## Trabajo realizado (Documentación)

| **Sección**                          | **Edita**                         | **Supervisa**                     | **Completado**
|--------------------------------------|----------------------------------|----------------------------------|-------------------------|
| Introduction and Goals + Constraints | Manuel Menéndez Valledor        | Adrián Dumitru                  |:heavy_check_mark:|
| Context and Scope + Glossary         | Alejandro Rivada Rodríguez      | Emilio Izquierdo Fernández      |:heavy_check_mark:|
| Solution Strategy                    | Iyan Solís Rodríguez            | Emilio Izquierdo Fernández         |:heavy_check_mark:|
| Building Block View                   | Adrián Dumitru                   | Alejandro Rivada Rodríguez      |:heavy_check_mark:|
| Runtime View                          | Emilio Izquierdo Fernández      | Iyan Solís Rodríguez            |:heavy_check_mark:|
| Deployment View                       | Manuel Menéndez Valledor        | Adrián Dumitru                  |:heavy_check_mark:|
| Crosscutting Concepts                 | Alejandro Rivada Rodríguez      | Iyan Solís Rodríguez            |:heavy_check_mark:|
| Architectural Decisions               | Emilio Izquierdo Fernández      | Manuel Menéndez Valledor        |:heavy_check_mark:|
| Quality Requirements                  | Adrián Dumitru                   | Alejandro Rivada Rodríguez      |:heavy_check_mark:|
| Risks and Technical Debt              | Iyan Solís Rodríguez            | Manuel Menéndez Valledor      |:heavy_check_mark:|

## Decisiones tomadas
* Eleccion de EPICs para el primer sprint:
1. Será posible interactuar con la aplicación en cada pregunta para poder obtener pistas sobre las mismas. Para ello se utilizará un modelo de lenguaje (LLM) al que se accederá a través de un API provista. 
2. Cada pregunta tendrá una respuesta correcta y varias respuestas incorrectas o distractoras. Tanto la respuesta correcta como las incorrectas se generarán automáticamente.
3. El sistema permitirá acceder a la información de las preguntas generadas a través de un API.
4. La web deberá estar desplegada y accesible a través de la Web.
5. El sistema contará al menos con un frontend web que mostrará las imágenes y respuestas, además del sistema de pistas que permitirá a los usuarios obtener pistas sobre las imágenes. 
6. Los usuarios podrán registrarse en el sistema y consultar el histórico de su participación en el sistema: número de juegos, preguntas acertadas/falladas, tiempos, etc.


## Trabajo de cara a la siguiente semana

* Desarrollar la base del front-end
* Prototipos de ventanas y navegabilidad 
* Creacion de la base de datos inicial

## Reparto de tareas para la primera semana del primer sprint
* Front-end


| **Ventana**                    | **Responsable(s)**                         |
|----------------------------|-----------------------------------------|
| Inicio                     | Adrián Dumitru                         |
| Registro                   | Adrián Dumitru                         |
| Login                      | Adrián Dumitru                          |
| Estadísticas usuario       | Iyan Solís Rodríguez, Adrián Dumitru   |
| Juego                      | Emilio Izquierdo Fernández, Alejandro Rivada Rodríguez |
| Fin de juego               | Manuel Menéndez Valledor               |


* Modelar la base de datos
Iyan Solís Rodríguez, Manuel Menéndez Valledor

## Dificultades

Se han identificado dificultades en ciertas partes de la documentación a la hora de tomar decisiones o documentar partes del proyecto que aún no han sido realizadas.