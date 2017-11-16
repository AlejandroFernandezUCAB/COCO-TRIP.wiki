#Vista de seguridad
|Usuarios autentificados|
| ¿En qué consiste? | ¿Cómo se aplicará? | ¿Qué componentes deben usarse? | ¿Cómo interactúan dichos componentes? |
| ----------------- | ------------------ | ------------------------------ | ------------------------------------- |



|Se le solicitará al usuario para ingresar a su cuenta un nombre de usuario que será único y una contraseña.|Al momento de ingresar al sistema el usuario deberá llenar un formulario en el cual deberá colocar el nombre de usuario y contraseña.|Debe usarse la clase GestionUsuarios_Controlles que es la clase encargada del manejo de datos de usuarios entre la aplicación y el servidor mediante el WebService.|Interactúa mediante la red con un Web Service tipo Restful que se encarga de recibir las peticiones de inicio de sesión y realizar consultas en la base de datos.