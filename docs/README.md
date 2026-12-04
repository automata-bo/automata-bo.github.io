# Documentación de AUTOMATA

**Corte documental:** 4 de diciembre de 2026  
**Repositorio:** `automata-bo/automata-bo.github.io`  
**Fuente de código vigente:** rama `main`, commit `8c8f6f237ddfa64c4e85d8d5086aeb4a7dd59946`.

Este directorio describe el estado comprobable del proyecto y las decisiones que deben guiar su evolución. No es una colección de propuestas independientes.

## Jerarquía de fuentes de verdad

1. **Código de `main`:** define lo que está implementado en el repositorio.
2. **`worker/src/product-catalog.ts`:** fuente de verdad para los seis productos que conoce el asistente, sus estados, demos y límites comerciales.
3. **`docs/ESTADO-ACTUAL.md`:** punto de entrada para conocer el estado, los pendientes y las discrepancias.
4. **Documentos de arquitectura, identidad, operación y pruebas:** explican el sistema y sus reglas.
5. **Ramas y PR sin fusionar:** son propuestas o trabajo pendiente; nunca sustituyen a `main`.

Si un documento contradice el código vigente, se registra la discrepancia y se corrige la documentación. No se altera el código para hacer que una descripción antigua parezca cierta.

## Documentos vigentes

| Documento | Uso |
|---|---|
| [Estado actual](ESTADO-ACTUAL.md) | Resumen operativo, estado técnico, discrepancias y próximos pasos |
| [Arquitectura web V2](ARQUITECTURA-WEB-V2.md) | Arquitectura implementada y contratos entre frontend y backend |
| [Identidad y contenido](IDENTIDAD-Y-CONTENIDO-V2.md) | Posicionamiento, divisiones, voz y reglas de veracidad |
| [Portafolio y capacidades](PORTAFOLIO-Y-CAPACIDADES.md) | Oferta comercial, catálogo y desarrollos propios |
| [Sitemap](SITEMAP-WEB-V2.md) | Rutas que existen actualmente |
| [Captación y analítica](CAPTACION-ANALITICA.md) | Consentimiento, eventos, suscripciones y límites |
| [Asistente OpenRouter](ASISTENTE-OPENROUTER.md) | Proveedores, configuración y transferencia humana |
| [Prueba de campo](PRUEBA-DE-CAMPO.md) | Protocolo pendiente de autorización |
| [Wireframes y dirección visual](WIREFRAMES-Y-DIRECCION-VISUAL-V2.md) | Referencia histórica de diseño, no especificación del sitio actual |

## Reglas de mantenimiento

- Actualizar el corte y el commit de referencia cuando cambie el estado real.
- No presentar una demo, prototipo o concepto como producto operativo.
- No inferir integraciones, clientes, resultados, métricas, precios o plazos.
- Mantener separados el catálogo comercial de la web y el portafolio de sistemas desarrollados.
- Las decisiones no fusionadas se documentan como pendientes, no como hechos.
- Los cambios de documentación no autorizan cambios en la web, el Worker, D1 ni recursos de producción.

## Alcance de esta revisión

Esta actualización es exclusivamente documental. No modifica componentes, estilos, rutas, datos, dependencias, workflows, Worker, D1 ni configuración de despliegue.
