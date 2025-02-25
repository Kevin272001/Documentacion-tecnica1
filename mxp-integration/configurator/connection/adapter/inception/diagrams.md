# Administrar adaptadores

## 1. Diagrama de clase

La clase principal para administrares es:

### Adapter

La misma que contiene los siguientes atributos:

| Atributo | Descripción                                                                   |
| -------- | ----------------------------------------------------------------------------- |
| id       | Identificador único.                                                          |
| code     | Código interna generado por la aplicación.                                    |
| name     | Nombre descriptivo del adaptador                                              |
| versión  | Numeración de la versión a utilizar                                           |
| typeId   | Código interno del tipo de adaptador, obtenido desde catálogo                 |
| statusId | Estado actual del registro, referenciado mediante un identificador de estado. |

![adaptador](/mxp-integration/configurator/assets/diagramas/uml/adaptador.png)
