## Plan de pruebas:

> Se desarrollaron 3 pruebas, cada una representada por un conjunto de hilos (usuarios concurrentes), donde cada uno realiza peticiones HTTP a una de las API correspondientes a las HU 4, 5, 6.

> Para testear el rendimiento se utilizaron los grupos de hilos de tipo Ultimate Thread Group, los cuales van incrementando de forma gradual el número de usuarios concurrentes en un determinado intervalo de tiempo. En este caso, se configuró para todas las pruebas que el número de usuarios concurrentes llegará hasta 1000 en un intervalo de tiempo de 60 segundos. El tiempo esperado de respuesta para cada una de éstas pruebas es de máximo 1 segundo.

> Los grupos de pruebas (grupos de hilos) son los siguientes:

## Conjunto de pruebas:
> **1. HU5: Seguridad en la información de citas.**
> Este grupo de hilos testea el rendimiento de la API relacionada la HU5: _Como Médico Imageneólogo, quiero un autentificador para evitar que cualquiera pueda ingresar al sistema_. 

> Para ello realiza una petición HTTP de tipo GET en el path /Usuario/19.506.834-2/alex123 en el puerto 5000. Se simula el ingreso de un usuario arbitrario cuyo nombre (identificador) es 19.506.834-2 y su contraseña alex123.

***

> **2. HU6: Búsqueda de citas pendientes.**
> Este grupo de hilos testea el rendimiento de la API relacionada la HU6: _Como Jefe de Unidad, quiero con el rut de la persona se pueda buscar si tiene citas pendientes, para evitar que se reserve una hora adicional para un examen que ya esta reservado_. 

> Para ello realiza una petición HTTP de tipo GET en el path /Citas/21.219.902-8/Fri%20Jun%2021%202024%2023:57:41%20GMT-0400%20(hora%20est%C3%A1ndar%20de%20Chile) en el puerto 5000.

> Se simula la búsqueda de citas pendientes para un rut 21.219.902-8 a partir de la fecha ingresada en el segundo parámetro de ruta, Fri Jun 21 2024 23:57:41 GMT-0400 (hora estándar de Chile), es decir todas las citas que son posteriores a la fecha ingresada. El anterior parámetro esta así pues es el formato que utilizamos para codificar el conjunto fecha y hora desde el cliente en la aplicación web para ser enviado al backend.

***

> **3. HU4: Seguridad en la información de citas.**
> Este grupo de hilos testea el rendimiento de la API relacionada la HU4: _Como Jefe de unidad, quiero tener un sistema que permita visualizar citas medicas, para encargarme de la gestión de las citas que se realizan durante un día_. 

> Para ello realiza una petición HTTP de tipo GET en el path /Citas/2024-06-28 en el puerto 5000. Se simula la búsqueda de citas para la fecha 2024-06-28.

> La prueba que fue ejecutada es la correspondiente a la HU4, pues se espera que sea una de las funcionalidades del sistema más usadas en una puesta en marcha del sistema. Los resultados obtenidos son los siguientes:

<img width="1169" alt="Tiempo Respuesta HU4" src="https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/assets/141444036/5eaece0b-369c-4f4b-9574-5a6743019127">

![UsersCount](https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/assets/141444036/ee012b38-bcc1-416c-9704-160218117780)

> Donde podemos notar que una vez cumplidos aproximadamente 13 segundos del inicio del test (inicia a las 11:17:20), se excede el tiempo esperado de respuesta, es decir cuando se tienen alrededor de 150 usuarios concurrentes. Podemos afirmar que a partir de los 150 usuarios, el sistema sobrepasa el segundo esperado de tiempo de respuesta.

> Consideramos que el cambio anterior en el tiempo de respuesta se debe producir principalmente a limitaciones del hardware en el servidor, principalmente CPU/RAM. El grado de concurrencia en el que puede procesar el servidor de forma "simultánea" no es ilimitado y seguramente al ir aumentando de forma progresiva los usuarios concurrentes, las hebras se ven obligadas a esperar cada vez más tiempo hasta recibir una respuesta (sin sobrepasar un cierto timeout cuando pasó demasiado tiempo sin que responda el servidor) dada la limitación en la concurrencia de los recursos de Hardware del servidor.

> Para mejorar lo anterior se debería optimizar la API que gestiona la anterior petición HTTP, por ejemplo con la implementación de índices en la base de datos para mejorar los tiempos de búsqueda y con ello los tiempos de respuesta de cada petición, o en un escenario más ambicioso, se podría mejorar los recursos de hardware del servidor.

> Para mayor detalle, revisar el archivo [Test.jmx](https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/blob/main/loadtest/Tests.jmx), el cual fue usado para crear las 3 pruebas y la ejecución de una de éstas.