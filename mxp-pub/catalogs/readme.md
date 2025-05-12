# MAXPOINT PUBLICACION DE VENTAS

## Introducción

El presente documento tiene como objetivo principal listar los distintos catalogos utilizados en el proceso de publicación de ventas

## Formas de pago

Se listan las formas de pago utilizas en el sistema POS

| Código | Nombre                       |
| ------ | ---------------------------- |
| 9      | MULTIMARCA EFECTIVO          |
| 9      | **EFECTIVO**                 |
| 25     | MASTERCARD                   |
| 41     | VISA                         |
| 57     | AMERICAN EXPRESS             |
| 73     | ALIA                         |
| 89     | DINERS CLUB                  |
| 105    | CHEQUES                      |
| 121    | FALTANTE DE CAJA CXC         |
| 175    | RETENCION FUENTE             |
| 189    | CAJA CHICA OTROS             |
| 204    | UBER                         |
| 204    | AGREGADOR                    |
| 204    | GLOVO                        |
| 204    | FIDELIZACION                 |
| 204    | MULTIMARCA                   |
| 204    | PEDIDOSYA                    |
| 204    | RAPPI                        |
| 204    | CREDITO EXTERNO              |
| 204    | CREDITO INTERDPT             |
| 204    | CREDITO INVENTARIO           |
| 204    | EMPLEADO                     |
| 204    | **DE UNA**                   |
| 204    | UBER DIRECT EFECTIVO         |
| 224    | RETENCION IVA                |
| 329    | DEBITO                       |
| 329    | **TARJETAS**                 |
| 543    | DISCOVER                     |
| 1387   | UNION PAY                    |
| 1453   | TARJETA SALDO                |
| 1487   | DISCOVER KUSHKI              |
| 1488   | DINERS KUSHKI                |
| 1489   | DEBIT KUSHKI                 |
| 1490   | MASTERCARD KUSHKI            |
| 1491   | VISA KUSHKI                  |
| 1640   | **DATAFONO**                 |
| 1703   | DEBIT KUSHKI SMART LINK      |
| 1704   | MASTERCARD KUSHKI SMART LINK |
| 1705   | VISA KUSHKI SMART LINK       |
| 1720   | DESCUENTOS                   |
| 1732   | VISA PAYMENTEZ               |
| 1733   | MASTERCARD PAYMENTEZ         |
| 1734   | DEBITO PAYMENTEZ             |
| 1789   | DINERS PAYMENTEZ             |
| 1790   | DISCOVER PAYMENTEZ           |
| 1791   | AMERICAN EXPRESS KUSHKI      |
| 1837   | AMERICAN EXPRESS PAYMENTEZ   |

> **Nota:**  Los códigos son configurables y pueden varíar según la región, país o ambiente.



## Medios de venta

### Medio canal

Clasificación para conocer **dónde o cómo** se realiza la venta de los pedidos.

| **Código** | **Canal** |
| ---------- | --------- |
| 1          | SALÓN     |
| 2          | LLEVAR    |
| 3          | DOMICILIO |
| 4          | DRIVE     |

> **Nota:** Estos valores son configurables y pueden varíar según la región o país.

---

### Medio Menú

Enumera las diferentes opciones de menú disponibles. Así como también, se encuentra las **opciones de plataformas o servicios** en las que se procesan los pedidos, desde aplicaciones externas (Uber, Rappi) hasta plataformas propias (APP, WEB, Kiosko).

| **Código** | **Menú**   |
| ---------- | ---------- |
| 1          | SALÓN      |
| 2          | LLEVAR     |
| 3          | UBER       |
| 4          | PEDIDOS YA |
| 5          | RAPPI      |
| 6          | APP        |
| 7          | PICKUP     |
| 8          | DELIVERY   |
| 9          | WEB        |
| 10         | DRIVE      |
| 11         | Justo      |
| 12         | TicTuk     |
| 13         | Kiosko     |

> **Nota:** Estos valores son configurables y varían segun la región o país

---

### Medio Tipo

Clasifica los medios de venta según su control operativo.

| Código | Tipo      | Descripción                                        |
| ------ | --------- | -------------------------------------------------- |
| 1      | INTERNO   | Operado por la empresa (Ejemplo: Web propia, APP). |
| 2      | AGREGADOR | Plataformas intermediarias como Uber o Rappi.      |
| 3      | EXTERNO   | Medios de terceros sin integración directa.        |

> **Nota:** Estos valores son configurables y varían segun la región o país

---

### Venta Medio

Centraliza información de los canales, menús y tipos, y agrega detalles adicionales como soporte para domicilios o sistemas.

| **Código** | **Medio**   | **Domicilio** |
| ---------- | ----------- | ------------- |
| 1          | Local       | 0             |
| 2          | Uber        | 1             |
| 3          | PedidosYa   | 1             |
| 4          | Llamada     | 1             |
| 5          | Call Center | 1             |
| 6          | Rappi       | 1             |
| 7          | Llevar      | 0             |
| 8          | Drive thru  | 1             |
| 9          | App         | 1             |
| 10         | Justo       | 1             |
| 11         | TicTuk      | 1             |
| 12         | Pickup      | 1             |
| 13         | Web-e       | 1             |
| 14         | Kiosko      | 0             |

**Nota:**  
Esta tabla es **clave** para combinar datos de los medios, añadiendo atributos como:

- Si el medio soporta pedidos a domicilio.
- Su clasificación en términos de tipo.

Ejemplo:

- **Uber** soporta pedidos a domicilio (1).
- **Llevar** no soporta domicilio (0).

---

### 5. **Canal Menu Medio**

Relaciona directamente los canales, menús y medios de venta.

| **Código** | **Canal** | **Menú** | **Medio** | **Sistema** |
| ---------- | --------- | -------- | --------- | ----------- |
| 1          | 1         | 1        | 1         | MaxPoint    |
| 2          | 2         | 2        | 7         | MaxPoint    |
| 3          | 3         | 3        | 2         | Domicilio   |
| 4          | 3         | 4        | 3         | Domicilio   |
| 5          | 3         | 5        | 6         | Domicilio   |
| 6          | 3         | 6        | 9         | Domicilio   |
| 7          | 3         | 7        | 12        | Domicilio   |
| 8          | 3         | 9        | 13        | Domicilio   |
| 9          | 3         | 8        | 4         | Domicilio   |
| 10         | 3         | 8        | 5         | Domicilio   |
| 11         | 3         | 11       | 10        | Domicilio   |
| 12         | 3         | 12       | 11        | Domicilio   |
| 13         | 1         | 13       | 13        | MaxPoint    |

**Detalle:**  
Define la relación entre:

- **Canal**: Lugar o método de venta (Salón, Llevar, etc.).
- **Menú**: Plataforma o servicio utilizado (Uber, Justo, etc.).
- **Medio**: Método operativo (Llamada, Web, etc.).
- **Sistema**: Herramienta que gestiona la relación (MaxPoint, Domicilio, etc.).

> **Nota:** Estos valores son configurables y varían segun la región o país

---

## Ejemplo Práctico de un Registro

### Registro Código 3:

- **Canal**: Domicilio.
- **Menú**: Uber.
- **Medio**: Uber.
- **Sistema**: Domicilio.

**Significado:**  
El pedido se realizó para entrega a domicilio, a través del menú de Uber, utilizando el medio Uber. Todo esto es gestionado por el sistema Domicilio.
