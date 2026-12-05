# 3. Definición del alcance del proyecto

## 3.1. Descripción general

El proyecto consiste en diseñar una infraestructura TI virtualizada y una plataforma web centralizada para UNIFAM, que permita presentar conjuntamente los productos de las empresas asociadas.

La solución facilitará la consulta pública de productos y permitirá que las empresas asociadas gestionen sus propios catálogos mediante cuentas de usuario y permisos diferenciados.

## 3.2. Alcance funcional

El proyecto contempla las siguientes funcionalidades:

- Consulta pública del catálogo de productos sin necesidad de iniciar sesión.
- Visualización de información de cada producto, incluyendo nombre, descripción, empresa, categoría, material e imágenes disponibles.
- Organización y clasificación de productos.
- Gestión de productos por parte de las empresas asociadas.
- Administración global de empresas, usuarios y contenidos.
- Autenticación y gestión de permisos.
- Separación de los datos de cada empresa para impedir modificaciones no autorizadas.
- Documentación técnica de la infraestructura y de la aplicación.

## 3.3. Alcance de infraestructura

Se contempla diseñar e implementar un entorno virtualizado de laboratorio que incluya:

- Sistema operativo Linux.
- Servidor web Apache.
- Aplicación web WordPress y PHP.
- Base de datos MariaDB.
- Contenedores gestionados mediante Docker Compose.
- Configuración de los servicios de red necesarios.
- Acceso administrativo seguro mediante SSH.

## 3.4. Seguridad y mantenimiento

La propuesta incluirá:

- Gestión de usuarios y roles.
- Aplicación del principio de mínimo privilegio.
- Separación de permisos entre empresas.
- Protección de las comunicaciones mediante HTTPS cuando corresponda.
- Configuración básica de cortafuegos.
- Actualización de los componentes.
- Copias de seguridad de la base de datos y los datos necesarios.
- Pruebas de restauración.

## 3.5. Elementos excluidos

Quedan fuera del alcance inicial:

- Pasarela de pagos y comercio electrónico.
- Gestión de pedidos y facturación.
- Control de inventario y logística.
- Integración con sistemas ERP.
- Aplicaciones móviles nativas.
- Despliegue definitivo en producción.
- Alta disponibilidad avanzada.

## 3.6. Tecnologías y herramientas previstas

| Tecnología | Utilidad |
|---|---|
| Linux | Sistema operativo del servidor |
| Docker Compose | Gestión de los servicios virtualizados |
| Apache | Servidor web |
| WordPress | Plataforma web |
| PHP | Tecnología de la aplicación |
| MariaDB | Sistema gestor de bases de datos |
| Git y GitHub | Control de versiones |
| MkDocs | Documentación técnica |

La selección definitiva y la configuración de estas tecnologías se concretarán durante la fase de diseño y desarrollo.

## 3.7. Resultados esperados

Al finalizar el proyecto se espera disponer de:

- Una infraestructura TI virtualizada y documentada.
- Una plataforma web funcional para presentar los productos de UNIFAM.
- Un catálogo común de productos y empresas.
- Gestión diferenciada de usuarios y permisos.
- Una base de datos organizada.
- Medidas básicas de seguridad y copias de respaldo.
- Pruebas que permitan verificar el funcionamiento de la solución.
