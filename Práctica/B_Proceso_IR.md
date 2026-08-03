# B_Proceso_IR.md — Proceso de Ingeniería de Requerimientos (App de Delivery)

## B1 · Proceso IR "de empresa" (6 actividades)

| Actividad IR | ¿Qué se hace? | Artefacto/Salida | Cómo se evalúa (criterio) |
|---|---|---|---|
| **Elicitación** | Entrevistas a clientes y repartidores, encuestas, revisión de apps similares | Lista de requisitos + notas de entrevista | ≥ 10 requisitos con fuente (stakeholder) |
| **Análisis** | Priorizar requisitos, detectar conflictos (ej. velocidad vs costo de envío), refinar | Requisitos priorizados | MoSCoW aplicado a cada requisito |
| **Especificación** | Redactar formalmente los requisitos | SRS / historias de usuario con criterios de aceptación | Requisitos claros + criterios de aceptación medibles ⭐ |
| **Validación** | Revisar con stakeholders (Cliente, Repartidor, Restaurante) que los requisitos reflejan lo que necesitan | Acta de validación / checklist firmado | 100% de requisitos revisados y aprobados por al menos un stakeholder |
| **Gestión de cambios** | Registrar y evaluar solicitudes de cambio (ej. nueva forma de pago) | Registro de cambios (change log) | Cada cambio tiene impacto evaluado antes de aprobarse |
| **Gestión de requisitos / Trazabilidad** | Mantener la relación requisito → artefacto → prueba a lo largo del proyecto | Matriz de trazabilidad | Cada requisito tiene al menos un artefacto y una prueba asociada |

**Criterio estrella ⭐:** en Especificación, cada requisito debe tener un criterio de aceptación "medible" (ej. "el tiempo de respuesta del pedido debe ser ≤ 2 segundos").

## B2 · Mini-trazabilidad (matriz mínima)

| ID Req | Requisito (resumen) | Artefacto | Validación / evidencia |
|---|---|---|---|
| RF-01 | Registrar usuarios (Cliente/Repartidor) | Historia HU-01 / Caso de uso CU-01 | Checklist + captura de prueba de registro |
| RF-02 | Crear pedido desde el catálogo del restaurante | Historia HU-02 / Caso de uso CU-02 | Checklist + captura de pedido creado |
| RF-03 | Rastrear pedido en tiempo real (GPS) | Historia HU-03 / Caso de uso CU-03 | Prueba con simulación de ubicación + captura |
| RF-04 | Procesar pago (tarjeta/efectivo) | SRS sección Pagos | Prueba de transacción + captura del comprobante |
| RF-05 | Notificar al cliente el estado del pedido | Historia HU-05 | Checklist de notificaciones enviadas |
| RNF-01 | Respuesta del sistema ≤ 2s | SRS sección Rendimiento | Prueba de carga simple + captura de tiempos |
