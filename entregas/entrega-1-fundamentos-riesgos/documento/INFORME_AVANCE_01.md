# Informe de avance 01. Guía de Prácticas #01

**Diseño, análisis y evaluación de un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado**

## 1. Datos informativos

| Campo | Información |
|---|---|
| Universidad | Universidad Estatal Amazónica |
| Carrera | Ingeniería en Telecomunicaciones e Informática |
| Asignatura | Seguridad Informática (UEA-L-UFPTI-015) |
| Práctica | N.° 1, prácticas experimentales de escritorio |
| Duración | 32 horas en total; este avance corresponde a 10 horas planificadas |
| Alcance del avance | Actividades 1, 2 y 3 (semanas 1 a 5) |
| Estudiante(s) | Andulfo Bladimir Marmolejo Díaz (Paralelo B) |
| Docente | Ing. Edwin Gustavo Fernández Sánchez, Mgs. |
| Fecha del informe | 29 de diciembre de 2026 |
| Organización de estudio | BRITEL (escenario de seguridad hipotético) |

## 2. Introducción

La seguridad informática protege la confidencialidad, la integridad y la disponibilidad de la información y de los servicios que la procesan. Su gestión no se limita a instalar herramientas: ISO/IEC 27001:2022 plantea un sistema de gestión basado en la evaluación y el tratamiento de riesgos (International Organization for Standardization [ISO] & International Electrotechnical Commission [IEC], 2022a), ISO/IEC 27002:2022 ofrece un conjunto de controles de referencia (ISO & IEC, 2022b) e ISO/IEC 27005:2022 orienta la gestión de esos riesgos (ISO & IEC, 2022c). De forma complementaria, el Marco de Ciberseguridad 2.0 organiza los resultados esperados en seis funciones: gobernar, identificar, proteger, detectar, responder y recuperar (National Institute of Standards and Technology [NIST], 2024).

Los antecedentes recientes justifican este enfoque. El informe de Verizon (2026) señala que el 31 % de las brechas analizadas comienzan con vulnerabilidades de software y que el 48 % involucran ransomware. La Agencia de la Unión Europea para la Ciberseguridad analizó 4 875 incidentes ocurridos entre julio de 2024 y junio de 2025 (European Union Agency for Cybersecurity [ENISA], 2025). En las aplicaciones web, la edición 2025 de OWASP Top 10 sitúa en los primeros lugares el control de acceso roto y la configuración de seguridad incorrecta (OWASP Top 10 Team, 2025). Estas cifras y categorías describen contextos internacionales y no miden la situación de ninguna empresa ecuatoriana.

Para responder a estas amenazas se requieren también prácticas de identidad y de respuesta a incidentes. Las guías vigentes del NIST tratan la autenticación de usuarios (Temoshok et al., 2025) y la integración de la respuesta a incidentes en la gestión del riesgo de ciberseguridad (Nelson et al., 2025). Para organizaciones con recursos limitados, los CIS Controls ofrecen salvaguardas priorizadas (Center for Internet Security [CIS], s.f.).

Un proveedor de internet y televisión por cable depende de la continuidad de su red y custodia datos personales y de pago de sus abonados. Por ello se estudia BRITEL a partir de su información pública, completada con un escenario hipotético. El caso permite aplicar los estándares sin intervenir sistemas reales.

## 3. Objetivos

### Objetivo general

Caracterizar el entorno de BRITEL, relacionarlo con modelos y estándares de seguridad informática y evaluar sus riesgos para proponer un tratamiento priorizado.

### Objetivos específicos

1. Describir la organización, inventariar sus activos de información y clasificarlos por confidencialidad, integridad y disponibilidad.
2. Aplicar los conceptos de seguridad y relacionar el escenario con ISO/IEC 27001, ISO/IEC 27002, NIST CSF 2.0 y CIS Controls.
3. Identificar amenazas, vulnerabilidades y perfiles de atacante, y elaborar una matriz de riesgos con su hoja de ruta.

## 4. Desarrollo

### 4.1. Escenario

| Característica | Descripción |
|---|---|
| Tipo de actividad | Trabajo de escritorio, documental y académico |
| Organización | BRITEL, proveedor de internet por fibra óptica y televisión por cable |
| Ubicación | Pastaza, Napo y Orellana, con sucursales en Puyo y Tena |
| Referencia pública | Sitio web de BRITEL (BRITEL, s.f.-a, s.f.-b, s.f.-c, s.f.-d, s.f.-e) |
| Instalaciones y trabajo de campo | No se realizaron visitas, entrevistas ni observaciones en instalaciones reales |

### 4.2. Procedimiento

1. **Revisión de la guía.** Se identificaron las actividades, los productos y la estructura del informe.
2. **Consulta de información pública.** El 29 de diciembre de 2026 se leyeron páginas públicas del sitio de BRITEL.
3. **Construcción del caso.** Se tomaron los datos publicados de BRITEL y se completaron con datos generados los aspectos no publicados.
4. **Inventario y clasificación.** Se registraron los activos y se valoraron en una escala de 1 a 3 por dimensión.
5. **Diagrama del entorno.** Se representó la situación inicial con sus controles existentes y ausentes, en Mermaid, formato draw.io, PNG y JPG.
6. **Análisis de estándares y medidas.** Se relacionó el caso con los estándares y se estimó un presupuesto.
7. **Gestión de riesgos.** Se valoraron probabilidad e impacto de 1 a 5, se calculó el nivel y se priorizó el tratamiento.

### 4.3. Verificación de los identificadores de control

| Estándar | Fuente de comprobación | Alcance |
|---|---|---|
| NIST CSF 2.0 | NIST (2024) | Subcategorías comprobadas en la publicación oficial. |
| ISO/IEC 27002:2022 | ISMS.online (s.f.) y HighTable (s.f.-a) | Números coincidentes en dos fuentes secundarias; no se consultó el texto de la norma. |
| ISO/IEC 27001:2022 | HighTable (s.f.-b) | Una fuente secundaria; no se consultó el texto de la norma. |
| CIS Controls IG1 | CSF Tools (s.f.) | Versión 8.1. Dos salvaguardas se comprobaron en su ficha y las demás en el listado filtrado; no se comprobó la versión 8.0. |

### 4.4. Etiquetado de datos

| Etiqueta | Significado | Ejemplo |
|---|---|---|
| 🟢 Público verificado | Consta en una fuente pública citada; no implica auditoría independiente | BRITEL ofrece televisión por cable. |
| 🟣 Generado | Dato ficticio creado para el caso | 8 personas en TI. |
| 🟢🟣 Mixto | Dato público ampliado con un supuesto | Red de acceso de fibra óptica de BRITEL. |
| ⚪ Juicio del analista | Interpretación, valoración o recomendación | Criticidad de un activo. |

El detalle está en el [registro de procedencia de datos](../evidencias/05_registro_procedencia_datos.md).

### 4.5. Consideraciones éticas y límites

No se realizaron escaneos, pruebas de vulnerabilidad, pruebas de penetración ni conexiones con sistemas internos de ninguna organización; la única interacción fue la lectura de páginas públicas. No se emplearon credenciales ni datos personales de usuarios o clientes. Los inventarios, diagramas, amenazas y riesgos son hipotéticos y no constituyen hallazgos sobre BRITEL.

## 5. Resultados

**Aviso:** BRITEL es una empresa real. Solo los datos marcados como públicos proceden de su sitio web. El inventario, la red, los controles, las vulnerabilidades, los riesgos, las cifras de personal y usuarios y el presupuesto son supuestos académicos; no son hallazgos sobre BRITEL ni han sido confirmados por la empresa.

### 5.1. Sección 1. Entorno organizacional y activos de información

#### 1.2. Contexto general

| Aspecto | Descripción | Origen del dato |
|---|---|---|
| Nombre | BRITEL (Britel S.A.) | 🟢 |
| Actividad principal | Internet por fibra óptica y televisión por cable; además ofrece planes corporativos y publicidad | 🟢 |
| Trayectoria | Se establece en 2016 en Pastaza y luego amplía su cobertura a Napo y Orellana | 🟢 |
| Misión y visión (resumen) | Proveer de forma integral internet y televisión por cable, y ser referente en innovación, calidad y servicio | 🟢 |
| Tipo de clientes | Hogares y empresas | 🟢 |
| Número de usuarios | 60 colaboradores, de los cuales 45 usan los sistemas, y aproximadamente 6.000 abonados | 🟣 |
| Ubicación | Pastaza, Napo y Orellana, con sucursales en Puyo y Tena | 🟢 |

##### Áreas o departamentos

| Área | Colaboradores | Función principal | Origen del dato |
|---|---|---|---|
| Gerencia | 3 | Dirección y toma de decisiones | 🟣 |
| Comercial y atención al cliente | 14 | Ventas, contratos, reclamos y soporte de primer nivel | 🟢🟣 |
| Operaciones técnicas | 22 | Instalación y mantenimiento en campo | 🟣 |
| Tecnologías de la información | 8 | Redes, sistemas, soporte y seguridad | 🟣 |
| Administración y finanzas | 9 | Facturación, cobranza, compras y talento humano | 🟣 |
| Marketing y publicidad | 4 | Promoción propia y servicios de publicidad | 🟢🟣 |
| **Total** | **60** | | 🟣 |

##### Servicios tecnológicos utilizados

| Servicio | Uso | Origen del dato |
|---|---|---|
| Internet por fibra óptica | Servicio prestado a hogares y empresas | 🟢 |
| Televisión por cable | Servicio prestado a abonados | 🟢 |
| Atención por mensajería instantánea | Contratación, consultas y soporte, disponible las 24 horas | 🟢 |
| Sitio web institucional | Información comercial y de contacto | 🟢 |
| Correo y ofimática en la nube | Comunicación y trabajo interno | 🟣 |
| Respaldo en la nube | Copia externa de la información | 🟣 |

##### Sistemas de información principales

| Sistema | Función | Origen del dato |
|---|---|---|
| Gestión de clientes y contratos | Registro de abonados, planes y solicitudes | 🟣 |
| Facturación y cobranza | Emisión de comprobantes y control de pagos | 🟣 |
| Portal de clientes | Consulta de facturas y reporte de incidencias | 🟣 |
| Monitoreo de red | Estado de los enlaces y registro de eventos | 🟣 |
| Directorio y autenticación | Cuentas y permisos del personal | 🟣 |

##### Conectividad

| Tipo | Descripción | Origen del dato |
|---|---|---|
| Interna | LAN cableada segmentada por áreas, Wi-Fi corporativa y Wi-Fi de invitados | 🟣 |
| Entre sedes | Enlace cifrado entre la sede principal y la sucursal | 🟣 |
| Externa | Salida a internet protegida por un firewall perimetral | 🟣 |
| Hacia abonados | Red de acceso de fibra óptica y equipos instalados en el cliente | 🟢🟣 |

##### Necesidades de protección de la información

| Necesidad | Dimensión | Origen del dato |
|---|---|---|
| Resguardar los datos personales y de pago de los abonados | Confidencialidad | ⚪ |
| Evitar alteraciones en contratos, facturas y configuraciones de red | Integridad | ⚪ |
| Mantener la continuidad de internet, televisión y atención al cliente | Disponibilidad | ⚪ |
| Controlar el acceso según el cargo y registrar las acciones administrativas | Autorización y trazabilidad | ⚪ |
| Recuperar la información y los servicios después de un incidente | Continuidad | ⚪ |

#### 1.3. Inventario de activos de información

El inventario es un modelo académico hipotético. No describe la infraestructura real de BRITEL.

| ID | Categoría | Activo | Descripción | Área responsable | Origen del dato |
|---|---|---|---|---|---|
| ACT-01 | Equipos informáticos | Estaciones de trabajo | Computadores de escritorio y portátiles del personal | TI | 🟣 |
| ACT-02 | Equipos informáticos | Equipos en el cliente | Terminales ópticos y enrutadores instalados a los abonados | Operaciones técnicas | 🟢🟣 |
| ACT-03 | Equipos informáticos | Impresoras de oficina | Impresión de documentos internos | TI | 🟣 |
| ACT-04 | Servidores | Servidor de aplicaciones | Ejecuta la gestión de clientes y la facturación | TI | 🟣 |
| ACT-05 | Servidores | Servidor de monitoreo y registros | Supervisa la red y centraliza eventos | TI | 🟣 |
| ACT-06 | Bases de datos | Base de datos de clientes y contratos | Información de abonados y servicios contratados | Comercial | 🟣 |
| ACT-07 | Bases de datos | Base de datos de facturación y pagos | Comprobantes, saldos y pagos | Administración y finanzas | 🟣 |
| ACT-08 | Aplicaciones web | Sitio web institucional | Publicación de servicios y contactos | Marketing | 🟢🟣 |
| ACT-09 | Aplicaciones web | Portal de clientes | Consulta de facturas y reporte de incidencias | Comercial | 🟣 |
| ACT-10 | Sistemas de autenticación | Directorio y autenticación | Gestiona identidades, roles y accesos | TI | 🟣 |
| ACT-11 | Información sensible | Configuraciones y secretos administrativos | Parámetros de red y claves de administración en un gestor protegido | TI | 🟣 |
| ACT-12 | Redes LAN e inalámbricas | Red de acceso de fibra óptica | Lleva los servicios hasta los abonados | Operaciones técnicas | 🟢🟣 |
| ACT-13 | Redes LAN e inalámbricas | Enrutador de borde y firewall | Conecta y filtra el tráfico con internet | TI | 🟣 |
| ACT-14 | Redes LAN e inalámbricas | LAN corporativa | Conmutadores y segmentos de las oficinas | TI | 🟣 |
| ACT-15 | Redes LAN e inalámbricas | Wi-Fi corporativa y de invitados | Acceso inalámbrico con redes separadas | TI | 🟣 |
| ACT-16 | Dispositivos móviles | Teléfonos y tabletas de técnicos | Órdenes de trabajo y registro en campo | Operaciones técnicas | 🟣 |
| ACT-17 | Servicios en la nube | Correo y ofimática | Mensajes y documentos institucionales | TI | 🟣 |
| ACT-18 | Servicios en la nube | Repositorio de respaldos | Copias de bases de datos y configuraciones | TI | 🟣 |
| ACT-19 | Servicios en la nube | Canal de mensajería de atención | Contratación, consultas y soporte | Comercial | 🟢🟣 |

#### 1.4. Clasificación por confidencialidad, integridad y disponibilidad

##### Criterios de valoración

| Valor | Confidencialidad (C) | Integridad (I) | Disponibilidad (D) |
|---|---|---|---|
| 1 | Su divulgación causa un daño menor | Un error se corrige con facilidad | Tolera una interrupción de más de un día |
| 2 | Su divulgación afecta a la operación o a la imagen | Un error afecta procesos o decisiones | Tolera una interrupción de algunas horas |
| 3 | Su divulgación causa un daño grave o incumplimiento legal | Un error causa un daño grave al servicio o a las finanzas | Requiere recuperación casi inmediata |

**Total = C + I + D.** Criticidad: **Crítico** (8 a 9), **Alto** (7), **Medio** (5 a 6) y **Bajo** (3 a 4).

Las valoraciones son ⚪ juicio del analista.

| ID | Activo | C | I | D | Total | Criticidad | Justificación |
|---|---|---|---|---|---|---|---|
| ACT-01 | Estaciones de trabajo | 2 | 2 | 2 | 6 | Medio | Contienen información de trabajo, pero pueden reemplazarse sin detener la operación. |
| ACT-02 | Equipos en el cliente | 1 | 2 | 2 | 5 | Medio | Una falla afecta a un abonado concreto y no a toda la red. |
| ACT-03 | Impresoras de oficina | 1 | 1 | 1 | 3 | Bajo | Existen alternativas de impresión y su falla no afecta al servicio. |
| ACT-04 | Servidor de aplicaciones | 2 | 3 | 3 | 8 | Crítico | Su caída o alteración detiene la gestión de clientes y la facturación. |
| ACT-05 | Servidor de monitoreo y registros | 2 | 3 | 2 | 7 | Alto | Los registros deben ser íntegros para detectar e investigar incidentes. |
| ACT-06 | Base de datos de clientes y contratos | 3 | 3 | 2 | 8 | Crítico | Concentra datos personales cuya exposición o alteración tendría consecuencias legales. |
| ACT-07 | Base de datos de facturación y pagos | 3 | 3 | 2 | 8 | Crítico | Un acceso o cambio indebido produce pérdidas económicas y reclamos. |
| ACT-08 | Sitio web institucional | 1 | 2 | 2 | 5 | Medio | Publica información abierta, aunque su alteración dañaría la imagen. |
| ACT-09 | Portal de clientes | 3 | 3 | 2 | 8 | Crítico | Está expuesto a internet y permite acceder a datos de abonados. |
| ACT-10 | Directorio y autenticación | 3 | 3 | 3 | 9 | Crítico | Su compromiso permitiría acceder a los demás sistemas. |
| ACT-11 | Configuraciones y secretos administrativos | 3 | 3 | 2 | 8 | Crítico | Su exposición facilitaría tomar control de la infraestructura. |
| ACT-12 | Red de acceso de fibra óptica | 2 | 3 | 3 | 8 | Crítico | De ella depende la prestación del servicio principal. |
| ACT-13 | Enrutador de borde y firewall | 2 | 3 | 3 | 8 | Crítico | Es el punto de control y de salida hacia internet. |
| ACT-14 | LAN corporativa | 2 | 2 | 2 | 6 | Medio | Su falla afecta al trabajo de oficina, no directamente a los abonados. |
| ACT-15 | Wi-Fi corporativa y de invitados | 2 | 2 | 1 | 5 | Medio | La red cableada permite continuar las tareas principales. |
| ACT-16 | Teléfonos y tabletas de técnicos | 2 | 2 | 2 | 6 | Medio | Pueden extraviarse con datos de órdenes de trabajo, pero son reemplazables. |
| ACT-17 | Correo y ofimática | 3 | 2 | 2 | 7 | Alto | Almacena comunicaciones internas y puede usarse para suplantar al personal. |
| ACT-18 | Repositorio de respaldos | 3 | 3 | 2 | 8 | Crítico | Reúne copias sensibles y es indispensable para la recuperación. |
| ACT-19 | Canal de mensajería de atención | 2 | 2 | 2 | 6 | Medio | Su interrupción retrasa la atención, que puede continuar por otros medios. |

##### Resumen de criticidad

| Criticidad | Cantidad | Activos |
|---|---|---|
| Crítico | 9 | ACT-04, 06, 07, 09, 10, 11, 12, 13, 18 |
| Alto | 2 | ACT-05, 17 |
| Medio | 7 | ACT-01, 02, 08, 14, 15, 16, 19 |
| Bajo | 1 | ACT-03 |
| **Total** | **19** | |

#### 1.5. Diagrama general del entorno tecnológico

![Figura 1. Diagrama general inicial de BRITEL](../evidencias/03_diagrama_general_entorno_inicial.png)

*Figura 1.* Diagrama general inicial. Modelo académico, no representa la red real. Elaboración propia con datos generados y mixtos.

El entorno cuenta con protecciones básicas, como firewall, segmentación por VLAN, red de invitados separada, HTTPS, registros centralizados y respaldo en la nube. Carece, entre otros, de segundo factor de autenticación, DMZ, EDR, pruebas de restauración y plan de respuesta ante incidentes.

### 5.2. Sección 2. Fundamentos, modelos y estándares

#### 2.1. Conceptos de seguridad aplicados a BRITEL

Los ejemplos son 🟣 generados.

| Concepto | Significado | Ejemplo hipotético en BRITEL |
|---|---|---|
| Confidencialidad | La información solo es accesible para quien está autorizado. | Un colaborador de marketing no puede consultar los datos de pago de un abonado (ACT-07). |
| Integridad | La información no se altera de forma indebida. | El valor de una factura solo cambia mediante una operación autorizada y registrada (ACT-07). |
| Disponibilidad | El servicio y la información están accesibles cuando se necesitan. | La red de fibra mantiene el internet de los abonados y dispone de respaldo de energía (ACT-12). |
| Autenticación | Se comprueba la identidad antes de permitir el acceso. | El administrador ingresa al directorio con contraseña y un segundo factor (ACT-10). |
| Autorización | Se define qué puede hacer cada identidad. | El personal de atención consulta contratos, pero no modifica configuraciones de red (ACT-06, ACT-11). |
| Trazabilidad | Las acciones pueden reconstruirse a partir de registros. | El sistema registra quién cambió el plan de un abonado, cuándo y desde qué equipo (ACT-05). |
| No repudio | El autor de una acción no puede negarla de forma creíble. | La aceptación de un contrato se guarda con firma electrónica y sello de tiempo (ACT-06). |
| Continuidad de servicios | La operación se mantiene o se recupera tras una interrupción. | Si falla el servidor de aplicaciones, se restaura desde una copia probada dentro del plazo definido (ACT-04, ACT-18). |

Los segundos factores, la firma electrónica y las pruebas de restauración de estos ejemplos son situaciones objetivo. No forman parte de los controles existentes.

#### 2.2. Relación con modelos y estándares

Los títulos se presentan traducidos y resumidos. La forma en que se comprobaron se explica en el apartado 4.3.

##### ISO/IEC 27001:2022 (cláusulas)

Define los requisitos del sistema de gestión de seguridad de la información (SGSI).

| Cláusula | Tema | Aplicación propuesta |
|---|---|---|
| 4.3 | Alcance del SGSI | Gestión de clientes, facturación, portal y red de acceso. |
| 5.1 | Liderazgo y compromiso | La gerencia aprueba el presupuesto y las prioridades. |
| 5.3 | Roles, responsabilidades y autoridades | TI asigna un responsable de seguridad entre sus 8 personas. |
| 6.1.2 | Evaluación de riesgos | Matriz de riesgos de la Sección 3. |
| 6.1.3 | Tratamiento de riesgos | Selección de controles de esta sección. |
| 6.2 | Objetivos de seguridad | Por ejemplo, segundo factor en todas las cuentas administrativas. |
| 7.3 | Concienciación | Charlas sobre phishing e ingeniería social. |
| 7.5 | Información documentada | Políticas, inventario y registros. |
| 8.2 y 8.3 | Ejecución de la evaluación y del tratamiento | Revisión periódica de los riesgos y avance de las medidas. |
| 9.2 y 9.3 | Auditoría interna y revisión por la dirección | Verificación anual del cumplimiento. |
| 10.1 y 10.2 | Mejora continua y no conformidades | Acciones correctivas después de incidentes o auditorías. |

##### ISO/IEC 27002:2022 (controles)

| Control | Tema | Aplicación en BRITEL |
|---|---|---|
| 5.1 | Políticas de seguridad de la información | Cubre CA-10. |
| 5.15 y 5.18 | Control y derechos de acceso | Altas, cambios y bajas según el cargo. |
| 5.17 | Información de autenticación | Gestión de contraseñas y secretos. |
| 5.24 y 5.26 | Preparación y respuesta ante incidentes | Cubre CA-11. |
| 5.30 | Preparación de las TIC para la continuidad | Recuperación de servicios críticos. |
| 5.34 | Privacidad y protección de datos personales | Datos de abonados. |
| 6.3 | Concienciación y formación | Todo el personal. |
| 7.2 y 7.4 | Entrada física y monitoreo físico | Cuarto de equipos; cubre CA-07. |
| 8.1 | Dispositivos de usuario final | Estaciones y móviles; atiende CA-09. |
| 8.2 y 8.3 | Accesos privilegiados y restricción de acceso | Administradores y datos sensibles. |
| 8.5 | Autenticación segura | Cubre CA-03. |
| 8.7 | Protección contra software malicioso | Amplía CE-09 y atiende CA-06. |
| 8.8 y 8.9 | Vulnerabilidades técnicas y configuración | Parches y endurecimiento. |
| 8.13 y 8.14 | Respaldo y redundancia | Cubre CA-08. |
| 8.15 y 8.16 | Registros y monitoreo de actividades | Amplía CE-10 y atiende CA-04. |
| 8.20, 8.21 y 8.22 | Seguridad de redes, de sus servicios y segregación | Cubre CA-01 y CA-05. |
| 8.24 | Uso de criptografía | Datos en tránsito y en reposo. |
| 8.26 y 8.28 | Requisitos de seguridad en aplicaciones y codificación segura | Portal de clientes; atiende CA-02. |

##### NIST CSF 2.0

| Función | Subcategoría | Resultado esperado (resumen) | Aplicación |
|---|---|---|---|
| Gobernar (GV) | GV.PO-01 | Política de riesgos de ciberseguridad establecida y aplicada | Políticas de BRITEL |
| Gobernar (GV) | GV.RR-02 | Roles y responsabilidades establecidos | Responsable de seguridad |
| Identificar (ID) | ID.AM-01, ID.AM-02 | Inventarios de hardware y de software, servicios y sistemas | Inventario ACT-01 a ACT-19 |
| Identificar (ID) | ID.RA-01 | Vulnerabilidades identificadas y registradas | Tabla 2.4 |
| Identificar (ID) | ID.IM-04 | Planes de respuesta a incidentes establecidos y mejorados | Plan de incidentes |
| Proteger (PR) | PR.AA-01, PR.AA-03, PR.AA-05 | Identidades gestionadas, autenticadas y con mínimo privilegio | Directorio y portal |
| Proteger (PR) | PR.AA-06 | Acceso físico gestionado | Cuarto de equipos |
| Proteger (PR) | PR.AT-01 | Personal capacitado | Concienciación |
| Proteger (PR) | PR.DS-01, PR.DS-02, PR.DS-11 | Protección de datos en reposo y en tránsito, y respaldos probados | Bases de datos y copias |
| Proteger (PR) | PR.PS-01, PR.PS-02, PR.PS-04, PR.PS-06 | Configuración, mantenimiento, registros y desarrollo seguro | Servidores y portal |
| Proteger (PR) | PR.IR-01, PR.IR-03 | Redes protegidas y resilientes | DMZ, segmentación y energía |
| Detectar (DE) | DE.CM-01, DE.CM-09, DE.AE-03 | Monitoreo de redes y equipos, y correlación de información | Alertas centralizadas |
| Responder (RS) | RS.MA-01 | Ejecución del plan de respuesta | Gestión de incidentes |
| Recuperar (RC) | RC.RP-01, RC.RP-03 | Recuperación y verificación de respaldos antes de restaurar | Prueba de restauración |

##### CIS Controls v8.1, grupo de implementación 1 (IG1)

IG1 reúne la higiene básica de ciberseguridad y es el punto de partida adecuado para una organización de este tamaño (⚪).

| Salvaguarda | Tema | Aplicación |
|---|---|---|
| 3.3 | Listas de control de acceso a datos | Bases de datos y portal |
| 4.1, 4.2 | Configuración segura de activos y de la infraestructura de red | Endurecimiento |
| 4.4 | Firewall en servidores | Servidores |
| 4.6, 4.7 | Administración segura y cuentas por defecto | Equipos de red y sistemas |
| 5.2, 5.3, 5.4 | Contraseñas únicas, cuentas inactivas y cuentas de administrador | Directorio |
| 6.1, 6.2 | Concesión y revocación de accesos | Altas y bajas de personal |
| 6.3, 6.4, 6.5 | Segundo factor en aplicaciones expuestas, acceso remoto y administración | CA-03 |
| 7.1, 7.3 | Gestión de vulnerabilidades y parches del sistema operativo | Servidores y estaciones |
| 8.1, 8.2, 8.3 | Gestión, recolección y almacenamiento de registros | Servidor de monitoreo |
| 10.1 | Software contra código malicioso | Estaciones y servidores |
| 11.1 a 11.4 | Recuperación de datos, respaldos automáticos, protegidos y aislados | Copias de respaldo |
| 12.1 | Infraestructura de red actualizada | Red y fibra |
| 14.1 | Programa de concienciación | Personal |
| 17.1, 17.2, 17.3 | Responsables, contactos y proceso de reporte de incidentes | CA-11 |

La prueba de recuperación (11.5) pertenece a IG2 y no a IG1. El esquema propuesto la adopta igualmente porque un respaldo sin probar no garantiza la continuidad (⚪).

#### 2.3. Medidas de seguridad física y lógica

##### Presupuesto

Se supone un presupuesto incremental de **USD 12.000** para el primer año (🟣). Los costos son estimaciones académicas (⚪), no cotizaciones, y no incluyen el tiempo del personal de TI.

| ID | Medida | Tipo | Costo estimado (USD) | Esfuerzo | Brecha que atiende |
|---|---|---|---|---|---|
| M01 | Segundo factor para portal, administradores, correo y acceso remoto | Lógica | 600 | Bajo | CA-03 |
| M02 | EDR en equipos y bloqueo y cifrado de portátiles y móviles | Lógica | 2.600 | Medio | CA-06, CA-09 (parcial) |
| M03 | Respaldo cifrado y aislado con prueba trimestral de restauración | Lógica | 1.400 | Medio | CA-08 |
| M04 | DMZ para el portal y reglas de firewall de mínimo acceso | Lógica | 800 | Medio | CA-01 |
| M05 | Endurecimiento de red y servidores, seguridad de puertos y cuentas por defecto | Lógica | 300 | Medio | CA-05 |
| M06 | Gestión de parches, revisión de accesos y validación de entradas del portal | Lógica | 300 | Medio | CA-02 (parcial) |
| M07 | Alertas sobre los registros centralizados con herramienta de código abierto | Lógica | 1.200 | Alto | CA-04 |
| M08 | Políticas, plan de respuesta a incidentes y concienciación | Administrativa | 1.300 | Medio | CA-10, CA-11 |
| M09 | Control de acceso físico: bitácora, cerradura y cámara en el cuarto de equipos | Física | 900 | Bajo | CA-07 |
| M10 | Protección eléctrica (UPS) e inspección de nodos y cajas de distribución | Física | 1.400 | Medio | Continuidad de la red de acceso |
| | **Total** | | **10.800** | | |

La reserva es de USD 1.200 para imprevistos.

**Orden de ejecución:** se define en la hoja de ruta de la Sección 3.

#### 2.4. Tabla relacional de activos, amenazas y controles

Las amenazas, vulnerabilidades e impactos son supuestos del caso. No son hallazgos sobre BRITEL. La probabilidad y el nivel de riesgo se evalúan en la Sección 3.

| Riesgo | Activo | Amenaza | Vulnerabilidad | Impacto | Control (ISO 27002 / CIS) | NIST CSF 2.0 | Origen |
|---|---|---|---|---|---|---|---|
| R01 | ACT-10 Directorio y autenticación | Robo de credenciales por phishing | Sin segundo factor (CA-03) | C, I, D: acceso a los demás sistemas | 8.5, 8.2 / 6.5, 5.4 | PR.AA-03, PR.AA-05 | 🟣 |
| R02 | ACT-09 Portal de clientes | Inyección o abuso de cuentas | Sin WAF ni DMZ (CA-02, CA-01) | C, I: exposición o cambio de datos | 8.26, 8.28, 8.22 / 6.3, 4.4 | PR.PS-06, PR.IR-01 | 🟣 |
| R03 | ACT-06 BD de clientes y contratos | Acceso no autorizado a datos personales | Privilegios sin revisión periódica | C, I: daño legal y reputacional | 8.3, 5.18, 5.34 / 3.3, 6.2 | PR.AA-05, PR.DS-01 | 🟣 |
| R04 | ACT-07 BD de facturación y pagos | Alteración fraudulenta por usuario interno | Sin correlación de eventos ni alertas (CA-04) | I, C: pérdidas y reclamos | 8.15, 8.16 / 8.2, 5.4 | PR.PS-04, DE.AE-03 | 🟣 |
| R05 | ACT-04 Servidor de aplicaciones | Ransomware | Sin EDR (CA-06) y parches sin proceso definido | D, I: se detienen clientes y facturación | 8.7, 8.8, 8.13 / 10.1, 7.3, 11.4 | DE.CM-09, PR.PS-02 | 🟣 |
| R06 | ACT-18 Repositorio de respaldos | Borrado o cifrado de las copias | Restauración sin probar (CA-08) | D, I: no hay recuperación | 8.13, 5.30 / 11.3, 11.4 | PR.DS-11, RC.RP-03 | 🟣 |
| R07 | ACT-11 Configuraciones y secretos | Uso indebido de credenciales administrativas | Sin segundo factor en el gestor de secretos (CA-03) | C, I: control de la infraestructura | 5.17, 8.2 / 6.5, 4.7 | PR.AA-01, PR.AA-03 | 🟣 |
| R08 | ACT-13 Enrutador de borde y firewall | Explotación de configuración insegura o sin actualizar | Sin DMZ ni revisión formal de reglas | D, C: caída o intrusión | 8.9, 8.20 / 4.2, 12.1 | PR.PS-01, PR.IR-01 | 🟣 |
| R09 | ACT-12 Red de acceso de fibra óptica | Corte de energía, daño o manipulación de cajas | Sin inspección periódica ni respaldo eléctrico suficiente | D: abonados sin servicio | 5.30, 8.14, 7.4 / 12.1 | PR.IR-03 | 🟢🟣 |
| R10 | ACT-05 Servidor de monitoreo | Borrado de rastros tras una intrusión | Administradores con acceso total a los registros | I: se pierde la trazabilidad | 8.15, 8.2 / 8.1, 8.3 | PR.PS-04 | 🟣 |
| R11 | ACT-17 Correo y ofimática | Suplantación y fraude por correo | Sin segundo factor ni concienciación formal | C, I: engaño a personal o abonados | 8.5, 6.3 / 6.3, 14.1 | PR.AT-01, PR.AA-03 | 🟣 |
| R12 | ACT-16 Teléfonos y tabletas | Pérdida o robo en campo | Sin gestión de dispositivos (CA-09) | C: exposición de órdenes de trabajo | 8.1, 8.24 / 4.1, 5.2 | PR.DS-01 | 🟣 |
| R13 | ACT-15 Wi-Fi corporativa y de invitados | Interceptación o punto de acceso falso | Clave WPA2 compartida por el personal | C: captura de tráfico | 8.20, 8.22, 8.24 / 4.2 | PR.DS-02, PR.IR-01 | 🟣 |
| R14 | ACT-06 BD de clientes y contratos | Borrado o envío erróneo de datos | Sin confirmación en cambios ni envíos masivos | I, C: pérdida o exposición de datos | 6.3, 8.13 / 11.2, 14.1 | PR.AT-01, PR.DS-11 | 🟣 |
| R15 | ACT-02 Equipos en el cliente | Toma de control por un bot | Claves de fábrica y administración remota expuesta | I, D: equipos comprometidos | 8.9, 8.20 / 4.6, 4.7 | PR.PS-01, PR.AA-01 | 🟢🟣 |
| R16 | ACT-01 Estaciones de trabajo | Malware por descargas o memorias USB | Antivirus básico y usuarios que instalan programas | I, D: equipos afectados | 8.7, 8.1 / 10.1 | DE.CM-09 | 🟣 |
| R17 | ACT-19 Canal de mensajería de atención | Suplantación de un abonado | Sin procedimiento para verificar la identidad | C, I: cambios no autorizados | 6.3, 5.34 / 14.1 | PR.AT-01 | 🟢🟣 |
| R18 | ACT-08 Sitio web institucional | Alteración de la página | Actualizaciones sin responsable definido | I: daño a la imagen | 8.8, 8.13 / 7.3, 11.2 | PR.PS-02 | 🟢🟣 |

#### Justificación de controles prioritarios

Esta justificación cubre los riesgos R01 a R09, asociados a los nueve activos de criticidad Crítica. El nivel de cada riesgo se calcula en la matriz de la Sección 3, donde R01, R02, R05 y R09 resultan críticos, R03, R06, R07 y R08 altos y R04 moderado. Los costos corresponden a la medida completa y varias se comparten entre riesgos, por lo que no deben sumarse.

| Riesgo | Control elegido | Alternativa descartada y motivo | Costo (USD) | Esfuerzo | Brecha que cierra | Riesgo que permanece |
|---|---|---|---|---|---|---|
| R01 | Segundo factor (M01) | Exigir cambios frecuentes de contraseña: no impide usar una contraseña ya robada. | 600 | Bajo | CA-03 | Phishing que capture también el segundo factor. |
| R02 | Validación de entradas, DMZ y segundo factor (M06, M04, M01) | Contratar primero un WAF: cuesta más, no corrige el código y el filtrado de aplicación (13.10) es IG3. | 1.700 | Medio | CA-01, CA-03 y CA-02 en parte | Fallas del código aún no detectadas. |
| R03 | Mínimo privilegio y revisión de accesos (M06) | Herramienta de prevención de fuga de datos: costo y operación excesivos para 8 personas de TI. | 300 | Medio | Privilegios acumulados | Abuso por un usuario con acceso legítimo. |
| R04 | Alertas sobre registros y separación de funciones (M07) | SIEM comercial: la licencia consumiría gran parte del presupuesto. | 1.200 | Alto | CA-04 | Detección posterior al hecho, no prevención. |
| R05 | EDR, parches y respaldo aislado (M02, M06, M03) | Mantener solo antivirus: detecta poco el comportamiento de un ransomware. | 4.300 | Medio | CA-06 y CA-08 | Variantes que eludan la detección. |
| R06 | Copia aislada y restauración probada (M03) | Aumentar el número de copias en el mismo entorno: podrían cifrarse todas. | 1.400 | Medio | CA-08 | Pérdida de los cambios posteriores a la última copia. |
| R07 | Segundo factor y cuentas de administrador separadas (M01, M05) | Plataforma de gestión de accesos privilegiados: desproporcionada para este tamaño. | 900 | Medio | CA-03 | Administrador malintencionado. |
| R08 | Endurecimiento, actualización y revisión de reglas (M05, M04) | Reemplazar el firewall: ya existe (CE-01) y el problema es su configuración. | 1.100 | Medio | CA-01 y CA-05 | Vulnerabilidades sin parche disponible. |
| R09 | UPS e inspección de nodos (M10) | Anillo de fibra redundante: inversión de infraestructura muy superior al presupuesto. | 1.400 | Medio | Continuidad ante cortes de energía | Corte físico de un tramo sin ruta alterna. |

### 5.3. Sección 3. Gestión del riesgo, amenazas y vulnerabilidades

#### 3.1. Amenazas internas y externas

| Amenaza | Origen de la amenaza | Cómo afectaría a BRITEL | Riesgos | Origen del dato |
|---|---|---|---|---|
| Malware | Externa, con posible entrada por un usuario interno | Un ransomware cifra el servidor de aplicaciones o las estaciones. | R05, R16 | 🟣 |
| Phishing | Externa | Un correo falso captura la contraseña de un administrador. | R01, R11 | 🟣 |
| Accesos no autorizados | Interna y externa | Un colaborador consulta datos de abonados que su cargo no requiere. | R03, R07, R08 | 🟣 |
| Pérdida de información | Interna y externa | Se borran o cifran las copias, o se extravía un móvil de campo. | R06, R12, R14 | 🟣 |
| Robo de credenciales | Externa e interna | Se reutiliza una contraseña filtrada en el directorio o en el portal. | R01, R02, R07 | 🟣 |
| Ingeniería social | Externa | Alguien se hace pasar por un abonado para cambiar sus datos o su plan. | R11, R17 | 🟣 |
| Errores humanos | Interna | Se borran o envían por equivocación datos de clientes. | R14 | 🟣 |
| Malas configuraciones | Interna | Reglas de firewall permisivas o equipos con claves de fábrica. | R08, R15 | 🟣 |
| Ataques web y a bases de datos | Externa | Inyección en el portal para leer o alterar la base de datos. | R02, R04, R18 | 🟣 |
| Interceptación Wi-Fi | Externa, en las cercanías de las oficinas | Un punto de acceso falso o una clave compartida permite capturar tráfico. | R13 | 🟣 |
| Fallas físicas y de energía | Externa o ambiental | Un corte o daño en una caja de distribución deja sin servicio a los abonados. | R09 | 🟢🟣 |

#### 3.2. Perfiles de atacantes

| Perfil | Motivación | Capacidad | Acceso de partida | Ejemplo hipotético | Riesgos | Origen del dato |
|---|---|---|---|---|---|---|
| Interno negligente | Ninguna; actúa por descuido | Baja | Legítimo | Envía un listado de abonados al destinatario equivocado. | R12, R14, R16 | 🟣 |
| Interno malintencionado | Beneficio económico o represalia | Media | Legítimo y con conocimiento del negocio | Altera saldos o copia la cartera de clientes. | R03, R04, R07, R10 | 🟣 |
| Atacante externo | Acceder a sistemas o información | Media a alta | Internet o cercanía física | Busca servicios mal configurados en el perímetro. | R08, R13 | 🟣 |
| Ciberdelincuente | Dinero mediante extorsión o fraude | Alta | Phishing y credenciales robadas | Despliega ransomware y ataca los respaldos. | R01, R05, R06, R11 | 🟣 |
| Bot automatizado | Comprometer equipos a gran escala | Baja a media | Internet | Prueba contraseñas en el portal y claves de fábrica en equipos expuestos. | R02, R15 | 🟣 |
| Competidor desleal | Obtener clientes o dañar la reputación | Variable | Público o a través de un interno | Intenta conseguir la lista de abonados o afectar el sitio web. | R03, R18 | 🟣 |
| Actor oportunista | Aprovechar una ocasión | Baja | Físico o público | Manipula una caja expuesta o engaña al canal de atención. | R09, R12, R17 | 🟣 |

El competidor desleal es un perfil teórico de la guía. No se atribuye a ninguna empresa real.

#### 3.3. Matriz de riesgos 5×5

##### Escalas

| Valor | Probabilidad | Impacto |
|---|---|---|
| 1 | Rara: excepcional | Insignificante: sin efecto apreciable en la operación |
| 2 | Improbable: podría ocurrir cada varios años | Menor: afecta a una persona o tarea y se corrige pronto |
| 3 | Posible: alrededor de una vez al año | Moderado: afecta a un área o a un grupo de abonados |
| 4 | Probable: varias veces al año | Mayor: detiene un servicio importante o expone datos |
| 5 | Casi segura: mensual o más frecuente | Catastrófico: detiene la operación o causa daño legal y económico grave |

**Nivel = P × I.** Crítico: 16 a 25. Alto: 10 a 15. Moderado: 5 a 9. Bajo: 1 a 4.

Los valores de probabilidad e impacto son ⚪ juicio del analista, con la protección existente (controles CE) ya considerada. No se basan en estadísticas.

La columna **Origen** indica la procedencia del escenario descrito.

##### Matriz

| ID | Activo | Amenaza | Vulnerabilidad | Probabilidad | Impacto | Nivel | Clasificación | Tratamiento | Plazo | Origen |
|---|---|---|---|---|---|---|---|---|---|---|
| R01 | ACT-10 Directorio y autenticación | Robo de credenciales por phishing | Sin segundo factor | 4 | 5 | 20 | Crítico | Mitigar: M01 | 0–30 días | 🟣 |
| R02 | ACT-09 Portal de clientes | Inyección o abuso de cuentas | Sin WAF ni DMZ | 4 | 4 | 16 | Crítico | Mitigar: M01, M06 y M04 | 1–3 meses | 🟣 |
| R03 | ACT-06 BD de clientes y contratos | Acceso no autorizado a datos personales | Privilegios sin revisión periódica | 3 | 4 | 12 | Alto | Mitigar: revisión de accesos (M06) | 1–3 meses | 🟣 |
| R04 | ACT-07 BD de facturación y pagos | Alteración fraudulenta por usuario interno | Sin correlación de eventos ni alertas | 2 | 4 | 8 | Moderado | Mitigar: alertas y separación de funciones (M07) | 3–6 meses | 🟣 |
| R05 | ACT-04 Servidor de aplicaciones | Ransomware | Sin EDR y parches sin proceso definido | 4 | 5 | 20 | Crítico | Mitigar: M03, M02 y M06 | 1–3 meses | 🟣 |
| R06 | ACT-18 Repositorio de respaldos | Borrado o cifrado de las copias | Restauración sin probar y copias sin aislar | 3 | 5 | 15 | Alto | Mitigar: M03 | 0–30 días | 🟣 |
| R07 | ACT-11 Configuraciones y secretos | Uso indebido de credenciales administrativas | Sin segundo factor en el gestor de secretos | 3 | 5 | 15 | Alto | Mitigar: M01 y cuentas de administrador separadas (M05) | 0–30 días | 🟣 |
| R08 | ACT-13 Enrutador de borde y firewall | Explotación de configuración insegura o sin actualizar | Sin DMZ ni revisión formal de reglas | 3 | 5 | 15 | Alto | Mitigar: M05 y M04 | 1–3 meses | 🟣 |
| R09 | ACT-12 Red de acceso de fibra óptica | Corte de energía, daño o manipulación de cajas | Sin inspección periódica ni respaldo eléctrico suficiente | 4 | 4 | 16 | Crítico | Mitigar: inspección de nodos y UPS (M10) | 1–3 meses | 🟢🟣 |
| R10 | ACT-05 Servidor de monitoreo | Borrado de rastros tras una intrusión | Administradores con acceso total a los registros | 2 | 4 | 8 | Moderado | Mitigar: copia de registros protegida (M07) | 3–6 meses | 🟣 |
| R11 | ACT-17 Correo y ofimática | Phishing y suplantación por correo | Sin segundo factor ni concienciación formal | 5 | 3 | 15 | Alto | Mitigar: M01 y concienciación (M08) | 0–30 días | 🟣 |
| R12 | ACT-16 Teléfonos y tabletas | Pérdida o robo en campo | Sin gestión de dispositivos móviles | 4 | 2 | 8 | Moderado | Mitigar: bloqueo y cifrado (M02) | 1–3 meses | 🟣 |
| R13 | ACT-15 Wi-Fi corporativa y de invitados | Interceptación o punto de acceso falso | Clave WPA2 compartida por el personal | 2 | 3 | 6 | Moderado | Aceptar: mantener WPA2 y la red separada, rotar la clave y revisar en seis meses | 3–6 meses | 🟣 |
| R14 | ACT-06 BD de clientes y contratos | Borrado o envío erróneo de datos | Sin confirmación en cambios ni envíos masivos | 4 | 3 | 12 | Alto | Mitigar: procedimiento de cambios y capacitación (M08) | 1–3 meses | 🟣 |
| R15 | ACT-02 Equipos en el cliente | Toma de control por un bot | Claves de fábrica y administración remota expuesta | 4 | 3 | 12 | Alto | Evitar: cerrar la administración remota desde internet y cambiar las claves (M05) | 0–30 días | 🟢🟣 |
| R16 | ACT-01 Estaciones de trabajo | Malware por descargas o memorias USB | Antivirus básico y usuarios que pueden instalar programas | 4 | 3 | 12 | Alto | Mitigar: EDR y retiro de permisos de instalación (M02) | 1–3 meses | 🟣 |
| R17 | ACT-19 Canal de mensajería de atención | Ingeniería social con suplantación de un abonado | Sin procedimiento para verificar la identidad | 4 | 3 | 12 | Alto | Mitigar: protocolo de verificación (M08) | 0–30 días | 🟢🟣 |
| R18 | ACT-08 Sitio web institucional | Alteración de la página | Actualizaciones sin responsable definido | 2 | 2 | 4 | Bajo | Transferir: alojamiento gestionado con parches y copias incluidos | 3–6 meses | 🟢🟣 |

La transferencia de R18 traslada la operación técnica, pero la organización sigue respondiendo ante sus usuarios. La aceptación de R13 requiere la aprobación de la gerencia.

##### Resumen

| Clasificación | Cantidad | Riesgos |
|---|---|---|
| Crítico | 4 | R01, R02, R05, R09 |
| Alto | 9 | R03, R06, R07, R08, R11, R14, R15, R16, R17 |
| Moderado | 4 | R04, R10, R12, R13 |
| Bajo | 1 | R18 |
| **Total** | **18** | |

#### Mapa de calor 5×5

🟥 Crítico · 🟧 Alto · 🟨 Moderado · 🟩 Bajo

| Probabilidad ↓ / Impacto → | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| **5** | 🟨 | 🟧 | 🟧 R11 | 🟥 | 🟥 |
| **4** | 🟩 | 🟨 R12 | 🟧 R14, R15, R16, R17 | 🟥 R02, R09 | 🟥 R01, R05 |
| **3** | 🟩 | 🟨 | 🟨 | 🟧 R03 | 🟧 R06, R07, R08 |
| **2** | 🟩 | 🟩 R18 | 🟨 R13 | 🟨 R04, R10 | 🟧 |
| **1** | 🟩 | 🟩 | 🟩 | 🟩 | 🟨 |

#### 3.4. Priorización justificada

##### Criterios

| Orden | Criterio | Aplicación |
|---|---|---|
| 1 | Nivel de riesgo (P × I) | Los críticos se atienden primero y los altos a continuación. |
| 2 | Impacto en la operación | Entre riesgos similares, va antes el que puede detener el servicio o la facturación. |
| 3 | Costo y esfuerzo | Las medidas baratas y rápidas se adelantan, aunque el nivel sea menor. |

##### Orden de atención

| Prioridad | Riesgos | Justificación |
|---|---|---|
| 1. Inmediata | R01, R05 | Puntaje 20. Pueden dar acceso a todos los sistemas o detener la operación. |
| 2. Inmediata | R09, R02 | Puntaje 16. R09 afecta directamente al servicio principal y R02 expone datos a internet. |
| 3. Victorias rápidas | R06, R07, R11, R15, R17 | Riesgos altos que se reducen con medidas de bajo costo o con procedimientos. R06 además sostiene la recuperación frente a R05. |
| 4. Planificada | R03, R08, R14, R16 | Riesgos altos que requieren configuración, compra o capacitación. |
| 5. Seguimiento | R04, R10, R12, R13, R18 | Riesgos moderados y bajo: monitoreo, detección o aceptación controlada. |

##### Tipo de control

| Tipo | Medidas | Propósito |
|---|---|---|
| Preventivo | M01, M04, M05, M06, M08, M09 | Evitar que el riesgo se materialice. |
| Correctivo | M03 | Recuperar la información y los servicios. |
| De detección y monitoreo | M07 | Descubrir y alertar incidentes. |
| Combinado | M02, M10 | Prevenir y contener (EDR) o prevenir y sostener el servicio (UPS e inspección). |

##### Hoja de ruta

| Horizonte | Acciones | Riesgos atendidos | Costo (USD) | Resultado esperado |
|---|---|---|---|---|
| 0–30 días | Segundo factor (M01); copia aislada y primera restauración probada (M03); claves de fábrica, administración remota y cuentas de administrador (M05); protocolo de verificación de abonados; primera charla sobre phishing; inspección inicial de nodos | R01, R06, R07, R11, R15, R17; reducción inicial de R02 y R09 | 2.300 | Accesos protegidos y recuperación comprobada |
| 1–3 meses | DMZ y reglas (M04); parches, accesos y validación del portal (M06); EDR y móviles (M02); políticas, plan de incidentes y capacitación (M08); UPS (M10) | R02, R03, R05, R08, R09, R12, R14, R16 | 6.400 | Riesgos críticos tratados y plan de respuesta aprobado |
| 3–6 meses | Alertas y protección de registros (M07); control físico (M09); alojamiento gestionado del sitio; rotación y revisión de la Wi-Fi; nueva evaluación de riesgos | R04, R10, R13, R18; control físico del cuarto de equipos | 2.100 | Capacidad de detección y matriz actualizada |
| **Total** | | | **10.800** | Dentro del presupuesto de USD 12.000 |

El protocolo, la charla inicial y la inspección usan tiempo del personal y no suman costo. El alojamiento gestionado de R18 se cotizará antes de contratarlo y, en principio, se cubriría con la reserva de USD 1.200.

Los plazos indican cuándo debe estar completa la medida principal. Tras cada horizonte se revisan P e I para estimar el riesgo residual.

#### 3.5. Justificación de la valoración y riesgo residual

El riesgo residual es el que se estima que queda después de aplicar el tratamiento. Es ⚪ juicio del analista: debe revisarse al terminar cada horizonte.

| ID | Probabilidad y motivo | Impacto y motivo | Nivel actual | Residual estimado (P × I) |
|---|---|---|---|---|
| R01 | 4: El phishing es frecuente y no hay segundo factor | 5: El directorio abre los demás sistemas | 20 | 2 × 5 = 10 (Alto) |
| R02 | 4: Portal expuesto a internet sin WAF ni DMZ | 4: Expone datos de abonados | 16 | 2 × 4 = 8 (Moderado) |
| R03 | 3: Hay roles por cargo, pero sin revisión de privilegios | 4: Daño legal por datos personales | 12 | 2 × 4 = 8 (Moderado) |
| R04 | 2: Requiere un usuario interno con intención | 4: Pérdidas económicas y reclamos | 8 | 2 × 3 = 6 (Moderado) |
| R05 | 4: Antivirus básico y parches sin proceso | 5: Detiene clientes y facturación | 20 | 2 × 4 = 8 (Moderado) |
| R06 | 3: La copia existe, pero sin aislar ni probar | 5: Sin copias no hay recuperación | 15 | 2 × 3 = 6 (Moderado) |
| R07 | 3: Hay gestor protegido, pero sin segundo factor | 5: Control de la infraestructura | 15 | 2 × 5 = 10 (Alto) |
| R08 | 3: Firewall sin revisión formal de reglas | 5: Caída o intrusión en el perímetro | 15 | 2 × 4 = 8 (Moderado) |
| R09 | 4: Red expuesta a cortes y daños físicos | 4: Abonados sin servicio | 16 | 3 × 3 = 9 (Moderado) |
| R10 | 2: Ocurriría tras una intrusión previa | 4: Se pierde la trazabilidad | 8 | 2 × 2 = 4 (Bajo) |
| R11 | 5: El correo fraudulento llega de forma continua | 3: Afecta a un área o grupo de abonados | 15 | 3 × 3 = 9 (Moderado) |
| R12 | 4: El trabajo en campo favorece pérdidas | 2: Afecta un equipo y sus órdenes | 8 | 4 × 1 = 4 (Bajo) |
| R13 | 2: Requiere estar cerca de las oficinas | 3: Captura de tráfico de un área | 6 | 2 × 3 = 6 (Moderado) |
| R14 | 4: El error humano ocurre varias veces al año | 3: Afecta a un grupo de abonados | 12 | 3 × 2 = 6 (Moderado) |
| R15 | 4: Los bots buscan claves de fábrica | 3: Afecta a un grupo de abonados | 12 | 2 × 3 = 6 (Moderado) |
| R16 | 4: Los usuarios pueden instalar programas | 3: Afecta equipos de un área | 12 | 2 × 3 = 6 (Moderado) |
| R17 | 4: No se verifica la identidad del solicitante | 3: Cambios indebidos a abonados | 12 | 2 × 3 = 6 (Moderado) |
| R18 | 2: Sitio informativo de baja exposición al daño | 2: Daño de imagen que se corrige pronto | 4 | 1 × 2 = 2 (Bajo) |

Con el tratamiento, los riesgos críticos pasarían de 4 a 0. El residual quedaría en 2 altos, 13 moderados y 3 bajos. R01 y R07 seguirían en nivel alto porque su impacto no disminuye con un segundo factor, así que necesitan seguimiento. R13 no cambia porque se acepta.

## 6. Conclusiones parciales

1. Se caracterizó a BRITEL con sus datos públicos y un escenario supuesto de 60 colaboradores y se inventariaron 19 activos en las nueve categorías exigidas. Nueve son críticos; entre ellos, el directorio y autenticación obtiene la valoración máxima porque su compromiso abriría el acceso a los demás sistemas.
2. Los cuatro estándares se complementan: ISO/IEC 27001 aporta la gestión, ISO/IEC 27002 los controles, NIST CSF 2.0 los resultados esperados y CIS IG1 un punto de partida acorde con los recursos de la organización.
3. La matriz registra 18 riesgos: 4 críticos, 9 altos, 4 moderados y 1 bajo. Los críticos se relacionan con el robo de credenciales, el portal de clientes, el ransomware y la continuidad de la red de acceso.
4. Varias reducciones de riesgo no requieren grandes inversiones. El segundo factor, la copia aislada con restauración probada y el cambio de configuraciones de fábrica se planifican en los primeros 30 días.
5. Con el tratamiento propuesto se estima que no quedarían riesgos críticos; el robo de credenciales y el uso de credenciales administrativas seguirían en nivel alto y requieren seguimiento.
6. Las diez medidas suman USD 10.800 frente a un presupuesto supuesto de USD 12.000. Los costos, probabilidades e impactos son estimaciones académicas y deberían contrastarse antes de aplicarse a un entorno real.

Estas conclusiones son parciales. El análisis de la aplicación web, la base de datos, las redes y el tráfico se desarrollará en los siguientes avances.

## 7. Bibliografía

BRITEL. (s.f.-a). *Inicio*. Recuperado el 29 de diciembre de 2026, de https://www.britel.ec/

BRITEL. (s.f.-b). *Nosotros*. Recuperado el 29 de diciembre de 2026, de https://www.britel.ec/acerca.html

BRITEL. (s.f.-c). *Planes corporativos*. Recuperado el 29 de diciembre de 2026, de https://www.britel.ec/planescoorporativo.html

BRITEL. (s.f.-d). *Planes TV*. Recuperado el 29 de diciembre de 2026, de https://www.britel.ec/planestv.html

BRITEL. (s.f.-e). *Contacto*. Recuperado el 29 de diciembre de 2026, de https://www.britel.ec/contacto.html

Center for Internet Security. (s.f.). *CIS Critical Security Controls version 8.1*. Recuperado el 29 de diciembre de 2026, de https://www.cisecurity.org/controls/v8-1

CSF Tools. (s.f.). *CIS Critical Security Controls v8.1*. Recuperado el 29 de diciembre de 2026, de https://csf.tools/controlset/csc-v8-1/

European Union Agency for Cybersecurity. (2025). *ENISA threat landscape 2025*. https://www.enisa.europa.eu/publications/enisa-threat-landscape-2025

HighTable. (s.f.-a). *ISO 27001 Annex A controls reference guide*. Recuperado el 29 de diciembre de 2026, de https://hightable.io/iso-27001-annex-a-controls-reference-guide/

HighTable. (s.f.-b). *ISO 27001 reference guide*. Recuperado el 29 de diciembre de 2026, de https://hightable.io/iso-27001-reference-guide/

International Organization for Standardization & International Electrotechnical Commission. (2022a). *Information security, cybersecurity and privacy protection — Information security management systems — Requirements* (ISO/IEC 27001:2022). https://www.iso.org/standard/27001

International Organization for Standardization & International Electrotechnical Commission. (2022b). *Information security, cybersecurity and privacy protection — Information security controls* (ISO/IEC 27002:2022). https://www.iso.org/standard/75652.html

International Organization for Standardization & International Electrotechnical Commission. (2022c). *Information security, cybersecurity and privacy protection — Guidance on managing information security risks* (ISO/IEC 27005:2022). https://www.iso.org/standard/80585.html

ISMS.online. (s.f.). *ISO 27002*. Recuperado el 29 de diciembre de 2026, de https://www.isms.online/iso-27002/

National Institute of Standards and Technology. (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST CSWP 29). https://doi.org/10.6028/NIST.CSWP.29

Nelson, A., Rekhi, S., Souppaya, M., & Scarfone, K. (2025). *Incident response recommendations and considerations for cybersecurity risk management: A CSF 2.0 community profile* (NIST SP 800-61 Rev. 3). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-61r3

OWASP Top 10 Team. (2025). *OWASP Top 10:2025*. https://top10.owasp.org/2025/

Temoshok, D., Proud-Madruga, D., Choong, Y.-Y., Galluzzo, R., Gupta, S., LaSalle, C., Lefkovitz, N., & Regenscheid, A. (2025). *Digital identity guidelines* (NIST SP 800-63-4). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-63-4

Verizon. (2026). *2026 data breach investigations report*. https://www.verizon.com/business/resources/reports/dbir/

## 8. Anexos

| Anexo | Contenido | Enlace |
|---|---|---|
| A | Diagrama general (documento y código Mermaid) | [03_diagrama_general_entorno_inicial.md](../evidencias/03_diagrama_general_entorno_inicial.md) |
| B | Diagrama editable | [03_diagrama_general_entorno_inicial.drawio](../evidencias/03_diagrama_general_entorno_inicial.drawio) |
| C | Diagrama en imagen | [PNG](../evidencias/03_diagrama_general_entorno_inicial.png) · [JPG](../evidencias/03_diagrama_general_entorno_inicial.jpg) |
| D | Registro de procedencia de datos | [05_registro_procedencia_datos.md](../evidencias/05_registro_procedencia_datos.md) |
| E | Guía de la práctica | [Guia_Practicas_01_Seguridad_Informatica.pdf](../../../guia/Guia_Practicas_01_Seguridad_Informatica.pdf) |
| F | Video de exposición | [PEGAR ENLACE] |
