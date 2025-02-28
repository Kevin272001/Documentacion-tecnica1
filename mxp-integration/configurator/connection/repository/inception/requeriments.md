# Requerimientos - Administrar repositorio

## 1. Introducción

El módulo de administración de repositorios está diseñado optimizar la gestión de la información de conexión a bases de datos, proporcionando un punto único y seguro para almacenar los detalles necesarios para su acceso. Entre los datos que gestiona se incluyen el nombre de la base de datos, el puerto, el usuario, la contraseña y el tipo de autenticación. Este enfoque centralizado no solo simplifica la configuración y el mantenimiento de las conexiones, sino que también mejora la seguridad y el control sobre el acceso a las bases de datos, permitiendo una administración eficiente y escalable en entornos complejos.

### 1.1 Objetivo

El objetivo del módulo de administración de repositorios es centralizar la información de acceso a bases de datos, garantizando un almacenamiento seguro y organizado de datos esenciales para la autenticación.

### 1.2 Alcance

Administrar los repositorios mediante una interfaz de usuario intuitiva y funcional, Así como también la creación de endpoints para la administración y manipulación eficiente de la información relacionada con los repositorios.

## 2. Requerimientos funcionales

### 2.1 Listar repositorios

1. Listar los repositorios en una tabla , ordenadas en forma descendente por fecha de creación, con los siguientes columnas:

      - **Code**: Campo alfanumérico obligatorio, con un máximo de 10 caracteres, que debe ser generado de forma auto incremental por el sistema. Ej R001
      - **Base de datos**: Campo de de texto, donde se visualiza el nombre de la base de datos.
      - **Puerto**: Campo de tipo numérico, para visualizar el número de puerto por el cual se puede conectar.
      - **Usuario**: Campo de texto, para visualizar el nombre del usuario mediante el cual se conecta a la base de datos.
      - **Estado**: Los estados son:

          - _Activo_: Cuando el repositorio se haya creado de manera correcta o se haya editado un repositorio en estado activo.
          - _Inactivo_: Cuando el usuario haya presionado el botón inactivar desde la columna de acciones.

      - **Acciones**: En la columna acciones el usuario puede ejecutar las siguientes acciones.
        - _Editar_: Permite navegar a la pantalla editar repositorio
        - _Inactivar_: Cambia de estado del registro a **inactivo**, pasando a ser un registro únicamente de lectura.

2. Debe permitir la búsqueda de la información presentada en la tabla, mediante el campo base de datos. La búsqueda se deberá realizar al presionar la tecla "Enter" después de ingresar un mínimo de 3 caracteres. El campo buscar deberá tener la respectiva validación donde se permita letras, números y espacios.
3. Debe tener una paginación de 20,50,100
4. Debe poseer un botón "Crear repositorio" donde le permita navegar a un formulario
5. Restricción de inactivación para conexiones: No se permitirá inactivar un repositorio si se encuentra vinculado a una conexión. La aplicación debe restringir la inactivación mostrando un mensaje "No es posible inactivar el registro porque está siendo utilizado en otro módulo."
Restricción de inactivación para entidades: No se permitirá inactivar un repositorio si se encuentra vinculado con una entidad activa. La aplicación debe restringir la inactivación mostrando un mensaje "No es posible inactivar el registro porque está siendo utilizado en otro módulo."

### 2.2 Formulario crear repositorio

1. El formulario de poseer los siguientes campos:

      - **Nombre** base de datos: Campo obligatorio de tipo texto para ingresar caracteres alfanuméricos con una longitud máxima de 100 caracteres, - donde se pueda ingresar el nombre de la base de datos a la que se desea acceder.
      - **Puerto**: Campo opcional de tipo entero, con un máximo de 10 caracteres, para ingresar el número de puerto a través del cual se realizará la - conexión.
      - **Usuario**: Campo obligatorio de tipo texto, para ingresar el nombre de usuario que se utilizará para autenticarse en la base de datos.
      - **Contraseña**: Campo obligatorio de tipo password para ingresar la clave asociada al nombre de usuario para la autenticación en la base de - datos. La contraseña debe tener un máximo de 100 caracteres y no debe contener espacios en blanco.
      - **Tipo de autenticación:** Campo opcional de tipo select que muestra el catálogo de tipos de autenticación a través de un endpoint.

2. Debe haber validación de los campos requeridos, si los datos no han sido ingresados se debe presentar un mensaje de error. "Campo requerido".
3. El usuario debe tener un botón "Guardar" para almacenar los datos del formulario.
4. Cuando un registro se guarda exitosamente, el sistema debe mostrar un mensaje de confirmación que indique "Registro guardado con éxito".
5. Al crear un nuevo repositorio, el sistema debe establecer automáticamente el estado en "Activo".
6. Si ocurre un error durante el proceso de guardado, el sistema debe mostrar un mensaje de error específico que describa la causa del problema. Además, debe permitir al usuario corregir el error y reintentar el guardado.
7. Cuando el registro se haya guardado de manera exitosa debe redirigir a la pantalla Listar repositorio.
8. El nuevo registro debe visualizar en la lista de repositorios inmediatamente después de guardar.
9. Debe poseer un botón "Regresar" el cual debe redirigir a la pantalla Listar repositorio.
10. No se deben permitir registros duplicados que coincidan en el nombre de la base de datos, puerto y usuario.
11. Al crear o modificar un registro, solo se podrán crear con estados que pertenezcan al listado de "estados generales" predefinido y el sistema debe mostrar un mensaje en caso de error e impedir la creación del registro.

### 2.3 Formulario editar repositorio

1. Al acceder al formulario de edición, los campos deben estar pre-poblados con los datos del elemento a editar.

      - **Nombre base de datos:** Campo obligatorio de tipo texto para ingresar caracteres alfanuméricos con una longitud máxima de 100 caracteres, donde se pueda ingresar el nombre de la base de datos a la que se desea acceder.
      - **Puerto**: Campo de tipo entero, con un máximo de 10 caracteres, para ingresar el número de puerto a través del cual se realizará la - conexión.
      - **Usuario**: Campo obligatorio de tipo texto, para ingresar el nombre de usuario que se utilizará para autenticarse en la base de datos.
      - **Contraseña**: Campo obligatorio de tipo password, para ingresar la contraseña asociada al nombre de usuario para la autenticación en la - base de datos.
      - **Tipo de autenticación:** Campo opcional de tipo select que muestra el catálogo de tipos de autenticación a través de un endpoint.

2. Debe haber validación de los campos requeridos, si los datos no han sido ingresados se debe presentar un mensaje de error. "Campo requerido".
3. El usuario debe tener un botón "**Actualizar**" para almacenar los datos del formulario.
4. Cuando un registro se guarda exitosamente, el sistema debe mostrar un mensaje de confirmación que indique "Registro actualizado".
5. Si ocurre un error durante el proceso de actualización, el sistema debe mostrar un mensaje de error específico que describa la causa del problema. Además, debe permitir al usuario corregir el error y reintentar el guardado.
6. Cuando el registro se haya guardado de manera exitosa debe redirigir a la pantalla Listar repositorio.
7. El registro actualizado debe visualizar en la lista de repositorios inmediatamente después de guardar.
8. Debe poseer un botón "Regresar" el cual debe redirigir a la pantalla Listar repositorio.
9. No se deben permitir registros duplicados que coincidan en el nombre de la base de datos, puerto y usuario.
10. Al crear o modificar un registro, solo se podrán crear con estados que pertenezcan al listado de "estados generales" predefinido y el sistema debe mostrar un mensaje en caso de error e impedir la creación del registro.

### 2.4 Comportamiento del sistema

- La búsqueda de productos y la paginación deben realizarse de manera rápida, con un tiempo de respuesta de 1 a 2 segundos.
- Para cargas extensas se usará lazy loading, máximo 100.
- El sistema debe validar que no se ingresen caracteres especiales en el campo de entrada, para prevenir -aques de scripting. Solo se permitirán letras, números y espacios.
- Se debe mostrar un indicador de carga visible al usuario después de hacer clic en "Guardar" o "Editar" y debe -rmanecer hasta que se muestre el mensaje de confirmación correspondiente.
- El sistema debe implementar una función de encriptación robusta para las contraseñas almacenadas en el módulo de repositorio. Esta medida es esencial para proteger datos sensibles y garantizar que las contraseñas no puedan ser accedidas o capturadas bajo ninguna circunstancia.

## 3. Riesgos
La ausencia de un módulo de administración de usuarios, existe el riesgo de que se requiera crear un registro nuevo cada vez que un usuario distinto intente acceder a una base de datos ya registrada. Esta situación podría llevar a la duplicación de registros y a la proliferación de usuarios innecesarios, complicando la gestión de accesos y aumentando el riesgo de errores.
