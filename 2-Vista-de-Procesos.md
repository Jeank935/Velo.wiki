Esta sección documenta el comportamiento dinámico del sistema mediante diagramas de secuencia estructurados bajo el patrón arquitectónico **Boundary – Control – Entity (BCE)**, detallando la interacción entre los actores de negocio, los componentes de interfaz, la lógica de control y las entidades persistentes.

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