[⬅️ Volver al README Principal](../../README.md)

# Reporte de Análisis de Valor Ganado - EVM (Earned Value Analysis Report)

- **Proyecto:** EcoLogística - Optimizador de rutas sostenibles de última milla para DistriRápido S.A.C. | **Presupuesto hasta la Conclusión (BAC):** USD 4 004,00 (sin la reserva de contingencia de USD 480,48) | **Estado General:** 🟡 Ámbar: alcance completo, levemente atrasado (SPI 0,98) y sobre el costo (CPI 0,89), dentro de la reserva | **Versión:** 1.0.0

**Bases del cálculo.**

- **PV:** distribución por periodo de la [línea base del presupuesto](<../02 Planificación/04 Presupuesto del proyecto V_1_1_0.md>)
  (sección 6).
- **EV:** PV del periodo × porcentaje del trabajo planificado que se terminó. En los sprints se mide en story points de
  Jira. En el cierre se mide por entregables ponderados por esfuerzo: 7 reportes 60 %, video 25 % y sustentación 15 %.
- **AC:** horas reales × tarifa promedio del periodo según la línea base (USD 11,33 en el inicio, 10,33 en el Sprint 1,
  10,86 en el Sprint 2, 10,57 en el Sprint 3, 10,50 en el Sprint 4 y 9,00 en el cierre), más la infraestructura
  realmente pagada.
- **Periodos:** periodo actual = cierre (20/11 - 04/12/2026); periodo anterior = hasta el fin del Sprint 4 (19/11/2026).

| Periodo | Horas plan / real | PV (USD) | Trabajo terminado | EV (USD) | AC (USD) |
|---|:-:|--:|---|--:|--:|
| Inicio y planificación | 60 / 60 | 692,00 | 13 documentos y 4 artefactos (100 %) | 692,00 | 680,00 |
| Sprint 1 | 60 / 60 | 620,00 | 22 de 22 SP | 620,00 | 620,00 |
| Sprint 2 | 70 / 70 | 806,00 | 21 de 21 SP | 806,00 | 790,00 |
| Sprint 3 | 70 / 70 | 786,00 | 13 de 23 SP | 444,26 | 770,00 |
| Sprint 4 | 80 / 110 | 886,00 | 36 de 36 SP + 10 SP del Sprint 3 (786 × 10/23 = 341,74) | 1 227,74 | 1 185,00 |
| Cierre (al corte) | 20 / 35 | 214,00 | 7 reportes (60 %); video y sustentación pendientes | 128,40 | 345,00 |
| **Total** | **360 / 405** | **4 004,00** | | **3 918,40** | **4 390,00** |

## 1. Métricas de Desempeño EVM

| Métrica / Indicador | Periodo Actual | Acumulado Periodo Actual | Acumulado Periodo Anterior |
|---|--:|--:|--:|
| Valor Planificado (PV) | 214,00 | 4 004,00 | 3 790,00 |
| Valor Ganado (EV) | 128,40 | 3 918,40 | 3 790,00 |
| Costo Real (AC) | 345,00 | 4 390,00 | 4 045,00 |
| Variación del Cronograma (SV = EV - PV) | −85,60 | −85,60 | 0,00 |
| Variación del Costo (CV = EV - AC) | −216,60 | −471,60 | −255,00 |
| Índice de Desempeño del Cronograma (SPI = EV / PV) | 0,60 | 0,98 (0,9786) | 1,00 |
| Índice de Desempeño del Costo (CPI = EV / AC) | 0,37 | 0,89 (0,8926) | 0,94 (0,9370) |
| Índice Costo-Cronograma (CSI = SPI × CPI) | 0,22 | 0,87 (0,8735) | 0,94 (0,9370) |

**Interpretación.** El periodo actual se ve mal en los índices (SPI 0,60 y CPI 0,37) porque el cierre es corto y al
corte ya se gastaron 35 h mientras solo se ganó el 60 % de su valor; el video y la sustentación concentran el 40 %
restante. En el acumulado, el proyecto entregó el 97,9 % del valor planificado con un costo 9,6 % mayor al presupuesto.

**Comparación histórica (acumulado al fin de cada periodo).**

| Corte | PV | EV | AC | SV | CV | SPI | CPI |
|---|--:|--:|--:|--:|--:|:-:|:-:|
| Inicio (15/09) | 692,00 | 692,00 | 680,00 | 0,00 | 12,00 | 1,00 | 1,02 |
| Sprint 1 (15/09) | 1 312,00 | 1 312,00 | 1 300,00 | 0,00 | 12,00 | 1,00 | 1,01 |
| Sprint 2 (29/09) | 2 118,00 | 2 118,00 | 2 090,00 | 0,00 | 28,00 | 1,00 | 1,01 |
| Sprint 3 (29/10) | 2 904,00 | 2 562,26 | 2 860,00 | −341,74 | −297,74 | 0,88 | 0,90 |
| Sprint 4 (19/11) | 3 790,00 | 3 790,00 | 4 045,00 | 0,00 | −255,00 | 1,00 | 0,94 |
| Cierre (04/12) | 4 004,00 | 3 918,40 | 4 390,00 | −85,60 | −471,60 | 0,98 | 0,89 |

Hasta el Sprint 2 el proyecto estuvo en línea base, con un pequeño ahorro de infraestructura. El Sprint 3 es el punto
de quiebre: el cronograma se atrasó 341,74 USD de valor. El Sprint 4 recuperó el cronograma (SPI 1,00) pagando con
horas extra (CPI 0,94), y el cierre repitió el patrón.

## 2. Porcentajes de Avance Acumulado (Respecto al BAC)

- **Porcentaje Planificado (PV / BAC):** 4 004,00 / 4 004,00 = **100,00 %**
- **Porcentaje Ganado (EV / BAC):** 3 918,40 / 4 004,00 = **97,86 %**
- **Porcentaje Gastado (AC / BAC):** 4 390,00 / 4 004,00 = **109,64 %**

## 3. Análisis de Desviaciones

- **Causa raíz de la variación del cronograma:** en el Sprint 3 el análisis de SonarQube se activó tarde y corregir
  19 hallazgos acumulados consumió el tiempo de US-010 y del descanso de US-008. En el cierre, la prueba de usabilidad
  y la revisión de flujos generaron correcciones fuera de la línea base y desplazaron el video al último día.
- **Impacto en el cronograma:** el Sprint 4 absorbió 46 SP en lugar de 36 y el hito H7 se cerró un día después. Al
  corte, el video y la sustentación (USD 85,60 de valor) son lo único pendiente; no afectan ningún hito posterior.
- **Causa raíz de la variación del costo:** mano de obra. Se trabajaron 45 h más de las planificadas: 30 h en el
  Sprint 4 por recuperar el Sprint 3 y absorber el cambio de alcance sin re-estimar, y 15 h en el cierre. La
  infraestructura compensó parcialmente (−USD 64,00 por usar planes gratuitos).
- **Impacto en el presupuesto:** el costo real supera el BAC en USD 386,00, cubiertos por la reserva de contingencia
  (80,3 % usada). El margen que queda dentro del presupuesto total (USD 4 484,48) es de USD 94,48.

## 4. Estimaciones a la Conclusión (EAC)

Con CPI = 0,892574 y SPI = 0,978621 (CPI × SPI = 0,873492):

- **Fórmula 1 (EAC = BAC / CPI):** 4 004,00 / 0,892574 = **USD 4 485,90**
- **Fórmula 2 (EAC = BAC / (CPI × SPI)):** 4 004,00 / 0,873492 = **USD 4 583,90**
- **Fórmula 3 (EAC = AC + [(BAC - EV) / (CPI × SPI)]):** 4 390,00 + (85,60 / 0,873492) = 4 390,00 + 98,00 = **USD 4 488,00**
- **EAC Seleccionado, Justificación y Explicación:** **USD 4 488,00 (fórmula 3).** El 97,9 % del trabajo ya está ganado
  y su costo es un dato real, así que lo correcto es proyectar solo lo que falta (USD 85,60 de valor). Ese resto, el
  video y la sustentación, tiene la misma presión de cronograma y de horas que el cierre, por lo que se ajusta con
  CPI × SPI. La fórmula 1 da casi lo mismo, pero ignora el atraso. La fórmula 2 aplica los índices a todo el BAC y
  castiga dos veces trabajo que ya terminó. Con el EAC elegido, la variación a la conclusión es
  VAC = 4 004,00 − 4 488,00 = −USD 484,00, apenas USD 3,52 por encima del presupuesto total con reserva. Por eso la
  acción correctiva es terminar el video en no más de 10 horas (ETC ≤ USD 94,48 a USD 9 por hora).

**Métricas complementarias.**

| Indicador | Cálculo | Resultado | Lectura |
|---|---|--:|---|
| ETC (estimación hasta la conclusión = EAC − AC) | 4 488,00 − 4 390,00 | USD 98,00 | Lo que costaría terminar al ritmo actual |
| VAC (variación a la conclusión = BAC − EAC) | 4 004,00 − 4 488,00 | −USD 484,00 | Sobrecosto final esperado frente al BAC |
| TCPI sobre el BAC = (BAC − EV) / (BAC − AC) | 85,60 / (4 004,00 − 4 390,00) | No aplica (−0,22) | El AC ya superó el BAC: no hay forma de terminar dentro de él |
| TCPI sobre el presupuesto total = (BAC − EV) / (4 484,48 − AC) | 85,60 / 94,48 | 0,91 | Para no pasar del presupuesto con reserva, lo que falta debe hacerse con un CPI de al menos 0,91, mejor que el 0,89 actual |
| TCPI sobre el EAC = (BAC − EV) / (EAC − AC) | 85,60 / 98,00 | 0,87 | Rendimiento que supone el EAC seleccionado |

El TCPI resume la decisión del cierre. Terminar dentro del presupuesto total exige trabajar un poco mejor que hasta
ahora (0,91 frente a 0,89). Es posible solo si el video se graba con el guion ya preparado y sin rehacer tomas.

---

## Historial de control de cambios

| Versión | Fecha | Autor | Descripción |
|---|---|---|---|
| 1.0.0 | 04/12/2026 | Fernando Rodrigo Chaupis Espinoza | Análisis de valor ganado al cierre con comparación histórica por sprint |

[⬅️ Volver al README Principal](../../README.md)
