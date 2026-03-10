El proyecto sigue el patrón de diseño MVC (Modelo – Vista – Controlador).

Modelo (Model)

Representa las entidades de la base de datos.

User → representa a los usuarios registrados en el sistema.

BMIRecord → almacena cada cálculo de IMC realizado por un usuario.

Controladores (Controller)

Reciben las solicitudes HTTP y gestionan la lógica de navegación de la aplicación.

AuthController → maneja registro e inicio de sesión.

BMIController → realiza el cálculo del IMC.

HistoryController → muestra el historial de mediciones.

Servicios (Service)

Contienen la lógica de negocio de la aplicación.

UserService

BMIService

Repositorios (Repository)

Permiten la comunicación con la base de datos utilizando Spring Data JPA.

UserRepository

BMIRecordRepository