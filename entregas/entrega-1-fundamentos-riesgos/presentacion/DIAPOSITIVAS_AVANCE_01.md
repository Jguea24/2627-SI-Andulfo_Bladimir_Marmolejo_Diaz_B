---
marp: true
size: 16:9
theme: default
paginate: true
footer: "Escenario académico hipotético. No son hallazgos sobre BRITEL."
style: |
  section { font-size: 26px; padding: 50px 60px; }
  h1 { color: #1f3b57; font-size: 44px; }
  h2 { color: #1f3b57; font-size: 36px; margin-bottom: 18px; }
  table { font-size: 22px; width: 100%; display: table; }
  th { background: #dae8fc; color: #111; }
  section.portada { text-align: center; justify-content: center; }
  section.imagen img { display: block; margin: 0 auto; }
---

<!-- _class: portada -->
<!-- _paginate: false -->

# Seguridad informática en BRITEL

### Avance 01: entorno, estándares y riesgos

**Andulfo Bladimir Marmolejo Díaz** · Paralelo B

Docente: Ing. Edwin Gustavo Fernández Sánchez, Mgs.

Universidad Estatal Amazónica · Seguridad Informática · 29 de diciembre de 2026

---

## Contexto: una empresa real, un escenario supuesto

**BRITEL** ofrece internet por fibra óptica y televisión por cable a hogares y empresas en la Amazonía ecuatoriana.

| 🟢 Público (web de BRITEL) | 🟣 Generado para el caso |
|---|---|
| Establecida en 2016 en Pastaza | 60 colaboradores y 6.000 abonados |
| Cobertura en Pastaza, Napo y Orellana | Sistemas internos y red |
| Sucursales en Puyo y Tena | Controles y vulnerabilidades |
| Fibra, TV, planes corporativos y publicidad | Riesgos, costos y presupuesto |

⚠️ Lo generado **no ha sido confirmado por la empresa**. No se hicieron escaneos ni pruebas.

---

## Hallazgos del escenario: protección básica, brechas clave

| Existe (12 controles) | No existe (11 controles) |
|---|---|
| Firewall y VLAN | Segundo factor de autenticación |
| Wi-Fi de invitados separada | DMZ y firewall de aplicaciones web |
| HTTPS y roles por cargo | EDR en equipos |
| Registros centralizados | Alertas automáticas |
| Respaldo en la nube | Pruebas de restauración |
| Antivirus básico | Plan de respuesta a incidentes |

---

## Activos: 9 de 19 son críticos

Criticidad = Confidencialidad + Integridad + Disponibilidad (1 a 3 cada una)

| Activo | C | I | D | Total |
|---|:-:|:-:|:-:|:-:|
| Directorio y autenticación | 3 | 3 | 3 | **9** |
| Bases de clientes y de facturación | 3 | 3 | 2 | **8** |
| Portal de clientes | 3 | 3 | 2 | **8** |
| Red de acceso de fibra | 2 | 3 | 3 | **8** |
| Repositorio de respaldos | 3 | 3 | 2 | **8** |

**Total:** 9 críticos · 2 altos · 7 medios · 1 bajo

---

<!-- _class: imagen -->

## Arquitectura supuesta del entorno

![h:470](arquitectura_resumida.svg)

Vista resumida. El diagrama completo está en [evidencias](../evidencias/03_diagrama_general_entorno_inicial.md).

---

## Estándares: cada uno cumple una función

| Estándar | Aporta | Ejemplo en el caso |
|---|---|---|
| ISO/IEC 27001:2022 | Sistema de gestión | Evaluar y tratar riesgos (6.1) |
| ISO/IEC 27002:2022 | Controles | Autenticación segura (8.5) |
| NIST CSF 2.0 | Resultados esperados | Usuarios autenticados (PR.AA-03) |
| CIS Controls IG1 | Higiene básica | MFA en aplicaciones expuestas (6.3) |

---

## Matriz de riesgos: 18 riesgos, 4 críticos

| P \ I | 1 | 2 | 3 | 4 | 5 |
|:-:|:-:|:-:|:-:|:-:|:-:|
| **5** | 🟨 | 🟧 | 🟧 R11 | 🟥 | 🟥 |
| **4** | 🟩 | 🟨 R12 | 🟧 R14–R17 | 🟥 R02, R09 | 🟥 R01, R05 |
| **3** | 🟩 | 🟨 | 🟨 | 🟧 R03 | 🟧 R06–R08 |
| **2** | 🟩 | 🟩 R18 | 🟨 R13 | 🟨 R04, R10 | 🟧 |
| **1** | 🟩 | 🟩 | 🟩 | 🟩 | 🟨 |

🟥 Crítico: 4 · 🟧 Alto: 9 · 🟨 Moderado: 4 · 🟩 Bajo: 1

---

## Los cuatro riesgos críticos

| ID | Riesgo | P×I | Medida principal |
|---|---|:-:|---|
| R01 | Robo de credenciales por phishing | **20** | Segundo factor |
| R05 | Ransomware en el servidor | **20** | Respaldo aislado, EDR y parches |
| R02 | Ataque al portal de clientes | **16** | Validación, DMZ y segundo factor |
| R09 | Caída de la red de fibra | **16** | UPS e inspección de nodos |

---

## Plan de tratamiento: USD 10.800 en 6 meses

| Plazo | Acciones principales | Costo (USD) |
|---|---|--:|
| 0–30 días | Segundo factor, respaldo probado, claves de fábrica | 2.300 |
| 1–3 meses | DMZ, EDR, políticas, plan de incidentes, UPS | 6.400 |
| 3–6 meses | Alertas, control físico, nueva evaluación | 2.100 |

Presupuesto supuesto: **USD 12.000** · Reserva: **USD 1.200**

---

## Conclusiones

1. La **identidad, los datos y la red de fibra** concentran la criticidad.
2. Los cuatro estándares se **complementan**.
3. Los **4 riesgos críticos** tienen tratamiento, medida y plazo.
4. Las primeras mejoras son de **bajo costo** y se logran en 30 días.
5. Antes de aplicar el plan, BRITEL tendría que **validar los supuestos**.
