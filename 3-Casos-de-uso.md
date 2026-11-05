# 4. Vista de casos de uso

## 4.1. Catálogo de actores

| Actor | Tipo | Responsabilidad principal |
|---|---|---|
| Analista BI | Primario | Toma de decisiones estratégicas de expansión, inversión en canales y análisis macro de cobertura. |
| Jefe de Distribución | Primario | Supervisión territorial de distribuidores, detección de vacíos comerciales y registro de inteligencia competitiva. |
| Administrador del sistema | Primario | Gestión de capas geográficas, auditoría de geocodificación e integración de datos. |
| Servicio Odoo ERP | Secundario | Proveedor de datos y entidades comerciales. |
| Servicio de Geocodificación | Secundario | Proveedor de tiles cartográficos y APIs de geolocalización. |

## 4.2. Especificación de casos de uso

### Módulo 1: Integración y Calidad de Datos

<img width="1337" height="942" alt="Modulo 1 Integración y Calidad de Datos drawio" src="https://github.com/user-attachments/assets/2b6a4972-8639-4256-966f-30c94aabbe58" />


#### CU-1.1 Integrar con Odoo

**Etapa de valor** 1.1 Integración con Odoo  
**Actores involucrados** Administrador del sistema, Servicio Odoo ERP («sistema externo»)  
**Prioridad** Crítica  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-1.1.1: Consumir clientes, distribuidores, ventas y productos | • CU-1.1.2: Configurar sincronización controlada o en tiempo real |
|  | • CU-1.1.3: Incorporar datos de competidores |


##### Descripción del flujo

1. El **Administrador del sistema** solicita la integración de datos al **Sistema**.
2. El **Sistema** incluye *consumir clientes, distribuidores, ventas y productos* enviando la petición al **Servicio Odoo ERP**.
3. El **Servicio Odoo ERP** entrega los registros solicitados al **Sistema**.
4. El **Sistema** procesa la carga y confirma el éxito al **Administrador del sistema**.
5. El **Administrador del sistema** extiende la acción configurando la *sincronización controlada o en tiempo real* en el **Sistema**.
6. El **Administrador del sistema** extiende además la acción solicitando *incorporar datos de competidores* al **Sistema**.
7. El **Sistema** aplica la configuración, incorpora los datos de competidores y confirma al **Administrador del sistema**.

#### CU-1.2 Gestionar Datos Geográficos

**Etapa de valor** 1.2 Gestión de Datos Geográficos  
**Actores involucrados** Administrador del sistema, Servicio de Geocodificación («sistema externo»)  
**Prioridad** Crítica  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-1.2.1: Geocodificar direcciones |  |
| • CU-1.2.2: Asociar provincia, cantón y zona |  |
| • CU-1.2.3: Cargar límites territoriales |  |


##### Descripción del flujo

1. El **Administrador del sistema** solicita la gestión de los datos geográficos al **Sistema**.
2. El **Sistema** incluye *geocodificar direcciones* enviando las ubicaciones en texto al **Servicio de Geocodificación**.
3. El **Servicio de Geocodificación** devuelve las coordenadas permitiendo *asociar provincia, cantón y zona* en el **Sistema**.
4. El **Sistema** incluye *cargar límites territoriales* y consolida la base espacial para el **Administrador del sistema**.

#### CU-1.3 Gestionar Calidad de Datos

**Etapa de valor** 1.3 Calidad de Datos  
**Actores involucrados** Administrador del sistema, Servicio de Geocodificación («sistema externo»)  
**Prioridad** Alta  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-1.3.1: Detectar direcciones sin ubicar | • CU-1.3.3: Mantener datos actualizados |
| • CU-1.3.2: Validar ubicaciones |  |


##### Descripción del flujo

1. El **Administrador del sistema** solicita gestionar la calidad de la información al **Sistema**.
2. El **Sistema** incluye *detectar direcciones sin ubicar* apoyándose en el **Servicio de Geocodificación** y presenta el reporte de anomalías al **Administrador del sistema**.
3. El **Administrador del sistema** revisa el reporte para *validar ubicaciones*, que el **Sistema** contrasta con el **Servicio de Geocodificación**.
4. El **Sistema** aplica las correcciones y notifica la finalización al **Administrador del sistema**.
5. El **Administrador del sistema** extiende el flujo solicitando *mantener los datos actualizados* al **Sistema**.
6. El **Sistema** programa la actualización de los datos y confirma al **Administrador del sistema** que la información está al día.

### Módulo 2: Gestión de Información Comercial

<img width="1163" height="942" alt="Modulo 2 Gestión de Información Comercial drawio" src="https://github.com/user-attachments/assets/39222044-bed5-4fc2-93fc-53cb4a87bebf" />


#### CU-2.1 Analizar Ventas

**Etapa de valor** 2.1 Análisis de Ventas  
**Actores involucrados** Analista BI, Jefe de Distribución, Servicio Odoo ERP («sistema externo»)  
**Prioridad** Alta  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-2.1.1: Consultar ventas por territorio | • CU-2.1.4: Generar ranking geográfico de ventas |
| • CU-2.1.2: Consultar ventas por producto |  |
| • CU-2.1.3: Consultar ventas por período |  |


##### Descripción del flujo

1. El **Analista BI o Jefe de Distribución** solicita el análisis de ventas al **Sistema**.
2. El **Sistema** incluye *consultar las ventas por territorio* obteniendo los datos del **Servicio Odoo ERP**.
3. El **Sistema** incluye *consultar las ventas por producto* con los datos entregados por el **Servicio Odoo ERP**.
4. El **Sistema** incluye *consultar las ventas por período* y presenta los resultados al **Analista BI o Jefe de Distribución**.
5. El **Analista BI o Jefe de Distribución** extiende la consulta solicitando *generar el ranking geográfico de ventas* al **Sistema**.
6. El **Sistema** ordena las ventas por territorio y presenta el ranking geográfico al **Analista BI o Jefe de Distribución**.

#### CU-2.2 Analizar Clientes

**Etapa de valor** 2.2 Análisis de Clientes  
**Actores involucrados** Analista BI, Jefe de Distribución, Servicio Odoo ERP («sistema externo»)  
**Prioridad** Alta  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-2.2.1: Consultar clientes por tipo y territorio | • CU-2.2.3: Analizar concentración de clientes |
| • CU-2.2.2: Consultar consumo por zona | • CU-2.2.4: Identificar productos más consumidos por zona |


##### Descripción del flujo

1. El **Analista BI o Jefe de Distribución** solicita el análisis de clientes al **Sistema**.
2. El **Sistema** incluye *consultar los clientes por tipo y territorio* obteniendo los datos del **Servicio Odoo ERP**.
3. El **Sistema** incluye *consultar el consumo por zona* y presenta los resultados al **Analista BI o Jefe de Distribución**.
4. El **Analista BI o Jefe de Distribución** extiende la consulta solicitando *analizar la concentración de clientes* al **Sistema**.
5. El **Sistema** procesa la concentración y la presenta al **Analista BI o Jefe de Distribución**.
6. El **Analista BI o Jefe de Distribución** extiende la consulta solicitando *identificar los productos más consumidos por zona* al **Sistema**.
7. El **Sistema** cruza el consumo por zona y presenta los productos más consumidos al **Analista BI o Jefe de Distribución**.

#### CU-2.3 Analizar Distribuidores

**Etapa de valor** 2.3 Análisis de Distribuidores  
**Actores involucrados** Analista BI, Jefe de Distribución, Servicio Odoo ERP («sistema externo»)  
**Prioridad** Alta  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-2.3.1: Consultar distribuidores por territorio | • CU-2.3.4: Identificar zonas atendidas por distribuidor |
| • CU-2.3.2: Consultar cobertura por distribuidor |  |
| • CU-2.3.3: Consultar ventas por distribuidor |  |


##### Descripción del flujo

1. El **Analista BI o Jefe de Distribución** solicita el análisis de los distribuidores al **Sistema**.
2. El **Sistema** incluye *consultar los distribuidores por territorio* obteniendo los datos del **Servicio Odoo ERP**.
3. El **Sistema** incluye *mostrar la cobertura por distribuidor* con los datos entregados por el **Servicio Odoo ERP**.
4. El **Sistema** incluye *consultar las ventas por distribuidor* y presenta los resultados al **Analista BI o Jefe de Distribución**.
5. El **Analista BI o Jefe de Distribución** extiende la acción solicitando *identificar las zonas atendidas por distribuidor* al **Sistema**.
6. El **Sistema** cruza los datos y muestra las zonas atendidas por cada distribuidor al **Analista BI o Jefe de Distribución**.

### Módulo 3: Analítica Geoespacial

<img width="1199" height="942" alt="Modulo 3 Analítica Geoespacial drawio" src="https://github.com/user-attachments/assets/b889ebba-b1f5-44fa-9ad3-ca5ed8e77632" />


#### CU-3.1 Visualizar Información Geográfica

**Etapa de valor** 3.1 Visualización Geográfica  
**Actores involucrados** Analista BI, Jefe de Distribución, Servicio de Geocodificación («sistema externo»)  
**Prioridad** Alta  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-3.1.1: Mostrar mapas interactivos | • CU-3.1.2: Activar / desactivar capas |
|  | • CU-3.1.3: Mostrar mapas de calor |


##### Descripción del flujo

1. El **Analista BI o Jefe de Distribución** solicita la visualización geográfica al **Sistema**.
2. El **Sistema** incluye *mostrar los mapas interactivos* apoyándose en el **Servicio de Geocodificación**.
3. El **Servicio de Geocodificación** entrega la cartografía y el **Sistema** habilita las *capas activables* que presenta al **Analista BI o Jefe de Distribución**.
4. El **Analista BI o Jefe de Distribución** extiende la acción solicitando ver los *mapas de calor* al **Sistema**.
5. El **Sistema** renderiza los mapas de calor y los muestra al **Analista BI o Jefe de Distribución**.

#### CU-3.2 Realizar Análisis Espacial

**Etapa de valor** 3.2 Análisis Espacial  
**Actores involucrados** Analista BI, Jefe de Distribución  
**Prioridad** Alta  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-3.2.1: Calcular densidad territorial | • CU-3.2.3: Determinar áreas de influencia por distribuidor |
| • CU-3.2.2: Identificar zonas de baja cobertura | • CU-3.2.4: Cruzar ubicación con variables comerciales |


##### Descripción del flujo

1. El **Analista BI o Jefe de Distribución** solicita realizar el análisis espacial al **Sistema**.
2. El **Sistema** incluye *calcular la densidad territorial*.
3. El **Sistema** incluye *identificar zonas de baja cobertura* y presenta los polígonos al **Analista BI o Jefe de Distribución**.
4. El **Analista BI o Jefe de Distribución** extiende el análisis solicitando *determinar las áreas de influencia por distribuidor* al **Sistema**.
5. El **Sistema** extiende el análisis realizando el *cruce de ubicación con variables comerciales* y entrega el reporte final al **Analista BI o Jefe de Distribución**.

#### CU-3.3 Explorar Datos en el Mapa

**Etapa de valor** 3.3 Exploración de Datos  
**Actores involucrados** Analista BI, Jefe de Distribución  
**Prioridad** Media  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-3.3.1: Navegar dinámicamente por el mapa | • CU-3.3.3: Consultar información por ubicación |
| • CU-3.3.2: Aplicar zoom y ver detalle territorial | • CU-3.3.4: Mostrar información al seleccionar un punto |


##### Descripción del flujo

1. El **Analista BI o Jefe de Distribución** solicita la exploración de datos al **Sistema**.
2. El **Sistema** incluye *habilitar la navegación dinámica por el mapa*.
3. El **Sistema** incluye *aplicar zoom y detalle territorial* sobre el mapa que explora el **Analista BI o Jefe de Distribución**.
4. El **Analista BI o Jefe de Distribución** extiende la interacción realizando una *consulta por ubicación* en el **Sistema**.
5. El **Sistema** extiende la interacción desplegando la *información al seleccionar un punto* y la presenta al **Analista BI o Jefe de Distribución**.

### Módulo 4: Inteligencia Comercial Territorial

<img width="1199" height="942" alt="Modulo 4 Inteligencia Comercial Territorial drawio" src="https://github.com/user-attachments/assets/3b625e43-14bf-4e5d-97e9-c32773dcd12b" />


#### CU-4.1 Gestionar Cobertura Comercial

**Etapa de valor** 4.1 Gestión de Cobertura Comercial  
**Actores involucrados** Analista BI, Jefe de Distribución, Servicio de Geocodificación («sistema externo»)  
**Prioridad** Alta  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-4.1.1: Georreferenciar clientes y distribuidores | • CU-4.1.3: Identificar zonas sin atención |
| • CU-4.1.2: Visualizar cobertura comercial propia | • CU-4.1.4: Ver clientes atendidos por zona |


##### Descripción del flujo

1. El **Analista BI o Jefe de Distribución** solicita gestionar la cobertura comercial al **Sistema**.
2. El **Sistema** incluye *georreferenciar clientes y distribuidores* apoyándose en el **Servicio de Geocodificación**.
3. El **Sistema** incluye *visualizar la cobertura comercial propia* renderizando el mapa para el **Analista BI o Jefe de Distribución**.
4. El **Analista BI o Jefe de Distribución** extiende el flujo solicitando *identificar zonas sin atención* al **Sistema**.
5. El **Sistema** extiende el flujo filtrando los datos para *ver clientes atendidos por zona* y presentándolos al **Analista BI o Jefe de Distribución**.

#### CU-4.2 Analizar Concentración

**Etapa de valor** 4.2 Análisis de Concentración  
**Actores involucrados** Analista BI, Jefe de Distribución, Servicio Odoo ERP («sistema externo»)  
**Prioridad** Alta  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-4.2.1: Generar mapa de calor de clientes | • CU-4.2.4: Identificar zonas de alta concentración |
| • CU-4.2.2: Generar mapa de calor de distribuidores |  |
| • CU-4.2.3: Generar mapa de calor de competidores |  |


##### Descripción del flujo

1. El **Analista BI o Jefe de Distribución** solicita analizar la concentración al **Sistema**.
2. El **Sistema** incluye *generar mapa de calor de clientes* con los datos entregados por el **Servicio Odoo ERP**.
3. El **Sistema** incluye *generar mapa de calor de distribuidores*.
4. El **Sistema** incluye *generar mapa de calor de competidores* mostrando todas las capas superpuestas al **Analista BI o Jefe de Distribución**.
5. El **Analista BI o Jefe de Distribución** extiende la acción solicitando *identificar zonas de alta concentración* al **Sistema**.
6. El **Sistema** procesa la concentración territorial y presenta las zonas de alta concentración al **Analista BI o Jefe de Distribución**.

#### CU-4.3 Realizar Análisis Competitivo

**Etapa de valor** 4.3 Análisis Competitivo  
**Actores involucrados** Analista BI, Jefe de Distribución, Servicio Odoo ERP («sistema externo»)  
**Prioridad** Media  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-4.3.1: Registrar y georreferenciar competidores | • CU-4.3.3: Identificar zonas en disputa |
| • CU-4.3.2: Comparar presencia propia vs. competencia |  |


##### Descripción del flujo

1. El **Analista BI o Jefe de Distribución** solicita realizar el análisis competitivo al **Sistema**.
2. El **Sistema** requiere la información externa solicitándola al **Servicio Odoo ERP**.
3. El **Servicio Odoo ERP** entrega los datos para *registrar y georreferenciar competidores* en el **Sistema**.
4. El **Sistema** incluye *comparar presencia propia vs. competencia* calculando las brechas y presentando el resultado visual al **Analista BI o Jefe de Distribución**.
5. El **Analista BI o Jefe de Distribución** extiende el análisis solicitando *identificar zonas en disputa* al **Sistema**.
6. El **Sistema** procesa las intersecciones territoriales y entrega el resultado final al **Analista BI o Jefe de Distribución**.

### Módulo 5: Soporte a la Toma de Decisiones

<img width="1173" height="942" alt="Modulo 5 Soporte a la Toma de Decisiones drawio" src="https://github.com/user-attachments/assets/a1dc58d7-2240-4acd-951e-94b6d00c3759" />


#### CU-5.1 Consultar Indicadores Geográficos

**Etapa de valor** 5.1 Indicadores Geográficos  
**Actores involucrados** Analista BI, Jefe de Distribución  
**Prioridad** Alta  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-5.1.1: Calcular indicadores de cobertura | • CU-5.1.4: Comparar zonas |
| • CU-5.1.2: Calcular indicadores de concentración |  |
| • CU-5.1.3: Calcular indicadores de ventas por zona |  |


##### Descripción del flujo

1. El **Analista BI o Jefe de Distribución** solicita consultar los indicadores geográficos al **Sistema**.
2. El **Sistema** incluye *calcular los indicadores de cobertura*.
3. El **Sistema** incluye *calcular los indicadores de concentración*.
4. El **Sistema** incluye *calcular los indicadores de ventas por zona* y presenta los resultados al **Analista BI o Jefe de Distribución**.
5. El **Analista BI o Jefe de Distribución** extiende la consulta solicitando un *comparativo entre zonas* al **Sistema**.
6. El **Sistema** procesa los indicadores de las zonas seleccionadas y presenta el comparativo al **Analista BI o Jefe de Distribución**.

#### CU-5.2 Planear Expansión

**Etapa de valor** 5.2 Planeación de Expansión  
**Actores involucrados** Analista BI, Jefe de Distribución, Servicio Odoo ERP («sistema externo»)  
**Prioridad** Alta  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-5.2.1: Identificar zonas con baja cobertura propia | • CU-5.2.4: Priorizar zonas de crecimiento |
| • CU-5.2.2: Identificar zonas con poca competencia |  |
| • CU-5.2.3: Identificar zonas con clientes sin distribuidor |  |


##### Descripción del flujo

1. El **Analista BI o Jefe de Distribución** solicita planear la expansión al **Sistema**.
2. El **Sistema** incluye *identificar zonas con baja cobertura propia*.
3. El **Sistema** incluye *identificar zonas con poca competencia* con los datos entregados por el **Servicio Odoo ERP**.
4. El **Sistema** incluye *identificar zonas con clientes sin distribuidor* y muestra el escenario al **Analista BI o Jefe de Distribución**.
5. El **Analista BI o Jefe de Distribución** extiende el análisis solicitando la *priorización de zonas de crecimiento* al **Sistema**.
6. El **Sistema** ordena las zonas según su potencial y presenta la priorización al **Analista BI o Jefe de Distribución**.

#### CU-5.3 Evaluar Posicionamiento frente a la Competencia

**Etapa de valor** 5.3 Posicionamiento frente a la Competencia  
**Actores involucrados** Analista BI, Jefe de Distribución, Servicio Odoo ERP («sistema externo»)  
**Prioridad** Media  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-5.3.1: Evaluar posicionamiento territorial propio | • CU-5.3.3: Identificar brechas de cobertura |
| • CU-5.3.2: Evaluar presencia competitiva por zona |  |


##### Descripción del flujo

1. El **Analista BI o Jefe de Distribución** solicita evaluar el posicionamiento competitivo al **Sistema**.
2. El **Sistema** incluye *evaluar el posicionamiento territorial propio*.
3. El **Sistema** incluye *evaluar la presencia competitiva por zona* con los datos entregados por el **Servicio Odoo ERP** y presenta la comparativa al **Analista BI o Jefe de Distribución**.
4. El **Analista BI o Jefe de Distribución** extiende la evaluación solicitando *identificar las brechas de cobertura* al **Sistema**.
5. El **Sistema** procesa las diferencias de cobertura con apoyo del **Servicio Odoo ERP** y presenta las brechas identificadas al **Analista BI o Jefe de Distribución**.

### Módulo 6: Consulta y comunicación comercial

<img width="1217" height="942" alt="Modulo 6 Consulta y comunicación comercial drawio" src="https://github.com/user-attachments/assets/3c10acac-4d5d-42de-9b8b-c82d2ba929e9" />


#### CU-6.1 Aplicar Filtros Dinámicos

**Etapa de valor** 6.1 Filtros Dinámicos  
**Actores involucrados** Analista BI, Jefe de Distribución, Servicio de Geocodificación («sistema externo»)  
**Prioridad** Alta  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-6.1.1: Filtrar por provincia y cantón | • CU-6.1.2: Filtrar por zona |
|  | • CU-6.1.3: Filtrar por producto y distribuidor |
|  | • CU-6.1.4: Filtrar por período y tipo de cliente |


##### Descripción del flujo

1. El **Analista BI o Jefe de Distribución** solicita aplicar filtros dinámicos al **Sistema**.
2. El **Sistema** incluye *filtrar por provincia y cantón* apoyándose en el **Servicio de Geocodificación**.
3. El **Analista BI o Jefe de Distribución** extiende la acción *filtrando por zona* en el **Sistema**.
4. El **Sistema** extiende la acción procesando la vista y *filtrando por producto y distribuidor*, y la presenta al **Analista BI o Jefe de Distribución**.
5. El **Sistema** extiende la acción segmentando los datos *por período y tipo de cliente* y entregando los resultados finales al **Analista BI o Jefe de Distribución**.

#### CU-6.2 Visualizar Información Ejecutiva

**Etapa de valor** 6.2 Visualización Ejecutiva  
**Actores involucrados** Analista BI, Jefe de Distribución  
**Prioridad** Alta  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-6.2.1: Consultar tableros interactivos | • CU-6.2.3: Consultar resúmenes por zona |
| • CU-6.2.2: Visualizar mapas claros para usuarios no técnicos | • CU-6.2.4: Apoyar decisiones estratégicas y operativas |


##### Descripción del flujo

1. El **Analista BI o Jefe de Distribución** solicita visualizar la información ejecutiva al **Sistema**.
2. El **Sistema** incluye *desplegar los tableros interactivos*.
3. El **Sistema** incluye proyectar *mapas claros para usuarios no técnicos* mostrándolos al **Analista BI o Jefe de Distribución**.
4. El **Analista BI o Jefe de Distribución** extiende la consulta solicitando los *resúmenes por zona* al **Sistema**.
5. El **Sistema** extiende el flujo presentando los resúmenes por zona y brindando *apoyo a decisiones estratégicas y operativas* al **Analista BI o Jefe de Distribución**.

#### CU-6.3 Gestionar Perfiles de Usuario

**Etapa de valor** 6.3 Perfiles de Usuario  
**Actores involucrados** Administrador del sistema, Analista BI, Jefe de Distribución  
**Prioridad** Alta  

| Subcasos incluidos «include» | Subcasos extendidos «extend» |
|---|---|
| • CU-6.3.1: Habilitar vista para gerencia | • CU-6.3.3: Permitir consulta ágil sin conocimientos técnicos |
| • CU-6.3.2: Habilitar vista para jefaturas comerciales |  |
| • CU-6.3.4: Controlar acceso según el rol |  |


##### Descripción del flujo

1. El **Administrador del sistema** solicita gestionar los perfiles de usuario al **Sistema**.
2. El **Sistema** incluye configurar la *vista para gerencia* otorgando los privilegios globales correspondientes al **Analista BI**.
3. El **Sistema** incluye limitar la *vista para jefaturas comerciales* configurando el alcance territorial del **Jefe de Distribución**.
4. El **Sistema** incluye aplicar el *acceso según el rol* y confirma los permisos al **Administrador del sistema**.
5. El **Administrador del sistema** extiende la configuración habilitando una *consulta ágil sin conocimientos técnicos* en el **Sistema**.
6. El **Sistema** habilita la consulta ágil para el **Analista BI** y el **Jefe de Distribución**.
