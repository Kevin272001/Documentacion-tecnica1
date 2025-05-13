# Documentación del JSON para la Integración con Estrategit

## Introducción

Este documento describe la estructura y los campos del objeto JSON que se envía al proveedor Estrategit para la autorización de comprobantes electrónicos (facturas y notas de crédito) de KFC.

**Parámetros del Endpoint de Estrategit (Ingreso de Comprobante):**

- `pSuscriptor`: Identificador del suscriptor (Tipo: Numeric)
- `pToken`: Token de autenticación para el suscriptor (Tipo: String)
- `pEmpresa`: Código de la empresa (RUC) que emite el comprobante (Tipo: String)
- `pEstablecimiento`: Código del establecimiento emisor (Tipo: String)
- `pPuntoEmision`: Código del punto de emisión (Tipo: String)
- `pTipoDocumento`: Tipo de documento electrónico según SRI (Tipo: String). Valores:
  - `"01"`: Factura
  - `"04"`: Nota de Crédito
- `pDocumento`: Documento JSON (cuya estructura se basa en la especificación Excel detallada a continuación) codificado en Base64 (Tipo: String)

## Estructura del JSON (`pDocumento`)

El objeto JSON se organiza en secciones que agrupan la información necesaria:

### 1. `infoTributaria`

Información tributaria del emisor y receptor.

| Campo                         | Tipo   | Descripción                                     |
| :---------------------------- | :----- | :---------------------------------------------- |
| `ambiente`                    | STRING | Indica si el ambiente es ES o Test o Produccion |
| `razonSocial`                 | STRING | Razon Social del Emisor                         |
| `nombreComercial`             | STRING | Nombre comercial de la empresa                  |
| `estab`                       | STRING | Numero de sucursal, Establecimiento o prefijo   |
| `ptoEmi`                      | STRING | Numero del punto de emisión - Ecuador           |
| `dirEstablecimiento`          | STRING | Direccion del Emisor                            |
| `tipoDoc`                     | STRING | Codigo del tipo de documento                    |
| `secuencial`                  | STRING | # de Folio                                      |
| `fechaEmision`                | STRING | Fecha en fornaro (sic) yyyy-MM-dd               |
| `claveAcceso`                 | STRING | Identificador unico del documento               |
| `identificacionComprador`     | STRING | Identificacion del receptor del documento       |
| `razonSocialComprador`        | STRING | Nombre del cliente                              |
| `contribuyenteEspecial`       | STRING | Codigo en caso de ser Contribuyente Especial    |
| `obligadoContabilidad`        | STRING | En caso de ser obligado de Contabilidad         |
| `dirReceptorComprador`        | STRING | Direccion del receptor                          |
| `tipoIdentificacionComprador` | STRING | TIPO DE IDENTIFICADOR                           |

### 2. `totales`

Valores totales del comprobante.

| Campo               | Tipo    | Descripción        |
| :------------------ | :------ | :----------------- |
| `totalSinImpuestos` | NUMERIC | Total sin impuesto |
| `totalDescuentos`   | NUMERIC | Descuento          |
| `importeTotal`      | NUMERIC | Total de documento |

### 3. `documentoReferencia`

Información del documento de referencia (para notas de crédito/débito).

| Campo                     | Tipo    | Descripción                                           |
| :------------------------ | :------ | :---------------------------------------------------- |
| `numDocModificado`        | STRING  |                                                       |
| `valorModificacion`       | NUMERIC |                                                       |
| `fechaEmisionDocSustento` | STRING  |                                                       |
| `valor`                   | NUMERIC |                                                       |
| `codDocModificado`        | STRING  | Tipo de Documento de Referencia                       |
| `motivo`                  | STRING  | Razon Explicita por la que se Referencia el Documento |

### 4. Campos Adicionales a Nivel Raíz

| Campo     | Tipo    | Descripción                           |
| :-------- | :------ | :------------------------------------ |
| `propina` | NUMERIC | Valor que le corresponde a la propina |
| `moneda`  | STRING  | Moneda                                |

### 5. `impuestos`

Array de objetos, cada uno detallando un impuesto aplicado.

| Campo              | Tipo    | Descripción                                                                                                          |
| :----------------- | :------ | :------------------------------------------------------------------------------------------------------------------- |
| `codigo`           | NUMERIC | 2 corresponde a IVA, 3 ES a ICE y 5 corresponde a IRBPNR                                                             |
| `codigoPorcentaje` | NUMERIC | 0 es 0%, 2 es a 12%, 3 es a 14%, 4 es a 15%, 6 corresponde a No Objeto de Impuesto, 7 es excento de iva, 10 es a 13% |
| `baseImponible`    | NUMERIC | Valor de la Base Imponible                                                                                           |
| `tarifa`           | NUMERIC | porcentaje de iva                                                                                                    |
| `valor`            | NUMERIC | Valor del Iva                                                                                                        |

### 6. `pagos`

Array de objetos, cada uno detallando una forma de pago.

| Campo          | Tipo    | Descripción                     |
| :------------- | :------ | :------------------------------ |
| `formaPago`    | STRING  | Forma de Pago                   |
| `total`        | NUMERIC | Total del Pago                  |
| `plazo`        | NUMERIC | Plazo en que se realiza el pago |
| `unidadTiempo` | STRING  |                                 |

### 7. `detalles`

Array de objetos, cada uno representando una línea de ítem del comprobante.

| Campo                    | Tipo    | Descripción                                                                        |
| :----------------------- | :------ | :--------------------------------------------------------------------------------- |
| `codigoInterno`          | STRING  | Codigo Interno                                                                     |
| `codigoPrincipal`        | STRING  | Codigo Principal                                                                   |
| `codigoAuxiliar`         | STRING  | Tipo de Codificacion                                                               |
| `descripcion`            | STRING  | Cantidad del Item                                                                  |
| `cantidad`               | NUMERIC |                                                                                    |
| `precioUnitario`         | NUMERIC | Monto por Linea de Detalle                                                         |
| `descuento`              | NUMERIC |                                                                                    |
| `precioTotalSinImpuesto` | NUMERIC |                                                                                    |
| `impuestos`              | Array   | Array de objetos de impuesto para este ítem (ver estructura en la subsección 7.1). |

#### 7.1. `impuestos` (Anidado dentro de cada objeto de `detalles`)

Estructura de los impuestos aplicados a cada línea de detalle.

| Campo              | Tipo    | Descripción                                                                                                          |
| :----------------- | :------ | :------------------------------------------------------------------------------------------------------------------- |
| `codigo`           | NUMERIC | 2 corresponde a IVA, 3 ES a ICE y 5 corresponde a IRBPNR                                                             |
| `codigoPorcentaje` | NUMERIC | 0 es 0%, 2 es a 12%, 3 es a 14%, 4 es a 15%, 6 corresponde a No Objeto de Impuesto, 7 es excento de iva, 10 es a 13% |
| `baseImponible`    | NUMERIC | Valor de la Base Imponible                                                                                           |
| `tarifa`           | NUMERIC | porcentaje de iva                                                                                                    |
| `valor`            | NUMERIC | Valor del Iva                                                                                                        |

### 8. `infoAdicional`

Array de objetos para información adicional.
s
| Campo | Tipo | Descripción |
| :----------------- | :----- | :------------------------------ |
| `nombre` | STRING | Correo |
| `valor` | STRING | Valor del Correo |
