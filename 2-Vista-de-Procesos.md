Esta sección se documenta el comportamiento dinámico del sistema mediante diagramas de secuencia estructurados bajo el patrón arquitectónico **Boundary – Control – Entity (BCE)**, detallando la interacción entre los actores de negocio, los componentes de interfaz, la lógica de control y las entidades persistentes.

---

### Módulo 1: Inteligencia Comercial Territorial

#### CU-1.1: Gestionar Cobertura Comercial

**Descripción del flujo:**  
Este diagrama modela el proceso mediante el cual el **Jefe Comercial** o el **Analista Comercial** solicita visualizar y evaluar la cobertura territorial propia de LOJAGAS. La petición inicia en la capa de presentación (`RepresentacionCartografica`), se delega al orquestador de negocio (`ServicioInteligenciaTerritorial`) y es procesada por el motor geoespacial (`AnalizadorEspacial`), el cual consulta las ubicaciones de clientes, distribuidores y polígonos territoriales para validar su relación espacial y renderizar la cobertura georreferenciada en el mapa.

* **Actor involucrado:** Jefe / Analista Comercial.
* **Capa Boundary:** `RepresentacionCartografica`.
* **Capa Control:** `ServicioInteligenciaTerritorial`, `AnalizadorEspacial`.
* **Capa Entity:** `Cliente`, `Distribuidor`, `ZonaTerritorial`.
* **Secuencia de ejecución:**
  1. **Solicitud inicial (Pasos 1–3):** El actor dispara `gestionarCoberturaComercial()` desde el visor cartográfico hacia `ServicioInteligenciaTerritorial`, que delega la georreferenciación al `AnalizadorEspacial` (`georreferenciarClienteDistribuidor()`).
  2. **Consulta de entidades espaciales (Pasos 4–9):** El `AnalizadorEspacial` recupera las coordenadas puntuales de `Cliente` (`clientesConUbicacion`), las ubicaciones de `Distribuidor` (`distribuidoresConUbicacion`) y las delimitaciones geográficas de `ZonaTerritorial` (`limitesYPoligonos`).
  3. **Procesamiento topológico (Pasos 10–11):** El motor espacial ejecuta internamente `validarCoordenadasYRelacionTerritorial()` y calcula el alcance operativo mediante `calcularCoberturaPropia()`.
  4. **Retorno y visualización (Pasos 12–14):** Los datos procesados (`coberturaGeorreferenciada` y `datosCoberturaPropia`) regresan hacia la interfaz para desplegar el resultado visual (`visualizarCoberturaPropia()`).

<p align="center">
  <img src="https://github.com/user-attachments/assets/4159b1c1-fbe6-462c-bacb-211e7fa06fc8" alt="CU-1.1 - Gestionar Cobertura Comercial" style="max-width: 100%; height: auto;">
</p>

---

#### CU-1.2: Analizar Concentración

**Descripción del flujo:**  
Este diagrama describe el proceso mediante el cual el **Jefe Comercial** o el **Analista Comercial** solicita evaluar la densidad y agrupación espacial de los actores del mercado. La solicitud parte de la capa de presentación (`RepresentacionCartografica`), se delega al orquestador de negocio (`ServicioInteligenciaTerritorial`) y es ejecutada por el motor geoespacial (`AnalizadorEspacial`), el cual consulta los puntos georreferenciados de clientes, distribuidores y competidores para construir capas independientes de mapas de calor (*heatmaps*) que se superponen en el visor cartográfico.

* **Actor involucrado:** Jefe / Analista Comercial.
* **Capa Boundary:** `RepresentacionCartografica`.
* **Capa Control:** `ServicioInteligenciaTerritorial`, `AnalizadorEspacial`.
* **Capa Entity:** `Cliente`, `Distribuidor`, `Competidor`.
* **Secuencia de ejecución:**
  1. **Solicitud y preparación (Pasos 1–3):** El actor dispara `analizarConcentracion()` desde el visor cartográfico hacia `ServicioInteligenciaTerritorial`, que invoca `prepararConcentraciones()` en el `AnalizadorEspacial`.
  2. **Consulta de puntos georreferenciados (Pasos 4–9):** El `AnalizadorEspacial` extrae secuencialmente las ubicaciones mediante `consultarPuntosGeorreferenciados()` desde las entidades `Cliente` (`puntosClientes`), `Distribuidor` (`puntosDistribuidores`) y `Competidor` (`puntosCompetidores`).
  3. **Generación de mapas de calor (Pasos 10–12):** El motor espacial procesa internamente tres capas diferenciadas: `generarMapaCalorCliente()`, `generarMapaCalorDistribuidor()` y `generarMapaCalorCompetidor()`.
  4. **Retorno y renderizado (Pasos 13–15):** Las `capasCalorPorTipo` regresan a `RepresentacionCartografica` para desplegar las capas de densidad en pantalla (`mostrarMapasDeCalor()`).

<p align="center">
  <img src="https://github.com/user-attachments/assets/511871ec-3a56-4629-9297-3ec0e0b7c1fe" alt="CU-1.2 - Analizar Concentración" style="max-width: 100%; height: auto;">
</p>

---

#### CU-1.3: Realizar Análisis Competitivo

**Descripción del flujo:**  
Este diagrama detalla el flujo de obtención, validación manual, persistencia y comparación espacial de puntos de venta competidores frente a la cobertura propia de LOJAGAS. A diferencia de los casos anteriores, integra una fuente externa (`FuenteCompetidores`) y requiere confirmación previa del **Jefe Comercial** o **Analista Comercial** en `PanelCompetencia` antes de almacenar los registros y ejecutar el cruce territorial.

* **Actor involucrado:** Jefe / Analista Comercial.
* **Capa Boundary:** `PanelCompetencia`.
* **Capa Control:** `ServicioInteligenciaTerritorial`, `AnalizadorEspacial`.
* **Capa Entity:** `Competidor`, `ZonaTerritorial`.
* **Sistemas Externos:** `FuenteCompetidores`.
* **Secuencia de ejecución:**
  1. **Consulta externa y revisión (Pasos 1–6):** El actor inicia `analizarCompetencia()` en `PanelCompetencia`; `ServicioInteligenciaTerritorial` consulta a `FuenteCompetidores` (`consultarCompetidoresDisponibles()`) y devuelve los `datosParaRevision` al panel para solicitar validación al usuario (`solicitarConfirmacionRegistro()`).
  2. **Registro y persistencia (Pasos 7–10):** El actor confirma mediante `registrarCompetidor(datosValidos)`, enviando la información al servicio territorial para almacenarla en la entidad `Competidor` (`guardarCompetidor(datosValidos)`) y recuperar el `identificadorCompetidor`.
  3. **Cruce espacial con cobertura propia (Pasos 11–16):** El servicio delega `georreferenciarCompetidor(identificadorCompetidor)` al `AnalizadorEspacial`, que consulta los `puntosCompetencia` y la `coberturaPropiaYPoligonos` en `ZonaTerritorial` para ejecutar `compararPresenciaPropiaVsCompetencia()`.
  4. **Visualización comparativa (Pasos 17–19):** La `comparacionTerritorial` retorna hacia `PanelCompetencia` como `mapaComparativo` para mostrar los resultados al actor (`mostrarComparacion()`).

<p align="center">
  <img src="https://github.com/user-attachments/assets/35a27470-6595-4176-a800-93d1c2af32a2" alt="CU-1.3 - Realizar Análisis Competitivo" style="max-width: 100%; height: auto;">
</p>

---

### Módulo 2: Analítica Geoespacial

#### CU-2.1: Visualizar Información Geográfica

**Descripción del flujo:**  
Este diagrama modela la carga inicial del entorno cartográfico interactivo para el **Analista Comercial**, **Jefe Comercial** o **Gerente General**. La petición inicia en `RepresentacionCartografica` y es coordinada por `ServicioVisualizacionGeografica`, componente que recupera las capas geográficas internas autorizadas desde `DatosGeograficos` y solicita la cartografía base al proveedor externo `ServicioDeMapas` para ensamblar y desplegar el mapa interactivo en pantalla.

* **Actor involucrado:** Analista / Jefe / Gerente.
* **Capa Boundary:** `RepresentacionCartografica`.
* **Capa Control:** `ServicioVisualizacionGeografica`.
* **Capa Entity:** `DatosGeograficos`.
* **Sistemas Externos:** `ServicioDeMapas`.
* **Secuencia de ejecución:**
  1. **Solicitud de visualización (Pasos 1–2):** El actor invoca `visualizarInformacionGeografica()` en `RepresentacionCartografica`, que delega la carga mediante `cargarDatosYCapas()` hacia `ServicioVisualizacionGeografica`.
  2. **Consulta de capas internas (Pasos 3–4):** El servicio de visualización consulta las capas permitidas según el perfil del usuario en `DatosGeograficos` (`consultarCapasAutorizadas()`), recibiendo los `datosGeograficos`.
  3. **Obtención de cartografía base (Pasos 5–6):** El controlador solicita las teselas base al servicio externo `ServicioDeMapas` (`solicitarMapaBase()`), obteniendo `proveerMapaBase(mapaBase)`.
  4. **Ensamblaje y despliegue (Pasos 7–8):** Se consolidan `capasDisponiblesYMapaBase` hacia `RepresentacionCartografica` para renderizar la vista al usuario (`mostrarMapaInteractivo()`).

<p align="center">
  <img src="https://github.com/user-attachments/assets/0602e4c9-1657-4d4f-86fb-593c1bdc15d6" alt="CU-2.1 - Visualizar Información Geográfica" style="max-width: 100%; height: auto;">
</p>

---

#### CU-2.2: Realizar Análisis Espacial

**Descripción del flujo:**  
Este diagrama representa el procesamiento geoespacial avanzado solicitado por el **Analista Comercial** o el **Jefe Comercial** para evaluar la cobertura territorial. A partir de los parámetros definidos en `RepresentacionCartografica`, `ServicioAnaliticaEspacial` delega el cálculo topológico al `AnalizadorEspacial`, el cual cruza los polígonos administrativos (`ZonaTerritorial`) con las ubicaciones y radios operativos de `Distribuidor` para calcular la densidad territorial e identificar sectores con baja cobertura.

* **Actor involucrado:** Analista / Jefe Comercial.
* **Capa Boundary:** `RepresentacionCartografica`.
* **Capa Control:** `ServicioAnaliticaEspacial`, `AnalizadorEspacial`.
* **Capa Entity:** `ZonaTerritorial`, `Distribuidor`.
* **Secuencia de ejecución:**
  1. **Inicio y delegación (Pasos 1–3):** El actor dispara `realizarAnalisisEspacial()` en el visor cartográfico; la petición viaja con sus filtros (`realizarAnalisisEspacial(parametros)`) a `ServicioAnaliticaEspacial`, que activa `analizarDensidadYCobertura()` en el `AnalizadorEspacial`.
  2. **Extracción de geometrías (Pasos 4–7):** El motor espacial obtiene los límites administrativos desde `ZonaTerritorial` (`poligonosYSuperficies`) y las coordenadas de atención desde `Distribuidor` (`ubicacionesDistribuidores`).
  3. **Cálculo topológico (Pasos 8–9):** El `AnalizadorEspacial` ejecuta internamente `calcularDensidadTerritorial()` e `identificarZonaBajaCobertura()`.
  4. **Entrega de capas analíticas (Pasos 10–12):** Los resultados (`densidadYZonasBajaCobertura` y `capasDeAnalisis`) regresan hacia `RepresentacionCartografica` para proyectar el análisis en el mapa (`mostrarAnalisisEspacial()`).

<p align="center">
  <img src="https://github.com/user-attachments/assets/b89e45a5-6bba-488f-afc3-467b13738211" alt="CU-2.2 - Realizar Análisis Espacial" style="max-width: 100%; height: auto;">
</p>

---

#### CU-2.3: Explorar Datos en el Mapa

**Descripción del flujo:**  
Este diagrama detalla la interacción dinámica del **Analista Comercial**, **Jefe Comercial** o **Gerente General** sobre el visor cartográfico. Tras inicializar la vista con los elementos georreferenciados visibles (`DatoGeorreferenciado`) y las teselas cartográficas de `ServicioDeMapas`, el componente `RepresentacionCartografica` gestiona directamente en cliente las operaciones de desplazamiento (*panning*) y acercamiento (*zoom*) para actualizar el área visible en tiempo real.

* **Actor involucrado:** Analista / Jefe / Gerente.
* **Capa Boundary:** `RepresentacionCartografica`.
* **Capa Control:** `ServicioVisualizacionGeografica`.
* **Capa Entity:** `DatoGeorreferenciado`.
* **Sistemas Externos:** `ServicioDeMapas`.
* **Secuencia de ejecución:**
  1. **Carga del viewport inicial (Pasos 1–5):** El actor inicia `explorarDatosEnMapa()`; `RepresentacionCartografica` solicita `obtenerVistaInicial()` a `ServicioVisualizacionGeografica`, que consulta `DatoGeorreferenciado` (`consultarElementosVisibles()`) y devuelve `datosParaViewport`.
  2. **Sincronización de teselas y despliegue (Pasos 6–9):** El controlador recupera `teselasDisponibles` desde `ServicioDeMapas`, envía `configuracionCartografica` a la interfaz y presenta el mapa inicial (`mostrarMapa()`).
  3. **Navegación dinámica (Pasos 10–11):** Cuando el actor ejecuta `navegarMapa(direccion)`, `RepresentacionCartografica` recalcula internamente el encuadre mediante `actualizarViewport()`.
  4. **Control de escala y actualización (Pasos 12–14):** Ante una acción `aplicarZoomTerritorio(escala)`, la interfaz ejecuta `ajustarNivelDeZoom()` y refresca los elementos en pantalla (`actualizarMapaVisible()`).

<p align="center">
  <img src="https://github.com/user-attachments/assets/cc45ce85-a7b4-4e5e-8663-c736797425a3" alt="CU-2.3 - Explorar Datos en el Mapa" style="max-width: 100%; height: auto;">
</p>

---

### Módulo 3: Gestión de Información Comercial

#### CU-3.1: Analizar Ventas

**Descripción del flujo:**  
Este diagrama modela el proceso mediante el cual el **Analista Comercial** o el **Jefe Comercial** consulta y consolida el rendimiento de ventas georreferenciadas por territorio. La petición parte desde `TableroAnalitico` con los parámetros de filtrado aplicados, se delega a `ServicioInformacionComercial` y cruza los registros transaccionales de `Venta` con la estructura administrativa de `ZonaTerritorial` para agregar los montos y volúmenes por provincia, cantón y zona.

* **Actor involucrado:** Analista / Jefe Comercial.
* **Capa Boundary:** `TableroAnalitico`.
* **Capa Control:** `ServicioInformacionComercial`.
* **Capa Entity:** `Venta`, `ZonaTerritorial`.
* **Secuencia de ejecución:**
  1. **Solicitud con filtros (Pasos 1–2):** El actor dispara `analizarVentas()` en `TableroAnalitico`, que reenvía la petición parametrizada (`analizarVentas(filtros)`) hacia `ServicioInformacionComercial`.
  2. **Consulta de ventas y jerarquía territorial (Pasos 3–6):** El controlador recupera los registros georreferenciados desde `Venta` (`consultarVentaPorTerritorio(filtros)`) y obtiene la estructura geográfica desde `ZonaTerritorial` (`provinciasCantonesZonas`).
  3. **Agregación y despliegue (Pasos 7–9):** `ServicioInformacionComercial` ejecuta internamente `agregarVentasPorTerritorio()` y retorna `ventasAgregadasPorTerritorio` al tablero para presentar los resultados (`mostrarVentasPorTerritorio()`).

<p align="center">
  <img src="https://github.com/user-attachments/assets/8eae2a4a-d9ae-48e4-81af-7f13ad3adabd" alt="CU-3.1 - Analizar Ventas" style="max-width: 100%; height: auto;">
</p>

---

#### CU-3.2: Analizar Clientes

**Descripción del flujo:**  
Este diagrama describe la segmentación de la cartera de clientes solicitada por el **Analista Comercial** o el **Jefe Comercial** según categoría comercial y ubicación territorial. El flujo viaja desde `TableroAnalitico` hacia `ServicioInformacionComercial`, que consulta directamente la entidad `Cliente` aplicando los criterios de tipo y zona para devolver un resumen segmentado al tablero ejecutivo.

* **Actor involucrado:** Analista / Jefe Comercial.
* **Capa Boundary:** `TableroAnalitico`.
* **Capa Control:** `ServicioInformacionComercial`.
* **Capa Entity:** `Cliente`.
* **Secuencia de ejecución:**
  1. **Solicitud de segmentación (Pasos 1–2):** El actor invoca `analizarClientes()` en `TableroAnalitico`, que delega la búsqueda mediante `consultarClientePorTipoYTerritorio(tipo,zona)` a `ServicioInformacionComercial`.
  2. **Filtrado en la entidad (Pasos 3–4):** El servicio consulta `Cliente` (`consultarClientesPorTipoYTerritorio(tipo,zona)`) y recibe los registros coincidentes (`clientesFiltrados`).
  3. **Consolidación y presentación (Pasos 5–6):** El controlador devuelve `resumenClientes` hacia `TableroAnalitico` para renderizar la segmentación al usuario (`mostrarSegmentacionClientes()`).

<p align="center">
  <img src="https://github.com/user-attachments/assets/8d941533-e35b-4a94-857a-9758b1e34e31" alt="CU-3.2 - Analizar Clientes" style="max-width: 100%; height: auto;">
</p>

---

#### CU-3.3: Analizar Distribuidores

**Descripción del flujo:**  
Este diagrama detalla la evaluación operativa y espacial de la red de distribuidores autorizados solicitada por el **Analista Comercial** o el **Jefe Comercial**. `ServicioInformacionComercial` recupera los distribuidores asignados a la zona seleccionada y coordina con el `AnalizadorEspacial` el cruce entre las ubicaciones de la red (`Distribuidor`) y los límites administrativos (`ZonaTerritorial`) para resolver y proyectar la cobertura de cada socio en el mapa.

* **Actor involucrado:** Analista / Jefe Comercial.
* **Capa Boundary:** `TableroAnalitico`.
* **Capa Control:** `ServicioInformacionComercial`, `AnalizadorEspacial`.
* **Capa Entity:** `Distribuidor`, `ZonaTerritorial`.
* **Secuencia de ejecución:**
  1. **Consulta comercial inicial (Pasos 1–4):** El actor dispara `analizarDistribuidores()`; `TableroAnalitico` envía `analizarDistribuidores(zona)` a `ServicioInformacionComercial`, que consulta `Distribuidor` (`consultarDistribuidorPorTerritorio(zona)`) y recibe `distribuidoresTerritoriales`.
  2. **Extracción espacial de red y polígonos (Pasos 5–9):** El servicio invoca `consultarCoberturaPorDistribuidor()` en el `AnalizadorEspacial`, el cual obtiene `puntosDistribuidores` desde `Distribuidor` (`consultarUbicacionesYRed()`) y `zonasTerritoriales` desde `ZonaTerritorial` (`consultarLimitesTerritoriales()`).
  3. **Cálculo de cobertura y despliegue (Pasos 10–13):** El motor espacial ejecuta `resolverCoberturaPorDistribuidor()`, retorna `coberturaPorDistribuidor` al servicio comercial y este entrega `distribuidoresYCoberturas` al tablero para visualizarlos en el mapa (`mostrarDistribuidoresEnMapa()`).

<p align="center">
  <img src="https://github.com/user-attachments/assets/1a187e88-cadb-487a-8087-9a519d47c72e" alt="CU-3.3 - Analizar Distribuidores" style="max-width: 100%; height: auto;">
</p>

---

### Módulo 4: Integración y Calidad de Datos

#### CU-4.1: Integrar con Odoo

**Descripción del flujo:**  
Este diagrama modela la configuración de Odoo ERP como fuente principal de datos y la ejecución desacoplada de la sincronización comercial[cite: 21]. Tras confirmar la parametrización del origen en `RepositorioAnalitico`, el **Administrador del Sistema** dispara el consumo de datos comerciales desde `PanelIntegraciones`[cite: 21]. `ServicioIntegracionDatos` registra el trabajo en estado pendiente y delega la extracción en segundo plano a `TrabajadorSincronizacion`, componente que consulta a `OdooERP`, valida esquemas y llaves, elimina duplicados y aplica inserciones o actualizaciones por lotes dejando traza completa en `RegistroSincronizacion`[cite: 21].

* **Actor involucrado:** Administrador del Sistema.
* **Capa Boundary:** `PanelIntegraciones`.
* **Capa Control:** `ServicioIntegracionDatos`, `TrabajadorSincronizacion`.
* **Capa Entity:** `RepositorioAnalitico`, `RegistroSincronizacion`.
* **Sistemas Externos:** `OdooERP`.
* **Secuencia de ejecución:**
  1. **Configuración de origen principal (Pasos 1–8):** El actor inicia `integrarOdoo()` en `PanelIntegraciones`; `ServicioIntegracionDatos` consulta la parametrización vigente en `RepositorioAnalitico`, registra `guardarOrigenPrincipal(OdooERP)` y confirma la configuración al usuario (`mostrarConfiguracionConfirmada()`).
  2. **Despacho asíncrono de sincronización (Pasos 9–16):** Ante `consumirDatosComerciales()`, el servicio genera un identificador (`generarIdTrabajo()`), registra el estado inicial en `RegistroSincronizacion`, delega `ejecutarSincronizacionAsync(idTrabajo)` a `TrabajadorSincronizacion` y notifica inmediatamente el estado en proceso a la interfaz.
  3. **Extracción, validación y deduplicación (Pasos 17–20):** En segundo plano, `TrabajadorSincronizacion` extrae clientes, distribuidores, ventas y productos desde `OdooERP` y ejecuta internamente `validarEsquemasYClaves()` junto con `evitarDuplicacionDatos()`.
  4. **Persistencia incremental y auditoría (Pasos 21–24):** El trabajador ejecuta `insertarOActualizarPorClave(lotes)` sobre `RepositorioAnalitico` y registra el resultado final (`registrarResultado(exito,resumen)`) en `RegistroSincronizacion`[cite: 21].

<p align="center">
  <img src="https://github.com/user-attachments/assets/6b1164b4-c97b-4ac9-a96c-d3123454b40f" alt="CU-4.1 - Integrar con Odoo" style="max-width: 100%; height: auto;">
</p>

---

#### CU-4.2: Gestionar Datos Geográficos

**Descripción del flujo:**  
Este diagrama describe los flujos de geocodificación masiva de direcciones y carga de polígonos territoriales ejecutados por el **Administrador del Sistema**[cite: 20]. Desde `PanelGestionGeografica`, `ServicioGestionGeografica` lista los registros sin coordenadas almacenados en `RegistroDirecciones`, itera sobre cada dirección seleccionada consultando coordenadas al proveedor externo `ServicioGeocodificacion` y cruza su ubicación contra `ZonaTerritorial` para asignar provincia, cantón y zona[cite: 20]. Adicionalmente, permite importar archivos de límites territoriales validando su formato y sistema de referencia espacial antes de actualizarlos[cite: 20].

* **Actor involucrado:** Administrador del Sistema.
* **Capa Boundary:** `PanelGestionGeografica`.
* **Capa Control:** `ServicioGestionGeografica`.
* **Capa Entity:** `RegistroDirecciones`, `ZonaTerritorial`.
* **Sistemas Externos:** `ServicioGeocodificacion`.
* **Secuencia de ejecución:**
  1. **Consulta de registros pendientes (Pasos 1–5):** El actor inicia `gestionarDatosGeograficos()`; el panel solicita `listarRegistrosPendientes()` a `ServicioGestionGeografica`, que recupera `direccionesPendientes` desde `RegistroDirecciones`.
  2. **Bucle de geocodificación y división territorial (Pasos 6–13):** Al ejecutar `geocodificarDirecciones(seleccion)`, el servicio entra en un ciclo (`loop`) por cada dirección: solicita latitud, longitud y nivel de confianza a `ServicioGeocodificacion`, consulta la pertenencia geográfica en `ZonaTerritorial` (`obtenerProvinciaCantonZona(latitud,longitud)`) y guarda la asociación en `RegistroDirecciones`.
  3. **Reporte de geocodificación (Pasos 14–15):** Finalizado el ciclo, `reporteDeGeocodificacion` regresa a `PanelGestionGeografica` para desplegar resultados y advertencias (`mostrarResultadosYAdvertencias()`).
  4. **Carga y validación de límites territoriales (Pasos 16–22):** Cuando el actor ejecuta `cargarLimitesTerritoriales(archivo)`, el controlador ejecuta `validarFormatoYSistemaCoordenadas()`, persiste los polígonos en `ZonaTerritorial` (`guardarLimites(archivo)`) y confirma la actualización (`mostrarResultadoCarga()`)[cite: 20].

<p align="center">
  <img src="https://github.com/user-attachments/assets/da49cd85-7e65-446f-9e3b-7eb2a6cdf8e5" alt="CU-4.2 - Gestionar Datos Geográficos" style="max-width: 100%; height: auto;">
</p>

---

#### CU-4.3: Gestionar Calidad de Datos

**Descripción del flujo:**  
Este diagrama detalla el proceso de depuración, validación manual de coordenadas y verificación de integridad referencial realizado por el **Administrador del Sistema** o el **Analista Comercial**[cite: 19]. A través de `PanelCalidadDatos`, `ServicioCalidadDatos` identifica ubicaciones incompletas en `UbicacionGeografica`, verifica la consistencia territorial de las correcciones aplicadas, audita las llaves y relaciones del repositorio analítico y deja constancia de cada operación en `RegistroAuditoria`[cite: 19].

* **Actor involucrado:** Administrador / Analista.
* **Capa Boundary:** `PanelCalidadDatos`.
* **Capa Control:** `ServicioCalidadDatos`.
* **Capa Entity:** `UbicacionGeografica`, `RegistroAuditoria`.
* **Secuencia de ejecución:**
  1. **Detección de ubicaciones incompletas (Pasos 1–6):** El actor dispara `gestionarCalidadDatos()`; `ServicioCalidadDatos` ejecuta `detectarDireccionSinUbicar()`, consulta `UbicacionGeografica` (`consultarUbicacionesIncompletas()`) y despliega la `listaDePendientes` en el panel (`mostrarPendientesDeCalidad()`).
  2. **Validación y corrección de coordenadas (Pasos 7–11):** El usuario envía `validarUbicacion(registro,correccion)`; el servicio ejecuta internamente `verificarCoordenadasYConsistenciaTerritorial()` y persiste el cambio mediante `guardarUbicacionValidada()` en `UbicacionGeografica`.
  3. **Trazabilidad de validación (Pasos 12–15):** El controlador registra el evento en `RegistroAuditoria` (`registrarValidacion(trazabilidad)`) y confirma la operación al usuario (`mostrarResultadoValidacion()`).
  4. **Control de integridad referencial (Pasos 16–20):** El panel solicita `conservarIntegridadInformacion()`; `ServicioCalidadDatos` ejecuta `verificarClavesYRelaciones()`, guarda el resumen en `RegistroAuditoria` (`registrarResumenIntegridad()`) y devuelve `estadoIntegridad`[cite: 19].

<p align="center">
  <img src="https://github.com/user-attachments/assets/ff925aa6-119e-48c7-9489-d318959a714f" alt="CU-4.3 - Gestionar Calidad de Datos" style="max-width: 100%; height: auto;">
</p>

---

### Módulo 5: Soporte a la Toma de Decisiones

#### CU-5.1: Consultar Indicadores Geográficos

**Descripción del flujo:**  
Este diagrama modela el cálculo y consolidación de indicadores clave de desempeño (KPIs) territoriales solicitados por el **Gerente General**, **Jefe Comercial** o **Analista Comercial**. A partir de los parámetros enviados desde `TableroEjecutivo`, `ServicioIndicadoresGeograficos` recupera los polígonos seleccionados en `ZonaTerritorial` y coordina con el `AnalizadorEspacial` el cálculo de cobertura y concentración sobre `DatosComerciales`, integrando finalmente los volúmenes de ventas por zona para desplegar el panel ejecutivo.

* **Actor involucrado:** Gerente / Jefe / Analista.
* **Capa Boundary:** `TableroEjecutivo`.
* **Capa Control:** `ServicioIndicadoresGeograficos`, `AnalizadorEspacial`.
* **Capa Entity:** `DatosComerciales`, `ZonaTerritorial`.
* **Secuencia de ejecución:**
  1. **Inicio y consulta de territorios (Pasos 1–4):** El actor dispara `consultarIndicadoresGeograficos()`; `TableroEjecutivo` envía los filtros (`consultarIndicadoresGeograficos(parametros)`) a `ServicioIndicadoresGeograficos`, que consulta `ZonaTerritorial` (`consultarTerritoriosSeleccionados()`) y obtiene `territorios`.
  2. **Cálculo de cobertura y concentración espacial (Pasos 5–12):** El servicio delega secuencialmente al `AnalizadorEspacial` los métodos `calcularIndicadorCobertura(territorios)` y `calcularIndicadorConcentracion(territorios)`, extrayendo `datosCobertura` y `puntosValidos` desde `DatosComerciales`.
  3. **Agregación de ventas por zona (Pasos 13–16):** El controlador consulta `ventasPorZona` en `DatosComerciales` (`consultarVentasPorZona(territorios)`) y ejecuta internamente `calcularIndicadorVentasPorZona(ventasPorZona)` junto con `consolidarIndicadoresTerritoriales()`.
  4. **Entrega y visualización (Pasos 17–18):** El consolidado `panelKPIYCoberturas` regresa hacia `TableroEjecutivo` para desplegar los indicadores al usuario (`mostrarIndicadores()`).

<p align="center">
  <img src="https://github.com/user-attachments/assets/2d117e9e-f657-414e-b8dd-3cac34a9313c" alt="CU-5.1 - Consultar Indicadores Geográficos" style="max-width: 100%; height: auto;">
</p>

---

#### CU-5.2: Planear Expansión

**Descripción del flujo:**  
Este diagrama detalla el análisis multicriterio utilizado por el **Gerente General** o **Jefe Comercial** para identificar y priorizar zonas de expansión comercial. `ServicioPlaneacionTerritorial` orquesta el cruce entre sectores con baja cobertura propia (`AnalizadorEspacial` y `ZonaTerritorial`), presencia de competidores (`Competidor`), demanda de clientes (`Cliente`) y capacidad operativa de la red logística (`Distribuidor`), aislando zonas con clientes sin distribuidor asignado y baja competencia.

* **Actor involucrado:** Gerente / Jefe Comercial.
* **Capa Boundary:** `TableroEjecutivo`.
* **Capa Control:** `ServicioPlaneacionTerritorial`, `AnalizadorEspacial`.
* **Capa Entity:** `ZonaTerritorial`, `Competidor`, `Cliente`, `Distribuidor`.
* **Secuencia de ejecución:**
  1. **Detección de baja cobertura propia (Pasos 1–6):** El actor inicia `planearExpansion()` en `TableroEjecutivo`; `ServicioPlaneacionTerritorial` solicita `identificarZonaBajaCoberturaPropia()` al `AnalizadorEspacial`, que consulta `ZonaTerritorial` (`consultarZonasYCoberturaPropia()`) y devuelve `zonasBajaCobertura`.
  2. **Evaluación de presión competitiva (Pasos 7–9):** El servicio consulta `Competidor` (`consultarPresenciaPorZona()`) y filtra internamente los sectores favorables mediante `identificarZonaPocaCompetencia()`.
  3. **Cruce de demanda vs. cobertura logística (Pasos 10–15):** El controlador extrae `clientesPorZona` desde `Cliente` y `distribuidoresConCobertura` desde `Distribuidor`, ejecutando `identificarZonaClienteSinDistribuidor()` y `cruzarCriteriosDeOportunidad()`.
  4. **Presentación de zonas candidatas (Pasos 16–17):** Las `zonasCandidatasConEvidencias` retornan a `TableroEjecutivo` para mostrar las oportunidades de crecimiento (`mostrarOportunidadesDeExpansion()`).

<p align="center">
  <img src="https://github.com/user-attachments/assets/83e65db0-8e45-4dab-890a-60891a7374aa" alt="CU-5.2 - Planear Expansión" style="max-width: 100%; height: auto;">
</p>

---

#### CU-5.3: Evaluar Posicionamiento frente a la Competencia

**Descripción del flujo:**  
Este diagrama modela la comparación estratégica entre el posicionamiento territorial propio de LOJAGAS y la presencia de marcas competidoras solicitada por el **Gerente General** o **Jefe Comercial**. `ServicioInteligenciaTerritorial` coordina con el `AnalizadorEspacial` la evaluación de cobertura propia (`ZonaTerritorial`) frente a los registros competitivos (`Competidor`) para generar indicadores y mapas comparativos por zona.

* **Actor involucrado:** Gerente / Jefe Comercial.
* **Capa Boundary:** `TableroEjecutivo`.
* **Capa Control:** `ServicioInteligenciaTerritorial`, `AnalizadorEspacial`.
* **Capa Entity:** `ZonaTerritorial`, `Competidor`.
* **Secuencia de ejecución:**
  1. **Evaluación territorial propia (Pasos 1–6):** El actor dispara `evaluarPosicionamientoCompetitivo()`; `ServicioInteligenciaTerritorial` invoca `evaluarPosicionamientoTerritorialPropio()` en el `AnalizadorEspacial`, el cual consulta `coberturaPropia` en `ZonaTerritorial` y retorna `posicionamientoTerritorialPropio`.
  2. **Consulta y cruce de presencia competitiva (Pasos 7–12):** El servicio obtiene `presenciaCompetitiva` desde `Competidor` (`consultarPresenciaCompetitivaPorZona()`) y delega `evaluarPresenciaCompetitivaPorZona()` al `AnalizadorEspacial`, que cruza los límites de `ZonaTerritorial` para devolver `posicionamientoComparado`.
  3. **Visualización comparativa (Pasos 13–14):** Los `indicadoresYMapasComparativos` regresan hacia `TableroEjecutivo` para desplegar el análisis al actor (`mostrarPosicionamientoCompetitivo()`).

<p align="center">
  <img src="https://github.com/user-attachments/assets/64adf802-cf3c-445b-8e64-4faad926a764" alt="CU-5.3 - Evaluar Posicionamiento frente a la Competencia" style="max-width: 100%; height: auto;">
</p>

---

### Módulo 6: Consulta y Comunicación Comercial

#### CU-6.1: Aplicar Filtros Dinámicos

**Descripción del flujo:**  
Este diagrama describe la segmentación interactiva de datos geográficos y comerciales ejecutada por el **Analista Comercial**, **Jefe Comercial** o **Gerente General**. Tras validar en cliente la selección jerárquica de provincia y cantón dentro de `PanelFiltrosYMapa`, `ServicioFiltrosAnaliticos` verifica la validez territorial en `ZonaTerritorial` y extrae el subconjunto correspondiente desde `DatosComerciales` para actualizar simultáneamente el mapa y los tableros.

* **Actor involucrado:** Analista / Jefe / Gerente.
* **Capa Boundary:** `PanelFiltrosYMapa`.
* **Capa Control:** `ServicioFiltrosAnaliticos`.
* **Capa Entity:** `ZonaTerritorial`, `DatosComerciales`.
* **Secuencia de ejecución:**
  1. **Captura y validación en interfaz (Pasos 1–3):** El actor ejecuta `aplicarFiltrosDinamicos()` y `filtrarPorProvinciaCanton(provincia,canton)` en `PanelFiltrosYMapa`, que valida internamente los parámetros mediante `validarSeleccionTerritorial()`.
  2. **Validación territorial y consulta filtrada (Pasos 4–8):** El panel envía `aplicarFiltrosDinamicos(criteriosConsolidados)` a `ServicioFiltrosAnaliticos`, que confirma `territorioValido` en `ZonaTerritorial` y recupera `datosFiltrados` desde `DatosComerciales` (`consultarDatosPorFiltros(criterios)`).
  3. **Actualización sincronizada de vistas (Pasos 9–10):** El `conjuntoDeDatosFiltrados` retorna a `PanelFiltrosYMapa` para refrescar la interfaz (`actualizarMapaYTablero()`).

<p align="center">
  <img src="https://github.com/user-attachments/assets/c1f52f45-6d46-4761-961d-c00759c72bb4" alt="CU-6.1 - Aplicar Filtros Dinámicos" style="max-width: 100%; height: auto;">
</p>

---

#### CU-6.2: Visualizar Información Ejecutiva

**Descripción del flujo:**  
Este diagrama representa el acceso a vistas gerenciales simplificadas y de alta legibilidad diseñado para el **Gerente General** o **Jefe Comercial**. Desde `TableroEjecutivo`, `ServicioInformacionEjecutiva` consolida los indicadores resumidos desde `IndicadorGeografico` y las capas territoriales desde `ZonaTerritorial`, aplicando en la interfaz un renderizado cartográfico claro orientado a usuarios no técnicos.

* **Actor involucrado:** Gerente / Jefe Comercial.
* **Capa Boundary:** `TableroEjecutivo`.
* **Capa Control:** `ServicioInformacionEjecutiva`.
* **Capa Entity:** `IndicadorGeografico`, `ZonaTerritorial`.
* **Secuencia de ejecución:**
  1. **Solicitud de vista ejecutiva (Pasos 1–2):** El actor invoca `visualizarInformacionEjecutiva()` en `TableroEjecutivo`, que solicita `consultarTableroInteractivo()` a `ServicioInformacionEjecutiva`.
  2. **Obtención de KPIs y capas territoriales (Pasos 3–6):** El servicio recupera `resumenKPI` desde `IndicadorGeografico` (`consultarIndicadoresDisponibles()`) y `capasTerritoriales` desde `ZonaTerritorial` (`consultarZonasYCobertura()`).
  3. **Renderizado ejecutivo simplificado (Pasos 7–9):** Los `datosEjecutivosYCapas` regresan a `TableroEjecutivo`, que ejecuta internamente `visualizarMapaClaro()` y presenta la vista final (`mostrarTableroYMapaLegible()`).

<p align="center">
  <img src="https://github.com/user-attachments/assets/964688c5-6476-4290-b88b-65cbe3078965" alt="CU-6.2 - Visualizar Información Ejecutiva" style="max-width: 100%; height: auto;">
</p>

---

#### CU-6.3: Gestionar Perfiles de Usuario

**Descripción del flujo:**  
Este diagrama contempla dos flujos complementarios de control de acceso basado en roles (**RBAC**): la administración de permisos por parte del **Administrador del Sistema** en `PanelAdministracion` (habilitando vistas globales para gerencia y vistas acotadas para jefaturas comerciales sobre `PerfilYPermisos`), y la validación en tiempo de ejecución cuando un **Gerente**, **Jefe** o **Analista** accede a `VistaAplicacion`, donde `ControlAccesoRBAC` aplica las restricciones territoriales correspondientes.

* **Actores involucrados:** Administrador del Sistema, Gerente / Jefe / Analista.
* **Capa Boundary:** `PanelAdministracion`, `VistaAplicacion`.
* **Capa Control:** `ServicioPerfilesUsuario`, `ControlAccesoRBAC`.
* **Capa Entity:** `PerfilYPermisos`.
* **Secuencia de ejecución:**
  1. **Consulta de roles existentes (Pasos 1–6):** El Administrador inicia `gestionarPerfilesUsuario()`; `ServicioPerfilesUsuario` consulta `definicionesDeRol` en `PerfilYPermisos` y despliega la configuración actual en `PanelAdministracion` (`mostrarConfiguracion()`).
  2. **Configuración de permisos por perfil (Pasos 7–16):** El Administrador ejecuta `habilitarVistaGerencia(roles)` y `habilitarVistaJefaturaComercial(roles)`; el servicio persiste ambas reglas en `PerfilYPermisos` y confirma la actualización (`mostrarConfirmacion()`).
  3. **Aplicación de control de acceso RBAC en sesión (Pasos 17–22):** Al ingresar un usuario mediante `usarPerfilUsuario()` en `VistaAplicacion`, se invoca `controlarAccesoPorRol(identidad,recurso)` en `ControlAccesoRBAC`, que consulta `permisosYRestriccionesTerritoriales` en `PerfilYPermisos` y habilita únicamente las vistas y zonas autorizadas (`mostrarVistaSegunRol()`).

<p align="center">
  <img src="https://github.com/user-attachments/assets/384555c7-285d-47bf-b95c-f56f2374c83c" alt="CU-6.3 - Gestionar Perfiles de Usuario" style="max-width: 100%; height: auto;">
</p>