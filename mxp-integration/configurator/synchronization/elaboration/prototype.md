# Administrar sincronizaciones

## 1. Prototipo

### 1.1 Listar sincronización

El prototipo de la pantalla de Listar Sincronización muestra todas las sincronizaciones realizadas, junto con sus respectivos estados. Cada estado define qué acciones están permitidas para el usuario en función del progreso o resultado de la sincronización.

Lista de estados:

| Estado         | Descripción                                                             | Editar | Eliminar | Ejecutar |
| -------------- | ----------------------------------------------------------------------- | ------ | -------- | -------- | 
| `Exitoso`      | Cuando la sincronización termina correctamente.                         | NO     | SI       | SI       | 
| `Error`        | Cuando no culmina la sincronización por algún error                     | NO     | SI       | SI       | 
| `En ejecución` | Mientras se está ejecutando la sincronización.                          | NO     | NO       | NO       | 
| `Programado`   | Cuando la sincronización está configurada para ejecutarse en el futuro. | SI     | SI       | SI       | 

Este diseño permite al usuario visualizar el estado de cada sincronización y las acciones disponibles en función de dicho estado.
![list](/mxp-integration/configurator/assets/prototypes/sync/list-sync.png)

### 1.2 Crear y ejecutar sincronización

El prototipo de Crear Sincronización presenta un formulario que permite al usuario configurar y ejecutar una nueva sincronización. Si el indicador de programado está en "No", la sincronización se ejecutará de inmediato, una vez guardada.

![crear](/mxp-integration/configurator/assets/prototypes/sync/crear-ejecutar.png)

### 1.3 Editar sincronización

La pantalla de Editar Sincronización solo estará disponible cuando la sincronización se encuentre en estado Programado y aún no haya sido ejecutada. En este modo, el usuario podrá modificar los detalles de la sincronización antes de su ejecución.
![crear](/mxp-integration/configurator/assets/prototypes/sync/editar.png)

### 1.4 Programar sincronización

El prototipo de Programar Sincronización permite visualizar un formulario donde el indicador de Programado está activado (en "Sí"). El usuario podrá ingresar la fecha y hora en que desea que la sincronización se ejecute. Una vez guardada, la sincronización quedará en estado Programado.

El usuario tiene la opción de programar una o varias fechas de ejecución, según sus necesidades. Cada programación será registrada individualmente, lo que permite un control detallado y preciso sobre las diferentes instancias de sincronización.

![crear](/mxp-integration/configurator/assets/prototypes/sync/programada.png)
![crear](/mxp-integration/configurator/assets/prototypes/sync/programados.png)

### 1.5 Mensajes de confirmación

El sistema presenta mensajes de confirmación antes de realizar las diferentes acciones. Estos mensajes aseguran que el usuario confirme su intención antes de realizar la acción.

#### Eliminar

![crear](/mxp-integration/configurator/assets/prototypes/sync/eliminar.png)

#### Ejecutar

![crear](/mxp-integration/configurator/assets/prototypes/sync/activar.png)
