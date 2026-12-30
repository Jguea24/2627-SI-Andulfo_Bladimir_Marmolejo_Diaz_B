# Seguridad Informática: Guía de Prácticas #01

**Diseño, análisis y evaluación de un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado.**

Universidad Estatal Amazónica · Ingeniería en Telecomunicaciones e Informática · Asignatura `UEA-L-UFPTI-015`

Documento fuente: [guia/Guia_Practicas_01_Seguridad_Informatica.pdf](guia/Guia_Practicas_01_Seguridad_Informatica.pdf)

---

## 1. Estado del proyecto

| Elemento | Estado |
|---|---|
| **Organización de trabajo (real o ficticia)** | ⚠️ **SIN DEFINIR.** Todavía no se ha elegido la empresa |
| Análisis de la guía y hoja de ruta | ✅ Hecho |
| Actividades 1 a 9 | ⏸️ No iniciadas |
| Estructura de las 4 entregas | ✅ Creada, sin contenido técnico |
| Integrantes del equipo (máximo 3) | ❓ Sin registrar |
| Formato de informe de la UEA | ❓ No está en el proyecto |
| Fecha exacta de entrega | ❓ Solo se sabe que es al finalizar la semana 16 |

**Bloqueo principal:** sin organización definida no se puede empezar la actividad 1, y las actividades 2 a 8 dependen de ella.

---

## 2. Ficha de la práctica

| Dato | Detalle |
|---|---|
| Tipo | Prácticas experimentales de escritorio |
| Duración | 32 horas |
| Modalidad | Individual o grupal (máximo 3 personas) |
| Desarrollo | Semanas 1 a 15 |
| Entrega | Al finalizar la semana 16, por el Aula Virtual (Moodle) |
| Entregables | Informe en formato UEA **y** video o exposición virtual de 10 a 15 minutos |

**Objetivo:** describir los conceptos, modelos y estándares de seguridad informática; aplicar principios de seguridad al diseño de sistemas web; evaluar amenazas y riesgos en sistemas y bases de datos; y diseñar soluciones de seguridad para redes LAN e inalámbricas, con herramientas digitales y en entornos controlados.

### Reglas éticas (obligatorias)

- Todo escaneo, prueba o captura se hace solo en entornos **propios, simulados o con autorización expresa**.
- No se interviene ningún sistema real no autorizado, aunque la organización elegida sea real.
- Juice Shop, DVWA y WebGoat se usan solo con fines educativos y en instalaciones propias.

---

## 3. Estructura obligatoria del informe

| Sección | Qué debe contener |
|---|---|
| **Introducción** | Fundamentación teórica, antecedentes y justificación, con citas de no más de 5 años |
| **Desarrollo** | Actividades realizadas, escenarios (escritorio, espacios abiertos, instalaciones), ubicación, características y procedimientos |
| **Resultados** | Resultados explicados actividad por actividad |
| **Conclusiones** | Hallazgos principales, precisos y ligados al objetivo |
| **Bibliografía** | APA 7.ª edición; referencias de más de 5 años solo en casos excepcionales |
| **Anexos** | Fotografías, capturas, enlaces, diagramas, matrices, tablas de controles, evidencias y enlace del video |

---

## 4. Análisis de las actividades

### Mapa de dependencias

```mermaid
flowchart LR
    A0[Elegir organización] --> A1[1. Entorno y activos]
    A1 --> A2[2. Fundamentos y estándares]
    A1 --> A3[3. Gestión de riesgos]
    A2 --> A3
    A3 --> A4[4. Web]
    A3 --> A5[5. Base de datos]
    A3 --> A6[6. LAN e inalámbrica]
    A4 --> A7[7. Tráfico y monitoreo]
    A5 --> A7
    A6 --> A7
    A7 --> A8[8. Propuesta integral]
    A8 --> A9[9. Informe y video]
```

### Actividad 1. Entorno organizacional y activos

| Punto | Qué pide |
|---|---|
| 1.1 | Elegir un entorno ficticio o realista: institución educativa, empresa comercial, entidad pública, clínica, cooperativa, oficina, campus o pequeña empresa tecnológica |
| 1.2 | Describir nombre ficticio, actividad, número de usuarios, áreas, servicios tecnológicos, sistemas principales, conectividad interna y externa, y necesidades de protección |
| 1.3 | Identificar activos: equipos, servidores, bases de datos, aplicaciones web, autenticación, información sensible, redes LAN e inalámbricas, móviles y nube |
| 1.4 | Clasificar los activos por confidencialidad, integridad y disponibilidad |
| 1.5 | Diagrama general con usuarios, áreas, LAN, WiFi, servidores, base de datos, aplicación web, internet y controles existentes o propuestos |

**Productos:** ficha de la organización, inventario clasificado (CIA) y diagrama (Draw.io, Lucidchart, Visio, PowerPoint o Canva).

### Actividad 2. Fundamentos, modelos y estándares

| Punto | Qué pide |
|---|---|
| 2.1 | Aplicar al escenario: confidencialidad, integridad, disponibilidad, autenticación, autorización, trazabilidad, no repudio y continuidad |
| 2.2 | Relacionarlo con ISO/IEC 27001, ISO/IEC 27002, NIST CSF, gestión de riesgos y políticas internas |
| 2.3 | Medidas físicas y lógicas: acceso físico, protección de equipos, copias de seguridad, antivirus/EDR, actualizaciones, contraseñas, políticas de usuarios, registro de eventos, segmentación y cifrado |
| 2.4 | Tabla **activo / amenaza / vulnerabilidad / impacto / control** |

**Productos:** conceptos aplicados, mapeo a estándares, lista de medidas y tabla 2.4.

### Actividad 3. Riesgos, amenazas y vulnerabilidades

| Punto | Qué pide |
|---|---|
| 3.1 | Amenazas internas y externas: malware, phishing, accesos no autorizados, pérdida de información, robo de credenciales, ingeniería social, errores humanos, fallas de configuración, ataques web, ataques a bases de datos e interceptación WiFi |
| 3.2 | Perfiles de atacante: interno negligente, interno malintencionado, externo, ciberdelincuente, bot, competidor desleal y actor oportunista |
| 3.3 | Matriz: **activo, amenaza, vulnerabilidad, probabilidad, impacto, nivel de riesgo y tratamiento** |
| 3.4 | Priorizar y justificar: atención inmediata frente a controles preventivos, correctivos o de monitoreo |

**Productos:** catálogo de amenazas, perfiles, matriz de riesgos y priorización.

### Actividad 4. Seguridad web

| Punto | Qué pide |
|---|---|
| 4.1 | Definir una aplicación web de la organización (portal, matrículas, tienda, citas, intranet, panel, API o consultas) |
| 4.2 | Arquitectura: cliente, servidor web, servidor de aplicaciones, base de datos, autenticación, sesiones, API, HTTPS y roles |
| 4.3 | Superficie de ataque: login, registro, panel administrativo, parámetros URL, subida de archivos, API, cookies, sesiones y conexión a la base de datos |
| 4.4 | Vulnerabilidades según OWASP: inyección, autenticación, control de acceso roto, exposición de datos, configuración insegura, XSS, componentes vulnerables, y registro y monitoreo |
| 4.5 | Usar un laboratorio controlado, si está disponible (Juice Shop, DVWA, WebGoat) |
| 4.6 | Revisión básica con OWASP ZAP, Burp Community, navegador o listas de verificación, **con capturas y explicación** |
| 4.7 | Controles: validación de entradas, consultas preparadas, autenticación, sesiones, roles, cookies, HTTPS, errores, registros y protección de API |

**Productos:** arquitectura, superficie de ataque, análisis OWASP, evidencias del laboratorio y controles.

### Actividad 5. Seguridad en bases de datos

| Punto | Qué pide |
|---|---|
| 5.1 | Definir la base de datos del escenario |
| 5.2 | Activos, amenazas y riesgos: información sensible, credenciales, datos personales, registros financieros, información académica, historiales y configuraciones críticas |
| 5.3 | Control de acceso: administradores, operativos, consulta, roles, mínimo privilegio y restricción de permisos |
| 5.4 | Implementar o describir: creación de usuarios, asignación y revocación de permisos, contraseñas, respaldo, restauración y auditoría |
| 5.5 | Explicar la inyección SQL de forma conceptual y su mitigación: validación, consultas preparadas, procedimientos almacenados, errores, privilegios y monitoreo |
| 5.6 | Controles avanzados: cifrado, integridad, auditoría, monitoreo, respaldo, recuperación, hardening y separación desarrollo/producción |

**Productos:** modelo de datos, matriz de roles y privilegios, script SQL y evidencias (MySQL, PostgreSQL, MariaDB o SQLite).

> SQLite no maneja usuarios ni privilegios, así que no sirve para demostrar esa parte de 5.3 y 5.4.

### Actividad 6. Redes LAN e inalámbricas

| Punto | Qué pide |
|---|---|
| 6.1 | Diseñar o simular la red (Packet Tracer, GNS3, EVE-NG, Draw.io) |
| 6.2 | Router, switch, equipos finales, servidor, punto de acceso, segmentos, VLAN, firewall o filtrado e internet simulada |
| 6.3 | Amenazas LAN: acceso no autorizado, conexiones no controladas, puertos inseguros, falta de segmentación, tráfico sin monitoreo, contraseñas débiles, equipos sin actualizar, configuraciones por defecto y propagación de malware |
| 6.4 | Controles: VLAN, ACL, contraseñas, desactivar servicios, seguridad de puertos, monitoreo, registros y hardening |
| 6.5 | WiFi segura: SSID, autenticación, WPA2/WPA3, contraseña robusta, red de invitados, ubicación de AP, cobertura, firmware y desactivar opciones inseguras |
| 6.6 | Comparar configuración insegura y segura: red abierta, cifrado débil, clave compartida, WPS y falta de segmentación |

**Productos:** topología, plan de direccionamiento y VLAN, configuraciones, pruebas de conectividad y bloqueo, y tabla comparativa WiFi.

### Actividad 7. Tráfico, monitoreo y evidencias

| Punto | Qué pide |
|---|---|
| 7.1 | Observar tráfico con Wireshark, el simulador o registros, en un entorno autorizado |
| 7.2 | Analizar ARP, ICMP, DNS, HTTP, HTTPS/TLS, DHCP, autenticación y tráfico del simulador |
| 7.3 | Interpretar origen, destino, protocolo, tipo de paquete, puerto, riesgo y recomendación |
| 7.4 | Cuando sea posible, revisar logs (Wazuh, sistema operativo, servidor web, base de datos) |
| 7.5 | Capturas claras con explicación técnica |

**Productos:** capturas, tabla de interpretación de paquetes y revisión de logs.

### Actividad 8. Propuesta integral

| Punto | Qué pide |
|---|---|
| 8.1 | Integrar los resultados anteriores |
| 8.2 | Escenario, inventario, matriz de riesgos, controles (físicos, lógicos, web, base de datos, LAN, WiFi), políticas, monitoreo, respaldo y recuperación, y **plan de respuesta ante incidentes** |
| 8.3 | Diagrama final con los controles incorporados |
| 8.4 | Justificar el aporte a confidencialidad, integridad, disponibilidad, trazabilidad y continuidad |

**Productos:** propuesta, diagrama final y justificación. Las políticas y el plan de incidentes son contenido nuevo; el resto consolida actividades previas.

### Actividad 9. Presentación final

- **9.1** Informe en formato UEA.
- **9.2** Video de 10 a 15 minutos con: escenario, activos, matriz de riesgos, análisis web, análisis de base de datos, diseño LAN y WiFi, evidencias, propuesta y conclusiones.
- **9.3** Anexos: diagramas, capturas, matrices, tablas de controles, evidencias de simuladores y herramientas, y **enlace del video con permisos de acceso habilitados**.

---

## 5. Hoja de ruta

El calendario y el reparto de horas son una **propuesta** a partir de las 32 horas y las 16 semanas; la guía no los fija por actividad.

| Fase | Contenido | Semanas | Horas | Hito de cierre |
|---|---|---|---|---|
| 0 | Elegir organización y preparar herramientas | 1 | 1 | Organización y equipo definidos |
| 1 | Entorno y activos (Act. 1) | 1-2 | 3 | Inventario y diagrama |
| 2 | Fundamentos y estándares (Act. 2) | 3 | 3 | Tabla 2.4 |
| 3 | Riesgos (Act. 3) | 4-5 | 3 | Matriz priorizada |
| 4 | Seguridad web (Act. 4) | 6-7 | 5 | Evidencias del laboratorio |
| 5 | Base de datos (Act. 5) | 8-9 | 4 | Script y prueba de restauración |
| 6 | LAN e inalámbrica (Act. 6) | 10-11 | 5 | Simulación funcionando |
| 7 | Tráfico y monitoreo (Act. 7) | 12 | 3 | Capturas interpretadas |
| 8 | Propuesta integral (Act. 8) | 13 | 2 | Diagrama final |
| 9 | Informe y video (Act. 9) | 14-15 | 3 | Borrador revisado y video grabado |
| - | Entrega en Moodle | 16 | - | Informe y enlace del video |
| | **Total** | | **32** | |

Si el curso ya está avanzado, hay que comprimir el calendario según las semanas que queden.

### Lista de control

- [ ] **Fase 0:** definir organización, integrantes y formato UEA; confirmar fecha de entrega
- [ ] **Fase 1:** actividades 1.1 a 1.5
- [ ] **Fase 2:** actividades 2.1 a 2.4
- [ ] **Fase 3:** actividades 3.1 a 3.4
- [ ] **Fase 4:** actividades 4.1 a 4.7
- [ ] **Fase 5:** actividades 5.1 a 5.6
- [ ] **Fase 6:** actividades 6.1 a 6.6
- [ ] **Fase 7:** actividades 7.1 a 7.5
- [ ] **Fase 8:** actividades 8.1 a 8.4
- [ ] **Fase 9:** actividades 9.1 a 9.3 y entrega

Guardar capturas y referencias APA **desde la fase 1**, no al final.

### Herramientas sugeridas

| Uso | Herramienta |
|---|---|
| Diagramas | Draw.io |
| Red | Cisco Packet Tracer |
| Laboratorio web | OWASP Juice Shop o DVWA (local) |
| Revisión web | OWASP ZAP y herramientas del navegador |
| Base de datos | MySQL, MariaDB o PostgreSQL |
| Tráfico y logs | Wireshark, modo simulación de Packet Tracer; Wazuh opcional |

---

### Plan de entregas parciales

Las entregas son incrementales. La guía solo menciona una entrega formal (informe y video al finalizar la semana 16); la entrega 4 corresponde a esa.

| Entrega | Actividades | Semanas | Horas | Estado |
|---|---|---|---|---|
| [1. Fundamentos y riesgos](entregas/entrega-1-fundamentos-riesgos/README.md) | 1, 2 y 3 (fases 0 a 3) | 1-5 | 10 | ⏸️ No iniciada |
| [2. Seguridad web](entregas/entrega-2-seguridad-web/README.md) | 4, y 7 en su parte web | 6-7 | 5 | ⏸️ No iniciada |
| [3. Seguridad en bases de datos](entregas/entrega-3-seguridad-bd/README.md) | 5, y 7 en su parte de BD | 8-9 | 4 | ⏸️ No iniciada |
| [4. Redes LAN/Wi-Fi y propuesta final](entregas/entrega-4-redes-propuesta-final/README.md) | 6, 7, 8 y 9 | 10-16 | 13 | ⏸️ No iniciada |

Cada entrega tiene `documento/`, `presentacion/`, `guion-video/` y `evidencias/`.

---

## 6. Observaciones sobre la guía

Puntos que conviene aclarar o tener presentes:

1. **Empresa ficticia y fuente primaria.** La actividad 1.1 permite un entorno ficticio, pero las orientaciones generales piden escenarios cercanos al lugar de residencia con fuente primaria de información, y los anexos mencionan trabajo de campo. Consultar al docente si una organización ficticia es suficiente. Esto influye en qué empresa elegir.
2. **Campos vacíos.** La guía no indica periodo académico, ambiente ni la lista de "Herramientas a utilizar" (la tabla está vacía).
3. **Unidad.** El encabezado menciona la Unidad 4, pero las observaciones dicen que la práctica abarca todas las unidades.
4. **Versiones de estándares.** Usar ediciones vigentes (ISO/IEC 27001:2022, 27002:2022, NIST CSF 2.0 y la edición más reciente de OWASP Top 10) e indicar cuál se citó.
5. **Laboratorio y organización.** Juice Shop o DVWA no son la aplicación de la organización. El informe debe separar el **diseño propuesto** de los **hallazgos del laboratorio**.
6. **Límites del simulador.** Packet Tracer no genera capturas para Wireshark. Para TLS real conviene capturar tráfico propio. Comprobar también si la versión instalada permite WPA3; si no, documentarlo como diseño.
7. **Protección de datos.** Sugerencia adicional, no exigida: relacionar el escenario con la Ley Orgánica de Protección de Datos Personales de Ecuador. Si la organización es real, pedir autorización escrita y anonimizar sus datos.

---

## 7. Decisiones pendientes

1. **¿Con qué organización se trabajará, real o ficticia?** (bloquea el inicio)
2. ¿El trabajo es individual o en grupo? ¿Quiénes participan?
3. ¿En qué semana del curso está el proyecto y cuál es la fecha de entrega?
4. ¿Se dispone de la plantilla de informe de la UEA?

**Criterios para elegir la organización:** que tenga varias áreas, una aplicación web natural, datos personales o financieros, usuarios internos y externos (incluidos invitados en WiFi) y, si es real, acceso autorizado a la información. Una clínica, una cooperativa o una institución educativa cumplen bien estos criterios.

---

## 8. Estructura del repositorio

```text
.
├── README.md                          Análisis, estado y hoja de ruta
├── guia/
│   └── Guia_Practicas_01_Seguridad_Informatica.pdf
└── entregas/
    ├── entrega-1-fundamentos-riesgos/
    │   ├── README.md                  Secciones de la guía que cubre
    │   ├── documento/                 Informe de avance (formato UEA)
    │   ├── presentacion/              Diapositivas
    │   ├── guion-video/               Guion cronometrado
    │   └── evidencias/                Diagramas, matrices, scripts y capturas
    ├── entrega-2-seguridad-web/          (misma estructura)
    ├── entrega-3-seguridad-bd/           (misma estructura)
    └── entrega-4-redes-propuesta-final/  (misma estructura)
```
