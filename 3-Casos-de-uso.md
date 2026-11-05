# 4. Vista de casos de uso

## 4.1. Catálogo de actores

| Actor | Tipo | Responsabilidad principal |
|---|---|---|
| Gerente Comercial / General | Humano (Primario) | Toma de decisiones estratégicas de expansión, inversión en canales y análisis macro de cobertura. |
| Jefe de Ventas / Distribución | Humano (Primario) | Supervisión territorial de distribuidores, detección de vacíos comerciales y asignación de carteras. |
| Analista de BI / GIS | Humano (Secundario) | Gestión de capas geográficas, auditoría de geocodificación y registro de inteligencia competitiva. |
| Servicio Odoo ERP | Sistema Externo | Proveedor canónico de entidades comerciales (partners, orders, products, invoices) vía RPC/API. |
| Servicio de Geocodificación / MapTiles | Sistema Externo | Proveedor de tiles cartográficos y APIs de geolocalización (Nominatim/OSM/Mapbox). |

## 4.2. Especificación de casos de uso

### Módulo 1: Integración y Calidad de Datos

<img width="1360" height="942" alt="Módulo 1 Integración y Calidad de Datos drawio" src="https://github.com/user-attachments/assets/c5e8805a-90b5-4133-a935-3fc3a5b08857" />



#### CU-1.1 Integrar con Odoo

**Etapa de valor** 1.1 Integración con Odoo  
**Actores involucrados** Administrador del Sistema, Odoo (ERP) («sistema externo»)  
**Prioridad** Crítica  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-1.1.1: Consumir clientes, distribuidores, ventas y productos | • CU-1.1.3: Configurar sincronización controlada o en tiempo real |
| • CU-1.1.2: Usar Odoo como fuente principal de datos |  |
| • CU-1.1.4: Evitar duplicación de datos |  |


##### Descripción del flujo

1. El **Administrador del Sistema** solicita la integración de datos al **Módulo de Integración y Calidad de Datos**. `integrarConOdoo()`
2. El **Módulo de Integración y Calidad de Datos** incluye *consumir clientes, distribuidores, ventas y productos* enviando la petición a **Odoo (ERP)**. `consumirDatosComerciales()`
3. **Odoo (ERP)** entrega los registros solicitados permitiendo *usar Odoo como fuente principal* al **Módulo de Integración y Calidad de Datos**. `usarOdooFuentePrincipal()`
4. El **Módulo de Integración y Calidad de Datos** procesa la carga para *evitar la duplicación de datos* y confirma el éxito al **Administrador del Sistema**. `evitarDuplicacionDatos()`
5. El **Administrador del Sistema** extiende la acción configurando la *sincronización controlada o en tiempo real* en el **Módulo de Integración y Calidad de Datos**. `configurarSincronizacion()`
6. El **Módulo de Integración y Calidad de Datos** aplica la configuración y confirma la sincronización establecida al **Administrador del Sistema**.

#### CU-1.2 Gestionar Datos Geográficos

**Etapa de valor** 1.2 Gestión de Datos Geográficos  
**Actores involucrados** Administrador del Sistema, Servicio de Geocodificación / Mapas («sistema externo»), Fuente de Datos de Competidores («sistema externo»)  
**Prioridad** Crítica  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-1.2.1: Geocodificar direcciones | • CU-1.2.4: Incorporar datos de competidores |
| • CU-1.2.2: Asociar provincia, cantón y zona |  |
| • CU-1.2.3: Cargar límites territoriales |  |


##### Descripción del flujo

1. El **Módulo de Integración y Calidad de Datos** delega la gestión cartográfica al **Motor GIS**.
2. El **Motor GIS** incluye *geocodificar direcciones* enviando las ubicaciones en texto al **Servicio de Geocodificación / Mapas**. `geocodificarDirecciones()`
3. El **Servicio de Geocodificación / Mapas** devuelve las coordenadas permitiendo *asociar provincia, cantón y zona* en el **Motor GIS**. `asociarProvinciaCantonZona()`
4. El **Motor GIS** incluye *cargar límites territoriales* y consolida la base espacial para el **Administrador del Sistema**. `cargarLimitesTerritoriales()`
5. El **Administrador del Sistema** extiende el proceso solicitando *incorporar datos de competidores* al **Motor GIS**. `incorporarDatosCompetidores()`
6. El **Motor GIS** solicita la información a la **Fuente de Datos de Competidores**.
7. La **Fuente de Datos de Competidores** entrega los datos al **Motor GIS** completando el mapa para el **Administrador del Sistema**.

#### CU-1.3 Gestionar Calidad de Datos

**Etapa de valor** 1.3 Calidad de Datos  
**Actores involucrados** Administrador del Sistema, Analista Comercial  
**Prioridad** Alta  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-1.3.1: Detectar direcciones sin ubicar | • CU-1.3.3: Mantener datos actualizados |
| • CU-1.3.2: Validar ubicaciones |  |
| • CU-1.3.4: Conservar integridad de la información |  |


##### Descripción del flujo

1. El **Administrador del Sistema o Analista Comercial** solicita gestionar la calidad de la información al **Módulo de Integración y Calidad de Datos**. `gestionarCalidadDatos()`
2. El **Módulo de Integración y Calidad de Datos** incluye *detectar direcciones sin ubicar* y presenta el reporte de anomalías al **Administrador del Sistema o Analista Comercial**. `detectarDireccionesSinUbicar()`
3. El **Administrador del Sistema o Analista Comercial** revisa el reporte para *validar ubicaciones* corrigiéndolas en el **Módulo de Integración y Calidad de Datos**. `validarUbicaciones()`
4. El **Módulo de Integración y Calidad de Datos** aplica las correcciones para *conservar la integridad de la información* notificando la finalización al **Administrador del Sistema o Analista Comercial**. `conservarIntegridadDeLaInformacion()`
5. El **Administrador del Sistema o Analista Comercial** extiende el flujo solicitando *mantener los datos actualizados* al **Módulo de Integración y Calidad de Datos**. `mantenerDatosActualizados()`
6. El **Módulo de Integración y Calidad de Datos** programa la actualización de los datos y confirma al **Administrador del Sistema o Analista Comercial** que la información está al día.

### Módulo 2: Gestión de Información Comercial

<img width="1157" height="942" alt="m2_Gestión de Información Comercial drawio (1)" src="https://github.com/user-attachments/assets/f328c1fc-3fc2-4463-8863-bc84bb42433c" />


#### CU-2.1 Analizar Ventas

**Etapa de valor** 2.1 Análisis de Ventas  
**Actores involucrados** Analista Comercial, Jefe Comercial  
**Prioridad** Alta  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-2.1.1: Consultar ventas por territorio | • CU-2.1.2: Consultar ventas por producto |
|  | • CU-2.1.3: Consultar ventas por período |
|  | • CU-2.1.4: Generar ranking geográfico de ventas |


##### Descripción del flujo

1. El **Analista Comercial o Jefe Comercial** solicita el análisis de ventas al **Módulo de Gestión de Información Comercial**. `analizarVentas()`
2. El **Módulo de Gestión de Información Comercial** incluye *consultar las ventas por territorio* consolidándolas en el **Tablero Analítico**. `consultarVentaPorTerritorio()`
3. El **Analista Comercial o Jefe Comercial** extiende la interacción consultando las *ventas por producto* en el **Tablero Analítico**. `consultarVentaPorProducto()`
4. El **Tablero Analítico** extiende el flujo filtrando los datos para mostrar las *ventas por período* al **Analista Comercial o Jefe Comercial**. `consultarVentaPorPeriodo()`
5. El **Analista Comercial o Jefe Comercial** extiende la consulta solicitando *generar el ranking geográfico de ventas* al **Tablero Analítico**. `generarRankingGeograficoVentas()`
6. El **Tablero Analítico** ordena las ventas por territorio y presenta el ranking geográfico al  **Analista Comercial o Jefe Comercial**.

#### CU-2.2 Analizar Clientes

**Etapa de valor** 2.2 Análisis de Clientes  
**Actores involucrados** Analista Comercial, Jefe Comercial  
**Prioridad** Alta  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-2.2.1: Consultar clientes por tipo y territorio | • CU-2.2.2: Consultar consumo por zona |
|  | • CU-2.2.3: Analizar concentración de clientes |
|  | • CU-2.2.4: Identificar productos más consumidos por zona |


##### Descripción del flujo

1. El **Analista Comercial o Jefe Comercial** solicita el análisis de clientes al **Módulo de Gestión de Información Comercial**. `analizarClientes()`
2. El **Módulo de Gestión de Información Comercial** incluye *consultar los clientes por tipo y territorio* entregando los resultados al **Tablero Analítico**. `consultarClientePorTipoYTerritorio()`
3. El **Analista Comercial o Jefe Comercial** extiende la consulta solicitando el *consumo por zona* al **Tablero Analítico**. `consultarConsumoPorZona()`
4. El **Tablero Analítico** extiende el análisis procesando la *concentración de clientes* y presentándola al **Analista Comercial o Jefe Comercial**. `analizarConcentracionClientes()`
5. El **Analista Comercial o Jefe Comercial** extiende la consulta solicitando *identificar los productos más consumidos por zona* al **Tablero Analítico**. `identificarProductoMasConsumidoPorZona()`
6. El **Tablero Analítico** cruza el consumo por zona y presenta los productos más consumidos al **Analista Comercial o Jefe Comercial**.

#### CU-2.3 Analizar Distribuidores

**Etapa de valor** 2.3 Análisis de Distribuidores  
**Actores involucrados** Analista Comercial, Jefe Comercial  
**Prioridad** Alta  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-2.3.1: Consultar distribuidores por territorio | • CU-2.3.3: Consultar ventas por distribuidor |
| • CU-2.3.2: Consultar cobertura por distribuidor | • CU-2.3.4: Identificar zonas atendidas por distribuidor |


##### Descripción del flujo

1. El **Analista Comercial o Jefe Comercial** solicita el análisis de los distribuidores al **Módulo de Gestión de Información Comercial**. `analizarDistribuidores()`
2. El **Módulo de Gestión de Información Comercial** incluye *consultar los distribuidores por territorio* delegando los datos al **Tablero Analítico**. `consultarDistribuidorPorTerritorio()`
3. El **Tablero Analítico** incluye *mostrar la cobertura por distribuidor* al **Analista Comercial o Jefe Comercial**. `consultarCoberturaPorDistribuidor()`
4. El **Analista Comercial o Jefe Comercial** extiende la acción solicitando visualizar las *ventas por distribuidor* al **Tablero Analítico**. `consultarVentaPorDistribuidor()`
5. El **Tablero Analítico** extiende el análisis cruzando los datos para *identificar las zonas atendidas por distribuidor* y mostrándoselas al **Analista Comercial o Jefe Comercial**. `identificarZonaAtendidaPorDistribuidor()`

### Módulo 3: Analítica Geoespacial

<img width="1218" height="942" alt="Módulo 3 Analítica Geoespacial" src="https://github.com/user-attachments/assets/b7101125-4c04-495b-8e9f-f48455375381" />


#### CU-3.1 Visualizar Información Geográfica

**Etapa de valor** 3.1 Visualización Geográfica  
**Actores involucrados** Analista Comercial, Jefe Comercial, Gerente General, Servicio de Geocodificación / Mapas («sistema externo»)  
**Prioridad** Alta  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-3.1.1: Mostrar mapas interactivos | • CU-3.1.2: Activar / desactivar capas |
|  | • CU-3.1.3: Mostrar mapas de calor |
|  | • CU-3.1.4: Agrupar puntos (clusters) |


##### Descripción del flujo

1. El **Analista Comercial, Jefe Comercial o Gerente General** solicita la visualización geográfica al **Módulo de Analítica Geoespacial**. `visualizarInformacionGeografica()`
2. El **Módulo de Analítica Geoespacial** incluye *mostrar los mapas interactivos* apoyándose en el **Servicio de Geocodificación / Mapas**. `mostrarMapasInteractivos()`
3. El **Servicio de Geocodificación / Mapas** extiende el flujo procesando la cartografía y habilitando las *capas activables* que presenta al **Analista Comercial, Jefe Comercial o Gerente General**. `activarYDesactivarCapas()`
4. El **Analista Comercial, Jefe Comercial o Gerente General** extiende la acción solicitando ver los *mapas de calor* al **Módulo de Analítica Geoespacial**. `mostrarMapasDeCalor()`
5. El **Módulo de Analítica Geoespacial** extiende la vista renderizando los mapas de calor y aplicando el *agrupamiento de puntos (clusters)*, y los muestra al **Analista Comercial, Jefe Comercial o Gerente General**. `agruparPuntosClusters()`

#### CU-3.2 Realizar Análisis Espacial

**Etapa de valor** 3.2 Análisis Espacial  
**Actores involucrados** Analista Comercial, Jefe Comercial  
**Prioridad** Alta  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-3.2.1: Calcular densidad territorial | • CU-3.2.3: Determinar áreas de influencia por distribuidor |
| • CU-3.2.2: Identificar zonas de baja cobertura | • CU-3.2.4: Cruzar ubicación con variables comerciales |


##### Descripción del flujo

1. El **Analista Comercial o Jefe Comercial** solicita realizar el análisis espacial al **Módulo de Analítica Geoespacial**. `realizarAnalisisEspacial()`
2. El **Módulo de Analítica Geoespacial** incluye *calcular la densidad territorial* delegando el proceso al **Motor GIS**. `calcularDensidadTerritorial()`
3. El **Motor GIS** incluye *identificar zonas de baja cobertura* y presenta los polígonos al **Analista Comercial o Jefe Comercial**. `identificarZonasDeBajaCobertura()`
4. El **Analista Comercial o Jefe Comercial** extiende el análisis solicitando *determinar las áreas de influencia por distribuidor* al **Motor GIS**. `determinarAreasDeInfluencia()`
5. El **Motor GIS** extiende el análisis realizando el *cruce de ubicación con variables comerciales* y entrega el reporte final al **Analista Comercial o Jefe Comercial**. `cruzarUbicacionConVariables()`

#### CU-3.3 Explorar Datos en el Mapa

**Etapa de valor** 3.3 Exploración de Datos  
**Actores involucrados** Analista Comercial, Jefe Comercial, Gerente General  
**Prioridad** Media  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-3.3.1: Navegar dinámicamente por el mapa | • CU-3.3.3: Consultar información por ubicación |
| • CU-3.3.2: Aplicar zoom y ver detalle territorial | • CU-3.3.4: Mostrar información al seleccionar un punto |


##### Descripción del flujo

1. El **Analista Comercial, Jefe Comercial o Gerente General** solicita la exploración de datos al **Módulo de Analítica Geoespacial**. `explorarDatosEnMapa()`
2. El **Módulo de Analítica Geoespacial** incluye *habilitar la navegación dinámica por el mapa* delegando en el **Visor Cartográfico**. `navegarDinamicamente()`
3. El **Visor Cartográfico** incluye *aplicar zoom y detalle territorial* sobre el mapa que explora el **Analista Comercial, Jefe Comercial o Gerente General**. `aplicarZoomYDetalle()`
4. El **Analista Comercial, Jefe Comercial o Gerente General** extiende la interacción realizando una *consulta por ubicación* en el **Visor Cartográfico**. `consultarPorUbicacion()`
5. El **Visor Cartográfico** extiende la interacción desplegando la *información al seleccionar un punto* y la presenta al **Analista Comercial, Jefe Comercial o Gerente General**. `mostrarInformacionPunto()`

### Módulo 4: Inteligencia Comercial Territorial

<img width="1219" height="942" alt="Módulo 4 Inteligencia Comercial Territorial" src="https://github.com/user-attachments/assets/ea50e22d-9b44-49ba-adf8-6472828faca2" />


#### CU-4.1 Gestionar Cobertura Comercial

**Etapa de valor** 4.1 Gestión de Cobertura Comercial  
**Actores involucrados** Jefe Comercial, Analista Comercial  
**Prioridad** Alta  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-4.1.1: Georreferenciar clientes y distribuidores | • CU-4.1.3: Identificar zonas sin atención |
| • CU-4.1.2: Visualizar cobertura comercial propia | • CU-4.1.4: Ver clientes atendidos por zona |


##### Descripción del flujo

1. El **Jefe Comercial o Analista Comercial** solicita gestionar la cobertura comercial al **Módulo de Inteligencia Comercial Territorial**. `gestionarCoberturaComercial()`
2. El **Módulo de Inteligencia Comercial Territorial** incluye *georreferenciar clientes y distribuidores* delegando el cálculo espacial al **Motor GIS**. `georreferenciarClientesYDistribuidores()`
3. El **Motor GIS** incluye *visualizar la cobertura comercial propia* renderizando el mapa para el **Jefe Comercial o Analista Comercial**. `visualizarCoberturaComercialPropia()`
4. El **Jefe Comercial o Analista Comercial** extiende el flujo solicitando *identificar zonas sin atención* al **Motor GIS**. `identificarZonasSinAtencion()`
5. El **Motor GIS** extiende el flujo filtrando los datos para *ver clientes atendidos por zona* y presentándolos al **Jefe Comercial o Analista Comercial**. `verClientesAtendidosPorZona()`

#### CU-4.2 Analizar Concentración

**Etapa de valor** 4.2 Análisis de Concentración  
**Actores involucrados** Jefe Comercial, Analista Comercial  
**Prioridad** Alta  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-4.2.1: Generar mapa de calor de clientes | • CU-4.2.4: Identificar zonas de alta concentración |
| • CU-4.2.2: Generar mapa de calor de distribuidores |  |
| • CU-4.2.3: Generar mapa de calor de competidores |  |


##### Descripción del flujo

1. El **Jefe Comercial o Analista Comercial** solicita analizar la concentración al **Módulo de Inteligencia Comercial Territorial**. `analizarConcentracion()`
2. El **Módulo de Inteligencia Comercial Territorial** incluye *generar mapa de calor de clientes* delegando el procesamiento al **Motor GIS**. `generarMapaCalorClientes()`
3. El **Motor GIS** incluye *generar mapa de calor de distribuidores* renderizando las capas iniciales en el **Visor Cartográfico**. `generarMapaCalorDistribuidores()`
4. El **Visor Cartográfico** incluye *generar mapa de calor de competidores* mostrando todas las capas superpuestas al **Jefe Comercial o Analista Comercial**. `generarMapaCalorCompetidores()`
5. El **Jefe Comercial o Analista Comercial** extiende la acción solicitando *identificar zonas de alta concentración* al **Motor GIS**. `identificarZonasDeAltaConcentracion()`
6. El **Motor GIS** procesa la concentración territorial y presenta las zonas de alta concentración al **Jefe Comercial o Analista Comercial**.

#### CU-4.3 Realizar Análisis Competitivo

**Etapa de valor** 4.3 Análisis Competitivo  
**Actores involucrados** Jefe Comercial, Analista Comercial, Fuente de Datos de Competidores («sistema externo»)  
**Prioridad** Media  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-4.3.1: Registrar y georreferenciar competidores | • CU-4.3.3: Identificar zonas en disputa |
| • CU-4.3.2: Comparar presencia propia vs. competencia |  |


##### Descripción del flujo

1. El **Jefe Comercial o Analista Comercial** solicita realizar el análisis competitivo al **Módulo de Inteligencia Comercial Territorial**. `realizarAnalisisCompetitivo()`
2. El **Módulo de Inteligencia Comercial Territorial** requiere la información externa solicitándola a la **Fuente de Datos de Competidores**.
3. La **Fuente de Datos de Competidores** entrega los datos para *registrar y georreferenciar competidores* en el **Motor GIS**. `registrarYGeorreferenciarCompetidores()`
4. El **Motor GIS** incluye *comparar presencia propia vs. competencia* calculando las brechas y presentando el resultado visual al **Jefe Comercial o Analista Comercial**. `compararPresenciaPropiaVsCompetencia()`
5. El **Jefe Comercial o Analista Comercial** extiende el análisis solicitando *identificar zonas en disputa* al **Motor GIS**. `identificarZonasEnDisputa()`
6. El **Motor GIS** procesa las intersecciones territoriales y entrega el resultado final al **Jefe Comercial o Analista Comercial**.

### Módulo 5: Soporte a la Toma de Decisiones

<img width="1167" height="942" alt="modulo_5_casos_de_uso drawio (1)" src="https://github.com/user-attachments/assets/0a3c9710-9667-4b4e-b9f3-b70aca0c5656" />


#### CU-5.1 Consultar Indicadores Geográficos

**Etapa de valor** 5.1 Indicadores Geográficos  
**Actores involucrados** Gerente General, Jefe Comercial, Analista Comercial  
**Prioridad** Alta  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-5.1.1: Calcular indicadores de cobertura | • CU-5.1.4: Comparar zonas |
| • CU-5.1.2: Calcular indicadores de concentración |  |
| • CU-5.1.3: Calcular indicadores de ventas por zona |  |


##### Descripción del flujo

1. El **Gerente General, Jefe Comercial o Analista Comercial** solicita consultar los indicadores geográficos al **Módulo de Soporte a la Toma de Decisiones**. `consultarIndicadoresGeograficos()`
2. El **Módulo de Soporte a la Toma de Decisiones** incluye *procesar los indicadores de cobertura* delegando el cálculo al **Tablero Analítico**. `calcularIndicadoresCobertura()`
3. El **Tablero Analítico** incluye *procesar los indicadores de concentración* y los consolida en la vista para el **Gerente General, Jefe Comercial o Analista Comercial**. `calcularIndicadoresConcentracion()`
4. El **Tablero Analítico** incluye *procesar los indicadores de ventas por zona* presentando los resultados finales al **Gerente General, Jefe Comercial o Analista Comercial**. `calcularIndicadoresVentasPorZona()`
5. El **Gerente General, Jefe Comercial o Analista Comercial** extiende la consulta solicitando un *comparativo entre zonas* al **Tablero Analítico**. `compararZonas()`
6. El **Tablero Analítico** procesa los indicadores de las zonas seleccionadas y presenta el comparativo al **Gerente General, Jefe Comercial o Analista Comercial**.

#### CU-5.2 Planear Expansión

**Etapa de valor** 5.2 Planeación de Expansión  
**Actores involucrados** Gerente General, Jefe Comercial  
**Prioridad** Alta  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-5.2.1: Identificar zonas con baja cobertura propia | • CU-5.2.4: Priorizar zonas de crecimiento |
| • CU-5.2.2: Identificar zonas con poca competencia |  |
| • CU-5.2.3: Identificar zonas con clientes sin distribuidor |  |


##### Descripción del flujo

1. El **Gerente General o Jefe Comercial** solicita planear la expansión al **Módulo de Soporte a la Toma de Decisiones**. `planearExpansion()`
2. El **Módulo de Soporte a la Toma de Decisiones** incluye *aislar las zonas con baja cobertura propia* delegando el análisis espacial al **Motor GIS**. `identificarZonasBajaCoberturaPropia()`
3. El **Motor GIS** incluye *cruzar las zonas con poca competencia* enviando los polígonos resultantes al **Tablero Analítico**. `identificarZonasPocaCompetencia()`
4. El **Tablero Analítico** incluye *mapear las zonas con clientes sin distribuidor* y muestra el escenario al **Gerente General o Jefe Comercial**. `identificarZonasClientesSinDistribuidor()`
5. El **Gerente General o Jefe Comercial** extiende el análisis solicitando la *priorización de zonas de crecimiento* al **Tablero Analítico**. `priorizarZonasCrecimiento()`
6. El **Tablero Analítico** ordena las zonas según su potencial y presenta la priorización al **Gerente General o Jefe Comercial**.

#### CU-5.3 Evaluar Posicionamiento frente a la Competencia

**Etapa de valor** 5.3 Posicionamiento frente a la Competencia  
**Actores involucrados** Gerente General, Jefe Comercial  
**Prioridad** Media  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-5.3.1: Evaluar posicionamiento territorial propio | • CU-5.3.3: Identificar brechas de cobertura |
| • CU-5.3.2: Evaluar presencia competitiva por zona |  |


##### Descripción del flujo

1. El **Gerente General o Jefe Comercial** solicita evaluar el posicionamiento competitivo al **Módulo de Soporte a la Toma de Decisiones**. `evaluarPosicionamientoFrenteACompetencia()`
2. El **Módulo de Soporte a la Toma de Decisiones** incluye *procesar el posicionamiento territorial propio* delegando los datos base al **Tablero Analítico**. `evaluarPosicionamientoTerritorialPropio()`
3. El **Tablero Analítico** incluye *procesar la presencia competitiva por zona* renderizando la comparativa para el **Gerente General o Jefe Comercial**. `evaluarPresenciaCompetitivaPorZona()`
4. El **Gerente General o Jefe Comercial** extiende la evaluación solicitando *identificar las brechas de cobertura* al **Tablero Analítico**. `identificarBrechasDeCobertura()`
5. El **Tablero Analítico** procesa las diferencias de cobertura y presenta las brechas identificadas al **Gerente General o Jefe Comercial**.

### Módulo 6: Consulta y comunicación comercial

<img width="1271" height="942" alt="Módulo 6 Consulta y comunicación comercial" src="https://github.com/user-attachments/assets/02f74fe4-a309-4b7a-b348-f7792306f542" />


#### CU-6.1 Aplicar Filtros Dinámicos

**Etapa de valor** 6.1 Filtros Dinámicos  
**Actores involucrados** Analista Comercial, Jefe Comercial, Gerente General  
**Prioridad** Alta  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-6.1.1: Filtrar por provincia y cantón | • CU-6.1.2: Filtrar por zona |
|  | • CU-6.1.3: Filtrar por producto y distribuidor |
|  | • CU-6.1.4: Filtrar por período y tipo de cliente |


##### Descripción del flujo

1. El **Analista Comercial, Jefe Comercial o Gerente General** solicita aplicar filtros dinámicos al **Módulo de Consulta y comunicación comercial**. `aplicarFiltrosDinamicos()`
2. El **Módulo de Consulta y comunicación comercial** incluye *filtrar por provincia y cantón* delegando la actualización de la interfaz al **Visor Cartográfico**. `filtrarPorProvinciaYCanton()`
3. El **Analista Comercial, Jefe Comercial o Gerente General** extiende la acción *filtrando por zona* directamente en el **Visor Cartográfico**. `filtrarPorZona()`
4. El **Visor Cartográfico** extiende la acción procesando la vista y *filtrando por producto y distribuidor*, y la presenta al **Analista Comercial, Jefe Comercial o Gerente General**. `filtrarPorProductoYDistribuidor()`
5. El **Visor Cartográfico** extiende la acción segmentando los datos *por período y tipo de cliente* y entregando los resultados finales al **Analista Comercial, Jefe Comercial o Gerente General**. `filtrarPorPeriodoYTipoDeCliente()`

#### CU-6.2 Visualizar Información Ejecutiva

**Etapa de valor** 6.2 Visualización Ejecutiva  
**Actores involucrados** Gerente General, Jefe Comercial  
**Prioridad** Alta  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-6.2.1: Consultar tableros interactivos | • CU-6.2.3: Consultar resúmenes por zona |
| • CU-6.2.2: Visualizar mapas claros para usuarios no técnicos | • CU-6.2.4: Apoyar decisiones estratégicas y operativas |


##### Descripción del flujo

1. El **Gerente General o Jefe Comercial** solicita visualizar la información ejecutiva al **Módulo de Consulta y comunicación comercial**. `visualizarInformacionEjecutiva()`
2. El **Módulo de Consulta y comunicación comercial** incluye *desplegar los tableros interactivos* solicitando el renderizado al **Tablero Analítico**. `consultarTablerosInteractivos()`
3. El **Tablero Analítico** incluye proyectar *mapas claros para usuarios no técnicos* mostrándolos al **Gerente General o Jefe Comercial**. `visualizarMapasClarosUsuariosNoTecnicos()`
4. El **Gerente General o Jefe Comercial** extiende la consulta solicitando los *resúmenes por zona* al **Tablero Analítico**. `consultarResumenesPorZona()`
5. El **Tablero Analítico** extiende el flujo presentando los resúmenes por zona y brindando *apoyo a decisiones estratégicas y operativas* al **Gerente General o Jefe Comercial**. `apoyarDecisionesEstrategicasYOperativas()`

#### CU-6.3 Gestionar Perfiles de Usuario

**Etapa de valor** 6.3 Perfiles de Usuario  
**Actores involucrados** Administrador del Sistema, Gerente General, Jefe Comercial, Analista Comercial  
**Prioridad** Alta  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-6.3.1: Habilitar vista para gerencia | • CU-6.3.3: Permitir consulta ágil sin conocimientos técnicos |
| • CU-6.3.2: Habilitar vista para jefaturas comerciales |  |
| • CU-6.3.4: Controlar acceso según el rol |  |


##### Descripción del flujo

1. El **Administrador del Sistema** solicita gestionar los perfiles de usuario al **Módulo de Consulta y comunicación comercial**. `gestionarPerfilesUsuario()`
2. El **Módulo de Consulta y comunicación comercial** delega la gestión de permisos en el **Gestor de Accesos (IAM)**.
3. El **Gestor de Accesos (IAM)** incluye configurar la *vista para gerencia* otorgando los privilegios globales correspondientes al **Gerente General**. `habilitarVistaParaGerencia()`
4. El **Gestor de Accesos (IAM)** incluye limitar la *vista para jefaturas comerciales* configurando el alcance territorial del **Jefe Comercial** en el **Visor Cartográfico**. `habilitarVistaParaJefaturasComerciales()`
5. El **Gestor de Accesos (IAM)** incluye aplicar el *acceso según el rol* y confirma los permisos al **Administrador del Sistema**. `controlarAccesoSegunRol()`
6. El **Administrador del Sistema** extiende la configuración habilitando una *consulta ágil sin conocimientos técnicos* en el **Módulo de Consulta y comunicación comercial**. `permitirConsultaAgilSinConocimientosTecnicos()`
7. El **Módulo de Consulta y comunicación comercial** habilita la consulta ágil para el **Gerente General**, el **Jefe Comercial** y el **Analista Comercial**.
