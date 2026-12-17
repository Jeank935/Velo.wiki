# Diagrama de Despliegue

![Diagrama de despliegue de Loja Gas con las dependencias internas de ApiAnalitica](https://raw.githubusercontent.com/Jeank935/Velo/f767a69dca2f3f65225c18fa6c27b190fe5465f1/diagramas/despliegue/LojaGas-Despliegue-UML-Final-v4.svg)

## Dependencias internas y uso de puertos

Dentro de `ApiAnalitica`, cada flecha discontinua va del componente que solicita una función al que la proporciona. `APIGateway` utiliza los seis servicios internos. Cuatro de ellos utilizan `RepositorioAnalitico` para acceder a los datos.

Estas flechas no llevan puerto porque representan invocaciones dentro del mismo proceso. Un puerto TCP identifica dónde escucha un servicio para recibir conexiones de red. Por ejemplo, `ServicioTerritorial` invoca a `RepositorioAnalitico` dentro de `ApiAnalitica` sin abrir una conexión TCP entre ambos. Cuando el repositorio consulta PostgreSQL, la comunicación sí sale del contenedor y utiliza el puerto `5432`. Esa conexión se dibuja con una línea continua entre los nodos.

[Descargar el archivo editable en formato Draw.io](https://raw.githubusercontent.com/Jeank935/Velo/2a8348a9663fc12e12510afb7efc5c75cb3d32a7/diagramas/despliegue/LojaGas-Despliegue-UML-Final-v4.drawio)

## Variante de despliegue con identidad corporativa

![Diagrama UML de Loja Gas con Identity Server y Active Directory](https://raw.githubusercontent.com/Jeank935/Velo/953c6cfdb2e780ae461ad6be9ab0d1f95f59dd8e/diagramas/despliegue/LojaGas-Despliegue-UML-Variante-Identidad.svg)

[Descargar la variante editable en Draw.io](https://raw.githubusercontent.com/Jeank935/Velo/953c6cfdb2e780ae461ad6be9ab0d1f95f59dd8e/diagramas/despliegue/LojaGas-Despliegue-UML-Variante-Identidad.drawio) 
## Organización del despliegue

El usuario entra desde el navegador de una computadora o un teléfono. El **proxy inverso** recibe las conexiones públicas y las dirige al servidor web o a `ApiAnalitica`. El servidor web distribuye la aplicación React que presenta el tablero comercial y el visor geográfico.

El nodo **Application Server** aloja Docker Engine. Dentro de este entorno se ejecutan los **tres microservicios**, cada uno en su propio contenedor y con una imagen Docker. PostgreSQL con PostGIS aloja `BaseDatosAnalitica`, utilizada por los tres servicios con permisos acordes a su función.

## Los tres microservicios

| Microservicio | Qué hace | Cuándo interviene |
|---|---|---|
| `ApiAnalitica` | Atiende las consultas del tablero y del visor. Comprueba los permisos, coordina los componentes internos y devuelve los resultados al frontend. | Cuando el usuario aplica filtros, consulta indicadores, solicita recomendaciones o exporta un reporte. |
| `MotorRecomendacion` | Lee los datos analíticos y genera recomendaciones comerciales por zona. | Cuando `ApiAnalitica` solicita recomendaciones para apoyar una decisión comercial. |
| `ProcesoSincronizacion` | Extrae datos de `ApiLojaGas` en Odoo, valida los registros, transforma los datos y actualiza la base analítica. | Durante la actualización de los datos que alimentan el tablero y las recomendaciones. |

El frontend React es el cliente web. El proxy inverso cumple una función de entrada y enrutamiento. PostgreSQL con PostGIS proporciona persistencia y consultas espaciales. Odoo y el geocodificador son sistemas externos. El conteo de tres microservicios corresponde a las unidades de aplicación desplegadas en sus propios contenedores.

## Los ocho componentes internos de ApiAnalitica

En la vista de despliegue, las ocho figuras `«component»` están dentro del contenedor `ApiAnalitica`. Se empaquetan en la misma imagen Docker y comparten el ciclo de despliegue de ese microservicio.

| Componente | Responsabilidad | Ejemplo de uso |
|---|---|---|
| `APIGateway` | Recibe las solicitudes dirigidas a la API, valida el token JWT, aplica permisos por rol y territorio, y registra las operaciones sujetas a auditoría. | Comprueba que una jefatura pueda consultar el cantón solicitado. |
| `ServicioGeocodificacion` | Coordina las consultas al geocodificador externo para obtener una ubicación a partir de una dirección. | Resuelve la ubicación de una dirección que debe mostrarse en el visor. |
| `ServicioRecomendaciones` | Solicita recomendaciones a `MotorRecomendacion` y canaliza la respuesta hacia el tablero. | Envía el contexto de una zona para obtener una recomendación comercial. |
| `ServicioDistribuidores` | Atiende consultas sobre la red de distribuidores y su actividad por territorio. | Muestra los distribuidores asociados a una zona y sus datos disponibles de cupo o consumo. |
| `ServicioRendimientoZonas` | Atiende consultas de indicadores de desempeño y priorización por zona. | Permite comparar zonas mediante los indicadores del tablero. |
| `ServicioTerritorial` | Consulta límites geográficos y relaciones entre ubicaciones y zonas comerciales. | Identifica a qué zona pertenece una bodega o recupera los límites que se muestran en el mapa. |
| `ServicioExportacion` | Genera reportes CSV con los filtros y permisos aplicados a la consulta. | Exporta los registros de las zonas que el usuario tiene autorizadas. |
| `RepositorioAnalitico` | Centraliza el acceso de `ApiAnalitica` a PostgreSQL con PostGIS mediante consultas parametrizadas. | Recupera los datos filtrados por territorio y las geometrías que necesita el visor. |

`ServicioRecomendaciones` actúa como cliente dentro de `ApiAnalitica`. El cálculo se ejecuta en el contenedor de `MotorRecomendacion`, que constituye uno de los tres microservicios.

## Flujo de operación

1. **Actualizar los datos.** `ProcesoSincronizacion` lee los registros disponibles en Odoo mediante `ApiLojaGas`, los valida y actualiza `BaseDatosAnalitica`.
2. **Abrir el tablero.** El navegador se conecta al proxy inverso, que obtiene los archivos de la aplicación React desde el servidor web.
3. **Consultar una zona.** El usuario aplica filtros en el tablero. El proxy dirige la solicitud a `ApiAnalitica`, donde `APIGateway` comprueba el acceso antes de que los componentes de consulta recuperen los datos autorizados.
4. **Resolver una dirección.** Si la operación requiere geocodificación, `ServicioGeocodificacion` consulta el sistema externo.
5. **Solicitar una recomendación.** `ServicioRecomendaciones` llama a `MotorRecomendacion`. El motor consulta la base analítica y devuelve su resultado para que el tablero pueda mostrarlo.

## Puertos y protocolos

La tabla recoge los puertos TCP de escucha de la arquitectura objetivo. El proxy recibe las conexiones públicas y establece nuevas sesiones TLS con los destinos internos.

| Origen | Destino | Puerto TCP | Protocolo | Alcance |
|---|---|---:|---|---|
| Navegador | Proxy inverso | `443` | HTTPS con TLS 1.3 | Entrada pública |
| Proxy inverso | Servidor web de React | `8080` | HTTPS con TLS 1.3 | Privado |
| Proxy inverso | `ApiAnalitica` | `8082` | HTTPS con TLS 1.3 | Privado |
| `ApiAnalitica` | `SistemaGeocodificacion` | `443` | HTTPS con TLS 1.3 | Salida externa |
| `ApiAnalitica` | `MotorRecomendacion` | `8103` | HTTPS con TLS 1.3 | Privado |
| `ApiAnalitica` | PostgreSQL con PostGIS | `5432` | PostgreSQL sobre TLS 1.3 | Privado |
| `MotorRecomendacion` | PostgreSQL con PostGIS | `5432` | PostgreSQL sobre TLS 1.3 | Privado |
| `ProcesoSincronizacion` | PostgreSQL con PostGIS | `5432` | PostgreSQL sobre TLS 1.3 | Privado |
| `ProcesoSincronizacion` | `ApiLojaGas` en Odoo | `443` | HTTPS con TLS 1.3 | Salida externa |

`ProcesoSincronizacion` inicia sus conexiones hacia Odoo y PostgreSQL. La topología no requiere un puerto de entrada para ese contenedor. El diseño también exige verificar la identidad del servidor en las conexiones cifradas y proteger el volumen persistente y los respaldos con AES-256.

## Justificación de la arquitectura

### Por qué se eligieron tres microservicios

Las tres responsabilidades tienen cargas y momentos de ejecución diferentes. La consulta del tablero exige una respuesta interactiva. La sincronización ejecuta tareas de extracción, validación y carga. El motor procesa los datos para producir recomendaciones. Separarlas en contenedores permite actualizar o reiniciar cada unidad de aplicación por separado y asignarle recursos según su carga. Los tres contenedores comparten el mismo servidor, por lo que también comparten su capacidad y disponibilidad.

### Por qué ApiAnalitica reúne ocho componentes

Los ocho componentes colaboran para atender las solicitudes del tablero bajo las mismas reglas de acceso y dentro del mismo ciclo de despliegue. La división interna permite localizar responsabilidades concretas, como la autorización, la exportación y el acceso a datos. Convertir cada componente en un servicio independiente añadiría llamadas de red, configuraciones y despliegues para operaciones que hoy evolucionan juntas.

### Por qué se usa una base analítica compartida

El diagrama de componentes establece una dependencia común hacia `BaseDatosAnalitica`. El despliegue materializa esa decisión con PostgreSQL y PostGIS. Así, la sincronización carga los datos en un mismo lugar y tanto el tablero como el motor consultan información territorial consolidada. Odoo conserva su papel como fuente oficial de los datos operativos, mientras que las consultas geográficas se ejecutan en la base analítica.

Esta decisión simplifica la infraestructura y facilita mantener consistencia entre las consultas y las recomendaciones. A cambio, los tres servicios dependen de la disponibilidad de PostgreSQL y deben coordinar los cambios en el esquema. Los permisos separados por servicio delimitan las operaciones que cada uno puede realizar. Una futura separación de datos requeriría definir su propiedad y acordar contratos de intercambio entre los microservicios.

### Por qué existe un único punto de entrada público

El proxy inverso concentra el tráfico del navegador y dirige las solicitudes al frontend o a la API. Los enlaces hacia los microservicios y PostgreSQL permanecen en la red privada. Dentro de `ApiAnalitica`, `APIGateway` aplica la autorización por rol y territorio, de modo que el acceso a mapas, indicadores y exportaciones corresponde a los permisos del usuario.

## Cómo leer el archivo Draw.io

| Pestaña | Contenido |
|---|---|
| **01 — Diagrama de despliegue UML** | Muestra los nodos, los entornos de ejecución, los artefactos, los componentes contenidos y los caminos de comunicación. |
| **02 — Trazabilidad arquitectónica** | Relaciona los artefactos desplegables con los elementos lógicos que materializan. |
| **03 — Interfaces lógicas UML** | Muestra los ensamblajes entre componentes. El círculo identifica la interfaz proporcionada y el gancho, la requerida. |
| **04 — Matriz de interfaces** | Detalla los consumidores, proveedores, artefactos, protocolos, puertos y controles asociados a las interfaces `I01` a `I07`. |

Las líneas continuas de la vista de despliegue representan caminos de comunicación. Los círculos y ganchos de la vista lógica representan contratos entre componentes.