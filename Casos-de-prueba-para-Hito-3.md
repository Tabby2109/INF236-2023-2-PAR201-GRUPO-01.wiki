## Endpoints y HU:
1.  ### Visualización eficiente de citas (HU4).
> * Como Jefe de unidad, quiero tener un sistema que permita visualizar citas medicas de forma rápida, eficiente y legible, para encargarme de la gestión de las citas que se realizan durante un día.
2.  ### Búsqueda de citas pendientes (HU6).
> * Como Jefe de Unidad, quiero con el rut de la persona se pueda buscar si tiene citas pendientes, para evitar que se reserve una hora adicional para un examen que ya esta reservado.

***
##  Casos de pruebas:
###   Visualización eficiente de citas.
> 1. Ingresamos una **fecha adecuada al contexto**, el resultado esperado son las **citas reservadas para ese día**.
> 2. Ingresar una **fecha que no sea adecuada al contexto**, el resultado esperado es que **no aparezca nada** para ese día.
> <img width="1440" alt="Captura de pantalla 2024-05-01 a la(s) 14 18 44" src="https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/assets/119150243/f22c471d-3af6-48df-9757-eaa690fd3a38">

Luego con los casos de prueba definidos anteriormente ejecutamos el código de unittest y nos arroja lo siguiente:
![image](https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/assets/141444036/1ff16c07-160c-4422-a796-278dbd202fa2)

Lo cual indica que se cumplieron los resultados esperados en las pruebas (para más detalle revisar los archivos incluidos en /test de este repositorio).

###   Búsqueda de citas pendientes.
> 1. Ingresamos un **rut valido**, el resultado esperado son las **citas asociadas a ese rut**.
> 2. Ingreasamos un **rut invalido**, el resultado esperado es un mensaje que indique **"Rut Invalido"**.
> <img width="1437" alt="Captura de pantalla 2024-05-01 a la(s) 14 09 56" src="https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/assets/119150243/16d72694-751b-4d7d-a78a-d4af56c6d66f">


Luego con los casos de prueba definidos anteriormente ejecutamos el código de unittest y nos arroja lo siguiente:
![image](https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/assets/141444036/01f85ba9-3fef-494e-a57f-587d664f8569)

Lo cual indica que se cumplieron los resultados esperados en las pruebas (para más detalle revisar los archivos incluidos en /test de este repositorio).