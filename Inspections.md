# Problema con 'rut' en validacion de accesorios (registro.js)

> ![rutfalla](https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/assets/119150243/996f16c4-b2b4-4154-b60d-25f483ded183)
> ![rut](https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/assets/119150243/9bbb50a7-b6d1-411d-9c9f-7c1a65a4e57c)

> En JavaScript, los accesorios normalmente se pasan como objetos simples, lo que puede generar errores y confusión al trabajar con componentes que tienen requisitos de accesorios específicos. Sin embargo, carece de seguridad y claridad de tipos al pasar accesorios a componentes en una base de código.

> Al definir tipos de accesorios de componentes, los desarrolladores pueden imponer la seguridad de tipos y proporcionar documentación clara para los accesorios esperados de un componente. Esto ayuda a detectar posibles errores en tiempo de compilación. También mejora la capacidad de mantenimiento del código al facilitar la comprensión de cómo se deben usar los componentes y qué accesorios aceptan.

> Para abordar la falta de seguridad y claridad de tipos al pasar accesorios (props) en JavaScript, utilizaremos PropTypes de React. Estas acciones aumentarán la robustez y claridad de los componentes, facilitando su uso correcto y reduciendo errores.

> En particular se importó Proptypes y se añadió la definición de Proptypes al componente reserva, lo cual nos permite verificar dinámicamente las propiedades de nuestros componentes. Facilitando la detección de errores y garantizando que el componente se utilice de forma correcta.
![pass1](https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/assets/115563015/4cd44f9d-8be3-4b8b-a496-61ba42d65d4a)

***


# Problema con Evite elementos interactivos no nativos. Si no es posible utilizar
HTML nativo, agregue una función adecuada y soporte para tabulación, mouse, teclado y entradas táctiles a un elemento de contenido interactivo (app.js).

> ![falla2](https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/assets/119150243/b85f3577-741d-4c6b-9f79-0e050b03e088)

> ![FALLA22](https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/assets/119150243/ded9dda4-f4a5-4fba-a8fc-dc87f3cbe4ea)

> Cuando los elementos no interactivos tienen controladores interactivos, pueden surgir varios problemas:
> * Comportamiento inesperado: los elementos no interactivos no están diseñados para ser interactivos, por lo que agregar controladores interactivos puede provocar un comportamiento inesperado. Por ejemplo, los elementos no interactivos no reciben naturalmente el foco del teclado, por lo que es posible que los usuarios del teclado no puedan activar el controlador.
> * Confuso para las tecnologías de asistencia: Es posible que las tecnologías de asistencia no anuncien correctamente los elementos no interactivos con los controladores interactivos. ****Esto puede dificultar que los usuarios comprendan cómo interactuar con el contenido.****
> * Violación de los estándares HTML: el uso de controladores interactivos en elementos no interactivos puede verse como un mal uso de HTML, ya que va en contra del uso previsto de estos elementos.
Al exigir que los controladores interactivos solo se utilicen en elementos interactivos, esta regla ayuda a crear una experiencia más predecible y fácil de usar para todos los usuarios, y garantiza que el contenido web
cumpla con los estándares y las mejores prácticas de accesibilidad.
> Para abordar el problema de controladores interactivos en elementos no interactivos, revisaremos y refactorizaremos el código para asegurar que solo los elementos diseñados para ser interactivos (como botones y enlaces) tengan controladores de eventos. Añadiremos atributos ARIA y utilizaremos elementos HTML semánticos para mejorar la accesibilidad. También verificaremos el cumplimiento de los estándares HTML usando validadores y proporcionando capacitación sobre mejores prácticas de accesibilidad. Estas acciones mejorarán la experiencia del usuario y garantizarán la accesibilidad y coherencia del contenido web.

> En especifico se reemplazaron los div con clase clickeable y manejadores onClick a favor the "button" con la misma clase. Esto permite que los elementos nativos sean interactivos y asegura accesibilidad.
![pass2](https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/assets/115563015/dd593155-a783-4820-885a-cdd6636fa353)

> Material adicional se encuentra en [Inspections](https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-01/tree/main/inspections)
