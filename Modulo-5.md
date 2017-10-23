{| 
!Caso de Uso
|CU_05_01: Agregar evento, actividad o lugar al itinerario por fecha y/o prioridad.
|-
!colspan="2"|Precondiciones
|-
|colspan="2"|
# Login
# Ingresar al módulo de Itinerario
|-
!Condición Final del Éxito
|Evento, actividad o lugar agregado al itinerario.
|-
!Condición Final de Fallo
|Evento, actividad o lugar no agregado al itinerario.
|-
!Actor Primario
|*Usuario.
|-
!Disparador
|El usuario presiona “Agregar Ítem” representado por un símbolo +
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
# El usuario presiona “Agregar Ítem” representado por un símbolo +
# El sistema despliega un buscador para introducir el nombre del evento, actividad o lugar para agregar
# El usuario selecciona el ítem deseado y presiona el botón para agregarlo (representado por un símbolo +)
# El sistema despliega una modal y el usuario configura la prioridad del ítem
# El usuario presiona el botón para aceptar, representado por un símbolo de checkmark.
# Evento, actividad o lugar agregado al itinerario.	
# Fin del caso de uso

|-
!colspan="2"|Extensiones
|-
|colspan="2"|
2-B. El usuario selecciona un evento.
<br>
      2-B1. CU_05_08.
<br>
2-C. El usuario selecciona un lugar.
<br>
      2-C1. CU_05_09
|-
!colspan="2"|Planificación
|-
|colspan="2"|
#Prioridad: Alta
#Fecha: 
|}
