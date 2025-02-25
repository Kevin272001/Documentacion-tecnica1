# Requerimientos - Administrar Integraciones

## 1. Introducción

El módulo de Administrar Integraciones gestiona de manera eficiente las integraciones dentro del sistema, proporcionando funcionalidades como listar, crear, editar, activar e inactivar registros. Este módulo permite al usuario agrupar procesos a una integración.

### 1.1 Objetivo

Optimizar la interacción del usuario con las integraciones mediante una interfaz que permita una gestión ordenada, garantizando la integridad de los datos y una experiencia eficiente.

### 1.2 Alcance

Administrar las integraciones mediante una interfaz de usuario intuitiva y funcional, Así como también la creación de endpoints para la administración y manipulación eficiente de la información relacionada con las integraciones.

El módulo de Administrar Integraciones cubre las siguientes funcionalidades:

- **Listar Integraciones:** Proporciona una tabla dinámica que permite visualizar todas las integraciones, ordenadas por fecha de actualización en forma descendente. Ofrece opciones de personalización de columnas y acciones como editar e inactivar registros.
- **Crear Integraciones:** Permite la creación de nuevas integraciones, donde los usuarios deben ingresar el nombre, tipo de proceso, y asociar los procesos necesarios. Se incluyen validaciones en tiempo real y mensajes de confirmación para asegurar la correcta creación del registro.
- **Editar Integraciones:** Los usuarios pueden modificar integraciones existentes a través de un formulario precargado, con la posibilidad de editar tanto el nombre como los procesos asociados, manteniendo las mismas validaciones y mensajes de confirmación.
- **Control de Estados:** Las integraciones pueden tener los estados de "Activo" o "Inactivo", lo que afecta su disponibilidad en futuras sincronizaciones.
- **Seguridad y Validación:** El sistema incluye validaciones de entrada, como evitar caracteres especiales para prevenir ataques de scripting, y ofrece paginación optimizada mediante lazy loading para grandes volúmenes de datos.

## 2. Requerimientos funcionales

### Listar integraciones

1. Listar las integraciones ordenadas por fecha de actualización en forma descendente.
1. ​Debe poseer la alternativa de elegir las columnas a visualizar para organizar la información de la tabla.
1. Debe presentar una tabla con las siguientes columnas:

   **Nombre**: Campo de texto donde se visualiza el nombre de la integración.

   **Integrador**: Campo de texto donde se visualiza la url del integrador.

   **Lotes de carga:** Campo numérico opcional, en donde se ingresa el número de fragmentos en los que se dividirá la integración de datos.

   **País**: Campo opcional de selección única que lista los países.

   **Franquicia**: Campo opcional de selección única donde se despliegue la lista de franquicias.

   **Response**: Campo obligatorio de tipo booleano que debe estar en true de manera predeterminada

   **Procesos**: Campo de texto donde se visualiza el o los nombres de los procesos. separados por comas.

   **Estado**: Los estados de la integración son:

   - Activo: Estado que se muestra una vez creado el registro.

   - Inactivo: Indica que el registro es solo de lectura y no se puede usar.

   **Acciones**: La columna de acciones debe tener las opciones:

   - Editar: Permite editar el registro cuando no se encuentra relacionado con una integración

   - Inactivar: El registro cambia a un estado inactivo cuando no está asociado a una sincronización, convirtiéndose en un registro de solo lectura y quedando excluido en futuras sincronizaciones.

1. Cuando el registro se encuentra asociado a una sincronización no se puede inactivar el registro se debe presentar un mensaje "No es posible inactivar el registro porque está siendo utilizado en otro módulo".
1. Debe permitir la búsqueda de la información presentada en la tabla, mediante el campo nombre de la 1. integración. La búsqueda se deberá realizar al presionar la tecla "Enter" después de ingresar un mínimo de3 caracteres. El campo buscar deberá tener la respectiva validación donde se permita letras, números y espacios.
1. Debe tener una paginación de 10, 20,50,100
1. Debe poseer un botón "Crear integración" donde le permita navegar al formulario de creación.

### Crear integración

Como usuario, debo ingresar los siguientes campos.

1. **Integrador**: Campo obligatorio el cual permita seleccionar de una lista desplegable de selección única..

2. **Nombre de la integración**: Campo de texto donde se visualiza el nombre de la integración.

3. **Lotes de carga:** Campo numérico opcional, en donde se ingresa el número de fragmentos en los que se dividirá la integración de datos.

4. **País**: Campo opcional de selección única que lista los países.

5. **Franquicia**: Campo opcional de selección única donde se despliegue la lista de franquicias.

6. **Response**: Campo obligatorio de tipo booleano que debe estar en true de manera predeterminada
7. **Tipo de proceso:** Campo obligatorio de tipo select, que lista los procesos: Extracción, Transformación, Carga, Publicación.
8. **Procesos:** Campo dependiente del tipo de proceso, obligatorio de tipo select que muestra solo los procesos correspondientes al tipo de proceso seleccionado ordenados de forma descendente. Debe incluir un buscador que permita filtrar por el nombre del proceso.
9. Debe incluir un botón "**Agregar proceso**" el cual permita agregar el proceso seleccionado a un tabla.
10. Si no se ha seleccionado un proceso, debe mostrar el mensaje de error "Seleccione un proceso".
11. Debe poseer una tabla donde se visualiza los procesos seleccionados y me permita ordenar y eliminar el proceso agregado en la lista.
12. Debe haber validación de los campos requeridos, si los datos no han sido ingresados se debe presentar un mensaje de error. "Campo requerido".
13. El usuario debe tener un botón "**Guardar**" para almacenar los datos del formulario.
14. Cuando un registro se guarda exitosamente, el sistema debe mostrar un mensaje de confirmación que indique "Registro guardado con éxito".
15. Si ocurre un error durante el proceso de guardado, el sistema debe mostrar un mensaje de error específico que describa la causa del problema. Además, debe permitir al usuario corregir el error y reintentar el guardado.
16. El nuevo registro debe aparecer en la lista de registros inmediatamente después de guardar.
17. El sistema filtra la lista de procesos en tiempo real para mostrar únicamente aquellos cuyo nombre contenga el texto ingresado en el campo de búsqueda, de acuerdo con el tipo de proceso seleccionado previamente.
18. Si no hay coincidencias, el sistema muestra un mensaje indicando que no se encontraron procesos.
19. El proceso que se encuentra agregado en la tabla, no debe ser visible en el combo desplegable de procesos
20. Al crear o modificar un registro, solo se podrán crear con estados que pertenezcan al listado de "estados generales" predefinido y el sistema debe mostrar un mensaje en caso de error e impedir la creación del registro.

### Editar integración

El formulario debe presentar los campos precargados con la información registrada previamente

1. **Integrador**: Campo obligatorio el cual permita seleccionar de una lista desplegable de selección única..

2. **Nombre de la integración**: Campo de texto donde se visualiza el nombre de la integración.

3. **Lotes de carga:** Campo numérico opcional, en donde se ingresa el número de fragmentos en los que se dividirá la integración de datos.

4. **País**: Campo opcional de selección única que lista los países.

5. **Franquicia**: Campo opcional de selección única donde se despliegue la lista de franquicias.

6. **Response**: Campo obligatorio de tipo booleano que debe estar en true de manera predeterminada
7. **Tipo de proceso:** Campo obligatorio de tipo select, que lista los procesos: Extracción, Transformación, Carga, Publicación.
8. **Procesos:** Campo dependiente del tipo de proceso, obligatorio de tipo select que muestra solo los procesos correspondientes al tipo de proceso seleccionado ordenados de forma descendente. Debe incluir un buscador que permita filtrar por el nombre del proceso.
2. **Tipo de proceso:** Campo obligatorio de tipo select, que lista los procesos: Extracción, Transformación, Carga, Publicación.
3. **Procesos:** Campo dependiente del tipo de proceso, obligatorio de tipo select que muestra solo los procesos correspondientes al tipo seleccionado.. Debe incluir un buscador que permita filtrar por el nombre del proceso.
4. Debe incluir un botón "**Agregar proceso**" el cual permita agregar el proceso seleccionado a un tabla.
5. Si no se ha seleccionado un proceso, debe mostrar el mensaje de error "Seleccione un proceso".
6. Poseer una tabla donde se visualiza los procesos seleccionados y me permita ordenar y eliminar el proceso agregado en la lista.
7. Debe haber validación de los campos requeridos, si los datos no han sido ingresados se debe presentar un mensaje de error. "Campo requerido".
8. El usuario debe tener un botón "**Actualizar**" para guardar los datos modificados.
9. Cuando un registro se guarda exitosamente, el sistema debe mostrar un mensaje de confirmación que indique "Actualización exitosa".
10. Si ocurre un error durante el proceso de actualización, el sistema debe mostrar un mensaje de error específico que describa la causa del problema. Además, debe permitir al usuario corregir el error y reintentar el guardado.
11. El registro modificado debe aparecer como primer registro en la lista de integraciones.
12. El proceso que se encuentra agregado en la tabla, no debe ser visible en el combo desplegable de procesos
13. Al modificar un registro, solo se podrán crear con estados que pertenezcan al listado de "estados generales" predefinido y el sistema debe mostrar un mensaje en caso de error e impedir la creación del registro.

### Comportamiento del sistema

- La búsqueda de productos y la paginación deben realizarse de manera rápida, con un tiempo de respuesta de 1 a 2 segundos.
- Para cargas extensas se usará lazy loading, máximo 100.
- El sistema debe validar que no se ingresen caracteres especiales en el campo de entrada, para prevenir ataques de scripting. Solo se permitirán letras, números y espacios.

## 3. Riesgos

El número de procesos a agregar en la integración queda a criterio del administrador, ya que no existe un límite definido. Esta flexibilidad puede representar un riesgo significativo, ya que una integración excesiva de procesos puede resultar en sobrecarga del sistema, afectando su rendimiento y la experiencia del usuario. Además, la gestión de un número elevado de procesos puede incrementar la complejidad, dificultando la identificación de errores y la necesidad de recursos adicionales para su mantenimiento.
