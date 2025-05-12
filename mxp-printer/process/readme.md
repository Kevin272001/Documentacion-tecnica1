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

Los procesos transaccionales MAXPOINT Printer son:
| Código | Nombre |
| ------ | ------------------------------------- |
| TX004 | Para recibir el json de venta |
| TX005 | - |
