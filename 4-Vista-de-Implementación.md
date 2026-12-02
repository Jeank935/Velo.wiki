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
