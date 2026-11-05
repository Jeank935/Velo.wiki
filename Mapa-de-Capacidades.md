
<img width="1736" height="906" alt="Imagen de ChatGPT 4 nov 2026, 10_17_16 p m" src="https://github.com/user-attachments/assets/aefdbaaa-0cc8-4ac8-8beb-2e550c0fe2cf" />

# Mapa de capacidades de negocio

El mapa de capacidades presenta las capacidades que Loja Gas necesita para comprender su presencia territorial, evaluar el desempeño comercial e identificar oportunidades de crecimiento. Su organización relaciona la información disponible con las actividades de análisis y las decisiones del negocio.

## Dominios de capacidad

| Dominio | Propósito para el negocio |
|---|---|
| **1. Integración y Calidad de Datos** | Consolidar la información de Odoo y otras fuentes, organizar las ubicaciones geográficas y mantener datos confiables para el análisis. |
| **2. Gestión de Información Comercial** | Analizar las ventas, el comportamiento de los clientes y el desempeño de los distribuidores por territorio, producto y período. |
| **3. Analítica Geoespacial** | Relacionar la información comercial con su ubicación para reconocer patrones, concentraciones y áreas de influencia. |
| **4. Inteligencia Comercial Territorial** | Comprender la cobertura propia, detectar zonas sin atención y comparar la presencia comercial con la competencia. |
| **5. Soporte a la Toma de Decisiones** | Evaluar indicadores territoriales y priorizar oportunidades de expansión a partir de las brechas de cobertura identificadas. |
| **6. Consulta y Comunicación Comercial** | Facilitar la consulta de información, la interpretación de resultados y el acceso según las responsabilidades de cada equipo. |

## Lectura del mapa

Cada columna representa un dominio de capacidad. Los encabezados secundarios identifican sus subcapacidades y las viñetas describen su alcance funcional.

El orden comienza con la integración de datos y continúa con su análisis, interpretación y uso en la gestión comercial. Esta disposición facilita la lectura y no establece una secuencia obligatoria de ejecución ni una prioridad de implementación.

## Aplicación en Loja Gas

La propuesta aprovecha la información comercial administrada en Odoo y la complementa con información geográfica y datos disponibles sobre competidores. Esto permite analizar las ventas junto con la ubicación de los clientes y la cobertura de los distribuidores.

Por ejemplo, identificar clientes en una zona con baja cobertura puede orientar la evaluación de nuevas oportunidades de atención. Comparar la concentración de distribuidores con las ventas del territorio también puede ayudar a reconocer sectores que requieren una revisión comercial.

La gerencia podrá utilizar esta visión para evaluar oportunidades de crecimiento, mientras que las jefaturas comerciales y los analistas podrán profundizar en las condiciones de cada zona. La utilidad de estos análisis dependerá de la calidad y actualización de los datos disponibles.

## Relación con la solución tecnológica

Las capacidades expresan lo que el negocio necesita poder hacer. Odoo, los mapas interactivos, los filtros y los tableros son herramientas que permiten ejercerlas.

Los seis dominios sirven como referencia para relacionar los objetivos comerciales con los casos de uso y los componentes de la solución. Su agrupación no exige implementar un módulo de software independiente por cada dominio.

# ¿Cómo ayuda la solución a Loja Gas?

La información comercial se conecta con el territorio para responder tres preguntas del negocio.

```mermaid
flowchart TB
    A["Información comercial de Odoo<br/>Clientes · Distribuidores · Ventas"]
    B["Información organizada y validada"]
    C["Mapa comercial de Loja Gas"]

    A --> B --> C

    C --> D["¿Dónde falta atención?"]
    C --> E["¿Cómo se comportan las ventas?"]
    C --> F["¿Dónde podemos crecer?"]

    D --> G["Ubicar clientes y comparar<br/>la cobertura de distribuidores"]
    E --> H["Comparar resultados por<br/>zona, producto y período"]
    F --> I["Evaluar cobertura propia<br/>y presencia de competidores"]

    G --> J["Evaluar sectores donde<br/>fortalecer la atención"]
    H --> K["Orientar el seguimiento<br/>del equipo comercial"]
    I --> L["Priorizar zonas para<br/>evaluar la expansión"]

    classDef fuente fill:#E8F7FA,stroke:#079FB5,color:#202A50
    classDef principal fill:#202A50,stroke:#202A50,color:#FFFFFF
    classDef pregunta fill:#079FB5,stroke:#079FB5,color:#FFFFFF
    classDef analisis fill:#F3F6FA,stroke:#9ABAC8,color:#202A50
    classDef decision fill:#D8F2F5,stroke:#079FB5,color:#202A50

    class A,B fuente
    class C principal
    class D,E,F pregunta
    class G,H,I analisis
    class J,K,L decision
```

## Ejemplo de aplicación

> **Escenario ilustrativo:** el equipo comercial necesita evaluar una zona con clientes registrados y poca cobertura de distribución.

```mermaid
flowchart LR
    A["Situación<br/>Clientes en una zona<br/>con poca cobertura"]
    B["Consulta<br/>Seleccionar la zona<br/>en el mapa"]
    C["Análisis<br/>Revisar clientes,<br/>distribuidores y ventas"]
    D["Decisión comercial<br/>Evaluar cómo fortalecer<br/>la atención del sector"]

    A --> B --> C --> D

    style A fill:#E8F7FA,stroke:#079FB5,color:#202A50
    style B fill:#079FB5,stroke:#079FB5,color:#FFFFFF
    style C fill:#E8F7FA,stroke:#079FB5,color:#202A50
    style D fill:#202A50,stroke:#202A50,color:#FFFFFF
```

## Fortalezas de la propuesta

| Información conectada | Comprensión del territorio | Apoyo a decisiones |
|:---:|:---:|:---:|
| Aprovecha los registros comerciales de Odoo. | Relaciona ventas, clientes y distribuidores con su ubicación. | Permite comparar zonas y evaluar oportunidades. |

> Los ejemplos representan usos propuestos. Las decisiones requieren datos confiables y la validación del equipo comercial de Loja Gas.