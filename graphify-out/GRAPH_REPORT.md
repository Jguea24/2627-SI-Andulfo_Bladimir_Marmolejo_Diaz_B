# Graph Report - 2627-SI-Andulfo_Bladimir_Marmolejo_Diaz_B  (2026-12-29)

## Corpus Check
- Corpus is ~3,524 words - fits in a single context window. You may not need a graph.

## Summary
- 51 nodes · 84 edges · 8 communities
- Extraction: 94% EXTRACTED · 6% INFERRED · 0% AMBIGUOUS · INFERRED: 5 edges (avg confidence: 0.87)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Monitoreo y entrega final
- Seguridad web
- Plan y estado del proyecto
- Activos, amenazas y riesgos
- Guia y redes LAN WiFi
- Fundamentos y estandares
- Seguridad en bases de datos
- Entorno organizacional

## God Nodes (most connected - your core abstractions)
1. `Guía de Prácticas #01 (PDF)` - 11 edges
2. `Actividad 4. Seguridad web` - 11 edges
3. `Actividad 3. Riesgos, amenazas y vulnerabilidades` - 10 edges
4. `Actividad 7. Tráfico, monitoreo y evidencias` - 10 edges
5. `Proyecto Seguridad Informática (README)` - 9 edges
6. `Actividad 2. Fundamentos, modelos y estándares` - 9 edges
7. `Actividad 5. Seguridad en bases de datos` - 9 edges
8. `Actividad 1. Entorno organizacional y activos` - 8 edges
9. `Actividad 6. Redes LAN e inalámbricas` - 7 edges
10. `Actividad 8. Propuesta integral` - 6 edges

## Surprising Connections (you probably didn't know these)
- `Proyecto Seguridad Informática (README)` --references--> `Guía de Prácticas #01 (PDF)`  [EXTRACTED]
  README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Observaciones sobre la guía` --references--> `Guía de Prácticas #01 (PDF)`  [EXTRACTED]
  README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Entrega 1: Fundamentos y riesgos (semanas 1-5, 10 h)` --implements--> `Actividad 1. Entorno organizacional y activos`  [EXTRACTED]
  entregas/entrega-1-fundamentos-riesgos/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Actividad 1. Entorno organizacional y activos` --conceptually_related_to--> `Organización SIN DEFINIR (bloqueo principal)`  [EXTRACTED]
  guia/Guia_Practicas_01_Seguridad_Informatica.pdf → README.md
- `Entrega 1: Fundamentos y riesgos (semanas 1-5, 10 h)` --implements--> `Actividad 2. Fundamentos, modelos y estándares`  [EXTRACTED]
  entregas/entrega-1-fundamentos-riesgos/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf

## Hyperedges (group relationships)
- **Contenido de la propuesta integral** — guia_guia_practicas_01_seguridad_informatica_matriz, guia_guia_practicas_01_seguridad_informatica_dev_seguro, guia_guia_practicas_01_seguridad_informatica_roles, guia_guia_practicas_01_seguridad_informatica_vlan, guia_guia_practicas_01_seguridad_informatica_wifi, guia_guia_practicas_01_seguridad_informatica_politicas, guia_guia_practicas_01_seguridad_informatica_incidentes [EXTRACTED 1.00]

## Communities (8 total, 0 thin omitted)

### Community 0 - "Monitoreo y entrega final"
Cohesion: 0.27
Nodes (10): Entrega 3: Seguridad en bases de datos (semanas 8-9, 4 h), Entrega 4: Redes y propuesta final (semanas 10-16, 13 h), Actividad 7. Tráfico, monitoreo y evidencias, Actividad 8. Propuesta integral, Actividad 9. Presentación final, Plan de respuesta ante incidentes, Revisión de logs (Wazuh, sistema, web, base de datos), Políticas de seguridad (+2 more)

### Community 1 - "Seguridad web"
Cohesion: 0.28
Nodes (9): Actividad 4. Seguridad web, Arquitectura de la aplicación web, Controles de desarrollo seguro, Reglas éticas: solo entornos propios o autorizados, Laboratorio controlado (Juice Shop, DVWA, WebGoat), Vulnerabilidades OWASP, Inyección SQL y consultas preparadas, Superficie de ataque web (+1 more)

### Community 2 - "Plan y estado del proyecto"
Cohesion: 0.40
Nodes (6): Entrega 1: Fundamentos y riesgos (semanas 1-5, 10 h), Entrega 2: Seguridad web (semanas 6-7, 5 h), Informe en formato UEA (APA 7.ª), Decisiones pendientes (equipo, fecha, plantilla UEA), Proyecto Seguridad Informática (README), Hoja de ruta de 32 horas

### Community 3 - "Activos, amenazas y riesgos"
Cohesion: 0.40
Nodes (6): Actividad 3. Riesgos, amenazas y vulnerabilidades, Inventario de activos de información, Amenazas internas y externas, Perfiles de atacante, Matriz de riesgos, Tabla activo/amenaza/vulnerabilidad/impacto/control

### Community 4 - "Guia y redes LAN WiFi"
Cohesion: 0.33
Nodes (6): Actividad 6. Redes LAN e inalámbricas, Guía de Prácticas #01 (PDF), Topología LAN simulada (Packet Tracer, GNS3, EVE-NG), VLAN, ACL y seguridad de puertos, WiFi segura (WPA2/WPA3, red de invitados), Observaciones sobre la guía

### Community 5 - "Fundamentos y estandares"
Cohesion: 0.40
Nodes (5): Actividad 2. Fundamentos, modelos y estándares, ISO/IEC 27001 y 27002, Medidas de seguridad física y lógica, Marco de Ciberseguridad NIST, Principios: autenticación, autorización, trazabilidad, no repudio, continuidad

### Community 6 - "Seguridad en bases de datos"
Cohesion: 0.40
Nodes (5): Actividad 5. Seguridad en bases de datos, Base de datos del escenario, Cifrado y hardening de base de datos, Respaldo, restauración y auditoría, Control de acceso, roles y mínimo privilegio

### Community 7 - "Entorno organizacional"
Cohesion: 0.50
Nodes (4): Actividad 1. Entorno organizacional y activos, Clasificación CIA (confidencialidad, integridad, disponibilidad), Diagrama general del entorno tecnológico, Organización SIN DEFINIR (bloqueo principal)

## Knowledge Gaps
- **23 isolated node(s):** `Clasificación CIA (confidencialidad, integridad, disponibilidad)`, `Diagrama general del entorno tecnológico`, `Principios: autenticación, autorización, trazabilidad, no repudio, continuidad`, `ISO/IEC 27001 y 27002`, `Marco de Ciberseguridad NIST` (+18 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 23 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Guía de Prácticas #01 (PDF)` connect `Guia y redes LAN WiFi` to `Monitoreo y entrega final`, `Seguridad web`, `Plan y estado del proyecto`, `Activos, amenazas y riesgos`, `Fundamentos y estandares`, `Seguridad en bases de datos`, `Entorno organizacional`?**
  _High betweenness centrality (0.351) - this node is a cross-community bridge._
- **What connects `Clasificación CIA (confidencialidad, integridad, disponibilidad)`, `Diagrama general del entorno tecnológico`, `Principios: autenticación, autorización, trazabilidad, no repudio, continuidad` to the rest of the system?**
  _23 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Why does `Actividad 4. Seguridad web` connect `Seguridad web` to `Monitoreo y entrega final`, `Plan y estado del proyecto`, `Activos, amenazas y riesgos`, `Guia y redes LAN WiFi`?**
  _High betweenness centrality (0.256) - this node is a cross-community bridge._
- **Why does `Actividad 3. Riesgos, amenazas y vulnerabilidades` connect `Activos, amenazas y riesgos` to `Seguridad web`, `Plan y estado del proyecto`, `Guia y redes LAN WiFi`, `Fundamentos y estandares`, `Seguridad en bases de datos`, `Entorno organizacional`?**
  _High betweenness centrality (0.230) - this node is a cross-community bridge._