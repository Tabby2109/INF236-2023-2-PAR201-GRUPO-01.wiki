Plan de pruebas:

Se desarrollaron 3 pruebas, cada una representada por un conjunto de hilos (usuarios concurrentes), donde cada uno realiza peticiones HTTP a una de las API correspondientes a las HU 4, 5, 6. 

Para testear el rendimiento se utilizaron los grupos de hilos de tipo Ultimate Thread Group, los cuales van incrementando de forma gradual el número de usuarios concurrentes en un determinado intervalo de tiempo. En este caso, se configuró para todas las pruebas que el número de usuarios concurrentes llegará hasta 1000 en un intervalo de tiempo de 60 segundos. 

Los grupos de pruebas (grupos de hilos) son los siguientes:

1. HU5: Seguridad en la información de citas.
Este grupo de hilos testea el rendimiento de la API relacionada la HU5: _Como Médico Imageneólogo, quiero un autentificador para evitar que cualquiera pueda ingresar al sistema_. 

Para ello realiza una petición HTTP de tipo GET en el path /Usuario/19.506.834-2/alex123 en el puerto 5000. Se simula el ingreso de un usuario arbitrario cuyo nombre (identificador) es 19.506.834-2 y su contraseña alex123.

2. HU6: Seguridad en la información de citas.
Este grupo de hilos testea el rendimiento de la API relacionada la HU5: _Como Médico Imageneólogo, quiero un autentificador para evitar que cualquiera pueda ingresar al sistema_. 

Para ello realiza una petición HTTP de tipo GET en el path /Usuario/19.506.834-2/alex123 en el puerto 5000. Se simula el ingreso de un usuario arbitrario cuyo nombre (identificador) es 19.506.834-2 y su contraseña alex123.

<img width="1169" alt="Tiempo Respuesta HU4" src="https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/assets/141444036/5eaece0b-369c-4f4b-9574-5a6743019127">


![UsersCount](https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/assets/141444036/ee012b38-bcc1-416c-9704-160218117780)
