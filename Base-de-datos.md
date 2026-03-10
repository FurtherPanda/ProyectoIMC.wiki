La aplicación utiliza una base de datos relacional con dos tablas principales:

Users

Contiene la información de los usuarios registrados.

Campos principales:

id

full_name

username

password

age

sex

height

BMI Records

Almacena los cálculos de IMC realizados por cada usuario.

Campos principales:

id

bmi

date

user_id

Un usuario puede tener múltiples registros de IMC, lo que permite llevar un historial de mediciones.