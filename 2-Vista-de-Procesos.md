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