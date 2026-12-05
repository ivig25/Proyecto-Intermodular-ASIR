# 2. Análisis del contexto

## 2.1. Contexto de la organización

UNIFAM (Unión Nacional de Fabricantes de Alfombras, Moquetas, Revestimientos e Industrias Afines y Auxiliares) es una organización vinculada al sector industrial de fabricación de alfombras, moquetas y revestimientos.

Su actividad asociativa permite representar y dar visibilidad a las empresas que forman parte de este ámbito industrial, así como favorecer la colaboración y la difusión de sus productos.

La propuesta de este proyecto se centra en ofrecer a UNIFAM una herramienta digital común que facilite la presentación de los productos de sus empresas asociadas.

## 2.2. Contexto histórico y sectorial

UNIFAM se constituyó el 22 de mayo de 1977, con una composición inicial de 14 empresas. Su trayectoria está relacionada con la evolución de la industria española de alfombras, moquetas y revestimientos.

El sector comprende actividades de fabricación y comercialización de productos textiles destinados al revestimiento y decoración de espacios. En él participan fabricantes y empresas auxiliares que pueden ofrecer productos con distintos materiales, diseños, formatos y características.

La digitalización de la información comercial representa una oportunidad para mejorar la visibilidad de los fabricantes y facilitar el acceso a sus catálogos.

## 2.3. Situación actual y necesidad detectada

La información de los productos de las distintas empresas puede encontrarse repartida entre páginas web individuales, documentos PDF, catálogos y otros soportes.

Esta dispersión puede provocar:

- Dificultad para localizar productos de diferentes fabricantes.
- Falta de uniformidad en la presentación de la información.
- Duplicación de contenidos.
- Mayor esfuerzo para actualizar los catálogos.
- Dificultad para comparar productos y características.
- Ausencia de un punto común de consulta para clientes y visitantes.

La necesidad principal consiste en centralizar la información de los productos sin eliminar la autonomía de cada empresa sobre sus propios contenidos.

## 2.4. Contexto tecnológico

La solución propuesta requiere una infraestructura capaz de alojar una aplicación web, almacenar la información del catálogo y permitir el acceso de diferentes tipos de usuarios.

Se plantea utilizar las siguientes tecnologías:

| Tecnología | Aplicación en el proyecto |
|---|---|
| Linux | Sistema operativo del servidor |
| Docker Compose | Despliegue y gestión de contenedores |
| Apache | Servicio web |
| WordPress | Plataforma de gestión de contenidos |
| PHP | Entorno de ejecución de la aplicación |
| MariaDB | Almacenamiento de la información |
| Git y GitHub | Control de versiones y alojamiento del código |
| MkDocs | Elaboración de la documentación técnica |

Estas tecnologías constituyen la propuesta inicial y podrán ajustarse durante las fases posteriores de diseño e implementación.

## 2.5. Usuarios y partes interesadas

En el funcionamiento de la plataforma se identifican distintos perfiles:

- **UNIFAM:** supervisa y coordina la plataforma común.
- **Empresas asociadas:** aportan información sobre sus productos y mantienen sus catálogos.
- **Administradores de empresa:** gestionan los productos de su propia organización.
- **Administrador general:** mantiene la aplicación, los usuarios y la configuración global.
- **Clientes y visitantes:** consultan libremente los productos publicados.

La plataforma deberá establecer permisos diferenciados para evitar que una empresa pueda modificar información perteneciente a otra.

## 2.6. Factores que condicionan el proyecto

### Factores organizativos

La solución debe adaptarse a la participación de varias empresas y permitir una gestión independiente de sus respectivos catálogos.

### Factores técnicos

La infraestructura debe ofrecer estabilidad, organización de los servicios, almacenamiento estructurado y posibilidades de mantenimiento.

### Factores de seguridad

Es necesario controlar el acceso a las funciones administrativas, proteger las cuentas de usuario y separar los datos de las empresas.

### Factores económicos

Se priorizará el uso de tecnologías de código abierto para reducir los costes de licencias y facilitar la implantación en un entorno de laboratorio.

### Factores de mantenimiento

La solución deberá permitir actualizar sus componentes, realizar copias de seguridad y documentar los procedimientos necesarios para su administración.

## 2.7. Análisis DAFO

| Fortalezas | Debilidades |
|---|---|
| Catálogo centralizado para las empresas asociadas. | Necesidad de recopilar y mantener actualizada la información. |
| Uso de tecnologías de código abierto. | Dependencia de una correcta configuración de permisos. |
| Gestión diferenciada de los catálogos. | Necesidad de formación para los administradores. |
| Infraestructura documentada y organizada. | Alcance inicial limitado a una versión de laboratorio. |

| Oportunidades | Amenazas |
|---|---|
| Mayor visibilidad digital de los fabricantes. | Riesgos de seguridad en aplicaciones web. |
| Acceso más sencillo a los productos del sector. | Información desactualizada o incompleta. |
| Posibilidad de ampliar el catálogo. | Fallos técnicos o pérdida de datos. |
| Mejora de la colaboración entre empresas. | Resistencia al cambio en los procesos de gestión. |

## 2.8. Conclusión del análisis

El análisis del contexto permite identificar la utilidad de una plataforma digital común para organizar y presentar los productos de las empresas asociadas a UNIFAM.

La propuesta responde a la necesidad de centralizar la información, mejorar su accesibilidad y mantener una gestión independiente de los contenidos de cada fabricante.

Desde el punto de vista de ASIR, el reto permite aplicar conocimientos de administración de sistemas, virtualización, servicios web, bases de datos, seguridad, gestión de usuarios y documentación técnica.
