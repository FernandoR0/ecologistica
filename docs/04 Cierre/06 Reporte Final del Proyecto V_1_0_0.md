[⬅️ Volver al README Principal](../../README.md)

# Reporte Final del Proyecto (Final Project Report)

- **Proyecto:** EcoLogística - Optimizador de rutas sostenibles de última milla para DistriRápido S.A.C. | **Fecha de Cierre:** 04/12/2026 | **Versión:** 1.0.0

## 1. Descripción General del Proyecto

DistriRápido S.A.C. hace más de 250 entregas diarias en Huancayo, El Tambo y Chilca con 15 camionetas, mayormente
diésel, y arma sus rutas a mano. El 35 % de sus costos se va en combustible y mantenimiento, la flota emite cerca de
3,5 t de CO₂ al mes y el 22 % de las entregas llega fuera de la ventana acordada
([Acta de constitución V_1_1_0](<../01 Inicio/02. Acta de constitución V_1_1_0.md>)).

EcoLogística es la plataforma web que resuelve ese problema:

- **Motor de rutas:** problema VRPTW + Green VRP, resuelto con Búsqueda Tabú (Google OR-Tools).
- **Rutas realistas:** considera la congestión en horas punta, las zonas restringidas del Centro, la regla de placa y
  los descansos del conductor.
- **Herramientas para cada rol:** dashboard de sostenibilidad, reporte PDF con el costo del ciclo de vida,
  re-optimización ante incidentes, plan de compensación de carbono y un modo conductor que funciona sin conexión.
- **Construcción:**
  - Backend en FastAPI y PostgreSQL; frontend en React.
  - Desplegado en Vercel y Render con despliegue continuo desde GitHub Actions.
  - Gestionado con un enfoque híbrido: fases predictivas de inicio, planificación y cierre, y 4 sprints de Scrum en
    Jira.
  - Un solo integrante en todos los roles, del 02/09/2026 al 04/12/2026.

## 2. Resumen de Desempeño

- **2.1 Alcance (Predictivo y Adaptativo):**
  - **Objetivos y criterios de éxito:**
    - OBJ-01: ≥ 90 % de los requisitos funcionales RF-001 a RF-012 implementados.
    - OBJ-02: ≥ 20 % menos km frente a la ruta secuencial.
    - OBJ-03: ≥ 15 % menos CO₂.
    - OBJ-04: ≥ 95 % de entregas dentro de su ventana.
    - Lado adaptativo: terminar los 102 SP del backlog.
  - **Evidencia de cumplimiento:**
    - **Predictivo:** los 13 documentos de inicio, los 4 artefactos de planificación y los 7 reportes de cierre están
      en el repositorio.
    - **Adaptativo:** 15 de 15 historias y 7 de 7 habilitadores en Done (102 de 102 SP). Los 12 requisitos funcionales
      están implementados (100 % frente a la meta de 90 %).
    - **Datos de demostración:** −49,7 % de km y −57 % de CO₂ frente a la ruta sin optimizar.
    - **Ventanas de entrega:** son una restricción del motor (VRPTW). Un pedido que no cabe en su ventana queda como no
      asignado en vez de llegar tarde. El cumplimiento en campo no se midió, porque no hubo operación real con
      DistriRápido.
  - **Variaciones, causas y su impacto:** al revisar el enunciado oficial en el Sprint 4 entraron, sin re-estimar:
    - campos nuevos en vehículos, conductores y pedidos;
    - el módulo de clientes;
    - el rol AUDITOR;
    - el bloqueo a los 3 intentos.

    El impacto fue de +30 h en el Sprint 4 y 13 documentos versionados a 1.1.0. Después del SUS se agregaron mejoras de
    usabilidad (mapa con pin, buscador de direcciones, código automático y foto de entrega) dentro de las mismas
    historias.
- **2.2 Calidad:**
  - **Requisitos y criterios de aceptación:** Definition of Done con:
    - cada criterio Gherkin cubierto por una prueba automática;
    - cobertura ≥ 80 %;
    - Quality Gate aprobado;
    - 0 violaciones WCAG 2.1 AA;
    - motor ≤ 45 s para 150 pedidos y 15 vehículos;
    - SUS ≥ 68.
  - **Resultados de verificación y validación:**
    - **Verificación:**
      - 76 pruebas de backend (cobertura 95 %), 105 de frontend (99 %) y 84 E2E en Chromium, Firefox y WebKit.
      - Quality Gate de SonarCloud en verde y 0 violaciones WCAG.
      - Motor: 150/15 resuelto en 30 s.
    - **Validación:** cinco usuarios reales en producción (tres planificadores y dos repartidores) dieron un SUS de
      84,5, grado A+ ([04 Usabilidad](<../03 Inplementación/Sprint 4/04 Usabilidad V_1_0_0.md>)).
  - **Requisitos eximidos o variaciones:**
    - **Tráfico en tiempo real:** queda fuera del alcance; requiere convenio con Waze o Google y se reemplazó por un
      perfil horario de hora punta.
    - **p95 de la API en producción:** 751-861 ms, sobre la meta de 500 ms, por el plan gratuito en Oregón. La mediana
      (344-359 ms) sí cumple.
    - **Segunda medición del SUS:** no se realizó.
- **2.3 Cronograma**

| Hito / Entrega | Enfoque | Fecha Planificada | Fecha Real | Variación / Impacto |
|---|---|---|---|---|
| H1 - Inicio y arquitectura (13 documentos) | Predictivo | 11/09/2026 | 11/09/2026 | Sin variación |
| H2 - Planificación (Jira, riesgos, presupuesto) | Predictivo | 15/09/2026 | 15/09/2026 | Sin variación |
| H3 - Sprint 1 (22 SP) | Adaptativo | 15/09/2026 | 15/09/2026 | Sin variación |
| H4 - Sprint 2 (21 SP, motor ≤ 45 s) | Adaptativo | 29/09/2026 | 29/09/2026 | Sin variación |
| H5 - Sprint 3 (23 SP) | Adaptativo | 29/10/2026 | 29/10/2026 con 13 SP | 10 SP pasaron al Sprint 4; SPI acumulado 0,88 |
| H6 - Inspección 04 (Green IT) | Predictivo | 13/11/2026 | 13/11/2026 | Sin variación |
| H7 - Sprint 4 (36 SP + 10 arrastrados) | Adaptativo | 19/11/2026 | 20/11/2026 | +1 día (SUS y documentación el día de la inspección) |
| H8 - Cierre (7 reportes, video, sustentación) | Predictivo | 04/12/2026 | 04/12/2026 | Reportes listos; video y sustentación el mismo día del corte |

- **2.4 Costo:**
  - **Presupuesto aprobado (y rango de tolerancia):** BAC USD 4 004,00 más una reserva de contingencia de 12 %
    (USD 480,48): presupuesto total de USD 4 484,48. Tolerancia: CPI ≥ 0,95 (OBJ-06).
  - **Costo final real del proyecto:** USD 4 390,00 al corte, con un EAC de USD 4 488,00 al terminar el video y la
    sustentación ([reporte EVM](<03 Reporte de Análisis de Valor Ganado - EVM V_1_0_0.md>)).
  - **Análisis de variaciones e impacto:** +USD 386,00 (+9,6 %) por 45 h más de trabajo, compensadas en parte con
    USD 64 de infraestructura que no se gastó. El costo quedó dentro del presupuesto total, pero el CPI de 0,89 no
    cumple la tolerancia de 0,95, así que OBJ-06 se cumple a medias.

## 3. Resumen de Riesgos, Incidentes e Impedimentos

| ID / Descripción | Tipo (Riesgo/Incidente/Impedimento) | Impacto Real | Respuesta Aplicada |
|---|---|---|---|
| RSK-01 Motor sin solución en 45 s para 150 pedidos | Riesgo (no se materializó) | Ninguno: 150/15 en 30 s | Prueba de carga en el pipeline desde el Sprint 2 (ENB-002) |
| RSK-03 Un solo integrante no cubre todos los roles | Riesgo (se materializó) | 10 SP arrastrados en el Sprint 3; +45 h en el Sprint 4 y el cierre | Contingencia: mover historias al siguiente sprint y usar la reserva en horas extra (80,3 % usada) |
| RSK-07 Cambio de alcance tras las inspecciones | Riesgo (se materializó) | Campos y módulos del enunciado oficial en el Sprint 4; 13 documentos versionados | Cambio registrado con nuevas versiones y re-priorización en Jira |
| RSK-04 Límites de los servicios gratuitos | Riesgo (se materializó parcialmente) | Arranque en frío de la API y p95 > 500 ms en producción | Monitoreo cada 6 horas y despertar la API antes de las demostraciones |
| RSK-08 Usuarios del SUS no disponibles a tiempo | Riesgo (se materializó) | La encuesta se hizo el día de la inspección | Encuesta dentro de la aplicación desplegada; n = 5 alcanzado |
| Hallazgos de SonarQube acumulados (Sprint 3) | Incidente | 19 hallazgos que consumieron el tiempo de US-010 | Corrección y análisis en cada Pull Request desde el Sprint 4 |
| Puerta de calidad de SonarCloud en rojo (20/11) | Incidente | 7 observaciones en el código nuevo | Corregido el mismo día (cb9843f, 5ff6de8) |
| Pedido cancelado que seguía en su ruta | Incidente | Estado inconsistente visto por un usuario durante la prueba | La cancelación re-optimiza la ruta; prueba automática agregada |
| Impedimentos registrados en los Sprints 1 y 2 | Impedimento | Ninguno registrado | Revisión en cada retrospectiva |

## 4. Evaluación del Éxito y Cierre

- **Satisfacción de los interesados (Stakeholders):**
  - **Usuarios finales:** SUS de 84,5 (A+, umbral 68). Los planificadores dieron 78,3 y los repartidores 93,8.
    Varias de sus observaciones se convirtieron en mejoras publicadas el mismo día.
  - **Docente (en el rol de cliente):** la Inspección 05 obtuvo nota 19 (14 de 15 puntos de la rúbrica) y sus tres
    observaciones quedaron atendidas.
  - **DistriRápido:** es un caso académico, sin aceptación formal de una empresa real.
- **Satisfacción y reconocimiento del equipo:** el mood chart pasó de 🙂 en los Sprints 1 y 2 a 😐 en el Sprint 3 y a
  😫 en el Sprint 4, y se recuperó a 🙂 al cierre con la validación de los usuarios
  ([radiadores](<05 Radiadores de Información V_1_0_0.md>)).
- **Transición operativa y cierre administrativo:**
  - **Operación:** la aplicación queda en producción en
    [ecologistica.vercel.app](https://ecologistica.vercel.app), con la API en Render y monitoreo automático cada
    6 horas.
  - **Documentación de soporte:**
    - [manual de usuario](<../06 Anexos/Manual de usuario V_1_2_0.md>);
    - guía de instalación y despliegue en el [README](../../README.md);
    - documentación de la API en `/docs`.
  - **Riesgo para la operación:** la base de datos usa el plan gratuito de Render, que vence a los 30 días. Para operar
    después del curso hay que pasar al plan Basic presupuestado (USD 6 al mes).
  - **Cierre administrativo:**
    - las 50 tarjetas del Sprint 4 están en Done en Jira;
    - los 7 reportes de cierre están en esta carpeta;
    - las lecciones aprendidas están en el
      [reporte final de lecciones](<07 Reporte Final de Lecciones Aprendidas V_1_0_0.md>).

---

## Historial de control de cambios

| Versión | Fecha | Autor | Descripción |
|---|---|---|---|
| 1.0.0 | 04/12/2026 | Fernando Rodrigo Chaupis Espinoza | Reporte final del proyecto al cierre |

[⬅️ Volver al README Principal](../../README.md)
