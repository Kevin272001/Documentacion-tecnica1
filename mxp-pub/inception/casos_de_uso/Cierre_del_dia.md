# Maxpoint PUB

## Código: CU_002

## Nombre caso uso

Cierre del día

## Actor Primario  

- **Cajero administrador:** Persona encargada de realizar el cierra de las trasacciones y operaciones realizadas durante el día laboral en el punto de venta.

## Actores Secundarios 

- **MXP Legacy:** Es un sistema de punto de venta (POS) diseñado para gestionar y registrar las ventas de diversos productos en tiempo real. Maxpoint POS captura y organiza la información de cada transacción realizada.

- **Interfaz de Ventas – SIR:** Interfaz de usuario centralizada donde se consolida toda la información de ventas generada en la organización permitiendo la visualización y análisis detallado de datos de ventas, facilitando así la toma de decisiones estratégicas a nivel general.

## Nivel

 Negocio

## Descripción

El caso uso describe el proceso que realiza el administrador del POS al finalizar un día laboral, el cual es conocido como  **cierre del día**, dicho proceso consiste consolidar la información de las ventas realizadas por todos los cajeros de un determinado punto de venta, la cual finalmente es enviada hacia la interfaz de ventas SIR.


## Precondiciones

- El usuario debe tener permisos de administrador. 
- El administrador debe estar logueado en el sistema.
- Los usuarios cajero deben haber realizado el cierre de la caja correspondiente.

## Flujo principal

1. El usuario administrador selecciona la opción de cierre del día.
1. El sistema Maxpoint legacy recopila la información de las ventas realizadas por todos los cajeros del día en cuestión.

1. El sistema envia los datos recolectados en el paso anterior al SIR.

1. El sistema MXP Legacy le indica al usuario que la operación ha sido realizada exitosamente.


## Postcondición:

Se debe visualizar los datos actualizados del cierre del día en la interfaz de ventas SIR

## Flujo alternos (extensiones) 

4a. MXP Legacy no logra actualizar la información sobre el cierre del día. 

4a1. El usuario recibe un mensaje de error.

4a2. El usuario vuelve a solicitar el cierre del día (paso 1 del flujo principal) 

## Stakeholder 

### Sistema

- Cajero
- Administrador
- Auditor
- Gerente de Local

### De lado del desarrollo 

- Desarrolladores
- Tester
- Gestor del proyecto 