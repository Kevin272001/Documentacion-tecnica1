# MXP FACTURACIÓN ELECTRÓNICA - ELABORACIÓN

## Generación de secuenciales para la Factura y Nota de crédito

### Introducción

Este documento describe el mecanismo para la generación de números de comprobante para facturas y notas de crédito. El objetivo principal es garantizar que cada comprobante generado sea único por tipo de documento y punto de emisión, cumpliendo con las normativas del SRI.

### Número de comprobante

- El número de comprobante debe ser generado para los documentos factura y nota de crédito.
- Debe mantener su propia secuencia numérica independiente por tipo de documento y tipo de documento.
- El número de comprobante debe estar formado por los siguientes campos:

  | Campo              | Descrpción                                          | Ejemplo   |
  | ------------------ | --------------------------------------------------- | --------- |
  | código restaurante | Número de serie del restaurante asignado por el SRI | 005       |
  | punto emisión      | Código numerico que identifica al punto de emisión  | 052       |
  | secuencial         | serie numérica compuesta por 9 dígitos              | 000000044 |

  > **Formato del número de comprobante=** `005-052-000000044`

### Número de Factura

- Se debe asignar un número de factura único por restaurante.
- El número de factura debe estar compuesta por los siguientes campos.

  | Campo              | Descrpción                                   | Ejemplo   |
  | ------------------ | -------------------------------------------- | --------- |
  | código restaurante | Código interno que identifica al restaurante | K026      |
  | sigla documento    | Factura = F                                  | F         |
  | secuencial         | Número de secuencia asignado para la factura | 000000044 |

  > **Formato del número de Factura=** `K026F000000044`
