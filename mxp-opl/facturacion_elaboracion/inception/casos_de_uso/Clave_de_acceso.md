# MXP OPL

## Código: CU_001

## Nombre caso uso:

Generación de Clave de Acceso para Factura Electrónica de Ecuador

## Actor Primario

- Cajero/Administrador

## Actor Secundarios

- MaxPoint v2.0

## Nivel

Técnico

## Descripción

La clave de acceso de una factura electrónica en Ecuador es una combinación de caracteres numéricos que identifica de manera única a los comprobante con valor tributario como es la factura y la nota de crédito. La misma que está formada por 49 caracteres establecidos por el SRI.

## Precondiciones

- Debe existir un venta registrada asociada a una factura o nota de crédito

## Flujo principal

1. El POS concreta una venta
2. El POS solicita la clave de acceso, para agregar en la factura
3. El sistema verifica que el país de origen de la petición sea Ecuador.
4. El sistema valida la recepción de los datos requeridos.
5. El sistema debe estructurar la clave de acceso con los siguientes campos, obteniendo un total de 49 caracteres.
   - **`fe_fechaOperacion`**: Fecha de la operación. La misma que esta formada por día, mes y año.
   - **`tcp_codigo`**: Código del tipo de comprobante. Los tipos de comprobante son: Factura = 01 y Nota de crédito = 04
   - **`e.emp_ruc`**: El Registro Único de Contribuyentes (RUC).
   - **`tam_codigo`**: Código que identifica ambientes de prueba o producción del SRI.
   - **`serie_restaurante`**: Serie del restaurante, que identifica el establecimiento.
   - **`est_punto_emision`**: Punto de emisión que identifica la caja del establecimiento.
   - **`cfac_numero_factura`**: Número de factura.
   - **`'41261533'`**: Valor fijo incluido en todas las claves de acceso.
   - **`te.tem_codigo`**: Código del tipo de emisión. Los tipos de emisión son: Emisión normal = 1, Emisión por indisponibilidad del sistema = 2
6. El sistema envía la clave de acceso al sistema POS.

## Flujo alternos (extensiones):

**3a.** El país de origen de la petición no es Ecuador

- 3a.1 El sistema no devuelve la clave de acceso

**4a.** Datos incompletos o no validos

- 4a.1 El sistema devuelve mensaje de error indicando la inconsistencia de datos.

**6a.** El sistema no termina la concatenación de datos

- 6a.1 El sistema envía un mensaje de error indicando el fallo al momento de generar la clave de acceso.

## Stakeholder

## De lado del Sistema

- Cajero
- Administrador

## De lado del desarrollo

- Arquitecto
- Líder técnico
- Team desarrollo
