# 03. Diagrama general del entorno inicial (actividad 1.5)

**Organización:** BRITEL (escenario académico hipotético)

> **Modelo académico, no representa la red real.** Los controles y las cifras son supuestos, no hallazgos sobre BRITEL.

Versión editable: [03_diagrama_general_entorno_inicial.drawio](03_diagrama_general_entorno_inicial.drawio)

## Diagrama

Imagen para el informe: [PNG](03_diagrama_general_entorno_inicial.png) · [JPG](03_diagrama_general_entorno_inicial.jpg)

![Diagrama general del escenario hipotético de BRITEL](03_diagrama_general_entorno_inicial.png)

### Código Mermaid

```mermaid
flowchart TB
  subgraph ext["Exterior"]
    abo["🟣 Abonados (aprox. 6.000)"]
    web["🟢🟣 Sitio web institucional<br>✅ HTTPS"]
    msg["🟢🟣 Canal de mensajería de atención"]
    nube["🟣 Nube: correo, ofimática y respaldos<br>✅ Copia de respaldo"]
    net["🟣 Internet"]
  end
  subgraph per["Perímetro - sede principal"]
    fw["🟣 ✅ Enrutador de borde y firewall"]
    nodmz["❌ Sin DMZ"]:::falta
    nowaf["❌ Sin WAF"]:::falta
    nomfa["❌ Sin autenticación multifactor"]:::falta
    nosiem["❌ Sin correlación de eventos ni alertas automáticas"]:::falta
  end
  subgraph usr["Usuarios y áreas (60 colaboradores, 45 usan sistemas)"]
    ger["🟣 Gerencia (3)"]
    com["🟢🟣 Comercial y atención (14)"]
    adm["🟣 Administración y finanzas (9)"]
    mkt["🟢🟣 Marketing y publicidad (4)"]
    ti["🟣 Tecnologías de la información (8)"]
    ops["🟣 Operaciones técnicas (22)"]
    nopol["❌ Sin políticas de seguridad formalizadas"]:::falta
    noirp["❌ Sin plan de respuesta ante incidentes"]:::falta
  end
  subgraph lan["LAN y Wi-Fi - sede principal"]
    lanc["🟣 LAN corporativa<br>✅ VLAN por áreas"]
    wifi["🟣 Wi-Fi corporativa<br>✅ WPA2"]
    inv["🟣 Wi-Fi de invitados<br>✅ Red separada"]
    est["🟣 Estaciones e impresoras<br>✅ Antivirus básico"]
    cuarto["🟣 Cuarto de equipos<br>✅ Puerta con llave"]
    nonac["❌ Sin control de acceso a la red ni seguridad de puertos"]:::falta
    noedr["❌ Sin EDR"]:::falta
    nofis["❌ Sin registro de ingreso físico"]:::falta
  end
  subgraph srv["Servidores, aplicaciones y bases de datos"]
    portal["🟣 Portal de clientes (aplicación web)<br>✅ HTTPS"]
    app["🟣 Servidor de aplicaciones: clientes y facturación"]
    bdc["🟣 BD de clientes y contratos"]
    bdf["🟣 BD de facturación y pagos"]
    dir["🟣 Directorio y autenticación<br>✅ Roles por cargo"]
    mon["🟣 Servidor de monitoreo<br>✅ Registros centralizados"]
    sec["🟣 ✅ Gestor de secretos administrativos"]
    norest["❌ Sin pruebas periódicas de restauración"]:::falta
  end
  subgraph suc["Sucursal y campo"]
    lans["🟣 LAN de la sucursal"]
    mov["🟣 Teléfonos y tabletas de técnicos"]
    nomdm["❌ Sin gestión de dispositivos móviles"]:::falta
  end
  subgraph acc["Red de acceso a abonados"]
    fibra["🟢🟣 Red de fibra óptica"]
    cpe["🟢🟣 Equipos en el cliente"]
  end
  abo --> net
  web --> net
  msg --> net
  nube --> net
  net -->|"salida a Internet"| fw
  fw --> lanc
  fw --> portal
  usr -->|"acceso"| lan
  lan -->|"acceso a sistemas"| srv
  portal --> app
  app --> bdc
  app --> bdf
  lanc -->|"enlace cifrado entre sedes ✅"| lans
  mov -->|"datos móviles"| net
  fw --> fibra
  fibra --> cpe
  cpe --> abo
  classDef falta fill:#fdecea,stroke:#c0392b,stroke-dasharray:5 5,color:#7b241c
```

## Leyenda

| Símbolo | Significado |
|---|---|
| 🟢 | Público verificado. Ningún elemento del diagrama usa solo esta etiqueta. |
| 🟣 | Generado para el caso académico |
| 🟢🟣 | Mixto: parte de un dato público y se amplía con un supuesto |
| ✅ | Control existente en el escenario hipotético |
| ❌ | Control que NO existe (borde rojo discontinuo) |

La procedencia se refiere al elemento. Todos los controles, existentes o ausentes, son 🟣 generados.

## Controles existentes

| ID | Control | Ubicación | Origen del dato |
|---|---|---|---|
| CE-01 | Firewall perimetral | Perímetro | 🟣 |
| CE-02 | Segmentación de la LAN por VLAN | LAN corporativa | 🟣 |
| CE-03 | Wi-Fi corporativa con WPA2 | Red inalámbrica | 🟣 |
| CE-04 | Red Wi-Fi de invitados separada | Red inalámbrica | 🟣 |
| CE-05 | Enlace cifrado entre sedes | Sede principal y sucursal | 🟣 |
| CE-06 | HTTPS | Sitio web y portal de clientes | 🟣 |
| CE-07 | Roles por cargo en el directorio | Autenticación | 🟣 |
| CE-08 | Gestor de secretos administrativos | Servidores | 🟣 |
| CE-09 | Antivirus básico | Estaciones de trabajo | 🟣 |
| CE-10 | Registros centralizados | Servidor de monitoreo | 🟣 |
| CE-11 | Respaldo en la nube | Nube | 🟣 |
| CE-12 | Puerta con llave | Cuarto de equipos | 🟣 |

## Controles que NO existen

| ID | Control ausente | Origen del dato |
|---|---|---|
| CA-01 | Zona desmilitarizada (DMZ) para los servicios publicados | 🟣 |
| CA-02 | Firewall de aplicaciones web (WAF) | 🟣 |
| CA-03 | Autenticación multifactor | 🟣 |
| CA-04 | Correlación de eventos y alertas automáticas | 🟣 |
| CA-05 | Control de acceso a la red y seguridad de puertos | 🟣 |
| CA-06 | Detección y respuesta en equipos (EDR) | 🟣 |
| CA-07 | Registro de ingreso físico | 🟣 |
| CA-08 | Pruebas periódicas de restauración | 🟣 |
| CA-09 | Gestión de dispositivos móviles | 🟣 |
| CA-10 | Políticas de seguridad formalizadas | 🟣 |
| CA-11 | Plan de respuesta ante incidentes | 🟣 |

La ausencia de estos controles es un supuesto del caso académico. No es un hallazgo sobre BRITEL.
