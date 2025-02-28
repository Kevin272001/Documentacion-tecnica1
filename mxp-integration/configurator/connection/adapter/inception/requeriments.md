# Requerimientos - Administrar adaptador

## 1. Introducción

El presente documento describe los requerimientos y especificaciones funcionales del Módulo de Administración de Adaptadores, el cual está diseñado para gestionar de manera eficiente los adaptadores utilizados en la configuración de bases de datos y API REST. Este módulo proporcionará una interfaz de usuario amigable que permitirá a los administradores listar, crear, editar, actualizar y buscar los adaptadores registrados, garantizando un control preciso y dinámico de su gestión.

### 1.1 Objetivo

Desarrollar un módulo que me permita listar, crear, editar, actualizar y buscar los adaptadores registrados para mantener un control eficiente y dinámico sobre los mismos.

### 1.2 Alcance

Administrar los adaptadores mediante una interfaz de usuario intuitiva y funcional, Así como también la creación de endpoints para la administración y manipulación eficiente de la información relacionada con los adaptadores.

## 2. Requerimientos funcionales

### 2.1 Listar adaptador

1. Listar los servidores en una tabla , ordenadas en forma descendente por fecha de modificación, con los siguientes columnas:

    - **Code**: Campo alfanumérico obligatorio, con un máximo de 10 caracteres, que debe ser generado de forma auto incremental por el sistema. Ej. S001
    - **Tipo adaptador:** Campo de tipo texto, para el tipo de adaptador.
    - **Name**: Campo de tipo texto, donde se visualiza el nombre del adaptador.
    - **Versión**: Campo de texto, donde se visualiza la versión del tipo de adaptador.
    - **Estado**: Los estados son:
      - Activo: Cuando la conexión se haya creado de manera correcta o se haya editado un adaptador en estado activo.
      - Inactivo: Cuando el usuario haya presionado el botón inactivar desde la columna de acciones.
    - **Acciones**: En la columna acciones el usuario puede ejecutar las siguientes acciones.
      - Editar: Permite navegar a la pantalla editar adaptador
      - Inactivar: Cambia de estado del registro a inactivo, pasando a ser un registro únicamente de lectura, mostrando previamente un mensaje de confirmación.

1. Debe permitir la búsqueda de la información presentada en la tabla, mediante el campo nombre. La búsqueda se deberá realizar al presionar la tecla "Enter" después de ingresar un mínimo de 3 caracteres. El campo buscar deberá tener la respectiva validación donde se permita letras, números y espacios.
1. Debe tener una paginación de 20,50,100
1. Debe poseer un botón "Crear adaptador" donde le permita navegar a un formulario.
1. No se permitirá inactivar un adaptador si se encuentra vinculado a una conexión. La aplicación debe verificar y no permitir la inactivación mostrando un mensaje "No es posible inactivar el registro porque está siendo utilizado en otro módulo.''

### 2.2 Crear adaptador

1. El formulario de poseer los siguientes campos:
   - **Tipo adaptador:** Campo obligatorio de selección única, de tipo select para seleccionar el origen de la información, el cual se carga mediante el endpoint de catálogo. Ej: Base de datos, API, archivo.
   - **Name**: Campo obligatorio de tipo texto, para ingresar el nombre del adaptador, con un máximo de 100 caracteres.
   - **Versión**: Campo obligatorio de tipo texto para especificar la versión del adaptador a utilizar. Debe tener un máximo de 10 caracteres y no debe permitir espacios en blanco.
1. Debe haber validación de los campos requeridos, si los datos no han sido ingresados se debe presentar un mensaje de error. "Campo requerido".
1. El usuario debe tener un botón "**Guardar**" para almacenar los datos del formulario.
1. Cuando un registro se guarda exitosamente, el sistema debe mostrar un mensaje de confirmación que indique "Registro guardado con éxito".
1. Al crear un nuevo repositorio, el sistema debe establecer automáticamente el estado en "**Activo**".
1. Si ocurre un error durante el proceso de guardado, el sistema debe mostrar un mensaje de error específico que describa la causa del problema. Además, debe permitir al usuario corregir el error y reintentar el guardado.
1. Cuando el registro se haya guardado de manera exitosa debe redirigir a la pantalla Listar adaptador.
1. Debe poseer un botón "Regresar" el cual debe redirigir a la pantalla Listar adaptadores.
1. El nuevo registro debe visualizar en la lista de adaptadores inmediatamente después de guardar.
1. No se deben permitir registros duplicados en el sistema con el mismo nombre y versión.
1. Al crear o modificar un registro, solo se podrán crear con estados que pertenezcan al listado de "estados generales" predefinido y el sistema debe mostrar un mensaje en caso de error e impedir la creación del registro.

### 2.3 Editar servidor

1. Al acceder al formulario de edición, los campos deben estar pre cargados con los datos del elemento a editar.
   - **Tipo adaptador:** Campo obligatorio de selección única, de tipo select para seleccionar el origen de la información, el cual se carga mediante el endpoint de catálogo. Ej.: Base de datos, API, archivo.
   - **Name**: Campo obligatorio de tipo texto, para ingresar el nombre del adaptador, con un máximo de 100 caracteres.
   - **Versión**: Campo obligatorio de tipo texto para especificar la versión del adaptador a utilizar. Debe tener un máximo de 10 caracteres y no debe permitir espacios en blanco.
1. Debe haber validación de los campos requeridos, si los datos no han sido ingresados se debe presentar un mensaje de error. "Campo requerido".
1. El usuario debe tener un botón "**Actualizar**" para almacenar los datos del formulario.
1. Cuando un registro se guarda exitosamente, el sistema debe mostrar un mensaje de confirmación que indique "Registro guardado con éxito".
1. Al editar un registro, el estado debe ser "Activo".
1. Si ocurre un error durante el proceso de actualizar, el sistema debe mostrar un mensaje de error específico que describa la causa del problema. Además, debe permitir al usuario corregir el error y reintentar el guardado.
1. Cuando el registro se haya guardado de manera exitosa debe redirigir a la pantalla Listara adaptadores.
1. Debe poseer un botón "Regresar" el cual debe redirigir a la pantalla Listar adaptadores.
1. El registro editado se debe visualizar en la lista de adaptadores inmediatamente después de guardar.
1. No se deben permitir registros duplicados en el sistema con el mismo nombre y versión.
1. Al crear o modificar un registro, solo se podrán crear con estados que pertenezcan al listado de "estados generales" predefinido y el sistema debe mostrar un mensaje en caso de error e impedir la creación del registro.

### 2.4 Comportamientos del sistema

- La búsqueda del adaptador y la paginación deben realizarse de manera rápida, con un tiempo de respuesta de 1 a 2 segundos.
- Para cargas extensas se usará lazy loading, máximo 100.
- El sistema debe validar que no se ingresen caracteres especiales en el campo de entrada, para prevenir ataques de scripting. Solo se permitirán letras, números y espacios.
- Se debe mostrar un indicador de carga visible al usuario después de hacer clic en "Guardar" o "Editar" y debe permanecer hasta que se muestre el mensaje de confirmación correspondiente.

## 3. Riesgos
