# Contexto funcional y técnico — SaaS Peluquerías

> Documento de entrada para Fase 0. Conserva íntegramente las secciones 1–17 del contexto aportado por el propietario. El repositorio será nuevo. El stack es una propuesta pendiente de validación y estos requisitos deberán convertirse en una especificación verificable; no constituyen autorización de implementación. Las reglas de coordinación y permisos están en AGENTS.md.

## **1. Identificación del proyecto**

**Nombre oficial:** SaaS Peluquerías.

**Estado actual:** definición funcional, planificación arquitectónica y organización del equipo de agentes de inteligencia artificial mediante Orca.

El proyecto se desarrollará desde cero, priorizando la seguridad, escalabilidad, eficiencia, mantenibilidad y el menor costo posible de infraestructura.

# **2. Objetivo general**

Desarrollar una plataforma SaaS multi-tenant destinada a:

- Peluquerías.
- Barberías.
- Centros de estética.
- Salones de belleza.

La plataforma permitirá administrar múltiples negocios independientes utilizando una infraestructura compartida.

El modelo comercial contemplará:

- Suscripciones mensuales.
- Diferentes planes y funcionalidades.
- Posibilidad de un pago único inicial con funcionalidades limitadas.
- Activación y administración manual de suscripciones durante las primeras etapas.

Se priorizarán servicios gratuitos, sin comprometer la seguridad ni garantizar gratuidad permanente.

# **3. Roles y permisos**

Los roles serán acumulables. Una misma persona podrá desempeñarse como propietario, administrador y profesional simultáneamente.

## **Superadministrador del SaaS**

- Autorizar nuevos negocios.
- Administrar suscripciones y pagos.
- Activar y desactivar establecimientos.
- Configurar planes comerciales.
- Habilitar funcionalidades según el plan contratado.

## **Propietario**

- Administrar su negocio y sucursales.
- Gestionar empleados y permisos.
- Configurar servicios, precios y horarios.
- Administrar clientes, inventario, ventas y finanzas.
- Consultar estadísticas.
- Desempeñarse también como profesional.

## **Profesional**

- Administrar su agenda.
- Gestionar turnos según sus permisos.
- Configurar su disponibilidad.
- Registrar ventas.
- Confirmar pagos si está autorizado.
- Desempeñarse también como administrador.

## **Cliente**

- Reservar turnos.
- Seleccionar profesionales.
- Cancelar o reprogramar reservas.
- Comprar productos.
- Registrarse opcionalmente.
- Acceder a beneficios de fidelización.

# **4. Arquitectura multi-tenant**

Cada negocio dispondrá de:

- Datos independientes.
- Clientes propios.
- Profesionales y empleados.
- Sucursales.
- Servicios.
- Inventario.
- Configuraciones.
- Estadísticas.
- Programa de fidelización.
- Identidad visual.
- Página pública personalizada.

Ejemplo de dirección pública:

```plaintext
dominio.com/nombre-peluqueria
```

Los establecimientos no podrán acceder a información de otros negocios.

Las cuentas de clientes serán independientes por establecimiento, dado que las peluquerías podrían competir entre sí.

El aislamiento deberá garantizarse tanto en el backend como en la base de datos, utilizando políticas RLS de PostgreSQL.

# **5. Sistema de reservas**

## **Reglas de negocio**

- No será obligatorio registrarse.
- Se solicitará el nombre y al menos un medio de contacto.
- El cliente podrá seleccionar uno o varios servicios.
- Cada servicio tendrá un precio y una duración configurable.
- Los profesionales podrán tener precios, duraciones y servicios diferentes.
- Los turnos se confirmarán automáticamente.
- El cliente podrá seleccionar al profesional.
- Si no selecciona uno, la asignación automática priorizará al profesional disponible con menos turnos durante el día.
- No se permitirán reservas superpuestas.
- El negocio podrá definir la antelación mínima y máxima para reservar.
- Se podrán registrar turnos manualmente.
- No se solicitarán señas ni pagos anticipados.
- El cliente recibirá un enlace privado para consultar, cancelar o reprogramar su turno.

## **Estados**

- Confirmado.
- En atención.
- Finalizado.
- Cancelado.
- Cliente ausente.

## **Agenda**

- Vista diaria, semanal y mensual.
- Disponibilidad por profesional.
- Bloqueos horarios.
- Descansos.
- Vacaciones.
- Días no laborables.

Los horarios de los profesionales estarán subordinados a los horarios de apertura del establecimiento.

La prevención de reservas simultáneas incompatibles deberá funcionar incluso cuando varias solicitudes lleguen al servidor al mismo tiempo.

# **6. Sucursales**

Cada negocio podrá administrar múltiples sucursales.

La arquitectura contemplará que un profesional pueda trabajar en distintas sucursales, aunque esta funcionalidad avanzada no será prioritaria durante el MVP.

# **7. Gestión de clientes**

- Registro opcional.
- Historial de turnos y servicios.
- Registro de cancelaciones y ausencias.
- Identificación de clientes recurrentes.
- Restricciones configurables ante ausencias o cancelaciones frecuentes.
- Beneficios para clientes registrados.
- Reservas simplificadas para clientes registrados.

Los historiales y datos de los clientes serán independientes por negocio.

# **8. Fidelización**

Cada establecimiento podrá configurar su propio programa de recompensas.

Ejemplos:

- Un corte gratuito después de cinco cortes realizados.
- Descuentos por frecuencia de visitas.
- Puntos acumulables.
- Recompensas personalizadas.

El propietario administrará las condiciones de los beneficios. Estos no serán transferibles entre negocios.

# **9. Catálogo, ventas e inventario**

Cada negocio podrá disponer de una tienda integrada con:

- Productos.
- Fotografías.
- Precios.
- Disponibilidad.
- Control de stock.
- Carrito de compras.
- Gestión de pedidos.

Inicialmente no se integrará una pasarela de pagos.

## **Flujo de compra**

1. El cliente realiza un pedido.
2. El sistema reserva temporalmente el stock.
3. El cliente realiza una transferencia.
4. Un profesional o encargado autorizado confirma el pago.
5. El sistema registra la venta.
6. Se descuenta definitivamente el stock.

Por defecto, los pedidos se retirarán en el local. Cada negocio podrá habilitar envíos a domicilio.

La gestión del inventario deberá ser transaccional para impedir inconsistencias y ventas de productos sin stock.

# **10. Gestión financiera**

- Registro de ingresos.
- Registro de gastos.
- Medios de pago.
- Cierres de caja.
- Historial de movimientos.
- Ingresos estimados y reales.
- Ventas de productos.
- Ingresos por servicios.

La información financiera estará protegida mediante permisos específicos.

# **11. Estadísticas**

- Cantidad de turnos.
- Turnos realizados.
- Cancelaciones.
- Ausencias.
- Servicios más solicitados.
- Rendimiento por profesional.
- Clientes recurrentes.
- Clientes con cancelaciones frecuentes.
- Ingresos.
- Ventas de productos.

# **12. Notificaciones**

Se utilizarán dos canales:

- WhatsApp.
- Correo electrónico.

Las notificaciones incluirán:

- Confirmaciones de reservas.
- Recordatorios.
- Cancelaciones.
- Reprogramaciones.

Cada negocio podrá personalizar los mensajes y horarios de envío.

Se contempla:

- Resend para correo electrónico.
- Baileys como integración experimental y no oficial de WhatsApp.
- Reintentos ante fallos de envío.
- Tareas programadas para gestionar recordatorios.

La viabilidad, estabilidad y compatibilidad de Baileys con la infraestructura propuesta deberán evaluarse antes de incorporarlo.

# **13. Personalización de negocios**

Cada establecimiento podrá configurar:

- Nombre comercial.
- Logo.
- Colores.
- Portada.
- Descripción.
- Galería de imágenes.
- Redes sociales.
- Información de contacto.
- Servicios.
- Catálogo de productos.

# **14. Arquitectura técnica**

Se propone un **monolito modular multi-tenant**.

No se utilizarán microservicios inicialmente, evitando complejidad operativa innecesaria.

La arquitectura deberá permitir incorporar nuevos módulos y habilitar funcionalidades dependiendo del plan contratado.

## **Stack tecnológico propuesto**

| Componente           | Tecnología                 |
| -------------------- | -------------------------- |
| Frontend             | React + Vite               |
| Lenguaje             | TypeScript                 |
| UI                   | Tailwind CSS + shadcn/ui   |
| Backend              | Hono                       |
| Infraestructura      | Cloudflare Workers         |
| Base de datos        | PostgreSQL                 |
| Plataforma de datos  | Supabase                   |
| Autenticación        | Supabase Auth              |
| Almacenamiento       | Supabase Storage           |
| Correo electrónico   | Resend                     |
| WhatsApp             | Baileys, experimental      |
| Tareas programadas   | Cloudflare Cron Triggers   |
| Pruebas unitarias    | Vitest                     |
| Pruebas E2E          | Playwright                 |
| CI/CD                | GitHub Actions             |
| Control de versiones | Git + GitHub               |
| Aplicación           | Web responsive, futura PWA |

El stack constituye una propuesta técnica que deberá validarse antes de comenzar la implementación definitiva.

# **15. Seguridad**

La seguridad será una prioridad transversal:

- Aislamiento multi-tenant mediante RLS.
- Control de acceso mediante roles y permisos.
- Principio de mínimo privilegio.
- Validaciones del lado del servidor.
- Prevención de condiciones de carrera.
- Restricciones de integridad en la base de datos.
- Transacciones para operaciones críticas.
- Protección de rutas y APIs.
- Enlaces privados y revocables.
- Protección de secretos.
- Auditoría de operaciones administrativas.
- Rate limiting.
- Protección de datos personales.
- Gestión segura de sesiones.
- Pruebas automatizadas de autorización y aislamiento.
- Prevención de vulnerabilidades OWASP.

La seguridad no dependerá exclusivamente del frontend.

# **16. Principios de desarrollo**

- SOLID.
- DRY.
- KISS.
- YAGNI.
- Separación de responsabilidades.
- Tipado estricto.
- Mantenibilidad.
- Reutilización justificada.
- Pruebas automatizadas.
- Documentación actualizada.
- Desarrollo incremental.
- Evitar sobreingeniería.
- Evitar dependencias innecesarias.

# **17. Hoja de ruta**

| Fase | Alcance                                                  |
| ---- | -------------------------------------------------------- |
| 0    | Requisitos, reglas de negocio, DER y arquitectura        |
| 1    | Infraestructura, autenticación, multi-tenancy y permisos |
| 2    | Negocios, profesionales, servicios y sucursales          |
| 3    | Motor de reservas y agenda                               |
| 4    | Notificaciones y gestión de clientes                     |
| 5    | Catálogo, ventas e inventario                            |
| 6    | Gestión financiera                                       |
| 7    | Fidelización y estadísticas                              |
| 8    | Planes comerciales y expansión                           |
