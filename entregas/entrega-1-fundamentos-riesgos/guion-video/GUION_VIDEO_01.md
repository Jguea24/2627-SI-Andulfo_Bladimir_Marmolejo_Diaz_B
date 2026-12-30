# Guion del video · Avance 01

**Duración:** 6:30 · **Láminas:** 11 · **Archivo:** [Presentacion_Avance_01_Marmolejo.pptx](../presentacion/Presentacion_Avance_01_Marmolejo.pptx)

**Antes de grabar**

- Oculta las láminas 2 (agenda) y 13 (cierre): clic derecho sobre la miniatura → *Ocultar diapositiva*.
- Ensaya una vez con cronómetro. Si te pasas, habla más pausado en lugar de correr.
- No muestres las notas del orador en la grabación.

| Tiempo | Lámina | Tema |
|---|---|---|
| 0:00 – 0:30 | 1 | Portada |
| 0:30 – 1:05 | 3 | Contexto |
| 1:05 – 1:40 | 4 | Punto de partida |
| 1:40 – 2:15 | 5 | Activos críticos |
| 2:15 – 2:50 | 6 | Arquitectura |
| 2:50 – 3:25 | 7 | Estándares |
| 3:25 – 4:00 | 8 | Mapa de calor |
| 4:00 – 4:40 | 9 | Riesgo prioritario: R01 |
| 4:40 – 5:20 | 10 | Tratamiento y costo |
| 5:20 – 5:55 | 11 | Hoja de ruta |
| 5:55 – 6:30 | 12 | Conclusiones |

---

## 1. Lámina 1 · Portada

**Tiempo:** 0:00 – 0:30 (30 s)

**En pantalla:** Título, emblema, nombre y docente.

**Digo:**

> Buenos días. Soy Andulfo Marmolejo, del paralelo B. Presento el primer avance de Seguridad Informática, dirigido al ingeniero Edwin Fernández. Tomé como caso de estudio a BRITEL, un proveedor de internet y televisión por cable. Explicaré el caso, el riesgo que considero prioritario y cómo tratarlo. Todo es un ejercicio académico: no son hallazgos sobre la empresa.

## 2. Lámina 3 · Contexto

**Tiempo:** 0:30 – 1:05 (35 s)

**En pantalla:** Dos columnas: datos públicos (verde) y datos generados (morado). Señalar primero una y luego la otra.

**Digo:**

> BRITEL es una empresa real que opera en la Amazonía ecuatoriana. En verde está lo que tomé de su sitio web: se estableció en 2016 en Pastaza, tiene cobertura en Pastaza, Napo y Orellana, y sucursales en Puyo y Tena. En morado está lo que generé para el ejercicio: los colaboradores, los abonados, la red, los controles, los riesgos y el presupuesto. No hice escaneos, pruebas ni conexiones a sus sistemas.

## 3. Lámina 4 · Punto de partida

**Tiempo:** 1:05 – 1:40 (35 s)

**En pantalla:** 12 controles existentes frente a 11 ausentes.

**Digo:**

> El escenario parte de una protección básica. Supuse doce controles existentes, como firewall, redes separadas, conexiones cifradas, respaldo en la nube y antivirus. También supuse once ausentes. Entre ellos, el segundo factor de autenticación, las alertas automáticas, las pruebas de restauración y el plan de respuesta a incidentes. Es decir, hay algo de prevención, pero faltan defensas para la identidad, la detección y la recuperación.

## 4. Lámina 5 · Activos críticos

**Tiempo:** 1:40 – 2:15 (35 s)

**En pantalla:** Gráfico de dona (19 activos) y tabla C, I, D.

**Digo:**

> Identifiqué diecinueve activos y los valoré según confidencialidad, integridad y disponibilidad, de uno a tres cada una. Nueve resultaron críticos. El más alto es el directorio de autenticación, con nueve puntos de nueve. Es el sistema que guarda las identidades y decide quién puede entrar. Si alguien lo controla, puede llegar a los demás sistemas. Por eso será el centro de esta exposición.

## 5. Lámina 6 · Arquitectura

**Tiempo:** 2:15 – 2:50 (35 s)

**En pantalla:** Diagrama: usuarios, internet, firewall, sede, servidores, fibra y bases de datos.

**Digo:**

> Esta es la arquitectura supuesta. Los abonados y los servicios en la nube se conectan por internet, y un firewall protege la entrada. Detrás están la sede y la sucursal, los servidores con el portal y el directorio, las bases de datos y la red de fibra. El recuadro rojo resume lo que falta. Sin segundo factor, una contraseña robada basta para entrar como si fuera un usuario legítimo.

## 6. Lámina 7 · Estándares

**Tiempo:** 2:50 – 3:25 (35 s)

**En pantalla:** Cuatro columnas de marcos; detenerse en la fila "En el caso".

**Digo:**

> Para sustentar las decisiones usé cuatro marcos. ISO 27001 indica cómo gestionar la seguridad y tratar los riesgos. ISO 27002 describe los controles; el 8.5 trata la autenticación segura. El marco del NIST define resultados, como tener usuarios autenticados. Y los controles CIS indican por dónde empezar, con múltiple factor en las aplicaciones expuestas. Los cuatro se complementan y respaldan el tratamiento que propondré.

## 7. Lámina 8 · Mapa de calor

**Tiempo:** 3:25 – 4:00 (35 s)

**En pantalla:** Matriz 5×5. Señalar la celda roja superior derecha (R01 y R05).

**Digo:**

> Evalué dieciocho riesgos multiplicando probabilidad por impacto, ambos de uno a cinco. Los valores son mi juicio como analista, no estadísticas. Obtuve cuatro críticos, nueve altos, cuatro moderados y uno bajo. El nivel máximo es veinte y lo comparten dos: el R01, robo de credenciales, y el R05, ransomware. Elegí el R01 porque afecta al acceso a todo y se reduce pronto, con poco dinero.

## 8. Lámina 9 · Riesgo prioritario: R01

**Tiempo:** 4:00 – 4:40 (40 s)

**En pantalla:** Cuatro riesgos críticos. Señalar solo la tarjeta R01 (arriba a la izquierda).

**Digo:**

> El riesgo prioritario es el R01: robo de credenciales por phishing. Imaginemos que un administrador recibe un correo falso, parecido a uno real, y escribe su contraseña en una página del atacante. Como no hay segundo factor, el atacante entra al directorio. La probabilidad es cuatro, porque podría ocurrir varias veces al año. El impacto es cinco, porque podría exponer datos, detener la operación y causar daño legal y económico. Cuatro por cinco da veinte: riesgo crítico.

## 9. Lámina 10 · Tratamiento y costo

**Tiempo:** 4:40 – 5:20 (40 s)

**En pantalla:** Barras de costos. Señalar la barra M01 Segundo factor (600).

**Digo:**

> La decisión es mitigar el riesgo con la medida M01: activar un segundo factor para administradores, correo, portal y acceso remoto. Así, además de la contraseña, se pide una segunda prueba de identidad. Su costo supuesto es de seiscientos dólares, con esfuerzo bajo. Descarté exigir cambios frecuentes de contraseña, porque eso no impide usar una que ya fue robada. El riesgo residual baja de veinte a diez: aún existe el phishing que capture el segundo factor, y por eso se capacita.

## 10. Lámina 11 · Hoja de ruta

**Tiempo:** 5:20 – 5:55 (35 s)

**En pantalla:** Línea de tiempo. Señalar la columna roja, 0–30 días.

**Digo:**

> El segundo factor se aplica en los primeros treinta días. Cubre administradores, correo, acceso remoto y portal. En ese mismo mes se da una charla sobre phishing. La etapa completa cuesta dos mil trescientos dólares, y el plan de seis meses, diez mil ochocientos, dentro de un presupuesto supuesto de doce mil. Luego se vuelve a evaluar el riesgo.

## 11. Lámina 12 · Conclusiones

**Tiempo:** 5:55 – 6:30 (35 s)

**En pantalla:** Cuatro tarjetas y la franja "Siguiente paso".

**Digo:**

> En conclusión, la identidad es lo primero que se debe proteger en este escenario. El robo de credenciales es un riesgo crítico que se puede reducir en un mes, con una medida de bajo costo y sustentada en estándares. Esto no elimina el riesgo, así que hay que capacitar y revisar. Antes de aplicar cualquier medida, BRITEL tendría que validar estos supuestos. Gracias por su atención.
