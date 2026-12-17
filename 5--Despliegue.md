# Vista de despliegue de Loja Gas

La plataforma de analítica geográfica de Loja Gas consulta datos comerciales de Odoo, prepara información territorial y la presenta en un tablero web. Esta vista describe la arquitectura objetivo, los entornos donde se ejecuta el software y las conexiones de red entre ellos.

![Diagrama de despliegue UML de Loja Gas con los caminos de comunicación entre nodos](https://raw.githubusercontent.com/Jeank935/Velo/ab876e259ca2847cce7af38698b6919c6f25b5c7/diagramas/despliegue/LojaGas-Despliegue-UML-Final-v4.svg)

[Descargar el diagrama principal editable en Draw.io](https://raw.githubusercontent.com/Jeank935/Velo/ab876e259ca2847cce7af38698b6919c6f25b5c7/diagramas/despliegue/LojaGas-Despliegue-UML-Final-v4.drawio)

## Cómo leer la vista UML

| Elemento | Significado en el diagrama |
|---|---|
| `«device»` | Nodo que representa el equipo físico desde el que accede el usuario. |
| `«node»` | Nodo de la topología, como la entrada web, el servidor de aplicaciones o un sistema externo. |
| `«executionEnvironment»` | Nodo de ejecución anidado, como Docker Engine, el contenedor de `ApiAnalitica` o PostgreSQL con PostGIS. |
| `«artifact»` | Elemento desplegable, como la aplicación React compilada, una imagen Docker o el esquema analítico. |
| `«component»` | Unidad lógica de software, como `APIGateway` o `ServicioTerritorial`. |
| Línea continua | Camino de comunicación entre los bordes de dos nodos. El rótulo indica el protocolo y el puerto TCP del destino. |
| Flecha discontinua | Dependencia de uso. La flecha va del componente consumidor al que proporciona la función. |
| Línea discontinua sin flecha | Enlace de una nota con el elemento al que se refiere. |

Por ejemplo, el camino por TCP `8082` une el **nodo de entrada web** con el **nodo de ejecución de `ApiAnalitica`**. Dentro de ese contenedor se ejecuta `APIGateway`. Para seguir sus dependencias con los demás componentes, consulta la pestaña **03 — Interfaces lógicas UML**.

## Microservicios

El **Application Server** aloja Docker Engine y los tres contenedores de aplicación. Cada microservicio tiene su propia imagen Docker.

| Microservicio | Responsabilidad | Conexión de entrada |
|---|---|---|
| `ApiAnalitica` | Atiende el tablero y el visor, comprueba permisos y coordina las consultas, exportaciones y solicitudes de recomendaciones. | HTTPS privado por TCP `8082` desde la entrada web. |
| `MotorRecomendacion` | Consulta datos analíticos y genera recomendaciones comerciales por zona. | HTTPS privado por TCP `8103` desde `ApiAnalitica`. |
| `ProcesoSincronizacion` | Lee datos de `ApiLojaGas` en Odoo, valida y transforma registros y actualiza la base analítica. | Inicia conexiones salientes hacia Odoo y PostgreSQL. La vista no le asigna un puerto de escucha. |

La separación responde a tres cargas de trabajo. `ApiAnalitica` atiende consultas interactivas, `ProcesoSincronizacion` actualiza los datos y `MotorRecomendacion` ejecuta el análisis solicitado por la API. Cada contenedor puede actualizarse o reiniciarse por separado. El servidor y la base analítica siguen siendo dependencias compartidas.

## Componentes internos de ApiAnalitica

Los ocho componentes se empaquetan en la misma imagen y se ejecutan en el mismo contenedor. La división permite identificar sus responsabilidades dentro de un solo microservicio.

| Componente | Responsabilidad |
|---|---|
| `APIGateway` | Valida el token de acceso JWT, aplica los permisos por rol y territorio y registra operaciones sujetas a auditoría. |
| `ServicioGeocodificacion` | Consulta al geocodificador externo para resolver direcciones y ubicaciones. |
| `ServicioRecomendaciones` | Solicita recomendaciones a `MotorRecomendacion` y canaliza el resultado hacia el tablero. |
| `ServicioDistribuidores` | Atiende las consultas sobre distribuidores y su actividad por territorio. |
| `ServicioRendimientoZonas` | Atiende las consultas de indicadores de desempeño y priorización por zona. |
| `ServicioTerritorial` | Consulta límites geográficos y la asignación territorial de las ubicaciones. |
| `ServicioExportacion` | Genera archivos CSV con los filtros y el alcance autorizado del usuario. |
| `RepositorioAnalitico` | Centraliza el acceso de `ApiAnalitica` a PostgreSQL con PostGIS mediante consultas parametrizadas. |

## Dependencias internas y uso de puertos

Las flechas discontinuas dentro de ApiAnalitica muestran que APIGateway utiliza seis servicios. ServicioDistribuidores, ServicioRendimientoZonas, ServicioTerritorial y ServicioExportacion utilizan RepositorioAnalitico para consultar los datos.

Estas dependencias se realizan mediante invocaciones dentro del proceso de ApiAnalitica. Un puerto TCP identifica un punto de escucha para conexiones de red. Como los componentes se invocan dentro del proceso, sus flechas no llevan puerto. La conexión del contenedor hacia PostgreSQL sí usa TCP 5432. La llamada de ApiAnalitica a MotorRecomendacion cruza a otro contenedor y usa TCP 8103.

## Flujo de operación

1. `ProcesoSincronizacion` lee los datos autorizados de Odoo, valida los registros y actualiza PostgreSQL.
2. El usuario accede desde el navegador. El proxy inverso dirige la solicitud al servidor web, que distribuye el tablero React.
3. Al consultar una zona, el proxy dirige la solicitud a `ApiAnalitica`. `APIGateway` comprueba el acceso y los componentes internos obtienen los datos autorizados.
4. Si la consulta requiere resolver una ubicación, `ApiAnalitica` utiliza el geocodificador externo. Si el usuario solicita recomendaciones, la API consulta a `MotorRecomendacion` y muestra su respuesta en el tablero.

## Fichas por nodo y artefactos

Los cuadros de la derecha del diagrama resumen el entorno, los artefactos y los puertos de cada nodo. Los cuadrados pequeños marcan los puntos de escucha en los extremos receptores de los caminos de red.

| Nodo o entorno | Función y artefacto | Infraestructura | Entrada TCP | Salida TCP |
|---|---|---|---|---|
| Equipo del usuario | Ejecuta el build web `dist/` en el navegador. | Dispositivo del usuario, con recursos variables. | Sin escucha asociada al sistema. | `443` hacia el proxy. |
| Entrada web | Proxy inverso. Configuración de enrutamiento y HTTPS/TLS propuesta. | VM Linux del piloto, con recursos compartidos. | `443` público por HTTPS con TLS 1.3. | `8080` al frontend y `8082` a la API. |
| Frontend web | Distribuye `dist/`, generado con React y Vite. | Servidor web en la VM del piloto. | `8080` privado por HTTPS con TLS 1.3. | Responde al proxy en la conexión establecida. |
| Application Server y Docker Engine | Aloja los tres contenedores. PostgreSQL se representa como otro entorno dentro del mismo servidor. | Una VM Linux con 4 vCPU, 8 GiB de RAM y 160 GiB SSD como perfil inicial del piloto. | Los servicios asignan sus propios puertos. | Red privada y salidas indicadas por servicio. |
| `ApiAnalitica` | Imagen OCI propuesta. Empaqueta el gateway y los ocho componentes internos en total. | Contenedor en Docker Engine. | `8082` privado por HTTPS con TLS 1.3 desde el proxy. | `443` al geocodificador, `8103` al motor y `5432` a PostgreSQL. |
| `MotorRecomendacion` | Imagen OCI propuesta. Calcula recomendaciones por zona. | Contenedor en Docker Engine. | `8103` privado por HTTPS con TLS 1.3 desde `ApiAnalitica`. | `5432` a PostgreSQL. |
| `ProcesoSincronizacion` | Imagen OCI propuesta. Extrae registros de Odoo, los valida y actualiza la base analítica. | Contenedor en Docker Engine. | Sin puerto de escucha asignado. | `443` a Odoo y `5432` a PostgreSQL. |
| PostgreSQL con PostGIS | Almacén analítico. El DDL de referencia está en la sección 2.2 de la propuesta de datos v8. | Entorno del Application Server con volumen persistente cifrado. PostGIS forma parte del objetivo de despliegue. | `5432` privado, PostgreSQL sobre TLS 1.3. | Responde a los clientes autorizados en la conexión establecida. |
| `SistemaGeocodificacion` | Servicio externo de resolución de ubicaciones. | Infraestructura del proveedor. | `443` por HTTPS con TLS 1.3 como requisito de integración. | Responde a `ApiAnalitica`. |
| Odoo / `ApiLojaGas` | Fuente de los datos operativos. La integración usa una cuenta de solo lectura. | Infraestructura de Loja Gas o su proveedor. | `443` por HTTPS con TLS 1.3 como requisito de integración. | Responde a `ProcesoSincronizacion`. |

Los recursos corresponden al dimensionamiento inicial del piloto y se ajustarán con pruebas de carga. Los puertos numerados son puntos de escucha de los destinos. Las flechas discontinuas dentro de ApiAnalitica representan dependencias en el mismo proceso y no llevan puerto TCP.

[DDL de referencia para PostgreSQL en la propuesta de datos v8](https://github.com/Jeank935/Velo/blob/07f7988/linajeDatos/revision%20de%20datos/01_Propuesta_tecnica_v8.md#22-contrato-f%C3%ADsico-para-postgresql-propuesto).

## Puertos y comunicaciones

| Nodo de origen | Nodo de destino | Puerto TCP de destino | Protocolo | Alcance |
|---|---|---:|---|---|
| Equipo del usuario (navegador) | Entrada web (proxy inverso) | `443` | HTTPS con TLS 1.3 | Entrada pública |
| Entrada web | Frontend web | `8080` | HTTPS con TLS 1.3 | Red privada |
| Entrada web | Contenedor de `ApiAnalitica` | `8082` | HTTPS con TLS 1.3 | Red privada |
| Contenedor de `ApiAnalitica` | `SistemaGeocodificacion` | `443` | HTTPS con TLS 1.3 | Salida externa |
| Contenedor de `ApiAnalitica` | Contenedor de `MotorRecomendacion` | `8103` | HTTPS con TLS 1.3 | Red privada |
| Contenedor de `ApiAnalitica` | PostgreSQL con PostGIS | `5432` | PostgreSQL sobre TLS 1.3 | Red privada |
| Contenedor de `MotorRecomendacion` | PostgreSQL con PostGIS | `5432` | PostgreSQL sobre TLS 1.3 | Red privada |
| Contenedor de `ProcesoSincronizacion` | PostgreSQL con PostGIS | `5432` | PostgreSQL sobre TLS 1.3 | Red privada |
| Contenedor de `ProcesoSincronizacion` | Odoo (`ApiLojaGas`) | `443` | HTTPS con TLS 1.3 | Salida externa |

El proxy concentra la entrada pública y establece conexiones TLS independientes con sus destinos internos. El diseño prevé validar los certificados de los servidores, restringir el acceso a PostgreSQL a los servicios autorizados y usar una cuenta de solo lectura para consultar Odoo. El volumen persistente y los respaldos tienen como requisito el cifrado con AES-256.

## Por qué se comparte PostgreSQL con PostGIS

`BaseDatosAnalitica` proporciona un conjunto común de datos derivados e índices espaciales. Sincronización actualiza esos datos, la API los consulta para mostrar indicadores y el motor los utiliza para generar recomendaciones. Odoo se mantiene como fuente operativa.

Esta decisión reduce la infraestructura necesaria y facilita que el tablero y las recomendaciones utilicen la misma información. Requiere coordinar los cambios del esquema y delimitar los permisos de cada servicio. La disponibilidad de PostgreSQL también condiciona la operación de los tres microservicios.

## Trazabilidad en el archivo editable

| Pestaña | Contenido |
|---|---|
| **01 — Diagrama de despliegue UML** | Nodos, entornos, artefactos, componentes internos y caminos de comunicación. |
| **02 — Trazabilidad arquitectónica** | Relaciones `«manifest»` entre artefactos y los elementos lógicos que materializan. |
| **03 — Interfaces lógicas UML** | Dependencias y ensamblajes entre componentes. El círculo representa la interfaz proporcionada y el gancho la requerida. |
| **04 — Matriz de interfaces** | Consumidores, proveedores, artefactos, puertos y controles asociados a las interfaces `I01` a `I07`. |

## Variante de identidad corporativa

El diagrama principal sitúa la validación de tokens y la autorización territorial en `APIGateway`. La variante documenta la infraestructura propuesta para el inicio de sesión corporativo. Usa OpenID Connect con código de autorización y PKCE, Identity Server en TCP `8443` y Active Directory mediante LDAPS en TCP `636`. El gateway obtiene las claves públicas para verificar los tokens. Esta variante conserva los tres microservicios de negocio y queda disponible para validar la integración con el entorno corporativo.

[Ver el SVG de la variante de identidad corporativa](https://raw.githubusercontent.com/Jeank935/Velo/953c6cfdb2e780ae461ad6be9ab0d1f95f59dd8e/diagramas/despliegue/LojaGas-Despliegue-UML-Variante-Identidad.svg) · [Descargar la variante editable en Draw.io](https://raw.githubusercontent.com/Jeank935/Velo/953c6cfdb2e780ae461ad6be9ab0d1f95f59dd8e/diagramas/despliegue/LojaGas-Despliegue-UML-Variante-Identidad.drawio)