* Diagrama de secuencia HU1 ("_Como Médico Imageneólogo, quiero tener un registro de quienes ingresen las horas (citas) a imagenología, para evitar que se sobrescriban horas dadas con anterioridad_"): Se busca representar el escenario en el que la Secretaria registra en el sistema una cita.
![DiagramaSecuenciaHU1 (1)](https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/assets/141444036/25bc7325-5c1f-4b6d-b431-e00ff62819f4)

El mensaje "OK" denota un mensaje de confirmación que indica que el registro fue almacenado.

* Diagrama de secuencia HU2 ("_Como Médico Imageneólogo, quiero tener un sistema automatizado de registro de horas, para reducir los errores que se generan debido a la naturaleza estática del papel._"): Se busca representar el escenario en el que el Médico Imageneológo esta modificando una hora (se reemplaza la naturaleza estática que impide cambios).
![HU2](https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/assets/141444036/09fe9ee1-94e0-4581-90dd-1d5ef743e195)

El mensaje "OK" denota un mensaje de confirmación que indica que el registro fue almacenado.

* Diagrama de secuencia HU5 ("_Como Médico Imageneólogo, quiero garantizar que el sistema de gestión de citas cumpla con los estándares de seguridad de datos para proteger la información confidencial de los pacientes._"): Se busca representar el escenario de inicio sesión (autentificación) de algún miembro del personal administrativo en el sistema. Dicha persona no podrá acceder al sistema hasta que se autentifique correctamente.
![DiagramaSecuenciaHU5](https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/assets/141444036/04814b95-946d-4be6-8445-88dd1fdebdf7)

OBS: DatosCuenta adquiere valor Null cuando al hacer la consulta sobre todos los registros de personal, no se encuentren coincidencias en base los datos entregados (rut y contraseña).
