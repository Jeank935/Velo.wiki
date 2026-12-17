# Diagrama de componentes — Vista de desarrollo

<img width="2031" height="1272" alt="Diagrama_componentes_LojaGas" src="https://github.com/user-attachments/assets/a8cc00c1-e563-434f-8f76-6f5fc1db67e7" />


## 1. Alcance

**Componentes incluidos:** `AplicacionWeb`, `ApiAnalitica` (con sus componentes internos), `MotorRecomendacion`, `ProcesoSincronizacion` y `BaseDatosAnalitica`.

**Sistemas externos que aparecen:** `ApiLojaGas` (sobre Odoo) y `SistemaGeocodificacion`.

**No se modelan en este diagrama:**

| Elemento | Motivo |
|---|---|
| Nodos, servidores y contenedores | Pertenecen al diagrama de despliegue. |
| Organización lógica en paquetes y clases de dominio | Se muestran en el diagrama de paquetes. |
| Nombres de las interfaces | Se omiten para no recargar el diagrama. Cada conector se describe en la sección 5. |
| Proveedor de mapas base | No se modela en esta versión del diagrama. |
| Documentación, prototipos y pipelines de CI/CD | No son componentes del sistema. |

## 2. Cómo leer el diagrama

- Cada rectángulo con el icono de componente es un **componente**. Su estereotipo indica el tipo: `«ui»`, `«microservice»`, `«component»`, `«database»` o `«external»`.
- Las **carpetas** agrupan componentes por responsabilidad lógica: `Presentación`, `Acceso y orquestación`, `Recomendación`, `Datos` e `Integración`. Los sistemas externos quedan fuera de las carpetas.
- El diagrama es solo en blanco y negro.

### Notación

| Notación | Significado |
|---|---|
| Rectángulo pequeño sobre el borde de un componente | Puerto. Es un punto de interacción del componente. |
| Círculo con semicírculo (conector de ensamblaje) | El círculo es la interfaz que un componente provee y el semicírculo, la que otro requiere. Unidos, indican que el segundo usa al primero. |
| Flecha continua `«delegate»` | El puerto delega la interacción al componente interno que la atiende. |
| Flecha discontinua de punta abierta | Dependencia de uso (`«use»`) entre componentes internos de `ApiAnalitica`. |
| Rectángulo grande con estereotipo `«microservice»` | Servicio desplegable de forma independiente. Puede contener componentes internos. |
| Nota con la esquina doblada | Comentario o restricción. |

### Puertos

| Puerto | Componente | Posición | Función |
|---|---|---|---|
| `pApi` | `ApiAnalitica` | Arriba | Entrada de la aplicación web. Delega en `APIGateway`. |
| `pGeo` | `ApiAnalitica` | Izquierda | Salida hacia el sistema de geocodificación. Parte de `ServicioGeocodificacion`. |
| `pRec` | `ApiAnalitica` | Abajo | Salida hacia el motor de recomendación. Parte de `ServicioRecomendaciones`. |
| `pDatos` | `ApiAnalitica` | Abajo | Salida hacia la base de datos. Parte de `RepositorioAnalitico`. |

## 3. Resumen de componentes

| Componente | Estereotipo | Carpeta lógica | Responsabilidad |
|---|---|---|---|
| `AplicacionWeb` | `«ui»` | Presentación | SPA adaptable a móvil con mapas y tableros. |
| `ApiAnalitica` | `«microservice»` | Acceso y orquestación | Único punto de entrada del sistema: seguridad, consultas, exportación y acceso a datos. |
| `MotorRecomendacion` | `«microservice»` | Recomendación | Recomendaciones por zona. |
| `ProcesoSincronizacion` | `«microservice»` | Integración | Extrae los datos de la API de Loja Gas, los valida y los carga. |
| `BaseDatosAnalitica` | `«database»` | Datos | Base analítica (PostgreSQL + PostGIS). |
| `ApiLojaGas` | `«external»` | — | API de Loja Gas sobre Odoo. Es la única fuente de datos. |
| `SistemaGeocodificacion` | `«external»` | — | Sistema externo de geocodificación. |

## 4. Detalle por componente

### 4.1 `ApiAnalitica` — componentes internos

| Componente | Descripción |
|---|---|
| `APIGateway` | Autenticación con JWT, roles, alcance territorial y auditoría. Es el único punto de entrada. |
| `ServicioDistribuidores` | Consulta de bodegas, cupos y consumo de los distribuidores. |
| `ServicioRendimientoZonas` | Indicadores y priorización por zona. |
| `ServicioTerritorial` | Límites y zona de cada bodega. |
| `ServicioExportacion` | Exportación de resultados en CSV, respetando el alcance del usuario. |
| `ServicioGeocodificacion` | Cliente del sistema externo de geocodificación. Resuelve por dirección las ubicaciones que faltan. |
| `ServicioRecomendaciones` | Cliente del `MotorRecomendacion`. |
| `RepositorioAnalitico` | Único punto de acceso a la base de datos. Usa consultas parametrizadas y aplica el filtro territorial. |

### 4.2 Otros componentes

| Componente | Descripción |
|---|---|
| `AplicacionWeb` | Interfaz de mapas y tableros. Solo se comunica con `ApiAnalitica`. |
| `MotorRecomendacion` | Lee directamente los datos agregados de `BaseDatosAnalitica`, con un rol de solo lectura. Solo lo consulta `ApiAnalitica`. |
| `ProcesoSincronizacion` | Extrae de `ApiLojaGas` con paginación, valida los datos (incluida la corrección de coordenadas) y los carga en `BaseDatosAnalitica`. Las solicitudes de sincronización manual y su estado se intercambian a través de la base de datos. |
| `BaseDatosAnalitica` | Esquemas `staging`, `analitico`, `territorio` y `seguridad`. |

## 5. Conexiones

### 5.1 Entre componentes (conectores de ensamblaje)

| Componente que requiere | Componente que provee | Qué se intercambia |
|---|---|---|
| `AplicacionWeb` | `ApiAnalitica` (`pApi`) | Consultas de distribuidores, zonas, indicadores y exportación. |
| `ApiAnalitica` (`pGeo`) | `SistemaGeocodificacion` | Geocodificación de direcciones. |
| `ApiAnalitica` (`pRec`) | `MotorRecomendacion` | Solicitud de recomendaciones por zona. |
| `ApiAnalitica` (`pDatos`) | `BaseDatosAnalitica` | Consultas parametrizadas con filtro territorial. |
| `MotorRecomendacion` | `BaseDatosAnalitica` | Lectura de datos agregados. |
| `ProcesoSincronizacion` | `BaseDatosAnalitica` | Carga de datos, bitácora y estado de las sincronizaciones. |
| `ProcesoSincronizacion` | `ApiLojaGas` | Extracción de distribuidores y de sus recursos (`GET /distribuidores` y `GET /distribuidores/{id}/recursos`). |

### 5.2 Delegaciones dentro de `ApiAnalitica`

| Puerto | Componente interno | Sentido |
|---|---|---|
| `pApi` | `APIGateway` | Entrada: el puerto delega en el gateway. |
| `ServicioGeocodificacion` | `pGeo` | Salida: el servicio usa el puerto. |
| `ServicioRecomendaciones` | `pRec` | Salida: el servicio usa el puerto. |
| `RepositorioAnalitico` | `pDatos` | Salida: el repositorio usa el puerto. |

### 5.3 Dependencias `«use»` dentro de `ApiAnalitica`

| Origen | Destino | Significado |
|---|---|---|
| `APIGateway` | `ServicioDistribuidores` | Enruta las consultas de distribuidores, bodegas y cupos. |
| `APIGateway` | `ServicioRendimientoZonas` | Enruta las consultas de indicadores por zona. |
| `APIGateway` | `ServicioTerritorial` | Enruta las consultas de límites y zonas. |
| `APIGateway` | `ServicioExportacion` | Enruta las solicitudes de exportación. |
| `APIGateway` | `ServicioGeocodificacion` | Enruta las solicitudes de geocodificación. |
| `APIGateway` | `ServicioRecomendaciones` | Enruta las solicitudes de recomendaciones. |
| `ServicioDistribuidores` | `RepositorioAnalitico` | Consulta los datos a través del repositorio. |
| `ServicioRendimientoZonas` | `RepositorioAnalitico` | Consulta los datos a través del repositorio. |
| `ServicioTerritorial` | `RepositorioAnalitico` | Consulta los datos a través del repositorio. |
| `ServicioExportacion` | `RepositorioAnalitico` | Consulta los datos a través del repositorio. |

### 5.4 Recorrido de una petición

1. La `AplicacionWeb` llama a `ApiAnalitica` por el puerto `pApi`, que delega en `APIGateway`.
2. El gateway autentica con JWT, comprueba el rol y el alcance territorial, registra la auditoría y enruta la petición al servicio que corresponde.
3. Los servicios de consulta (`ServicioDistribuidores`, `ServicioRendimientoZonas`, `ServicioTerritorial` y `ServicioExportacion`) leen los datos mediante `RepositorioAnalitico`, que accede a `BaseDatosAnalitica` por el puerto `pDatos`.
4. Si la petición es de recomendaciones, `ServicioRecomendaciones` consulta a `MotorRecomendacion` por `pRec`. El motor lee los datos agregados de `BaseDatosAnalitica`.
5. Si la petición es de geocodificación, `ServicioGeocodificacion` consulta a `SistemaGeocodificacion` por `pGeo`.
6. De forma independiente, `ProcesoSincronizacion` extrae los datos de `ApiLojaGas`, los valida y los carga en `BaseDatosAnalitica`.

## 6. Reglas arquitectónicas

1. **Un solo punto de entrada.** Todo acceso desde la `AplicacionWeb` pasa por `pApi` y `APIGateway`.
2. **Un solo acceso a datos en la API.** Solo `RepositorioAnalitico` se conecta con `BaseDatosAnalitica`. Así el filtro territorial y las consultas parametrizadas se aplican siempre.
3. **Sincronización independiente.** `ProcesoSincronizacion` no se conecta con `ApiAnalitica`. Se comunican únicamente a través de `BaseDatosAnalitica`.
4. **El motor no usa el repositorio de la API.** `MotorRecomendacion` lee `BaseDatosAnalitica` por su cuenta. Así se evita una dependencia circular con `ApiAnalitica`, porque solo se pueden conectar puertos.
5. **Sistemas externos con un único responsable.** Solo `ProcesoSincronizacion` habla con `ApiLojaGas` y solo `ServicioGeocodificacion` habla con `SistemaGeocodificacion`.
6. **Comunicación por puertos.** Los microservicios no se conectan a componentes internos de otros. Todo pasa por los puertos.
7. **Sin ciclos.** Las dependencias van de la entrada hacia los datos.
8. **Minimización LOPDP.** No se cargan en `BaseDatosAnalitica` datos personales innecesarios, como las cédulas de los conductores.

## 7. Mantenimiento del diagrama

- Al crear un servicio nuevo dentro de `ApiAnalitica`, agrégalo como componente interno y dibuja su dependencia desde `APIGateway`. Si consulta datos, dibuja también su dependencia hacia `RepositorioAnalitico`.
- Si el nuevo elemento es un microservicio, créale una carpeta propia y conéctalo solo mediante puertos.
- Actualiza las tablas de las secciones 3, 4 y 5 cuando cambie el diagrama.
- Antes de agregar una conexión, comprueba que no rompe las reglas de la sección 6, en especial las de acceso a datos y de sistemas externos.
# Diagrama de paquetes — Vista de desarrollo

<!-- PEGA AQUÍ LA IMAGEN DEL DIAGRAMA (reemplaza la línea siguiente) -->
![Diagrama de paquetes](PEGA_AQUI_LA_IMAGEN)

## 1. Alcance

**Paquetes incluidos:** `Presentación`, `ApiAnalitica`, `MotorRecomendacion`, `ProcesoSincronizacion`, `Datos` y `Compartido`.

**No se modelan en este diagrama:**

| Elemento | Motivo |
|---|---|
| Sistemas externos (`ApiLojaGas` de Odoo, sistema de geocodificación) | El diagrama de paquetes muestra solo la organización lógica del sistema. Los sistemas externos se representan en el diagrama de componentes y en el de despliegue. |
| Nodos, servidores y contenedores | Pertenecen al diagrama de despliegue. |
| Documentación, prototipos y pipelines de CI/CD | No son paquetes de código en compilación. |

## 2. Cómo leer el diagrama

- Cada **carpeta** del diagrama es un paquete. Los paquetes de primer nivel tienen borde grueso y sus subpaquetes, borde fino.
- Si un paquete muestra su contenido, su nombre va en la pestaña. Si no lo muestra, el nombre va dentro del rectángulo.
- Una flecha **A → B** significa que A depende de B.
- El diagrama es solo en blanco y negro. Cada paquete y cada dependencia se distinguen por su estereotipo o por su trazo.

### Elementos contenidos

| Notación | Significado |
|---|---|
| Rectángulo con icono de componente | Componente (servicio, repositorio, gateway). |
| Rectángulo simple | Clase de dominio. |
| Prefijo `+` | Elemento público: es el único visible desde otros paquetes. |

### Dependencias

| Estereotipo | Trazo | Significado |
|---|---|---|
| `«use»` | Discontinuo, sin etiqueta | Dependencia de uso. El estereotipo es opcional, por eso no se escribe. |
| `«access»` | Discontinuo, con etiqueta | El paquete usa los elementos públicos del otro, pero quedan privados en él. No los reexporta. |
| `«import»` | No se dibuja | Hacia `Compartido`. Se indica con una nota para evitar cruces de líneas. |

### Estereotipos de paquete

| Estereotipo | Se aplica a | Motivo |
|---|---|---|
| `«layer»` | `Presentación`, `Datos` | Uso informal para capas. |
| `«subsystem»` | `ApiAnalitica`, `MotorRecomendacion`, `ProcesoSincronizacion` | Son los tres microservicios. |
| `«facade»` | `gateway` | Es el único punto de entrada hacia los servicios. |
| `«modelLibrary»` | `Compartido` | Reúne definiciones reutilizables. |

## 3. Resumen de paquetes

| Paquete | Estereotipo | Responsabilidad |
|---|---|---|
| `Presentación` | `«layer»` | Aplicación web adaptable a móvil (mapas y tableros). |
| `ApiAnalitica` | `«subsystem»` | Único punto de entrada del sistema: seguridad, consultas, exportación y acceso a datos. |
| `MotorRecomendacion` | `«subsystem»` | Reglas y algoritmos de recomendación sobre datos agregados por zona. |
| `ProcesoSincronizacion` | `«subsystem»` | Extrae los datos de la API de Loja Gas, los valida y los carga en la base analítica. |
| `Datos` | `«layer»` | Esquemas de la base de datos analítica (PostgreSQL + PostGIS). |
| `Compartido` | `«modelLibrary»` | Contratos de datos, seguridad (RBAC y LOPDP) y registro de eventos. |

## 4. Detalle por paquete

### 4.1 `Presentación`

| Elemento | Descripción |
|---|---|
| `AplicacionWeb` | SPA adaptable a móvil con mapas y tableros. |

### 4.2 `ApiAnalitica`

| Subpaquete | Elemento | Responsabilidad |
|---|---|---|
| `gateway` `«facade»` | `APIGateway` | Autenticación, roles, alcance territorial y auditoría. |
| `servicios` | `ServicioDistribuidores` | Consulta de distribuidores, bodegas, cupos y estado de cuenta. |
| | `ServicioRendimientoZonas` | Indicadores y priorización por zona. |
| | `ServicioTerritorial` | Límites y zona de cada bodega. |
| | `ServicioExportacion` | Exportación de resultados. |
| `clientes` | `ServicioGeocodificacion` | Cliente del sistema externo de geocodificación. Resuelve las coordenadas faltantes por dirección. |
| | `ServicioRecomendaciones` | Cliente del `MotorRecomendacion`. |
| `persistencia` | `RepositorioAnalitico` | Único punto de acceso a la base de datos. Aplica el filtro territorial y usa consultas parametrizadas. |
| `dominio` | `Distribuidor`, `Bodega`, `Producto`, `Cupo`, `EstadoCuenta`, `Vehiculo`, `Zona`, `Recomendacion` | Entidades del negocio. |

### 4.3 `MotorRecomendacion`

| Subpaquete | Descripción |
|---|---|
| `exposicion` | Recibe las consultas de `ApiAnalitica`. |
| `modelo` | Reglas y algoritmos de recomendación. |
| `acceso a datos` | Lectura de los datos agregados por zona. |

### 4.4 `ProcesoSincronizacion`

| Subpaquete | Descripción |
|---|---|
| `extraccion` | Cliente de `ApiLojaGas` con paginación. |
| `validacion` | Limpieza de datos y reglas de corrección de coordenadas. |
| `carga` | Carga en staging, instantáneas por periodo y bitácora. |

### 4.5 `Datos`

| Subpaquete | Descripción | Quién accede |
|---|---|---|
| `staging` | Datos crudos recibidos de Odoo. | Escribe `ProcesoSincronizacion`. |
| `analitico` | Tablas e instantáneas por periodo. | Escribe `ProcesoSincronizacion`. Leen `ApiAnalitica` y `MotorRecomendacion`. |
| `territorio` | Límites administrativos. | Lee `ApiAnalitica`. |
| `seguridad` | Usuarios, roles y auditoría. | Lee y escribe `ApiAnalitica`. |

### 4.6 `Compartido`

| Contenido | Descripción |
|---|---|
| Contratos de datos | DTOs y esquemas de intercambio. |
| Seguridad | Roles, permisos y filtros territoriales (RBAC), y anonimización (LOPDP). |
| Registro de eventos | Logger estructurado y trazabilidad. |

## 5. Dependencias

### 5.1 Entre paquetes

| Origen | Destino | Tipo | Significado |
|---|---|---|---|
| `Presentación` | `ApiAnalitica` (`gateway`) | `«use»` | La aplicación web entra al sistema solo a través del gateway. |
| `ApiAnalitica` (`persistencia`) | `Datos` | `«use»` | El repositorio lee y escribe en la base analítica. |
| `ApiAnalitica` (`clientes`) | `MotorRecomendacion` | `«use»` | La API consulta las recomendaciones al motor. |
| `MotorRecomendacion` | `Datos` | `«use»` | El motor lee directamente los datos agregados, con un rol de solo lectura. |
| `ProcesoSincronizacion` | `Datos` | `«use»` | La sincronización escribe los datos extraídos de Odoo. |
| `ApiAnalitica`, `MotorRecomendacion`, `ProcesoSincronizacion` | `Compartido` | `«import»` | Reutilizan contratos, seguridad y registro de eventos. No se dibuja. |

### 5.2 Dentro de `ApiAnalitica`

| Origen | Destino | Tipo | Significado |
|---|---|---|---|
| `gateway` | `servicios` | `«use»` | El gateway enruta las consultas ya autenticadas a los servicios. |
| `servicios` | `clientes` | `«use»` | Los servicios piden geocodificación y recomendaciones. |
| `servicios` | `persistencia` | `«use»` | Los servicios consultan los datos a través del repositorio. |
| `servicios` | `dominio` | `«access»` | Usan las entidades internamente, sin exponerlas hacia el gateway. |
| `persistencia` | `dominio` | `«access»` | El repositorio construye las entidades a partir de los datos. |

### 5.3 Recorrido de una petición

1. La `AplicacionWeb` llama a `APIGateway`.
2. El gateway autentica, comprueba el rol y el alcance territorial, registra la auditoría y enruta la petición a un servicio.
3. El servicio consulta los datos mediante `RepositorioAnalitico`, que aplica el filtro territorial y lee en `Datos`.
4. Si hace falta, el servicio apoya su respuesta en un cliente:
   - `ServicioRecomendaciones` consulta a `MotorRecomendacion`, que lee los datos agregados de `Datos`.
   - `ServicioGeocodificacion` resuelve direcciones con el sistema externo de geocodificación.
5. De forma independiente, `ProcesoSincronizacion` extrae los datos de `ApiLojaGas`, los valida y los carga en `Datos`.

## 6. Reglas arquitectónicas

1. **Exclusiones.** No se modelan los sistemas externos, el despliegue ni los artefactos de documentación y CI/CD.
2. **Sin ciclos.** Ningún paquete depende de otro que dependa de él. `Compartido` y `Datos` solo reciben dependencias.
3. **Sincronización independiente.** `ProcesoSincronizacion` no depende de `ApiAnalitica`. Se comunican únicamente a través de `Datos`.
4. **Acceso único a datos desde la API.** Solo `RepositorioAnalitico` accede a `Datos` dentro de `ApiAnalitica`.
5. **El motor no usa el repositorio de la API.** `MotorRecomendacion` lee `Datos` por su cuenta. Así se evita una dependencia circular con `ApiAnalitica`.
6. **Aislamiento entre microservicios.** `ApiAnalitica`, `MotorRecomendacion` y `ProcesoSincronizacion` no importan código interno entre sí. La flecha `clientes` → `MotorRecomendacion` es consumo por API, no importación de código.
7. **Capas sin saltos.** Las dependencias van de `Presentación` hacia `Datos` y siempre hacia abajo o de izquierda a derecha.
8. **Minimización LOPDP.** No se cargan en `Datos` datos personales innecesarios, como las cédulas de los conductores.

## 7. Mantenimiento del diagrama

- Al crear un servicio nuevo, agrégalo al subpaquete `servicios` de `ApiAnalitica` y dibuja sus dependencias.
- Si el nuevo componente es un microservicio, créale un paquete de primer nivel con estereotipo `«subsystem»`.
- Actualiza las tablas de las secciones 4 y 5 cuando cambie el diagrama.
- Antes de agregar una dependencia, comprueba que no rompe las reglas de la sección 6, en especial la de ciclos.
# Diagrama de paquetes — Vista de desarrollo
<img width="1552" height="1111" alt="velo-diagrama-paquetes (1) drawio" src="https://github.com/user-attachments/assets/9ffe4832-1f4f-46b3-b548-caffa85bec61" />

## 1. Alcance

**Paquetes incluidos:** `clients`, `services`, `shared/common-libs`, `data` y `platform`.

**No se modelan en este diagrama:**

| Carpeta | Motivo |
|---|---|
| `assets/`, `diagramas/`, `documentos/`, `linajeDatos/`, `prototipo/` | Son artefactos de documentación y diseño, no paquetes de código en compilación. |
| `ci-cd/` | Contiene pipelines, no paquetes de código en compilación. |
| `infrastructure/` (`cloud-config/`, `container-runtime/`) | No se modela en este diagrama. |

## 2. Cómo leer el diagrama

- Cada **carpeta** del diagrama es un paquete. Los paquetes de capa tienen borde grueso y sus subpaquetes, borde fino.
- Una flecha **A → B** significa que A depende de B.
- El diagrama es solo en blanco y negro, por lo que el tipo de dependencia se distingue por el trazo de la línea:

| Estereotipo | Trazo | Significado |
|---|---|---|
| `«use»` | Discontinuo | Dependencia de uso (compilación / integración). |
| `«import»` | Punteado | Importación de módulos compartidos. |
| `«dev-use»` | Trazo y punto | Uso solo en desarrollo. |

## 3. Resumen de paquetes

| Paquete | Capa | Carpeta en el monorepo | Responsabilidad |
|---|---|---|---|
| `clients` | 1 — Presentación | `clients/` | Aplicaciones cliente: móvil y web. |
| `services` | 2 — Negocio y Acceso | `services/` | Microservicios de entrada, acceso y lógica de negocio. |
| `platform` | 3 — Herramientas de desarrollo | `platform/development-tools/` | Scripts, mocks de API, linters y utilidades de desarrollo. |
| `data` | 5 — Persistencia y esquemas | `data/` | Esquemas, migraciones, índices espaciales y vistas analíticas. |
| `shared / common-libs` | 6 — Módulos compartidos | `shared/common-libs/` | Contratos de datos, RBAC, LOPDP y logger. |

## 4. Detalle por paquete

### 4.1 `clients` — Capa 1: Presentación

| Subpaquete | Descripción |
|---|---|
| `smartphone-app` | Aplicación móvil en React Native. |
| `web-gateway` | Cliente web / SPA (mapas y dashboards). |

### 4.2 `services` — Capa 2: Negocio y Acceso

| Servicio | Responsabilidad |
|---|---|
| `lightweight-proxy` | Proxy de entrada (On-Premise / Cloud). |
| `api-gateway` | Enrutamiento, autenticación, RBAC y filtro territorial. |
| `identity-auth-service` | Identity Server (SSO / SAML2 + LDAP/AD). |
| `territorial-intelligence-service` | Cobertura, concentración y análisis competitivo. |
| `spatial-analytics-gis-service` | Motor GIS (densidad, cobertura, áreas, capas). |
| `commercial-info-service` | Ventas, clientes, distribuidores y tableros. |
| `decision-support-service` | Indicadores, expansión y posicionamiento. |
| `loja-gas-api-consumer-service` | Adaptador de consumo de la API de Loja Gas (datos de Odoo). |
| `geocoding-maps-service` | Geocodificación y servicios de mapas/tiles. |
| `ai-recommendation-engine` | IA de análisis y recomendación. |

### 4.3 `shared / common-libs` — Capa 6: Módulos compartidos

| Subpaquete | Descripción |
|---|---|
| `contracts` | DTOs, esquemas de API y eventos. |
| `security-rbac` | Roles, permisos y filtros territoriales. |
| `compliance-lopdp` | Anonimización y auditoría LOPDP. |
| `observability` | Logger estructurado y trazabilidad. |

### 4.4 `data` — Capa 5: Persistencia y esquemas

| Subpaquete | Descripción |
|---|---|
| `postgresql-spatial` | Esquemas PostGIS, migraciones e índices espaciales. |
| `analytical-stores` | Vistas y tablas analíticas, límites y auditoría. |

### 4.5 `platform` — Capa 3: Herramientas de desarrollo

| Subpaquete | Descripción |
|---|---|
| `development-tools` | Mocks de API, linters, scripts y utilidades de desarrollo. |

## 5. Dependencias

### 5.1 Entre paquetes

| Origen | Destino | Tipo | Significado |
|---|---|---|---|
| `clients` | `services` (`lightweight-proxy`) | `«use»` | Los clientes entran al sistema a través del proxy. |
| `clients` | `shared` (`contracts`) | `«import»` | Los clientes comparten los contratos de datos. |
| `services` | `shared` | `«import»` | Los servicios importan los módulos compartidos. |
| `services` | `data` | `«use»` | Los servicios consultan los esquemas y las vistas de datos. |
| `platform` | `services` | `«dev-use»` | Las herramientas de desarrollo se usan sobre los servicios, solo en desarrollo. |

### 5.2 Dentro de `services`

| Origen | Destino | Tipo | Significado |
|---|---|---|---|
| `lightweight-proxy` | `api-gateway` | `«use»` | El proxy reenvía las peticiones al gateway. |
| `api-gateway` | `identity-auth-service` | `«use»` | El gateway delega la autenticación (SSO / SAML2, LDAP/AD). |
| `api-gateway` | `territorial-intelligence-service` | `«use»` | Enruta las consultas de cobertura y análisis competitivo. |
| `api-gateway` | `spatial-analytics-gis-service` | `«use»` | Enruta las consultas de análisis espacial. |
| `api-gateway` | `commercial-info-service` | `«use»` | Enruta las consultas de ventas, clientes y distribuidores. |
| `decision-support-service` | `spatial-analytics-gis-service` | `«use»` | Los indicadores de decisión se apoyan en el análisis espacial. |
| `ai-recommendation-engine` | `commercial-info-service` | `«use»` | Las recomendaciones usan la información comercial. |
| `commercial-info-service` | `loja-gas-api-consumer-service` | `«use»` | Obtiene los datos de Odoo mediante el adaptador. |
| `spatial-analytics-gis-service` | `geocoding-maps-service` | `«use»` | Usa la geocodificación y los servicios de mapas/tiles. |

### 5.3 Recorrido de una petición

1. Una aplicación cliente (`smartphone-app` o `web-gateway`) llama a `lightweight-proxy`.
2. El proxy reenvía la petición a `api-gateway`.
3. El gateway autentica con `identity-auth-service` y enruta hacia `territorial-intelligence-service`, `spatial-analytics-gis-service` o `commercial-info-service`.
4. Esos servicios se apoyan en otros según su dominio:
   - `commercial-info-service` obtiene los datos de Odoo mediante `loja-gas-api-consumer-service`.
   - `spatial-analytics-gis-service` usa `geocoding-maps-service`.
5. Los servicios leen y escriben en `data`, y reutilizan los módulos de `shared`.

## 6. Reglas arquitectónicas

1. **Exclusiones.** Se omiten `assets`, `diagramas`, `documentos`, `linajeDatos`, `prototipo` y `ci-cd`, porque no son paquetes de código en compilación.
2. **Sin ciclos.** `shared/common-libs` solo recibe dependencias (`«import»`); nunca importa servicios ni clientes.
3. **Aislamiento.** Los microservicios no importan código interno entre sí; se comunican a través de `contracts` o del API Gateway. Las flechas `«use»` entre servicios representan dependencias de integración (consumo por API), no importación de código.

## 7. Mantenimiento del diagrama

- Al crear un servicio nuevo en `services/`, agrégalo al paquete `services` del diagrama y dibuja sus dependencias.
- Actualiza las tablas de las secciones 4 y 5 cuando cambie el diagrama.
- Antes de agregar una dependencia, comprueba que no rompe las reglas de la sección 6, en especial la de ciclos.
