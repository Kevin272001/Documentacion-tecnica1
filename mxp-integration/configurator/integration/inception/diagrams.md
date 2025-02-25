# Administrar Integraciones

## 1. Diagrama de clase

La clase principal que representa al módulo es **Integrations**

#### Relaciones

1. Mediante `statusId`, establece una relación con la clase **Status**. Esta relación permite determinar el estado actual de la integración.
2. Se relaciona con la clase **process** mediante el atributo `process`, permitiendo asociar dos o varios procesos a una integración. Esta relación es clave para vincular los diferentes procesos operativos que forman parte de una integración, como la extracción, transformación o carga de datos.

### Clase Integration

| Atributo       | Descripción                                                                                                        |
| -------------- | ------------------------------------------------------------------------------------------------------------------ |
| `code`         | Código interno auto incrementable.                                                                                 |
| `integrador`   | Campo tipo objeto donde se registra el nombre y url del integrador.                                                |
| `name`         | Nombre de la integración.                                                                                          |
| `chunkLoad`    | Campo numérico que indica el número de fragmentos en los que se dividirá la integración de datos.                  |
| `country`      | Campo tipo objeto donde se registra el nombre y la abreviatura de país                                             |
| `franchise`    | Campo tipo objeto donde se registra el nombre y el código de franquicia                                            |
| `withResponse` | Campo booleano que indica si retorna una respuesta luego de la ejecución                                           |
| `observations` | Texto que detalla la integración                                                                                   |
| `process`      | Campo para almacenar la/los uuid de los [procesos](/process/inception/diagrams.md) a integrar en la sincronización |
| `statusId`     | UUID del [estado](/state/inception/diagrams.md) de la sincronización.                                              |

![int](/mxp-integration/configurator/assets/diagramas/uml/integrations.png)
