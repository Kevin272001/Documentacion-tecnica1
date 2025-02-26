# Requerimientos - Administrar propiedades

## 1. Introducción

El Módulo de Propiedades permite gestionar las propiedades asignadas a una entidad, las cuales pueden representar atributos de una tabla o colección previamente creada. Estas propiedades son utilizadas posteriormente en la administración de procesos, facilitando una gestión más flexible y dinámica.

### 1.1 Objetivo

Desarrollar un módulo que me permita listar, crear, editar, actualizar y buscar todas las propiedades creados para mantener un control de los registros.

### 1.2 Alcance

Gestionar propiedades mediante una interfaz de usuario intuitiva y funcional, Así como también la creación de endpoints para la administración y manipulación eficiente de entidades.

## 2. Requerimientos funcionales

### Listar propiedades

Listar las propiedades en una tabla , ordenadas en forma descendente por fecha de modificación, con los siguientes columnas:

- **Code**: Campo alfanumérico obligatorio, con un máximo de 10 caracteres, que debe ser generado de forma autoincrementable por el sistema. Ej P001
- **Entidad**: Campo de tipo texto donde se visualiza el nombre de la entidad con la cual esta relacionada la propiedad.
- **Nombre**: Campo de tipo texto, donde se visualiza el nombre de la propiedad.
- **Tipo**: Campo de texto, para el tipo de dato que usará la propiedad.
- **Estado**: Los estados son:

  - **Activo**: Cuando la propiedad se haya creado de manera correcta o se haya editado una entidad en estado activo.
  - **Inactivo**: Cuando el usuario haya presionado el botón inactivar desde la columna de acciones.

- **Acciones**: En la columna acciones el usuario puede ejecutar las siguientes acciones.
  - **Editar**: Permite navegar a la pantalla editar entidad
  - **Inactivar**: Cambia de estado del registro a inactivo, pasando a ser un registro únicamente de lectura, mostrando previamente un mensaje de confirmación.

1. Debe permitir la búsqueda de la información presentada en la tabla, mediante el campo nombre. La búsqueda se deberá realizar al presionar la tecla "Enter" después de ingresar un mínimo de 3 caracteres. El campo buscar deberá tener la respectiva validación donde se permita letras, números y espacios.

1. Debe tener una paginación de 10,20,50,100
1. Debe poseer un botón "Crear propiedades" donde le permita navegar a un formalario Figma

### Crear propiedades

El formulario de poseer los siguientes campos:

- **Entidad:** Campo obligatorio de tipo select de selección única, utilizado para elegir la entidad para la cual se crearán las propiedades. Este campo se carga dinámicamente a través del endpoint listar entidad y solo serán visibles los registros en estado activo.
- **Nombre:** Campo obligatorio de tipo texto para ingresar caracteres alfanuméricos con una longitud máxima de 200 caracteres, donde se pueda ingresar el nombre de la propiedad.

- **Tipo:** Campo obligatorio para la lista desplegable del tipo de dato de selección única ,el cual se carga mediante el endpoint de catálogo Ej: string, object, int, char, etc

1. Debe haber validación de los campos requeridos, si los datos no han sido ingresados se debe presentar un mensaje de error. "Campo requerido".
1. No deben existir registros duplicados en la misma entidad, con el mismo nombre.
1. El usuario debe tener un botón "Guardar" para almacenar los datos del formulario.
1. Cuando un registro se guarda exitosamente, el sistema debe mostrar un mensaje de confirmación que indique "Registro guardado con éxito".
1. Al crear una entidad, el sistema debe establecer automáticamente el estado en "Activo".
1. Si ocurre un error durante el proceso de guardado, el sistema debe mostrar un mensaje de error específico que describa la causa del problema. Además, debe permitir al usuario corregir el error y reintentar el guardado.
1. Cuando el registro se haya guardado de manera exitosa debe redirigir a la pantalla Listar propiedades.
1. Debe poseer un botón "Regresar" el cual debe redirigir a la pantalla Listar propiedades.
1. El nuevo registro debe visualizar en la lista de propiedades inmediatamente después de guardar.
1. Al crear o modificar un registro, solo se podrán crear con estados que pertenezcan al listado de "estados generales" predefinido y el sistema debe mostrar un mensaje en caso de error e impedir la creación del registro.

### Editar propiedades

1. Todos los campos son editables:

   - **Entidad**: Campo obligatorio de tipo select de selección única, utilizado para elegir la entidad para la cual se crearán las propiedades. Este campo se carga dinámicamente a través del endpoint listar entidad y solo serán visibles los registros en estado activo.
   - **Nombre**: Campo obligatorio de tipo texto para ingresar caracteres alfanuméricos con una longitud máxima de 200 caracteres, donde se pueda - ingresar el nombre de la propiedad.
   - **Tipo**: Campo obligatorio para la lista desplegable del tipo de dato de selección única ,el cual se carga mediante el endpoint de catálogo Ej: string, object, int, char, etc

1. Debe haber validación de los campos requeridos, si los datos no han sido ingresados se debe presentar un mensaje de error. "Campo requerido".
1. No deben existar registros duplicados en la misma entidad, con el mismo nombre.
1. El usuario debe tener un botón "Actualizar" para almacenar los datos del formulario.
1. Cuando un registro se guarda exitosamente, el sistema debe mostrar un mensaje de confirmación que indique "Registro guardado con éxito".
1. Al editar una entidad, el sistema debe establecer automáticamente el estado en "Activo".
1. Si ocurre un error durante el proceso de guardado, el sistema debe mostrar un mensaje de error específico que describa la causa del problema. 1. Además, debe permitir al usuario corregir el error y reintentar el guardado.
1. Cuando el registro se haya guardado de manera exitosa debe redirigir a la pantalla Listar propiedades.
1. Debe poseer un botón "Regresar" el cual debe redirigir a la pantalla Listar propiedades.
1. El nuevo registro debe visualizar en la lista de propiedades inmediatamente después de guardar.

### Comportamiento del sistema

1. La búsqueda del servidor y la paginación deben realizarse de manera rápida, con un tiempo de respuesta de 1 a 2 segundos.
1. Para cargas extensas se usará lazy loading, maximo 100.
1. El sistema debe validar que no se ingresen caracteres especiales en el campo de entrada, para prevenir ataques de scripting. Solo se permitirán letras, números y espacios.
1. Se debe mostrar un indicador de carga visible al usuario después de hacer clic en "Guardar" o "Editar" y debe permanecer hasta que se muestre el mensaje de confirmación correspondiente.
1. Cuando el usuario seleccione otra entidad y existan propiedades registradas en la tabla, se debe mostrar un mensaje de confirmación sobre la acción que está a punto de realizar.

## 3. Riesgos
