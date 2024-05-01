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
> <img width="1392" alt="Captura de pantalla 2024-05-01 a la(s) 13 56 37" src="https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/assets/119150243/3fd60259-7301-4c14-a68f-ac1736b991db">

###   Búsqueda de citas pendientes.
> 1. Ingresamos un **rut valido**, el resultado esperado son las **citas asociadas a ese rut**.
> 2. Ingreasamos un **rut invalido**, el resultado esperado es un mensaje que indique **"Rut Invalido"**.
> <img width="1437" alt="Captura de pantalla 2024-05-01 a la(s) 14 09 56" src="https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/assets/119150243/16d72694-751b-4d7d-a78a-d4af56c6d66f">
