# Graph Report - 2627-SI-Andulfo_Bladimir_Marmolejo_Diaz_B  (2026-12-29)

## Corpus Check
- 12 files · ~22,451 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 20 file(s) not represented in the graph (top: (none) 18, .drawio 1, .pptx 1)
- WARNING: 20 of 37 files seen (54%) have no supported extractor and are missing from this graph entirely. It may look complete while representing only part of the codebase.

## Summary
- 169 nodes · 203 edges · 12 communities
- Extraction: 98% EXTRACTED · 2% INFERRED · 0% AMBIGUOUS · INFERRED: 5 edges (avg confidence: 0.87)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `36aea895`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Guía de Prácticas #01 (PDF)
- Seguridad web
- 03. Diagrama general del entorno inicial (actividad 1.5)
- Actividad 3. Riesgos, amenazas y vulnerabilidades
- Informe de avance 01. Guía de Prácticas #01
- Sección 2. Fundamentos, modelos y estándares de seguridad informática
- Sección 3. Gestión del riesgo, amenazas y vulnerabilidades
- 1.2. Contexto general
- 5.3. Sección 3. Gestión del riesgo, amenazas y vulnerabilidades
- 1.2. Contexto general
- 5.2. Sección 2. Fundamentos, modelos y estándares
- Seguridad informática en BRITEL

## God Nodes (most connected - your core abstractions)
1. `Seguridad informática en BRITEL` - 11 edges
2. `Actividad 4. Seguridad web` - 11 edges
3. `Guía de Prácticas #01 (PDF)` - 11 edges
4. `Actividad 7. Tráfico, monitoreo y evidencias` - 10 edges
5. `Actividad 3. Riesgos, amenazas y vulnerabilidades` - 10 edges
6. `Informe de avance 01. Guía de Prácticas #01` - 9 edges
7. `Proyecto Seguridad Informática (README)` - 9 edges
8. `Actividad 2. Fundamentos, modelos y estándares` - 9 edges
9. `Actividad 5. Seguridad en bases de datos` - 9 edges
10. `Sección 2. Fundamentos, modelos y estándares de seguridad informática` - 8 edges

## Surprising Connections (you probably didn't know these)
- `Entrega 2: Seguridad web (semanas 6-7, 5 h)` --implements--> `Actividad 7. Tráfico, monitoreo y evidencias`  [EXTRACTED]
  entregas/entrega-2-seguridad-web/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Entrega 2: Seguridad web (semanas 6-7, 5 h)` --implements--> `Actividad 4. Seguridad web`  [EXTRACTED]
  entregas/entrega-2-seguridad-web/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Observaciones sobre la guía` --references--> `Guía de Prácticas #01 (PDF)`  [EXTRACTED]
  README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Actividad 1. Entorno organizacional y activos` --conceptually_related_to--> `Organización SIN DEFINIR (bloqueo principal)`  [EXTRACTED]
  guia/Guia_Practicas_01_Seguridad_Informatica.pdf → README.md
- `Entrega 3: Seguridad en bases de datos (semanas 8-9, 4 h)` --implements--> `Actividad 7. Tráfico, monitoreo y evidencias`  [EXTRACTED]
  entregas/entrega-3-seguridad-bd/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf

## Hyperedges (group relationships)
- **Contenido de la propuesta integral** — guia_guia_practicas_01_seguridad_informatica_matriz, guia_guia_practicas_01_seguridad_informatica_dev_seguro, guia_guia_practicas_01_seguridad_informatica_roles, guia_guia_practicas_01_seguridad_informatica_vlan, guia_guia_practicas_01_seguridad_informatica_wifi, guia_guia_practicas_01_seguridad_informatica_politicas, guia_guia_practicas_01_seguridad_informatica_incidentes [EXTRACTED 1.00]

## Communities (12 total, 0 thin omitted)

### Community 0 - "Guía de Prácticas #01 (PDF)"
Cohesion: 0.12
Nodes (25): Entrega 3: Seguridad en bases de datos (semanas 8-9, 4 h), Entrega 4: Redes y propuesta final (semanas 10-16, 13 h), Actividad 5. Seguridad en bases de datos, Actividad 6. Redes LAN e inalámbricas, Actividad 7. Tráfico, monitoreo y evidencias, Actividad 8. Propuesta integral, Actividad 9. Presentación final, Base de datos del escenario (+17 more)

### Community 1 - "Seguridad web"
Cohesion: 0.28
Nodes (9): Actividad 4. Seguridad web, Arquitectura de la aplicación web, Controles de desarrollo seguro, Reglas éticas: solo entornos propios o autorizados, Laboratorio controlado (Juice Shop, DVWA, WebGoat), Vulnerabilidades OWASP, Inyección SQL y consultas preparadas, Superficie de ataque web (+1 more)

### Community 2 - "03. Diagrama general del entorno inicial (actividad 1.5)"
Cohesion: 0.12
Nodes (11): 03. Diagrama general del entorno inicial (actividad 1.5), Controles existentes, Controles que NO existen, Código Mermaid, Diagrama, Leyenda, 05. Registro de procedencia de datos, 1. Datos públicos (+3 more)

### Community 3 - "Actividad 3. Riesgos, amenazas y vulnerabilidades"
Cohesion: 0.16
Nodes (17): Entrega 1: Fundamentos y riesgos (semanas 1-5, 10 h), Entrega 2: Seguridad web (semanas 6-7, 5 h), Actividad 1. Entorno organizacional y activos, Actividad 2. Fundamentos, modelos y estándares, Actividad 3. Riesgos, amenazas y vulnerabilidades, Inventario de activos de información, Amenazas internas y externas, Perfiles de atacante (+9 more)

### Community 4 - "Informe de avance 01. Guía de Prácticas #01"
Cohesion: 0.13
Nodes (15): 1. Datos informativos, 2. Introducción, 3. Objetivos, 4.1. Escenario, 4.2. Procedimiento, 4.3. Verificación de los identificadores de control, 4.4. Etiquetado de datos, 4.5. Consideraciones éticas y límites (+7 more)

### Community 5 - "Sección 2. Fundamentos, modelos y estándares de seguridad informática"
Cohesion: 0.15
Nodes (13): 2.1. Conceptos de seguridad aplicados a BRITEL, 2.2. Relación con modelos y estándares, 2.3. Medidas de seguridad física y lógica, 2.4. Tabla relacional de activos, amenazas y controles, CIS Controls v8, grupo de implementación 1 (IG1), ISO/IEC 27001:2022 (cláusulas), ISO/IEC 27002:2022 (controles), Justificación de controles prioritarios (+5 more)

### Community 6 - "Sección 3. Gestión del riesgo, amenazas y vulnerabilidades"
Cohesion: 0.15
Nodes (13): 3.1. Amenazas internas y externas, 3.2. Perfiles de atacantes, 3.3. Matriz de riesgos 5×5, 3.4. Priorización justificada, Criterios, Escalas, Hoja de ruta, Mapa de calor 5×5 (+5 more)

### Community 7 - "1.2. Contexto general"
Cohesion: 0.15
Nodes (13): 1.2. Contexto general, 1.3. Inventario de activos de información, 1.4. Clasificación por confidencialidad, integridad y disponibilidad, 1.5. Diagrama general del entorno tecnológico, 5.1. Sección 1. Entorno organizacional y activos de información, 5. Resultados, Conectividad, Criterios de valoración (+5 more)

### Community 8 - "5.3. Sección 3. Gestión del riesgo, amenazas y vulnerabilidades"
Cohesion: 0.15
Nodes (13): 3.1. Amenazas internas y externas, 3.2. Perfiles de atacantes, 3.3. Matriz de riesgos 5×5, 3.4. Priorización justificada, 5.3. Sección 3. Gestión del riesgo, amenazas y vulnerabilidades, Criterios, Escalas, Hoja de ruta (+5 more)

### Community 9 - "1.2. Contexto general"
Cohesion: 0.18
Nodes (11): 1.2. Contexto general, 1.3. Inventario de activos de información, 1.4. Clasificación por confidencialidad, integridad y disponibilidad, Conectividad, Criterios de valoración, Necesidades de protección de la información, Resumen de criticidad, Sección 1. Caracterización del entorno organizacional y activos de información (+3 more)

### Community 10 - "5.2. Sección 2. Fundamentos, modelos y estándares"
Cohesion: 0.18
Nodes (11): 2.1. Conceptos de seguridad aplicados a BRITEL, 2.2. Relación con modelos y estándares, 2.3. Medidas de seguridad física y lógica, 2.4. Tabla relacional de activos, amenazas y controles, 5.2. Sección 2. Fundamentos, modelos y estándares, CIS Controls v8, grupo de implementación 1 (IG1), ISO/IEC 27001:2022 (cláusulas), ISO/IEC 27002:2022 (controles) (+3 more)

### Community 11 - "Seguridad informática en BRITEL"
Cohesion: 0.18
Nodes (11): Activos: 9 de 19 son críticos, Arquitectura supuesta del entorno, Avance 01: entorno, estándares y riesgos, Conclusiones, Contexto: una empresa real, un escenario supuesto, Estándares: cada uno cumple una función, Hallazgos del escenario: protección básica, brechas clave, Los cuatro riesgos críticos (+3 more)

## Knowledge Gaps
- **23 isolated node(s):** `Plan de respuesta ante incidentes`, `Revisión de logs (Wazuh, sistema, web, base de datos)`, `Políticas de seguridad`, `Video de 10 a 15 minutos`, `Captura de tráfico (Wireshark)` (+18 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 108 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Informe de avance 01. Guía de Prácticas #01` connect `Informe de avance 01. Guía de Prácticas #01` to `03. Diagrama general del entorno inicial (actividad 1.5)`, `1.2. Contexto general`?**
  _High betweenness centrality (0.282) - this node is a cross-community bridge._
- **What connects `Plan de respuesta ante incidentes`, `Revisión de logs (Wazuh, sistema, web, base de datos)`, `Políticas de seguridad` to the rest of the system?**
  _23 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Guía de Prácticas #01 (PDF)` be split into smaller, more focused modules?**
  _Cohesion score 0.12333333333333334 - nodes in this community are weakly interconnected._
- **Why does `5. Resultados` connect `1.2. Contexto general` to `Informe de avance 01. Guía de Prácticas #01`, `5.3. Sección 3. Gestión del riesgo, amenazas y vulnerabilidades`, `5.2. Sección 2. Fundamentos, modelos y estándares`?**
  _High betweenness centrality (0.239) - this node is a cross-community bridge._
- **Should `03. Diagrama general del entorno inicial (actividad 1.5)` be split into smaller, more focused modules?**
  _Cohesion score 0.12418300653594772 - nodes in this community are weakly interconnected._
- **Why does `Sección 2. Fundamentos, modelos y estándares de seguridad informática` connect `Sección 2. Fundamentos, modelos y estándares de seguridad informática` to `03. Diagrama general del entorno inicial (actividad 1.5)`?**
  _High betweenness centrality (0.094) - this node is a cross-community bridge._
- **Should `Informe de avance 01. Guía de Prácticas #01` be split into smaller, more focused modules?**
  _Cohesion score 0.13333333333333333 - nodes in this community are weakly interconnected._