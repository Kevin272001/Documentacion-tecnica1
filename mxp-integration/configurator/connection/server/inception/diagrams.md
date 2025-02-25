# Administrar servidor

## 1. Diagrama de clases

La clase principal para administrar el servidor es:

### Server

La misma que contiene los siguientes atributos:

| Atributo | Descripción                                                                   |
| -------- | ----------------------------------------------------------------------------- |
| id       | Identificador único.                                                          |
| code     | Código interna generado por la aplicación.                                    |
| name     | Nombre descriptivo de la aplicación.                                          |
| typeId   | Código interno del tipo de servidor                                           |
| url      | URL o IP donde se encuentra alojado el servidor                               |
| statusId | Estado actual del registro, referenciado mediante un identificador de estado. |

![servidor](/mxp-integration/configurator/assets/diagramas/uml/servidor.png)

## 2. Diagrama de proceso

Los diagramas de proceso permiten representar de manera visual las actividades, decisiones, roles y flujos involucrados en la gestión de servidores, tales como listar, buscar, crear, editar, activar e inactivar servidores.

![servidor](/mxp-integration/configurator/assets/diagramas/bpm/servidor.png)
