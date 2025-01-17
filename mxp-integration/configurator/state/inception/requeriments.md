# Estados generales

## 1. Introducción

Los estados generales tiene como objetivo centralizar y gestionar todos los estados utilizados a lo largo de la aplicación. Este módulo servirá como una fuente única y estandarizada de los diferentes estados que pueden ser requeridos por otros módulos o componentes del sistema. Esto permitirá la correcta consulta, modificación y gestión de los estados desde cualquier parte de la aplicación, garantizando consistencia en los datos y facilitando el mantenimiento del sistema.

### 1.1 Objetivo

Proporcionar una infraestructura centralizada para la gestión de todos los estados de la aplicación, asegurando consistencia y reutilización a lo largo del sistema.

### 1.2 Alcance

- Generar las API REST correspondientes que me permitan administrar los estados

## 2. Requerimientos funcionales

Tener un listado de estados con los siguientes campos:

- **text**: Campo obligatorio de texto con un máximo 100 caracteres para el nombre del estado
- **key**: Campo obligatorio de tipo texto con un máximo 100 caracteres para el valor del estado.
- **color**: Campo obligatorio de tipo texto para ingresar el color del texto en hexadecimal.
- **background**: Campo obligatorio de tipo texto donde se ingresa el color del fondo en hexadecimal.

### 2.1 Lista de estados

**Activo**:
Estado asignado por defecto a todos los registros al momento de su creación en cualquier parte del sistema. Indica que el registro está en uso y disponible.

| text   | key    | color   | background |
| ------ | ------ | ------- | ---------- |
| Activo | active | #1B3E19 | #E2F7E2    |

**Inactivo**:
Este estado señala que el registro ha sido temporalmente deshabilitado. Aunque sigue siendo parte del sistema, solo puede ser consultado en modo de lectura.

| text     | key      | color   | background |
| -------- | -------- | ------- | ---------- |
| Inactivo | inactive | #810C22 | #FBD5DC    |

## 3. Riesgos

Si se realizan cambios en los nombres de los estados, estos impactarán a todos los módulos que dependen de esos estados, lo que podría generar inconsistencias o errores en la gestión de los registros.
