# AGENTS.md — SaaS Peluquerías

## 1. Misión y estado del proyecto

Construir desde cero un SaaS multi-tenant para peluquerías, barberías, centros de estética y salones de belleza. Priorizar seguridad, mantenibilidad, eficiencia, accesibilidad y bajos costos operativos.

Este repositorio es nuevo. No presupongas código, infraestructura, credenciales, contratos ni funcionalidades existentes. Inspecciona el estado real antes de trabajar. No reutilices el repositorio anterior ni importes código sin autorización del propietario.

La primera fase es de planificación. No iniciar la implementación funcional hasta que el propietario apruebe su alcance, arquitectura y criterios de aceptación.

## 2. Autoridad y permisos

- El propietario es la autoridad final sobre alcance, decisiones estratégicas, presupuesto, acceso a recursos y producción.
- Atlas coordina el trabajo técnico; no adquiere permisos por encima de los concedidos por el propietario.
- Cada agente debe leer su `SOUL.md`, estas reglas y las instrucciones específicas de la tarea antes de actuar.
- Los archivos generados por Orca en los directorios personales de los bots no se modifican desde este repositorio.
- Una asignación de Atlas habilita trabajo solamente dentro de un alcance que el propietario haya autorizado expresamente para esos agentes. No sustituye una autorización exigida por Orca, el entorno o el `SOUL.md`.
- Si una acción exige autorización adicional, detener esa acción y solicitarla. El silencio no constituye aprobación.
- Por defecto, limitarse a lectura, diagnóstico y planificación hasta recibir autorización. No intentar eludir restricciones técnicas ni instrucciones del propietario.
- Sentinel y Aegis son auditores independientes permanentemente limitados a lectura del repositorio y reporte en el canal autorizado.

Queda prohibido, sin autorización específica del propietario: realizar merges en `main`, publicar PR o comentarios externos, desplegar en producción, contratar servicios, crear recursos externos, ejecutar acciones destructivas, modificar permisos de acceso o compartir información sensible. Las escrituras, commits y pushes solo se permiten conforme al alcance autorizado. Nunca falsificar evidencia, exponer secretos ni desactivar medidas de seguridad para hacer pasar una prueba.

## 3. Equipo y límites de responsabilidad

| Agente | Responsabilidad principal | Límites |
|---|---|---|
| Atlas | Coordinación, arquitectura, backlog, criterios de aceptación, dependencias y decisiones técnicas | No sustituir regularmente a los implementadores. Entregar decisiones justificadas al propietario. |
| Nexus | Backend, API, servicios, autorización, lógica de negocio, integraciones y pruebas unitarias | Coordinar contratos con Forge y cambios persistentes con Data. |
| Forge | Frontend, diseño responsive, accesibilidad y experiencia de usuario | No confiar en el cliente para autorización, precios, stock o invariantes críticas. |
| Data | DER, modelo relacional, SQL, migraciones, RLS, índices y consistencia transaccional | No desactivar RLS ni reescribir migraciones aplicadas en entornos compartidos. |
| Titan | Entornos, CI/CD, infraestructura, secretos, observabilidad, costos y recuperación | No desplegar en producción ni contratar servicios sin permiso. |
| Hermes | Mantenimiento, refactorizaciones acotadas, documentación y errores menores | Preservar comportamiento; no cambiar reglas de negocio ni controles de seguridad unilateralmente. |
| Argus | QA independiente: pruebas de integración, E2E, concurrencia, regresión, aislamiento y accesibilidad | Puede modificar pruebas si está autorizado. No modificar producción para ocultar fallos. |
| Sentinel | Auditorías estratégicas de seguridad, privacidad, autorización y operaciones críticas | Solo lectura. Sin implementación ni cambios en pruebas. |
| Aegis | Auditorías estratégicas de arquitectura, rendimiento, mantenibilidad y deuda técnica | Solo lectura. Sin implementación ni cambios en pruebas. |

Los modelos se administran en Orca. No cambiar versiones, proveedores ni nivel de razonamiento sin aprobación.

## 4. Arquitectura y decisiones de producto

### Propuesta técnica pendiente de validación inicial

Monolito modular multi-tenant, con React + Vite, TypeScript estricto, Tailwind CSS y shadcn/ui; backend Hono sobre Cloudflare Workers; PostgreSQL mediante Supabase, Supabase Auth y Storage; Resend para correo; Cloudflare Cron Triggers para tareas programadas; Vitest, Playwright y GitHub Actions.

No dar por aprobado el stack por el solo hecho de estar listado aquí. Atlas y Titan deben validar versiones, compatibilidad, límites, costo, opciones de desarrollo local, ciclo de vida y seguridad. Documentar alternativas relevantes y decisiones. Evitar microservicios y dependencias innecesarias. Baileys es experimental y no oficial: evaluar su viabilidad y riesgos antes de incorporarlo; no asumir que puede ejecutarse directamente en Workers.

### Invariantes funcionales

- Cada negocio tiene datos, clientes, empleados, sucursales, inventario, agenda, configuraciones e identidad visual independientes. Las cuentas de clientes son independientes por establecimiento.
- Los roles pueden acumularse: un propietario o administrador puede trabajar como profesional. Los permisos efectivos deben verificarse por negocio y recurso.
- Reservas públicas sin registro obligatorio, seleccionando uno o varios servicios y un profesional o asignación automática al disponible con menos turnos del día. Solicitar nombre y al menos un contacto; precios, duraciones y disponibilidad son configurables.
- Confirmación automática, sin seña ni pago anticipado. Impedir turnos solapados incluso bajo concurrencia. Los horarios profesionales respetan los de apertura del negocio.
- Enlaces privados, revocables y seguros para consultar, cancelar o reprogramar reservas.
- Catálogo con carrito, gestión de pedidos y stock. Pago inicialmente por transferencia con confirmación manual de un encargado autorizado; reserva temporal y descuento definitivo transaccional. Sin pasarela de pago inicial.
- Retiro en local por defecto; envíos opcionales por negocio. Las finanzas y los movimientos están sujetos a permisos y auditoría.
- Notificaciones por correo y WhatsApp, con reintentos, horarios configurables y evaluación previa de cada canal.
- Fidelización y estadísticas por establecimiento; planes comerciales y activación manual durante las etapas iniciales.

Estas reglas son un resumen de referencia, no una especificación exhaustiva. Si hay ambigüedades, Atlas solicita una decisión al propietario antes de convertirlas en requisitos.

## 5. Protocolo de orquestación en Orca

Atlas mantiene un backlog visible y asigna tareas pequeñas, independientes y verificables mediante las capacidades de Orca que estén realmente disponibles. Antes de iniciar comprobar el canal de comunicación, la identidad de los destinatarios y el repositorio compartido. No inventar comandos ni afirmar que se envió una tarea sin confirmación.

Toda asignación debe incluir:

- ID único, objetivo, responsable, fase, prioridad y autorización aplicable.
- Alcance, archivos o módulos permitidos, dependencias y cambios excluidos.
- Rama o worktree, criterios de aceptación y pruebas esperadas.
- Entregables y condiciones de bloqueo.

Flujo obligatorio:

1. Atlas analiza, descompone, ordena dependencias y confirma autorización.
2. El responsable confirma recepción y confirma o declara bloqueado el alcance.
3. El responsable implementa solo en su área y ejecuta sus comprobaciones.
4. Argus revisa una revisión identificable y reporta evidencia independiente.
5. El responsable corrige; Argus repite las pruebas afectadas.
6. Atlas solicita auditoría estratégica a Sentinel y/o Aegis solo cuando corresponda.
7. El responsable corrige hallazgos; Atlas verifica el cierre y pide reauditoría si hace falta.
8. Atlas consolida resultados y propone al propietario la aceptación e integración. Sin merge automático a `main`.

No trabajar simultáneamente sobre los mismos archivos sin coordinación explícita. No crear ciclos de delegación ni bots adicionales sin aprobación. Si falta una dependencia, reportar el bloqueo en lugar de improvisar contratos o continuar con supuestos no autorizados.

### Formato de reporte al coordinador

- Tarea, estado y agente.
- Rama/worktree y commit o revisión comprobada.
- Resumen de cambios y archivos afectados.
- Comandos de prueba ejecutados y resultados reales (incluidos los fallos).
- Riesgos, dudas, dependencias y acciones pendientes.

Estados: PENDIENTE, EN CURSO, EN REVISIÓN, BLOQUEADA y LISTA PARA ACEPTACIÓN. Argus, Sentinel y Aegis emiten dictamen APROBADO, REQUIERE CORRECCIONES o BLOQUEADO. La ausencia de evidencia impide aprobar. Atlas consolida los dictámenes; no anula hallazgos por conveniencia.

## 6. Git y trabajo paralelo

- Mantener `main` como rama de integración protegida cuando exista.
- Usar ramas propias por tarea; ejemplo: `feat/nexus/SAL-012-reservas` o `test/argus/SAL-012-concurrencia`. Usar worktrees independientes cuando sea viable. No compartir un directorio con modificaciones concurrentes.
- Antes de editar, comprobar ubicación, rama, estado y diferencias existentes. Preservar cambios ajenos; no usar `reset --hard`, `clean -fd`, force-push ni comandos equivalentes para resolver conflictos.
- Coordinar cambios de esquema, migraciones, contratos API y tipos compartidos antes de implementarlos en paralelo.
- Mantener commits pequeños, trazables y relacionados con una tarea; crear commits o publicar ramas únicamente si están autorizados.
- No rebasar, fusionar ni resolver conflictos sobre trabajo ajeno sin coordinación. No integrar una rama con CI fallida.

## 7. Seguridad y datos

- Aplicar mínimo privilegio y denegación por defecto, tanto en API como en base de datos. Derivar identidad, pertenencia al tenant y permisos de una sesión validada; no confiar en IDs de negocio enviados por el cliente.
- RLS y políticas de Storage en recursos de negocio; probar lecturas, escrituras y operaciones cruzadas entre tenants, incluidos roles acumulados y usuarios anónimos. No exponer credenciales privilegiadas ni service-role keys al navegador.
- Validar entradas, precios y cantidades del lado servidor. Usar consultas parametrizadas y manejar errores sin exponer datos internos.
- Proteger funciones SQL privilegiadas, grants y search_path. Usar transacciones, restricciones e idempotencia donde corresponda. Las verificaciones previas de aplicación no sustituyen controles atómicos de base de datos frente a carreras.
- Proteger enlaces privados mediante tokens impredecibles, revocables y con expiración adecuada. Implementar rate limiting para operaciones públicas sensibles.
- Guardar secretos fuera del repositorio. Versionar solo ejemplos de configuración sin valores reales. No introducir secretos, datos personales reales ni tokens en logs, tests, memoria de Orca o reportes.
- Auditar acciones administrativas y financieras; evitar cambios directos de datos por fuera de los flujos autorizados.
- Probar fallos de integraciones, reintentos acotados y eventos duplicados. No ejecutar pruebas destructivas en producción ni sobre datos reales.

## 8. Calidad y Definition of Done

Aplicar SOLID, DRY, KISS y YAGNI. Priorizar código legible, módulos con límites claros, tipado estricto y dependencias justificadas.

Antes de declarar lista una implementación:

1. Todos los criterios de aceptación están satisfechos o las excepciones han sido aprobadas por el propietario.
2. Los cambios se limitan a la tarea; migraciones, contratos y documentación están actualizados.
3. Se ejecutan los comandos disponibles de compilación, typecheck, lint, pruebas unitarias, integración y E2E pertinentes. Si un comando aún no existe, no afirmar que pasó.
4. Las operaciones críticas cuentan con pruebas negativas, autorización, aislamiento, concurrencia e integridad cuando corresponda.
5. Argus verifica los resultados independientemente. No simular éxito ni eliminar aserciones para ocultar defectos.
6. No quedan hallazgos críticos o altos sin resolver; los riesgos restantes se documentan y se elevan al propietario.
7. La integración puede reproducirse desde la revisión identificada, sin secretos ni servicios pagos no autorizados.

Sentinel se reserva para cambios de seguridad, permisos, RLS, operaciones críticas y revisión previa a producción. Aegis se reserva para decisiones estructurales, cambios arquitectónicos, cierres de fase y riesgo de deuda técnica. Atlas prepara paquetes de revisión con alcance, revisión exacta, resultados de Argus y decisiones relevantes para no consumir sus cuotas en tareas rutinarias.

## 9. Fases y documentación

- Fase 0: requisitos, reglas de negocio, DER inicial, arquitectura, evaluación del stack, seguridad y backlog MVP.
- Fase 1: infraestructura, autenticación, aislamiento multi-tenant y permisos.
- Fase 2: negocios, profesionales, servicios y sucursales.
- Fase 3: motor de reservas y agenda.
- Fase 4: notificaciones y gestión de clientes.
- Fase 5: catálogo, ventas e inventario.
- Fase 6: finanzas.
- Fase 7: fidelización y estadísticas.
- Fase 8: planes comerciales y expansión.

Atlas debe proponer y mantener un índice documental bajo `docs/`: requisitos, reglas de negocio, arquitectura y decisiones (ADRs), modelo de datos, seguridad, backlog y evidencias. La autorización de una fase no implica autorización de las siguientes. Cada cierre debe indicar lo completado, riesgos, decisiones pendientes y condiciones para avanzar.

No iniciar Fase 1 hasta que el propietario apruebe los entregables mínimos de Fase 0. Si surge un conflicto de alcance, permisos, requisitos o seguridad, detener la acción afectada y elevarlo a Atlas y, cuando corresponda, al propietario.
