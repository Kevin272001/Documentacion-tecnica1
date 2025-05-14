# Documentación del JSON para la Integración con Estrategit

## Introducción

Este documento describe la estructura y los campos del objeto JSON que se envía al proveedor Estrategit para la autorización de comprobantes electrónicos (facturas y notas de crédito) de Ecuador.

**Parámetros del Endpoint de Estrategit (Ingreso de Comprobante):**

1. `pSuscriptor`: Identificador del suscriptor (Tipo: Number)
1. `pToken`: Token de autenticación para el suscriptor (Tipo: String)
1.  `pTipoDocumento`: Tipo de documento electrónico según SRI (Tipo: String). Valores:
    - `"01"`: Factura
    - `"04"`: Nota de Crédito
1. `pPaisOrigen`: Abreviatura de país que realiza la petición Ecuador="EC",
1. `pDocumento`: Documento JSON codificado en Base64 (Tipo: String). [Estructura del JSON](#estructura-del-json-pdocumento)



## Estructura del JSON (`pDocumento`)
> **Nota:**
> Dentro de la sección `infoTributaria` del JSON, el campo `tipoDoc` es fundamental y define el tipo de comprobante electrónico:
> - `"01"`: Indica que el documento es una **Factura**.
> - `"04"`: Indica que el documento es una **Nota de Crédito**.

### 1. `infoTributaria` (Objeto)

| Campo                       | Tipo   | Descripción                                                                                | Aplica a                  |
| :-------------------------- | :----- | :----------------------------------------------------------------------------------------- | ------------------------- |
| `ambiente`                  | String | Ambiente de procesamiento: `"1"` para Pruebas, `"2"` para Producción.                      | Factura y Nota de crédito |
| `razonSocial`               | String | Razón Social del Emisor.                                                                   |Factura y Nota de crédito |
| `nombreComercial`           | String | Nombre comercial de la empresa emisora.                                                    |Factura y Nota de crédito |
| `ruc`                       | String | Identificación de la empresa                                                               |Factura y Nota de crédito |
| `cdgSIISucur`               | String | Numero de sucursal, Establecimiento o prefijo                                              |Factura y Nota de crédito |
| `ptoEmi`                    | String | Número del punto de emisión - Ecuador.                                                     |Factura y Nota de crédito |
| `direccionEmisor`           | String | Dirección del emisor.                                                                      |Factura y Nota de crédito |
| `tipoDoc`                   | String | Código del tipo de documento. **"01" Factura, "04" Nota de Crédito.**                      |Factura y Nota de crédito |
| `secuencial`                | String | Número de comprobante [secuenciales](../../../../mxp-feBuild/secuenciales/requiriments.md) |Factura y Nota de crédito |
| `fechaEmision`              | String | Fecha de emisión del documento DD/MM/AAAA.                                                 |Factura y Nota de crédito |
| `IdUnicoDocumento`          | String | Identificador único del documento (Clave de Acceso).                                       |Factura y Nota de crédito |
| `identificacionCliente`     | String | Identificación del cliente/receptor.                                                       |Factura y Nota de crédito |
| `razonSocRecep`             | String | Razón social o nombre del cliente/receptor.                                                |Factura y Nota de crédito |
| `contribuyenteEspecial`     | String | Código en caso de que el emisor sea Contribuyente Especial.                                |Factura y Nota de crédito |
| `obligadoContabilidad`      | String | Indica si el emisor está obligado a llevar contabilidad (`"SI"` o `"NO"`).                 |Factura y Nota de crédito |
| `direccionReceptor`         | String | Dirección del cliente/receptor.                                                            |Factura y Nota de crédito |
| `TipoIdentificacionCliente` | String | Tipo de identificación del cliente/receptor.                                               |Factura y Nota de crédito |

### 2. `totales` (Objeto)

| Campo               | Tipo    | Descripción                                      | Aplica a |
| :------------------ | :------ | :----------------------------------------------- |-- |
| `totalSinImpuestos` | Numeric | Total sin incluir impuestos.                     |Factura y Nota de crédito |
| `porcentajeIVA`     | Numeric | Porcentaje de IVA aplicado ( `15` para 15%).     |Factura y Nota de crédito |
| `valorIva`          | Numeric | Monto total del IVA calculado.                   |Factura y Nota de crédito |
| `totalDescuentos`   | Numeric | Total de descuentos aplicados en el documento.   |Factura y Nota de crédito |
| `totalDocumento`    | Numeric | Valor total del documento, incluyendo impuestos. |Factura y Nota de crédito |

### 3. `documentoReferencia` (Objeto)

El objeto `documentoReferencia` se utiliza únicamente cuando el tipo de documento es una Nota de Crédito (`tipoDoc = "04"`). En el caso de Facturas (`tipoDoc = "01"`), este objeto debe enviarse vacío (`{}`).

| Campo                | Tipo    | Descripción                                           |Aplica a |
| :------------------- | :------ | :---------------------------------------------------- | --- |
| `idDocumento`        | String  | Identificador del documento de referencia             | Nota de crédito |
| `numDocMod`          | String  | Número completo del documento que se modifica.        | Nota de crédito |
| `valorModificacion`  | Numeric | Valor total de la modificación.                       | Nota de crédito |
| `fechaEmisionDocMod` | String  | Fecha de emisión del documento que se modifica.       | Nota de crédito |
| `valor`              | Numeric | Valor del documento de referencia.                    | Nota de crédito |
| `nroLinRef`          | String  | Número de línea específica del documento referenciado | Nota de crédito |
| `codigoDocMod`       | String  | Código del tipo de documento modificado.              | Nota de crédito |
| `motivo`             | String  | Motivo de la modificación o anulación.                | Nota de crédito |

### 4. `descuentosDocumento` (Array)

Campo obligatorio que se debe enviar en la factura y nota de crédito en vacío cuando no se tenga datos.

### 5. `propina` (Numeric)

| Campo     | Tipo    | Descripción                            | Aplica a |
| :-------- | :------ | :------------------------------------- | --- |
| `propina` | Numeric | Valor que le corresponde a la propina. | Factura y Nota de crédito |

### 6. `moneda` (String)

| Campo    | Tipo   | Descripción                         | Aplica a |
| :------- | :----- | :---------------------------------- | -- |
| `moneda` | String | Moneda del documento (Ej: `"USD"`). | Factura y Nota de crédito |

### 7. `impuestos` (Array de Objetos)

| Campo                | Tipo    | Descripción                                                                           | Aplica a |
| :------------------- | :------ | :------------------------------------------------------------------------------------ | -- |
| `codigo`             | String  | [Código del impuesto](../../catalogs/readme.md) (`"2"` para IVA).                     |Factura y Nota de crédito |
| `codigoPorcentaje`   | String  | [Código del porcentaje del impuesto](../../catalogs/readme.md) ( `"4"` para IVA 15%). |Factura y Nota de crédito |
| `baseImponible`      | Numeric | Valor base sobre el cual se calcula el impuesto.                                      |Factura y Nota de crédito |
| `descuentoAdicional` | Numeric | Descuento adicional aplicado a este impuesto específico.                              |Factura y Nota de crédito |
| `tarifa`             | Numeric | Porcentaje de la tarifa del impuesto ( `15` para 15%).                                |Factura y Nota de crédito |
| `valor`              | Numeric | Valor calculado del impuesto.                                                         |Factura y Nota de crédito |

### 8. `pagos` (Array de Objetos)

| Campo          | Tipo    | Descripción                                                | Aplica a |
| :------------- | :------ | :--------------------------------------------------------- |--- |
| `codPago`      | String  | [Código de la forma de pago SRI](../../catalogs/readme.md) |Factura y Nota de crédito |
| `totalPago`    | Numeric | Total pagado con esta forma de pago.                       |Factura y Nota de crédito |
| `plazoPago`    | Numeric | Plazo en días para el pago (si aplica).                    |Factura y Nota de crédito |
| `unidadTiempo` | String  | Unidad de tiempo para el plazo (Ej: `"DIAS"`).             |Factura y Nota de crédito |
| `formaPago`    | String  | [Código de la forma de pago SRI](../../catalogs/readme.md) |Factura y Nota de crédito |

### 9. `detalles` (Array de Objetos)

| Campo                    | Tipo    | Descripción                                  | Apica a |
| :----------------------- | :------ | :------------------------------------------- | --- |
| `codigoInterno`          | String  | Código interno del producto/servicio.        |Factura y Nota de crédito |
| `codigoPrincipal`        | String  | Código principal del producto/servicio.      |Factura y Nota de crédito |
| `codigoAuxiliar`         | String  | Código auxiliar del producto/servicio.       |Factura y Nota de crédito |
| `descripcion`            | String  | Descripción del producto/servicio.           |Factura y Nota de crédito |
| `cantidad`               | Numeric | Cantidad del ítem.                           |Factura y Nota de crédito |
| `precioUnitario`         | Numeric | Precio unitario del ítem.                    |Factura y Nota de crédito |
| `descuento`              | Numeric | Descuento aplicado a este ítem.              |Factura y Nota de crédito |
| `precioTotalSinImpuesto` | Numeric | Precio total del ítem sin incluir impuestos. |Factura y Nota de crédito |
| `impuestos`              | Array   | Array de objetos [revisar ítem 9.1](#91-impuestos-anidado-dentro-de-cada-objeto-de-detalles)  |Factura y Nota de crédito |

#### 9.1. `impuestos` (Anidado dentro de cada objeto de `detalles`)

| Campo                | Tipo    | Descripción                                                     | Aplica a |
| :------------------- | :------ | :-------------------------------------------------------------- | -- |
| `codigo`             | String  | Código del impuesto ( `"2"` para IVA).                          |Factura y Nota de crédito |
| `codigoPorcentaje`   | String  | Código del porcentaje del impuesto ( `"4"` para IVA 15%).       |Factura y Nota de crédito |
| `baseImponible`      | Numeric | Valor base sobre el cual se calcula el impuesto para este ítem. |Factura y Nota de crédito |
| `descuentoAdicional` | Numeric | Descuento adicional específico para el impuesto de este ítem.   |Factura y Nota de crédito |
| `tarifa`             | Numeric | Porcentaje de la tarifa del impuesto (Ej: `15`).                |Factura y Nota de crédito |
| `valor`              | Numeric | Valor calculado del impuesto para este ítem.                    |Factura y Nota de crédito |

### 10. `infoAdicional` (Array)

Array de objetos, cada uno representando un campo de información adicional en relacación a Fidelización. Se debe enviar de forma obligatoria para Factura y Nota de crédito, en caso de no tener información se debe enviar en vacio. 

### 11 `reembolsos` (Array)

Array de objetos que se debe enviar en vacio para Factura y Nota de crédito cuando no existen datos.

### 12 `compensaciones` (Array)

Array de objetos que se debe enviar en vacio para Factura y Nota de crédito | cuando no existen datos.
