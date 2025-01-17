# Maxpoint PUB

## Código: CU_001

## Nombre caso uso: Desmontado de cajero

## Actor Primario:

- **Cajero**: Persona encargada de registrar las ventas y realizar el desmontado de cajero al finalizar el turno en el punto de venta.

## Actor Secundarios:

- **MXP Legacy:** Es un sistema de punto de venta (POS) diseñado para gestionar y registrar las ventas de diversos productos en tiempo real. Maxpoint POS captura y organiza la información de cada transacción realizada.

- **Interfaz de Ventas – SIR:** Interfaz de usuario centralizada donde se consolida toda la información de ventas generada en la organización permitiendo la visualización y análisis detallado de datos de ventas, facilitando así la toma de decisiones estratégicas a nivel general.

## Nivel: Negocio

## Descripción

Enviar la información del cajero de las transacciones realizadas durante el turno correspondiente en el Punto de venta.

## Precondiciones:

- Haber realizado transacciones durante el turno.

- Estar logueado en el sistema del POS.

## Flujo principal:

1. El cajero interactua con el sistema POS, indicando que su turno ha finalizado.
1. El POS envia datos al MXP Legacy que indica la finalización el turno del cajero
1. MXP Legacy recibe los datos del cajero que ha terminado el turno y consolida la data mediante la ejecución de un proceso almacenado SP en formato json varbinary.
1. MXP Legacy envía la información obtenida por el SP hacia la interfaz del SIR.
1. La interfaz de ventas SIR devuelve el mensaje de confirmación.

## Postcondición:

Se debe visualizar los datos de las transacciones realizadas por el cajero durante su turno en la interfaz de ventas SIR.

## Flujo alternos (extensiones):

4a. MXP Legacy no logra consolidar la información sobre el desmontado del cajero

- 4a1. El cajero recibe un mensaje de error
- 4a2. El cajero vuelve a enviar la información a la interfaz de ventas SIR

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
