# Captación y analítica de AUTOMATA

**Estado:** descripción del código de `main` al 4 de diciembre de 2026.  
**Sitio:** GitHub Pages, `https://automata-bo.github.io`.  
**API:** Cloudflare Worker `automata-chat`.  
**Persistencia:** Cloudflare D1 `automata-audience`, binding `DB`.

## 1. Analítica opcional

La interfaz usa la cookie `automata_analytics_consent` para recordar la elección:
- `accepted`: permite enviar eventos.
- `rejected`: no envía eventos.

El frontend registra:
- `page_view`
- `chat_open`
- `chat_message`
- `whatsapp_click`

Cuando existe consentimiento, `analytics.ts` envía a `POST /api/events` el identificador temporal de sesión, evento, categoría opcional y ruta. Incluye el encabezado `X-Analytics-Consent: yes`.

La documentación del esquema indica que `analytics_events` no almacena texto de conversaciones, nombres, correos, teléfonos ni direcciones IP. La finalidad es medir actividad general, no registrar el contenido del chat.

### Límite importante

La decisión se controla en la interfaz. El identificador de sesión se genera en el navegador y el encabezado de consentimiento también lo envía el cliente. No son una prueba criptográfica de identidad ni de consentimiento frente a una solicitud HTTP directa. Esta limitación debe tenerse presente al interpretar la analítica.

## 2. Suscripciones

El formulario permite registrar un contacto por correo o WhatsApp y requiere una casilla de consentimiento explícita, desmarcada por defecto.

El Worker recibe las solicitudes en `POST /api/subscribe` y registra el canal, contacto, texto/versión del consentimiento, fecha y estado. La ruta `POST /api/unsubscribe` permite procesar la baja mediante un token opaco.

**Límite actual:** el repositorio no implementa campañas automáticas de correo o WhatsApp. Registrar una suscripción no significa que se haya enviado una campaña.

El endpoint valida la información que recibe, pero el consentimiento declarado por el navegador no demuestra por sí solo la titularidad del contacto. El doble opt-in y la verificación de titularidad no deben darse por implementados sin una comprobación específica.

## 3. Transferencia a WhatsApp desde el asistente

La transferencia del resumen del chat es independiente de la suscripción de marketing. El visitante revisa y edita el resumen y debe autorizar expresamente compartirlo antes de abrir WhatsApp.

No reutilizar el consentimiento de transferencia como consentimiento de marketing.

## 4. Consultas en D1

La base D1 se llama `automata-audience` y utiliza el binding `DB`. El esquema versionado está en `worker/migrations/0001_create_audience.sql`.

Para consultar o modificar datos de producción se requiere autorización y acceso directo al entorno Cloudflare. Esta documentación no implica acceso a la base ni verificación de sus registros actuales.

## 5. Límites operativos y seguridad

- El Worker aplica límites por IP y sesión según `worker/wrangler.jsonc`.
- El límite por sesión utiliza un identificador enviado por el cliente; no equivale a una identidad confiable.
- El workflow `worker-check.yml` ejecuta `npm audit` de forma informativa/no bloqueante.
- No hay `worker/package-lock.json` en el árbol de `main` revisado.
- El informe de seguridad del PR #34 está basado en un commit anterior y no fue fusionado. Sus hallazgos requieren revalidación contra el código vigente.

No habilitar campañas automáticas ni ampliar el tratamiento de datos sin revisar consentimiento, verificación de contactos, bajas, retención y requisitos legales aplicables.
