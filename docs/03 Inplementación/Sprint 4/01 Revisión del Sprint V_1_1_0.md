[← Volver al README Principal](../../../README.md)

# Revisión del sprint

**Nombre del Proyecto:** EcoLogística - Optimizador de rutas sostenibles de última milla para DistriRápido S.A.C.

**Líder del Proyecto:** Chaupis Espinoza, Fernando Rodrigo

## Historias de Usuario completadas en este Sprint

Sprint 4 (30/10/2026 - 19/11/2026). **Sprint Goal:** medir el impacto, liberar en producción y validar con usuarios:
indicadores, reportes, modo conductor, Green IT, E2E, SUS y despliegue continuo. Incremento revisado: aplicación 1.1.0,
integrada por [FernandoR0/ecologistica#20](https://github.com/FernandoR0/ecologistica/pull/20).

Definition of Done aplicada: criterios Gherkin cubiertos por pruebas automáticas, cobertura ≥ 80 %, Quality Gate
PASSED, 0 violaciones WCAG 2.1 AA, Pull Request con CI en verde y documentación de la API en `/docs`.

Las siete historias de usuario comprometidas se terminaron al 100 %: las cinco planificadas para este sprint y las dos
que quedaron incompletas en el Sprint 3.

| Código | Título | Criterios de aceptación verificados | Pull Request / commit de cierre | Estado |
|---|---|---|---|---|
| US-008 | Respetar jornada y descansos del conductor (pasó del Sprint 3) | Ruta de más de 4 h con 60 min de descanso y llegadas recalculadas | [fabf1ca](https://github.com/FernandoR0/ecologistica/commit/fabf1ca) | Done |
| US-010 | Aplicar restricciones locales de circulación (pasó del Sprint 3) | Pedidos del Centro solo para vehículos permitidos; regla de placa del día; tramos por zonas de riesgo penalizados | [fabf1ca](https://github.com/FernandoR0/ecologistica/commit/fabf1ca) | Done |
| US-011 | Consultar el dashboard de sostenibilidad | Seis indicadores (km, CO₂, combustible ahorrado en L y S/, ventanas, ahorro frente a la ruta secuencial, árboles) y la frase de ahorro con el monto del día ("Has ahorrado S/ 8.22 en combustible hoy" en producción el 20/11/2026); sin rutas muestra "Aún no hay rutas planificadas" | [af5e453](https://github.com/FernandoR0/ecologistica/commit/af5e453) · [fabf1ca](https://github.com/FernandoR0/ecologistica/commit/fabf1ca) · [#20](https://github.com/FernandoR0/ecologistica/pull/20) | Done |
| US-012 | Descargar el reporte de sostenibilidad | PDF con emisiones por ruta, costo del ciclo de vida (combustible, mantenimiento S/ 1,20/km, depreciación 20 %, seguros), créditos de carbono y meta de cero neto; rango inválido responde 422 | [fabf1ca](https://github.com/FernandoR0/ecologistica/commit/fabf1ca) · [#20](https://github.com/FernandoR0/ecologistica/pull/20) | Done |
| US-013 | Planificar la compensación de carbono | CO₂ pendiente, árboles necesarios y costo de bonos; el registro de reforestación descuenta el pendiente; CO₂ ≤ 0 rechazado | [af5e453](https://github.com/FernandoR0/ecologistica/commit/af5e453) · [fabf1ca](https://github.com/FernandoR0/ecologistica/commit/fabf1ca) | Done |
| US-014 | Consultar mi ruta en modo conductor | El conductor ve su siguiente entrega con dirección, referencia, hora y alerta de tráfico; "Entregado" marca la parada, confirma la hora (con foto opcional) y resalta la siguiente | [80e4054](https://github.com/FernandoR0/ecologistica/commit/80e4054) · [8c5561d](https://github.com/FernandoR0/ecologistica/commit/8c5561d) · [#20](https://github.com/FernandoR0/ecologistica/pull/20) | Done |
| US-015 | Administrar usuarios, parámetros y auditoría | Cambios de parámetros aplicados al siguiente plan y auditados; el auditor exporta la bitácora en CSV; el ADMIN no puede desactivarse (409) | [af5e453](https://github.com/FernandoR0/ecologistica/commit/af5e453) · [fabf1ca](https://github.com/FernandoR0/ecologistica/commit/fabf1ca) | Done |

## Historias de Usuario no terminadas

| Código | Título | Sprint de origen | Estado | Tratamiento |
|---|---|---|---|---|
| — | Ninguna historia comprometida en el Sprint 4 quedó sin terminar | — | — | US-008 y US-010, que no se terminaron en el Sprint 3, se completaron en este sprint (primeras filas de la tabla anterior) |

Lo que quedó fuera del alcance de las historias, como el tráfico en tiempo real, se detalla en [Pendientes](#pendientes).

**Cambio de alcance aprobado en el sprint:** al contrastar el backlog con el enunciado oficial del caso se
incorporaron los campos que faltaban (volumen, año y factor de emisión del vehículo; categoría de licencia,
experiencia y disponibilidad del conductor; prioridad express/estándar/económico y tipo de producto del pedido), el
módulo de clientes como entidad propia, el rol AUDITOR y el bloqueo a los 3 intentos. Los 13 documentos de inicio y
los de planificación afectados pasaron a la versión 1.1.0 (la base de datos a 1.2.0) con su historial de cambios; el
detalle está en el [índice de documentación](<../../00 Índice de documentación.md>).

## Demostración del trabajo completado

Demostración a los stakeholders de las funcionalidades implementadas.

| Momento | Funcionalidad exhibida | Entorno | Evidencia |
|---|---|---|---|
| 1 | US-010: pedidos del Centro asignados solo a vehículos permitidos y tramos por zonas de riesgo penalizados en el plan con Búsqueda Tabú | Producción ([ecologistica.vercel.app](https://ecologistica.vercel.app)) | Caso 11 del [análisis Playwright](<03 Analisis PlayWrigth V_1_0_0.md>) y captura de rutas |
| 2 | US-008: ruta de más de 4 h con el descanso de 60 min y las llegadas recalculadas en el mapa | Producción | Caso 11 y [reporte HTML](evidencias/local-20261119/reporte-html.png) |
| 3 | US-011: dashboard con los seis indicadores y la frase de ahorro del día | Producción | Caso 13 y captura del dashboard |
| 4 | US-012: descarga del reporte PDF con emisiones por ruta y costo del ciclo de vida | Producción | Caso 13 y captura de sostenibilidad |
| 5 | US-013: plan de compensación (árboles y bonos) y registro de reforestación | Producción | Caso 13 y captura de sostenibilidad |
| 6 | US-014: modo conductor en celular, siguiente entrega, "Entregado" con hora y foto, y avance de la ruta | Producción | Caso 14 y captura del modo conductor |
| 7 | US-015: cambio de parámetros auditado y exportación de la bitácora en CSV con el rol AUDITOR | Producción | Captura de administración del auditor |

Los casos citados se ejecutaron con Playwright sobre el build de producción con la API real; las capturas siguientes
se tomaron en producción el 20/11/2026.

**Evidencia en producción (20/11/2026).** Capturas tomadas con Playwright en https://ecologistica.vercel.app con los
usuarios de demostración de cada rol:

| Dashboard con la frase de ahorro (planificador) | Clientes con horario, referencia y restricciones |
|---|---|
| ![Dashboard en producción](evidencias/demo-produccion-20261120/02-dashboard.png) | ![Clientes en producción](evidencias/demo-produccion-20261120/03-clientes.png) |
| **Rutas: mapa con congestión por tramo, zonas y descanso de 60 min** | **Reporte de sostenibilidad, costo del ciclo de vida y compensación** |
| ![Rutas en producción](evidencias/demo-produccion-20261120/05-rutas-mapa.png) | ![Sostenibilidad en producción](evidencias/demo-produccion-20261120/06-sostenibilidad.png) |
| **Administración con el rol AUDITOR (solo consulta y CSV)** | **Modo conductor en celular** |
| ![Administración del auditor](evidencias/demo-produccion-20261120/07-administracion-auditor.png) | ![Modo conductor](evidencias/demo-produccion-20261120/08-modo-conductor.png) |

Otras capturas: [acceso](evidencias/demo-produccion-20261120/01-acceso.png) ·
[pedidos](evidencias/demo-produccion-20261120/04-pedidos.png).

**Retroalimentación.** La demostración formal ante el docente, en el rol de cliente, fue la Inspección 05
(20/11/2026). Sus observaciones fueron tres: la revisión debe separar las historias de usuario terminadas al 100 % de
las no terminadas y no listar historias técnicas; las acciones de la retrospectiva deben referirse a procesos que se
pueden mejorar; y los workflows de GitHub Actions deben demostrarse o explicarse en su código. Las dos primeras se
aplicaron en la versión 1.1.0 de este documento y de la retrospectiva; la tercera se atiende en la presentación final
con el recorrido de `ci.yml`, `tests.yml` y `deploy-production.yml`. Las observaciones obtenidas durante el
sprint al ejecutar la aplicación desplegada fueron cuatro hallazgos (mensajes técnicos ante caídas de red, contraste
de la leyenda del mapa, servidor de pruebas en IPv6 y un selector ambiguo), corregidos y documentados en la sección 6
del [análisis Playwright](<03 Analisis PlayWrigth V_1_0_0.md>). La validación con usuarios finales fue la encuesta SUS
del 20/11/2026: cinco participantes usaron la aplicación en producción (tres como planificadores en PC y celular y dos
repartidores en el modo conductor) y el puntaje global fue 84,5 (A+). Sus observaciones se convirtieron en mejoras
publicadas el mismo día: mapa con pin y buscador de direcciones en lugar de coordenadas, código de pedido automático,
confirmación de entrega con avance y foto, límite de la flota y formato de hora visibles en los formularios
([04 Usabilidad](<04 Usabilidad V_1_0_0.md>), sección 4.3). La revisión de punta a punta de los flujos, hecha al
comparar con otras implementaciones del caso, agregó la cancelación de pedidos con re-optimización, la regeneración de
rutas sin duplicar vehículos, la fecha de Huancayo en el servidor y el modo conductor sin conexión (RNF-06 del caso).

## Pendientes

| Ítem | Estado | Justificación y tratamiento |
|---|---|---|
| Segunda aplicación del SUS al perfil Planificador | Pendiente | Las mejoras 5 y 6 de [04 Usabilidad](<04 Usabilidad V_1_0_0.md>) se publicaron después de la sesión de P4 y P5; no se volvió a medir antes del cierre (04/12/2026) y queda para una siguiente versión. |
| Íconos SVG en lugar de emojis y aviso de espacio sin conexión | Deuda técnica | Mejoras propuestas en la evaluación de usabilidad (sección 4.4); se registran en el backlog de Jira. |
| Tráfico en tiempo real (Waze for Cities / Google Maps) | Deuda técnica | Requiere convenio o pago; se usa un perfil horario de hora punta (RN-011). Se mantiene en el backlog para una versión futura. |
| Límites distritales simplificados | Deuda técnica | Polígonos de OpenStreetMap simplificados para el mapa; suficientes para la visualización, no para cálculos catastrales. |
| Arranque en frío del plan gratuito de la API | Deuda técnica | La primera petición tras inactividad tarda más; el monitoreo cada 6 horas y la verificación posterior al despliegue despiertan la API. |

---

## Historial de control de cambios

| Versión | Fecha | Autor | Descripción |
|---|---|---|---|
| 1.0.0 | 20/11/2026 | Fernando Rodrigo Chaupis Espinoza | Revisión del Sprint 4 con la demostración en producción, sus evidencias y la validación con 5 usuarios (ENB-007) |
| 1.1.0 | 04/12/2026 | Fernando Rodrigo Chaupis Espinoza | Observaciones de la Inspección 05: historias de usuario terminadas y no terminadas por separado, sin historias técnicas, y demostración por historia |

[← Volver al README Principal](../../../README.md)
