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

| code | nombre                     | value                      | detail | fatherCode | isFather | status |
| ---- | -------------------------- | -------------------------- | ------ | ---------- | -------- | ------ |
| 1    | Prefijo                    | prefix                     |        | null       | true     | Activo |
| 2    | Tipo servidor              | server_type                |        | null       | true     | Activo |
| 3    | Tipo adaptador             | adapter_type               |        | null       | true     | Activo |
| 4    | Tipo autenticación         | authentication type        |        | null       | true     | Activo |
| 5    | Tipo proceso               | process_type               |        | null       | true     | Activo |
| 6    | Tipo de dato               | data_type                  |        | null       | true     | Activo |
| 7    | Tipo operador              | operator_type              |        | null       | true     | Activo |
| 47   | País                       | country                    |        | null       | true     | Activo |
| 50   | Métodos de consumo         | methods                    |        | null       | true     | Activo |
| 51   | Franquicias                | franchises                 |        | null       | true     | Activo |
| 94   | Lista de Integradores      | list_integrator            |        | null       | true     | Activo |
| 100  | Listas de transformaciones | list_transform             |        | null       | true     | Activo |
| 140  | Variables globales         | var_global                 |        | null       | true     | Activo |
| 303  | Estados para logs          | Status_Logs_Synchronizator |        | null       | true     | Activo |
| 310  | Intervalo de ejecución     | interval                   |        | null       | true     | Activo |

> ⚠ **Importante:** El campo `code` de los catálogos padres no debe ser modificado, ya que esto afectaría la carga de los campos seleccionables en la interfaz de usuario del configurador.

### 1.1 Lista de catálogos hijos

Los catálogos hijos ayudan a organizar la información de manera jerárquica al asociarse con un registro padre específico. Para que un registro se considere hijo en esta jerarquía, el campo **isFather** debe estar marcado como _false_, lo que indica que no actúa como un registro padre, sino que está subordinado a otro registro. Además, en el campo **fatherCode** se debe ingresar el código del registro padre al que está asociado.

**1. Prefijos**: Este catálogo contiene los prefijos de los códigos internos que se generan en los diferentes módulos.

| code | nombre          | value | detail | fatherCode | isFather | status |
| ---- | --------------- | ----- | ------ | ---------- | -------- | ------ |
| 8    | Extract         | E     |        | 1          | false    | Activo |
| 9    | Transform       | T     |        | 1          | false    | Activo |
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

> ⚠ **Importante:** Los campos `code` y `value` de los registros asociados a los prefijos no deben ser modificados, ya que esto impactaría la generación de código en todos los módulos del sistema.

**2. Tipo servidor:** Lista de servidores que se utilizará la pantalla de creación y edición de servidores.

| code | nombre  | value   | detail | fatherCode | isFather | status |
| ---- | ------- | ------- | ------ | ---------- | -------- | ------ |
| 21   | Windows | windows |        | 2          | false    | Activo |
| 22   | Linux   | linux   |        | 2          | false    | Activo |

**3.Tipo adaptador**: Este catálogo define los tipos de adaptadores o fuente de datos que puede existir, los mismo que pueden ser:

| code | nombre        | value    | detail | fatherCode | isFather | status |
| ---- | ------------- | -------- | ------ | ---------- | -------- | ------ |
| 23   | Base de datos | database |        | 3          | false    | Activo |
| 24   | API           | API      |        | 3          | false    | Activo |

**4. Tipo autenticación:** Este catálogo clasifica los diferentes métodos de autenticación que pueden utilizar para autenticar a una base de datos o a una API Rest.

| code | nombre               | value         | detail | fatherCode | isFather | status |
| ---- | -------------------- | ------------- | ------ | ---------- | -------- | ------ |
| 25   | Usuario y contraseña | password_user |        | 4          | false    | Activo |
| 26   | Dos factores (1FA)   | two_factors   |        | 4          | false    | Activo |
| 52   | OAuth                | OAuth         |        | 4          | false    | Activo |
| 53   | Sin autenticación    | without_auth  |        | 4          | false    | Activo |

**5. Tipo proceso**: Este catálogo describe los diferentes tipos de procesos ETLP que se pueden gestionar en la aplicación .

| code | nombre         | value        | detail | fatherCode | isFather | status   |
| ---- | -------------- | ------------ | ------ | ---------- | -------- | -------- |
| 27   | Extracción     | EXTRACTS     |        | 5          | false    | Activo   |
| 28   | Transformación | TRANSFORMS   |        | 5          | false    | Activo   |
| 29   | Carga          | LOADS        |        | 5          | false    | Activo   |
| 30   | Publicación    | PUBLICATIONS |        | 5          | false    | Inactivo |

> ⚠ **Importante:** El campo `value` de los registros asociados a los tipos de procesos debe estar escrito en plural y con mayúscula, ya que esta convención permite estructurar correctamente el objeto JSON que se enviará al integrador Init.

**6. Tipo dato**: Este catálogo contiene los tipos de datos que se pueden manejar en la aplicación. Facilita la definición y gestión de las estructuras de datos.

| code | nombre    | value     | detail | fatherCode | isFather | status |
| ---- | --------- | --------- | ------ | ---------- | -------- | ------ |
| 31   | int       | int       |        | 6          | false    | Activo |
| 32   | string    | string    |        | 6          | false    | Activo |
| 33   | number    | number    |        | 6          | false    | Activo |
| 34   | float     | float     |        | 6          | false    | Activo |
| 35   | double    | double    |        | 6          | false    | Activo |
| 36   | decimal   | decimal   |        | 6          | false    | Activo |
| 37   | boolean   | boolean   |        | 6          | false    | Activo |
| 38   | object    | object    |        | 6          | false    | Activo |
| 39   | array     | array     |        | 6          | false    | Activo |
| 48   | uuid      | uuid      |        | 6          | false    | Activo |
| 49   | timestamp | timestamp |        | 6          | false    | Activo |

**7. Tipo operador**: Este catálogo define los diferentes tipos de operadores que se pueden utilizar en la lógica de la aplicación. Ayuda en la configuración de filtros al momento de configurar los procesos ETLP.

| code | nombre    | value     | detail | fatherCode | isFather | status |
| ---- | --------- | --------- | ------ | ---------- | -------- | ------ |
| 40   | EQUAL     | equal     |        | 7          | false    | Activo |
| 41   | CONTAIN   | contain   |        | 7          | false    | Activo |
| 42   | NOT EQUAL | not_equal |        | 7          | false    | Activo |
| 43   | LESS      | less      |        | 7          | false    | Activo |
| 44   | IS NULL   | is_null   |        | 7          | false    | Activo |
| 45   | NOT NULL  | not_null  |        | 7          | false    | Activo |
| 46   | EXISTS    | exist     |        | 7          | false    | Activo |

**8. País**: Este catálogo contiene los países en los que se puede realizar las integraciones.

| code | nombre    | value | detail | fatherCode | isFather | status |
| ---- | --------- | ----- | ------ | ---------- | -------- | ------ |
| 55   | Ecuador   | ECU   |        | 47         | false    | Activo |
| 56   | Bolivia   | BOL   |        | 47         | false    | Activo |
| 57   | Brasil    | BRA   |        | 47         | false    | Activo |
| 58   | Chile     | CHI   |        | 47         | false    | Activo |
| 59   | Colombia  | COL   |        | 47         | false    | Activo |
| 60   | Parguay   | PRY   |        | 47         | false    | Activo |
| 61   | Perú      | PER   |        | 47         | false    | Activo |
| 62   | Uruguay   | URY   |        | 47         | false    | Activo |
| 63   | Venezuela | VEN   |        | 47         | false    | Activo |

**9. Métodos de consumo**: Este catálogo contiene los diferentes métodos de consumo que se pueden utilizar para realizar las integraciones.

| code | nombre | value  | detail | fatherCode | isFather | status |
| ---- | ------ | ------ | ------ | ---------- | -------- | ------ |
| 64   | POST   | post   |        | 50         | false    | Activo |
| 65   | UPDATE | update |        | 50         | false    | Activo |
| 66   | DELETE | delete |        | 50         | false    | Activo |
| 67   | GET    | get    |        | 50         | false    | Activo |

**10. Franquicias**: Este es el listado de las franquicias de Ecuador.

| code | nombre                     | value | detail | fatherCode | isFather | status |
| ---- | -------------------------- | ----- | ------ | ---------- | -------- | ------ |
| 68   | AMERICAN DELI FULL         | 1     |        | 51         | false    | Activo |
| 69   | AMERICAN DELI PATIOS       | 2     |        | 51         | false    | Activo |
| 70   | BASKIN ROBBINS             | 3     |        | 51         | false    | Activo |
| 71   | CAFÉ DUPORT                | 4     |        | 51         | false    | Activo |
| 72   | CAJUN                      | 5     |        | 51         | false    | Activo |
| 73   | EMBUSTER                   | 7     |        | 51         | false    | Activo |
| 74   | EL ESPAÑOL                 | 8     |        | 51         | false    | Activo |
| 75   | GUS                        | 9     |        | 51         | false    | Activo |
| 76   | KENTUKY FRIEND CHICKEN     | 10    |        | 51         | false    | Activo |
| 77   | HELADERÍAS KFC             | 11    |        | 51         | false    | Activo |
| 78   | JUAN VALDEZ                | 12    |        | 51         | false    | Activo |
| 79   | MENESTRAS DEL NEGRO        | 14    |        | 51         | false    | Activo |
| 80   | TROPI BURGER               | 16    |        | 51         | false    | Activo |
| 81   | ARRECIFE                   | 18    |        | 51         | false    | Activo |
| 82   | IL CAPPO                   | 22    |        | 51         | false    | Activo |
| 83   | CAFÉ ASTORIA               | 23    |        | 51         | false    | Activo |
| 84   | CASA RES                   | 25    |        | 51         | false    | Activo |
| 85   | MENESTRAS DEL NEGRO YACHAY | 26    |        | 51         | false    | Activo |
| 86   | LA ESPAÑOLA YACHAY         | 38    |        | 51         | false    | Activo |
| 87   | DOLCE INCONTRO             | 28    |        | 51         | false    | Activo |
| 88   | IL CAPPO N                 | 34    |        | 51         | false    | Activo |
| 89   | FEDERER                    | 35    |        | 51         | false    | Activo |
| 90   | BASKIN ROBBINS 1           | 36    |        | 51         | false    | Activo |
| 91   | CINNABON                   | 37    |        | 51         | false    | Activo |
| 92   | NOVOENVENTO                | 38    |        | 51         | false    | Activo |

**11. Lista de transformaciones**: El listado de las transformaciones son generadas en el proyecto INIT, las mismas que son utilizados para configurar los procesos de tipo Transformación.

| code | nombre                                                            | value  | detail | fatherCode | isFather | status |
| ---- | ----------------------------------------------------------------- | ------ | ------ | ---------- | -------- | ------ |
| 101  | Propagación de Productos del Menú                                 | T001   |        | 11         | false    | Activo |
| 102  | Propagación de Menú                                               | T002   |        | 11         | false    | Activo |
| 103  | Propagación de Preguntas Sugeridas del Menú                       | T003   |        | 11         | false    | Activo |
| 104  | Propagation de Up selling del Menú                                | T004   |        | 11         | false    | Activo |
| 105  | Propagation de Restriciones de Horarios por Menú                  | T005   |        | 11         | false    | Activo |
| 106  | Trasformación catálogo usuario                                    | T010   |        | 11         | false    | Activo |
| 107  | Trasformación catálogo impuestos                                  | T011   |        | 11         | false    | Activo |
| 108  | Trasformación catálogo moneda                                     | T012   |        | 11         | false    | Activo |
| 109  | Trasformación catálogo país                                       | T013   |        | 11         | false    | Activo |
| 110  | Trasformación catálogo tipo de producto                           | T014   |        | 11         | false    | Activo |
| 111  | Trasformación catálogo provincias por país                        | T015   |        | 11         | false    | Activo |
| 112  | Trasformación ciudad por país                                     | T016   |        | 11         | false    | Activo |
| 113  | Trasformación catálogo para cadena                                | T017   |        | 11         | false    | Activo |
| 114  | Trasformación catálogo restaurantes por cadena                    | T018   |        | 11         | false    | Activo |
| 115  | Trasformación catálogo configuración por cadena                   | T019   |        | 11         | false    | Activo |
| 116  | Trasformación catálogo clasificación por cadena                   | T020   |        | 11         | false    | Activo |
| 117  | Trasformación catálogo departamentos por cadena                   | T021   |        | 11         | false    | Activo |
| 118  | Trasformación catálogo medio de integración por cadena            | T022   |        | 11         | false    | Activo |
| 119  | Trasformación catálogo categoría de precio por cadena             | T023   |        | 11         | false    | Activo |
| 120  | Trasformación catálogo dispositivo de imagenes de productos       | T024   |        | 11         | false    | Activo |
| 121  | Trasformación catálogo estado de categoría del precio de producto | T025   |        | 11         | false    | Activo |
| 122  | Trasformación catálogo estado del producto                        | T026   |        | 11         | false    | Activo |
| 123  | Trasformación catálogo tipo de preguntas                          | T027   |        | 11         | false    | Activo |
| 124  | Trasformación catálogo dispositivo de imagenes de menú            | T028   |        | 11         | false    | Activo |
| 125  | Trasformación catálogo estado de menú                             | T029   |        | 11         | false    | Activo |
| 126  | Trasformación catálogo estado de preguntas sugeridas              | T030   |        | 11         | false    | Activo |
| 127  | Trasformación catálogo categoría menú                             | T031   |        | 11         | false    | Activo |
| 128  | Trasformación para el catálogo imagen categoría menú              | T032   |        | 11         | false    | Activo |
| 129  | Trasformación combinar clasificacione y cadena                    | T033   |        | 11         | false    | Activo |
| 130  | Trasformación combinar medio de integracion y cadena              | T008-2 |        | 11         | false    | Activo |
| 131  | Trasformación combinar menú agrupación y cadena                   | T035   |        | 11         | false    | Activo |
| 132  | Trasformación descombinar tipo de producto                        | T040   |        | 11         | false    | Activo |
| 133  | Trasformación combinar upselling y cadena                         | T036   |        | 11         | false    | Activo |
| 134  | Trasformación agrupación de menú                                  | T037   |        | 11         | false    | Activo |
| 135  | Trasformación restricciones de menú                               | T038   |        | 11         | false    | Activo |
| 136  | Trasformación restricciones de producto                           | T039   |        | 11         | false    | Activo |
| 137  | Trasformación para la homologación                                | H001   |        | 11         | false    | Activo |

**12. Lista de integradores**: En el listado de los integradores se encuentran principalmente las rutas en donde se encuentra el proyecto ETL encargado de ejecutar los procesos configurados .

| code | nombre                 | value                                     | detail | fatherCode | isFather | status |
| ---- | ---------------------- | ----------------------------------------- | ------ | ---------- | -------- | ------ |
| 98   | mxpv2.integration.init | http://135.237.217.108:5000/api/v1/facade |        | 94         | false    | Activo |

**13. Variables globales**: Listado de las variables globales que se usaran en la sincronizaciones .

| code | nombre     | value      | detail | fatherCode | isFather | status |
| ---- | ---------- | ---------- | ------ | ---------- | -------- | ------ |
| 141  | country    | country    |        | 140        | true     | Activo |
| 144  | enterprise | enterprise |        | 140        | true     | Activo |
| 157  | franchise  | franchise  |        | 140        | true     | Activo |
| 158  | restaurant | restaurant |        | 140        | true     | Activo |

**13.1 Variables de country**: Listado de las variables usadas para país .

| code | nombre      | value       | detail | fatherCode | isFather | status |
| ---- | ----------- | ----------- | ------ | ---------- | -------- | ------ |
| 142  | countryCode | countryName |        | 141        | false    | Activo |
| 143  | countryName | countryName |        | 141        | false    | Activo |

**13.2 Variables de enterprise**: Listado de las variables usadas para empresa.

| code | nombre         | value          | detail | fatherCode | isFather | status |
| ---- | -------------- | -------------- | ------ | ---------- | -------- | ------ |
| 159  | enterpriseName | enterpriseName |        | 144        | false    | Activo |
| 160  | enterpriseCode | enterpriseCode |        | 144        | false    | Activo |

**13.3 Variables de franchise**: Listado de las variables usadas para empresa.

| code | nombre        | value         | detail | fatherCode | isFather | status |
| ---- | ------------- | ------------- | ------ | ---------- | -------- | ------ |
| 161  | franchiseName | franchiseName |        | 157        | false    | Activo |
| 162  | franchiseCode | franchiseCode |        | 157        | false    | Activo |

**13.4 Variables de restaurant**: Listado de las variables usadas para restaurante.

| code | nombre         | value          | detail | fatherCode | isFather | status |
| ---- | -------------- | -------------- | ------ | ---------- | -------- | ------ |
| 164  | restaurantCode | restaurantCode |        | 158        | false    | Activo |
| 163  | restaurantName | restaurantName |        | 158        | false    | Activo |

**14 Estados para los log del sincronizador:** Estados que se utilizan para registrar los estados en los logs del sincronizador automático.

| code | nombre      | value | detail | fatherCode | isFather | status |
| ---- | ----------- | ----- | ------ | ---------- | -------- | ------ |
| 304  | Error       | 0     |        | 303        | false    | Activo |
| 305  | Información | 1     |        | 303        | false    | Activo |
| 306  | Exitoso     | 2     |        | 303        | false    | Activo |

**15 Lista transformaciones Printer:** Listado de transformaciones del integrador impresión de documentos (Printer).

| code | nombre                                                               | value | detail | fatherCode | isFather | status |
| ---- | -------------------------------------------------------------------- | ----- | ------ | ---------- | -------- | ------ |
| 201  | Transformación de Factura                                            | T042  |        | 200        | false    | Activo |
| 202  | Transformación de Orden Pedido                                       | T043  |        | 200        | false    | Activo |
| 203  | Transformación de Nota De Crédito                                    | T044  |        | 200        | false    | Activo |
| 204  | Transformación de Promociones                                        | T045  |        | 200        | false    | Activo |
| 205  | Transformación de Cupón                                              | T046  |        | 200        | false    | Activo |
| 206  | Transformación de Desasignado Cajero                                 | T047  |        | 200        | false    | Activo |
| 207  | Transformación de Arqueo                                             | T048  |        | 200        | false    | Activo |
| 208  | Transformación de Caja Chica                                         | T049  |        | 200        | false    | Activo |
| 209  | Transformación de Corte xx                                           | T050  |        | 200        | false    | Activo |
| 210  | Transformación de Desasignado Cajero Denominaciones                  | T051  |        | 200        | false    | Activo |
| 211  | Transformación de Fin de Día                                         | T052  |        | 200        | false    | Activo |
| 212  | Transformación de Retiro Fondo Asignado                              | T053  |        | 200        | false    | Activo |
| 213  | Transformación de Voucher No Aprobado                                | T054  |        | 200        | false    | Activo |
| 214  | Transformación de Faltante CxC                                       | T055  |        | 200        | false    | Activo |
| 215  | Transformación de Retiro Efectivo                                    | T056  |        | 200        | false    | Activo |
| 216  | Transformación de Retiros Formaspago                                 | T057  |        | 200        | false    | Activo |
| 217  | Transformación de Voucher Aprobado (Cliente Y Comercio)              | T058  |        | 200        | false    | Activo |
| 218  | Transformación de Voucher Anulación (Cliente Y Comercio)             | T059  |        | 200        | false    | Activo |
| 219  | Transformación de Voucher Cancelado No Aprobado (Cliente Y Comercio) | T060  |        | 200        | false    | Activo |
| 220  | Transformación de Test de Impresión                                  | T061  |        | 200        | false    | Activo |

**15. Intervalo de ejecución** Lista el intervalo de tiempo para la ejecución una sincronización recurrente

| code | nombre     | value | detail | fatherCode | isFather | status |
| ---- | ---------- | ----- | ------ | ---------- | -------- | ------ |
| 311  | 1 minuto   | 60    |        | 310        | false    | Activo |
| 312  | 5 minutos  | 300   |        | 310        | false    | Activo |
| 313  | 10 minutos | 600   |        | 310        | false    | Activo |
| 314  | 15 minutos | 900   |        | 310        | false    | Activo |
| 315  | 20 minutos | 1200  |        | 310        | false    | Activo |
| 316  | 30 minutos | 1800  |        | 310        | false    | Activo |
| 317  | 60 minutos | 3600  |        | 310        | false    | Activo |

## 3. Riesgos

- Si no se han creado el registro de prefijo y el registro de catálogo como hijo del prefijo, no será posible agregar nuevos registros a la colección de catálogos.
- Los catálogos padre deben ser creados siempre en el mismo orden, caso contrario no funcionará el flujo del sistema.

## 4. Restricciones

> ⚠ El campo `code` de los catálogos padres no debe ser modificado, ya que esto afectaría la carga de los campos seleccionables en la interfaz de usuario del configurador.

> ⚠ Los campos `code` y `value` de los registros asociados a los prefijos no deben ser modificados, ya que esto impactaría la generación de código en todos los módulos del sistema.
