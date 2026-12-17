# Vista de despliegue de Loja Gas

El diagrama de despliegue muestra cómo se ejecuta el Sistema de Analítica Geográfica Comercial y Operativa. Sitúa el tablero React, los microservicios y la base analítica, y documenta las conexiones necesarias para consultar Odoo, visualizar información territorial y generar recomendaciones.

![Diagrama de despliegue de Loja Gas con los ocho componentes de ApiAnalitica](https://raw.githubusercontent.com/Jeank935/Velo/2a8348a9663fc12e12510afb7efc5c75cb3d32a7/diagramas/despliegue/LojaGas-Despliegue-UML-Final-v4.svg)

[Descargar el diagrama editable de Draw.io](https://github.com/Jeank935/Velo/blob/main/diagramas/despliegue/LojaGas-Despliegue-UML-Final-v4.drawio)

## Cómo se ejecuta la plataforma

El usuario accede al tablero desde el navegador de una computadora o un teléfono. Un **proxy inverso** recibe las conexiones públicas y dirige las solicitudes al servidor web o a `ApiAnalitica`. El servidor web entrega los archivos de `AplicacionWeb`, una aplicación de página única desarrollada con React.

El **Application Server** aloja Docker Engine y tres microservicios. Cada uno se ejecuta en su propio contenedor a partir de su imagen Docker. PostgreSQL con PostGIS aloja el esquema `BaseDatosAnalitica`, que comparten los tres servicios según sus permisos.

| Microservicio | Responsabilidad |
|---|---|
| `ApiAnalitica` | Atiende las consultas del tablero y del visor. Su `APIGateway` valida los tokens JWT, aplica permisos por rol y territorio, y registra las operaciones sujetas a auditoría. |
| `MotorRecomendacion` | Lee los datos analíticos y genera recomendaciones comerciales por zona. |
| `ProcesoSincronizacion` | Obtiene datos de Odoo con una cuenta de solo lectura, valida los registros y actualiza la base analítica. |

## Secuencia de operación

1. **Actualizar datos desde Odoo.** `ProcesoSincronizacion` inicia la conexión con `ApiLojaGas`, extrae los registros y carga los datos procesados en PostgreSQL.
2. **Abrir el tablero.** El navegador se conecta al proxy por HTTPS. El proxy obtiene la aplicación React del servidor web y la entrega al navegador.
3. **Consultar una zona.** El usuario selecciona filtros en el tablero. El proxy dirige la solicitud a `ApiAnalitica`, que verifica el acceso, consulta PostgreSQL con PostGIS y devuelve los resultados autorizados.
4. **Resolver una ubicación.** Cuando una operación requiere geocodificación, `ApiAnalitica` consulta el servicio externo `SistemaGeocodificacion`.
5. **Pedir una recomendación.** `ApiAnalitica` solicita el análisis a `MotorRecomendacion`. El motor consulta la base analítica y devuelve su resultado para mostrarlo en el tablero.

## Puertos y comunicaciones

Cada número corresponde al puerto TCP de escucha del destino. El proxy concentra la entrada pública y establece una sesión TLS independiente con cada destino interno.

| Origen | Destino | Puerto TCP | Protocolo | Alcance |
|---|---|---:|---|---|
| Navegador | Proxy inverso | `443` | HTTPS con TLS 1.3 | Entrada pública |
| Proxy inverso | Servidor web de React | `8080` | HTTPS con TLS 1.3 | Privado |
| Proxy inverso | `ApiAnalitica` | `8082` | HTTPS con TLS 1.3 | Privado |
| `ApiAnalitica` | `SistemaGeocodificacion` | `443` | HTTPS con TLS 1.3 | Salida externa |
| `ApiAnalitica` | `MotorRecomendacion` | `8103` | HTTPS con TLS 1.3 | Privado |
| `ApiAnalitica`, `MotorRecomendacion` y `ProcesoSincronizacion` | PostgreSQL con PostGIS | `5432` | PostgreSQL sobre TLS 1.3 | Privado |
| `ProcesoSincronizacion` | `ApiLojaGas` en Odoo | `443` | HTTPS con TLS 1.3 | Salida externa |

El diseño exige verificar la identidad del servidor en las conexiones cifradas, limitar el acceso a PostgreSQL a los tres microservicios autorizados y proteger el volumen persistente y los respaldos con AES-256.

## Cómo leer el archivo Draw.io

| Pestaña | Qué muestra |
|---|---|
| **01 - Diagrama de despliegue UML** | Nodos, entornos de ejecución, artefactos y caminos físicos de comunicación. Las líneas continuas indican las conexiones de red. |
| **02 - Trazabilidad arquitectónica** | Relaciones `«manifest»` entre los artefactos desplegables y los elementos lógicos que materializan. |
| **03 - Interfaces lógicas UML** | Ensamblajes entre componentes. El círculo identifica la interfaz proporcionada y el gancho identifica la interfaz requerida. |
| **04 - Matriz de interfaces** | Correspondencia entre los identificadores `I01` a `I07`, sus consumidores y proveedores, los artefactos, los puertos y los controles de transporte. |

Esta vista documenta la arquitectura objetivo. La configuración efectiva de los servicios y del cifrado se comprueba en el entorno de despliegue.