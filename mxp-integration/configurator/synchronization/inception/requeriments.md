# Administrar sincronizaciones

## 1. Introducción

El módulo Administrar Sincronizaciones permite gestionar de manera eficiente los procesos de sincronización de información dentro del sistema. Los usuarios podrán listar, crear, editar, eliminar y ejecutar sincronizaciones de forma controlada y programada. Además, se ofrece una interfaz clara para visualizar los estados de las sincronizaciones y sus resultados, brindando control total sobre la ejecución y seguimiento de estos procesos.

### 1.1 Objetivo

Proporcionar una funcionalidad centralizada para gestionar los procesos de sincronización, permitiendo a los usuarios crear y programar sincronizaciones de manera flexible, ejecutar manualmente o de forma programada dichos procesos, y ofrecer mecanismos para controlar su ejecución y visualizar los resultados

### 1.2 Alcance

Administrar las sincronizaciones mediante una interfaz de usuario intuitiva y funcional, Así como también la creación de endpoints para la administración y manipulación eficiente de la información relacionada con las sincronizaciones.

El módulo abarca las siguientes funcionalidades principales:

- **Listado de Sincronizaciones:** Mostrar en una tabla las sincronizaciones realizadas y programadas, con opciones para visualizar detalles y estados.
- **Creación de Sincronizaciones:** Permitir la configuración y programación de nuevas sincronizaciones.
- **Gestión de Estados**: Mostrar los estados de sincronización como Exitoso, En ejecución, Error, Cancelado o Programado, reflejando su progreso.
- **Paginación y Búsqueda:** Herramientas para facilitar la navegación y filtrado de las sincronizaciones en función de distintos criterios.

## 2. Requerimientos funcionales

### Listar Sincronizaciones

1. Listar las sincronizaciones ordenadas por fecha de modificación en forma descendente.

1. Debe presentar una tabla con las siguientes columnas:

   - **Nombre:** Campo de texto donde se visualiza el nombre de la sincronización
   - **Hora de sincronización:** Deberá mostrar hora de la sincronización configurada o la hora de ejecución. Se debe visualizar la fecha seguido de la hora Ej:12/09/2024 01:00:00
   - **Estados:** Campo de texto, donde se visualiza la situación de la información sincronizada, los cuales deben ser generados por el sistema. Los estados de la sincronización son:

     - **Exitoso**: Estado generado por el sistema, cuando la información se sincroniza sin problema

     - **En ejecución:** Estado enviado por el usuario cuando presiona la acción Ejecutar.

     - **Error:** Estado generado por el sistema, Cuando la información no fue sincronizada de manera correcta

     - **Cancelado:** Estado enviado por el usuario, el cual se visualiza, cuando el usuario presiona la opción Cancelar.

     - **Programado:** Estado enviado por el usuario, cuando decide no ejecutar de manera inmediata al momento de crear y lo programa para fechas futuras.
       Hora de sincronización: El sistema genera la hora de ejecución cuando el estado de la sincronización no es Programado. Así como también se podrá visualizar la hora que el usuario colocó al momento de programar la sincronización.

   - **Observaciones**: Campo de texto generado por el sistema que detallan el resultado de la sincronización
   - **Acciones**: La columna acciones debe tener las siguientes opciones:

     - **Editar**: Permite al usuario editar los datos de sincronización únicamente cuando la sincronización se encuentre en estado programado.
     - **Eliminar**: Elimina el registro de sincronización, mostrando previamente un mensaje de confirmación.
     - **Ejecutar**: La opción de ejecutar permite al usuario volver a realizar la sincronización. La opción debe estar deshabilitada cuando el estado de la sincronización sea Cancelado y En ejecución.
     - **Cancelar**: Suspende la sincronización cambiando el estado del registro a Cancelado, pero se mantiene el registro, para que el usuario pueda volver a activar. Se debe mostrar un mensaje de confirmación previo a la cancelación.

1. Debe permitir la búsqueda de la información presentada en la tabla, mediante el campo nombre. La búsqueda a realizar deberá ser mediante un enter.

1. Debe tener una paginación de 10, 20,50,100
1. Debe poseer un botón "Nueva sincronización" donde le permita navegar al formulario de creación.

### Crear Sincronizaciones

El formulario de debe poseer los siguientes campos:

1. **Nombre de sincronización:** Campo de texto alfanumérico obligatorio con un máximo de 100 caracteres para ingresar el nombre de la sincronización.
1. **Integraciones:** Campo de tipo multiselect obligatorio donde el usuario puede seleccionar una o varias integraciones previamente creadas, las cuales deben cargar mediante el listado de integraciones.
1. **Franquicia:** Campo de texto opcional de tipo select, para seleccionar el nombre de la franquicia.
1. **Usuario:** Campo de texto opcional donde se ingresa el código del usuario ejecutado
1. **Observaciones:** Campo de texto generado por el sistema, donde muestra el detalla de la sincronización realizada.
1. **Hora de sincronización:** Es enviado por el usuario, cuando es programado.
1. **Estado:** Los estados son siguientes
   - **Exitoso**: Estado generado por el sistema, cuando la información se sincroniza sin problema
   - **En ejecución:** Estado enviado por el usuario cuando presiona la acción Ejecutar.​
   - **Error**: Estado generado por el sistema, Cuando la información no fue sincronizada de manera correcta
   - **Cancelado**: Estado enviado por el usuario, el cual se visualiza, cuando el usuario presiona la opción Cancelar.
   - **Programado**: Estado enviado por el usuario, cuando decide no ejecutar de manera inmediata al momento de crear y lo programa para fechas futuras.
1. **Programar sincronización:** Campo de tipo toggle switch, que indica si la sincronización es programada si o no
   - No: La sincronización se ejecuta de manera inmediata y la hora de ejecución es genera por el sistema.
   - Si: La sincronización es de manera programada y el usuario puede navegar al formulario de configuración.

### Editar Sincronizaciones

El formulario de editar es visible únicamente cuando el estado de la sincronización es _Programada_ con los siguientes campos precargados .

1. **Nombre de sincronización:** Campo de texto alfanumérico obligatorio con un máximo de 100 caracteres para ingresar el nombre de la sincronización.
2. **Integraciones**: Campo de tipo multiselect obligatorio donde el usuario puede seleccionar una o varias integraciones previamente creadas, las cuales deben cargar mediante el listado de integraciones.
3. **Programar sincronización:** Campo de tipo toggle switch, en Si lo cual indica que la sincronización es programada. Adicional, se debe visualizar el formulario de programar sincronización. [Programar sincronización](#)

### Comportamiento del sistema

- La información deberá ser sincronizada en su totalidad, caso contrario deberá presentar el estado de Error seguido del texto "Error al sincronizar la información" en la columna de observaciones.
- La acción Ejecutar puede ser presionada máximo 4 veces, una vez superada el límite la acción deberá quedar bloqueada.
  Se debe realizar intentos hasta 3 del envió a sincronización de forma automática.
  Cuando el estado de la sincronización no es programado, el sistema debe agregar la fecha y hora de la sincronización

## 3. Riesgos


