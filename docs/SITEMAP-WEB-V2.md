# Sitemap actual de AUTOMATA

**Estado:** rutas implementadas en `main`; documento *as-built*.  
**Corte:** 4 de diciembre de 2026.

## 1. Páginas institucionales

| Ruta | Página | Componente |
|---|---|---|
| `/` | Inicio | `ImmersiveHome` |
| `/digital/` | AUTOMATA Digital | `DigitalExperience` |
| `/experiences/` | AUTOMATA Experiences | `ExperiencesExperience` |
| `/studio/` | AUTOMATA Studio | `StudioExperience` |
| `/proyectos/` | Proyectos y demostraciones | `ProjectsExperience` |
| `/contacto/` | Contacto | `ContactExperience` |

## 2. Rutas de demostración

| Ruta | Entrada | Contenido |
|---|---|---|
| `/experiences/demo/` | `experience-demo.tsx` | Invitación de muestra con flujo RSVP local |
| `/studio/lab/` | `studio-demo.tsx` | `DigitalStorytellingDemo`, experiencia narrativa “Memorias de la Tierra” |

Las rutas de demo están marcadas `noindex, nofollow`. No se deben tratar como páginas comerciales indexables ni como servicios productivos.

## 3. Navegación compartida

La navegación principal enlaza Digital, Experiences, Studio, Proyectos y Contacto. La marca enlaza al Inicio. El asistente está disponible desde el layout compartido y puede recibir metadatos permitidos de origen, producto y acción.

## 4. Arquitectura técnica de rutas

Vite compila las entradas HTML multipágina declaradas en `vite.config.ts`. Las páginas principales comparten `v2-entry.tsx` y `v2-main.tsx`; las demos tienen entradas propias.

No añadir un router, cambiar paths ni modificar el sistema de publicación como parte de una actualización documental. Cualquier cambio futuro requiere validar navegación directa, recarga, enlaces compartidos, canonical, sitemap y despliegue de Pages.

## 5. Diferencia entre mapa propuesto y mapa actual

Este documento reemplaza la propuesta inicial de rutas. Para conocer la estructura actual, prevalecen las rutas declaradas en `vite.config.ts` y los archivos HTML versionados en `main`.
