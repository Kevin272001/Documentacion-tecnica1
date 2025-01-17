# Maxpoint PUB

## Código: CU_004


## Nombre de caso de uso

Información de los tipos de trasanciones que espera recibir la interfaz de ventas SIR 

## Actor primario

- **Interfaz de Ventas SIR**: Interfaz de usuario centralizada donde se consolida toda la información de ventas generada en la organización permitiendo la visualización y análisis detallado de datos de ventas, facilitando así la toma de decisiones estratégicas a nivel general. 

## Actores secundarios

**Maxpoint POS**: Es un sistema de punto de venta (POS) diseñado para gestionar y registrar las ventas de diversos productos. Maxpoint POS captura y organiza la información de cada transacción realizada. 

## Nivel 

Negocio 

## Descripción

Este caso de uso describe los tipos de datos relacionados con transacciones y operaciones generadas en el punto de venta. Estos datos son procesados y posteriormente enviados a la interfaz de ventas del SIR, donde estarán disponibles para su visualización y análisis


## Precondiciones

- El sistema POS debe estar en operación y conectado a la red. 

- La Interfaz de Ventas - SIR debe estar preparada para recibir múltiples tipos de información de manera continua o bajo demanda.

## Flujo principal

1. La Interfaz de Ventas - SIR está en espera de recibir datos del sistema POS mediante un api de tipo SOAP.
1. El sistema POS envía los datos generados en los 3 escenarios antes mencionados.
1. La Interfaz de Ventas - SIR recibe los siguientes tipos de información generada por el POS:

   - **Cierre de caja**: Detalles de transacciones totales de las ventas por cajero. 

   - **Formas de pago:** Tipos de pago utilizados en cada transacción (efectivo, tarjeta, etc).  

   - **Plus - producto:** Información detallada del producto vendido

   - **Crédito autoconsumo:** Información de créditos aplicados durante las transacciones.

   - **Medio de venta:** Canales o medios a través de los cuales se realizó la venta.

   - **Venta por hora:** Información detallada de las ventas segmentada por horas del día.

   - **Depósitos:** Detalles de depósitos realizados en el sistema. 

   - **Cajas chicas:** Movimientos de las cajas pequeñas utilizadas en el establecimiento.

   - **CxC – Créditos empleados:** Créditos otorgados específicamente a empleados.

   - **SWT - Switch Transaccional (Agregadores):** Transacciones consolidadas a través de agregadores (uber, rapi, etc).
   - **Recargas y consumos (fidelización)**: Información relacionada con programas de lealtad, incluyendo recargas y consumos. 

2. La Interfaz de Ventas - SIR procesa y almacena los datos recibidos en sus respectivos módulos de información. 


## Flujos Alternativos: 

4a. Si se detecta un error durante la transmisión de datos desde el POS, 
- 4a1. La Interfaz de Ventas SIR muestra un mensaje de error.
- 4a2. El sistema POS intenta retransmitir los datos hasta lograr una recepción exitosa.

## Stakeholder  

### De lado del Sistema  

- Cajero  
- Administrador  
- Auditor  
- Gerente  
- Marketing  
- Ventas  
- Contabilidad  


### De lado del desarrollo  

- Desarrolladores  
- Tester  
- Gestor del proyecto 