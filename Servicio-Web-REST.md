La aplicación incluye un servicio REST que permite consultar el historial de cálculos de IMC.

Endpoint:

GET /api/history

Ejemplo de respuesta:

[
 {
   "id": 1,
   "bmi": 24.5,
   "date": "2026-03-09"
 }
]

Este servicio devuelve la información en formato JSON, lo que permite que otras aplicaciones puedan consumir estos datos.

Tecnologías utilizadas

Java

Spring Boot

Spring MVC

Spring Data JPA

Maven

MySQL

HTML y CSS