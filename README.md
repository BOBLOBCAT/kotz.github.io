# KoTZ — Fix caché de miembros

Este parche NO cambia toda la base de datos. Mantiene Google Sheets / Apps Script como fuente de verdad, pero añade una caché de la pestaña `members` dentro del servidor Render.

## Qué soluciona

- `/api/members/me` deja de depender de Google Sheets en cada visita.
- Reduce retrasos y falsos avisos de "Discord no vinculado" cuando Apps Script tarda.
- Busca primero por `discordId`, luego por username/displayName normalizados.
- Si un usuario no aparece en caché, fuerza una recarga completa antes de decir que no está vinculado.
- Si Google/Apps Script falla, usa la última caché válida en vez de bloquear a todos.
- Render precalienta la caché al arrancar y la refresca cada 4 minutos.

## Archivos cambiados

- `server.js`
- `server/googleStorage.js`

## Variables opcionales

No hace falta añadir nada, pero puedes ajustar estos tiempos en Render si quieres:

- `KOTZ_MEMBERS_CACHE_TTL_MS` — duración de caché fresca. Por defecto: 5 minutos.
- `KOTZ_MEMBERS_CACHE_REFRESH_MS` — refresco automático. Por defecto: 4 minutos.

## Comprobación rápida tras desplegar

Como Alto Mando, abre:

`https://kotz-web.onrender.com/api/members?refresh=1`

Debería responder con:

- `storage: "google-cache"`
- `cache.size` con el número de miembros cargados
- `cache.loadedAt` con fecha/hora de actualización

Luego prueba con un usuario en:

`https://kotz-web.onrender.com/api/members/me`

