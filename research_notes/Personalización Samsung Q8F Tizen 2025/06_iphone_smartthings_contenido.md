# iPhone, SmartThings, AirPlay, pipelines de mensajes/fotos, "continuar viendo" y fuentes de contenido para Samsung Q8F 2025 (BORRADOR INTERMEDIO - se sobrescribe al terminar)

Fecha de verificacion: 2026-12-06. Este archivo es un registro de evidencia provisional; la version final lo reemplaza.

## Evidencia clave ya verificada (provisional)

- SmartThings API de pago: Developer Plan USD 4.99/mes, 100,000 llamadas/mes, hasta 10 apps instaladas; disponible solo en "the United States, Korea, Belgium, France, Germany, Italy, the Netherlands, Poland, and the United Kingdom" (Colombia NO figura). Tras el 15-dic-2026: "access to your API integrations may be limited, paused, or discontinued, and active API keys will be deactivated". https://developer.smartthings.com/smartthingsapi
- Blog oficial 30-oct-2026: https://blog.smartthings.com/smartthings-updates/smartthings-api-additional-details-for-developers-and-business-partners/ ; anuncio 23-jun-2026: https://blog.smartthings.com/smartthings-updates/a-new-enhanced-smartthings-api-experience/
- PAT: "A PAT is valid for 24 hours from the creation date" / PAT previos al 30-dic-2024 hasta 50 anos. https://developer.smartthings.com/docs/getting-started/authorization-and-permissions ; anuncio 13-dic-2024 https://community.smartthings.com/t/changes-to-personal-access-tokens-pat/292019
- Token OAuth: expira ~86399 s; refresh token de un solo uso. https://developer.smartthings.com/docs/service-integrations/token-management
- Rate limits: 12 req/min por dispositivo (estado/comandos). https://developer.smartthings.com/docs/getting-started/rate-limits
- App SmartThings movil sigue gratis; Siri Shortcuts para Rutinas desde nov-2025 https://www.macrumors.com/2025/11/10/samsung-smartthings-siri-shortcuts/
- "Power On with Mobile" (2022-2026): Settings > All Settings > Connections > Network > Expert Settings. https://www.samsung.com/au/support/tv-audio-video/power-on-tv-smartthings-app/
- AirPlay: "AirPlay is supported on all Samsung Smart TVs released since 2018"; iOS 12.3+; misma Wi-Fi. https://www.samsung.com/latin_en/tvs/smart-tv/airplay-apple-tv-app/
- Art Mode en QLED 2025: "Ambient Mode has been integrated into Art Mode on Samsung 2025 QLED TV models." https://www.samsung.com/us/support/answer/ANS10004893
- Telegram Bot API 10.5 (22-nov-2026): getFile 20 MB, enlace valido >= 1 h, updates <= 24 h; CORS "access-control-allow-origin: *" verificado con curl el 2026-12-06. https://core.telegram.org/bots/api
- ntfy.sh: 250 mensajes/dia, adjuntos 2 MB (20 MB total), expiran 3 h, 200 MB/dia. https://docs.ntfy.sh/publish/
- Supabase Free: 500 MB DB, 1 GB storage, 5 GB egress, 200 conexiones Realtime, pausa tras 1 semana de inactividad. https://supabase.com/pricing
- Cloudflare Free: Workers 100,000 req/dia; KV 100,000 lecturas/dia y 1,000 escrituras/dia; R2 10 GB. https://developers.cloudflare.com/workers/platform/pricing/
- Firebase Spark: Firestore 50K lecturas/dia, 20K escrituras/dia; RTDB 100 conexiones, 1 GB; Cloud Storage exige Blaze. https://firebase.google.com/pricing ; https://firebase.google.com/docs/storage/faqs-storage-changes-announced-sept-2024
- TV Time cerro el 15-jul-2026. https://techcrunch.com/2026/07/02/popular-tv-tracking-app-tv-time-is-shutting-down-as-company-focuses-on-ai
- Trakt free: 1 sola app comunitaria conectada (jul-2026). https://troypoint.com/trakt-limits-users-to-one-connection/
- CORS verificado (curl con cabecera Origin, 2026-12-06): Met, AIC (API e IIIF), Cleveland, Rijksmuseum (data.rijksmuseum.nl), Europeana, Wikimedia Commons (origin=*), Open-Meteo, NASA, Pexels, Unsplash, TMDB, Simkl, ntfy devuelven "access-control-allow-origin: *". API antigua de Rijksmuseum devuelve HTTP 410.
- Open-Meteo: < 10,000 llamadas/dia, 5,000/hora, 600/min, no comercial, sin clave. https://open-meteo.com/en/terms
