[⬅️ Volver al README Principal](../../README.md)

# Radiadores de Información (Information Radiators)

- **Proyecto:** EcoLogística - Optimizador de rutas sostenibles de última milla para DistriRápido S.A.C. | **Marco Ágil Utilizado:** Scrum dentro de un enfoque híbrido (fases predictivas de inicio, planificación y cierre); 4 sprints gestionados en Jira Software | **Versión:** 1.1.0

El burndown y el burnup corresponden a un solo sprint, el Sprint 4 (30/10 - 19/11/2026), que es el último y el de
mayor carga. Se construyeron día a día con la fecha en que Jira registra el cierre de cada historia y habilitador
(campo de resolución), sin estimar ni completar datos. El tablero Kanban y los informes de velocidad, de sprint y de
trabajo hecho son capturas reales de Jira.

- **1. Burndown Chart (Trabajo Restante):**

  ![Burndown del Sprint 4](evidencias/05-burndown-sprint-4.png)

  | Fecha | Ideal restante (SP) | Real restante (SP) | Registro en Jira |
  |---|--:|--:|---|
  | 30/10 (inicio) | 46,0 | 46 | Sprint iniciado con 36 SP comprometidos y 10 SP del Sprint 3 |
  | 06/11 | 30,7 | 46 | Sin cambios de estado |
  | 13/11 | 15,3 | 46 | Sin cambios de estado |
  | 19/11 (fin) | 3,1 | 2 | 10 ítems cerrados entre las 23:04 y las 23:05 (44 SP) |
  | 20/11 | 0,0 | 0 | ENB-007, evaluación de usabilidad, cerrada a las 16:11 (2 SP) |

  **Análisis de velocidad y tasa de finalización:** la tasa ideal era de 3,07 SP por día laborable (46 SP en 15 días).
  La línea real se queda plana en 46 SP durante todo el sprint y cae casi a cero el último día. El trabajo sí se hizo
  durante el sprint, como muestran los commits y las ejecuciones de GitHub Actions, pero el tablero no se actualizó a
  medida que avanzaba. El radiador, por eso, no sirvió para lo que debía: avisar del atraso cuando todavía se podía
  corregir. La velocidad final fue de 46 SP, frente a 22, 21 y 13 de los sprints anteriores.
- **2. Burnup Chart (Trabajo Completado y Cambios de Alcance):**

  ![Burnup del Sprint 4](evidencias/06-burnup-sprint-4.png)

  **Análisis de crecimiento de alcance vs. trabajo aceptado:** la línea de alcance se mantiene en 46 SP porque el
  cambio de alcance del sprint (campos del enunciado oficial, módulo de clientes, rol AUDITOR y bloqueo a los
  3 intentos) se absorbió dentro de las historias existentes sin re-estimar. Ese trabajo no aparece en el gráfico, pero
  sí en las horas: el sprint tomó 110 h en lugar de 80. El trabajo aceptado llega a 44 SP el 19/11 y a 46 SP el 20/11,
  un día después del fin del sprint. Dos lecciones: un burnup sin re-estimación esconde el crecimiento real del
  alcance, y un tablero que no se mueve a diario deja al burnup sin información hasta el final.
- **3. Task Board / Tablero Kanban:**

  ![Task Board](<../02 Planificación/evidencias/evidencia-4-tablero.png>)

  ![Tablero al cierre](<../02 Planificación/evidencias/evidencia-4-tablero-cierre.png>)

  ![Tablero de Jira del Sprint 4](evidencias/jira-04-tablero-sprint-4.jpg)

  **Análisis de flujo y cuellos de botella identificados:** el tablero del Sprint 4 tiene cuatro columnas: To Do,
  In Progress, In Review / QA y Done. Al cierre, las 50 tarjetas del sprint (historias, habilitadores, subtareas y
  defectos) están en Done. El cuello de botella real estuvo en la integración: el código esperaba a que CI, Tests y
  SonarCloud pasaran en verde, y en el Sprint 3 esa espera se convirtió en 19 hallazgos de calidad acumulados. Ese
  cuello se ve en el historial de GitHub Actions, no en el tablero, porque las tarjetas no se movieron a diario (ver
  la sección siguiente).

## Evidencia de los reportes de Jira

- **Informe de velocidad (sprints cerrados):**

  ![Velocidad en Jira](evidencias/jira-02-velocidad.jpg)

  Jira registra 22, 21 y 13 SP completados en los Sprints 1, 2 y 3, con un promedio de 18,67 SP. Coincide con lo
  reportado en las revisiones de cada sprint. El Sprint 4 no aparece porque al corte sigue activo en Jira.
- **Informe del Sprint 3:**

  ![Informe del Sprint 3](evidencias/jira-03-informe-sprint-3.jpg)

  Terminadas: US-009 (8 SP) y ENB-003 (5 SP). Sin completar: US-008 y US-010 (5 SP cada una), que pasaron al Sprint 4.
- **Gráfica de trabajo hecho del Sprint 4:**

  ![Trabajo hecho del Sprint 4](evidencias/jira-01-trabajo-hecho-sprint-4.jpg)

  Es la vista de Jira de los mismos datos del burndown y el burnup de la sección 1: las historias se agregaron al
  sprint y se marcaron como terminadas casi en el mismo momento (19 y 20/11), en lugar de avanzar día a día. La
  lección quedó registrada en el reporte de lecciones aprendidas: mover la tarjeta en el momento en que cambia de
  estado, para que el radiador muestre el atraso cuando todavía se puede corregir.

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
  [Sprint 4](<../03 Implementación/Sprint 4/02 Retrospectiva del Sprint V_1_1_0.md>).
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
| 1.1.0 | 04/12/2026 | Fernando Rodrigo Chaupis Espinoza | Observaciones de la sustentación final: burndown y burnup de un solo sprint (Sprint 4), día a día, con las fechas de cierre registradas en Jira |

[⬅️ Volver al README Principal](../../README.md)
