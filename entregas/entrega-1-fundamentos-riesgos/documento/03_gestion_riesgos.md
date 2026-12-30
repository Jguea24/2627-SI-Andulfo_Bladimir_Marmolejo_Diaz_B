# Sección 3. Gestión del riesgo, amenazas y vulnerabilidades

**Organización de estudio:** BRITEL (escenario académico hipotético)

**Aviso:** BRITEL es una empresa real. Solo los datos marcados como públicos proceden de su sitio web. El inventario, la red, los controles, las vulnerabilidades, los riesgos, las cifras de personal y usuarios y el presupuesto son supuestos académicos; no son hallazgos sobre BRITEL ni han sido confirmados por la empresa.

**Etiquetas:** 🟢 Público verificado · 🟣 Generado · 🟢🟣 Mixto · ⚪ Juicio del analista

Los activos (ACT) provienen de la [Sección 1](01_entorno_y_activos.md) y las medidas (M01 a M10), de la [Sección 2](02_fundamentos_modelos_estandares.md). Las amenazas y vulnerabilidades son supuestos del caso y no constituyen hallazgos sobre BRITEL.

## 3.1. Amenazas internas y externas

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

## 3.2. Perfiles de atacantes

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

## 3.3. Matriz de riesgos 5×5

### Escalas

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

### Matriz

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

### Resumen

| Clasificación | Cantidad | Riesgos |
|---|---|---|
| Crítico | 4 | R01, R02, R05, R09 |
| Alto | 9 | R03, R06, R07, R08, R11, R14, R15, R16, R17 |
| Moderado | 4 | R04, R10, R12, R13 |
| Bajo | 1 | R18 |
| **Total** | **18** | |

## Mapa de calor 5×5

🟥 Crítico · 🟧 Alto · 🟨 Moderado · 🟩 Bajo

| Probabilidad ↓ / Impacto → | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| **5** | 🟨 | 🟧 | 🟧 R11 | 🟥 | 🟥 |
| **4** | 🟩 | 🟨 R12 | 🟧 R14, R15, R16, R17 | 🟥 R02, R09 | 🟥 R01, R05 |
| **3** | 🟩 | 🟨 | 🟨 | 🟧 R03 | 🟧 R06, R07, R08 |
| **2** | 🟩 | 🟩 R18 | 🟨 R13 | 🟨 R04, R10 | 🟧 |
| **1** | 🟩 | 🟩 | 🟩 | 🟩 | 🟨 |

## 3.4. Priorización justificada

### Criterios

| Orden | Criterio | Aplicación |
|---|---|---|
| 1 | Nivel de riesgo (P × I) | Los críticos se atienden primero y los altos a continuación. |
| 2 | Impacto en la operación | Entre riesgos similares, va antes el que puede detener el servicio o la facturación. |
| 3 | Costo y esfuerzo | Las medidas baratas y rápidas se adelantan, aunque el nivel sea menor. |

### Orden de atención

| Prioridad | Riesgos | Justificación |
|---|---|---|
| 1. Inmediata | R01, R05 | Puntaje 20. Pueden dar acceso a todos los sistemas o detener la operación. |
| 2. Inmediata | R09, R02 | Puntaje 16. R09 afecta directamente al servicio principal y R02 expone datos a internet. |
| 3. Victorias rápidas | R06, R07, R11, R15, R17 | Riesgos altos que se reducen con medidas de bajo costo o con procedimientos. R06 además sostiene la recuperación frente a R05. |
| 4. Planificada | R03, R08, R14, R16 | Riesgos altos que requieren configuración, compra o capacitación. |
| 5. Seguimiento | R04, R10, R12, R13, R18 | Riesgos moderados y bajo: monitoreo, detección o aceptación controlada. |

### Tipo de control

| Tipo | Medidas | Propósito |
|---|---|---|
| Preventivo | M01, M04, M05, M06, M08, M09 | Evitar que el riesgo se materialice. |
| Correctivo | M03 | Recuperar la información y los servicios. |
| De detección y monitoreo | M07 | Descubrir y alertar incidentes. |
| Combinado | M02, M10 | Prevenir y contener (EDR) o prevenir y sostener el servicio (UPS e inspección). |

### Hoja de ruta

| Horizonte | Acciones | Riesgos atendidos | Costo (USD) | Resultado esperado |
|---|---|---|---|---|
| 0–30 días | Segundo factor (M01); copia aislada y primera restauración probada (M03); claves de fábrica, administración remota y cuentas de administrador (M05); protocolo de verificación de abonados; primera charla sobre phishing; inspección inicial de nodos | R01, R06, R07, R11, R15, R17; reducción inicial de R02 y R09 | 2.300 | Accesos protegidos y recuperación comprobada |
| 1–3 meses | DMZ y reglas (M04); parches, accesos y validación del portal (M06); EDR y móviles (M02); políticas, plan de incidentes y capacitación (M08); UPS (M10) | R02, R03, R05, R08, R09, R12, R14, R16 | 6.400 | Riesgos críticos tratados y plan de respuesta aprobado |
| 3–6 meses | Alertas y protección de registros (M07); control físico (M09); alojamiento gestionado del sitio; rotación y revisión de la Wi-Fi; nueva evaluación de riesgos | R04, R10, R13, R18; control físico del cuarto de equipos | 2.100 | Capacidad de detección y matriz actualizada |
| **Total** | | | **10.800** | Dentro del presupuesto de USD 12.000 |

El protocolo, la charla inicial y la inspección usan tiempo del personal y no suman costo. El alojamiento gestionado de R18 se cotizará antes de contratarlo y, en principio, se cubriría con la reserva de USD 1.200.

Los plazos indican cuándo debe estar completa la medida principal. Tras cada horizonte se revisan P e I para estimar el riesgo residual.

## 3.5. Justificación de la valoración y riesgo residual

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
