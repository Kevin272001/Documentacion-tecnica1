# Estados de sincronización

## 1. Diagrama de clases

La clase que interviene y se requiere para administrar los estados a lo largo del sistema es:

## synchronizationState

| Atributo   | Descripción                                                                      |
| ---------- | -------------------------------------------------------------------------------- |
| id         | Identificador único del estado.                                                  |
| text       | Descripción o nombre legible del estado.                                         |
| key        | Clave que sirve como referencia interna o técnica del estado.                    |
| color      | Color del texto de estado, que se utiliza en la interfaz de usuario.             |
| background | Color de fondo relacionado con el estado, utilizado en la representación visual. |

![state](/assets/diagramas/uml/synchronizationState.png)
