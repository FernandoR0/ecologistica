[⬅️ Volver al README Principal](../../README.md)

# Reporte de Variación (Variance Report)

- **Proyecto:** EcoLogística - Optimizador de rutas sostenibles de última milla para DistriRápido S.A.C. | **Periodo Reportado:** 02/09/2026 - 04/12/2026 (proyecto completo, con detalle del Sprint 3, el Sprint 4 y el cierre) | **Fecha de Corte:** 04/12/2026 | **Versión:** 1.1.0

Línea base: [Presupuesto del proyecto V_1_1_0](<../02 Planificación/04 Presupuesto del proyecto V_1_1_0.md>) y
[Cronograma de sprints V_1_1_0](<../02 Planificación/05 Cronograma de sprints V_1_1_0.md>). Los valores en USD se
calculan en el [reporte EVM](<03 Reporte de Análisis de Valor Ganado - EVM V_1_0_0.md>).

## Tabla comparativa: planificado frente a real

Resumen de las diferencias al corte (04/12/2026). Todos los valores reales salen de Jira, del repositorio y de las
horas registradas por sprint.

| Dimensión | Indicador | Planificado | Real | Diferencia |
|---|---|--:|--:|--:|
| Cronograma | Story points del backlog terminados | 102 | 102 | 0 |
| Cronograma | Story points terminados en el Sprint 3 | 23 | 13 | −10 |
| Cronograma | Story points terminados en el Sprint 4 | 36 | 46 | +10 |
| Cronograma | Hitos cumplidos en la fecha planificada | 8 | 6 | −2 |
| Cronograma | Cierre del H7 (Sprint 4, SUS y documentación) | 19/11/2026 | 20/11/2026 | +1 día |
| Cronograma | Valor ganado acumulado (EV frente a PV) | USD 4 004,00 | USD 3 918,40 | −USD 85,60 (SPI 0,98) |
| Costo | Horas de trabajo | 360 h | 405 h | +45 h (+12,5 %) |
| Costo | Recursos humanos | USD 3 820,00 | USD 4 270,00 | +USD 450,00 |
| Costo | Infraestructura | USD 184,00 | USD 120,00 | −USD 64,00 |
| Costo | Costo total (AC frente a BAC) | USD 4 004,00 | USD 4 390,00 | +USD 386,00 (+9,6 %) |
| Costo | Reserva de contingencia usada | USD 0,00 | USD 386,00 | 80,3 % de USD 480,48 |
| Calidad | Cobertura de pruebas del backend | ≥ 80 % | 95 % | +15 puntos |
| Calidad | Cobertura de pruebas del frontend | ≥ 80 % | 99 % | +19 puntos |
| Calidad | Violaciones WCAG 2.1 AA | 0 | 0 | 0 |
| Calidad | Puntaje SUS | ≥ 68 | 84,5 | +16,5 |
| Calidad | Motor con 150 pedidos y 15 vehículos | ≤ 45 s | 30 s | −15 s |
| Calidad | p95 de la API en producción | < 500 ms | 751 - 861 ms | +251 a +361 ms |
| Calidad | Defectos abiertos al cierre | 0 | 0 (5 defectos en Jira, la puerta de calidad del 20/11 y 4 flujos inconsistentes, todos corregidos) | 0 |

## Avance registrado por periodo

Cómo se fue abriendo la diferencia a lo largo del proyecto. Cada fila es el resultado al terminar ese periodo.

| Periodo | SP plan | SP real | Dif. SP | Horas plan | Horas real | Dif. h | PV (USD) | EV (USD) | AC (USD) | SV (USD) | CV (USD) | SPI acum. | CPI acum. |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|:-:|:-:|
| Inicio y planificación (al 15/09) | - | - | - | 60 | 60 | 0 | 692,00 | 692,00 | 680,00 | 0,00 | +12,00 | 1,00 | 1,02 |
| Sprint 1 (al 15/09) | 22 | 22 | 0 | 60 | 60 | 0 | 620,00 | 620,00 | 620,00 | 0,00 | 0,00 | 1,00 | 1,01 |
| Sprint 2 (al 29/09) | 21 | 21 | 0 | 70 | 70 | 0 | 806,00 | 806,00 | 790,00 | 0,00 | +16,00 | 1,00 | 1,01 |
| Sprint 3 (al 29/10) | 23 | 13 | −10 | 70 | 70 | 0 | 786,00 | 444,26 | 770,00 | −341,74 | −325,74 | 0,88 | 0,90 |
| Sprint 4 (al 19/11) | 36 | 46 | +10 | 80 | 110 | +30 | 886,00 | 1 227,74 | 1 185,00 | +341,74 | +42,74 | 1,00 | 0,94 |
| Cierre (al 04/12) | 7 reportes, video y sustentación | 60 % | −40 % | 20 | 35 | +15 | 214,00 | 128,40 | 345,00 | −85,60 | −216,60 | 0,98 | 0,89 |
| **Total** | **102** | **102** | **0** | **360** | **405** | **+45** | **4 004,00** | **3 918,40** | **4 390,00** | **−85,60** | **−471,60** | **0,98** | **0,89** |

**Lectura.** Hasta el Sprint 2 no hubo diferencias. La desviación de cronograma nace en el Sprint 3 (−10 SP) y la de
costo en el Sprint 4 (+30 h), cuando se recuperaron esos puntos con horas extra. El cierre suma otras 15 h. El
detalle de cada dimensión está en las secciones siguientes.

## 1. Variación de Cronograma

| Métrica / Aspecto | Detalle |
|---|---|
| Resultados Planificados | 102 SP en 4 sprints (22, 21, 23 y 36 SP) terminados al 19/11/2026; 8 hitos, el último (H8: 7 reportes de cierre, video y sustentación) el 04/12/2026. PV acumulado al corte: USD 4 004,00. |
| Resultados Reales | Sprints 1 y 2 al 100 %. Sprint 3: 13 de 23 SP (US-008 parcial y US-010 sin empezar). Sprint 4: 46 SP (los 36 comprometidos más los 10 arrastrados), con lo que el backlog llegó a 102 de 102 SP el 19/11. H7 se cerró el 20/11, un día después, con la encuesta SUS y la documentación. Al corte del H8 están los 7 reportes; faltan el video y la sustentación. EV acumulado: USD 3 918,40. |
| Variación Obtenida | Sprint 3: SV = −USD 341,74 y SPI = 0,88 acumulado. Recuperado en el Sprint 4 (SPI acumulado 1,00 al 19/11). Al corte: SV = −USD 85,60 y SPI = 0,98. H7 +1 día. |
| Causa Raíz | Sprint 3: el tiempo se fue en corregir 19 hallazgos de SonarQube acumulados desde el inicio, porque el análisis se activó tarde. Cierre: la prueba de usabilidad y la revisión de flujos generaron correcciones que no estaban en la línea base (6 cuellos de botella y 4 flujos inconsistentes). |
| Respuesta Planificada | Pasar US-008 (descanso) y US-010 al Sprint 4 con prioridad alta, integrar con SonarCloud en cada Pull Request y reservar 20 % de capacidad para deuda técnica (acciones de la retrospectiva del Sprint 3). En el cierre: priorizar los entregables de la consigna y dejar fuera la segunda medición del SUS. |

## 2. Variación de Costo

| Métrica / Aspecto | Detalle |
|---|---|
| Resultados Planificados | BAC USD 4 004,00: 360 h de recursos humanos (USD 3 820,00) y USD 184,00 de infraestructura (Render pagado, dominio e internet). Reserva de contingencia del 12 %: USD 480,48. |
| Resultados Reales | AC USD 4 390,00: 405 h (USD 4 270,00) y USD 120,00 de infraestructura (solo internet y energía). |
| Variación Obtenida | CV = −USD 471,60 y CPI = 0,89 frente al valor ganado; frente al presupuesto, +USD 386,00 (+9,6 %). Se usó el 80,3 % de la reserva. |
| Causa Raíz | Mano de obra: +30 h en el Sprint 4 por el cambio de alcance absorbido sin re-estimar y +15 h en el cierre por las mejoras del SUS y las observaciones de la Inspección 05 (+USD 450,00). Infraestructura: −USD 64,00 porque Render y Vercel funcionaron en planes gratuitos y se usó el dominio de Vercel. En el Sprint 3 el CPI acumulado bajó a 0,90 porque se gastaron las horas planificadas y solo se ganó el 56,5 % del valor. |
| Respuesta Planificada | Cubrir la variación con la reserva de contingencia (riesgo RSK-03 materializado); limitar el trabajo restante a unas 10 horas (ETC ≈ USD 98); para los próximos proyectos, estimar todo cambio de alcance en Jira antes de comprometerlo. |

## 3. Variación de Calidad

| Métrica / Aspecto | Detalle |
|---|---|
| Resultados Planificados (Métricas/Criterios) | Definition of Done: cobertura ≥ 80 %, Quality Gate de SonarQube aprobado, 0 violaciones WCAG 2.1 AA, cada criterio Gherkin con una prueba automática, APIs < 500 ms, SUS ≥ 68, motor ≤ 45 s para 150 pedidos y 15 vehículos. |
| Resultados Reales (Defectos/Pruebas) | 76 pruebas de backend (cobertura 95 %), 105 de frontend (99 %) y 84 E2E (28 por navegador en Chromium, Firefox y WebKit) en verde. Quality Gate de SonarCloud en verde con 0 observaciones nuevas. 0 violaciones WCAG. SUS 84,5 (A+). Motor: 150/15 en 30 s. En producción: mediana de la API 344-359 ms y p95 751-861 ms; LCP 835-888 ms. Defectos: 5 en el Sprint 4 (ECO-97 a ECO-101), 1 puerta de calidad en rojo (20/11), 6 cuellos de botella de usabilidad y 4 flujos inconsistentes. Todos corregidos. |
| Variación Obtenida | Cobertura +15 y +19 puntos sobre la meta; SUS +16,5 sobre 68. El p95 de la API en producción supera los 500 ms en 251-361 ms; la mediana sí cumple. |
| Causa Raíz | El p95 se explica por la distancia al servidor de Render en Oregón y el arranque en frío del plan gratuito; en el entorno local las APIs responden por debajo de 500 ms. Los defectos de flujo aparecieron porque las pruebas validaban cada pantalla por separado y no los estados de punta a punta. |
| Respuesta Planificada | Monitoreo cada 6 horas con `tests.yml` y despertar la API antes de cada demostración. Para operación real, plan pagado en una región más cercana. Agregar a la Definition of Done la revisión de flujos de punta a punta (acción de la retrospectiva del Sprint 4). |

---

## Historial de control de cambios

| Versión | Fecha | Autor | Descripción |
|---|---|---|---|
| 1.0.0 | 04/12/2026 | Fernando Rodrigo Chaupis Espinoza | Reporte de variación de cronograma, costo y calidad al cierre |
| 1.1.0 | 04/12/2026 | Fernando Rodrigo Chaupis Espinoza | Observaciones de la sustentación final: tabla comparativa planificado frente a real y avance registrado por periodo |

[⬅️ Volver al README Principal](../../README.md)
