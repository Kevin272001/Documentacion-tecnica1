# Catálogo

## 1. Arquitectura

La arquitectura utilizada para el desarrollo back-end del sistema es la arquitectura hexagonal, también conocida como arquitectura de puertos y adaptadores, es un patrón de diseño de software que tiene como objetivo principal separar la lógica del negocio de los detalles de implementación técnica.

La arquitectura hexagonal brinda los siguientes beneficios:

1. Separar la lógica de negocio del resto del sistema
2. Permitir la integración de diferentes tecnologías
3. Facilitar la realización de pruebas unitarias.
4. Mejorar la escalabilidad y el rendimiento

![arquitectura](/mxp-integration/configurator//assets/arquitectura.png)

### 1.1 Componentes de la arquitectura hexagonal

**Dominio**:
El núcleo contiene la lógica de negocio y las reglas de negocio que definen el comportamiento de la aplicación. Este componente es independiente de la tecnología y se comunica con el mundo exterior a través de interfaces definidas. Por lo tanto, se centra en definir las reglas de negocio y la lógica necesaria para resolver el problema.

**Puertos:** Se centra en definir las reglas de negocio y la lógica necesaria para resolver el problema que se quiere abordar.
Existen 2 tipos de puerto:

- Los puertos de entrada (input ports), son los que permiten la entrada de datos en la aplicación.

- Los puertos de salida (output ports), son los encargados de permitir la salida de datos.

**Adaptadores**: Son los componentes que se encargan de implementar los puertos definidos en el Dominio, permitiendo que la aplicación se comunique con el mundo exterior. Los adaptadores son específicos de la tecnología subyacente y pueden ser reemplazados sin afectar al resto del sistema.

**Infraestructura:** Esta capa es específica de la tecnología y puede ser reemplazada sin afectar al resto del sistema. Los cuales pueden ser sistemas de almacenamiento de datos, servidores de correo electrónico, sistemas de autenticación y otros sistemas de terceros.

"En general, esta metodología puede ser una excelente opción para proyectos de software complejos o de larga duración, donde la flexibilidad y la mantenibilidad son fundamentales."

### Bibliografía

- https://blog.hubspot.es/website/que-es-arquitectura-hexagonal
- https://medium.com/@edusalguero/arquitectura-hexagonal-59834bb44b7f
- https://thepower.education/blog/que-es-arquitectura-hexagonal-en-programacion
