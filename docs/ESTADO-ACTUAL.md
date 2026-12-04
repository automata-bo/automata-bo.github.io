# Estado actual de AUTOMATA

**Corte:** 4 de diciembre de 2026  
**Repositorio:** `automata-bo/automata-bo.github.io`  
**Rama de referencia:** `main`  
**Commit de referencia:** `8c8f6f237ddfa64c4e85d8d5086aeb4a7dd59946`  
**Rama de esta actualización documental:** `docs/revision-integral-2026-12`.

> Este documento describe el código y la documentación revisados en el corte indicado. No certifica por sí solo el estado del despliegue en producción.

## 1. Dictamen ejecutivo

AUTOMATA Web V2 está integrada en `main`. La rama principal ya no corresponde a la V1 descrita en documentos antiguos. La estructura institucional multipágina se incorporó mediante el PR #9, fusionado el 12 de noviembre de 2026; el PR #33 retiró la antigua entrada V1 el 13 de noviembre.

El repositorio contiene una web institucional, páginas para tres divisiones, un showroom de proyectos y demostraciones, un asistente comercial conectado a un Cloudflare Worker y funciones de analítica y suscripción respaldadas por D1.

La documentación anterior no se actualizó al ritmo del código. En particular, `ESTADO-ACTUAL.md`, el encabezado de arquitectura, el sitemap y los wireframes conservaban referencias a una rama V2 pendiente y a una `main` V1. Esas referencias quedan superadas por este corte.

## 2. Alcance y límites de la revisión

Se revisaron la estructura de `main`, el punto de entrada, las páginas HTML, los componentes principales, el catálogo del Worker, la configuración de Wrangler, los workflows, el README, los ocho documentos existentes y los PR abiertos relevantes.

No se pudo validar visualmente el sitio publicado desde un navegador en esta revisión. El dominio no respondió a la herramienta de navegación disponible. Por tanto:
- El estado del código se considera verificado contra el commit indicado.
- La existencia de GitHub Pages y su configuración en el repositorio están verificadas.
- No se afirma que el contenido desplegado en producción coincida byte por byte con ese commit.
- No se afirma que el Worker o los proveedores de IA estén operativos ahora mismo.

## 3. Estado de la web

### Páginas principales

| Ruta | Función |
|---|---|
| `/` | Inicio institucional y showroom inmersivo |
| `/digital/` | División Digital |
| `/experiences/` | División Experiences |
| `/studio/` | División Studio |
| `/proyectos/` | Proyectos, demostraciones y prototipos |
| `/contacto/` | Consulta y contacto |

### Rutas de demostración

| Ruta | Implementación comprobada | Límite |
|---|---|---|
| `/experiences/demo/` | `experience-demo.tsx` monta `WeddingInvitationDemo` | La confirmación es local; no hay persistencia ni backend RSVP |
| `/studio/lab/` | `studio-demo.tsx` monta `DigitalStorytellingDemo` | Experiencia narrativa de muestra; no es un generador IA ni una plataforma de producción |

Las dos rutas de demostración están marcadas `noindex, nofollow`. No deben describirse como sistemas productivos.

## 4. Arquitectura técnica actual

- **Frontend:** React 18, TypeScript, Vite 6 y Tailwind CSS 3.
- **Entrada:** `entry-bootstrap.ts` importa `v2-entry.tsx`; este monta `v2-main.tsx`.
- **Composición:** `ImmersiveHome.tsx` y `ImmersiveSections.tsx`.
- **Interfaz compartida:** `ChatWidget.tsx`, `CookieConsent.tsx`, `NewsletterSignup.tsx`, `analytics.ts` y `api.ts`.
- **Proyectos del showroom:** `projectsData.ts`.
- **Backend:** Cloudflare Worker `automata-chat`, implementado en `worker/src/index.ts`.
- **Persistencia:** Cloudflare D1 `automata-audience`.
- **Modelo configurado por defecto en OpenRouter:** `nvidia/nemotron-3.5-super-vl:free`.
- **Proveedores contemplados en el Worker:** Ollama Cloud, Gemini, Groq y OpenRouter, según secretos y variables disponibles.
- **Alojamiento y automatización:** GitHub Pages y GitHub Actions.

`App.tsx` y varios componentes de demos siguen presentes en el árbol. La entrada V2 actual no los importa como aplicación principal en el flujo descrito. Su presencia no autoriza a eliminarlos: esta revisión no modifica ni limpia código.

## 5. Catálogo comercial que conoce el asistente

La fuente única del catálogo del asistente es `worker/src/product-catalog.ts`. Contiene seis fichas:

| Producto | División | Estado en catálogo | Demo |
|---|---|---|---|
| Sitios y experiencias web | Digital | Disponible; alcance a medida | Sin demo específica |
| Asistentes digitales | Digital | Disponible; configuración a medida | Simulaciones |
| Automatización e integraciones | Digital | Evaluación y desarrollo a medida | Simulaciones |
| Experiencias para bodas y celebraciones | Experiences | En desarrollo; proyectos personalizados | Prototipo de invitación |
| Producción audiovisual | Studio | Según proyecto | Sin demo específica |
| Publicidad y campañas | Studio | Desarrollo creativo a medida | Prototipo Creative Lab |

No hay precios públicos en el catálogo. El precio depende del alcance. El asistente debe comprender primero la necesidad y no convertir la ficha desde la que se abrió el chat en una recomendación automática.

## 6. Discrepancias documentales y de contenido detectadas

### 6.1 Estado y arquitectura

- `docs/ESTADO-ACTUAL.md` indicaba que el PR #9 seguía abierto y que `main` era V1. Es falso para el corte actual.
- `docs/ARQUITECTURA-WEB-V2.md` describía la implementación como parcial y pendiente de aprobación/publicación.
- `docs/SITEMAP-WEB-V2.md` todavía presentaba rutas sugeridas y una implementación pendiente.
- `docs/WIREFRAMES-Y-DIRECCION-VISUAL-V2.md` describía una rama de trabajo antigua y una revisión visual previa a publicación.
- El README de raíz ya describía `main` como V2, pero necesitaba alinear el estado de las demos y los límites de algunas afirmaciones.

### 6.2 Catálogo frente a showroom

`projectsData.ts` contiene textos que presentan ciertas experiencias como operativas o disponibles y atribuyen resultados no demostrados:
- La invitación se describe con RSVP en tiempo real y estado operativo.
- ORIGEN se describe con seguimiento en tiempo real y resultados como pedidos sin errores o mayor ticket promedio.
- MORPH WhatsApp Business aparece como servicio disponible, con afirmaciones de cero mensajes sin atender y mayor conversión.

El catálogo del asistente, en cambio, define la invitación como prototipo sin persistencia, las demos de flujos como simulaciones y no incluye MORPH como ficha independiente. Esta discrepancia queda registrada; no se modifica `projectsData.ts` ni ningún otro archivo de la web en esta tarea.

### 6.3 Studio Lab

La ruta HTML se titula Creative Lab, pero su entrada `studio-demo.tsx` monta `DigitalStorytellingDemo`, cuyo contenido se organiza como una experiencia narrativa de seis escenas llamada “Memorias de la Tierra”. La documentación debe describir lo que el código hace, no el nombre que sugiere la ruta.

### 6.4 Seguridad y dependencias

- El HTML principal y las páginas multipágina contienen meta políticas de seguridad, incluida CSP. Esto deja obsoleto el hallazgo WEB-04 del informe de seguridad del 18 de noviembre, que se basó en un commit anterior.
- El workflow actual `worker-check.yml` ejecuta `npm audit` de forma informativa y no bloqueante.
- El árbol actual contiene `package-lock.json` en la raíz, pero no `worker/package-lock.json`.
- El PR #10 propone reforzar dependencias y CI, pero está abierto sobre una rama antigua basada en `feature/automata-web-v2-architecture`; no está integrado en `main`.
- El informe de seguridad del PR #34 es estático, no fue fusionado y está anclado al commit `6a10ae5` del 18 de noviembre. Sus hallazgos deben revalidarse antes de tratarlos como riesgos actuales confirmados.

## 7. PR y ramas relevantes

| Referencia | Estado | Tratamiento documental |
|---|---|---|
| PR #9 — estructura institucional V2 | Fusionado el 12 nov | Hito histórico; V2 está en `main` |
| PR #33 — retirada de entrada V1 | Fusionado el 13 nov | Hito histórico |
| PR #7 — arquitectura documental inicial | Abierto, basado en una versión antigua de `main` | Propuesta superada; no usar como fuente vigente |
| PR #10 — dependencias del Worker | Abierto, basado en la antigua rama V2 | Requiere rebase y revisión independiente; no está integrado |
| PR #26 — intro y header | Abierto, divergido y 17 commits detrás de `main` | No integrar sin revisión; contiene cambios de web |
| PR #21 — animación Morph | Abierto, divergido y 23 commits detrás de `main` | No integrar sin revisión; contiene cambios de web |
| PR #34 — informe de seguridad | Abierto, anclado a un commit anterior | Evidencia histórica que requiere revalidación |

Las ramas no se borraron ni se modificaron. Esta tarea no incluye mantenimiento destructivo de Git.

## 8. Proyectos propios y portafolio

El catálogo comercial del sitio no equivale al portafolio tecnológico completo de AUTOMATA. La distinción y los estados registrados se desarrollan en [Portafolio y capacidades](PORTAFOLIO-Y-CAPACIDADES.md).

SCCP y DTEX se registran como sistemas desplegados y en uso. MPC se registra como línea de desarrollo tecnológico propio, no como producto terminado. No se deben inventar capacidades ni trasladar estados de un proyecto a otro.

## 9. Pendientes reales

1. Validar el despliegue live y comprobar que corresponde al commit vigente.
2. Realizar una prueba real del asistente con proveedor configurado, separada de las pruebas runtime simuladas.
3. Ejecutar el protocolo de campo con 5 a 10 participantes solo después de autorización explícita.
4. Resolver la discrepancia entre `projectsData.ts` y `worker/src/product-catalog.ts` en una tarea editorial futura, sin alterar esta web dentro de la revisión documental.
5. Revalidar los hallazgos de seguridad del PR #34 sobre el estado actual.
6. Revisar/rebasar el PR #10 si se decide adoptar su propuesta de CI y dependencias.
7. Revisar evidencias y permisos antes de publicar sistemas propios como casos de éxito.

## 10. Restricción de esta actualización

**No se modifica la web.** No se cambian TSX, CSS, HTML, assets, rutas, datos de proyectos, dependencias, workflows, Worker, D1, secretos, configuración de Cloudflare ni despliegues. Esta rama contiene exclusivamente documentación.
