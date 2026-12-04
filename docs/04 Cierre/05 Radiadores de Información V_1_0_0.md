[⬅️ Volver al README Principal](../../README.md)

# Radiadores de Información (Information Radiators)

- **Proyecto:** EcoLogística - Optimizador de rutas sostenibles de última milla para DistriRápido S.A.C. | **Marco Ágil Utilizado:** Scrum dentro de un enfoque híbrido (fases predictivas de inicio, planificación y cierre); 4 sprints gestionados en Jira Software | **Versión:** 1.0.0

Los gráficos de burndown y burnup se construyeron con los story points de cada sprint registrados en Jira
([Artefactos Jira V_1_2_0](<../02 Planificación/02 Artefactos Jira V_1_2_0.md>), sección de sprints). El tablero
Kanban es la captura real del tablero de Jira.

- **1. Burndown Chart (Trabajo Restante):**

  ![Burndown Chart](evidencias/05-burndown.png)

  **Análisis de velocidad y tasa de finalización:** la tasa ideal era de 25,5 SP por sprint (102 SP en 4 sprints). Los
  Sprints 1 y 2 quemaron 22 y 21 SP, algo por debajo de la ideal pero exactamente lo comprometido. En el Sprint 3 la
  línea real se separa de la ideal: quedaron 46 SP cuando la ideal marcaba 25,5. El Sprint 4 quemó 46 SP y llevó el
  restante a 0 en la fecha planificada. La velocidad promedio (25,5 SP) coincide con la ideal, pero con una
  variabilidad alta (13 a 46 SP), que es justamente lo que el radiador mostró a tiempo.
- **2. Burnup Chart (Trabajo Completado y Cambios de Alcance):**

  ![Burnup Chart](evidencias/06-burnup.png)

  **Análisis de crecimiento de alcance vs. trabajo aceptado:** la línea de alcance se mantiene en 102 SP porque el
  cambio de alcance del Sprint 4 (campos del enunciado oficial, módulo de clientes, rol AUDITOR y bloqueo a los
  3 intentos) se absorbió dentro de las historias existentes sin re-estimar. Ese trabajo no aparece en el gráfico, pero
  sí en las horas: el Sprint 4 tomó 110 h en lugar de 80. La lección es que un burnup sin re-estimación esconde el
  crecimiento real del alcance.
- **3. Task Board / Tablero Kanban:**

  ![Task Board](<../02 Planificación/evidencias/evidencia-4-tablero.png>)

  ![Tablero al cierre](<../02 Planificación/evidencias/evidencia-4-tablero-cierre.png>)

  **Análisis de flujo y cuellos de botella identificados:** el tablero del Sprint 4 tiene cuatro columnas: To Do,
  In Progress, In Review / QA y Done. El cuello de botella estuvo en In Review / QA: las tarjetas esperaban a que CI,
  Tests y SonarCloud pasaran en verde, y en el Sprint 3 esa espera se convirtió en 19 hallazgos de calidad acumulados.
  Al cierre, las 50 tarjetas del sprint (historias, habilitadores, subtareas y defectos) están en Done.

## 4. Mood Chart (Estado de Ánimo del Equipo)

| Integrante / Rol | Sprint 1 | Sprint 2 | Sprint 3 | Sprint Final |
|---|:-:|:-:|:-:|:-:|
| Fernando Chaupis (Product Owner, Scrum Master y Developer) | 🙂 Bien | 🙂 Bien | 😐 Regular | 😫 → 🙂 Estresado al inicio, bien al cierre |
| Equipo (1 integrante) | 🙂 | 🙂 | 😐 | 😫 → 🙂 |

![Mood Chart](evidencias/08-mood-chart.png)

**Interpretación del clima laboral:**

- **Sprints 1 y 2:** terminaron exactamente lo comprometido y el ánimo fue estable.
- **Sprint 3:** bajó al quedar 10 SP sin terminar por los hallazgos de SonarQube.
- **Sprint 4:** el más pesado. 46 SP, el cambio de alcance y 30 h extra lo hicieron estresante.
- **Cierre:** el ánimo se recuperó cuando el SUS dio 84,5 y los usuarios validaron las mejoras.

El patrón coincide con el CPI: cuando las horas superan lo planificado, el ánimo baja. Es una señal de alerta temprana
para un equipo de una sola persona.

## 5. Tableros de Retrospectiva

- **Evidencia:**

  ![Retrospectiva](evidencias/07-tablero-retrospectivas.png)

  El tablero consolida las cuatro retrospectivas:
  [Sprint 1](<../03 Implementación/Sprint 1/04 Retrospectiva del Sprint V_1_1_0.md>),
  [Sprint 2](<../03 Implementación/Sprint 2/04 Retrospectiva del Sprint V_1_1_0.md>),
  [Sprint 3](<../03 Implementación/Sprint 03/02 Retrospectiva del Sprint V_1_1_0.md>) y
  [Sprint 4](<../03 Inplementación/Sprint 4/02 Retrospectiva del Sprint V_1_1_0.md>).
- **Lo que funcionó bien:**
  - CI desde el primer sprint, con una prueba automática por cada criterio de aceptación.
  - El motor de rutas como módulo puro.
  - Las dependencias bloqueadas por hash.
  - Medir el rendimiento y la usabilidad con datos reales.
- **Oportunidades de mejora:**
  - SonarQube activado tarde (19 hallazgos en el Sprint 3).
  - 10 SP arrastrados al Sprint 4.
  - Un cambio de alcance sin re-estimar.
  - La convocatoria al SUS y las cuentas de la nube preparadas al final.
- **Acciones implementadas:**
  - Una hora diaria de documentación (Sprint 1).
  - Subtareas de 8 h o menos (Sprint 2).
  - Pull Request con CI y SonarCloud en verde, y 20 % de la capacidad para deuda técnica (Sprint 3).
  - Acciones sobre procesos de planificación, alcance, validación con usuarios e integración (Sprint 4).

---

## Historial de control de cambios

| Versión | Fecha | Autor | Descripción |
|---|---|---|---|
| 1.0.0 | 04/12/2026 | Fernando Rodrigo Chaupis Espinoza | Radiadores de información del proyecto: burndown, burnup, tablero Kanban, mood chart y retrospectivas |

[⬅️ Volver al README Principal](../../README.md)
