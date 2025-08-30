# MAXPOINT Printer

### Introducción

Los procesos ejecutados por MAXPOINT Printer siguen el enfoque ETL (Extracción, Transformación y Carga), lo que garantiza que la información, proveniente de diversas fuentes, sea recopilada, estandarizada para su carga al servicio de impresion de los diferentes documentos

---

## Procesos de mxpV2.api.printer

### 1. Fachada

Las fachadas en MAXPOINT Printer son:
| Código | Nombre |
| ------ | ------------------------------------------------------------------- |
| F003 | Interface que recibe extracción, transformación y carga |
| F004 | Interface que recibe un transaccional, extracción, transformación y carga |

---

### 3. Transformación

Los procesos de _Transformación_ en MAXPOINT Printer son los siguientes:
| Código | Nombre |
| ------ | --------------------------------------------------- |
| T042 | FACTURA |
| T043 | ORDEN_PEDIDO |
| T044 | NOTA_CREDITO |
| T045 | PROMOCIONES |
| T046 | CUPON |
| T047 | DESASIGNADO_CAJERO |
| T048 | ARQUEO |
| T049 | CAJA_CHICA |
| T050 | CORTE_XN |
| T051 | DESASIGNADO_CAJERO_IDEN |
| T052 | FIN_DE_DIA |
| T053 | RETIRO_FONDO_ASIGNADO |
| T054 | VOUCHER_NO_APROBADO |
| T055 | FALTANTE_CXC |
| T056 | RETIRO_EFECTIVO |
| T057 | RETIROS_FORMASTPAGO |
| T058 | VOUCHER_APROBADO (Clientes y Comercio) |
| T059 | VOUCHER_ANULACION (Clientes y Comercio) |
| T060 | VOUCHER_CANCELADO_NO_APROBADO (Clientes y Comercio) |

---

### 4. Transaccional

Los procesos transaccionales encapsulan la lógica de negocio para el procesamiento de transacciones, gestionando el flujo de datos desde la recepción de la solicitud hasta la interacción con servicios externos y la respuesta final, todo ello de manera desacoplada y testeable.
Los procesos transaccionales de MXP Printer son:

| Código | Documentos                                                                              | Descripción                                               |
| ------ | --------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| TX004  | Factura, Nota de credito, Orden pedido                                                  | Documentos generados luego de generar una orden de pedido |
| TX005  | VOUCHER_APROBADO, VOUCHER_NO_APROBADO, VOUCHER_CANCELADO_NO_APROBADO, VOUCHER_ANULACION | Documentos de pago con tarjeta                            |
| TX007  | RETIRO_EFECTIVO, DESASIGNADO_CAJERO_DEN                                                 | Documentos administrativos generados al finalizar turno.  |
| TX008  | RETIROS_FORMASPAGO                                                                      | Documentos administrativos generados al finalizar turno.  |
| TX009  | RETIRO_FONDO_ASIGNADO                                                                   | Documentos administrativos generados al finalizar turno.  |
| TX010  | CAJA_CHICA, FALTANTE_CXC                                                                | Documentos administrativos generados al finalizar el día. |
| TX011  | FIN_DE_DIA, DESASIGNAR_CAJERO, REPORTE_X, ARQUEO_CAJA                                   | Documentos administrativos generados al finalizar el día. |
