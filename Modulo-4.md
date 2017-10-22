**Caso de Uso	| CU_04_01:** Buscar eventos cercanos.
______________________________________________________________________________________________________
**Precondiciones**
______________________________________________________________________________________________________
1.	Sesión activa.
2.	GPS activo.
3.	Preferencias especificadas por el usuario.
______________________________________________________________________________________________________
**Condición Final de Éxito**	| El usuario logra visualizar los eventos de interés cercanos a su ubicación actual.
______________________________________________________________________________________________________
**Condición Final de Fallo**	| El usuario no visualiza el mapa.
______________________________________________________________________________________________________
**Actor Primario**              | •  Usuario Final.
______________________________________________________________________________________________________
**Disparador**	                | Activar el GPS, ingresar al menú del aplicativo y seleccionar la opción “Eventos”.
______________________________________________________________________________________________________

**Escenario Principal de Éxito**
______________________________________________________________________________________________________
El usuario visualiza eventos de su interés cercanos a su ubicación.
______________________________________________________________________________________________________
**Extensiones**
______________________________________________________________________________________________________
1.	El usuario no activó el GPS y se produce un mensaje solicitando lo active.
______________________________________________________________________________________________________




**Caso de Uso	CU_04_02:** Buscar sitios turísticos cercanos.

**Precondiciones**
1.	Sesión activa.
2.	GPS activo.
3.	Preferencias especificadas por el usuario.

**Condición Final de Éxito**	El usuario logra visualizar los sitios turísticos de interés cercanos a su ubicación 
                                actual.

**Condición Final de Fallo**	El usuario no visualiza el mapa.

**Actor Primario**	       •  Usuario Final.

**Disparador**	                Activar el GPS, ingresar al menú del aplicativo y seleccionar la opción “Sitios 
                                Turísticos”.

**Escenario Principal de Éxito**

El usuario visualiza sitios turísticos de su interés cercanos a su ubicación.

**Extensiones**

1.	El usuario no activó el GPS y se produce un mensaje solicitando lo active.






**Caso de Uso	CU_04_03:** Crear evento.

**Precondiciones**
1.	Conexión de red.
2.	Sesión activa.

**Condición Final de Éxito**	El usuario crea un evento.

**Condición Final de Fallo**	El usuario no logra crear el evento.

**Actor Primario**             •  Usuario Final.

**Disparador**	                Ingresar al aplicativo, ir al menú y seleccionar la opción “Crear Evento”.

**Escenario Principal de Éxito**

1.	El usuario introduce el nombre del evento, dirección, fecha, hora, tipo de evento, descripción del evento y 
        selección los invitados y selecciona la opción “Crear evento”.
2.	De ser necesario el usuario modifica la información del evento.
3.	De no realizarse el evento, el usuario podrá cancelarlo.

**Extensiones**

1.	El usuario no introdujo información valida del evento.
2.	El usuario dejo en blanco información sobre el evento.
3.	El sistema muestra al usuario un mensaje de error solicitando introducir correctamente la información del evento.



**Caso de Uso	CU_04_04:** Cancelar evento.

**Precondiciones**
1.	Conexión de red.
2.	Sesión activa.
3.	Evento creado.

**Condición Final de Éxito**	El usuario cancela un evento.

**Condición Final de Fallo**	El usuario no logra cancelar el evento.

**Actor Primario**             •  Usuario Final.

**Disparador**	                Ingresar al aplicativo, ir al menú, seleccionar la opción “Gestionar Eventos”, seleccionar 
                                el evento a cancelar de la lista de eventos y presionar el botón “Cancelar Evento”.

**Escenario Principal de Éxito**

El 1. El usuario visualiza la lista de eventos creados. 
El 2. El usuario selecciona el evento de la lista y presiona el botón “Cancelar Evento”.

**Extensiones**

1.	El usuario no seleccionó el evento que desea cancelar.

