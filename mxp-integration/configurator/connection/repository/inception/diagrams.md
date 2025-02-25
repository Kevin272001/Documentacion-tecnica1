# Administrar repositorio

## 1. Diagrama de clases

La clase principal para administrar el repositorio es:

### Server

La misma que contiene los siguientes atributos:

| Atributo     | Descripción                                                                   |
| ------------ | ----------------------------------------------------------------------------- |
| id           | Identificador único.                                                          |
| code         | Código interna generado por la sistema.                                       |
| nameDataBase | Nombre de la base de datos.                                                   |
| port         | Puerto habilitado para la base de datos.                                      |
| user         | Nombre de usuario mediante el cual se conecta a la base de datos .            |
| password     | clave de autenticación de usuario.                                            |
| authTypeId   | Tipo de autenticación usada para la conexión.                                 |
| statusId     | Estado actual del registro, referenciado mediante un identificador de estado. |

![adaptador](/mxp-integration/configurator/assets/diagramas/uml/repositorio.png)
