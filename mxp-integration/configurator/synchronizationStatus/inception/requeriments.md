# Estados de sincronización

## 1. Introducción

Los estados de sincronización proporciona un seguimiento detallado del proceso de sincronización dentro del sistema, permitiendo conocer el estado actual en que se encuentra cada operación. Estos estados ofrecen una visión clara del éxito, posibles fallos, ejecuciones en curso o tareas programadas, facilitando la gestión y supervisión eficiente de los procesos de sincronización.

### 1.1 Objetivo

El objetivo del módulo es monitorear y gestionar los procesos de sincronización, proporcionando visibilidad en tiempo real sobre su estado para optimizar la eficiencia y asegurar la continuidad en la sincronización de datos.

### 1.2 Alcance

- Generar las API REST correspondientes que me permitan administrar los estados de sincronización

## 2. Requerimientos funcionales

Tener un listado de estados con los siguientes campos:

- **text**: Campo obligatorio de texto con un máximo 100 caracteres para el nombre del estado
- **key**: Campo obligatorio de tipo texto con un máximo 100 caracteres para el valor del estado.
- **color**: Campo obligatorio de tipo texto para ingresar el color del texto en hexadecimal.
- **background**: Campo obligatorio de tipo texto donde se ingresa el color del fondo en hexadecimal.

### 2.1 Lista de estados

**Exitoso**:
La sincronización ha finalizado de manera satisfactoria, cumpliendo todos los criterios y completando la integración de los datos sin errores.

| text    | key     | color   | background |
| ------- | ------- | ------- | ---------- |
| Exitoso | success | #1B3E19 | #E2F7E2    |

**Error**:
La sincronización ha encontrado una falla que ha impedido su conclusión exitosa, requiriendo intervención para diagnosticar y resolver el problema.

| text  | key   | color   | background |
| ----- | ----- | ------- | ---------- |
| Error | error | #810C22 | #FBD5DC    |

**Ejecutando**:
La sincronización está en curso, lo que permite a los usuarios conocer que la operación aún está siendo procesada, brindando la posibilidad de esperar su finalización o monitorear su progreso.

| text       | key     | color   | background |
| ---------- | ------- | ------- | ---------- |
| Ejecutando | running | #1D1819 | #DFDEDE    |

**Cancelado**:
La sincronización ha sido pausada de manera indefinida por lo que el registro será unicamente de lectura.

| text      | key      | color   | background |
| --------- | -------- | ------- | ---------- |
| Cancelado | canceled | #810C22 | #FBECD5    |

**Programado**:
La sincronización ha sido configurado para ejecutarse en un momento futuro, asegurando que se realizará de acuerdo a la fecha y hora configurada, sin intervención manual adicional.

| text       | key        | color   | background |
| ---------- | ---------- | ------- | ---------- |
| Programado | programmed | #0040B0 | #EBF8FF    |

## 3. Riesgos

Si se realizan cambios en los nombres de los estados, estos impactarán a todos los módulos que dependen de esos estados, lo que podría generar inconsistencias o errores en la gestión de los registros.
