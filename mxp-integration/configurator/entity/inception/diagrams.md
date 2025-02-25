# Administrar entidades

## 1. Diagrama de clase

### Descripción del Diagrama de Clase

El **diagrama de clase** muestra la estructura del sistema mediante dos clases principales: **Entity** y **Estate**. Estas clases representan las entidades clave del sistema y sus atributos.

### Clase Entity

| Atributo        | Descripción                                                     |
| --------------- | --------------------------------------------------------------- |
| `id`            | Identificador único de la entidad.                              |
| `code`          | Código que identifica la entidad de manera única en el sistema. |
| `name`          | Nombre descriptivo de la entidad.                               |
| `typeId`        | Identificador del tipo asociado a la entidad.                   |
| `repositorioId` | Identificador del repositorio al que pertenece la entidad.      |
| `statusId`      | Identificador del estado actual de la entidad.                  |

### Clase Estate

| Atributo     | Descripción                               |
| ------------ | ----------------------------------------- |
| `id`         | Identificador único del estado.           |
| `key`        | Clave que representa el estado.           |
| `text`       | Texto descriptivo del estado.             |
| `color`      | Color principal asociado al estado.       |
| `background` | Color de fondo relacionado con el estado. |

Estas clases están relacionadas a través de sus atributos `statusId` en **Entity** y `id` en **Estate**, lo que permite a las entidades tener un estado definido en el sistema.

![entidad](/mxp-integration/configurator/assets/diagramas/uml/entity.png)

## 2. Diagrama de caso de uso

### Descripción del Diagrama de Caso de Uso: Administrar Entidad

El **diagrama de caso de uso** muestra las interacciones entre el actor principal (**Usuario**) y el sistema **Administrar Entidad**. Dentro del sistema, se identifican cuatro casos de uso principales que permiten al usuario realizar diferentes acciones sobre las entidades.

1. **Actor Principal**:

   - **Usuario**: El actor que interactúa con el sistema para realizar las acciones disponibles.

2. **Sistema**:

   - **Administrar Entidad**: Es el sistema que permite gestionar las entidades mediante cuatro casos de uso.

3. **Casos de Uso**:
   - **Crear Entidad**: El usuario puede crear una nueva entidad proporcionando los datos requeridos.
   - **Buscar Entidad**: El usuario puede buscar una entidad existente mediante un criterio de búsqueda.
   - **Editar Entidad**: El usuario puede modificar los valores de una entidad existente.
   - **Presionar Acción Activar/Inactivar**: El usuario puede activar o Inactivar el estado de una entidad seleccionada.

El diagrama representa gráficamente cómo el usuario interactúa con cada uno de estos casos de uso y módulos dentro del sistema de administración de entidades.

![entidad caso de uso](/mxp-integration/configurator/assets/diagramas/uml/entity_casoUso.png)

## 3. Diagrama de secuencia

### Diagrama de Secuencia: Flujo General de Administración de Entidades

Este diagrama de secuencia muestra el flujo general de cómo un **Usuario** interactúa con el sistema para gestionar entidades. El sistema permite realizar acciones como **Crear Entidades**, **Buscar Entidades**, **Editar Entidades**, y **Activar/Inactivar Entidades**. A continuación se detallan los pasos involucrados:

1. El **Usuario** ingresa a la pantalla deseada a través del **Sistema**.
2. El sistema muestra la pantalla correspondiente con las **Opciones** disponibles.
3. El usuario selecciona una opción, lo cual puede incluir:
   - **Crear Entidad**: Redirige a una pantalla donde se puede crear una nueva entidad.
   - **Buscar Entidad**: Permite filtrar y buscar entidades existentes.
   - **Editar Entidad**: Redirige a una pantalla donde se pueden modificar los valores de la entidad seleccionada.
   - **Activar/Inactivar Entidad**: Permite cambiar el estado de una entidad de activa a inactiva o viceversa.
4. Una vez que se selecciona una acción, el sistema redirige al usuario a la acción correspondiente.
5. Finalmente, se muestra un resultado de la acción seleccionada al usuario.

Este diagrama describe de forma clara el flujo de interacción entre el **Usuario**, el **Sistema**, la **Pantalla Correspondiente**, y las **Acciones** que se pueden ejecutar.

![entidad secuencia](/mxp-integration/configurator/assets/diagramas/uml/entity_secuencia_administrar.png)

### Módulos

![entidad crear](/mxp-integration/configurator/assets/diagramas/uml/entity_secuencia_crear.png)

![entidad buscar](/mxp-integration/configurator/assets/diagramas/uml/entity_secuencia_buscar.png)

![entidad activar](/mxp-integration/configurator/assets/diagramas/uml/entity_secuencia_activar.png)

![entidad inactivar](/mxp-integration/configurator/assets/diagramas/uml/entity_secuencia_inactivar.png)

![entidad editar](/mxp-integration/configurator/assets/diagramas/uml/entity_secuencia_editar.png)
