# MXPV2 INTEGRATION SYNC

### Introducción

mxpv2.integration.sync es un microservicio encargado de gestionar procesos relacionados con la integración y sincronización de datos dentro del ecosistema de servicios. Su rol es clave para asegurar que los datos transformados sean correctamente recibidos por las interfaces de fachada correspondientes. Este microservicio forma parte esencial del flujo ETL (Extracción, Transformación y Carga), permitiendo la correcta estructuración, clasificación y disponibilidad de la información procesada.

Dentro de este servicio se ejecutan transformaciones especializadas y se integran con interfaces fachada que consolidan las operaciones para otros sistemas consumidores.

## Procesos de mxpv2.integration.sync

### 1. Fachada

Las fachadas en mxpv2.integration.sync son:

| Código | Nombre                                                  |
| ------ | ------------------------------------------------------- |
| F008   | Interface que recibe extracción, transformación y carga |

### 3. Transformación

Los procesos de _Transformación_ en mxpv2.integration.sync son:

| Código | Nombre                              |
| ------ | ----------------------------------- |
| T080   | Transformación de build information |
