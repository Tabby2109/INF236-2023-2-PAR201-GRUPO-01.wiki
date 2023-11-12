Todas estas pantallas modelan la interacción que tendría la Secretaria en el sistema, que también podría realizar, por ejemplo, el Médico Imageneólogo. En estas pantallas, se implementa las HU 2 (pantalla para modificar horas), 3 (pantalla registro de horas) y 5 (pantalla login y registro).

* Pantalla Inicial: El usuario tiene la opción de loguearse o registrarse en el sistema. Dependiendo del botón que presione, es la pantalla que se desplegará.

![image](https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/assets/141444036/320f6203-d4e0-4eb6-8348-2adff031169e)

* Pantalla Login: El usuario se autentifica ingresando su nombre de usuario y contraseña. Si los datos son válidos, se le redirige al menú principal. Si no, se le sigue solicitando sus datos. Por esta entrega, como aún no está implementada la lógica de la base de datos, el único usuario válido es "u" y "c", siendo su nombre y contraseña respectivamente.

![image](https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/assets/141444036/061cd5b3-529c-42af-a342-cdb3eda76699)

* Pantalla Registro: El usuario se registra ingresando su nombre de usuario y contraseña. Luego se le redirige al menú principal. Por esta entrega, como aún no está implementada la lógica de la base de datos, no se almacena dicho usuario en la base de datos, por tanto no se podría loguear luego con los datos anteriormente ingresados.

![image](https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/assets/141444036/81e6eb2d-4cda-4d7a-8b00-f8e05d6338a8)

* Pantalla Menú Principal: El usuario puede elegir reservar una hora, modificar una hora. Si elige reservar una hora, el puede elegir el día, mes y bloque que se desea que esté disponible, para luego ingresar los datos asociados a dicha hora (los cuales no se almacenan en la base de datos pues aún no está dicha parte). También, el usuario puede elegir modificar una hora (por esta entrega muestra una cita u hora por defecto, pues como aún no esta implementada la lógica de la base de datos, no se pueden mostrar las suficientes horas). Dicha persona debe ingresar los datos en los diferentes campos y luego presionar modificar, reflejándose por pantalla la actualización de dichos datos. Por último, puede elegir cerrar sesión, lo que lo redigirá a la Pantalla Inicial.

![image](https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/assets/141444036/e53da124-1a51-4eff-ab04-6d4dc1b938e5)

![image](https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/assets/141444036/ba0117f3-95fa-48f2-8c48-1214678711d7)

* Reserva de hora: El usuario verá un calendario, en donde se podra seleccionar el mes y dia(por default mes actual). Del dia seleccionado se desplegaran todos los bloques disponibles del dia, uno puede seleccionar cualquiera de estos bloques para ver disponibilidad en el, tanto el tipo de examen como el especialista en turno seran mostrados correspondientemente. Esta ultima caracteristica aun esta pendiente en cuanto a implementacion, ya que se espera a tener la base de datos operacional para definir un método de visualizacion apropiado.

<img width="355" alt="image" src="https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/assets/115563015/f1c57ef1-5cf8-4b7f-bb71-de0498aaf251">
<br>
<img width="363" alt="image" src="https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/assets/115563015/8001805e-f87a-48d9-80db-d98dc195ff9d">


El video que ejemplifica la anterior implementación es el siguiente (se encuentra también en el readme): [Video](https://youtu.be/NQQ-IRNuduo)