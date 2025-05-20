# MXPV2 INTEGRATION PUB FE

## Introducción

En este apartado se presentan los catálogos utilizados en los procesos de facturación electrónica, así como aquellos requeridos para la autorización ante el Servicio de Rentas Internas (SRI) de Ecuador. Estos catálogos incluyen información relevante sobre empresas, tipos de documentos, contribuyentes, resoluciones y demás datos necesarios para cumplir con la normativa vigente en materia de emisión y control de comprobantes electrónicos.

### 1. Tipos de documentos

A continuación se detallan los principales tipos de documentos electrónicos que deben ser autorizados por el SRI en los procesos de facturación electrónica en Ecuador:

| Código | Documento       |
| ------ | --------------- |
| 01     | Factura         |
| 04     | Nota de Crédito |

### 2. Códigos de Impuestos

Se detalla a continuación los códigos de los impuestos vigentes en el SRI.

| Código | Impuesto                                                            |
| ------ | ------------------------------------------------------------------- |
| 2      | IVA (Impuesto al Valor Agregado)                                    |
| 3      | ICE (Impuesto a los Consumos Especiales)                            |
| 5      | IRBPNR (Impuesto Redimible a las Botellas Plásticas no Retornables) |

### 3. Códigos de la tarifa del IVA

Se enlista a continuación los códigos de las tarifas de los impuestos vigentes en el SRI:

| Código | Porcentaje de IVA     |
| ------ | --------------------- |
| 0      | 0%                    |
| 2      | 12%                   |
| 3      | 14%                   |
| 4      | 15%                   |
| 5      | 5%                    |
| 6      | No Objeto de Impuesto |
| 7      | Exento de IVA         |
| 8      | IVA diferenciado      |
| 10     | 13%                   |

### 4. Tipo de ididentificación

Los tipos de identificación establecidos por el SRI son:

| Código | Identificación              |
| ------ | --------------------------- |
| 04     | RUC                         |
| 05     | Cédula                      |
| 06     | Pasaporte                   |
| 07     | Venta a Consumidor Final*  |
| 08     | Identificación del exterior |

### 4. Formas de pago

Las formas de pago se encuentran identificadas por un código específico asignado por el SRI, lo que permite su correcta identificación y registro en los comprobantes electrónicos. Es importante seleccionar el código adecuado según el método utilizado en cada transacción, ya que esto garantiza la validez fiscal del comprobante y el cumplimiento de la normativa vigente.

| Código | Formas de pago                               |
| ------ | -------------------------------------------- |
| 01     | SIN UTILIZACIÓN DEL SISTEMA FINANCIERO       |
| 15     | COMPENSACIÓN DE DEUDAS                       |
| 16     | TARJETA DE DÉBITO                            |
| 17     | DINERO ELECTRÓNICO                           |
| 18     | TARJETA PREPAGO                              |
| 19     | TARJETA DE CRÉDITO                           |
| 20     | OTROS CON UTILIZACIÓN DEL SISTEMA FINANCIERO |
| 21     | ENDOSO DE TÍTULOS                            |

### 5. Empresas

Las empresas vigentes de Ecuador que abarca el proyecto MaxPoint v2.0 son aquellas que participan activamente en los procesos de facturación electrónica y cumplen con los requisitos establecidos por el Servicio de Rentas Internas (SRI).

A continuación, se presenta una tabla con información detallada de cada empresa, incluyendo su código interno, número de RUC, nombre comercial, país de operación, dirección fiscal, razón social, teléfono de contacto, tipo de contribuyente, número y fecha de resolución de autorización, así como la obligación de llevar contabilidad. Esta información nos permitirá identificar las obligaciones tributarias que debe cumplir.

| Código | RUC           | Nombre                                   | País    | Dirección                                               | Razón social                                                      | Teléfono | Tipo contribuyente | Resolución | Fecha resolución      | Obligado a llevar contabilidad |
| ------ | ------------- | ---------------------------------------- | ------- | ------------------------------------------------------- | ----------------------------------------------------------------- | -------- | ------------------ | ---------- | --------------------- | ------------------------------ |
| 1      | 1792072018001 | DELI INTERNACIONAL S.A.                  | Ecuador | PICHINCHA / QUITO / INAQUITO / COREA 126 Y AV. AMAZONAS | DELI INTERNACIONAL S.A.                                           | 3955400  | ESPECIAL           | 1308       | 2005-01-01 00:00:00.0 | SI                             |
| 2      | 1792351057001 | EMBUTSER S.A.                            | Ecuador | COREA 126 Y AV AMAZONAS                                 | EMBUTSER S.A.                                                     | 3955400  | ESPECIAL           | 615        | 2013-10-02 19:07:00.0 | SI                             |
| 3      | 1791415132001 | INT FOOD SERVICES CORP SA                | Ecuador | PICHINCHA / QUITO / INAQUITO / COREA 126 Y AV. AMAZONAS | INT FOOD SERVICES CORP SA                                         | 3955400  | ESPECIAL           | 155        | 2009-03-26 00:00:00.0 | SI                             |
| 4      | 1792141486001 | PROMOTORA ECUATORIANA DE CAFE DE COLOMBI | Ecuador | PICHINCHA / QUITO / INAQUITO / COREA 126 Y AV. AMAZONAS | PROMOTORA ECUATORIANA DE CAFE DE COLOMBIA S.A. PROCAFECOL ECUADOR | 3955400  | ESPECIAL           | 826        | -                     | SI                             |
| 5      | 1792049504001 | SHEMLON SA                               | Ecuador | PICHINCHA / QUITO / INAQUITO / COREA 126 Y AV. AMAZONAS | SHEMLON SA                                                        | 3955400  | ESPECIAL           | 214        | -                     | SI                             |
| 6      | 1792025435001 | PRODUCCIONES Y EVENTOS NOVOEVENTOS S.A.  | Ecuador | PICHINCHA / QUITO / INAQUITO / COREA 126 Y AV. AMAZONAS | PRODUCCIONES Y EVENTOS NOVOEVENTOS S.A.                           | 2449999  | -                  | -          | -                     | SI                             |
| 7      | 1792071984001 | SHEMLON S.A.                             | Ecuador | PICHINCHA / QUITO / INAQUITO / COREA 126 Y AV. AMAZONAS | SHEMLON S.A.                                                      | 2449999  | ESPECIAL           | 214        | -                     | SI                             |

### 6. Cadenas

Las cadenas representan agrupaciones de marcas comerciales que operan bajo una misma empresa. Cada cadena está identificada por un ID único y se asocia a una empresa específica.

La siguiente tabla muestra el listado de cadenas registradas en MXP Legacy junto con su empresa asociada y el nombre comercial correspondiente.

| ID Cadena | Empresa                                  | Cadena                     | Nombre Comercial de la Cadena |
| --------- | ---------------------------------------- | -------------------------- | ----------------------------- |
| 9         | INT FOOD SERVICES CORP SA                | GUS                        | GUS                           |
| 10        | INT FOOD SERVICES CORP SA                | KENTUCKY FRIED CHICKEN     | KENTUCKY FRIED CHICKEN        |
| 11        | INT FOOD SERVICES CORP SA                | HELADERIAS KFC             | KFC                           |
| 1         | DELI INTERNACIONAL S.A.                  | AMERICAN DELI FULL         | AMERICAN DELI                 |
| 2         | DELI INTERNACIONAL S.A.                  | AMERICAN DELI PATIOS       | AMERICAN DELI                 |
| 3         | DELI INTERNACIONAL S.A.                  | BASKIN ROBBINS             | BASKIN ROBBINS                |
| 4         | DELI INTERNACIONAL S.A.                  | CAFE DUPORT                | CAFE DUPORT                   |
| 8         | DELI INTERNACIONAL S.A.                  | EL ESPAÑOL                 | EL ESPAÑOL                    |
| 16        | DELI INTERNACIONAL S.A.                  | TROPI BURGER               | TROPI BURGER                  |
| 18        | DELI INTERNACIONAL S.A.                  | ARRECIFE                   | AMERICAN DELI                 |
| 22        | DELI INTERNACIONAL S.A.                  | IL CAPPO                   | IL CAPPO                      |
| 23        | DELI INTERNACIONAL S.A.                  | CAFE ASTORIA               | CAFE ASTORIA                  |
| 35        | DELI INTERNACIONAL S.A.                  | FEDERER                    | FEDERER                       |
| 36        | DELI INTERNACIONAL S.A.                  | BASKIN ROBBINS 1           | BASKIN ROBBINS                |
| 37        | DELI INTERNACIONAL S.A.                  | CINNABON                   | CINNABON                      |
| 27        | DELI INTERNACIONAL S.A.                  | EL ESPAÑOL YACHAY          | EL ESPAÑOL                    |
| 28        | DELI INTERNACIONAL S.A.                  | DOLCE INCONTRO             | DOLCE INCONTRO                |
| 5         | SHEMLON SA                               | CAJUN                      | NULL                          |
| 14        | SHEMLON SA                               | MENESTRAS DEL NEGRO        | MENESTRAS DEL NEGRO           |
| 25        | SHEMLON SA                               | CASA RES                   | NULL                          |
| 26        | SHEMLON S.A.                             | MENESTRAS DEL NEGRO YACHAY | NULL                          |
| 7         | EMBUTSER S.A.                            | EMBUTSER                   | EMBUTSER S.A.                 |
| 12        | PROMOTORA ECUATORIANA DE CAFE DE COLOMBI | JUAN VALDEZ                | JUAN VALDEZ                   |
| 34        | PRODUCCIONES Y EVENTOS NOVOEVENTOS S.A.  | IL CAPPO N                 | IL CAPPO N                    |
| 38        | PRODUCCIONES Y EVENTOS NOVOEVENTOS S.A.  | NOVOENVENTO                | NOVOEVENTO                    |
