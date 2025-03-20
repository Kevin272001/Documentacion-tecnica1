# Requerimientos - Catálogo

## 1. Introducción

El módulo de Catálogo tiene como objetivo proporcionar una lista centralizada de catálogos que se utilizarán en toda la aplicación. Estos catálogos pueden integrarse en diversos menús desplegables, eliminando la necesidad de datos codificados y permitiendo una gestión más eficiente y flexible de la información.

Los catálogos son recursivos y presentan relaciones jerárquicas de tipo padre-hijo, por lo que es necesario crear primero los catálogos padre antes de agregar los registros hijos.

### 1.1 Objetivo

Generar una lista de catálogos recursivos que se utilizarán en toda la aplicación para una gestión más eficiente y flexible de la información.

### 1.1 Alcance

El módulo de catálogo proporcionará una interfaz de usuario para la gestión de registros de catálogos. Permitirá a los usuarios realizar operaciones clave, como la creación, edición, búsqueda, activación e inactivación de registros. Además, incluirá las API REST necesarias para la administración y manipulación de los catálogos.

## 1. Requerimientos funcionales

1. El catálogo debe ser recursivo, para que pueda organizar y relacionar jerárquicamente los elementos de los catálogos.
1. Debe haber validación para evitar catálogos repetidos por código y nombre.
1. Si un catálogo padre contiene elementos hijos asociados, no se permitirá la inactivación del registro para garantizar la integridad de la estructura jerárquica.
1. El campo fatherCode, cuando el registro es padre deberá estar en null.
1. El campo fatherCode, cuando el registro es hijo deberá tener el código del padre.
1. Para obtener la lista de catálogos se deberá realizar mediante el código del padre.
1. Los campos que deben poseer la colección de catálogo es :

   - **id**: Campo de texto tipo UUID
   - **code**: Campo tipo número, obligatorio que debe ser ingresado por el usuario.
   - **name**: Campo de texto alfanumérico con un máximo de 150 caracteres.
   - **value**: Campo de texto alfanumérico con un máximo de 150 caracteres.
   - **detail**: Campo de texto alfanumérico con un máximo de 300 caracteres.
   - **fatherCode**: Campo tipo numérico. Cuando el registro padre deberá estar en null, si el registro es hijo será asignado el código del padre.
   - **isFather**: Campo de tipo booleano que indica si el registro es un padre. Será true si es un registro padre, y false si es un registro hijo.
   - **statusId**: Campo donde se verá reflejado el id del estado por default el registró se deberá crear con el estado activo.

### 1.1 Lista de catálogos padres

Los registros padre facilitan el filtrado en catálogos recursivos al permitir la obtención de todos los elementos hijos asociados a un registro padre específico. Para identificar esta relación, se utiliza el atributo **fatherCode** en _null_. Además, el campo **isFather** debe estar configurado en _true_ el cual indica que el registro es un padre dentro de la jerarquía.

Los catálogos padres son los siguientes:

| code | nombre                     | value               | detail | fatherCode | isFather | status |
| ---- | -------------------------- | ------------------- | ------ | ---------- | -------- | ------ |
| 1    | Prefijo                    | prefix              |        | null       | true     | Activo |
| 2    | Tipo servidor              | server_type         |        | null       | true     | Activo |
| 3    | Tipo adaptador             | adapter_type        |        | null       | true     | Activo |
| 4    | Tipo autenticación         | authentication type |        | null       | true     | Activo |
| 5    | Tipo proceso               | process_type        |        | null       | true     | Activo |
| 6    | Tipo de dato               | data_type           |        | null       | true     | Activo |
| 7    | Tipo operador              | operator_type       |        | null       | true     | Activo |
| 47    | País                       | country             |        | null       | true     | Activo |
| 50    | Métodos de consumo         | methods             |        | null       | true     | Activo |
| 51   | Franquicias                | franchises          |        | null       | true     | Activo |
| 94   | Lista de Integradores      | list_integrator     |        | null       | true     | Activo |
| 100   | Listas de transformaciones | list_transform      |        | null       | true     | Activo |
| 140   | Variables globales         | var_global          |        | null       | true     | Activo |

### 1.1 Lista de catálogos hijos

Los catálogos hijos ayudan a organizar la información de manera jerárquica al asociarse con un registro padre específico. Para que un registro se considere hijo en esta jerarquía, el campo **isFather** debe estar marcado como _false_, lo que indica que no actúa como un registro padre, sino que está subordinado a otro registro. Además, en el campo **fatherCode** se debe ingresar el código del registro padre al que está asociado.

**1. Prefijos**: Este catálogo contiene los prefijos de los códigos internos que se generan en los diferentes módulos.

| code | nombre          | value | detail | fatherCode | isFather | status |
| ---- | --------------- | ----- | ------ | ---------- | -------- | ------ |
| 8   | Extract         | E     |        | 1          | false    | Activo |
| 9   | Transform       | T     |        | 1          | false    | Activo |
| 10   | Load            | L     |        | 1          | false    | Activo |
| 11   | Server          | S     |        | 1          | false    | Activo |
| 12   | Adapter         | A     |        | 1          | false    | Activo |
| 13   | Repository      | R     |        | 1          | false    | Activo |
| 14   | Connection      | C     |        | 1          | false    | Activo |
| 15   | Process         | p     |        | 1          | false    | Activo |
| 16   | Entity          | N     |        | 1          | false    | Activo |
| 17   | Property        | Y     |        | 1          | false    | Activo |
| 18   | Catalog         | G     |        | 1          | false    | Activo |
| 19   | Integrations    | I     |        | 1          | false    | Activo |
| 20   | Synchronyzation | Z     |        | 1          | false    | Activo |

**2. Tipo servidor:** Lista de servidores que se utilizará la pantalla de creación y edición de servidores.

| code | nombre  | value   | detail | fatherCode | isFather | status |
| ---- | ------- | ------- | ------ | ---------- | -------- | ------ |
| #    | Windows | windows |        | 2          | false    | Activo |
| #    | Linux   | linux   |        | 2          | false    | Activo |

**3.Tipo adaptador**: Este catálogo define los tipos de adaptadores o fuente de datos que puede existir, los mismo que pueden ser:

| code | nombre        | value    | detail | fatherCode | isFather | status |
| ---- | ------------- | -------- | ------ | ---------- | -------- | ------ |
| #    | Base de datos | database |        | 3          | false    | Activo |
| #    | API           | API      |        | 3          | false    | Activo |

**4. Tipo autenticación:** Este catálogo clasifica los diferentes métodos de autenticación que pueden utilizar para autenticar a una base de datos o a una API Rest.

| code | nombre               | value         | detail | fatherCode | isFather | status |
| ---- | -------------------- | ------------- | ------ | ---------- | -------- | ------ |
| #    | Usuario y contraseña | password_user |        | 4          | false    | Activo |
| #    | Dos factores (1FA)   | two_factors   |        | 4          | false    | Activo |

**5. Tipo proceso**: Este catálogo describe los diferentes tipos de procesos ETLP que se pueden gestionar en la aplicación .

| code | nombre         | value     | detail | fatherCode | isFather | status |
| ---- | -------------- | --------- | ------ | ---------- | -------- | ------ |
| #    | Extracción     | extract   |        | 5          | false    | Activo |
| #    | Transformación | transform |        | 5          | false    | Activo |
| #    | Carga          | load      |        | 5          | false    | Activo |
| #    | Publicación    | public    |        | 5          | false    | Activo |

**6. Tipo dato**: Este catálogo contiene los tipos de datos que se pueden manejar en la aplicación. Facilita la definición y gestión de las estructuras de datos.

| code | nombre    | value     | detail | fatherCode | isFather | status |
| ---- | --------- | --------- | ------ | ---------- | -------- | ------ |
| #    | int       | int       |        | 6          | false    | Activo |
| #    | string    | string    |        | 6          | false    | Activo |
| #    | number    | number    |        | 6          | false    | Activo |
| #    | float     | float     |        | 6          | false    | Activo |
| #    | double    | double    |        | 6          | false    | Activo |
| #    | decimal   | decimal   |        | 6          | false    | Activo |
| #    | boolean   | boolean   |        | 6          | false    | Activo |
| #    | object    | object    |        | 6          | false    | Activo |
| #    | array     | array     |        | 6          | false    | Activo |
| #    | timestamp | timestamp |        | 6          | false    | Activo |
| #    | uuid      | uuid      |        | 6          | false    | Activo |

**7. Tipo operador**: Este catálogo define los diferentes tipos de operadores que se pueden utilizar en la lógica de la aplicación. Ayuda en la configuración de filtros al momento de configurar los procesos ETLP.

| code | nombre    | value     | detail | fatherCode | isFather | status |
| ---- | --------- | --------- | ------ | ---------- | -------- | ------ |
| #    | EQUAL     | equal     |        | 7          | false    | Activo |
| #    | CONTAIN   | contain   |        | 7          | false    | Activo |
| #    | NOT EQUAL | not_equal |        | 7          | false    | Activo |
| #    | LESS      | less      |        | 7          | false    | Activo |
| #    | IS NULL   | is_null   |        | 7          | false    | Activo |
| #    | NOT NULL  | not_null  |        | 7          | false    | Activo |
| #    | EXISTS    | exist     |        | 7          | false    | Activo |

**8. País**: Este catálogo contiene los países en los que se puede realizar las integraciones.

| code | nombre    | value | detail | fatherCode | isFather | status |
| ---- | --------- | ----- | ------ | ---------- | -------- | ------ |
| #    | Ecuador   | ECU   |        | 8          | false    | Activo |
| #    | Colombia  | COL   |        | 8          | false    | Activo |
| #    | Chile     | CHI   |        | 8          | false    | Activo |
| #    | Venezuela | VEN   |        | 8          | false    | Activo |
| #    | Argentina | ARG   |        | 8          | false    | Activo |
| #    | Bolivia   | BOL   |        | 8          | false    | Activo |
| #    | Brasil    | BRA   |        | 8          | false    | Activo |
| #    | Perú      | PER   |        | 8          | false    | Activo |
| #    | Uruguay   | URY   |        | 8          | false    | Activo |

**9. Métodos de consumo**: Este catálogo contiene los diferentes métodos de consumo que se pueden utilizar para realizar las integraciones.

| code | nombre | value  | detail | fatherCode | isFather | status |
| ---- | ------ | ------ | ------ | ---------- | -------- | ------ |
| #    | POST   | post   |        | 9          | false    | Activo |
| #    | UPDATE | update |        | 9          | false    | Activo |
| #    | DELETE | delete |        | 9          | false    | Activo |
| #    | GET    | get    |        | 9          | false    | Activo |

**10. Franquicias**: Este es el listado de las franquicias de Ecuador.

| code | nombre                     | value | detail | fatherCode | isFather | status |
| ---- | -------------------------- | ----- | ------ | ---------- | -------- | ------ |
| #    | AMERICAN DELI FULL         | 1     |        | 10         | false    | Activo |
| #    | AMERICAN DELI PATIOS       | 2     |        | 10         | false    | Activo |
| #    | BASKIN ROBBINS             | 3     |        | 10         | false    | Activo |
| #    | CAFÉ DUPORT                | 4     |        | 10         | false    | Activo |
| #    | CAJUN                      | 5     |        | 10         | false    | Activo |
| #    | EMBUSTER                   | 7     |        | 10         | false    | Activo |
| #    | EL ESPAÑOL                 | 8     |        | 10         | false    | Activo |
| #    | GUS                        | 9     |        | 10         | false    | Activo |
| #    | KENTUKY FRIEND CHICKEN     | 10    |        | 10         | false    | Activo |
| #    | HELADERÍAS KFC             | 11    |        | 10         | false    | Activo |
| #    | JUAN VALDEZ                | 12    |        | 10         | false    | Activo |
| #    | MENESTRAS DEL NEGRO        | 14    |        | 10         | false    | Activo |
| #    | TROPI BURGER               | 16    |        | 10         | false    | Activo |
| #    | ARRECIFE                   | 18    |        | 10         | false    | Activo |
| #    | IL CAPPO                   | 22    |        | 10         | false    | Activo |
| #    | CAFÉ ASTORIA               | 23    |        | 10         | false    | Activo |
| #    | CASA RES                   | 25    |        | 10         | false    | Activo |
| #    | MENESTRAS DEL NEGRO YACHAY | 26    |        | 10         | false    | Activo |
| #    | LA ESPAÑOLA YACHAY         | 38    |        | 10         | false    | Activo |
| #    | DOLCE INCONTRO             | 28    |        | 10         | false    | Activo |
| #    | IL CAPPO N                 | 34    |        | 10         | false    | Activo |
| #    | FEDERER                    | 35    |        | 10         | false    | Activo |
| #    | BASKIN ROBBINS 1           | 36    |        | 10         | false    | Activo |
| #    | CINNABON                   | 37    |        | 10         | false    | Activo |
| #    | NOVOENVENTO                | 38    |        | 10         | false    | Activo |

**11. Lista de transformaciones**: El listado de las transformaciones son generadas en el proyecto INIT, las mismas que son utilizados para configurar los procesos de tipo Transformación.

| code | nombre                                                            | value  | detail | fatherCode | isFather | status |
| ---- | ----------------------------------------------------------------- | ------ | ------ | ---------- | -------- | ------ |
| #    | Propagación de Productos del Menú                                 | T001   |        | 11         | false    | Activo |
| #    | Propagación de Menú                                               | T002   |        | 11         | false    | Activo |
| #    | Propagación de Preguntas Sugeridas del Menú                       | T003   |        | 11         | false    | Activo |
| #    | Propagation de Up selling del Menú                                | T004   |        | 11         | false    | Activo |
| #    | Propagation de Restriciones de Horarios por Menú                  | T005   |        | 11         | false    | Activo |
| #    | Trasformación catálogo usuario                                    | T010   |        | 11         | false    | Activo |
| #    | Trasformación catálogo impuestos                                  | T011   |        | 11         | false    | Activo |
| #    | Trasformación catálogo moneda                                     | T012   |        | 11         | false    | Activo |
| #    | Trasformación catálogo país                                       | T013   |        | 11         | false    | Activo |
| #    | Trasformación catálogo tipo de producto                           | T014   |        | 11         | false    | Activo |
| #    | Trasformación catálogo provincias por país                        | T015   |        | 11         | false    | Activo |
| #    | Trasformación ciudad por país                                     | T016   |        | 11         | false    | Activo |
| #    | Trasformación catálogo para cadena                                | T017   |        | 11         | false    | Activo |
| #    | Trasformación catálogo restaurantes por cadena                    | T018   |        | 11         | false    | Activo |
| #    | Trasformación catálogo configuración por cadena                   | T019   |        | 11         | false    | Activo |
| #    | Trasformación catálogo clasificación por cadena                   | T020   |        | 11         | false    | Activo |
| #    | Trasformación catálogo departamentos por cadena                   | T021   |        | 11         | false    | Activo |
| #    | Trasformación catálogo medio de integración por cadena            | T022   |        | 11         | false    | Activo |
| #    | Trasformación catálogo categoría de precio por cadena             | T023   |        | 11         | false    | Activo |
| #    | Trasformación catálogo dispositivo de imagenes de productos       | T024   |        | 11         | false    | Activo |
| #    | Trasformación catálogo estado de categoría del precio de producto | T025   |        | 11         | false    | Activo |
| #    | Trasformación catálogo estado del producto                        | T026   |        | 11         | false    | Activo |
| #    | Trasformación catálogo tipo de preguntas                          | T027   |        | 11         | false    | Activo |
| #    | Trasformación catálogo dispositivo de imagenes de menú            | T028   |        | 11         | false    | Activo |
| #    | Trasformación catálogo estado de menú                             | T029   |        | 11         | false    | Activo |
| #    | Trasformación catálogo estado de preguntas sugeridas              | T030   |        | 11         | false    | Activo |
| #    | Trasformación catálogo categoría menú                             | T031   |        | 11         | false    | Activo |
| #    | Trasformación para el catálogo imagen categoría menú              | T032   |        | 11         | false    | Activo |
| #    | Trasformación combinar clasificacione y cadena                    | T033   |        | 11         | false    | Activo |
| #    | Trasformación combinar medio de integracion y cadena              | T008-2 |        | 11         | false    | Activo |
| #    | Trasformación combinar menú agrupación y cadena                   | T035   |        | 11         | false    | Activo |
| #    | Trasformación descombinar tipo de producto                        | T040   |        | 11         | false    | Activo |
| #    | Trasformación combinar upselling y cadena                         | T036   |        | 11         | false    | Activo |
| #    | Trasformación agrupación de menú                                  | T037   |        | 11         | false    | Activo |
| #    | Trasformación restricciones de menú                               | T038   |        | 11         | false    | Activo |
| #    | Trasformación restricciones de producto                           | T039   |        | 11         | false    | Activo |
| #    | Trasformación para la homologación                                | H001   |        | 11         | false    | Activo |

**12. Lista de integradores**: En el listado de los integradores se encuentran principalmente las rutas en donde se encuentra el proyecto ETL encargado de ejecutar los procesos configurados .

| code | nombre                 | value                                     | detail | fatherCode | isFather | status |
| ---- | ---------------------- | ----------------------------------------- | ------ | ---------- | -------- | ------ |
| #    | mxpv2.integration.init | http://135.237.217.108:5000/api/v1/facade |        | 12         | false    | Activo |

**13. Variables globales**: Listado de las variables globales que se usaran en la sincronizaciones .

| code | nombre     | value      | detail | fatherCode | isFather | status |
| ---- | ---------- | ---------- | ------ | ---------- | -------- | ------ |
| #    | country    | country    |        | 13         | true     | Activo |
| #    | enterprise | enterprise |        | 13         | true     | Activo |
| #    | franchise  | franchise  |        | 13         | true     | Activo |
| #    | restaurant | restaurant |        | 13         | true     | Activo |

**13.1 Variables de country**: Listado de las variables usadas para país .

| code | nombre      | value       | detail | fatherCode | isFather | status |
| ---- | ----------- | ----------- | ------ | ---------- | -------- | ------ |
| #    | countryCode | countryName |        | #          | false    | Activo |
| #    | countryName | countryName |        | #          | false    | Activo |

**13.2 Variables de enterprise**: Listado de las variables usadas para empresa.

| code | nombre         | value          | detail | fatherCode | isFather | status |
| ---- | -------------- | -------------- | ------ | ---------- | -------- | ------ |
| #    | enterpriseCode | enterpriseCode |        | #          | false    | Activo |
| #    | enterpriseName | enterpriseName |        | #          | false    | Activo |

**13.3 Variables de franchise**: Listado de las variables usadas para empresa.

| code | nombre        | value         | detail | fatherCode | isFather | status |
| ---- | ------------- | ------------- | ------ | ---------- | -------- | ------ |
| #    | franchiseCode | franchiseCode |        | #          | false    | Activo |
| #    | franchiseName | franchiseName |        | #          | false    | Activo |

**13.4 Variables de restaurant**: Listado de las variables usadas para restaurante.

| code | nombre         | value          | detail | fatherCode | isFather | status |
| ---- | -------------- | -------------- | ------ | ---------- | -------- | ------ |
| #    | restaurantCode | restaurantCode |        | #          | false    | Activo |
| #    | restaurantName | restaurantName |        | #          | false    | Activo |

## 3. Riesgos

- Si no se han creado el registro de prefijo y el registro de catálogo como hijo del prefijo, no será posible agregar nuevos registros a la colección de catálogos.
- Los catálogos padre deben ser creados siempre en el mismo orden, caso contrario no funcionará el flujo del sistema.

## 4. Restricciones

> ⚠ El campo `code` de los catálogos padres no debe ser modificado, ya que esto afectaría la carga de los campos seleccionables en la interfaz de usuario del configurador.

> ⚠ Los campos `code` y `value` de los registros asociados a los prefijos no deben ser modificados, ya que esto impactaría la generación de código en todos los módulos del sistema.
