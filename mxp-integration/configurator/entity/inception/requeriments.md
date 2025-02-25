# Requerimientos - Administrar entidades

## 1. Introducción
La Administración de Entidades permite gestionar de manera eficiente y ordenada las entidades asociadas a un repositorio. En el contexto de bases de datos, las entidades pueden representar colecciones o tablas, y en algunos casos, también pueden corresponder a nombres de procedimientos almacenados (SP) en bases de datos relacionales.

### 1.1 Objetivo

Desarrollar un módulo que me permita listar, crear, editar, actualizar y buscar todas las entidades creados para mantener un control eficiente y dinámico sobre los mismos.

### 1.2 Alcance

Gestionar entidades mediante una interfaz de usuario intuitiva y funcional, Así como también la creación de endpoints para la administración y manipulación eficiente de entidades.


## 2. Requerimientos funcionales

### Listar entidades

1. Listar las entidades en una tabla , ordenadas en forma descendente por fecha de modificación, con los siguientes columnas:

   **Code**: Campo alfanumérico obligatorio, con un máximo de 10 caracteres, que debe ser generado de forma autoincremental por el backend. Ej N001

   **Repositorio:** Campo de tipo texto, donde se visualiza el nombre del repositorio.

   **Nombre:** Campo de tipo texto, donde se visualiza el nombre de la entidad.

   **Tipo:** Campo de texto, para el tipo de dato que usará la entidad.

   **Estado:** Los estados son:

    - **Activo:** Cuando la entidad se haya creado de manera correcta o se haya editado una entidad en estado activo.

    - **Inactivo:** Cuando el usuario haya presionado el botón inactivar desde la columna de acciones.

   **Acciones:** En la columna acciones el usuario puede ejecutar las siguientes acciones.
   - **Editar:** Permite navegar a la pantalla editar entidad
   - **Inactivar:** Cambia de estado del registro a inactivo, pasando a ser un registro unicamente de lectura, mostrando previamente un mensaje de confirmación.

2. Debe permitir la búsqueda de la información presentada en la tabla, mediante el campo nombre. La búsqueda se deberá realizar al presionar la tecla "Enter" después de ingresar un mínimo de 3 caracteres. El campo buscar deberá tener la respectiva validación donde se permita letras, números y espacios.
3. Debe tener una paginación de 10,20,50,100
4. Debe poseer un botón "Crear entidad" donde le permita navegar a un formulario

### Crear entidad

1. El formulario de poseer los siguientes campos:
   - **Repositorio:** Campo obligatorio de tipo select de selección única, para seleccionar el nombre del repositorio. Deben ser visibles solo los registros en estado activo.
   - **Nombre:** Campo obligatorio de tipo texto para ingresar caracteres alfanuméricos con una longitud máxima de 200 caracteres, donde se pueda - ingresar el nombre de la entidad.
   - **Tipo:** Campo obligatorio para la lista desplegable del tipo de dato de selección única ,el cual se carga mediante el endpoint de catálogo Ej: string, object, int, char, etc
2. Debe haber validación de los campos requeridos, si los datos no han sido ingresados se debe presentar un mensaje de error. "Campo requerido".
3. Se debe validar que no existan registros duplicados con el mismo nombre, conectados al mismo repositorio.
4. El campo nombre debe admitir guiones medios y bajos.
5. El usuario debe tener un botón "Guardar" para almacenar los datos del formulario.
6. Cuando un registro se guarda exitosamente, el sistema debe mostrar un mensaje de confirmación que indique "Registro guardado con éxito".
7. Al crear una entidad, el sistema debe establecer automáticamente el estado en "Activo".
8. Si ocurre un error durante el proceso de guardado, el sistema debe mostrar un mensaje de error específico que describa la causa del problema. Además, debe permitir al usuario corregir el error y reintentar el guardado.
9. Cuando el registro se haya guardado de manera exitosa debe redirigir a la pantalla Listar entidades.
10. Debe poseer un botón "Regresar" el cual debe redirigir a la pantalla Listar entidades.
11. El nuevo registro debe visualizar en la lista de repositorios inmediatamente después de guardar.
12. Al crear o modificar un registro, solo se podrán crear con estados que pertenezcan al listado de "estados generales" predefinido y el sistema debe mostrar un mensaje en caso de error e impedir la creación del registro.

### Editar entidad

1. El formulario debe poseer los siguientes campos:

   - **Repositorio:** Campo obligatorio de tipo select de selección única, para seleccionar el nombre del repositorio.
   - **Nombre**: Campo obligatorio de tipo texto para ingresar caracteres alfanuméricos con una longitud máxima de 200 caracteres, donde se pueda ingresar el nombre de la propiedad.
   - **Tipo**: Campo obligatorio para la lista desplegable del tipo de dato de selección única ,el cual se carga mediante el endpoint de catálogo Ej: string, object, int, char, etc

1. Debe haber validación de los campos requeridos, si los datos no han sido ingresados se debe presentar un mensaje de error. "Campo requerido".
1. Se debe validar que no existan registros duplicados conectados al mismo repositorio.
1. El usuario debe tener un botón "Actualizar" para almacenar los datos del formulario.
1. Cuando un registro se guarda exitosamente, el sistema debe mostrar un mensaje de confirmación que indique "Registro guardado con éxito".
1. Al crear una entidad, el sistema debe establecer automáticamente el estado en "Activo".
1. Si ocurre un error durante el proceso de guardado, el sistema debe mostrar un mensaje de error específico que describa la causa del problema. Además, debe permitir al usuario corregir el error y reintentar el guardado.
1. Cuando el registro se haya guardado de manera exitosa debe redirigir a la pantalla Listar entidades.
1. Debe poseer un botón "Regresar" el cual debe redirigir a la pantalla Listar entidades.
1. El nuevo registro debe visualizar en la lista de repositorios inmediatamente después de guardar.

### Comportamiento del sistema

1. La búsqueda del servidor y la paginación deben realizarse de manera rápida, con un tiempo de respuesta de 1 a 2 segundos.
1. Para cargas extensas se usará lazy loading, maximo 100.
1. El sistema debe validar que no se ingresen caracteres especiales en el campo de entrada, para prevenir ataques de scripting. Solo se permitirán letras, números y espacios.
1. Se debe mostrar un indicador de carga visible al usuario después de hacer clic en "Guardar" o "Editar" y debe permanecer hasta que se muestre el mensaje de confirmación correspondiente.

## 3. Riesgos
