[⬅️ Volver al README Principal](../../README.md)

# Tableros de Control Híbridos (Hybrid Dashboards)

- **Proyecto:** EcoLogística - Optimizador de rutas sostenibles de última milla para DistriRápido S.A.C. | **Frecuencia de Actualización:** EVM y semáforo al cierre de cada sprint; GitHub Actions en cada push; tablero de Jira por sprint (en el Sprint 4 se actualizó en bloque al final); monitoreo de producción cada 6 horas | **Versión:** 1.0.0

## 1. Justificación de Métricas (Principio Less is More)

- **Necesidades de los interesados:**
  - **Patrocinador (gerencia de DistriRápido) y docente:** saber si el proyecto termina a tiempo y dentro del
    presupuesto.
  - **Usuarios (planificador y conductor):** saber si la aplicación es usable y está disponible.
  - **Equipo:** saber cuánto trabajo queda y dónde se traba.
- **Criterios de selección de KPIs:** una métrica por pregunta, que se pueda medir sin trabajo manual y que tenga un
  umbral de decisión. Quedan siete:
  - **Lado predictivo:** SPI y CPI.
  - **Lado adaptativo:** story points terminados y flujo del backlog.
  - **Producto:** SUS, Quality Gate y tiempos de producción.

  Se descartaron métricas que no cambian decisiones, como el número de commits o las líneas de código.

  **Umbrales del semáforo:**

  | Métrica | 🟢 Verde | 🟡 Ámbar | 🔴 Rojo |
  |---|---|---|---|
  | Índices (SPI, CPI) | ≥ 0,95 | 0,85 a 0,95 | < 0,85 |
  | SUS | ≥ 68 | 51,7 a 68 | < 51,7 |

## 2. Tabla Semáforo (RAG Chart) por Componente

| Componente / Entregable | Enfoque (Predictivo/Adaptativo) | Estado (🟢 Verde / 🟡 Ámbar / 🔴 Rojo) | Observación / Umbral |
|---|---|---|---|
| Backlog del producto (US-001 a US-015, ENB-001 a ENB-007) | Adaptativo | 🟢 Verde | 102 de 102 SP en Done; velocidad promedio 25,5 SP por sprint |
| Cronograma de hitos H1 a H8 | Predictivo | 🟡 Ámbar | SPI 0,98; H7 +1 día; video y sustentación pendientes al corte |
| Costo frente al BAC | Predictivo | 🟡 Ámbar | CPI 0,89; 80,3 % de la reserva usada; EAC USD 4 488,00 |
| Calidad del código | Adaptativo | 🟢 Verde | Quality Gate en verde, cobertura 95 % (backend) y 99 % (frontend), 0 violaciones WCAG |
| Pruebas E2E y CI/CD | Adaptativo | 🟢 Verde | 84 E2E en 3 navegadores; `ci.yml`, `tests.yml` y `deploy-production.yml` en verde |
| Rendimiento en producción | Predictivo (RNF) | 🟡 Ámbar | Mediana de la API 344-359 ms (< 500 ms); p95 751-861 ms por el plan gratuito en Oregón |
| Usabilidad | Adaptativo | 🟢 Verde | SUS 84,5 (A+) con n = 5, umbral 68 |
| Documentación de cierre | Predictivo | 🟡 Ámbar | 7 reportes listos; video en `docs/05 Video proyecto` pendiente al corte |

## 3. Gráficos de Desempeño Predictivo y Ágil

- **3.1 Tendencias de Variación y Valor Ganado (Líneas):**

  ![Gráfico EVM](evidencias/01-tendencia-evm.png)

  **Interpretación:** PV, EV y AC avanzan juntos hasta el Sprint 2. En el Sprint 3 el EV se separa hacia abajo
  (SPI 0,88): se gastó lo planificado, pero se terminó poco. El Sprint 4 cierra la brecha del EV, pero el AC cruza el
  BAC. Al cierre, el AC (USD 4 390) queda por debajo de la línea de BAC más reserva (USD 4 484,48).
- **3.2 Flujo Acumulado / Áreas Apiladas:**

  ![Flujo Acumulado](evidencias/02-flujo-acumulado.png)

  **Interpretación:** la banda verde (Done) crece de forma pareja hasta el Sprint 2. En el Sprint 3 aparece la única
  banda en curso (US-008 parcial) y la pendiente se aplana. En el Sprint 4 la banda de "Por hacer" desaparece de
  golpe: 46 SP en un solo sprint, señal de sobrecarga más que de mejor rendimiento.
- **3.3 Relación Costo-Cronograma (SPI vs. CPI con tamaño CSI):**

  ![Gráfico de Burbujas](evidencias/03-burbujas-spi-cpi.png)

  **Interpretación:** el CSI (SPI × CPI) es el tamaño de cada burbuja. Del inicio al Sprint 2 el proyecto está en el
  cuadrante sano (CSI 1,01). El Sprint 3 cae al cuadrante de atraso y sobrecosto (CSI 0,79, rojo). El Sprint 4 vuelve
  a SPI 1,00 a cambio de costo (CSI 0,94), y el cierre termina en ámbar (CSI 0,87).
- **3.4 Medidores de Estado (Gauges) / Gráficos de Barras:**

  ![Medidores y Barras](evidencias/04-medidores-y-barras.png)

  **Interpretación:** los medidores resumen el cierre en cuatro números:
  - SPI 0,98, en verde;
  - CPI 0,89, en ámbar;
  - SUS 84,5, en verde;
  - reserva usada 80,3 %, en ámbar.

  Las barras comparan lo comprometido con lo terminado por sprint. Los Sprints 1 y 2 terminaron exacto, el Sprint 3
  dejó 10 SP y el Sprint 4 terminó 46, por encima de los 36 comprometidos.

---

## Historial de control de cambios

| Versión | Fecha | Autor | Descripción |
|---|---|---|---|
| 1.0.0 | 04/12/2026 | Fernando Rodrigo Chaupis Espinoza | Tablero híbrido con semáforo, tendencias EVM, flujo acumulado, burbujas SPI-CPI y medidores |

[⬅️ Volver al README Principal](../../README.md)
