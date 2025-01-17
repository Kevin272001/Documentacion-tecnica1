# Maxpoint PUB

## Código: CU_003

## Nombre caso uso

Bajo demanda

## Actor Primario

- **Administrador**: Persona encargada de la gestión los puntos de venta, asegurando la precisión y conformidad de los registros. Esta persona tiene acceso al sistema de backoffice, desde donde puede supervisar transacciones, generar reportes y, cuando sea necesario, enviar la información hacia el sistema SIR para su consolidación.

## Actor Secundarios

- **MXP Legacy:** Es un sistema de punto de venta (POS) diseñado para gestionar y registrar las ventas de diversos productos en tiempo real. Maxpoint POS captura y organiza la información de cada transacción realizada.
- **Backoffice**: Interfaz de usuario diseñada para realizar operaciones internas, como el envío de información bajo demanda.
- **Interfaz de Ventas – SIR:** Interfaz de usuario centralizada donde se consolida toda la información de ventas generada en la organización permitiendo la visualización y análisis detallado de datos de ventas, facilitando así la toma de decisiones estratégicas a nivel general.

## Nivel:

Negocio

## Descripción

El caso de uso detalla el envío de información que se genera en el punto de venta cuando el Administrador o los usuarios del SIR lo requieren desde el backoffice conocido tambien como _bajo demanda_.

## Precondiciones

- Estar logueado en el sistema del POS.
- Tener permisos para ejecutar la acción bajo demanda en el backoffice.
- La Interfaz de Ventas SIR debe estar preparada para recibir información bajo demanda.

## Flujo principal

1. El administrador inicio sesión en el backoffice.
2. El administrador ejecuta la acción envío bajo demanda
3. MXP Legacy recibe la petición de los datos que desea enviar y los unifica mediante el proceso almacenado.
4. MXP Legacy envía la información obtenida por el SP hacia la interfaz del SIR.
5. La interfaz de ventas SIR devuelve el mensaje de confirmación.

## Postcondición

Los datos de las transacciones realizadas deben mostrarse correctamente según los parámetros especificados por el administrador.

## Flujo alternos (extensiones)

2a. El administrador no tiene permiso de ejecución de envío de datos.

- 2a1. Debe solicitar los permisos correspodientes.

4a. MXP Legacy no logra consolidar la información del envío bajo demanda.

- 4a1. El Administrador recibe un mensaje de error
- 4a2. El Administrador vuelve a enviar la información a la interfaz de ventas SIR.

5a. La interfaz SIR devuelve un mensaje de error

- 5a1. Administrador reintenta el envío

5b. La interfaz del SIR no devuelve ningún mensaje porque no esta habilido el servicio

- 5b1. El administrador vuelve a enviar cuando confirman la habilitación del servicio.

## Stakeholder

### Sistema

- Administrador
- Auditor
- Gerente de Local
- Ventas
- Contabilidad

### De lado del desarrollo

- Desarrolladores
- Tester
- Gestor del proyecto
