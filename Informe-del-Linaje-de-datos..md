# Informe General de Linaje de Datos (Data Lineage)
**Sistema de Analítica Geográfica Comercial y Operativa (Lojagas)**

## 1. Objetivo del Linaje de Datos
El presente informe detalla el ciclo de vida, la trazabilidad y la transformación de la información dentro de la arquitectura del sistema Lojagas. El objetivo principal de este flujo es garantizar la ingesta, limpieza, procesamiento y visualización de datos geográficos y comerciales, cumpliendo con la restricción arquitectónica fundamental: **el aislamiento absoluto del *core* transaccional (Odoo ERP) para evitar la degradación de su rendimiento operativo**.

## 2. Descripción del Flujo de Datos (Pipeline Arquitectónico)
El ciclo de vida de los datos se estructura en cinco fases lógicas secuenciales, operando bajo un modelo de procesamiento tipo *Pipeline* (tubería de datos):

<img width="1925" height="398" alt="linaje de datos" src="https://github.com/user-attachments/assets/380ba670-531f-4e8a-977c-e615d91f8824" />


### Fase 1: Orígenes de Datos (Data Sources)
La arquitectura consume información de tres fuentes heterogéneas:
*   **Odoo ERP (Core Transaccional):** Actúa como la "Fuente Única de Verdad" (*Single Source of Truth*) para los datos maestros y transaccionales del negocio.
*   **Datos Externos (Competidores):** Información estructurada (archivos plana o APIs de terceros) que provee inteligencia de mercado sobre la presencia de la competencia.
*   **Servicios Geoespaciales Cloud (OSM / Mapbox):** Proveedores externos (SaaS) que suministran las coordenadas de geolocalización y los mapas base (Tiles).

### Fase 2: Ingesta y Calidad (Ingestion & Data Quality)
Para garantizar el desacoplamiento, los datos no se consultan en tiempo real a la base de datos de Odoo.
*   **Worker Asíncrono (Extracción):** Un componente que se comunica mediante protocolos estándar (JSON/RPC) con Odoo para extraer datos de forma incremental y programada (procesamiento por lotes o *micro-batches*).
*   **Limpieza y Deduplicación:** Antes de la persistencia, los datos atraviesan un componente de validación que estandariza los formatos, elimina registros duplicados y gestiona valores nulos, asegurando la integridad referencial (Cumplimiento norma ISO/IEC 25010 en Adecuación Funcional).

### Fase 3: Almacenamiento y Persistencia (Data Storage)
Los datos validados ("Carga Limpia") son almacenados de forma definitiva en un entorno optimizado para consultas matemáticas espaciales:
*   **Base de Datos Analítica (PostGIS):** Un clúster independiente configurado con índices espaciales (GiST).
*   **Mapeo a Entidades de Dominio:** La información relacional se transforma en colecciones de dominio orientadas al negocio: *Clientes/Distribuidores*, *Ventas/Productos* y polígonos de *Zonas Territoriales/Competidores*.

### Fase 4: Capa de Procesamiento (Data Processing)
Las entidades persistidas son consumidas por dos motores de lógica de negocio (Capa de Control) que actúan en paralelo:
*   **Motor GIS (Analizador Espacial):** Consume las entidades y las cruza con las coordenadas de servicios externos (Mapbox/OSM) para procesar cálculos de geolocalización, densidad poblacional, polígonos de influencia e intersecciones de competencia.
*   **Motor KPI (Servicio de Información Comercial):** Agrupa las métricas de ventas y cobertura, calculando indicadores de rendimiento, brechas de mercado y proyecciones de crecimiento.

### Fase 5: Visualización y Consumo (Boundary / Frontend)
Los datos transformados en conocimiento estratégico son servidos a las interfaces de usuario (Frontend), optimizados para el rendimiento visual:
*   **Visor Cartográfico (Mapas Interactivos):** El Motor GIS no envía tablas, sino que renderiza y transmite **Vectores MVT (Mapbox Vector Tiles)**. Esta táctica arquitectónica permite al cliente dibujar miles de puntos, mapas de calor y *clusters* en el navegador en menos de 2 segundos, sin sobrecargar la memoria del dispositivo.
*   **Tablero Analítico (Dashboards):** El Motor KPI sirve métricas sumarizadas en formato JSON ligero, permitiendo la construcción de resúmenes ejecutivos dinámicos bajo políticas de control de acceso basado en roles (RBAC).

## 3. Conclusión Arquitectónica
Este grafo de dependencias y linaje certifica que la solución para Lojagas es **altamente cohesiva y débilmente acoplada**. Odoo queda protegido en la Fase 1, operando puramente como facturador y ERP, mientras que la pesada carga del álgebra espacial (PostGIS, MVT) y de la analítica de negocios (Rankings, KPIs) ocurre en una infraestructura totalmente apartada (Fases 3 y 4), garantizando estabilidad, seguridad y tolerancia a fallos.

## Modelo De Datos

<img width="968" height="436" alt="image" src="https://github.com/user-attachments/assets/3a87ce14-59ab-4df2-8ee7-93d8822533ce" />


## Diccionarios de Datos (Relaciones Completas)

Se describe la estructura, tipos de datos, restricciones y las relaciones de cardinalidad de cada tabla del modelo relacional.

### Tabla: Dim_ZonaTerritorial

| Campo | Tipo de Dato | Restricciones | Descripción | Relaciones y Cardinalidad |
| :--- | :--- | :--- | :--- | :--- |
| **id_zona** | INT | PK | Identificador único de la zona. | 1 : N con Dim_Cliente (Contiene)<br>1 : N con Dim_Distribuidor (Asigna)<br>1 : N con Dim_Competidor (Evalúa)<br>1 : N con Fact_Ventas (Ubica) |
| **codigo_zona** | VARCHAR(20) | UNIQUE, NOT NULL | Código administrativo o comercial de la zona. | N/A |
| **tipo_zona** | VARCHAR(50) | NOT NULL | Clasificación (ej: urbana, rural, prioritaria). | N/A |
| **geometria_poligono** | GEOMETRY | NOT NULL | Polígono geoespacial en formato PostGIS (SRID: 4326). | N/A |
| **potencial_mercado** | DECIMAL | NULL | Valor calculado del potencial económico de la zona. | N/A |

### Tabla: Dim_Cliente

| Campo | Tipo de Dato | Restricciones | Descripción | Relaciones y Cardinalidad |
| :--- | :--- | :--- | :--- | :--- |
| **id_cliente** | INT | PK | Identificador único del cliente en el motor analítico. | 1 : N con Fact_Ventas (Realiza compras) |
| **id_odoo_cliente** | INT | UNIQUE, NOT NULL | Identificador de sincronización con Odoo ERP. | N/A |
| **nombre** | VARCHAR(150) | NOT NULL | Razón social o nombre del cliente. | N/A |
| **tipo_cliente** | VARCHAR(50) | NULL | Categoría del cliente (ej: B2B, B2C, corporativo). | N/A |
| **ubicacion_punto** | GEOMETRY | NOT NULL | Coordenada espacial (Punto) de la ubicación física. | N/A |
| **estado_atencion** | BOOLEAN | NOT NULL | True si es cliente activo, False si es inactivo/huérfano. | N/A |
| **id_zona** | INT | FK | Llave foránea a Dim_ZonaTerritorial. | N : 1 con Dim_ZonaTerritorial (Pertenece a una Zona) |

### Tabla: Dim_Distribuidor

| Campo | Tipo de Dato | Restricciones | Descripción | Relaciones y Cardinalidad |
| :--- | :--- | :--- | :--- | :--- |
| **id_distribuidor** | INT | PK | Identificador único del distribuidor. | 1 : N con Fact_Ventas (Gestiona despachos) |
| **id_odoo_distribuidor** | INT | UNIQUE, NOT NULL | Identificador de sincronización con Odoo ERP. | N/A |
| **nombre** | VARCHAR(150) | NOT NULL | Nombre o razón social del socio distribuidor. | N/A |
| **ubicacion_punto** | GEOMETRY | NOT NULL | Coordenada central de operaciones del distribuidor. | N/A |
| **capacidad_operativa** | INT | NULL | Cantidad máxima de cilindros/entregas por día. | N/A |
| **id_zona** | INT | FK | Llave foránea a Dim_ZonaTerritorial (Zona asignada). | N : 1 con Dim_ZonaTerritorial (Asignado a una Zona) |

### Tabla: Dim_Competidor

| Campo | Tipo de Dato | Restricciones | Descripción | Relaciones y Cardinalidad |
| :--- | :--- | :--- | :--- | :--- |
| **id_competidor** | INT | PK | Identificador único de la competencia. | N/A |
| **nombre_comercial** | VARCHAR(150) | NOT NULL | Marca comercial del competidor. | N/A |
| **ubicacion_punto** | GEOMETRY | NOT NULL | Coordenada de ubicación del punto de venta/bodega competidora. | N/A |
| **nivel_presencia** | VARCHAR(50) | NULL | Clasificación subjetiva (Alta, Media, Baja). | N/A |
| **id_zona** | INT | FK | Llave foránea a Dim_ZonaTerritorial. | N : 1 con Dim_ZonaTerritorial (Ubicado en una Zona) |

### Tabla: Dim_Producto

| Campo | Tipo de Dato | Restricciones | Descripción | Relaciones y Cardinalidad |
| :--- | :--- | :--- | :--- | :--- |
| **id_producto** | INT | PK | Identificador único del producto. | 1 : N con Fact_Ventas (Incluido en ventas) |
| **id_odoo_producto** | INT | UNIQUE, NOT NULL | Identificador de sincronización con Odoo ERP. | N/A |
| **nombre_producto** | VARCHAR(150) | NOT NULL | Nombre del producto (ej: Cilindro 15kg). | N/A |
| **categoria** | VARCHAR(100) | NULL | Familia o línea comercial del producto. | N/A |

### Tabla: Dim_Tiempo

| Campo | Tipo de Dato | Restricciones | Descripción | Relaciones y Cardinalidad |
| :--- | :--- | :--- | :--- | :--- |
| **id_tiempo** | INT | PK | Identificador único de la fecha. | 1 : N con Fact_Ventas (Registra transacciones) |
| **fecha_completa** | DATE | NOT NULL | Fecha exacta de la transacción. | N/A |
| **anio** | INT | NULL | Año extraído de la fecha. | N/A |
| **mes** | INT | NULL | Mes extraído de la fecha. | N/A |
| **trimestre** | INT | NULL | Trimestre extraído de la fecha. | N/A |

### Tabla: Fact_Ventas

| Campo | Tipo de Dato | Restricciones | Descripción | Relaciones y Cardinalidad |
| :--- | :--- | :--- | :--- | :--- |
| **id_venta** | INT | PK | Llave subrogada analítica de la transacción. | N/A |
| **id_odoo_venta** | INT | UNIQUE, NOT NULL | ID original de la factura/pedido en Odoo. | N/A |
| **id_cliente** | INT | FK, NOT NULL | Referencia a Dim_Cliente. | N : 1 con Dim_Cliente |
| **id_distribuidor** | INT | FK, NOT NULL | Referencia a Dim_Distribuidor que despachó. | N : 1 con Dim_Distribuidor |
| **id_producto** | INT | FK, NOT NULL | Referencia a Dim_Producto. | N : 1 con Dim_Producto |
| **id_tiempo** | INT | FK, NOT NULL | Referencia a Dim_Tiempo para análisis temporal. | N : 1 con Dim_Tiempo |
| **id_zona** | INT | FK, NOT NULL | Referencia a Dim_ZonaTerritorial (dónde ocurrió la venta). | N : 1 con Dim_ZonaTerritorial |
| **monto_total** | DECIMAL(12,2) | NOT NULL | Valor monetario final de la venta. | N/A |
| **cantidad** | INT | NOT NULL | Volumen de unidades vendidas. | N/A |