{| 
!Caso de Uso
|CU_09_01: Crear Categorías/Subcategorías
|-
!colspan="2"|Precondiciones
|-
|colspan="2"|
# Acceder al sitio web del back office.
# Elegir la opción “Agregar” bajo la opción “Categorías”

|-
!Condición Final del Éxito
|El administrador podrá añadir una nueva categoría.
|-
!Condición Final de Fallo
|El administrador no podrá agregar nuevas categorías.
|-
!Actor Primario
|El administrador del Back Office.
|-
!Disparador
|El administrador del Back Office selecciona la opción 
“Agregar” bajo la opción “Categorías”.
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
# El administrador ingresa al sitio web.
# El administrador selecciona en el menú lateral, la opción de Categorías, lo que despliega varias sub-opciones, para luego elegir la opción “Agregar”.
# El administrador podrá  agregar una nueva categoría, colocando el nombre de la misma, y seleccionando la categoría superior (si se quiere agregar una subcategoria).
# El administrador presiona “Agregar Categoría”.
#Fin del caso de uso.

|-
!colspan="2"|Extensiones
|-
|colspan="2"|
6.1. Hubo un error y la categoria/subcategoria no fue agregada
     6.1.1. El sistema detecta el error.
     6.1.2. El sistema muestra mensaje informando qué error ocurrió.
|-
!colspan="2"|Planificación
|-
|colspan="2"|
#Prioridad: Alta
#Fecha: 12/11/2017
|}

{| 
!Caso de Uso
|CU_09_02: Editar Categorías/Subcategorías
|-
!colspan="2"|Precondiciones
|-
|colspan="2"|
# Acceder al sitio web del back office.
# Elegir la opción “Ver Categorías”.
# En el listado de todas las categorías, acceder a la opción para editar, representada por un icono de lápiz.
|-
!Condición Final del Éxito
|El administrador modifica la información de una categoría.
|-
!Condición Final de Fallo
|El administrador no puede editar la información de una categoría.
|-
!Actor Primario
|*Administrador
|-
!Disparador
| El administrador selecciona la opción “Editar” en la categoría que desea modificar, representada por el icono de un lápiz.
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
#Acceder al sitio web del back office.
#Elegir la opción de Categorías en el menú lateral, el cual despliega varias opciones, para elegir la opción “Ver Categorías”.
#En el listado de todas las categorías, cada una de ellas muestra un listado de opciones, acceder a la opción de “Editar” con el ícono de un lápiz.
#El administrador podrá editar el nombre de la categoría, su descripción y si desea convertirla en una subcategoría, puede moverla o asignarla a otra categoría.
#El administrador guarda los cambios realizados.
#Fin del caso de uso.

|-
!colspan="2"|Extensiones
|-
|colspan="2"|
3.1. Para editar las subcategorías, se selecciona en el listado, la opción de “Listar Subcategorías”,representada con un icono de lista. <br>
3.1.1. Se mostrará el listado de subcategorías de la categoría seleccionada,el cual tiene<br> el mismo formato que el listado de categorías. Se accede a la opción de “Editar” con el ícono de un lápiz para poder editarla. <br>
5.1. Hubo un error y la categoria/subcategoria no fue modificada
     5.1.1. El sistema detecta el error.
     5.1.2. El sistema muestra mensaje informando qué error ocurrió.
|-
!colspan="2"|Planificación
|-
|colspan="2"|
#Prioridad: Alta
#Fecha: 12/11/2017
|}

{| 
!Caso de Uso
|CU_09_03: Activar/Desactivar Categorías/Subcategorias.
|-
!colspan="2"|Precondiciones
|-
|colspan="2"|
#Acceder al sitio web del back office.
#Seleccionar la opción “Ver Categorías”.
|-
!Condición Final del Éxito
|El administrador activa o desactiva según desee, una categoría del sistema.
|-
!Condición Final de Fallo
|El administrador no puede alterar el estado de  una categoría o subcategoria del sistema.
|-
!Actor Primario
|*Administrador.
|-
!Disparador
|Acceder a la opción “Ver Categorías” bajo “Categorías” en el menú lateral del sitio de Back Office.
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
# El administrador accede al sitio web del Back Office.
# Se accede a la opción en el menú lateral, que corresponde a las “Categorías”, y despliega varias opciones, se accede a la opción “Ver Categorías”.
# El administrador podrá visualizar una tabla con todas las categorías.
# En la tabla, existe un boton (tipo check) que permite visualizar el estatus de la categoría y a su vez, modificarlo.
# El administrador activa o desactiva el estatus de la categoría al presionar el botón.
# Fin de caso de uso.
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
3.1. El administrador selecciona “Listar Subcategorías” para editar el estatus de alguna subcategoría. <br>
3.1.1.  El administrador podrá visualizar una tabla con todas las subcategorías correspondientes a la categoría seleccionada. <br>
3.1.2. En la tabla, existe un botón (tipo check) que permite visualizar el estatus de la subcategoría y a su vez, modificarlo. <br>
3.1.3. El administrador modifica el estatus de la subcategoría al presionar el botón.<br>
3.2.Hubo un error y la categoria/subcategoria no fue activada o desactivada.
     3.2.1. El sistema detecta el error.
     3.2.2. El sistema muestra mensaje informando qué error ocurrió.
|-
!colspan="2"|Planificación
|-
|colspan="2"|
#Prioridad: Alta
#Fecha: 12/11/2017
|}

{| 
!Caso de Uso
|CU_09_04: Listar Categorías
|-
!colspan="2"|Precondiciones
|-
|colspan="2"|
# Acceder al sitio web del back office.
# Seleccionar “Ver Categorías”.
|-
!Condición Final del Éxito
|El administrador podrá visualizar el listado de las categorías <br> existentes en el sistema.
|-
!Condición Final de Fallo
|El administrador no podrá visualizar ningún listado correspondiente a las <br>categorías existentes en el sistema.
|-
!Actor Primario
|*Administrador
|-
!Disparador
|Acceder a la opción “Ver Categorías” bajo “Categorías” en el menú lateral izquierdo del sitio de Back Office.
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
# El administrador accede al sitio web del Back Office.
# El administrador accede a la opción en el menú lateral que corresponde a las <br>“Categorías” que despliega varias opciones, y selecciona la opción “Ver Categorías”.
# El administrador podrá visualizar una tabla con todas las categorías existentes actualmente.
# Fin de caso de uso.
|-
!colspan="2"|Subvariación
|-
|colspan="2"|
3.1.  CU_09_05. <br>
3.2. Hubo un error y las categorias no fueron listadas
     3.2.1. El sistema detecta el error.
     3.2.2. El sistema muestra mensaje informando qué error ocurrió.
|-
!colspan="2"|Planificación
|-
|colspan="2"|
#Prioridad: Alta
#Fecha: 12/11/2017
|}

{| 
!Caso de Uso
|CU_09_05: Listar Subcategorías
|-
!colspan="2"|Precondiciones
|-
|colspan="2"|
# Acceder al sitio web del back office.
# Seleccionar “Ver Categorías”.
# Seleccionar “Listar Subcategorías” de una categoría en la lista.
|-
!Condición Final del Éxito
|El administrador podrá visualizar el listado de las subcategorías <br> de una categoría existente en el sistema.
|-
!Condición Final de Fallo
|El administrador no podrá visualizar el listado de las subcategorías <br> de una categoría existente en el sistema.
|-
!Actor Primario
|*Administrador
|-
!Disparador
|Seleccionar la opción “Listar Subcategorías” de una categoría, en la lista de categorías
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
# El administrador accede al sitio web del Back Office.
# El administrador accede a la opción en el menú lateral que corresponde a las <br>“Categorías” que despliega varias opciones, y selecciona la opción “Ver Categorías”.
# El administrador selecciona la opción “Listar Subcategorías” de una categoría, en la lista de categorías, representada por el icono de una lista.
# El administrador podrá visualizar el listado de las subcategorías de una categoría existente en el sistema.
# Fin de caso de uso.
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
3.1. Hubo un error y las subcategorías de una categoría no fueron listadas
     3.1.1. El sistema detecta el error.
     3.1.2. El sistema muestra mensaje informando qué error ocurrió.
|-
!colspan="2"|Planificación
|-
|colspan="2"|
#Prioridad: Alta
#Fecha: 12/11/2017
|}


{| 
!Caso de Uso
|CU_09_06: Ver detalle de categoría
|-
!colspan="2"|Precondiciones
|-
|colspan="2"|
# Acceder al sitio web del back office.
# Seleccionar “Ver Categorías”.
# Seleccionar “Ver detalle” de una categoría en la lista, representada con un icono de lupa.
|-
!Condición Final del Éxito
|El administrador podrá visualizar la información referente a la categoría seleccionada.
|-
!Condición Final de Fallo
|El administrador no podrá visualizar la información referente a la categoría seleccionada.
|-
!Actor Primario
|*Administrador
|-
!Disparador
|Seleccionar la opción “Ver detalle” de categoría, en la lista de categoría
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
# El administrador accede al sitio web del Back Office.
# El administrador accede a la opción en el menú lateral que corresponde a las <br>“Categorías” que despliega varias opciones, y selecciona la opción “Ver Categorías”.
# El administrador selecciona la opción “Ver detalle” de categoría, en la lista de categorías.
# El administrador podrá visualizar la información referente a la categoría seleccionada.
# Fin de caso de uso.
|-
!colspan="2"|Subvariación
|-
|colspan="2"|
2.1. El administrador selecciona la opción “Listar Subcategorías” de una categoría, en la lista de categorías, representada por el icono de una lista.<br>
2.1.1 El administrador podrá visualizar el listado de las subcategorías de una categoría existente en el sistema.<br>
2.1.2. El administrador selecciona la opción “Ver detalle” de categoría, en la lista de subcategorías. <br>
2.1.3. El administrador podrá visualizar la información referente a la subcategoría seleccionada. <br>
3.1. Hubo un error y el detalle de la categoria no fue desplegado
     3.1.1. El sistema detecta el error.
     3.1.2. El sistema muestra mensaje informando qué error ocurrió.
|-
!colspan="2"|Planificación
|-
|colspan="2"|
#Prioridad: Alta
#Fecha: 12/11/2017
|}