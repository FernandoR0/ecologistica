[← Volver al README Principal](../../../README.md)

# Retrospectiva del sprint

**Nombre del Proyecto:** EcoLogística - Optimizador de rutas sostenibles de última milla para DistriRápido S.A.C.

**Líder del Proyecto:** Fernando Rodrigo Chaupis Espinoza

## ¿Qué aprendimos?

- **Técnicas:** OR-Tools interpreta una lista vacía en `SetAllowedVehiclesForIndex` como "todos los vehículos"; para
  prohibir un pedido a toda la flota hay que restringir la variable de vehículo a `-1`.
- **Técnicas:** el tiempo de cada tramo debe simularse con el perfil horario (hora punta) después de resolver; si se
  mide en minutos enteros, los tramos cortos parecen congestionados.
- **Arquitectura:** separar el motor (módulo puro) de la base de datos permitió agregar volumen, descansos y zonas sin
  tocar los routers, y probarlo con 22 pruebas unitarias.
- **Pruebas:** WebKit en Windows no graba video cuando la ruta supera 260 caracteres y `vite preview` escucha solo en
  IPv6; ambos se resolvieron en la configuración de Playwright.
- **Gestión:** revisar el enunciado oficial al inicio de cada sprint evita cambios de alcance tardíos.
- **Usabilidad:** las pruebas automáticas no detectan lo que confunde a una persona. Un robot escribe coordenadas o un
  horario de 24 horas sin problema; los participantes del SUS se detuvieron justo ahí. Probar con usuarios reales
  antes del cierre permitió corregir seis cuellos de botella el mismo día.
- **Calidad de flujos:** revisar cada flujo de punta a punta (crear, generar, cancelar, desactivar) encontró estados
  inconsistentes, como un pedido cancelado que seguía en su ruta, que las pruebas por pantalla no veían.

## ¿Qué estamos haciendo bien?

- Cada criterio Gherkin tiene una prueba automática: 76 de backend (cobertura 95 %), 105 de frontend (99 %) y 28 E2E
  por navegador.
- Integración por Pull Request con CI, Tests y SonarQube antes del merge.
- Medir con datos reales (Web Vitals, tiempos de API, sondeos) en lugar de declarar el rendimiento.
- Mensajes de error pensados para el usuario final (sin conexión, servicio no disponible).

## ¿Qué podemos hacer mejor?

### Personas

El sprint de tres semanas concentró 36 SP más el cambio de alcance; la carga diaria superó lo planificado y la
documentación quedó para el último día.

### Relaciones

La convocatoria de participantes para la encuesta SUS empezó tarde; debió coordinarse una semana antes con los
usuarios disponibles.

### Procesos

El cambio de alcance se detectó dentro del sprint; debe pasar por la planificación con su propia estimación en Jira
para no desplazar historias comprometidas.

### Herramientas

El despliegue depende de cuentas externas (Render y Vercel) que debieron prepararse al inicio del sprint, no al final.

### Acciones a realizar

| Acción | Responsable | Métrica de seguimiento | Fecha |
|---|---|---|---|
| Proceso de planificación: contrastar el backlog con el enunciado, la consigna y la rúbrica en la reunión de planificación, antes de comprometer historias | Fernando Chaupis | 0 requisitos descubiertos después de la planificación | En cada planificación desde el 21/11/2026 |
| Proceso de gestión del alcance: todo cambio detectado dentro del sprint entra como ítem nuevo del backlog, se estima en Jira y se prioriza en el refinamiento, sin desplazar historias comprometidas | Fernando Chaupis | 0 historias agregadas al sprint en curso sin estimación | Desde el 21/11/2026 |
| Proceso de validación con usuarios: agendar la sesión con usuarios reales a mitad del sprint, no al cierre, para tener tiempo de aplicar las mejoras | Fernando Chaupis | Sesión realizada al menos 7 días antes del cierre del sprint | En cada sprint desde el 21/11/2026 |
| Proceso de integración: cambiar a `main` solo por Pull Request con CI, Tests y la puerta de calidad de SonarCloud en verde (regla de protección de rama) | Fernando Chaupis | 0 commits directos a `main` y 0 puertas de calidad en rojo | Desde el 21/11/2026 |
| Definition of Done: agregar la revisión de flujos de punta a punta (crear, generar, cancelar, desactivar) y la actualización del documento afectado en el mismo Pull Request | Fernando Chaupis | 100 % de Pull Requests con la lista de flujos revisada y su documento actualizado | Desde el 21/11/2026 |
| Proceso de preparación del entorno: crear y probar las cuentas externas (Render, Vercel, SonarCloud) en la primera semana del sprint que las necesita | Fernando Chaupis | Cuentas operativas antes del día 5 del sprint | En el siguiente sprint con despliegue |

---

## Historial de control de cambios

| Versión | Fecha | Autor | Descripción |
|---|---|---|---|
| 1.0.0 | 20/11/2026 | Fernando Rodrigo Chaupis Espinoza | Retrospectiva del Sprint 4, con los aprendizajes de la prueba de usabilidad |
| 1.1.0 | 04/12/2026 | Fernando Rodrigo Chaupis Espinoza | Observación de la Inspección 05: acciones de mejora redactadas sobre los procesos del equipo |

[← Volver al README Principal](../../../README.md)
