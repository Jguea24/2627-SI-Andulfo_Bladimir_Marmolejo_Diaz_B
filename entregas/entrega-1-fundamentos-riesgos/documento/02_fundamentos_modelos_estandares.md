# Sección 2. Fundamentos, modelos y estándares de seguridad informática

**Organización de estudio:** BRITEL (escenario académico hipotético)

**Aviso:** BRITEL es una empresa real. Solo los datos marcados como públicos proceden de su sitio web. El inventario, la red, los controles, las vulnerabilidades, los riesgos, las cifras de personal y usuarios y el presupuesto son supuestos académicos; no son hallazgos sobre BRITEL ni han sido confirmados por la empresa.

**Etiquetas:** 🟢 Público verificado · 🟣 Generado · 🟢🟣 Mixto · ⚪ Juicio del analista

Los activos (ACT) provienen de la [Sección 1](01_entorno_y_activos.md) y los controles existentes (CE) y ausentes (CA), del [diagrama general](../evidencias/03_diagrama_general_entorno_inicial.md).

## 2.1. Conceptos de seguridad aplicados a BRITEL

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

## 2.2. Relación con modelos y estándares

Los títulos se presentan traducidos y resumidos. La forma en que se comprobaron se explica en [Verificación de los identificadores](#verificación-de-los-identificadores).

### ISO/IEC 27001:2022 (cláusulas)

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

### ISO/IEC 27002:2022 (controles)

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

### NIST CSF 2.0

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

### CIS Controls v8.1, grupo de implementación 1 (IG1)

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

## 2.3. Medidas de seguridad física y lógica

### Presupuesto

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

**Orden de ejecución:** se define en la [hoja de ruta de la Sección 3](03_gestion_riesgos.md#hoja-de-ruta).

## 2.4. Tabla relacional de activos, amenazas y controles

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

## Justificación de controles prioritarios

Esta justificación cubre los riesgos R01 a R09, asociados a los nueve activos de criticidad Crítica. El nivel de cada riesgo se calcula en la [matriz de la Sección 3](03_gestion_riesgos.md#33-matriz-de-riesgos-55), donde R01, R02, R05 y R09 resultan críticos, R03, R06, R07 y R08 altos y R04 moderado. Los costos corresponden a la medida completa y varias se comparten entre riesgos, por lo que no deben sumarse.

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

## Verificación de los identificadores

Consulta realizada el 29 de diciembre de 2026.

| Estándar | Fuente consultada | Alcance de la comprobación |
|---|---|---|
| NIST CSF 2.0 | NIST (2024), publicación oficial | Subcategorías comprobadas en el documento oficial. |
| ISO/IEC 27002:2022 | ISMS.online (s.f.) y HighTable (s.f.) | Los números coinciden en dos fuentes secundarias. No se consultó el texto oficial de ISO. |
| ISO/IEC 27001:2022 | HighTable (s.f.) | Una sola fuente secundaria. No se consultó el texto oficial de ISO. |
| CIS Controls IG1 | CSF Tools (s.f.) | La fuente publica la versión 8.1. Las salvaguardas 4.4 y 6.3 se comprobaron en su ficha; las demás, en el listado filtrado por IG1. No se comprobó la versión 8.0. |

Antes de la entrega final conviene contrastar las cláusulas y controles ISO con la norma oficial, y las salvaguardas CIS con el documento del Center for Internet Security.

## Referencias

CSF Tools. (s.f.). *CIS Critical Security Controls v8.1*. Recuperado el 29 de diciembre de 2026, de https://csf.tools/controlset/csc-v8-1/

HighTable. (s.f.-a). *ISO 27001 Annex A controls reference guide*. Recuperado el 29 de diciembre de 2026, de https://hightable.io/iso-27001-annex-a-controls-reference-guide/

HighTable. (s.f.-b). *ISO 27001 reference guide*. Recuperado el 29 de diciembre de 2026, de https://hightable.io/iso-27001-reference-guide/

ISMS.online. (s.f.). *ISO 27002*. Recuperado el 29 de diciembre de 2026, de https://www.isms.online/iso-27002/

National Institute of Standards and Technology. (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST CSWP 29). https://doi.org/10.6028/NIST.CSWP.29
