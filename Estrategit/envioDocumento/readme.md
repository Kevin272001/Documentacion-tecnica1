# Documentación del JSON para la Integración con Estrategit

## Introducción

Este documento describe la estructura y los campos del objeto JSON que se envía al proveedor Estrategit para la autorización de comprobantes electrónicos (facturas y notas de crédito) de KFC.

**Parámetros del Endpoint de Estrategit (Ingreso de Comprobante):**

- `pSuscriptor`: Identificador del suscriptor (Tipo: Number)
- `pToken`: Token de autenticación para el suscriptor (Tipo: String)
- `pEmpresa`: Código de la empresa (RUC) que emite el comprobante (Tipo: String)
- `pEstablecimiento`: Código del establecimiento emisor (Tipo: String)
- `pPuntoEmision`: Código del punto de emisión (Tipo: String)

* `pTipoDocumento`: Tipo de documento electrónico según SRI (Tipo: String). Valores:
  - `"01"`: Factura
  - `"04"`: Nota de Crédito

- `pDocumento`: Documento JSON (cuya estructura se detalla a continuación) codificado en Base64 (Tipo: String)

**Nota Importante sobre `infoTributaria.tipoDoc`:**
Dentro de la sección `infoTributaria` del JSON, el campo `tipoDoc` es fundamental y define el tipo de comprobante electrónico:

- `"01"`: Indica que el documento es una **Factura**.
- `"04"`: Indica que el documento es una **Nota de Crédito**.

## Estructura del JSON (`pDocumento`)

### 1. `infoTributaria` (Objeto)

| Campo                       | Tipo   | Descripción                                                                |
| :-------------------------- | :----- | :------------------------------------------------------------------------- |
| `ambiente`                  | String | Ambiente de procesamiento: `"1"` para Pruebas, `"2"` para Producción.      |
| `razonSocial`               | String | Razón Social del Emisor.                                                   |
| `nombreComercial`           | String | Nombre comercial de la empresa emisora.                                    |
| `ruc`                       | String | Identificación de la empresa                                               |
| `cdgSIISucur`               | String | Numero de sucursal, Establecimiento o prefijo                              |
| `ptoEmi`                    | String | Número del punto de emisión - Ecuador.                                     |
| `direccionEmisor`           | String | Dirección del emisor.                                                      |
| `tipoDoc`                   | String | Código del tipo de documento. **"01" Factura, "04" Nota de Crédito.**      |
| `secuencial`                | String | Número de Folio                                                            |
| `fechaEmision`              | String | Fecha de emisión del documento DD/MM/AAAA.                                 |
| `IdUnicoDocumento`          | String | Identificador único del documento (Clave de Acceso).                       |
| `identificacionCliente`     | String | Identificación del cliente/receptor.                                       |
| `razonSocRecep`             | String | Razón social o nombre del cliente/receptor.                                |
| `contribuyenteEspecial`     | String | Código en caso de ser Contribuyente Especial.                              |
| `obligadoContabilidad`      | String | Indica si el emisor está obligado a llevar contabilidad (`"SI"` o `"NO"`). |
| `direccionReceptor`         | String | Dirección del cliente/receptor.                                            |
| `TipoIdentificacionCliente` | String | Tipo de identificación del cliente/receptor.                               |

### 2. `totales` (Objeto)

| Campo               | Tipo    | Descripción                                      |
| :------------------ | :------ | :----------------------------------------------- |
| `totalSinImpuestos` | Numeric | Total sin incluir impuestos.                     |
| `porcentajeIVA`     | Numeric | Porcentaje de IVA aplicado ( `15` para 15%).     |
| `valorIva`          | Numeric | Monto total del IVA calculado.                   |
| `totalDescuentos`   | Numeric | Total de descuentos aplicados en el documento.   |
| `totalDocumento`    | Numeric | Valor total del documento, incluyendo impuestos. |

### 3. `documentoReferencia` (Objeto)

| Campo                | Tipo    | Descripción                                           |
| :------------------- | :------ | :---------------------------------------------------- |
| `idDocumento`        | String  | Identificador del documento de referencia             |
| `numDocMod`          | String  | Número completo del documento que se modifica.        |
| `valorModificacion`  | Numeric | Valor total de la modificación.                       |
| `fechaEmisionDocMod` | String  | Fecha de emisión del documento que se modifica.       |
| `valor`              | Numeric | Valor del documento de referencia.                    |
| `nroLinRef`          | String  | Número de línea específica del documento referenciado |
| `codigoDocMod`       | String  | Código del tipo de documento modificado.              |
| `motivo`             | String  | Motivo de la modificación o anulación.                |

### 4. `descuentosDocumento` (Array)

### 5. `propina` (Numeric)

| Campo     | Tipo    | Descripción                            |
| :-------- | :------ | :------------------------------------- |
| `propina` | Numeric | Valor que le corresponde a la propina. |

### 6. `moneda` (String)

| Campo    | Tipo   | Descripción                         |
| :------- | :----- | :---------------------------------- |
| `moneda` | String | Moneda del documento (Ej: `"USD"`). |

### 7. `impuestos` (Array de Objetos)

| Campo                | Tipo    | Descripción                                               |
| :------------------- | :------ | :-------------------------------------------------------- |
| `codigo`             | String  | Código del impuesto (`"2"` para IVA).                     |
| `codigoPorcentaje`   | String  | Código del porcentaje del impuesto ( `"4"` para IVA 15%). |
| `baseImponible`      | Numeric | Valor base sobre el cual se calcula el impuesto.          |
| `descuentoAdicional` | Numeric | Descuento adicional aplicado a este impuesto específico.  |
| `tarifa`             | Numeric | Porcentaje de la tarifa del impuesto ( `15` para 15%).    |
| `valor`              | Numeric | Valor calculado del impuesto.                             |

### 8. `pagos` (Array de Objetos)

| Campo          | Tipo    | Descripción                                    |
| :------------- | :------ | :--------------------------------------------- |
| `codPago`      | String  | Código de la forma de pago SRI.                |
| `totalPago`    | Numeric | Total pagado con esta forma de pago.           |
| `plazoPago`    | Numeric | Plazo en días para el pago (si aplica).        |
| `unidadTiempo` | String  | Unidad de tiempo para el plazo (Ej: `"DIAS"`). |
| `formaPago`    | String  | Código de la forma de pago SRI                 |

### 9. `detalles` (Array de Objetos)

| Campo                    | Tipo    | Descripción                                  |
| :----------------------- | :------ | :------------------------------------------- |
| `codigoInterno`          | String  | Código interno del producto/servicio.        |
| `codigoPrincipal`        | String  | Código principal del producto/servicio.      |
| `codigoAuxiliar`         | String  | Código auxiliar del producto/servicio.       |
| `descripcion`            | String  | Descripción del producto/servicio.           |
| `cantidad`               | Numeric | Cantidad del ítem.                           |
| `precioUnitario`         | Numeric | Precio unitario del ítem.                    |
| `descuento`              | Numeric | Descuento aplicado a este ítem.              |
| `precioTotalSinImpuesto` | Numeric | Precio total del ítem sin incluir impuestos. |
| `impuestos`              | Array   | Array de objetos de impuesto para este ítem  |

#### 9.1. `impuestos` (Anidado dentro de cada objeto de `detalles`)

| Campo                | Tipo    | Descripción                                                     |
| :------------------- | :------ | :-------------------------------------------------------------- |
| `codigo`             | String  | Código del impuesto ( `"2"` para IVA).                          |
| `codigoPorcentaje`   | String  | Código del porcentaje del impuesto ( `"4"` para IVA 15%).       |
| `baseImponible`      | Numeric | Valor base sobre el cual se calcula el impuesto para este ítem. |
| `descuentoAdicional` | Numeric | Descuento adicional específico para el impuesto de este ítem.   |
| `tarifa`             | Numeric | Porcentaje de la tarifa del impuesto (Ej: `15`).                |
| `valor`              | Numeric | Valor calculado del impuesto para este ítem.                    |

### 10. `infoAdicional` (Array)

Array de objetos, cada uno representando un campo de información adicional. (El JSON de ejemplo lo muestra vacío `[]`).

_Si se utilizara, cada objeto contendría:_

- `nombre` (String): "Correo".
- `valor` (String): "Valor del Correo"
