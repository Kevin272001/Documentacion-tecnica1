# Administrar propiedades

## 1. Diagrama de clase

### Descripción

El diagrama de clases tiene como elemento central la clase **Property**

#### Relaciones

1. Esta clase mediante `entityId`, establece una relación con la clase **Entity**
2. También `statusId`, que vincula la propiedad con la clase **Status**.
3. Así como también esta vinculada con la clase **Catalog** mediante `typeId`, que hace referencia al catalogo recursivo donde se define el tipo de dato,

Estas relaciones permiten gestionar de manera estructurada la entidad a la que pertenece la propiedad y su estado dentro del sistema.

### Clase Property

| Atributo   | Descripción                                                                                    |
| ---------- | ---------------------------------------------------------------------------------------------- |
| `id`       | Identificador único de la propiedad.                                                           |
| `code`     | Código que identifica la propiedad de manera única en el sistema.                              |
| `name`     | Nombre descriptivo de la propiedad.                                                            |
| `typeId`   |  Identificador que hace referencia al [catálogo](/catalog/inception/diagrams.md) recursivo que define el **tipo de dato** de la propiedad.                                                                                               |
| `entityId` | Identificador de la [entidad](/entity/inception/diagrams.md) a la cual pertenece la propiedad. |
| `statusId` | Identificador del [estado](/state/inception/diagrams.md) actual de la entidad.                 |

![property](/mxp-integration/configurator/assets/diagramas/uml/property.png)

## 2. Diagrama de caso de uso

### Descripción del Diagrama de Caso de Uso: Administrar Propiedad

El **diagrama de caso de uso** muestra las interacciones entre el actor principal (**Usuario**) y el sistema **Administrar Propiedad**. Dentro del sistema, se identifican cuatro casos de uso principales que permiten al usuario realizar diferentes acciones sobre las Propiedades.

1. **Actor Principal**:

   - **Usuario**: El actor que interactúa con el sistema para realizar las acciones disponibles.

2. **Sistema**:

   - **Administrar Propiedades**: Es el sistema que permite gestionar las propiedades mediante cuatro casos de uso.

3. **Casos de Uso**:
   - **Crear Propiedad**: El usuario puede crear una nueva propiedad proporcionando los datos requeridos.
   - **Buscar Propiedad**: El usuario puede buscar una propiedad existente mediante un criterio de búsqueda.
   - **Editar Propiedad**: El usuario puede modificar los valores de una propiedad existente.
   - **Presionar Acción Activar/Inactivar**: El usuario puede activar o Inactivar el estado de una propiedad seleccionada.

El diagrama representa gráficamente cómo el usuario interactúa con cada uno de estos casos de uso y módulos dentro del sistema de administración de propiedades.

![caso de uso](/mxp-integration/configurator/assets/diagramas/uml/property_casoUso.png)

## 3. Diagrama de secuencia

### Diagrama de Secuencia: Flujo General de Administración de Propiedades

Este diagrama de secuencia muestra el flujo general de cómo un **Usuario** interactúa con el sistema para gestionar propiedades. El sistema permite realizar acciones como **Crear Propiedades**, **Buscar Propiedades**, **Editar Propiedades**, y **Activar/Inactivar Propiedades**. A continuación se detallan los pasos involucrados:

1. El **Usuario** ingresa a la pantalla deseada a través del **Sistema**.
2. El sistema muestra la pantalla correspondiente con las **Opciones** disponibles.
3. El usuario selecciona una opción, lo cual puede incluir:
   - **Crear Propiedades**: Redirige a una pantalla donde se puede crear una nueva propiedad.
   - **Buscar Propiedades**: Permite filtrar y buscar propiedad existentes.
   - **Editar Propiedades**: Redirige a una pantalla donde se pueden modificar los valores de la propiedad seleccionada.
   - **Activar/Inactivar Propiedades**: Permite cambiar el estado de una propiedad de activa a inactiva o viceversa.
4. Una vez que se selecciona una acción, el sistema redirige al usuario a la acción correspondiente.
5. Finalmente, se muestra un resultado de la acción seleccionada al usuario.

Este diagrama describe de forma clara el flujo de interacción entre el **Usuario**, el **Sistema**, la **Pantalla Correspondiente**, y las **Acciones** que se pueden ejecutar.

![propiedad secuencia](/mxp-integration/configurator/assets/diagramas/uml/entity_secuencia_administrar.png)

### Módulos

![propiedad crear](/mxp-integration/configurator/assets/diagramas/uml/entity_secuencia_crear.png)

![propiedad buscar](/mxp-integration/configurator/assets/diagramas/uml/entity_secuencia_buscar.png)

![propiedad activar](/mxp-integration/configurator/assets/diagramas/uml/entity_secuencia_activar.png)

![propiedad inactivar](/mxp-integration/configurator/assets/diagramas/uml/entity_secuencia_inactivar.png)

![propiedad editar](/mxp-integration/configurator/assets/diagramas/uml/entity_secuencia_editar.png)
