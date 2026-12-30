# Sección 1. Caracterización del entorno organizacional y activos de información

**Organización de estudio:** BRITEL (escenario académico hipotético)

**Aviso:** BRITEL es una empresa real. Solo los datos marcados como públicos proceden de su sitio web. El inventario, la red, los controles, las vulnerabilidades, los riesgos, las cifras de personal y usuarios y el presupuesto son supuestos académicos; no son hallazgos sobre BRITEL ni han sido confirmados por la empresa.

**Etiquetas:** 🟢 Público verificado · 🟣 Generado · 🟢🟣 Mixto · ⚪ Juicio del analista

El detalle del origen de los datos consta en el [registro de procedencia](../evidencias/05_registro_procedencia_datos.md).

## 1.2. Contexto general

| Aspecto | Descripción | Origen del dato |
|---|---|---|
| Nombre | BRITEL (Britel S.A.) | 🟢 |
| Actividad principal | Internet por fibra óptica y televisión por cable; además ofrece planes corporativos y publicidad | 🟢 |
| Trayectoria | Se establece en 2016 en Pastaza y luego amplía su cobertura a Napo y Orellana | 🟢 |
| Misión y visión (resumen) | Proveer de forma integral internet y televisión por cable, y ser referente en innovación, calidad y servicio | 🟢 |
| Tipo de clientes | Hogares y empresas | 🟢 |
| Número de usuarios | 60 colaboradores, de los cuales 45 usan los sistemas, y aproximadamente 6.000 abonados | 🟣 |
| Ubicación | Pastaza, Napo y Orellana, con sucursales en Puyo y Tena | 🟢 |

### Áreas o departamentos

| Área | Colaboradores | Función principal | Origen del dato |
|---|---|---|---|
| Gerencia | 3 | Dirección y toma de decisiones | 🟣 |
| Comercial y atención al cliente | 14 | Ventas, contratos, reclamos y soporte de primer nivel | 🟢🟣 |
| Operaciones técnicas | 22 | Instalación y mantenimiento en campo | 🟣 |
| Tecnologías de la información | 8 | Redes, sistemas, soporte y seguridad | 🟣 |
| Administración y finanzas | 9 | Facturación, cobranza, compras y talento humano | 🟣 |
| Marketing y publicidad | 4 | Promoción propia y servicios de publicidad | 🟢🟣 |
| **Total** | **60** | | 🟣 |

### Servicios tecnológicos utilizados

| Servicio | Uso | Origen del dato |
|---|---|---|
| Internet por fibra óptica | Servicio prestado a hogares y empresas | 🟢 |
| Televisión por cable | Servicio prestado a abonados | 🟢 |
| Atención por mensajería instantánea | Contratación, consultas y soporte, disponible las 24 horas | 🟢 |
| Sitio web institucional | Información comercial y de contacto | 🟢 |
| Correo y ofimática en la nube | Comunicación y trabajo interno | 🟣 |
| Respaldo en la nube | Copia externa de la información | 🟣 |

### Sistemas de información principales

| Sistema | Función | Origen del dato |
|---|---|---|
| Gestión de clientes y contratos | Registro de abonados, planes y solicitudes | 🟣 |
| Facturación y cobranza | Emisión de comprobantes y control de pagos | 🟣 |
| Portal de clientes | Consulta de facturas y reporte de incidencias | 🟣 |
| Monitoreo de red | Estado de los enlaces y registro de eventos | 🟣 |
| Directorio y autenticación | Cuentas y permisos del personal | 🟣 |

### Conectividad

| Tipo | Descripción | Origen del dato |
|---|---|---|
| Interna | LAN cableada segmentada por áreas, Wi-Fi corporativa y Wi-Fi de invitados | 🟣 |
| Entre sedes | Enlace cifrado entre la sede principal y la sucursal | 🟣 |
| Externa | Salida a internet protegida por un firewall perimetral | 🟣 |
| Hacia abonados | Red de acceso de fibra óptica y equipos instalados en el cliente | 🟢🟣 |

### Necesidades de protección de la información

| Necesidad | Dimensión | Origen del dato |
|---|---|---|
| Resguardar los datos personales y de pago de los abonados | Confidencialidad | ⚪ |
| Evitar alteraciones en contratos, facturas y configuraciones de red | Integridad | ⚪ |
| Mantener la continuidad de internet, televisión y atención al cliente | Disponibilidad | ⚪ |
| Controlar el acceso según el cargo y registrar las acciones administrativas | Autorización y trazabilidad | ⚪ |
| Recuperar la información y los servicios después de un incidente | Continuidad | ⚪ |

## 1.3. Inventario de activos de información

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

## 1.4. Clasificación por confidencialidad, integridad y disponibilidad

### Criterios de valoración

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

### Resumen de criticidad

| Criticidad | Cantidad | Activos |
|---|---|---|
| Crítico | 9 | ACT-04, 06, 07, 09, 10, 11, 12, 13, 18 |
| Alto | 2 | ACT-05, 17 |
| Medio | 7 | ACT-01, 02, 08, 14, 15, 16, 19 |
| Bajo | 1 | ACT-03 |
| **Total** | **19** | |
