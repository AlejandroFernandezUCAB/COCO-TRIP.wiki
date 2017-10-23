# Requisitos Específicos

## Interfaces Externas 

El sistema COCO-TRIP hara uso de diversas interfaces de terceros para el cumplimiento de los requerimientos que involucran a este sistema. Dichas interfaces son:

* **Api de Google:** Esta api se usara tanto para pertmitir al usuario el ingreso a la aplicacion a traves del servicio de login, como para mostrar diversos sitios del mundo a traves del servicio de google maps.

* **Api de Facebook:** Esta api de usara para permitir a los usuario la posibilidad del ingreso a la aplicacion a traves del login con facebook.

* **PostgreSQL:** Esta sera la base de datos usada por el sistema.

## Requisitos del Desarrollo

A continuación se muestran los requerimientos para el desarrollo del sistema COCO-TRIP. Posterior a un análisis de las principales características asociadas al sistema, se estableció lo siguiente: 

* **Requerimiento:** Cantidad máxima de terminales a ser atendidos por el sistema. 

  **Valores:** El número máximo de conexiones simultáneas soportadas por el sistema en tiempo de ejecución dependerá directamente de la capacidad del servidor del sistema.

* **Requerimiento:** Cantidad máxima de información a ser alojada en la base de datos del sistema. 

  **Valores:** La cantidad máxima de información a ser almacenada en la base de datos dependerá directamente de la capacidad de almacenamiento disponible.

* **Requerimiento:** Tipo de información a ser manejada por el sistema. 

  **Valores:** La información contenida en el sistema contendrá, caracteres numéricos, alfanuméricos y archivos multimedia.

## Atributos del Sistema

### Fiabilidad
     
El sistema cuenta con funciones de almacenamiento a través de una base de datos el cual también ofrece seguridad y confidencialidad para resguardar información pública como los eventos y localidades turísticas y datos más confidenciales como los usuarios y contraseñas.

### Disponibilidad

El sistema cuenta con una disponibilidad completa, es decir, se encuentra disponible a tiempo completo. Significa que la base de datos y demás componentes siempre estarán activos para respaldar la información que se genere en cualquier momento y para la utilización del cliente.

### Seguridad

El sistema posee un perfil de usuario que puede ingresar mediante un login con su correo electrónico y una contraseña en el cual no se puede ingresar con datos vacíos ni con contraseñas invalidas, para ello el sistema cuenta con  métodos de validación de contraseñas. 

Una vez se encuentre dentro del sistema, el usuario puede modificar solo su propia información, no se le permite modificar datos de otros usuarios, además no podrá crear eventos en donde el sistema no lo permita por restricciones del lugar donde se está creando el evento, para ello el sistema verificará los requisitos que solicita esta área y comparará si el evento cumple con estos.

### Mantenimiento

El sistema se encuentra respaldado mediante la documentación de pruebas unitarias y un documento ERS bajo el estándar IEEE-830, además contará con mantenimientos preventivos cada determinado tiempo para evaluar el flujo de información en el sistema y evitar que ocurran irregularidades dentro del mismo.

### Portabilidad

El sistema se divide en 2 partes, una FrontOffice donde se manejan las interfaces que interactúan con el cliente y otra BackOffice que está constituida por los servidores web y herramientas de administración. Además el sistema es agnóstico en plataforma, un 40% de componentes son cliente servidor y además se utiliza un framework móvil (Ionic) para el FrontOffice.

## Requisitos del banco lógico de datos

## Restricciones de diseño

El análisis y diseño de la aplicación se basa en el paradigma de programación orientada a objetos.

El lenguaje de desarrollo, teniendo en cuenta el paradigma de programación orientado a objetos, será C#, ya que en comparación con otros lenguajes tiene una gran potencia, pero también su flexibilidad. Soporta la mayoría de paradigmas, destacando el paradigma funcional que combinado con el paradigma orientado a objetos hacen del lenguaje uno de los más potentes.