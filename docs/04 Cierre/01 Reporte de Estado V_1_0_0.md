[⬅️ Volver al README Principal](../../README.md)

# Reporte de Estado del Proyecto (Status Report)

- **Proyecto:** EcoLogística - Optimizador de rutas sostenibles de última milla para DistriRápido S.A.C.
- **Fecha de Corte:** 04/12/2026 (periodo de cierre 20/11/2026 - 04/12/2026; periodo anterior: Sprint 4, 30/10/2026 - 19/11/2026)
- **Versión:** 1.0.0

## 1. Información de Alcance

- **Logros completados:** las 15 historias de usuario y los 7 habilitadores del backlog (102 de 102 story points) están
  en Done en Jira. La aplicación 1.1.0 está en producción ([ecologistica.vercel.app](https://ecologistica.vercel.app)
  con la API en Render) y en este periodo se cerraron la evaluación SUS (n = 5, puntaje 84,5, grado A+), las mejoras que
  surgieron de ella, las observaciones de la Inspección 05 y los 7 reportes de cierre.
- **Cambios al alcance (adiciones, eliminaciones o modificaciones):** sin historias nuevas en este periodo. Se
  modificaron dos documentos del Sprint 4 (revisión y retrospectiva, V_1_1_0) por las observaciones del docente. El
  único cambio de alcance del proyecto fue el del Sprint 4 (campos del enunciado oficial, módulo de clientes, rol
  AUDITOR y bloqueo a los 3 intentos), absorbido dentro de los 36 SP del sprint sin re-estimar.
- **Información de calidad (defectos o incidentes detectados):** 5 defectos registrados en Jira durante el Sprint 4
  (ECO-97 a ECO-101), todos corregidos. En el periodo de cierre: la puerta de calidad de SonarCloud quedó en rojo el
  20/11 por 7 observaciones del código nuevo y volvió a verde el mismo día
  ([cb9843f](https://github.com/FernandoR0/ecologistica/commit/cb9843f),
  [5ff6de8](https://github.com/FernandoR0/ecologistica/commit/5ff6de8)); y la revisión de flujos encontró un pedido
  cancelado que seguía en su ruta, corregido con la re-optimización al cancelar.

## 2. Información de Cronograma

- **Actividades/Hitos planificados pero no completados:** al corte falta el video del proyecto
  (`docs/05 Video proyecto`) y la sustentación, ambos del hito H8 del 04/12/2026. La segunda medición del SUS con
  nuevos planificadores no se realizó.
- **Causa raíz de las desviaciones:** la semana del 20/11 se dedicó a corregir los cuellos de botella del SUS y los
  flujos inconsistentes, trabajo que no estaba en la línea base del cierre (20 h planificadas, 35 h reales).
- **Impacto en próximos hitos o en la ruta crítica:** el video y la sustentación son la ruta crítica del cierre; SPI
  acumulado 0,98. No hay hitos posteriores al 04/12/2026.
- **Acciones correctivas o preventivas planificadas:** grabar el video con el guion de 5 minutos ya preparado
  (1 min de elevator pitch y 4 min de demostración) antes de la sustentación; dejar la segunda medición del SUS
  documentada como pendiente para una siguiente versión.

## 3. Información de Costos

- **Fondos ejecutados en este periodo:** USD 345,00 (35 h a la tarifa del cierre más USD 30 de internet y energía).
  Acumulado: USD 4 390,00 frente a un BAC de USD 4 004,00.
- **Causa raíz de la variación (mano de obra, materiales o estimaciones):** mano de obra. El Sprint 4 tomó 110 h en lugar
  de 80 h por el cambio de alcance y el cierre 35 h en lugar de 20 h. La infraestructura costó USD 64 menos de lo
  presupuestado porque se usaron los planes gratuitos de Render y Vercel y no se compró dominio.
- **Impacto en el presupuesto general o reserva de contingencia:** sobrecosto de USD 386,00 (9,6 % del BAC), cubierto
  por la reserva de contingencia (USD 480,48), de la que se usó el 80,3 %. CPI acumulado 0,89.
- **Acciones correctivas o preventivas planificadas:** limitar el trabajo restante a unas 10 horas para no superar el
  presupuesto total de USD 4 484,48 (detalle en el [reporte EVM](<03 Reporte de Análisis de Valor Ganado - EVM V_1_0_0.md>)).

## 4. Proyección (Look Ahead)

- **Logros/Entregables planificados para el próximo periodo:** video del proyecto en `docs/05 Video proyecto`,
  sustentación final (10 min de gestión y cierre y 10 min de demostración) y cierre del Sprint 4 en Jira.
- **Costos planificados para el próximo periodo:** USD 98,00 según la estimación hasta la conclusión (EAC = USD 4 488,00).

## 5. Riesgos, Incidentes y Comentarios

- **Nuevos riesgos identificados:** la base de datos de producción usa el plan gratuito de Render, que vence a los 30
  días de creada; para operar después del curso se requiere el plan Basic presupuestado (USD 6 al mes).
- **Nuevos incidentes (Issues) surgidos:** puerta de calidad de SonarCloud en rojo el 20/11 (resuelto el mismo día) y
  pedido cancelado que seguía dentro de su ruta (resuelto con la re-optimización al cancelar).
- **Comentarios relevantes:** la Inspección 05 obtuvo nota 19 (14 de 15 puntos de la rúbrica); las tres observaciones
  (historias en la revisión, acciones de proceso en la retrospectiva y explicación del código de los workflows) quedaron
  atendidas en la [revisión V_1_1_0](<../03 Implementación/Sprint 4/01 Revisión del Sprint V_1_1_0.md>) y la
  [retrospectiva V_1_1_0](<../03 Implementación/Sprint 4/02 Retrospectiva del Sprint V_1_1_0.md>).

---

## Historial de control de cambios

| Versión | Fecha | Autor | Descripción |
|---|---|---|---|
| 1.0.0 | 04/12/2026 | Fernando Rodrigo Chaupis Espinoza | Reporte de estado al cierre del proyecto |

[⬅️ Volver al README Principal](../../README.md)
