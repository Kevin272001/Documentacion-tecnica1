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

# Homologación

## 1. Homologation-v1-Ids-Catalogs-For-Country

| Código | Proceso                                 | Código | Extraccióm                   | Código | Transformación                      | Código | Carga        |
| ------ | --------------------------------------- | ------ | ---------------------------- | ------ | ----------------------------------- | ------ | ------------ |
| 1      | Homologation-v1-Ids-Catalogs-User-Admin | E001   | Extraer Users_Pos            | H001   | Homologación para ids de mxp legacy | L001   | Cargar uuids |
| 2      | Homologation-v1-Ids-Catalogs-Country    | E002   | Extraer ids de país          | H001   | Homologación para ids de mxp legacy | L001   | Cargar uuids |
| 3      | Homologation-v1-Ids-Catalogs-Currency   | E003   | Extraer ids de pais - modeda | H001   | Homologación para ids de mxp legacy | L001   | Cargar uuids |
| 4      | Homologation-v1-Ids-Catalogs-Taxes      | E004   | Extraer ids provincias       | H001   | Homologación para ids de mxp legacy | L001   | Carga uuids  |
| 5      | Homologation-v1-Ids-Catalogs-Province   | E005   | Extraer ids provincias       | H001   | Homologación para ids de mxp legacy | L001   | Carga uuids  |
| 6      | Homologation-v1-Ids-Catalogs-City       | E006   | Extraer ids ciudad           | H001   | Homologación para ids de mxp legacy | L001   | Carga uuids  |
| 7      | Homologation-v1-Ids-Users-POS-Admin     | E007   | Extraer Users_Pos admin      | H001   | Homologación para ids de mxp legacy | L001   | Carga uuids  |
| 8      | Homologation-v1-Ids-Users-POS-mesero    | E008   | Extraer users_Pos meseros    | H001   | Homologación para ids de mxp legacy | L001   | Carga uuids  |
| 9      | Homologation-v1-Ids-Users-POS-Cajero    | E009   | Extraer users_Pos cajeros    | H001   | Homologación para ids de mxp legacy | L001   | Carga uuids  |

## 2. Homologation-v1-Ids-Catalogs-MXPv2

| Código | Proceso                            | Código | Extraccióm               | Código | Transformación                      | Código | Carga        |
| ------ | ---------------------------------- | ------ | ------------------------ | ------ | ----------------------------------- | ------ | ------------ |
| 10     | Homologation-v1-Ids-Catalogs-MXPv2 | E010   | Extraer catalogos mxp_v2 | H001   | Homologación para ids de mxp legacy | L001   | Cargar uuids |

## 3. Homologation-v1-Ids-For-Franchise

| Código | Proceso                                          | Código | Extraccióm                                   | Código | Transformación                      | Código | Carga        |
| ------ | ------------------------------------------------ | ------ | -------------------------------------------- | ------ | ----------------------------------- | ------ | ------------ |
| 11     | Homologation-v1-Ids-For-Franchise                | E011   | Extraer ids cadena                           | H001   | Homologación para ids de mxp legacy | L001   | Cargar uuids |
| 12     | Homologation-v1-Ids-For-Franchise-Configurations | E012   | Extraer mxp_v2.View_Franchise_Configurations | H001   | Homologación para ids de mxp legacy | L001   | Cargar uuids |
| 13     | Homologation-v1-Ids-For-Franchise-Restaurant     | E013   | Extraer ids restaurante                      | H001   | Homologación para ids de mxp legacy | L001   | Cargar uuids |
| 14     | Homologation-v1-Ids-For-Franchise-Category-Price | E014   | Extraer ids categoria                        | H001   | Homologación para ids de mxp legacy | L001   | Cargar uuids |
| 15     | Homologation-v1-Ids-For-Franchise-Departments    | E015   | Extraer mxp_v2.Coleccion_Departamento_Plu    | H001   | Homologación para ids de mxp legacy | L001   | Cargar uuids |
| 16     | Homologation-v1-Ids-For-Franchise-Menu-Category  | E016   | Extraer id Menu_Agrupacion                   | H001   | Homologación para ids de mxp legacy | L001   | Cargar uuids |

# Carga de datos para transformación luego de la Homologación

## Carga para la transformación

| Código | Proceso                                       | Código | Extraccióm                           | Código | Transformación                           | Código | Carga                                 |
| ------ | --------------------------------------------- | ------ | ------------------------------------ | ------ | ---------------------------------------- | ------ | ------------------------------------- |
| 17     | Facade-Transform-Classification               | E017   | Extraer clasificación                | T033   | Transformación de clasificación          | L002   | Carga transformation_classifications  |
|        |                                               | E018   | Extraer uuids                        |        |                                          |        |
| 18     | Facade-Transform-Half-Integration             | E019   | Extraer mxp_v2.Medio_Venta           | T034   | Transformación de mitad integración      | L003   | Carga transformation_half_integration |
|        |                                               | E020   | Extraer uuids                        |        |                                          |        |
| 19     | Facade-Transform-Collection-Type-Plu          | E021   | Extracción mxp_v2.Coleccion_Tipo_Plu | T040   | Transformación de colección tipo Plu     | L004   | Carga transformation_collection_plu   |
| 20     | Facade-Transform-Category-Image-For-Franchise | E022   | Extracción Menu_Agrupacion           | T035   | Transformar categoria imagen para cadena | L005   | Carga transformation_category_image   |

## Homologación v1 transformación para país

| Código | Proceso                                            | Código | Extraccióm                            | Código | Transformación                      | Código | Carga        |
| ------ | -------------------------------------------------- | ------ | ------------------------------------- | ------ | ----------------------------------- | ------ | ------------ |
| 21     | Homologation-v1-transformation-Collection_Type_Plu | E023   | Extraer transformation_collection_plu | H001   | Homologación para ids de mxp legacy | L001   | Cargar uuids |

## Homologation-v1-transformation-For-Franchise

| Código | Proceso                                          | Código | Extraccióm                              | Código | Transformación                      | Código | Carga        |
| ------ | ------------------------------------------------ | ------ | --------------------------------------- | ------ | ----------------------------------- | ------ | ------------ |
| 22     | Homologation-v1-transformation-Classifications   | E024   | Extraer transformation_classifications  | H001   | Homologación para ids de mxp legacy | L001   | Cargar uuids |
| 23     | Homologation-v1-transformation-Half-Integrations | E025   | Extraer transformation_half_integration | H001   | Homologación para ids de mxp legacy | L001   | Cargar uuids |
| 24     | Homologation-v1-transformation-Category-Image    | E026   | Extraer transformation_category_image   | H001   | Homologación para ids de mxp legacy | L001   | Cargar uuids |

# Carga de datos de catálogos usando la Homologación

## Facade-Extract-From-SP-Init-Catalog-Data

| Código | Proceso                                          | Código | Extraccióm                              | Código | Transformación                      | Código | Carga        |
| ------ | ------------------------------------------------ | ------ | --------------------------------------- | ------ | ----------------------------------- | ------ | ------------ |


