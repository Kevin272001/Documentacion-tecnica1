# Administrar adaptador

## Prototipos

## 1. Descripción

A continuación se visualiza las funciones principales para la administración de adaptadores.

## 3.Tecnologías Utilizadas

- Figma

## 3. Flujo de Navegación

1. El usuario accede a la Pantalla de Administración de adaptadores, donde se gestionan las configuraciones y registros de los adaptadores.
2. Para registrar un **nuevo adaptador**, el usuario debe presionar el botón Crear adaptador, lo que lo redirige al Formulario de Registro donde puede ingresar los detalles del adaptador.
3. Los adaptadores registrados se muestran en el **Panel de Administración**, donde se listan todos los registros existentes con sus respectivas acciones disponibles.
4. Para **editar un adaptador** ya registrado, el usuario debe hacer clic en el ícono de lápiz ubicado en la columna de acciones del Panel de Administración.
5. La inactivación de un adaptador se realiza presionando el ícono de ojo en color verde, ubicado en la columna de acciones, lo que permitirá cambiar de estado a **Inactivo**.
6. El usuario puede **activar** un adaptador inactivo haciendo clic en el ícono de ojo de color rojo, ubicado también en la columna de acciones del Panel de Administración.

## 4. Enlaces

Panel de administración de adaptadores:

- [Prototipo en Figma](https://www.figma.com/proto/0wHaetyucLOZCXH2CBIT8c/MXP---INTEGRATION?node-id=2931-24561&t=pwSDPmdjWGURhvDs-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=2931%3A24561&show-proto-sidebar=1)

## 5. Capturas de pantalla

### 5.1 Listar adaptador

El panel de administración de Adaptadores muestra una tabla que contiene todos los adaptadores registrados, junto con sus detalles y su estado actual. El panel ofrece opciones de filtrado y búsqueda avanzada, lo que facilita la gestión eficiente de los adaptadores al permitir al usuario localizar registros específicos de manera rápida. Además, el usuario tiene la capacidad de activar o inactivar adaptadores directamente desde la tabla.

La visualización está organizada en un formato de paginación que muestra 20 registros por página, lo que garantiza una navegación fluida y ordenada a través de grandes volúmenes de datos.

![repositorio](/mxp-integration/configurator/assets/prototypes/adapter/listar.png)

### 5.2 Crear adaptador

La pantalla de creación de adaptador está diseñada para permitir a los usuarios registrar nuevos adaptadores en el sistema de manera sencilla y efectiva.

![repositorio](/mxp-integration/configurator/assets/prototypes/adapter/crear.png)

### 5.3 Editar adaptador

El formulario de editar permite al usuario modificar información de un adaptador previamente creado.

![repositorio](/mxp-integration/configurator/assets/prototypes/adapter/editar.png)

### 5.4 Activar adaptador

Desde el panel de administración de adaptador se agrega la opción para activar un servidor que se encuentra en estado inactivo, permitiendo su inclusión nuevamente en las operaciones del sistema.

![repositorio](/mxp-integration/configurator/assets/prototypes/adapter/activar.png)

### 5.5 Inactivar adaptador

El diseño permite al usuario desactivar temporalmente un adaptador, sin eliminar su registro permanentemente. Este proceso garantiza que el adaptador pueda ser reactivado en el futuro si es necesario. Antes de proceder con la inactivación, se muestra un cuadro de diálogo de confirmación para que el usuario valide su decisión.

![repositorio](/mxp-integration/configurator/assets/prototypes/adapter/inactivar.png)
