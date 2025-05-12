# MAXPOINT opl.fe.build

### Introducción

El microservicio MAXPOINT opl.fe.build es un sistema central en la arquitectura de Maxpoint, responsable de:

Generar claves de acceso únicas según el formato del SRI, asegurando su validez legal para facturas y notas de crédito mediante la gestión dinámica de secuenciales.

Procesar estructuras transaccionales (como el JSON de venta) bajo un flujo **ETL (Extracción, Transformación y Carga)**, integrando lógicas de negocio y validaciones fiscales antes de enviar los datos a servicios dependientes.

---

## Procesos de MAXPOINT opl.fe.build

### 1. Fachada

| Código | Nombre                                                  |
| ------ | ------------------------------------------------------- |
| F002   | Interface que recibe extracción, transformación y carga |

---

### 2. Transformación

| Código | Nombre                         |
| ------ | ------------------------------ |
| T041   | Creación de la clave de acceso |

---

### 3. Transaccional

| Código | Nombre                        |
| ------ | ----------------------------- |
| TX003  | Para recibir el json de venta |
