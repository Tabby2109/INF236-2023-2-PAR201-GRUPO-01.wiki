# Concerns:

* ## **Autorización:** 

> Este proyecto de salud tiene como requerimiento que en el sistema sólo puedan acceder quienes estén autorizados, pues se maneja información sensible y privada sobre los datos de cada paciente. La cliente solicita expresamente que cada persona tenga su cuenta de acceso, así como también que quede un registro las acciones realizadas por cada usuario. Éste es uno de los principales requerimientos planteados en el proyecto, en el cual desde Análisis y Diseño se planteó la necesidad de evitar que se realicen acciones indebidas como que la secretaria y personal encargado de registro de horas como Tens modifiquen horas y luego nadie reconozca haber realizado dicho cambio.

> Lo anterior impacta en el atributo de calidad de **Seguridad** e impacta en decisiones de diseño de arquitectura como la necesidad de implementar un Módulo de Autenticación el cual incluya un login, así como una verificación de credenciales. Es necesario tener un módulo que se encargue de gestionar la sesión de los clientes para poder asegurar que se pueda acceder sólo mediante las cuentas de acceso de cada usuario, para que de está forma sea reconocible en el sistema el usuario que realizó la modificación. Nuestro equipo implemento un módulo en el backend que se encarga de gestionar los inicios de sesión verificando en la base de datos que los datos ingresados son consistentes.

> Además, impacta en la decisión de diseño de tener un registro de acciones los cuales son almacenados en una base de datos. Esta decisión impacta en nuestro diseño pues utilizamos un sistema de base de datos en la nube como Mongo DB Atlas, para permitir poder acceder desde cualquier dispositivo que maneje el personal encargado de la reserva de horas, y que en caso de que ingrese nuevo personal al centro de salud, que la cuenta de dicha persona quede almacenada en la base de datos y, al estar en la nube, sea reconocible para todos los otros dispositivos también conectados a la base de datos.

> Lo anterior plantea los siguientes **trafe-offs**, junto con sus riesgos:

> **1. Seguridad vs. Usabilidad:** Implementar un sistema de autenticación robusto puede aumentar la seguridad, pero también puede complicar el proceso de acceso para los usuarios. Si se implementa un sistema de autenticación demasiado robusto incurre en riesgo de _Confusión para los Usuarios_, pues podría llevar a errores en el proceso de acceso y posiblemente a un aumento en la frustración del usuario. Es importante que el sistema de autenticación sea robusto, pero que a la vez sea usable.

> **2. Complejidad vs. Mantenibilidad:** El registro detallado de acciones puede agregar complejidad al sistema, lo que puede dificultar su mantenimiento a largo plazo, ya que cada cambio en el registro de acciones podría requerir modificaciones significativas en el código. Esto plantea como principal riesgo la _Ralentización del Desarrollo_, pues requiere realizar una revisión sobre cada funcionalidad nueva añadida al sistema para que cumpla con el registro de acciones.


* ## **Usabilidad-Facilidad de uso**:

> Este concern viene ligado con la preocupación de los stakeholders sobre el atributo de calidad de **Usabilidad** y la experiencia del usuario al interactuar con el software. Está relacionado con hacer la tecnología accesible y sencilla de usar.

> Se dio gran énfasis en este "concern" en un principio, sobre garantizar la facilidad y sencillez de uso. De cómo todos sus usuarios, tanto por parte de funcionarios del hospital como pacientes/clientes, deben ser capaces de intuitivamente usar la plataforma.

> A la hora de diseñar las interfaces del proyecto, se tomó en cuenta:

> UX(User Experience): Buscando mejorar la experiencia para entregar una mayor satisfacción. 

> Productividad: El Sistema busca ser complementario, algo que contribuya a la productividad, es decir no algo que termine restando por sobre complicar las cosas, en este caso mientras más sencillo y fácil de aprender mejor, de esta forma no se pierde tiempo tratando de aprender si no es una mejora casi directa a lo que había previamente.

> Costo de Soporte: Un sistema que sea user-friendly reducirá la necesidad de una amplia formación y soporte.

> Éxito de mercado: Desde la perspectiva de los paciente/clientes una plataforma fácil de usar será mucho más atractiva que algo contra lo que uno tiene que luchar para conseguir lo que uno quiere. Abarcando una audiencia más amplia.

> Los trade-offs asociados a la facilidad de uso, son la pérdida de funcionalidad avanzada, ya que debe existir un balance entre la facilidad de uso, la funcionalidad y el user-friendliness. Mientras más tenga de uno, menos tendré de la otra. Inherentemente, un software mientras más complejo y más funcionalidades posea, será más difícil su uso apropiado, tornándose en un software profesional. Por el contrario, uno más general e intuitivo perderá capacidades. Seguridad o conveniencia, más seguridad puede llevar a pasos adicionales para la autenticación y, dependiendo del contexto, como en este, podría no llegar a valer la molestia y hasta convertirse en algo tedioso.



* ## **Compartición de Recursos y Datos:** 

> El concern de Compartición de Recursos y Datos se refiere a cómo los diferentes actores (jefe de unidad, TENS, secretarias y pacientes) comparten y acceden a los recursos y datos dentro del sistema de citas y agendas. En este contexto, se trata de gestionar la forma en que estos usuarios interactúan con la agenda y las citas, asegurando que la información esté disponible y sea consistente, mientras se mantienen los controles de acceso necesarios para proteger la privacidad y la integridad de los datos.

> Es fundamental que los datos y recursos generados en el sistema, como las citas y la información del paciente, estén disponibles y accesibles para todos los roles relevantes dentro del servicio de imagenología. Por ejemplo:

> Secretaria: Cuando la secretaria agenda una cita para un paciente, esta información debe ser inmediatamente accesible para otros usuarios autorizados, como el jefe de unidad y los TENS.

> Jefe de Unidad: El jefe de unidad debe poder visualizar y modificar las citas según sea necesario para asegurar una gestión eficiente del flujo de trabajo y los recursos del departamento.
 
> TENS: Los técnicos en enfermería necesitan acceso a las citas y a la información relevante del paciente para preparar los equipos y asistir en los procedimientos.
 
> Pacientes: Los pacientes deben poder ver sus citas y recibir notificaciones, garantizando que tengan la información actualizada para asistir a sus consultas.
 
> Esta compartición de datos asegura que todos los actores involucrados en el proceso tengan acceso a información actualizada y consistente, permitiendo una gestión coordinada y eficiente de las citas y otros recursos, y asegurando así una operación fluida y de alta calidad en el servicio.
 
> Interoperabilidad
 
> El concern impacta directamente con el atributo de calidad **Interoperabilidad**, el cual implica equilibrar múltiples factores para asegurar que los datos puedan ser compartidos de manera segura, eficiente y consistente. La interoperabilidad es crítica para que los usuarios puedan comunicarse y trabajar juntos sin problemas. A continuación se presentan algunas estrategias utilizadas para abordar el concern:

> * Uso de APIs:
> Descripción: Las APIs permiten que diferentes sistemas se comuniquen y compartan datos de manera estándar y controlada.
> Impacto: Facilita la integración de sistemas internos y externos, mejorando la eficiencia y la coherencia de los datos compartidos.
 
> * Infraestructuras en la Nube:
> Descripción: Utilizar servicios en la nube para alojar el sistema de citas y agendas permite una mayor escalabilidad, disponibilidad y seguridad.
> Impacto: Mejora la disponibilidad y capacidad de manejar altos volúmenes de datos y solicitudes, garantizando acceso constante para todos los usuarios.

> Entre los requisitos derivados de la Compartición de Recursos y Datos podemos destacar el **Control de Acceso**, el cual es implementado con un sistema de login para garantizar que solo los usuarios autorizados puedan acceder a los recursos y datos compartidos.

> **Trade-offs y sus riesgos**
 
> 1. **Usabilidad vs Seguridad**: El cumplir con el atributo de calidad de **Interoperabilidad**, requiere implementar medidas de seguridad robustas (como cifrado y control de acceso), pero puede hacer que el sistema sea más difícil de usar, especialmente para usuarios menos técnicos, por otro lado el no implementar estas medida de seguridad , podría inducir accesos no autorizados y filtración de datos sensibles.

> 2. **Interoperabilidad vs Complejidad y Rendimiento**: Compartir datos en tiempo real entre múltiples sistemas puede aumentar la complejidad del sistema y afectar su rendimiento. El sistema podría volverse más lento o experimentar tiempos de respuesta más largos debido a la sobrecarga de gestionar múltiples conexiones y sincronizaciones de datos.

> En resumen, la compartición de recursos y datos es esencial para la interoperabilidad en nuestro software. Al asegurar que los datos sean accesibles, consistentes y seguros para todos los actores relevantes, se mejora la eficiencia y la calidad del servicio. El uso de APIs y infraestructuras en la nube son estrategias clave que permiten alcanzar estos objetivos. Sin embargo, es crucial gestionar los trade-offs y mitigar los riesgos asociados para lograr un sistema equilibrado y efectivo.
































