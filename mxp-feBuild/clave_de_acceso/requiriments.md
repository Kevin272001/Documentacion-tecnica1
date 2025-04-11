# MXP FACTURACIÓN ELECTRÓNICA - ELABORACIÓN 

##  Generación de la clave de acceso

## 1. Introducción

El objetivo principal es generar la clave de acceso para facturas y notas de crédito, conforme a los campos establecidos por el SRI, garantizando así el cumplimiento de los estándares requeridos para un documento tributario válido.

## Requisitos funcionales

1. La clave de acceso debe ser generada cuando la trasancción corresponde al país Ecuador.
1. Se debe generar una clave de acceso para los documentos de tipo [factura y nota de crédito](/mxp-feBuild//catalog/readme.md) .
1. Debe estar formada por 49 caracteres numéricos sin espacios como lo establece el SRI.
1. La clave de acceso debe estar estructurado con los siguientes campos

## Estructura de la clave de acceso

| Posición | Campo                  | Longuitud | Descripción                                                                                                                                                                                                                                                                                                                   |
| -------- | ---------------------- | --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1        | Fecha de emisión:      | 8         | Es la fecha de emisión de la factura. La misma que esta formada por día, mes y año.                                                                                                                                                                                                                                           |
| 2        | Tipo comprobante       | 2         | Código del tipo de comprobante. Los tipos de comprobante son: Factura=01 y Nota de crédito=04                                                                                                                                                                                                                                 |
| 3        | Número de RUC          | 13        | El Registro Único de Contribuyentes (RUC) de la empresa.                                                                                                                                                                                                                                                                      |
| 4        | Tipo de ambiente       | 1         | Código que identifica ambientes de prueba=1 o producción=2.                                                                                                                                                                                                                                                                   |
| 5        | Serie                  | 6         | Esta formado por el campo serie del restaurante, que identifica el establecimiento más el número que es configurado en cada estación (serie_restaurante +est_punto_emision).                                                                                                                                                  |
| 6        | Número del comprobante | 9         | Número de factura generado en el sistema.                                                                                                                                                                                                                                                                                     |
| 7        | Código numérico        | 8         | Valor fijo incluido en todas las claves de acceso. Es un número generado aleatoriamente por el sistema, es utilizado para obtener el dígito verificador (41261533).                                                                                                                                                           |
| 8        | Tipo de emisión        | 1         | Código del tipo de emisión. Los tipos de emisión son: Emisión normal=1, Emisión por indisponibilidad del sistema=2                                                                                                                                                                                                            |
| 9        | Dígito verificador     | 1         | Calculado en base a los 48 dígitos anteriores, mediante un método denominado “Módulo 11”. Cuando el resultado del dígito verificador obtenido sea igual a once (11), el dígito verificador será el cero (0) y cuando el resultado del dígito verificador obtenido sea igual a diez 10, el dígito verificador será el uno (1). |

### Ejemplos de clave de acceso

`0802202501179207201800121910520001113294126153315`

1. `08022025`: Fecha
1. `01`: Tipo comprobante
1. `1792072018001`: Número de RUC
1. `2`: Tipo ambiente
1. `191052`: Serie
1. `000111329`: Número de factura
1. `41261533`: Código numérico
1. `1`: Tipo de emisión
1. `5`: Dígito verificador (módulo 11)

## Requisitos no funcionales

- El sistema debe estar disponible al menos el 99.5% del tiempo para garantizar el procesamiento de facturas.
- El tiempo de procesamiento por petición no debe exceder 50 ms.

## Códigos establecidos por el SRI

### Tipo de emisión

| Tipo de emisión | Código | Requisito   |
| --------------- | ------ | ----------- |
| Emisión normal  | 1      | Obligatorio |

### Tipo de documento

| Nombre documento | Código | Requisito   |
| ---------------- | ------ | ----------- |
| Factura          | 01     | Obligatorio |
| Nota de crédito  | 04     | Obligatorio |

### Tipo de ambiente

| Nombre documento | Código | Requisito   |
| ---------------- | ------ | ----------- |
| Pruebas          | 1      | Obligatorio |
| Producción       | 2      | Obligatorio |
