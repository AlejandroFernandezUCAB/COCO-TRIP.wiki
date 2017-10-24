# Introducción
### Propósito
El siguiente documento tiene como propósito señalar e informar todos los componentes que conforman un sistema que promueve el desarrollo turístico y la información de eventos que ocurren en estos destinos. COCO-TRIP es una aplicación móvil que ayuda a mejorar la circulación de información sobre eventos que ocurren en destinos turísticos, permitiéndoles a sus usuarios interactuar en el sistema informándose de actividades y lugares a los cuales pueden asistir además de poder crear eventos que desean realizar en un determinado lugar. Hoy en día las maneras de informarse sobre actividades turísticas en determinados destinos atractivos para los usuarios son muy escasas e informan de forma incompleta o no se logra difundir bien la información, de esta forma se tiene como un objetivo cubrir estos puntos y a su vez aportar un impulso a los eventos y actividades del turismo. Para entendimiento del cliente se repasarán cada uno de los componentes que conforman el sistema, especificando su propósito y función que cumplen dentro del mismo, adicionalmente se detallarán las distintas formas en las que el usuario puede interactuar con el sistema y finalmente señalar las ventajas y restricciones comprendidas en el sistema.

### Alcance
El sistema presentará un conjunto de funcionalidades que permitirán a los usuarios de una manera eficiente e intuitiva manejar el desarrollo turístico y la información de eventos. Este se encontrará dividido en varios módulos los cuales presentarán funciones específicas.

* ### Módulo de ingreso y gestión de registro de usuario y página inicial
COCO-TRIP tiene un módulo para la gestión del registro e inicio de sesión de los usuarios, así como una página de “Home page” que le permitirán a los usuarios realizar las acciones descritas a continuación:

•	El módulo permitirá a los usuarios registrarse en el sistema, lo que es recopilar sus datos para que sea posible autenticarlo.

•	El modulo le permitirá al usuario generar una contraseña y un nombre de usuario único.

•	El modulo permitirá al usuario iniciar sesión en el sistema mediante su correo o nombre de usuario y su contraseña.

•	El módulo permitirá a los usuarios iniciar sesión en el sistema mediante su perfil de Facebook.

•	El módulo permitirá a los usuarios iniciar sesión en el sistema mediante su perfil de Google plus.

•	El modulo permitirá a aquellos usuarios que generaron una contraseña y nombre de usuario mediante el registro, recuperar dicha contraseña en caso de que la olvidaran.

•	El modulo permitirá a los usuarios desplegar en la página de “inicio” un menú para navegar por los otros módulos a los que los usuarios tengan acceso, además de mostrarle el evento más próximo a ocurrir y el lugar turístico más cercano a él. Tomando en cuenta sus preferencias. 

* ### Módulo para la gestión del perfil del usuario y sus preferencias
COCO-TRIP tiene un módulo para la gestión del perfil del usuario y sus preferencias. Este módulo tiene como propósito permitir a los usuarios editar sus datos y preferencias en cualquier momento, además de poder borrar su cuenta si este lo desea. Entre las diversas funcionalidades que tiene este módulo, el usuario podrá editar datos sus datos personales como su nombre, apellido, su fecha de nacimiento, su género, su foto y además podrá cambiar su contraseña. A su vez el usuario podrá editar sus preferencias, ya que estas son primordiales a la hora de darle sugerencias de eventos o sitios turísticos.  Otra funcionalidad de este módulo es que el usuario podrá modificar la configuración del sistema, aquí podrá gestionar sus cuentas vinculadas. Este módulo también le permitirá al usuario borrar su cuenta si este lo desea.
* ### Módulo para la gestión de amistades y grupos

COCO-TRIP posee un modulo para la gestión de amigos y grupos, que tiene como ventajas impulsar el desarrollo de amistades y comunicación entre usuarios de la aplicación. Entre las funcionalidades se encuentran las posibilidades de agregar un amigo, buscar usuarios para agregar como amigos, ver el perfil del usuario que se quiere agregar, visualizar la lista de amigos actuales, eliminar un amigo, recibir notificaciones para solicitudes de amistad y recomendar la aplicación a personas que no se encuentran en el sistema. Además cuenta con la posibilidad de crear grupos de amigos, visualizar el detalle de los mismos, visualizar la lista de grupos actuales, modificar las características del grupo, salir del grupo (Si no es el creador) y eliminar un grupo (Si es el creador).

* ### Módulo para la gestión de eventos y actividades
COCO-TRIP posee un módulo para la gestión de eventos y actividades que busca facilitar la interacción del cliente con el aplicativo, el alcance del módulo es el siguiente:

•	 Incrementar la satisfacción del cliente/usuario final con el aplicativo.

•	 Facilitar la búsqueda de eventos y lugares turísticos de preferencia del cliente.

•	 Facilitar la creación de eventos públicos o privados.

•	 Disminuir los tiempos de búsqueda de eventos y sitios turísticos cercanos.


* ### Módulo para la gestión de del itinerario
COCO-TRIP contará con un módulo para la gestión del itinerario, el cual ofrecerá varias funcionalidades que podrán ser utilizadas por el usuario final del producto, entre las cuales estarán: la gestión del itinerario, como lo indica el nombre del módulo, que abarca la consulta, creación, modificación y eliminación del mismo; y la posibilidad de agregar, quitar y consultar el detalle de eventos, actividades o lugares turísticos. 
<br>
Igualmente, se dispondrá de un calendario en el cual estarán marcadas las fechas que contengan algún tipo de actividad registrada. Y será configurable, posibilitando la selección de los itinerarios que se quieren reflejar en el mismo, así como también la modificación del formato de vista (por día, semana, mes o año). 
<br>
El módulo también incluye un sistema de configuración y envío de notificaciones que consiste en el envío de las mismas, según la previa configuración del mismo por parte del usuario. 

* ### Módulo de chat entre amistades y grupos

El sistema permitirá a los usuarios comunicarse mediante la utilización de chats entre sus grupos y amistades agregadas a su perfil, estos dispondrán de opciones para la gestión estos, como inicializar que permitirá de forma automática enviar mensajes entre amigos o grupos; y eliminar permitiendo borrar cualquier historial de la información del chat;  posteriormente una vez inicializado un chat entre un amigo o grupo se podrá escribir y recibir mensajes pudiendo visualizar el remitente, hora de envió y estado, adicionalmente se podrán modificar y eliminar dichos mensajes, mostrando una notificando a los usuarios de cuando ocurrieron estas acciones y finalmente el usuario podrá leer el historial de sus conversaciones guardadas en el cliente.

* ### Módulo para la gestión de lugares turísticos y actividades en lugares turísticos

COCO-TRIP deberá contener un módulo de gestión de lugares turísticos y actividades en lugares turísticos que permita consultar, agregar, modificar y activar o desactivar los lugares turísticos, así como agregar, modificar o eliminar las actividades correspondientes a cada lugar turístico. El módulo debe ser capaz de desplegar una lista de los lugares turísticos registrados y consultar la información detallada de cada lugar turístico, de igual forma debe ser capaz de consultar la información detallada de cada actividad asociada al lugar turístico. Debe poder registrar un nuevo lugar turístico en el sistema introduciendo los siguientes datos: nombre del lugar turístico, una o más categorías, una o más sub-categorías, una o más fotos del lugar turístico, descripción del lugar turístico, horario de apertura y cierre, se permite de manera opcional agregar un precio de entrada al lugar turístico, dirección del lugar turístico, ubicación o coordenadas GPS del lugar turístico, correo electrónico y número de teléfono. El registro debe también permitir la creación de actividades dentro del lugar turístico de manera opcional, cada actividad debe contener los siguientes datos: nombre de la actividad, foto y su descripción. Todos estos datos se deben poder modificar posteriormente respetando los datos obligatorios y opcionales, así como se debe poder agregar, modificar o eliminar una actividad asociada a un lugar turístico. Por último, se debe permitir la opción de activar o desactivar los lugares turísticos registrados en caso de que la situación lo amerite.

* ### Módulo para la gestión de eventos y localidades de eventos

COCO-TRIP ofrece un módulo para la gestión de eventos y localidades de eventos. Este módulo permitirá al administrador de la aplicación agregar localidades por categorías colocando su respectiva información: nombre, ubicación, descripción y señalar la categoría preferida. Una vez creada la localidad, el sistema ofrecerá las opciones de actualizar datos y eliminarla, si así lo desea el usuario. Además de estas funcionalidades, este módulo también permitirá la creación de eventos en alguna de las localidades existentes, actualizar datos y eliminar tambien el evento, la información pertinente de los eventos son: nombre del evento, descripción, precio de entrada fecha y localización del evento.
* ### Módulo para la gestión de categorías

COCO-TRIP posee un módulo para la gestión de categorías que serán partes del funcionamiento del sistema. Entre las funcionalidades que poseerá dicho modulo, se encuentra la posibilidad de crear dos tipos de categorías, una categoría principal con un nombre para la misma, descripción y una sub-categoría perteneciente a la categoría principal con la modalidad de dos niveles. Modificación de una categoría existente con los datos registrados en su creación. Habilitación o anulación de una categoría existente. Listar las categorías que existen en el sistema.

## Definiciones, siglas y abreviaciones
| Concepto | Descripción |
| --- | --- |
| Requerimiento Funcional | Exponen la interacción entre el sistema y el entorno donde se desenvuelve independientemente de su implementación. |
| Requerimiento No funcional | Exponen características del sistema que son apreciables por el usuario, que no incluyen una relación directa con el comportamiento funcional del sistema. Los requerimientos no funcionales abarcan restricciones como el desempeño, la precisión, recursos consumidos, seguridad, etc. | 
| Caso de Uso | Representa una funcionalidad que puede ejecutar un actor en el sistema. Es una descripción funcional del sistema. | 
| Gestión | En este sistema específico se refiere a las operaciones de Agregar, Consultar, Modificar, Eliminar y, dependiendo del caso, Activar e Desactivar. |

## Referencias

* IEEE std. 8-30. IEEE “Recomended practice for software requirements specifications”, IEEE, 2011.

## Apreciación Global

El documento se encuentra estructurado en áreas que abarcan información relevante acerca de las diferentes funcionalidades que presentara el sistema a desarrollar, así como las diferentes condiciones que implican en cada una de ellas.

Además, se presentan los diseños basados en el modelo UML de los diferentes procesos que llevara a cabo el sistema durante su funcionamiento. Estos se presentarán en forma de diagrama y cubrirán aspectos relevantes del mismo.

El documento presenta 4 áreas: para la descripción general del proyecto, descripción de requisitos específicos, requerimientos funcionales y no funcionales y diagramas.
