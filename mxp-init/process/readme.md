# MAXPOINT INIT

### Introducción

Maxpoint Init es uno de los integradores clave en el proceso de sincronización de datos. Su función principal es gestionar los procesos iniciales de configuración y carga de información relacionada con la empresa, franquicias,productos,menús, preguntas sugeridas, restricción de horarios y upselling, asegurando que los datos estén correctamente estructurados desde el inicio de las operaciones. Esto permite establecer una base sólida que facilita el correcto funcionamiento en flujos posterios.

Los procesos ejecutados por Maxpoint Init siguen el enfoque ETL (Extracción, Transformación y Carga), lo que garantiza que la información, proveniente de diversas fuentes, sea recopilada, homologada, estandarizada y finalmente cargada en los servicios correspondientes, asegurando consistencia, calidad y disponibilidad.

## Procesos de mxp Init

### 1. Fachada

Las fachadas en maxpoint init son:
| Código | Nombre |
| ------ | ----------------------------------------- |
| F100 | Interface que recibe extracción, transaformación y carga |

### 2. Extracción

Los procesos de _Extracción_ en maxpoint init son:
| Código | Nombre |
| ------ | ---------|
| E001 | Extracción de productos |

### 3. Transformación

Los procesos de _Transformación_ en maxpoint init son:

| Código | Nombre                                                       |
| ------ | ------------------------------------------------------------ |
| T001   | Propagación de plus                                          |
| T002   | Propagación de menús                                         |
| T003   | Propagación de preguntas sugeridas                           |
| T004   | Propagación de upselling                                     |
| T005   | Propagación de restricciones                                 |
| T006   | Filtros para la T010 hasta T031                              |
| T007   | Filtros para la T032                                         |
| T008   | Filtros para la T033 hasta T039                              |
| T009   | Filtros para la T040                                         |
| T010   | Catálogo usuario admin                                       |
| T011   | Catálogo de impuestos                                        |
| T012   | Catálogo de moneda                                           |
| T013   | Catálogo de país                                             |
| T014   | Catálogo tipo de plu                                         |
| T015   | Catálogo de provincias por país                              |
| T016   | Catálogo de ciudades por pais                                |
| T017   | Catálogo de cadenas                                          |
| T018   | Catálogo de cadenas por restaurante                          |
| T019   | Catálogo configuración de cadenas                            |
| T020   | Catálogo clasificación por cadena                            |
| T021   | Catálogo departamentos por cadena                            |
| T022   | Catálogo medios de integración por cadena                    |
| T023   | Catálogo categoría de precios                                |
| T024   | Catálogo dispositivos de imagen plu                          |
| T025   | Catálogo estados de categoria de precios                     |
| T026   | Catálogo estados de plu                                      |
| T027   | Catálogo tipo de pregunta                                    |
| T028   | Catálogo dispositivos de imagen menú                         |
| T029   | Catálogo estados de menú                                     |
| T030   | Catálogo estados de preguntas sugeridas                      |
| T031   | Transacción categoría de menú                                |
| T032   | Transaccion categoria de menu imagen                         |
| T033   | Transformación de clasificación                              |
| T034   | Transformación de mitad integración                          |
| T035   | Transformar categoria imagen para cadena                     |
| T036   | Transformación Upselling para cadena                         |
| T037   | Transformacón de restricciones de categoria menu para cadena |
| T038   | Transformación de restricciones menu para cadena             |
| T039   | Transformación de restriccion Plus para cadena               |
| T040   | Transformación de colección tipo Plu                         |

### 4. Transaccional

Los procesos transaccionales en maxpoint init son:

| Código | Nombre                                               |
| ------ | ---------------------------------------------------- |
| TX002  | Para recibir la respuesta de la propagación de menús |

### 5. Homologación

Los procesos de homologación en maxpoint init son:

| Código | Nombre                              |
| ------ | ----------------------------------- |
| H001   | Homologación para ids de mxp legacy |
