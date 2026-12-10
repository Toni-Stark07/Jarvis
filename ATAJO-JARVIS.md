# Jarvis con el iPhone bloqueado: un Atajo de Siri

Ninguna página web puede escuchar con el teléfono bloqueado ni abrir apps sin que toques. El Atajo de Siri sí:
- "Oye Siri, Jarvis" lo activa con el teléfono bloqueado (el iPhone apagado del todo no escucha nada).
- Dictas, Gemini responde, Siri lo dice en voz alta y **abre la app solo**, sin botón.
- En tu iPhone 16 Pro también puedes asignarlo al **Botón de acción**: lo mantienes pulsado y hablas.
(No lo he podido probar en un iPhone: si un paso no coincide con tu pantalla, dímelo.)

## Antes de empezar
1. Crea una clave NUEVA en aistudio.google.com (la anterior se compartió en un chat; bórrala).
2. Ajustes → Siri → activa "Escuchar 'Oye Siri'" y "Permitir Siri con pantalla bloqueada".
3. Ajustes → Atajos → Avanzado → activa "Permitir compartir… / Ejecutar scripts" si aparece.

## Crear el atajo (app Atajos → + → nombre: **Jarvis**)
Agrega estas acciones, en este orden:

1. **Dictar texto** — Idioma: Español; Detener al: Pausa.
2. **Texto** — pega esto y, donde dice DICTADO, toca y elige la variable *Texto dictado*:
```
{"system_instruction":{"parts":[{"text":"Eres JARVIS, asistente personal en español. Responde SOLO con un JSON: {\"speech\":\"respuesta breve para decir en voz alta\",\"url\":\"\"}. Si piden abrir una app, llamar o navegar, pon en url el enlace: whatsapp:// instagram://app spotify:// youtube:// maps:// music:// tel:NUMERO https://maps.apple.com/?q=LUGAR, y en speech confirma. Si no piden eso, url vacío."}]},"contents":[{"role":"user","parts":[{"text":"DICTADO"}]}],"generationConfig":{"responseMimeType":"application/json"}}
```
3. **Obtener contenido de URL**
   - URL: `https://generativelanguage.googleapis.com/v1beta/models/gemini-flash-latest:generateContent`
   - Método: POST
   - Encabezados: `x-goog-api-key` = tu clave NUEVA; `Content-Type` = `application/json`
   - Cuerpo de la solicitud: **Archivo** → elige la variable *Texto* del paso 2.
4. **Obtener valor del diccionario** — Clave `candidates` (de *Contenido de URL*).
5. **Obtener elemento de la lista** — Primer elemento.
6. **Obtener valor del diccionario** — Clave `content`.
7. **Obtener valor del diccionario** — Clave `parts`.
8. **Obtener elemento de la lista** — Primer elemento.
9. **Obtener valor del diccionario** — Clave `text`.
10. **Obtener diccionario de la entrada** (convierte ese texto en diccionario).
11. **Obtener valor del diccionario** — Clave `speech` → ponle el nombre de variable *Habla*.
12. **Obtener valor del diccionario** (del diccionario del paso 10) — Clave `url` → variable *Enlace*.
13. **Pronunciar texto** — *Habla*.
14. **Si** *Enlace* **tiene algún valor** → **Abrir URL** *Enlace* → **Fin si**.

Prueba el atajo con ▶. La primera vez que abra cada app iOS puede pedirte "Permitir" una sola vez.

## Cómo usarlo
- Con el teléfono bloqueado: "Oye Siri, Jarvis" → habla cuando te escuche.
- Botón de acción (16 Pro): Ajustes → Botón de acción → Atajo → Jarvis.
- Límite que no se puede quitar: para abrir una app con el teléfono bloqueado, iOS te pedirá Face ID.
- No tiene memoria entre conversaciones ni internet propio; para eso usa la app web.
