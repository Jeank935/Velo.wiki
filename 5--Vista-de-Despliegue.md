# Vista de despliegue de Loja Gas

La plataforma de analítica geográfica de Loja Gas consulta datos comerciales de Odoo, prepara información territorial y la presenta en un tablero web. Esta vista describe la arquitectura objetivo, los entornos donde se ejecuta el software, los componentes y artefactos de cada nodo y las interfaces de red que los conectan.
<img width="3883" height="2013" alt="Diagrama de despliegue" src="https://github.com/user-attachments/assets/f6bd33d1-e418-4147-8970-422fdcb807e7" />

## Cómo leer la vista UML

| Elemento | Significado en el diagrama |
|---|---|
| `«device»` | Nodo que representa el equipo físico desde el que accede el usuario. |
| `«node»` | Nodo de la topología, como el proxy de entrada, el frontend web, el Application Server o un sistema externo. |
| `«executionEnvironment»` | Entorno donde se ejecuta el software, como el navegador web, Nginx, Docker Engine, cada contenedor o PostgreSQL con PostGIS. |
| `«component»` | Unidad lógica de software, como `APIGateway` o `ServicioTerritorial`. |
| `«engine»` | Componente que agrupa las etapas internas de `ProcesoSincronizacion`. |
| `«database»` | Base de datos `BaseDatosAnalitica`. |
| `«artifact»` | Elemento desplegable, como la aplicación React, `nginx.conf`, una imagen Docker o el esquema de la base de datos. |
| Cuadrado pequeño en el borde | Puerto UML por el que un componente se conecta con el exterior. Aparece en los dos extremos de la conexión. |
| Círculo y semicírculo | Ensamblaje de interfaces. El círculo está del lado del componente que proporciona la interfaz y el semicírculo del lado del que la requiere. |
| Línea continua con ensamblaje | Conexión de red entre dos componentes. El rótulo indica la interfaz, cuando tiene código, y el protocolo. El número indica el puerto TCP del destino. |
| Flecha continua | Secuencia entre las etapas de `ProcesoSincronizacion`. |
| Flecha discontinua entre componentes | Dependencia de uso. La flecha va del componente consumidor al que proporciona la función. |
| Flecha discontinua hacia un artefacto | Relación entre un componente o una base de datos y el artefacto que lo contiene o le da soporte. |
| Línea discontinua sin flecha | Enlace de una nota con el elemento al que se refiere. |

Por ejemplo, la interfaz `I01` une el componente **Reverse Proxy** con `APIGateway`, dentro del contenedor de `ApiAnalitica`, mediante HTTPS por TCP `8082`. Desde `APIGateway`, las flechas discontinuas muestran los seis servicios internos que utiliza.

## Microservicios

El **Application Server** aloja Docker Engine, con los tres contenedores de aplicación, y el entorno de PostgreSQL con PostGIS, situado fuera de Docker Engine. Cada microservicio tiene su propia imagen Docker.

| Microservicio | Responsabilidad | Interfaces |
|---|---|---|
| `ApiAnalitica` | Atiende el tablero y el visor, comprueba permisos y coordina las consultas, exportaciones y solicitudes de recomendaciones. | Recibe `I01` por TCP `8082` desde el proxy. Consume `I02`, `I03` e `I04`. |
| `MotorRecomendacion` | Consulta datos analíticos y genera recomendaciones comerciales por zona. | Recibe `I03` por TCP `8103` desde `ApiAnalitica`. Consume `I05`. |
| `ProcesoSincronizacion` | Lee datos de `ApiLojaGas` en Odoo, los valida y actualiza la base analítica. | Consume `I06` e `I07`. La vista no le asigna un puerto de escucha. |

La separación responde a tres cargas de trabajo. `ApiAnalitica` atiende consultas interactivas, `ProcesoSincronizacion` actualiza los datos y `MotorRecomendacion` ejecuta el análisis solicitado por la API. Cada contenedor puede actualizarse o reiniciarse por separado. El servidor y la base analítica siguen siendo dependencias compartidas.

## Componentes internos de ApiAnalitica

Los ocho componentes se empaquetan en la misma imagen y se ejecutan en el mismo contenedor. La división permite identificar sus responsabilidades dentro de un solo microservicio.

| Componente | Responsabilidad | Utiliza |
|---|---|---|
| `APIGateway` | Valida el token de acceso JWT, aplica los permisos por rol y territorio (RBAC) y registra operaciones sujetas a auditoría. | Los seis servicios internos |
| `ServicioRecomendaciones` | Solicita recomendaciones a `MotorRecomendacion` y canaliza el resultado hacia el tablero. | `MotorRecomendacion` por `I03` |
| `ServicioDistribuidores` | Atiende las consultas sobre distribuidores y su actividad por territorio. | `RepositorioAnalitico` |
| `ServicioRendimientoZonas` | Atiende las consultas de indicadores de desempeño y priorización por zona. | `RepositorioAnalitico` |
| `ServicioTerritorial` | Consulta límites geográficos y la asignación territorial de las ubicaciones. | `RepositorioAnalitico` |
| `ServicioExportacion` | Genera archivos CSV con los filtros y el alcance autorizado del usuario. | `RepositorioAnalitico` |
| `ServicioGeocodificacion` | Consulta al geocodificador externo para resolver direcciones y ubicaciones. | `SistemaGeocodificacion` por `I02` |
| `RepositorioAnalitico` | Centraliza el acceso de `ApiAnalitica` a PostgreSQL con PostGIS mediante consultas parametrizadas. | `BaseDatosAnalitica` por `I04` |

## Etapas internas de ProcesoSincronizacion

Las tres etapas forman parte del mismo microservicio, se empaquetan en la misma imagen y se ejecutan en secuencia.

| Etapa | Responsabilidad | Conexión de red |
|---|---|---|
| `Extracción` | Lee los datos desde `ApiLojaGas` con acceso de solo lectura. | `I07` hacia Odoo |
| `Validación` | Aplica las reglas de calidad y de esquema a los registros extraídos. | Ninguna |
| `Carga` | Escribe los datos validados en la base analítica. | `I06` hacia PostgreSQL |

## Dependencias internas y uso de puertos

Las flechas discontinuas dentro de `ApiAnalitica` muestran que `APIGateway` utiliza seis servicios. `ServicioDistribuidores`, `ServicioRendimientoZonas`, `ServicioTerritorial` y `ServicioExportacion` utilizan `RepositorioAnalitico` para consultar los datos. `ServicioRecomendaciones` y `ServicioGeocodificacion` no pasan por el repositorio, porque se conectan con `MotorRecomendacion` y con el geocodificador externo.

Estas dependencias se realizan mediante invocaciones dentro del proceso de `ApiAnalitica`, por lo que sus flechas no llevan puerto TCP. Lo mismo ocurre con las flechas entre `Extracción`, `Validación` y `Carga`, que son etapas de un mismo microservicio.

Conviene distinguir dos usos de la palabra puerto. Los cuadrados pequeños son puertos UML y marcan el punto de conexión de un componente. Los números, como `8082` o `5432`, son puertos TCP e identifican el punto de escucha del destino. Por eso el número aparece solo junto al extremo receptor.

## Flujo de operación

1. En `ProcesoSincronizacion`, `Extracción` lee los datos autorizados de Odoo (`I07`), `Validación` comprueba los registros y `Carga` actualiza PostgreSQL (`I06`).
2. El usuario accede desde el navegador por TCP `443`. El proxy dirige la solicitud al frontend web, que entrega los archivos estáticos de `AplicacionWeb`. La aplicación se ejecuta en el navegador.
3. Al consultar una zona, el proxy dirige la solicitud a `ApiAnalitica` (`I01`). `APIGateway` comprueba el acceso y el servicio correspondiente obtiene los datos autorizados por medio de `RepositorioAnalitico` (`I04`).
4. Si la consulta requiere resolver una ubicación, `ServicioGeocodificacion` utiliza el geocodificador externo (`I02`).
5. Si el usuario solicita recomendaciones, `ServicioRecomendaciones` consulta a `MotorRecomendacion` (`I03`). El motor lee los datos analíticos (`I05`) y su respuesta se muestra en el tablero.

## Fichas por nodo y artefactos

La tabla resume los componentes y artefactos que muestra el diagrama y añade la infraestructura prevista para el piloto.

| Nodo o entorno | Componente y función | Artefacto | Infraestructura | Entrada TCP | Salida TCP |
|---|---|---|---|---|---|
| Equipo del usuario / Navegador web | `AplicacionWeb`. Cliente web con el dashboard de Loja Gas. | `AplicacionWeb` (React SPA) | Dispositivo del usuario, con recursos variables. | Sin escucha asociada al sistema. | `443` al proxy. |
| Proxy de entrada / Nginx | `Reverse Proxy`. Reenvía solicitudes y termina la sesión TLS 1.3. | `nginx.conf`, con reglas de enrutamiento y TLS | VM Linux del piloto, con recursos compartidos. | `443` público. | `8080` al frontend y `8082` a la API. |
| Frontend web / Servidor web | `AplicacionWeb`. Entrega los archivos estáticos de la SPA. | `AplicacionWeb` (React SPA) | Servidor web en la VM del piloto. | `8080` privado. | Responde al proxy en la conexión establecida. |
| Application Server / Docker Engine | Aloja los tres contenedores. PostgreSQL es otro entorno dentro del mismo servidor. | Los de cada contenedor | Una VM Linux con 4 vCPU, 8 GiB de RAM y 160 GiB SSD como perfil inicial del piloto. | Los servicios asignan sus propios puertos. | Red privada y salidas indicadas por servicio. |
| Contenedor de `ApiAnalitica` | `ApiAnalitica`, con ocho componentes internos. | Imagen Docker de `ApiAnalitica` | Contenedor en Docker Engine. | `8082` privado desde el proxy. | `443` al geocodificador, `8103` al motor y `5432` a PostgreSQL. |
| Contenedor de `MotorRecomendacion` | `MotorRecomendacion`. Calcula recomendaciones por zona. | Imagen Docker de `MotorRecomendacion` | Contenedor en Docker Engine. | `8103` privado desde `ApiAnalitica`. | `5432` a PostgreSQL. |
| Contenedor de `ProcesoSincronizacion` | `ProcesoSincronizacion`, con las etapas `Extracción`, `Validación` y `Carga`. | Imagen Docker de `ProcesoSincronizacion` | Contenedor en Docker Engine. | Sin puerto de escucha asignado. | `443` a Odoo y `5432` a PostgreSQL. |
| PostgreSQL + PostGIS | `BaseDatosAnalitica`. Datos persistentes e índices espaciales. | Esquema de `BaseDatosAnalitica`. Volumen persistente y respaldos (AES-256) | Entorno del Application Server, fuera de Docker Engine. | `5432` privado. | Responde a los clientes autorizados en la conexión establecida. |
| `SistemaGeocodificacion` | `SistemaGeocodificacion`. Geocodificación externa. | A cargo del proveedor externo | Infraestructura del proveedor. | `443`. | Responde a `ApiAnalitica`. |
| Odoo | `ApiLojaGas`. Fuente de los datos operativos, con acceso de solo lectura. | A cargo del proveedor externo | Infraestructura de Loja Gas o su proveedor. | `443`. | Responde a `ProcesoSincronizacion`. |

Los recursos corresponden al dimensionamiento inicial del piloto y se ajustarán con pruebas de carga.

[DDL de referencia para PostgreSQL en la propuesta de datos v8](https://github.com/Jeank935/Velo/blob/07f7988/linajeDatos/revision%20de%20datos/01_Propuesta_tecnica_v8.md#22-contrato-f%C3%ADsico-para-postgresql-propuesto).

## Interfaces, puertos y comunicaciones

| Interfaz | Consumidor | Proveedor | Puerto TCP de destino | Protocolo | Alcance |
|---|---|---|---:|---|---|
| Sin código | `AplicacionWeb` (navegador) | `Reverse Proxy` | `443` | HTTPS con TLS 1.3 | Entrada pública |
| Sin código | `Reverse Proxy` | `AplicacionWeb` (frontend web) | `8080` | HTTPS con TLS 1.3 | Red privada |
| `I01` | `Reverse Proxy` | `APIGateway` de `ApiAnalitica` | `8082` | HTTPS con TLS 1.3 | Red privada |
| `I02` | `ServicioGeocodificacion` de `ApiAnalitica` | `SistemaGeocodificacion` | `443` | HTTPS con TLS 1.3 | Salida externa |
| `I03` | `ServicioRecomendaciones` de `ApiAnalitica` | `MotorRecomendacion` | `8103` | HTTPS con TLS 1.3 | Red privada |
| `I04` | `RepositorioAnalitico` de `ApiAnalitica` | `BaseDatosAnalitica` | `5432` | PostgreSQL sobre TLS 1.3 | Red privada |
| `I05` | `MotorRecomendacion` | `BaseDatosAnalitica` | `5432` | PostgreSQL sobre TLS 1.3 | Red privada |
| `I06` | `Carga` de `ProcesoSincronizacion` | `BaseDatosAnalitica` | `5432` | PostgreSQL sobre TLS 1.3 | Red privada |
| `I07` | `Extracción` de `ProcesoSincronizacion` | `ApiLojaGas` (Odoo) | `443` | HTTPS con TLS 1.3 | Salida externa, solo lectura |

## Seguridad y exposición

- **Acceso público.** El proxy expone el puerto `443` y distribuye las solicitudes al frontend y a la API. TLS 1.3 es un requisito del proyecto.
- **Transporte.** El proxy termina la sesión TLS del navegador y establece una sesión TLS independiente con cada destino. El diseño prevé validar los certificados de los servidores.
- **Puertos privados.** Los puertos `8080`, `8082`, `8103` y `5432` solo admiten conexiones privadas desde los orígenes indicados. Las conexiones hacia Odoo y el geocodificador son salientes por TCP `443`.
- **Control de acceso.** `APIGateway` valida el token JWT, aplica RBAC por territorio y registra operaciones para auditoría.
- **Protección de datos.** El acceso a la base de datos está restringido a los servicios autorizados. El volumen persistente y los respaldos se cifran con AES-256. La consulta a Odoo usa una cuenta de solo lectura.

## Por qué se comparte PostgreSQL con PostGIS

`BaseDatosAnalitica` proporciona un conjunto común de datos derivados e índices espaciales. `ProcesoSincronizacion` actualiza esos datos (`I06`), la API los consulta para mostrar indicadores (`I04`) y el motor los utiliza para generar recomendaciones (`I05`). Odoo se mantiene como fuente operativa.

Esta decisión reduce la infraestructura necesaria y facilita que el tablero y las recomendaciones utilicen la misma información. Requiere coordinar los cambios del esquema y delimitar los permisos de cada servicio. La disponibilidad de PostgreSQL también condiciona la operación de los tres microservicios.

## Trazabilidad en el archivo editable

| Pestaña | Contenido |
|---|---|
| **01 — Diagrama de despliegue UML** | Nodos, entornos, artefactos, componentes internos, puertos TCP y ensamblajes de las interfaces `I01` a `I07`. |
| **02 — Trazabilidad arquitectónica** | Relaciones `«manifest»` entre artefactos y los elementos lógicos que materializan. |
| **03 — Interfaces lógicas UML** | Dependencias y ensamblajes entre componentes, sin los nodos de despliegue. |
| **04 — Matriz de interfaces** | Consumidores, proveedores, artefactos, puertos y controles asociados a las interfaces `I01` a `I07`. |

## Variante de identidad corporativa

El diagrama principal sitúa la validación de tokens y la autorización territorial en `APIGateway`. La variante documenta la infraestructura propuesta para el inicio de sesión corporativo. Usa OpenID Connect con código de autorización y PKCE, Identity Server en TCP `8443` y Active Directory mediante LDAPS en TCP `636`. El gateway obtiene las claves públicas para verificar los tokens. Esta variante conserva los tres microservicios de negocio y queda disponible para validar la integración con el entorno corporativo.

[Ver el SVG de la variante de identidad corporativa](https://raw.githubusercontent.com/Jeank935/Velo/953c6cfdb2e780ae461ad6be9ab0d1f95f59dd8e/diagramas/despliegue/LojaGas-Despliegue-UML-Variante-Identidad.svg) · [Descargar la variante editable en Draw.io](https://raw.githubusercontent.com/Jeank935/Velo/953c6cfdb2e780ae461ad6be9ab0d1f95f59dd8e/diagramas/despliegue/LojaGas-Despliegue-UML-Variante-Identidad.drawio)
