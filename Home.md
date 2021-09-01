# Introducción

El objetivo de este motor de aprobación es ser lo más genérico posible al proyecto que se este usando, por ello dispone de BADIs para poder cambiar estados de aprobación, aprobadores, etc. Además de un sistema de configuración sencillo para ir añadiendo o modificando workflow.

El motor esta desarrollando enteramente en ABAP Orientado a Objetos.

Las características que actualmente tiene el motor son:

* Configuración mediante tablas de los worflows y pasos que va a tener.
* Clase principal donde es muy sencillo iniciar un workflow, modificar sus datos y realizar aprobaciones.
* BADIs para poder cambiar aprobadores, estados o realizar procesos una vez se ha grabado el workflow.
* Dispone de un sistema de estado que es flexible, es decir, se puede indicar que el estado A puede ir al B o al C, a través de la BADIs se podrá determinar si tiene que ir al B o al C. En caso de un workflow normal que tiene los pasos A->B->C no es necesario implementar nada ya que todo esta automátizado.
* Se pueden crear workflow de tipo borrador.

# Configuración

Desde el menú de ámbito *ZWFE* es posible acceder a toda la configuración del motor:

![Menu ambito](https://github.com/irodrigob/ABAP_Workflow-Engine/blob/main/docs/menu_ambito.png)

## Backups

Actualmente los backups no están implementando del motor debido a que para el proyecto que se crea el funcionamiento no va por usuarios nominales, va por roles. 

## Owners

Los Owners es una figura que indica que permite indicar quien serán los responsables del paso. Dentro de la transacción *ZWFE_T005* podemos tener algo como lo siguiente:

![Owners](https://github.com/irodrigob/ABAP_Workflow-Engine/blob/main/docs/conf_owners.png)

En esta imagen se ven que hay distintos owners que luego se asignarán a los distintos pasos de los workflows configurados.

En la transacción *ZWFE_T006* es donde se indica los aprobadores del paso, puede haber tantos aprobadores como se quiera. El aprobador puede ser un usuario nominal, email o cualquier otra cosa que permita determinar quien tiene que aprobar. 

![Usuarios fijos del owner](https://github.com/irodrigob/ABAP_Workflow-Engine/blob/main/docs/conf_owners_fix_users.png)

Para el proyecto de donde proviene la imagen, el aprobador es un rol. Dicho rol esta asignados a usuarios. Entonces la aplicación que llama al motor lo que hace primero es buscar el rol que tiene el usuario, y con el rol busca cuales son los workflows activos con dicho rol.

## Status

En la transacción *ZWFE_T002* es donde se configuran todos los pasos que pueden ser usados por los workflow que se configuren:

![Status](https://github.com/irodrigob/ABAP_Workflow-Engine/blob/main/docs/conf_status.png)

Será en el flujo de pasos del workflow donde se indicará cual de ellos será el paso inicial, completado, etc.

## Workflow

Dentro de la transacción *ZWFE_WORKFLOW*, que por detrás tiene un cluster de vista, es donde se configura el workflow y como se va comportar:

![Workflow](https://github.com/irodrigob/ABAP_Workflow-Engine/blob/main/docs/conf_workflow.png)

