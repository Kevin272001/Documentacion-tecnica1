# Requerimientos - Administrar servidor

## 1. Introducción

La Administración de Servidores es crucial para la gestión centralizada y eficiente de las rutas que conectan con bases de datos, APIs REST, o las direcciones físicas donde se encuentran las fuentes de datos. Este proceso asegura que todas las configuraciones necesarias estén correctamente establecidas antes de iniciar cualquier conexión de datos, garantizando así un flujo de trabajo continuo y seguro.

### 1.1 Objetivo

Desarrollar un módulo que me permita listar, crear, editar, actualizar y buscar todos los servidores creados para mantener un control eficiente y dinámico sobre los mismos.

### 1.2 Alcance

Gestionar los servidores mediante una interfaz de usuario intuitiva y funcional, Así como también la creación de endpoints para la administración y manipulación eficiente de la información relacionada con los servidores.

## 2. Requerimientos funcionales

### 2.1 Listar servidores

1. Listar los servidores en una tabla , ordenadas en forma descendente por fecha de modificación, con los siguientes columnas:

   - **Code**: Campo alfanumérico obligatorio, con un máximo de 10 caracteres, que debe ser generado de forma auto incremental por el servidor. Ej. S001
   - **Nombre**: Campo de tipo texto, donde se visualiza el nombre del servidor.
   - **Tipo**: Campo de texto, para el tipo de servidor.
   - **URL**: Campo de texto, dónde se visualiza la ruta o IP del servidor.
   - **Estado**: Los estados son:
     - **Activo**: Cuando el servidor se haya creado de manera correcta o se haya editado un servidor en estado activo.
     - **Inactivo**: Cuando el usuario haya presionado el botón inactivar desde la columna de acciones.
   - **Acciones**: En la columna acciones el usuario puede ejecutar las siguientes acciones.
     - **Editar**: Permite navegar a la pantalla editar servidor
     - **Inactivar**: Cambia de estado del registro a inactivo, pasando a ser un registro únicamente de lectura, mostrando previamente un mensaje de confirmación.
2. Debe permitir la búsqueda de la información presentada en la tabla, mediante el campo URL. La búsqueda se deberá realizar al presionar la tecla "Enter" después de ingresar un mínimo de 3 caracteres. El campo buscar deberá tener la respectiva validación donde se permita letras, números y espacios.
3. Debe tener una paginación de 20,50,100
4. Debe poseer un botón "Crear servidor" donde le permita navegar a un formulario
5.  No se permitirá inactivar un servidor vinculado a una conexión. La aplicación debe verificar y no permitir la inactivación mostrando un mensaje "No es posible inactivar el registro porque está siendo utilizado en otro módulo.

### 2.2 Crear un servidor

1. El formulario de poseer los siguientes campos:
   - **Nombre**: Campo obligatorio de tipo texto para ingresar caracteres alfanuméricos con una longitud máxima de 200 caracteres, donde se pueda ingresar el nombre del servidor.
   - **Tipo**: Campo opcional para la lista desplegable del tipo de servidor de selección única ,el cual se carga mediante el endpoint de catálogo Ej.: Windows, Linux
   - **URL**: Campo obligatorio de tipo texto para ingresar la URL o IP del servidor. Debe tener un máximo de 300 caracteres y no debe permitir espacios en blanco.
1. Debe haber validación de los campos requeridos, si los datos no han sido ingresados se debe presentar un mensaje de error. "Campo requerido". 
1. El usuario debe tener un botón "Guardar" para almacenar los datos del formulario.
1. Cuando un registro se guarda exitosamente, el sistema debe mostrar un mensaje de confirmación que indique 1. "Registro guardado con éxito".
1. Al crear un nuevo repositorio, el sistema debe establecer automáticamente el estado en "Activo".
1. Si ocurre un error durante el proceso de guardado, el sistema debe mostrar un mensaje de error específico que describa la causa del problema. Además, debe permitir al usuario corregir el error y reintentar el guardado.
1. Cuando el registro se haya guardado de manera exitosa debe redirigir a la pantalla Listar servidores.
1. Debe poseer un botón "Regresar" el cual debe redirigir a la pantalla Listar servidores.
1. El nuevo registro debe visualizar en la lista de repositorios inmediatamente después de guardar.
1.  El sistema debe validar que no existan registros previos con el mismo nombre y URL o IP antes de permitir la creación o actualización de un registro.
1. Al crear o modificar un registro, solo se podrán crear con estados que pertenezcan al listado de "estados generales" predefinido y el sistema debe mostrar un mensaje en caso de error e impedir la creación del registro.

### 2.3 Editar servidor

1. Al acceder al formulario de edición, los campos deben estar pre cargados con los datos del elemento a editar.

- **Nombre**: Campo obligatorio de tipo texto para ingresar caracteres alfanuméricos con una longitud máxima de 200 caracteres, donde se pueda ingresar el nombre del servidor.
- **Tipo**: Campo opcional para la lista desplegable del tipo de servidor de selección única ,el cual se carga mediante el endpoint de catálogo Ej.: Windows, Linux
- **URL**: Campo obligatorio de tipo texto para ingresar la URL o IP del servidor. Debe tener un máximo de 300 caracteres y no debe permitir espacios en blanco.

1. Debe haber validación de los campos requeridos, si los datos no han sido ingresados se debe presentar un mensaje de error. "Campo requerido".
1. El usuario debe tener un botón "Actualizar" para almacenar los datos del formulario.
1. Cuando un registro se guarda exitosamente, el sistema debe mostrar un mensaje de confirmación que indique "Registro guardado con éxito".
1. Si ocurre un error durante el proceso de actualizar, el sistema debe mostrar un mensaje de error específico que describa la causa del problema. Además, debe permitir al usuario corregir el error y reintentar el guardado.
1. Cuando el registro se haya guardado de manera exitosa debe redirigir a la pantalla Listar servidores.
1. Debe poseer un botón "Regresar" el cual debe redirigir a la pantalla Listar servidores.
1. El registro editado se debe visualizar en la lista de servidores inmediatamente después de guardar.
1. Al crear o modificar un registro, solo se podrán crear con estados que pertenezcan al listado de "estados generales" predefinido y el sistema debe mostrar un mensaje en caso de error e impedir la creación del registro.


### 2.4 Comportamientos del sistema

- La búsqueda del servidor y la paginación deben realizarse de manera rápida, con un tiempo de respuesta de 1 a 2 segundos.
- Para cargas extensas se usará lazy loading, máximo 100.
- El sistema debe validar que no se ingresen caracteres especiales en el campo de entrada, para prevenir ataques de scripting. Solo se permitirán letras, números y espacios.
- Se debe mostrar un indicador de carga visible al usuario después de hacer clic en "Guardar" o "Editar" y debe permanecer hasta que se muestre el mensaje de confirmación correspondiente.

## 3. Riesgos


