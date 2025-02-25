# Administrar sincronizaciones

## 1. Diagrama de clase

El diagrama de clases tiene como elemento central la clase **Synchronization**, que representa la entidad principal encargada de gestionar y controlar los procesos de sincronización en el sistema.

#### Relaciones

1. Esta clase mediante `statusId`, establece una relación con la clase **synchronizationState**. Esta relación permite determinar el estado actual de la sincronización (por ejemplo, exitoso, en ejecución, error, cancelado), facilitando el seguimiento y control del ciclo de vida de cada proceso de sincronización.
2. Se relaciona con **integraciones** mediante el atributo `integrations`. Esta relación permite asociar una o más integraciones que participan en cada proceso de sincronización

### Clase Synchronization

| Atributo        | Descripción                                                                      |
| --------------- | -------------------------------------------------------------------------------- |
| `name`          | Nombre de la sincronización.                                                     |
| `integrations`  | UUID de la/s [integraciones](/integrations/inception/diagrams.md) seleccionadas. |
| `horaToExecute` | Hora de ejecución de la sincronización.                                          |
| `statusId`      | UUID del [estado](/state/inception/diagrams.md) de la sincronización.            |
| `observations`  | Texto que informa el resultado de la sincronización.                             |
| `franchiseId`   | UUID de la franquicia a la cual corresponde la sincronización.                   |
| `userId`        | UUID del usuario que realiza la sincronización.                                  |



![sync](/mxp-integration/configurator/assets/diagramas/uml/sync_class.png)

## 2. Diagrama de secuencia

![Ad sincronización general](/mxp-integration/configurator/assets/diagramas/uml/Ad_Sincronizacion_general.png)

![Ad sincronización crear](/mxp-integration/configurator/assets/diagramas/uml/Ad_Sincronizacion_crear.png)

![Ad sincronización buscar](/mxp-integration/configurator/assets/diagramas/uml/Ad_Sincronizacion_buscar.png)

![Ad sincronización ejecutar](/mxp-integration/configurator/assets/diagramas/uml/Ad_Sincronizacion_ejecutar.png)

![Ad sincronización activar](/mxp-integration/configurator/assets/diagramas/uml/Ad_Sincronizacion_activar.png)

![Ad sincronización inactivar](/mxp-integration/configurator/assets/diagramas/uml/Ad_Sincronizacion_inactivar.png)

![Ad sincronización editar](/mxp-integration/configurator/assets/diagramas/uml/Ad_Sincronizacion_editar.png)

![Ad sincronización eliminar](/mxp-integration/configurator/assets/diagramas/uml/Ad_Sincronizacion_eliminar.png)

## 3. Diagrama de proceso

![flujo](/mxp-integration/configurator/assets/diagramas/bpm/sync.png)