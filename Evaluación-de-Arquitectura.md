### # Concerns:

* ## **Autorización:** 

> Este proyecto de salud tiene como requerimiento que en el sistema sólo puedan acceder quienes estén autorizados, pues se maneja información sensible y privada sobre los datos de cada paciente. La cliente solicita expresamente que cada persona tenga su cuenta de acceso, así como también que quede un registro de las acciones realizadas por cada usuario. Éste es uno de los principales requerimientos planteados en el proyecto, en el cual desde Análisis y Diseño se planteó la necesidad de evitar que se realicen acciones indebidas como que la secretaria y personal encargado de registro de horas como Tens modifiquen horas y luego nadie reconozca haber realizado dicho cambio.

> Lo anterior impacta en el atributo de calidad de Seguridad e impacta en decisiones de diseño de arquitectura como la necesidad de tener Módulo de Autenticación el cual incluya un login, así como una verificación de credenciales. Además, impacta en la decisión de diseño de tener un registro de acciones los cuales son almacenados en una base de datos en la nube como lo es MongoDB Atlas, un servicio de Base de Datos almacenado en la nube. 

> El concern de autorización requiere 



































