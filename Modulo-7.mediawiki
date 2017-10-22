{| 
!Caso de Uso
|CU_07_01: Consultar lugares turísticos
|-
!colspan="2"|Precondiciones
|-
|colspan="2"|
# Menú de lugares turísticos desplegado.
|-
!Condición Final del Éxito
|Se despliega una pantalla con la información detallada del lugar turístico en la interfaz.
|-
!Condición Final de Fallo
|El usuario selecciona otra opción disponible en el sidebar.
|-
!Actor Primario
|*Administrador.
|-
!Disparador
|El usuario presiona en el sidebar la opción de ver todos los lugares turísticos registrados.
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
# El usuario presiona en el sidebar de la interfaz la opción de ver todos los lugares turísticos registrados.
# Se despliega una pantalla con la lista de lugares turísticos registrados y, por cada lugar turístico, se muestra el nombre, una galería de fotos asociadas al lugar turístico, el horario de apertura, el horario de cierre, el precio de entrada (ya sea gratuito o no) y su descripción. Adicionalmente por cada lugar turístico se muestran los botones: ver el detalle, modificar y activar/desactivar lugar turístico. En la parte superior de la pantalla debe estar disponible un botón para agregar un nuevo lugar turístico. En caso de que la lista de lugares turísticos supere las dimensiones de la interfaz se debe incluir paginación en la parte inferior de la interfaz para que el usuario pueda recorrer toda la lista.
# El usuario selecciona el botón de ver el detalle de un lugar turístico presente en la lista desplegada.
# Se despliega una pantalla con la información detallada del lugar turístico compuesta por: nombre del lugar turístico, las fotos del lugar turístico, categorías, sub-categorías, la lista de actividades del lugar turístico si aplica, el horario de apertura y cierre del lugar turístico, el costo, la descripción, la dirección, el número de teléfono, el correo electrónico asociado al lugar turístico y su ubicación en un mapa.

|-
!colspan="2"|Extensiones
|-
|colspan="2"|
3.1 Si el usuario selecciona el botón modificar: CU_07_03
<br>
3.2 Si el usuario selecciona el botón activar/desactivar: Si el lugar turístico estaba activo, la pantalla se refresca mostrando un mensaje en el nombre del lugar turístico indicando que está desactivado, adicionalmente en el botón ‘’activar/desactivar’’ se mostrará una imagen acorde al estado actual del lugar turístico. Si el lugar turístico estaba desactivado, la pantalla se refresca removiendo el mensaje en el nombre del lugar turístico y mostrando una imagen acorde al estado actual del lugar turístico en el botón ‘’activar/desactivar’’.
<br>
3.3 Si el usuario selecciona el botón de agregar un nuevo lugar turístico: Caso de Uso Agregar lugar turístico.
<br>
4.1 Si el usuario selecciona la lista de actividades: Se despliega una pantalla donde se muestra la lista de las actividades, cada una con su información detallada, compuesta por: una foto, el nombre de la actividad y su descripción.
|-
!colspan="2"|Planificación
|-
|colspan="2"|
#Prioridad: Alta
#Fecha: 12/11/2017
|}