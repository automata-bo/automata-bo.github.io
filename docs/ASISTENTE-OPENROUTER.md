# Asistente comercial de AUTOMATA

**Estado:** implementación en `main`; configuración revisada el 4 de diciembre de 2026.  
**Frontend:** `ChatWidget.tsx`.  
**Backend:** Cloudflare Worker `automata-chat`, `worker/src/index.ts`.

## 1. Función

Autómata es un asesor comercial. Su trabajo es comprender el contexto y la necesidad, orientar con información aprobada y ayudar a definir un siguiente paso. No debe forzar una venta ni asumir que la página o ficha de origen representa la necesidad real.

El Worker incorpora el catálogo de `worker/src/product-catalog.ts` en el contexto del modelo. Los estados, capacidades, requisitos, demostraciones y límites de las fichas son la fuente de verdad del asistente.

## 2. Proveedores y configuración

El Worker contempla adaptadores para:
- Ollama Cloud.
- Gemini.
- Groq.
- OpenRouter.

Los adaptadores se incorporan solo cuando el secreto correspondiente está configurado. El Worker intenta los proveedores configurados en el orden definido en `worker/src/index.ts` y utiliza la primera respuesta válida.

Configuración actual versionada:
- `OPENROUTER_MODEL=nvidia/nemotron-3.5-super-vl:free`.
- Endpoint OpenRouter: `https://openrouter.ai/api/v1/chat/completions`.
- Temperatura OpenRouter: `0.3`.
- Máximo OpenRouter: `700` tokens.
- Timeout por intento de proveedor: `12` segundos.

La existencia de una variable en el archivo no demuestra que el secreto esté configurado ni que el proveedor responda. El modelo efectivo depende de los secretos y variables del entorno desplegado.

## 3. Secretos

Las credenciales de proveedores deben permanecer exclusivamente en Cloudflare Worker Secrets:
- `OPENROUTER_API_KEY`
- `GEMINI_API_KEY`
- `GROQ_API_KEY`
- `OLLAMA_API_KEY`

Los nombres de modelo pueden configurarse mediante las variables correspondientes. Nunca copiar secretos al frontend, al repositorio, a capturas o a conversaciones.

## 4. Flujo de conversación

1. El frontend envía el historial y metadatos permitidos.
2. El Worker valida el cuerpo, el historial, el origen y los identificadores.
3. Se resuelve el producto mediante el catálogo tipado.
4. El modelo recibe las instrucciones, el catálogo y el contexto permitido.
5. El asistente comprende primero el contexto y la necesidad; después orienta.
6. No inventa precios, plazos, integraciones, disponibilidad, clientes ni resultados.

El historial se mantiene en el estado de la sesión del navegador. No documentar el chat como una conversación persistida en D1.

## 5. Transferencia a atención humana

El visitante puede solicitar un resumen, editarlo y añadir datos de contacto opcionales. Antes de abrir WhatsApp debe marcar la autorización específica para compartir el resumen y los datos incluidos.

La aplicación prepara un enlace/mensaje para que el visitante continúe. No envía el mensaje por su cuenta. La transferencia no constituye una cotización ni confirma contratación.

## 6. Límites y privacidad

- No solicitar contraseñas, datos bancarios, documentos de identidad ni información sensible.
- No enviar información confidencial de clientes a proveedores sin una evaluación de privacidad y autorización adecuadas.
- El asistente no confirma pedidos, reservas, citas ni pagos.
- El identificador de sesión generado por el navegador no es una identidad autenticada.
- CORS y encabezados de consentimiento no son autenticación frente a clientes HTTP directos.

## 7. Pruebas

El repositorio incluye:
- `worker/scripts/check-assistant-contract.mjs`: contrato.
- `worker/scripts/test-assistant-runtime.mjs`: pruebas runtime con proveedor simulado.
- `worker/scripts/test-assistant-live.mjs`: banco de pruebas con proveedor real.

Las pruebas simuladas no validan calidad semántica ni disponibilidad del modelo real. El banco live requiere credenciales configuradas y ejecución autorizada por separado.
