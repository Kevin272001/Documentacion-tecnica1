# Requerimientos - Administrar conexiones

## 1. Introducción

La Administración de conexiones permite gestionar y agrupar servidores, adaptadores y repositorios previamente creados para establecer una conexión hacia una fuente de datos. Estas conexiones pueden utilizarse tanto para la extracción de información como para la carga de información.

### 1.1 Objetivo

El módulo busca facilitar la configuración, administración de conexiones, garantizando su disponibilidad para la extracción y carga información dentro del sistema.

### 1.2 Alcance

Administrar las conexiones mediante una interfaz de usuario funcional, Así como también la creación de endpoints para la administración de los registros de conexiones.

El módulo contiene las siguientes funciones principales:

- **Listado de conexiones:** Muestra la lista de conexiones creadas con opciones para activar e inactivar registros.
- **Creación de conexiones:** Permite crear combinaciones nuevas de servidores, adaptadores y repositorios previamente configurados.
- **Edición de conexiones:**, Permitiendo modificar la conexión según sea necesario.
- **Activación e inactivación de conexiones:** Control su disponibilidad dentro del sistema.

## 2. Requerimientos funcionales

### Lista de conexiones

1. Listar las conexiones en una tabla , ordenadas en forma descendente por fecha de modificación, con los siguientes campos
   - **Code**: Campo alfanumérico obligatorio, con un máximo de 10 caracteres, que debe ser generado de forma autoincrementable por el servidor. Ej C001
   - **Nombre**: Campo de texto donde se visualiza el nombre de la conexión.
   - **Servidor**: Campo de tipo texto, donde se visualiza a URL o IP del servidor. Solo serán visibles los servidores en estado activo.
   - **Adaptador**: Campo de tipo texto, para el tipo de adaptador. Solo serán visibles los adaptadores en estado activo.
   - **Repositorio**: Campo de texto, donde se visualiza el nombre de la base de datos. Solo serán visibles los repositorios en estado activo.
   - **Descripción**: Campo de texto, descriptivo de la conexión realizada.
   - **Estado**: Los estados de la conexión son:
     - Activo: Cuando la conexión se haya creado de manera correcta o se haya editado una conexión es estado activo.
     - Inactivo: Cuando el usuario haya presionado el botón inactivar desde la columna de acciones.
   - **Acciones**: En la columna acciones el usuario puede ejecutar las siguientes acciones.
     - Editar: Permite navegar a la pantalla editar adaptador
     - Inactivar: Cambia de estado del registro a inactivo, pasando a ser un registro únicamente de lectura, mostrando previamente un mensaje de confirmación.
2. Debe permitir la búsqueda de la información presentada en la tabla, mediante el campo nombre. La búsqueda se deberá realizar al presionar la tecla "Enter" después de ingresar un mínimo de 3 caracteres. El campo buscar deberá tener la respectiva validación donde se permita letras, números y espacios.
3. Debe tener una paginación de 10,20,50,100
4. Debe poseer un botón "Crear conexión" donde le permita navegar a un formulario de creación
5. Al crear o modificar un registro, solo se podrán crear con estados que pertenezcan al listado de "estados generales" predefinido y el sistema debe mostrar un mensaje en caso de error e impedir la creación del registro.
6. No se debe permitir inactivar una conexión que se encuentre vinculada con un proceso activo o inactivo. La aplicación debe verificar automáticamente todos los procesos asociados antes de permitir la inactivación y mostrar el mensaje informativo "No es posible inactivar el registro porque está siendo utilizado en otro módulo".

### Crear conexión

1. El formulario debe poseer los siguientes campos:
   - **Nombre**: Campo de texto obligatorio, para ingresar el nombre de la conexión con un máximo de 100 caracteres.
   - **Servidor**: Campo obligatorio de tipo select de selección única, para seleccionar la ruta del servidor, el cual se carga mediante el endpoint. Se deben desplegar únicamente los registros que tengan un estado activo.
   - **Adaptador**: Campo obligatorio de tipo select de selcción única para la lista desplegable de adaptador , el cual se carga mediante el endpoint. Se deben desplegar únicamente los registros que tengan un estado activo
   - **Repositorio**: Campo obligatorio de selcción única, que despliega la lista de repositorios creados (bases de datos). Las opciones deben ser cargadas mediante el endpoint. Se deben desplegar únicamente los registros que tengan un estado activo
   - **Descripción**: Campo obligatorio de tipo alfanumérico para detallar la conexión a crear, con máximo de 200 caracteres.
1. Debe haber validación de los campos requeridos, si los datos no han sido ingresados se debe presentar un mensaje de error. "Campo requerido".
1. El usuario debe tener un botón "Guardar" para almacenar los datos del formulario.
1. Cuando un registro se guarda exitosamente, el sistema debe mostrar un mensaje de confirmación que indique "Registro guardado con éxito".
1. Al crear un nuevo repositorio, el sistema debe establecer automáticamente el estado en "Activo".
1. Si ocurre un error durante el proceso de guardado, el sistema debe mostrar un mensaje de error específico que describa la causa del problema. Además, debe permitir al usuario corregir el error y reintentar el guardado.
1. Cuando el registro se haya guardado de manera exitosa debe redirigir a la pantalla Listar conexiones.
1. Debe poseer un botón "Regresar" el cual debe redirigir a la pantalla Listar conexiones.
1. El nuevo registro debe visualizar en la lista de repositorios inmediatamente después de guardar.

### Editar servidor

Al acceder al formulario de edición, los campos deben estar pre cargados con los datos del elemento a editar.

- **Nombre**: Campo de texto obligatorio, para ingresar el nombre de la conexión con un máximo de 100 caracteres.
- **Servidor**: Campo obligatorio de tipo select de selección única, para seleccionar la ruta del servidor, el cual se carga mediante el endpoint. Se deben desplegar únicamente los registros que tengan un estado activo
- **Adaptador**: Campo obligatorio de tipo select de selcción única para la lista desplegable de adaptador , el cual se carga mediante el endpoint. Se deben desplegar únicamente los registros que tengan un estado activo
- **Repositorio**: Campo obligatorio de selcción única, que despliega la lista de repositorios creados (bases de datos). Las opciones deben ser cargadas mediante el endpoint. Se deben desplegar únicamente los registros que tengan un estado activo
- **Descripción**: Campo obligatorio de tipo alfanumérico para detallar la conexión a crear, con máximo de 200 caracteres.

1. El usuario debe tener un botón "Actualizar" para almacenar los datos del formulario.
1. Cuando un registro se guarda exitosamente, el sistema debe mostrar un mensaje de confirmación que indique "Registro guardado con éxito".
1. Al editar un registro el estado se debe mantener.
1. Si ocurre un error durante el proceso de guardado, el sistema debe mostrar un mensaje de error específico que describa la causa del problema. Además, debe permitir al usuario corregir el error y reintentar el guardado.
1. Cuando el registro se haya guardado de manera exitosa debe redirigir a la pantalla Listar conexiones.
1. Debe poseer un botón "Regresar" el cual debe redirigir a la pantalla Listar conexiones.
1. El registro debe visualizar en la lista de repositorios inmediatamente después de guardar.

### Comportamiento del sistema

- La búsqueda de las conexiones y la paginación deben realizarse de manera rápida, con un tiempo de respuesta de 1 a 2 segundos.
- Para cargas extensas se usará lazy loading, maximo 100.
- El sistema debe validar que no se ingresen caracteres especiales en el campo de entrada, para prevenir ataques - de scripting. Solo se permitirán letras, números y espacios.
- Se debe mostrar un indicador de carga visible al usuario después de hacer clic en "Guardar" o "Editar" y debe - permanecer hasta que se muestre el mensaje de confirmación correspondiente.

## 3. Riesgos

El módulo no cuenta con diagnósticos avanzados de conectividad, limitándose a las validaciones básicas establecidas. Como consecuencia, la verificación completa de la conexión solo podrá realizarse tras finalizar la configuración y ejecutar una sincronización, lo que podría generar retrasos en la detección de posibles errores o fallos en la conexión.
