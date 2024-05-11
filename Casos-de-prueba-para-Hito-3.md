## Endpoints y HU:
1.  ### Visualización eficiente de citas (HU4).
> * Como Jefe de unidad, quiero tener un sistema que permita visualizar citas medicas de forma rápida, eficiente y legible, para encargarme de la gestión de las citas que se realizan durante un día.
2.  ### Búsqueda de citas pendientes (HU6).
> * Como Jefe de Unidad, quiero con el rut de la persona se pueda buscar si tiene citas pendientes, para evitar que se reserve una hora adicional para un examen que ya esta reservado.

> Se utilizan como Endpoints la API asociada a cada HU (para más detalle ver [código](https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/tree/main/test)).

***
##  Casos de pruebas:
###   Visualización eficiente de citas.
> Se definen las clases de equivalencia y valor frontera: 
> * Ingresar una fecha que posee citas en la base de datos.
> * Ingresar una fecha que no posee citas en la base de datos.
> * Se utiliza como valor frontera una fecha que no tiene cita pero es bastante parecida a una fecha que si tiene cita, es decir coinciden en el día y el año, pero varían el mes.

> 1. Ingresamos una **fecha adecuada al contexto**, el resultado esperado son las **citas reservadas para ese día**.
> 2. Ingresar una **fecha que no sea adecuada al contexto**, el resultado esperado es una lista vacía.
> ![image](https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/assets/141444036/08c23a7d-7e62-4e4d-b968-f526c1f5ead5)

> Luego con los casos de prueba definidos anteriormente ejecutamos el código de unittest y nos arroja lo siguiente:
> ![image](https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/assets/141444036/1ff16c07-160c-4422-a796-278dbd202fa2)

> Lo cual indica que se cumplieron los resultados esperados en las pruebas: La prueba pasó (status = Pass) (para más detalle revisar los archivos incluidos en /test de este repositorio).

***

###   Búsqueda de citas pendientes.
> Se definen las clases de equivalencia y valor frontera: 
> * Ingresar un rut válido almacenado en la base de datos.
> * Ingresar un rut inválido que no se encuentra en la base de datos. 
> * Se utiliza como valor frontera un rut que está casi válido, pero que en vez del guión del dígito verificador, posee un signo peso.

> 1. Ingresamos un **rut valido**, el resultado esperado son las **citas asociadas a ese rut**.
> 2. Ingresamos un **rut invalido**, el resultado esperado es una lista vacía.
> ![image](https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/assets/141444036/af2005f4-58c0-4f04-9e35-7bdbdbf2ac9d)


> Luego con los casos de prueba definidos anteriormente ejecutamos el código de unittest y nos arroja lo siguiente:
> ![image](https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/assets/141444036/01f85ba9-3fef-494e-a57f-587d664f8569)

> Lo cual indica que se cumplieron los resultados esperados en las pruebas: La prueba pasó (status = Pass) (para más detalle revisar los archivos incluidos en /test de este repositorio).