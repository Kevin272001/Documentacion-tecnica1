# Catálogo

## 1. Diagrama de clase

La clase encargada de gestionar los catálogos en el sistema es:

## Catalog

Esta clase posee los siguientes atributos:

| Atributo   | Descripción                                                                   |
| ---------- | ----------------------------------------------------------------------------- |
| id         | Identificador único generado automáticamente por la base de datos.            |
| code       | Código interno, generado a través de una función de la aplicación.             |
| name       | Nombre del catálogo                                                           |
| value      | Valor interno o técnica del catálogo.                                         |
| detail     | Descripción del propósito principal del catálogo                              |
| fatherCode | Código del catálogo padre, en caso de que aplique.                            |
| isFather   | Indicador booleano que determina si el catálogo es un padre o un hijo.        |
| statusId   | Estado actual del registro, referenciado mediante un identificador de estado. |

![catalog](/mxp-integration/configurator/assets/diagramas/uml/catalog.png)
