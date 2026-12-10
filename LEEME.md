# Jarvis para iPhone (app web instalable)

No necesita Mac ni cuenta de desarrollador. Es una app web que se instala en la pantalla de inicio.
Necesita estar alojada en una dirección **https** (el micrófono no funciona sin https).

## 1. Subirla a internet (gratis, una vez)
Opción A — GitHub Pages
1. Crea una cuenta en github.com y un repositorio nuevo llamado `jarvis` (público).
2. Sube los 5 archivos de esta carpeta: index.html, manifest.webmanifest, apple-touch-icon.png, icon-192.png, icon-512.png.
3. Settings → Pages → Branch: main / root → Save.
4. Tu dirección será https://TU-USUARIO.github.io/jarvis/

Opción B — Netlify: entra a app.netlify.com/drop, arrastra la carpeta y te da una dirección https.

> Ojo: tu dirección será pública. La clave de API NO va en los archivos: la pegas tú en el teléfono y se guarda solo ahí.

## 2. Clave de API
1. console.anthropic.com → API Keys → crea una clave exclusiva para esta app.
2. Pon un límite de gasto mensual (Settings → Limits). Cada respuesta cuesta unos centavos o menos.

## 3. Instalar en el iPhone
1. Abre la dirección en **Safari**.
2. Compartir → **Añadir a pantalla de inicio**.
3. Ábrela, pega la clave, tu nombre y pulsa "Guardar y activar".
4. Acepta los permisos de **Micrófono** y **Reconocimiento de voz**.
5. Pulsa "🎙 Jarvis: off" para activarlo y di "Jarvis, ¿qué hora es?".

Si dictar no funciona desde el icono de pantalla de inicio, ábrela como pestaña normal de Safari (algunas versiones de iOS limitan el reconocimiento de voz en apps instaladas). Revisa también Ajustes → General → Teclado → Habilitar dictado.

## Límites reales de iOS
- Escucha solo con la app abierta y la pantalla encendida (déjalo cargando en un soporte). Con el iPhone bloqueado o en segundo plano, iOS corta el micrófono; eso solo lo resuelve una app nativa de Xcode.
- La voz es la del sistema (Ajustes → Accesibilidad → Contenido hablado → Voces: descarga una voz en español "Mejorada").

## Abrir aplicaciones
Dile "Jarvis, abre WhatsApp" y aparece un botón **▶ Abrir WhatsApp**: tócalo y se abre (iOS obliga a que tú toques; ninguna página web puede abrir apps sola).
- Conoce las apps más comunes (WhatsApp, Instagram, Spotify, Mapas, YouTube, TikTok, Telegram, Netflix, Uber, Gmail, Música, Fotos, Notas, etc.). También: "llama al 555…", "manda un correo a…".
- **Cualquier otra app:** crea en la app Atajos un atajo llamado `Abrir NOMBRE` (por ejemplo `Abrir Banorte`) con la acción "Abrir app" → elige la app. Jarvis lo ejecutará con el mismo botón.

## Cerebro local (sin API, gratis)
En Ajustes (⚙) elige "Local en el teléfono". Descarga un modelo pequeño de IA (Qwen2.5, ~0.4–1 GB) la primera vez con Wi-Fi y queda guardado.
- Necesita iOS 26 o superior (WebGPU) y un iPhone con suficiente memoria. Si Safari se cierra al cargar, elige el tamaño "Ligero".
- Es mucho menos capaz que Claude: respuestas cortas, puede equivocarse, sin internet ni fotos.
- Siempre funcionan sin IA: abrir apps, temporizadores, tareas, notas, "recuerda que…", hora y fecha.
- El reconocimiento de voz de iOS puede seguir necesitando conexión.

## Órdenes que Jarvis entiende sin IA (siempre, también sin internet)
- "Abre WhatsApp" · "Pon salsa en Spotify" · "Busca X en YouTube/Google/Mapas" · "Pon música" · "Llévame a …" / "Cómo llego a …"
- "Llama al 555 123 4567" · "Manda un mensaje al 555… que ya voy" (o "WhatsApp"). Para llamar por nombre crea un Atajo llamado `Llamar a NOMBRE`.
- "Cuánto es 15 por 8" · "el 20% de 150" · "Tira un dado" · "Cara o cruz"
- "Temporizador de 10 minutos" · "Recuérdame a las 5 de la tarde llamar a Juan" (suena solo si la app está abierta) · "Cancela los temporizadores"
- "Agrega tarea …" · "Ya hice …" · "Borra la tarea …" · "Anota: …" · "Mis tareas" · "Recuerda que …" · "Olvida que …" · "Qué sabes de mí"
Modelo local "Máximo" (~2 GB): el más capaz; pensado para iPhone Pro recientes (como el 16 Pro). Si Safari se cierra al cargarlo, usa "Mejor".

## Cerebro Gemini (gratis)
1. Entra a aistudio.google.com con tu cuenta de Google → **Get API key** → Create API key.
2. En la app: ⚙ → Cerebro: **Gemini** → pega la clave (empieza con `AIza`) → Guardar.
- Gratis con límites diarios; si se agotan, la app lo avisa. En la versión gratuita Google puede usar tus conversaciones.
- Entiende fotos (📷) y busca en internet cuando preguntas por clima, noticias, precios, resultados, etc.

## GPS
Botón 📍 (arriba) para pedir el permiso y ver dónde estás. Órdenes de voz: "dónde estoy", "guarda este lugar como casa", "llévame a casa", "qué restaurantes hay cerca", "busca una farmacia cerca de mí", "comparte mi ubicación". Con Claude o Gemini también entiende "el clima aquí".
Permiso en iPhone: Ajustes → Privacidad y seguridad → Localización → Safari → "Al usar la app" + Ubicación precisa.
Privacidad: la dirección se obtiene enviando tus coordenadas a OpenStreetMap (Nominatim); a Claude/Gemini solo se envía tu ubicación cuando preguntas algo que la necesita.
