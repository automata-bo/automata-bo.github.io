# Arquitectura web AUTOMATA V2

**Estado:** implementada en la rama `main`; documento de arquitectura *as-built*.  
**Corte de verificación:** 4 de diciembre de 2026.  
**Commit de referencia:** `8c8f6f237ddfa64c4e85d8d5086aeb4a7dd59946`.

## 1. Propósito y posicionamiento

AUTOMATA se presenta como un estudio de experiencias digitales y soluciones inteligentes.

**Descriptor:** Digital Experiences & Intelligent Solutions.  
**Descripción:** Tecnología, creatividad e inteligencia aplicadas a experiencias y soluciones digitales.

La arquitectura institucional agrupa las capacidades en tres divisiones de una misma marca:
- **Digital:** soluciones web, sistemas, asistentes, automatización e integraciones.
- **Experiences:** experiencias digitales, interactivas e híbridas para personas, eventos y marcas.
- **Studio:** producción audiovisual, narrativa, contenido y desarrollo creativo.

Las divisiones pueden combinarse según el objetivo y alcance de cada proyecto. No son empresas independientes ni tres catálogos aislados.

## 2. Arquitectura de páginas

| Ruta | Componente/página |
|---|---|
| `/` | `ImmersiveHome` |
| `/digital/` | `DigitalExperience` |
| `/experiences/` | `ExperiencesExperience` |
| `/studio/` | `StudioExperience` |
| `/proyectos/` | `ProjectsExperience` |
| `/contacto/` | `ContactExperience` |

Rutas de demostración:
- `/experiences/demo/`: `experience-demo.tsx` monta `WeddingInvitationDemo`.
- `/studio/lab/`: `studio-demo.tsx` monta `DigitalStorytellingDemo`.

La ruta de Studio Lab conserva el título “Creative Lab”, pero el componente activo es la experiencia narrativa “Memorias de la Tierra”. No documentar esa ruta como generador de briefs o de piezas con IA.

## 3. Composición del frontend

Flujo de entrada:
1. `index.html` carga `entry-bootstrap.ts`.
2. `entry-bootstrap.ts` importa `v2-entry.tsx`.
3. `v2-entry.tsx` monta `V2App` desde `v2-main.tsx).
4. `v2-main.tsx` resuelve la ruta, presenta el layout compartido y selecciona la página.

Componentes y módulos compartidos:
- `ImmersiveHome.tsx`: home editorial e inmersiva.
- `ImmersiveSections.tsx`: páginas de las divisiones, proyectos y contacto.
- `ChatWidget.tsx`: asesor conversacional y transferencia humana.
- `CookieConsent.tsx`: preferencia de analítica.
- `NewsletterSignup.tsx`: suscripciones.
- `analytics.ts` y `api.ts`: eventos y URL de API.
- `projectsData.ts`: datos del showroom.
- `BilingualText.tsx`, `UnlmtdMenu.tsx`, `ExpandingServiceModal.tsx`: presentación, navegación y paneles.

El repositorio conserva archivos heredados o demos que no necesariamente forman parte del flujo principal V2. No eliminarlos por inferencia: se requiere comprobar referencias, build y propósito antes de cualquier limpieza de código.

## 4. Stack y despliegue

| Capa | Tecnología/servicio |
|---|---|
| UI | React 18, TypeScript |
| Build | Vite 6 |
| Estilos | Tailwind CSS 3 y CSS del proyecto |
| Hosting | GitHub Pages |
| Automatización | GitHub Actions |
| API | Cloudflare Worker `automata-chat` |
| Persistencia | Cloudflare D1 `automata-audience` |
| Modelo configurado por defecto | OpenRouter `nvidia/nemotron-3.5-super-vl:free` |

La URL de API se define mediante `VITE_AUTOMATA_API_URL`; si no existe, `api.ts` utiliza el Worker configurado en el repositorio.

El Worker contempla adaptadores para Ollama Cloud, Gemini, Groq y OpenRouter. Solo se pueden utilizar los proveedores cuyas variables/secretos estén configurados en el entorno. No se deben guardar credenciales en el frontend ni en Git.

## 5. Asistente comercial

El frontend transmite mensajes y metadatos permitidos de origen, producto y acción. El Worker:
- valida la solicitud y los identificadores;
- consulta el catálogo tipado compartido;
- incorpora al contexto los estados, capacidades, requisitos, demos y límites;
- prioriza comprender contexto y necesidad antes de recomendar;
- evita inventar precios, plazos, integraciones, disponibilidad o resultados.

La transferencia a WhatsApp se prepara en el navegador. El visitante puede editar el resumen y debe autorizar expresamente compartirlo. Abrir WhatsApp no significa que el mensaje haya sido enviado.

## 6. Catálogo y estados

La fuente única del catálogo del asistente es `worker/src/product-catalog.ts`. Contiene:
- Sitios y experiencias web.
- Asistentes digitales.
- Automatización e integraciones.
- Experiencias para bodas y celebraciones.
- Producción audiovisual.
- Publicidad y campañas.

Los estados distinguen capacidades disponibles con alcance a medida, evaluación personalizada, desarrollo y dependencia del proyecto. Los tipos de demo distinguen ausencia, simulación y prototipo.

El catálogo no es un CMS ni un panel de administración. No contiene precios públicos ni confirma por sí solo disponibilidad contractual.

## 7. Datos, privacidad y límites operativos

- La analítica se condiciona a la preferencia de consentimiento de la interfaz.
- Las suscripciones se registran en D1; no existe en el código revisado un sistema de campañas automáticas.
- El historial conversacional se mantiene en el estado del navegador; la documentación vigente no debe afirmar persistencia del chat en D1.
- La transferencia a WhatsApp requiere autorización separada.
- No solicitar ni compartir contraseñas, datos financieros, documentos de identidad ni información sensible.
- Los controles del cliente (cookie, encabezados y session ID) no equivalen a autenticación fuerte ni a una prueba verificable de identidad/consentimiento.

## 8. Seguridad y calidad conocidas

El HTML principal y las páginas multipágina incluyen meta políticas de seguridad, incluida CSP. Esto no demuestra que el hosting entregue todas las cabeceras HTTP esperadas; la comprobación en producción queda pendiente.

El workflow `worker-check.yml` ejecuta la auditoría npm de forma no bloqueante y usa `npm install`. En el árbol de `main` revisado existe un lockfile raíz, pero no `worker/package-lock.json`. La propuesta del PR #10 para reforzar esta parte no está integrada.

El informe del PR #34 está basado en un commit anterior. Sus hallazgos deben volver a comprobarse contra el código actual antes de priorizar correcciones.

## 9. Reglas para cambios futuros

- No alterar contratos del asistente, Worker, D1 o transferencia sin una tarea específica y pruebas separadas.
- No presentar simulaciones como operaciones reales.
- No agregar dependencias pesadas sin necesidad y evaluación.
- Verificar rutas profundas, recargas, enlaces directos, móvil, teclado, contraste y movimiento reducido.
- Separar cambios visuales, funcionales, comerciales y de infraestructura.
- Obtener aprobación antes de fusionar cambios que afecten la web publicada.
