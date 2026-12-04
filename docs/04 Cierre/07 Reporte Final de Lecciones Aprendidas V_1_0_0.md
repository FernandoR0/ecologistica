[⬅️ Volver al README Principal](../../README.md)

# Reporte Final de Lecciones Aprendidas (Final Lessons Learned Report)

- **Proyecto:** EcoLogística - Optimizador de rutas sostenibles de última milla para DistriRápido S.A.C. | **Fecha de Reunión de Cierre:** 04/12/2026 | **Versión:** 1.0.0

Fuentes: las retrospectivas de los cuatro sprints, los registros de impedimentos, el
[reporte de variación](<02 Reporte de Variación V_1_0_0.md>), el [reporte EVM](<03 Reporte de Análisis de Valor Ganado - EVM V_1_0_0.md>)
y la retroalimentación del docente en la Inspección 05.

## 1. Matriz Consolidada de Aprendizajes

| Categoría de Gestión | Prácticas Efectivas (Qué mantener) | Oportunidades de Mejora (Qué evitar/ajustar) | Recomendación para Futuros Equipos |
|---|---|---|---|
| Desempeño del Equipo (Dinámica ágil y general) | Sprint Goal claro en cada sprint. Commits pequeños con Conventional Commits, fáciles de enlazar desde la revisión. | Con un solo integrante, el Scrum Master no tiene a quién frenar: el Sprint 4 tomó 110 h de las 80 planificadas y el ánimo cayó a 😫. En el Sprint 4 el tablero de Jira se actualizó en bloque al final (19 y 20/11), así que sus gráficos no mostraron el avance diario. | Medir horas reales por sprint desde el día uno y usar el mood chart como alerta: si dos días seguidos sale 😫, re-negociar el alcance del sprint. Mover cada tarjeta en el momento en que cambia de estado y revisar el burndown de Jira en cada daily. |
| Evolución y Control del Alcance (Predictivo vs. Adaptativo) | Alcance base fijo en el Acta (RF-001 a RF-012) y alcance detallado adaptativo en el backlog. El cambio del Sprint 4 se registró con nuevas versiones de 13 documentos. | El cambio de alcance se absorbió sin re-estimar en Jira: el burnup siguió en 102 SP mientras el trabajo real crecía. | Todo cambio entra como ítem nuevo con su estimación antes de comprometerlo; contrastar el backlog con el enunciado oficial en la planificación del primer sprint, no del último. |
| Desempeño e Integración del Cronograma Híbrido | Hitos predictivos (H1 a H8) alineados con las inspecciones del curso y sprints dentro de ellos. 6 de 8 hitos sin variación. | El Sprint 3 dejó 10 SP y el Sprint 4 cargó 46 SP. La encuesta SUS y la documentación del H7 se terminaron un día tarde. | Poner las actividades con dependencia externa (usuarios, cuentas en la nube) en la primera mitad del sprint, y dejar al menos dos días de holgura antes de cada hito. |
| Gestión del Presupuesto y Costos | Línea base por periodo en el presupuesto, que permitió calcular el EVM sin reconstruir datos. Reserva de contingencia del 12 % justificada por RSK-01 y RSK-03. | El costo real se registró al final y por periodo, no por semana; el sobrecosto (CPI 0,89) se vio tarde. | Registrar las horas cada semana y revisar el CPI en cada retrospectiva; si baja de 0,95, decidir entre recortar alcance o usar la reserva, de forma explícita. |
| Técnicas de Estimación (Velocidad, duración, recursos) | Estimación relativa en story points (serie de Fibonacci) y subtareas de 8 h o menos (acción del Sprint 2). La velocidad promedio (25,5 SP) coincidió con la tasa ideal. | La variabilidad fue alta (13 a 46 SP por sprint). Las historias de calidad (ENB) se subestimaron frente a la deuda real de SonarQube. | Planificar con la velocidad de los últimos sprints y no con la ideal, y reservar el 20 % de la capacidad para deuda técnica y hallazgos de calidad. |
| Procesos de Aseguramiento de Calidad | Una prueba automática por cada criterio Gherkin. CI desde el Sprint 1. Dependencias por hash. E2E en 3 navegadores. Monitoreo de producción cada 6 horas. Resultado: cobertura de 95 % y 99 %. | SonarQube se activó tarde (19 hallazgos en el Sprint 3) y la puerta de calidad se puso en rojo el 20/11 por cambios subidos directo a `main`. Las pruebas por pantalla no vieron flujos inconsistentes. | Activar el análisis estático en el primer commit, proteger `main` para que solo entre por Pull Request en verde e incluir en la Definition of Done la revisión de flujos de punta a punta. |
| Involucramiento de Interesados (Stakeholders) | Prueba con usuarios reales en producción: sus observaciones se convirtieron en 6 mejoras el mismo día y el SUS llegó a 84,5. Retroalimentación del docente aplicada en versiones nuevas de los documentos. | La convocatoria al SUS empezó tarde y no quedó tiempo para medir el efecto de las últimas mejoras con nuevos planificadores (78,3 frente a 93,8 de los conductores). | Hacer una primera sesión con usuarios a mitad del proyecto, con al menos una persona de cada perfil, y una segunda después de aplicar las mejoras. |
| Gestión de Riesgos, Incidentes e Impedimentos | Registro de riesgos con probabilidad × impacto y respuesta por riesgo. RSK-01 se evitó con la prueba de carga en el pipeline. Incidentes resueltos el mismo día. | RSK-03 (capacidad de una persona) y RSK-07 (cambio de alcance) se materializaron como se había previsto, pero la respuesta fue reactiva. No se registraron impedimentos en los Sprints 3 y 4, aunque hubo bloqueos reales (hallazgos de Sonar y cuentas en la nube). | Revisar los riesgos High en cada planificación y activar su respuesta preventiva antes de que se materialicen. Registrar como impedimento todo lo que detenga una historia más de un día. |

## 2. Conclusiones de la Retrospectiva de Cierre

**Resultado.** El proyecto entregó todo el alcance comprometido: 102 de 102 SP y los 12 requisitos funcionales. La
aplicación está en producción, la validaron usuarios reales con un SUS de 84,5 y la calidad quedó medida y automatizada.

**Costo.** El precio fue un 9,6 % de sobrecosto, cubierto por la reserva. La causa principal no es técnica, sino de
proceso: el alcance creció sin re-estimarse y la calidad se aseguró tarde en el Sprint 3, lo que obligó a recuperar
con horas extra.

**Prácticas a mantener.**

- Automatizar todo lo que se pueda verificar: pruebas, despliegue y monitoreo.
- Medir con datos reales.
- Validar con personas, no solo con robots.

**Prácticas a cambiar.**

- Estimar cada cambio antes de aceptarlo.
- Analizar la calidad desde el primer commit.
- Llevar a los usuarios a la mitad del proyecto y no al final.
- Registrar las horas cada semana, para que el EVM sea una herramienta de decisión y no un informe de cierre.

---

## Historial de control de cambios

| Versión | Fecha | Autor | Descripción |
|---|---|---|---|
| 1.0.0 | 04/12/2026 | Fernando Rodrigo Chaupis Espinoza | Lecciones aprendidas consolidadas de los 4 sprints y del cierre |

[⬅️ Volver al README Principal](../../README.md)
