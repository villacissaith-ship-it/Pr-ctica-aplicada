# C_Comparacion.md — Comparación de plantillas (App de Delivery)

**Opciones comparadas:** A) SRS (IEEE) vs B) User Stories

| Criterio | Opción A: SRS (IEEE) | Opción B: User Stories | ¿Cuál gana y por qué? |
|---|---|---|---|
| **Claridad/Detalle** | Alto detalle, secciones formales (funcionales, no funcionales, restricciones) | Breve: "Como Cliente quiero rastrear mi pedido para saber cuándo llega" | Depende del riesgo/criticidad: para RNF-01 (rendimiento) gana SRS porque exige precisión numérica; para RF-02 (crear pedido) gana User Stories porque es más rápido de validar con el negocio |
| **Gestión de cambios** | Control formal (versión del documento, aprobación de cambios) | Backlog priorizado, se reordena fácil | Se adapta mejor a este proyecto un backlog (User Stories), porque el Delivery tiene cambios frecuentes de reglas de negocio (tarifas, zonas) y necesita reaccionar rápido |
| **Trazabilidad** | Secciones e IDs (RF-01, RNF-01) fáciles de enlazar a pruebas | Links directos a tareas/tests en el tablero (Trello/Jira) | El vínculo se hace igual: cada historia recibe un ID (HU-01, HU-02...) y se enlaza a su tarea de prueba en el tablero, igual que el SRS enlaza su ID a la matriz de trazabilidad |

## Recomendación final

Para la app de Delivery se recomienda usar **User Stories** como plantilla principal, complementadas con una **mini-sección tipo SRS solo para los requisitos no funcionales críticos** (tiempo de respuesta, seguridad de pagos). Esto da la agilidad que el proyecto necesita por sus cambios frecuentes, sin perder precisión en los puntos donde el error cuesta más (pagos y rendimiento).
