# Requerimientos - Catálogo

## 1. Introducción

El módulo de Catálogo tiene como objetivo proporcionar una lista centralizada de catálogos que se utilizarán en toda la aplicación. Estos catálogos pueden integrarse en diversos menús desplegables, eliminando la necesidad de datos codificados y permitiendo una gestión más eficiente y flexible de la información.

Los catálogos son recursivos y presentan relaciones jerárquicas de tipo padre-hijo, por lo que es necesario crear primero los catálogos padre antes de agregar los registros hijos.

### 1.1 Objetivo

Generar una lista de catálogos recursivos que se utilizarán en toda la aplicación para una gestión más eficiente y flexible de la información.

### 1.1 Alcance

- Generar las API REST correspondientes que me permitan administrar los catálogos

## 1. Requerimientos funcionales

1. El catálogo debe ser recursivo, para que pueda organizar y relacionar jerárquicamente los elementos de los catálogos.
1. Debe haber validación para evitar catálogos repetidos.
1. Si el catálogo tiene elementos hijos, debo recibir una advertencia y opciones para reasignar esos elementos a otro catálogo padre.
1. El campo fatherCode, cuando el registro es padre deberá estar en null.
1. El campo fatherCode, cuando el registro es hijo deberá tener el código del padre.
1. Para obtener la lista de catálogos se deberá realizar mediante el código del padre.

1. Los campos que deben poseer la colección de catálogo es :

- **id**: Campo de texto tipo UUID
- **code**: Campo tipo número, obligatorio que debe ser enviado.
- **name**: Campo de texto alfanumérico con un máximo de 150 caracteres.
- **value**: Campo de texto alfanumérico con un máximo de 150 caracteres.
- **detail**: Campo de texto alfanumérico con un máximo de 300 caracteres
- **fatherCode**: Campo tipo numérico. Cuando el registro padre deberá estar en null, si el registro es hijo será asignado el código del padre.
- **isFather**: Campo de tipo booleano que indica si el registro es un padre. Será true si es un registro padre, y false si es un registro hijo.
- **statusId**: Campo donde se verá reflejado el id del estado por default el registró se deberá crear con el estado activo.

### 1.1 Lista de catálogos padres

Los registros padre facilitan el filtrado en catálogos recursivos al permitir la obtención de todos los elementos hijos asociados a un registro padre específico. Para identificar esta relación, se utiliza el atributo **fatherCode** en _null_. Además, el campo **isFather** debe estar configurado en _true_ el cual indica que el registro es un padre dentro de la jerarquía.

Los catálogos padres son los siguientes:

| code | nombre             | value               | detail | fatherCode | isFather | status |
| ---- | ------------------ | ------------------- | ------ | ---------- | -------- | ------ |
| 1    | Prefijo            | prefix              |        | null       | true     | Activo |
| 2    | Tipo servidor      | server_type         |        | null       | true     | Activo |
| 3    | Tipo adaptador     | adapter_type        |        | null       | true     | Activo |
| 4    | Tipo autenticación | authentication type |        | null       | true     | Activo |
| 5    | Tipo proceso       | process_type        |        | null       | true     | Activo |
| 6    | Tipo de dato       | data_type           |        | null       | true     | Activo |
| 7    | Tipo operador      | operator_type       |        | null       | true     | Activo |
| 8    | País               | country             |        | null       | true     | Activo |
| 9    | Métodos de consumo | consumption_methods      |        | null       | true     | Activo |
| 10   | Franquicias        | Franchises      |        | null       | true     | Activo |

### 1.1 Lista de catálogos hijos

Los catálogos hijos ayudan a organizar la información de manera jerárquica al asociarse con un registro padre específico. Para que un registro se considere hijo en esta jerarquía, el campo **isFather** debe estar marcado como _false_, lo que indica que no actúa como un registro padre, sino que está subordinado a otro registro. Además, en el campo **fatherCode** se debe ingresar el código del registro padre al que está asociado.

**1. Prefijos**: Este catálogo contiene los prefijos de los códigos internos que se generan en los diferentes módulos.

| code | nombre          | value | detail | fatherCode | isFather | status |
| ---- | --------------- | ----- | ------ | ---------- | -------- | ------ |
| 11   | Extract         | E     |        | 1          | false    | Activo |
| 12   | Transform       | T     |        | 1          | false    | Activo |
| 13   | Load            | L     |        | 1          | false    | Activo |
| 14   | Server          | S     |        | 1          | false    | Activo |
| 15   | Adapter         | A     |        | 1          | false    | Activo |
| 16   | Repository      | R     |        | 1          | false    | Activo |
| 17   | Connection      | C     |        | 1          | false    | Activo |
| 18   | Process         | p     |        | 1          | false    | Activo |
| 19   | Entity          | N     |        | 1          | false    | Activo |
| 20   | Property        | Y     |        | 1          | false    | Activo |
| 21   | Catalog         | G     |        | 1          | false    | Activo |
| 22   | Integrations    | I     |        | 1          | false    | Activo |
| 23   | Synchronyzation | Z     |        | 1          | false    | Activo |

**2. Tipo servidor:** Lista de servidores que se utilizará la pantalla de creación y edición de servidores.

| code | nombre  | value   | detail | fatherCode | isFather | status |
| ---- | ------- | ------- | ------ | ---------- | -------- | ------ |
| 24   | Windows | windows |        | 2          | false    | Activo |
| 25   | Linux   | linux   |        | 2          | false    | Activo |

**3.Tipo adaptador**: Este catálogo define los tipos de adaptadores o fuente de datos que puede existir, los mismo que pueden ser:

| code | nombre        | value    | detail | fatherCode | isFather | status |
| ---- | ------------- | -------- | ------ | ---------- | -------- | ------ |
| 26   | Base de datos | database |        | 3          | false    | Activo |
| 27   | API           | API      |        | 3          | false    | Activo |

**4. Tipo autenticación:** Este catálogo clasifica los diferentes métodos de autenticación que pueden utilizar para autenticar a una base de datos o a una API Rest.

| code | nombre               | value         | detail | fatherCode | isFather | status |
| ---- | -------------------- | ------------- | ------ | ---------- | -------- | ------ |
| 28   | Usuario y contraseña | password_user |        | 4          | false    | Activo |
| 29   | Dos factores (1FA)   | two_factors   |        | 4          | false    | Activo |

**5. Tipo proceso**: Este catálogo describe los diferentes tipos de procesos ETLP que se pueden gestionar en la aplicación .

| code | nombre         | value     | detail | fatherCode | isFather | status |
| ---- | -------------- | --------- | ------ | ---------- | -------- | ------ |
| 30   | Extracción     | extract   |        | 5          | false    | Activo |
| 31   | Transformación | transform |        | 5          | false    | Activo |
| 32   | Carga          | load      |        | 5          | false    | Activo |
| 33   | Publicación    | public    |        | 5          | false    | Activo |

**6. Tipo dato**: Este catálogo contiene los tipos de datos que se pueden manejar en la aplicación. Facilita la definición y gestión de las estructuras de datos.

| code | nombre  | value   | detail | fatherCode | isFather | status |
| ---- | ------- | ------- | ------ | ---------- | -------- | ------ |
| 34   | int     | int     |        | 6          | false    | Activo |
| 35   | string  | string  |        | 6          | false    | Activo |
| 36   | number  | number  |        | 6          | false    | Activo |
| 37  | float   | float   |        | 6          | false    | Activo |
| 38   | double  | double  |        | 6          | false    | Activo |
| 39   | decimal | decimal |        | 6          | false    | Activo |
| 40   | boolean | boolean |        | 6          | false    | Activo |
| 41   | object  | object  |        | 6          | false    | Activo |
| 42   | array   | array   |        | 6          | false    | Activo |
| 43   | timestamp | timestamp    |        | 6          | false    | Activo |
| 44   | uuid    | uuid    |        | 6          | false    | Activo |

**7. Tipo operador**: Este catálogo define los diferentes tipos de operadores que se pueden utilizar en la lógica de la aplicación. Ayuda en la configuración de filtros al momento de configurar los procesos ETLP.

| code | nombre    | value     | detail | fatherCode | isFather | status |
| ---- | --------- | --------- | ------ | ---------- | -------- | ------ |
| 45   | EQUAL     | equal     |        | 7          | false    | Activo |
| 46   | CONTAIN   | contain   |        | 7          | false    | Activo |
| 47   | NOT EQUAL | not_equal |        | 7          | false    | Activo |
| 48  | LESS      | less      |        | 7          | false    | Activo |
| 48   | IS NULL   | is_null   |        | 7          | false    | Activo |
| 50   | NOT NULL  | not_null  |        | 7          | false    | Activo |
| 51   | EXISTS    | exist     |        | 7          | false    | Activo |

**8. País**: Este catálogo contiene los países en los que se puede realizar las integraciones.

| code | nombre    | value     | detail | fatherCode | isFather | status |
| ---- | --------- | --------- | ------ | ---------- | -------- | ------ |
| 52   | Ecuador   | ECU       |        | 8          | false    | Activo |
| 53   | Colombia  | COL       |        | 8          | false    | Activo |
| 54   | Chile     | CHI       |        | 8          | false    | Activo |
| 55   | Venezuela | VEN       |        | 8          | false    | Activo |
| 56   | Argentina | ARG       |        | 8          | false    | Activo |
| 57   | Bolivia   | BOL       |        | 8          | false    | Activo |
| 58   | Brasil    | BRA       |        | 8          | false    | Activo |
| 59   | Perú      | PER       |        | 8          | false    | Activo |
| 60   | Uruguay   | URY       |        | 8          | false    | Activo |

**9. Métodos de consumo**: Este catálogo contiene los diferentes métodos de consumo que se pueden utilizar para realizar las integraciones.

| code | nombre    | value     | detail | fatherCode | isFather | status |
| ---- | --------- | --------- | ------ | ---------- | -------- | ------ |
| 61   | POST      | post      |        | 9          | false    | Activo |
| 62   | UPDATE    | update    |        | 9          | false    | Activo |
| 63   | DELETE    | delete    |        | 9          | false    | Activo |
| 64   | GET       | get       |        | 9          | false    | Activo |

**10. Franquicias**: Este es el listado de las franquicias de Ecuador.

| code | nombre    | value     | detail | fatherCode | isFather | status |
| ---- | --------- | --------- | ------ | ---------- | -------- | ------ |
| 65   | AMERICAN DELI FULL    | 1      |        | 10          | false    | Activo |
| 66   | AMERICAN DELI PATIOS  | 2      |        | 10          | false    | Activo |
| 67   | BASKIN ROBBINS        | 3      |        | 10          | false    | Activo |
| 68   | CAFÉ DUPORT           | 4      |        | 10          | false    | Activo |
| 69   | CAJUN                 | 5      |        | 10          | false    | Activo |
| 70   | EMBUSTER              |  7     |        | 10          | false    | Activo |
| 71   | EL ESPAÑOL            | 8      |        | 10          | false    | Activo |
| 72   | GUS                   | 9      |        | 10          | false    | Activo |
| 73   | KENTUKY FRIEND CHICKEN | 10    |        | 10          | false    | Activo |
| 74   | HELADERÍAS KFC        | 11     |        | 10          | false    | Activo |
| 75   | JUAN VALDEZ           | 12     |        | 10          | false    | Activo |
| 76   | MENESTRAS DEL NEGRO   | 14     |        | 10          | false    | Activo |
| 77   | TROPI BURGER          | 16     |        | 10          | false    | Activo |
| 78   | ARRECIFE              | 18     |        | 10          | false    | Activo |
| 79   | IL CAPPO              | 22     |        | 10          | false    | Activo |
| 80   | CAFÉ ASTORIA          | 23     |        | 10          | false    | Activo |
| 81   | CASA RES              | 25     |        | 10          | false    | Activo |
| 82   | MENESTRAS DEL NEGRO YACHAY     | 26     |        |  10           |false   | Activo |
| 83   | LA ESPAÑOLA YACHAY    | 38     |        | 10          | false    | Activo |
| 84   | DOLCE INCONTRO        | 28     |        | 10          | false    | Activo |
| 85   | IL CAPPO N            | 34     |        |  10         | false    | Activo |
| 86   | FEDERER               | 35     |        | 10          | false    | Activo |
| 87   | BASKIN ROBBINS 1      | 36     |        | 10          | false    | Activo |
| 88   | CINNABON              | 37     |        | 10          | false    | Activo |
| 89   | NOVOENVENTO           | 38     |        | 10          | false    | Activo |




## 3. Riesgos

- Si no se han creado el registro de prefijo y el registro de catálogo como hijo del prefijo, no será posible agregar nuevos registros a la colección de catálogos.
- Los catálogos padre deben ser creados siempre en el mismo orden, caso contrario no funcionará el flujo del sistema.

---

**Fecha de Creación:** Septiembre 1014  
**Autor:** Alba Soto
