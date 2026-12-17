# Vista de despliegue de Loja Gas

El Sistema de Analítica Geográfica Comercial y Operativa consulta datos de Odoo, prepara información territorial y la presenta en un tablero web. El diagrama muestra dónde se ejecuta cada parte del sistema, cómo se comunican los nodos y qué componentes colaboran dentro de `ApiAnalitica`.

![Diagrama UML de despliegue de Loja Gas con las dependencias internas de ApiAnalitica](https://raw.githubusercontent.com/Jeank935/Velo/f767a69dca2f3f65225c18fa6c27b190fe5465f1/diagramas/despliegue/LojaGas-Despliegue-UML-Final-v4.svg)

[Descargar el diagrama principal editable en Draw.io](https://raw.githubusercontent.com/Jeank935/Velo/f767a69dca2f3f65225c18fa6c27b190fe5465f1/diagramas/despliegue/LojaGas-Despliegue-UML-Final-v4.drawio)

## Organización del despliegue

El usuario accede al tablero desde el navegador de una computadora o un teléfono. El proxy inverso recibe las conexiones públicas y dirige las solicitudes al servidor web o a `ApiAnalitica`. El servidor web distribuye la aplicación React que presenta el tablero y el visor geográfico.

`Application Server` es el nodo que aloja Docker Engine y el entorno de PostgreSQL con PostGIS. Dentro de Docker Engine se representan los tres contenedores de aplicación. La anidación permite identificar qué software se ejecuta en cada entorno, qué recursos se comparten y qué servicios necesitan comunicarse por red.

### Los tres microservicios

| Microservicio | Responsabilidad | Despliegue |
|---|---|---|
| `ApiAnalitica` | Atiende las consultas del tablero y del visor. Coordina el acceso a los datos, las exportaciones y las solicitudes de recomendaciones. | Contenedor propio. Recibe tráfico privado desde el proxy por TCP `8082`. |
| `MotorRecomendacion` | Consulta datos analíticos y genera recomendaciones comerciales por zona. | Contenedor propio. Recibe solicitudes de `ApiAnalitica` por TCP `8103`. |
| `ProcesoSincronizacion` | Obtiene datos de `ApiLojaGas` en Odoo con permisos de solo lectura, valida los registros y actualiza la base analítica. | Contenedor propio. Inicia las conexiones hacia Odoo y PostgreSQL. |

La separación responde a tres cargas de trabajo. La consulta del tablero es interactiva, la sincronización se ocupa de actualizar los datos y el motor se encarga del cálculo de recomendaciones. Cada servicio tiene su propia imagen Docker y puede desplegarse o reiniciarse por separado.

## Los ocho componentes de ApiAnalitica

Los ocho componentes se ejecutan dentro del mismo proceso de `ApiAnalitica` y se empaquetan en su imagen Docker.

| Componente | Responsabilidad | Ejemplo |
|---|---|---|
| `APIGateway` | Valida el token JWT, aplica permisos por rol y territorio, y registra operaciones sujetas a auditoría. | Comprueba si una jefatura tiene acceso al cantón solicitado. |
| `ServicioGeocodificacion` | Consulta el geocodificador externo para resolver direcciones. | Obtiene una ubicación para mostrarla en el mapa. |
| `ServicioRecomendaciones` | Solicita recomendaciones a `MotorRecomendacion` y devuelve el resultado al tablero. | Pide recomendaciones para una zona seleccionada. |
| `ServicioDistribuidores` | Consulta la información de la red de distribuidores por territorio. | Recupera los distribuidores asociados a una zona. |
| `ServicioRendimientoZonas` | Consulta indicadores de desempeño y priorización territorial. | Recupera los indicadores necesarios para comparar dos zonas. |
| `ServicioTerritorial` | Consulta límites geográficos y la asignación territorial de las ubicaciones. | Identifica a qué zona pertenece una bodega. |
| `ServicioExportacion` | Genera reportes CSV con los filtros y el alcance autorizado del usuario. | Exporta los registros de las zonas a las que el perfil tiene acceso. |
| `RepositorioAnalitico` | Centraliza el acceso de `ApiAnalitica` a PostgreSQL con PostGIS mediante consultas parametrizadas. | Recupera los datos y las geometrías requeridos por una consulta territorial. |

### Qué significan las flechas internas y por qué no tienen puerto

Las **flechas discontinuas** apuntan del componente que necesita una función al componente que la proporciona. `APIGateway` utiliza los seis servicios internos. `ServicioDistribuidores`, `ServicioRendimientoZonas`, `ServicioTerritorial` y `ServicioExportacion` utilizan `RepositorioAnalitico`.

Estas flechas no llevan puerto porque representan llamadas dentro del mismo proceso. Por ejemplo, `ServicioTerritorial` invoca a `RepositorioAnalitico` sin abrir una conexión TCP entre ambos. Cuando el repositorio consulta PostgreSQL, la comunicación sí sale del contenedor hacia el nodo de base de datos y usa TCP `5432`.

Las **líneas continuas** unen los bordes de los nodos UML y representan los caminos de comunicación de red. Las líneas discontinuas sin flecha vinculan notas al elemento que describen.

## Flujo de operación

1. **Sincronizar los datos.** `ProcesoSincronizacion` lee información de Odoo, valida los registros y actualiza `BaseDatosAnalitica`.
2. **Abrir el tablero.** El navegador entra por el proxy inverso y recibe los archivos de la aplicación React.
3. **Consultar una zona.** El usuario elige un territorio. El proxy envía la solicitud a `ApiAnalitica`, que comprueba los permisos antes de consultar los datos y devolverlos al tablero.
4. **Resolver una ubicación.** Cuando se necesita geocodificar una dirección, `ServicioGeocodificacion` consulta al proveedor externo.
5. **Solicitar una recomendación.** `ServicioRecomendaciones` llama a `MotorRecomendacion` por la red privada. El motor consulta la base analítica y devuelve su resultado a `ApiAnalitica`.

## Puertos y protocolos

Los números corresponden al **puerto TCP del destino** en la arquitectura objetivo.

| Origen | Destino | Puerto | Protocolo | Alcance |
|---|---|---:|---|---|
| Equipo del usuario | Entrada web | `443` | HTTPS con TLS 1.3 | Entrada pública |
| Entrada web | Frontend web | `8080` | HTTPS con TLS 1.3 | Privado |
| Entrada web | Contenedor de `ApiAnalitica` | `8082` | HTTPS con TLS 1.3 | Privado |
| Contenedor de `ApiAnalitica` | Sistema de geocodificación | `443` | HTTPS con TLS 1.3 | Salida externa |
| Contenedor de `ApiAnalitica` | Contenedor de `MotorRecomendacion` | `8103` | HTTPS con TLS 1.3 | Privado |
| Contenedor de `ApiAnalitica` | PostgreSQL con PostGIS | `5432` | PostgreSQL sobre TLS 1.3 | Privado |
| Contenedor de `MotorRecomendacion` | PostgreSQL con PostGIS | `5432` | PostgreSQL sobre TLS 1.3 | Privado |
| Contenedor de `ProcesoSincronizacion` | PostgreSQL con PostGIS | `5432` | PostgreSQL sobre TLS 1.3 | Privado |
| Contenedor de `ProcesoSincronizacion` | Odoo (`ApiLojaGas`) | `443` | HTTPS con TLS 1.3 | Salida externa |

El proxy concentra la entrada pública y establece sesiones TLS independientes con sus destinos internos. El diseño prevé verificar los certificados de los servidores, restringir el acceso a PostgreSQL según el servicio y cifrar el volumen persistente y los respaldos con AES-256.

## Por qué se comparte PostgreSQL con PostGIS

Odoo permanece como fuente de los datos operativos. PostgreSQL con PostGIS aloja los datos derivados y los índices espaciales que necesita la plataforma. `ProcesoSincronizacion` actualiza la base, `ApiAnalitica` la consulta para preparar el tablero y `MotorRecomendacion` utiliza esa misma información para generar recomendaciones.

La base compartida reduce la infraestructura y permite que el tablero y el motor trabajen sobre el mismo conjunto de datos. La contrapartida es que los tres servicios dependen de su disponibilidad y deben coordinar los cambios del esquema. El diseño asigna permisos según las operaciones de cada servicio.

## Pestañas del archivo editable

| Pestaña | Qué documenta |
|---|---|
| **01 — Diagrama de despliegue UML** | Nodos, entornos de ejecución, artefactos, caminos de red y dependencias internas de `ApiAnalitica`. |
| **02 — Trazabilidad arquitectónica** | Relaciones `«manifest»` entre los artefactos y los elementos lógicos que materializan. |
| **03 — Interfaces lógicas UML** | Ensamblajes y dependencias entre componentes. El círculo representa la interfaz proporcionada y el gancho representa la requerida. |
| **04 — Matriz de interfaces** | Consumidores, proveedores, artefactos, puertos y controles asociados a las interfaces `I01` a `I07`. |

## Variante con identidad corporativa

El diagrama principal muestra la validación de tokens y la autorización por rol y territorio en `APIGateway`. La variante detalla el inicio de sesión con un Identity Server y Active Directory. La aplicación web usa OpenID Connect con código de autorización y PKCE. El proxy se comunica con el Identity Server por HTTPS en TCP `8443`, y el Identity Server consulta el directorio corporativo por LDAPS en TCP `636`. La variante conserva los tres microservicios y queda disponible para validar la integración con el entorno corporativo.

[Ver el SVG de la variante de identidad](https://raw.githubusercontent.com/Jeank935/Velo/953c6cfdb2e780ae461ad6be9ab0d1f95f59dd8e/diagramas/despliegue/LojaGas-Despliegue-UML-Variante-Identidad.svg) · [Descargar la variante editable en Draw.io](https://raw.githubusercontent.com/Jeank935/Velo/953c6cfdb2e780ae461ad6be9ab0d1f95f59dd8e/diagramas/despliegue/LojaGas-Despliegue-UML-Variante-Identidad.drawio)