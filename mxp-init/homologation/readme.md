# MAXPOINT INIT

## Homologación de datos

## Introducción

La homologación de datos tiene como objetivo unificar y vincular los registros a través de un proceso estandarizado, asegurando que la información entregada corresponda a la extraída de una fuente de datos específica.



## Descripción del proceso

1. Extraer los datos desde la fuente correspondiente.
2. Los datos extraídos se almacenan asignándoles un identificador único estático, garantizando que cada registro mantenga el mismo identificador en futuras extracciones.
3. Una vez almacenada la información, el proceso de transformación organiza y estructura los datos según los requerimientos del proceso.

### Reglas de homologación

- Se debe enviar los siguientes 4 parámetros de forma obligatoria:

  1. La abreviatura del país
  2. El id de la cadena
  3. Nombre de la entidad a homologar
  4. Un valor que puede ser entero o string

  **Ejemplo de homologación**

            - ECU-10-Category-6d5cb4ef-79cc-e611-80c6-000d3a330947
            - ECU-9-Plus-235

En este ejemplo:

- **ECU:** Abreviatura del país (Ecuador).
- **10/9:** ID de la cadena que vincula a los datos.
- **Category/Plus:** Entidad a homologar.
- **6d5cb4ef-79cc-e611-80c6-000d3a330947:** Valor del dato (puede ser un string o un valor numérico).
