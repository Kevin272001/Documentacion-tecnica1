# Administrar conexiones

## 1. Diagrama de clase

El diagrama de clases tiene como elemento central la clase **connection**, que representa la entidad principal encargada de gestionar y controlar las conexiones.

#### Relaciones

1. Mediante `serverId`, establece una relación con la clase **server**. Esta relación permite determinar el servidro con el cual está asociado
2. También mediante el atributo `adapterId` está relacionada con la clase **adapter**. Esta relación permite asociar a un adaptador.
3. Además tiene relación mediante `repositoryId` con la clase **repository**. Esta relación permite vincular con el repositorio.

### Clase connection

| Atributo       | Descripción                                                                                                     |
| -------------- | --------------------------------------------------------------------------------------------------------------- |
| `id`           | UUID único del registro.                                                                                        |
| `code`         | Código interno generado por el sistema.                                                                         |
| `name`         | Nombre de la conexión.                                                                                          |
| `serverId`     | UUID del [servidor](/mxp-integration/configurator/connection/server/inception/diagrams.md) seleccionado.        |
| `adapterId`    | UUID del [adaptador](/mxp-integration/configurator/connection/adapter/inception/diagrams.md) seleccionado.      |
| `repositoryId` | UUID del [repositorio](/mxp-integration/configurator/connection/repository/inception/diagrams.md) seleccionado. |
| `statusId`     | UUID del [estado](/mxp-integration/configurator/state/inception/diagrams.md) de la conexión.                                           |
| `description`  | Texto para el detalle de la conexión.                                                                              |

![adaptador](/mxp-integration/configurator/assets/diagramas/uml/connection.png)
