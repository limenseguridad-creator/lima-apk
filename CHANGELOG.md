# Changelog — Limen One

## Build 90 — 2026-12-21
### Feature: Botón de 1 toque para activar/pausar avisos de cámaras
- **Control de avisos de detección (`Mis Cámaras` y `Alertas`):** botón grande LIMEN 45° para alternar entre **Avisos de cámaras: ACTIVOS** y **PAUSADOS**, sincronizado con `GET/POST /api/push/prefs` en `limen-ai` (pausa notificaciones push FCM y banners emergentes de cámaras sin afectar nunca las alertas críticas de Alarma o Pánico).

## Build 89 — 2026-12-15
### Fix: Baja automática de notificaciones push (FCM) al cerrar sesión
- **Cerrar sesión (`logout`):** guarda el token FCM del dispositivo (`lima_fcm_token`), llama a `POST /api/push/unregister` antes de limpiar `localStorage` para dejar de recibir notificaciones push en ese celular (sin afectar otros dispositivos del mismo usuario) y limpia las notificaciones visibles en la barra de Android.

## Build 88 — 2026-12-15
### Feature: Distinción visual de Modo Noche (violeta LIMEN)
- **Estado `parcial` / Modo Noche:** badge **● NOCHE** en Home y **Armado Noche** dentro de *Mi Alarma* pintados en violeta/índigo oficial LIMEN (`#818cf8` / `#a5b4fc`, compatible con modo oscuro y claro), diferenciándolo claramente de **Armado Total** (rojo) y **Desarmado** (verde).

## Build 87 — 2026-12-14
### Feature: Conexión VoIP / PTT inmediata (sin espera de 5s)
- **VoIP / PTT (`voipAtender`):** eliminada la cuenta regresiva previa de 5 segundos para conectar el audio inmediatamente (`_contestarVoip()`) sobre fondo oficial LIMEN (`#080b14`).

## Build 86 — 2026-12-14
### Feature: Caché local de capturas en el celular (IndexedDB, 7 días) + Borrado individual y total de notificaciones
- **Capturas locales en el teléfono (`IndexedDB` `limen_snaps_db`):** las fotos de alertas de cámaras se descargan y guardan localmente (hasta 100 capturas, vencimiento automático a los 7 días), permitiendo verlas y abrirlas en visor interno LIMEN 45° incluso después de que el servidor las elimina a los 15 minutos.
- **Borrado manual:** botón individual de papelera por notificación y botón "Borrar notificaciones y capturas" con confirmación en modal propio LIMEN (sin que vuelvan a reaparecer alertas viejas del servidor).
- **Navegación e íconos:** botón Atrás cierra primero visores de captura/clip; agregados íconos Lucide `play` y `trash`.

## Build 85 — 2026-12-14
### Fix: Scroll real en Alertas y Detecciones (sin tarjetas aplastadas) + Reproducción de clips 10s
- **Scroll fluido en módulos (`#modulo-body`):** agregado `#modulo-body > * { flex-shrink: 0 }` y `min-height: 0; -webkit-overflow-scrolling: touch` para que las tarjetas de Alertas, Notificaciones, Alarma e Historial mantengan su altura real y scrolleen sin aplastarse.
- **Clips de alerta (10s):** agregado `muted` y `preload="auto"` al reproductor `<video>` para reproducción inmediata en Android WebView (en conjunto con el fix de grabación H.264 en `limen-ai`).

## Build 84 — 2026-12-14
### Security: Limpieza de placeholder en modal de PIN y regla permanente de privacidad
- Reemplazado el placeholder del modal de clave personal del panel por valor genérico (`Ej: 1234`) y auditados todos los campos de entrada de la app.
- Agregada en `AGENTS.md` la regla permanente de cero datos reales en placeholders, ejemplos, código o commits.

## Build 83 — 2026-12-14
### Feature: VoIP con TURN propio (`turn.limenseguridad.com`) + Visor de Clips de Alerta (10s)
- **VoIP TURN propio:** reemplazado el relay público `openrelay.metered.ca` por `_obtenerIceServers()` conectado a `GET /api/voip/ice-servers` (Coturn HMAC-SHA1 efímero en `turn.limenseguridad.com:3478/5349` con fallback STUN).
- **Clips de video en Alertas:** agregado botón **`Ver clip 10s`** con modal táctico LIMEN 45° (`verClipAlerta`) para reproducir los clips grabados automáticamente por `limen-ai` ante disparos o detecciones.

## Build 82 — 2026-12-14
### Feature Alertas: Historial persistente (no se borran al leer) + Filtros por categoría (Todas / Cámaras / Alarma / GPS)
- **Historial persistente en dispositivo:** las alertas recibidas se guardan en `limen_alertas_hist` (últimas 120 con fecha y hora); al abrir el Hexágono solo se apaga el globito/pulso de alerta nueva sin borrar el listado (y retención ampliada a 24h en `limen-ai`).
- **Filtros LIMEN 45° arriba del listado:** botones rápidos **`Todas`**, **`Cámaras`**, **`Alarma`** (y **`GPS`** si existen eventos) con contador en cada pestaña.

## Build 81 — 2026-12-14
### Polish Cámaras: Estiramiento horizontal 16:9 sin recorte + Vista exclusiva borde a borde al seleccionar cámara
- **Formato 16:9 sin recorte (`object-fit: fill !important`):** eliminado el viejo `object-fit: cover` duplicado que recortaba las cámaras; el stream 4:3 anamórfico del DVR Dahua ahora se estira horizontalmente a 16:9 completo en tarjetas, miniaturas y pantalla completa (`100vw`).
- **Vista exclusiva borde a borde (`.cam-grid.cam-solo`):** al seleccionar o reproducir una cámara, se ocultan las demás y el video ocupa la pantalla de borde a borde (`calc(100% + 32px)`), con botón **`← Ver todas las cámaras`** y soporte del botón **Atrás** de Android para volver a la grilla.

## Build 80 — 2026-12-13
### Polish & UX: Fix posición de avisos (`#toast`) + Confirmación limpia de Bypass (30s) sin cuenta regresiva
- **Fix `#toast`:** corregido `position: fixed !important; z-index: 999` para que los avisos flotantes verdes/rojos aparezcan siempre abajo sobre cualquier pantalla (eliminado el recuadro verde asomado arriba al cambiar el PIN).
- **Confirmación de Bypass limpia (ventana 30s):** al anular una zona, pasa a estado `ANULADA` (bloqueada en verde, sin volver a ofrecer el botón rojo de anular ni duplicarse como abierta en *Estado de zonas*). Si ya se anularon todas las zonas abiertas, el modal ofrece **`ACTIVAR AHORA`** directo.
- **Aviso corto por tiempo agotado:** sin cuenta regresiva visible; si vencen los 30s sin armar, la zona se rehabilita sola y muestra el aviso corto *"Zona X rehabilitada por tiempo agotado"*.
- **Regla permanente en `AGENTS.md`:** documentada la salida con doble toque en Atrás para todas las APKs de Limen Seguridad.

## Build 79 — 2026-12-13
### Features & Polish: Clave personal del panel (Mi PIN) + Botón Silenciar Sirena en Home + Estética LIMEN 45° en Pánico + Doble toque Atrás para salir
- **Clave personal del panel (PIN de usuario):** nueva opción en **Configuración (`⚙️`)** y acceso rápido **`Clave` / `Mi PIN`** en **Mi Alarma** para que cada usuario ingrese su propia clave de la central (4–6 dígitos) y opere con sus permisos personales en todos los comandos (armar, noche, bypass, PGM, pánico y sirena).
- **Botón `SILENCIAR SIRENA` en el Home (debajo de `PÁNICO`) y en confirmación de pánico:** aparece automáticamente cuando hay una alarma sonora activa (`sonoro`/`fuego` o `sirenActiva` en vivo) y apaga la sirena en 1 toque.
- **Fix estado de alerta persistente:** `cargarEstado()` consulta ahora `/api/modulo/alarma/panel` en vivo para que el estado de alerta no se borre solo mientras la sirena siga sonando.
- **Estética LIMEN 45° unificada en Emergencia / Pánico y toda la app:** tarjetas de pánico renovadas con marco cerrado a 45°, títulos en `Michroma` blanco de alto contraste, íconos Lucide grandes (sin emojis genéricos `✅`), y limpieza de botones con puntas redondeadas restantes (`×`, Configuración, etiquetas y login/OTA).
- **Botón Atrás (Android):** cierra primero overlays/modales/módulos abiertos y en el Home pide **"Volvé a presionar atrás para salir"** (doble toque en 2.5s).

## Build 78 — 2026-12-11
### Polish: Contraste y legibilidad de botones hexagonales en Mi Alarma y Mi GPS
- Reemplazado el relleno translúcido de los botones hexagonales (`.hex-btn::before`) por **degradados oscuros opacos tintados** por estado (rojo, verde, índigo y ámbar) dentro de bordes hexagonales definidos de `2px`.
- Ampliados los hexágonos a `138×152 px`, íconos Lucide a `34 px` (`stroke-width: 2.4`) con brillo nítido y etiquetas en blanco puro `#ffffff` `15px` negrita con sombra oscura para máxima lectura en personas mayores.

## Build 77 — 2026-12-11
### Polish: Logo LIMEN en PNG 100% transparente real (RGBA) sin fondo cuadrado en Banner Hero y Login
- Reemplazado `limen_logo_hex.jpg` por **PNG transparente real (`www/img/limen_logo_hex.png`, 256×256 RGBA)** para eliminar cualquier recuadro de fondo en Android WebView sobre el degradado negro→violeta del banner y en el login.
- Fijada como regla perpetua en `GEMINI.md` y `AGENTS.md`: todos los logos deben ser PNG RGBA transparentes sobre fondo negro/oscuro.

## Build 76 — 2026-12-10
### Feature Cámaras: Grilla 2 cols con expansión al ancho completo + Pantalla completa dedicada + Zoom táctil con 2 dedos (1x–5x)
- Al seleccionar o reproducir una cámara en **Mis Cámaras**, su tarjeta se extiende al `100%` del ancho de la pantalla (y se puede contraer tocando su título).
- Nuevo botón de **Pantalla Completa** (`[⛶]`) con visor dedicado `#cam-fs-overlay` (sin cortar el stream al entrar/salir) y botón rápido `1x`.
- **Pinch-to-zoom con 2 dedos** (`1.0x` a `5.0x`), desplazamiento con 1 dedo y doble toque (`2.5x` / `1x`) tanto en tarjeta expandida como en pantalla completa.

## Build 75 — 2026-12-10
### Polish: Logo hexagonal oficial LIMEN en Banner Hero y Login + Degradado negro→violeta + Barrido tipo bruma cada 5s
- Incorporado el logo oficial hexagonal de **Limen Seguridad** (`www/img/limen_logo_hex.jpg`) en el banner superior y pantalla de login con `mix-blend-mode: screen` y flotación suave.
- Degradado continuo desde negro profundo a la izquierda hacia violeta oficial LIMEN (`#4338ca`/`#818cf8`) a la derecha.
- Animación de barrido tenue tipo bruma (`blur(6px)`) de izquierda a derecha cada 5 segundos sobre el banner superior.

## Build 74 — 2026-12-10
### UI & Features: Banner LIMEN violeta neón flotante + Estados por módulo + 4 Hexágonos Limen Tracer en GPS + Barrido láser de estado + Más controles + Fix header `⚙️`
- **Header limpio:** eliminados hora y badge redundantes para que `LIMEN ONE` + `[Hexágono Alertas]` `[Campana]` `[⚙️ Configuración]` entren holgados en todas las pantallas.
- **Banner Hero LIMEN:** hexágono violeta neón flotando suave con halo de latido (`SISTEMAS LIMEN · En línea`, vira a rojo en pánico/emergencia).
- **Estado propio en cada módulo:** badges independientes en **Mi Alarma** (`ARMADO/DESARMADO`), **Mi GPS** (`ACTIVADO/DESACTIVADO` o `X/Y ONLINE`) y **Cámaras** (`X CÁM.`).
- **4 Hexágonos Limen Tracer en Mi GPS:** `Activar`, `Desactivar`, `Cortar` (con modal propio LIMEN 45° de confirmación) y `Restaurar`, conectados a `limenGPS` vía `POST /api/modulo/gps/comando`.
- **Animación de barrido láser (`#limen-sweep`):** línea luminosa descendente con cambio de color de fondo al activar/desactivar/noche/bypass/cortar/restaurar.
- **Más controles:** botón en **Mi GPS** y **Mis Cámaras** con modal propio LIMEN 45° y descarga controlada vía `/descargas/limen-tracer` y `/descargas/limen-eyes`.

## Build 73 — 2026-12-10
### Feature: Flota GPS Admin + Panel Completo de Configuración (Tema Claro/Oscuro, Idioma, Notificaciones, Ayuda/README, Privacidad/Discreción, Legalidades) + Fix borde superior
- **Mi GPS (Modo Admin):** selector de **Flota GPS instalada** (`X en línea / Y total`) para cambiar entre todos los vehículos de LimenGPS en 1 toque; limpieza de emojis genéricos por íconos Lucide.
- **Fix visual header:** `LIMEN ONE` en 1 línea y ajuste de `--hdr-h` (`72px`) para que el borde superior y bisel 45° de `ESTADO DEL SISTEMA` queden 100% visibles.
- **Configuración (`⚙️`) completa:** Modo Oscuro / Claro persistente, selector de idioma (`Español / English / Português`), habilitación de notificaciones/push, Ayuda y Guía Rápida (`README`), Privacidad y Pedido de Discreción, y Aviso Legal / No Copia (`© 2026 Limen Seguridad`).

## Build 72 — 2026-12-09
### Feature: Video-verificación de Disparos de Alarma (Vinculación Zona ↔ Cámara en Limen One + Bunker Dome + Push FCM desde JANO)
- **Disparo en tiempo real (JANO → `limen-ai` → FCM Push):** cuando se dispara cualquier zona (Contact-ID `100–159`), JANO notifica al instante a `limen-ai`, que consulta `zona_camara_map`, registra la alerta en el **Hexágono de Alertas** y dispara un **push FCM nativo** con la cámara asociada lista para abrir en vivo en 1 toque.
- **Punto de vinculación doble:**
  - En **Bunker Dome** (*Plataformas → Notificaciones → Vinculación Zona de Alarma ↔ Cámara*): el administrador vincula cada zona de cualquier cliente con su cámara de LimenEyes.
  - En **Limen One** (*Mi Alarma → Nombres*): selector directo de cámara por zona (`Z1–Z8` y zonas nombradas) + botón rápido **`Ver`** junto a zonas abiertas/en alarma vinculadas.

## Build 71 — 2026-12-09
### Feature: Notificaciones Push nativas Android (FCM HTTP v1 estilo IMOU — app cerrada / pantalla apagada)
- Integrado `@capacitor/push-notifications` + `google-services.json` (`limen-eyes` / `com.limenseguridad.lima`) + permiso `POST_NOTIFICATIONS` (Android 13+) y canal de alta prioridad `limen_alertas` (`IMPORTANCE_MAX` con sonido, vibración y foto adjunta).
- Registro automático del token FCM del dispositivo en `POST /api/push/register` (`limen-ai`).
- Al recibir una detección de humano/vehículo/intrusión desde el DVR Dahua (vía LimenEyes `:2525`), `limen-ai` dispara el push FCM HTTP v1 con captura JPEG directo a la barra superior de Android; al tocar la notificación se abre directo la cámara en vivo.

## Build 70 — 2026-12-09
### Feature: Botón Hexagonal de Alertas y Detecciones en vivo (Humano/Vehículo Dahua SMD Plus) separado de Notificaciones
- **Separación clara en el header superior:**
  - **Hexágono ámbar/rojo (`#btn-alert-hdr`):** exclusivo para **Alertas de Seguridad y Detecciones** (humano, vehículo, intrusión desde DVR Dahua vía LimenEyes, con captura JPEG efímera en RAM y botón **Ver cámara en vivo**).
  - **Campana (`#btn-notif-hdr`):** exclusiva para **Notificaciones** de Bunker Dome (promociones, novedades, avisos de mora).
- **Banner superior heads-up (`#alert-heads-up`)** con miniatura, sonido de alerta agudo y vibración al detectar un humano/intrusión en vivo.
- Puente en tiempo real `limeneyes` → `limen-ai` (`POST /api/interna/dvr-alert` + `GET /api/alertas-seguridad`, 0 disco / 0 BD, 30 min en RAM).

## Build 69 — 2026-12-09
### Fix Cámaras: Streaming unificado desde LimenEyes (fMP4 H.264 nativo + miniaturas + túnel P2P único)
- `POST /api/camaras/:id/hls` en `limen-ai` ahora delega directo a **LimenEyes** (`subtype: 1`, `web: true` con transcodificación H.264 automática en `go2rtc` y túnel P2P único compartido, evitando peleas de sesión y pantallas negras por H.265).
- Nuevos endpoints `GET /api/camaras/mp4/:stream` (streaming fMP4 nativo para `<video>` en Android WebView con < 1 s de latencia) y `GET /api/camaras/:id/thumb.jpg` (miniaturas previas de LimenEyes).
- Tarjetas de **Mis Cámaras** en **Limen One** ampliadas a 1 columna 16:9 con marco cerrado a 45°, miniatura previa, spinner oficial de 3 anillos y controles nativos con pantalla completa.

## Build 68 — 2026-12-09
### UI: Modal propio Limen One (cero `prompt()` / `alert()` de Android) + limpieza final de emojis y badge 45°
- Eliminados todos los cuadros nativos grises de Android (`prompt()` / `alert()`) y reemplazados por el nuevo **modal propio Limen One (`#limen-modal`)** con marco cerrado a 45°, tipografía `Michroma` + `Exo 2` y paleta oficial `:root`.
- **Anular Zona (Bypass):** ahora muestra las zonas abiertas y nombradas como botones táctiles directos (1 toque para anular) + campo numérico Limen One.
- Reemplazados los últimos emojis genéricos en Mi Alarma (`🔔`, `🟢`, `🔄`, `💾`) por LED de estado + íconos Lucide vectoriales, y convertido el badge `DESARMADO`/`ARMADO` al marco cerrado a 45°.

## Build 67 — 2026-12-09
### Fix visual: Marco cerrado continuo de 1.5px siguiendo las diagonales a 45°
- Implementado doble marco geométrico (`clip-path` exterior + relleno interior `::before` inset `1.5px` con compensación de bisel `13.4px`/`8.4px`) en tarjetas, tiles, botones, modales, teclas PIN e inputs para que el borde sea un polígono cerrado continuo que recorre limpiamente ambas diagonales de 45°.

## Build 66 — 2026-12-09
### Rebrand a Limen One + Sistema de Diseño Perpetuo LIMEN (Michroma / Exo 2 + 2 Esquinas Cruzadas 45°) + Sin IA embebida
- **Limen One:** renombrada la app a **Limen One** (manteniendo `appId: com.limenseguridad.lima` para actualización OTA directa sin reinstalar).
- **LIMA IA separada:** eliminado el panel de chat inferior, botón *Asistente*, saludo de voz y *wake word* continuo para liberar 100% de la pantalla y ahorrar batería/permisos. **Historial** ahora abre directamente los eventos del sistema.
- **Nuevo Sistema de Diseño LIMEN:** tipografía oficial **`Michroma`** (marca/títulos, idéntica al logo `LIMEN SEGURIDAD`) + **`Exo 2`** (UI y lectura), geometría de **2 esquinas cruzadas a 45°** en tarjetas, tiles, botones, inputs y modales, combinada con los **4 hexágonos** en Mi Alarma.

## Build 65 — 2026-12-09
### UI: 4 botones hexagonales estilo LimenGPS en Mi Alarma (Activar, Desactivar, Noche, Bypass)
- Reemplazados los 4 botones rectangulares de control de **Mi Alarma** por 4 **hexágonos táctiles grandes** (`126×140px`, `clip-path: polygon(50% 0%, 100% 25%, 100% 75%, 50% 100%, 0% 75%, 0% 25%)`) estilo **LimenGPS**, con borde luminoso de la paleta oficial LIMA (`--red`, `--green`, `--p`, `--orange`), íconos vectoriales Lucide de `30px` y etiquetas grandes legibles (**Activar**, **Desactivar**, **Noche**, **Bypass**).

## Build 64 — 2026-12-09
### Fix OTA: Firma fija (`ANDROID_DEBUG_KEYSTORE_B64`) y `versionCode` incremental automático
- Restauración de `debug.keystore` fijo desde GitHub Secrets en cada build de CI para mantener la misma firma digital entre versiones y permitir actualizaciones OTA encima sin desinstalar.
- `versionCode` y `versionName` (`2.1.<run_number>`) inyectados automáticamente en `android/app/build.gradle`.

## Build 63 — 2026-12-08
### UI Polish: Campanita compacta de Notificaciones en el header + íconos vectoriales de Bunker Dome (Lucide)
- Removido el bloque grande de Notificaciones de la grilla principal (vuelve la simetría 2×3 limpia) y movido a una **campanita compacta** (`#btn-notif-hdr`) en la barra superior junto a `⚙️` con globito rojo de mensajes sin leer.
- Reemplazados todos los íconos/emojis genéricos en la pantalla principal, menú de módulos y panel de **Mi Alarma** por los **íconos vectoriales exactos de Bunker Dome** (Lucide: `bell-ring`, `map-pin`, `eye`, `home`, `history`, `bot`, `shield-alert`, `lock`, `lock-open`, `moon`, `ban`, `pencil`, `zap`, `check`, `alert`).

## Build 62 — 2026-12-08
### Feature: Botón Notificaciones (Promociones, Novedades, Mora + Imágenes) sincronizado con Bunker Dome
- Nuevo botón **Notificaciones** en la pantalla principal con badge numérico de mensajes sin leer (`#notif-badge`).
- Panel de lectura accesible (tipografía grande y paleta oficial LIMA) con soporte de **imágenes a ancho completo** (tocables para ampliar), etiquetas por tipo (`Promoción`, `Aviso de pago`, `Novedad`, `Alerta`) y fecha.
- Conectado en tiempo real a `GET /api/notificaciones` en `limen-ai` y gestionado desde la nueva sección **Notificaciones** en **Bunker Dome** (con subida de imagen hasta 3.5 MB o URL, envío global o por cliente puntual).

## Build 61 — 2026-12-08
### Feature: Ingreso con Google (OAuth navegador externo + Deep Link `lima://auth`) y Actualización OTA
- **Ingreso con Google:** botón **Continuar con Google** en el login que abre `https://lima.limenseguridad.com/auth-google.html` en el navegador del sistema (`LimaAndroid.openExternal`), verifica el `idToken` de Firebase (`limby-2d1db`) en servidor (`POST /api/auth/google`), y retorna automáticamente a la app vía deep link `lima://auth?token=...` + `GET /api/auth/me`. Si el correo no existe en `usuarios`/`clientes`, registra solicitud pendiente en `solicitudes_acceso_google` (`origen='lima-apk'`).
- **Actualización OTA:** verificación automática al abrir la app (y botón manual en ajustes) contra `GET /api/apk/latest` (GitHub Releases cacheado 5 min). Si hay una versión más nueva que `__BUILD_NUMBER__`, muestra banner con botón **Actualizar** que descarga el APK en 1 toque.

## Build 60 — 2026-12-08
### Polish: Teclado PIN instantáneo (`onpointerdown`, 0ms) y sonidos piezo agudos estilo teclado Intelbras
- Teclas del teclado PIN cambiadas de `onclick` a `onpointerdown` con respuesta visual `.hit` inmediata y `AudioContext` persistente (elimina el retardo táctil de Android WebView).
- Nuevos sonidos piezoeléctricos agudos (`2200–3300 Hz`, onda `triangle` / `square` estilo teclado físico de alarma Intelbras) para tecla, armado, desarmado, PGM y error `bi-bi-bi`.

## Build 59 — 2026-12-08
### UX Accesible (Personas Mayores), Paleta Oficial LIMA, Teclado PIN Pantalla Completa y Sonidos/Vibración
- **Paleta 100% oficial LIMA (`:root`):** eliminados colores genéricos; botones, spinner de 3 anillos y estados de zonas usan estrictamente `--bg2`, `--bg3`, `--p`, `--pL`, `--green`, `--red`, `--amber`, `--cyan`.
- **Tipografía y botones grandes:** pensados para lectura sin esfuerzo en personas mayores (`17–24px` en títulos/estados/botones, `min-height: 58px` en botones de acción, `16px` en zonas).
- **Gran teclado numérico a pantalla completa (`#pin-overlay`):** al tocar **🔓 Desarmar** abre teclado táctil gigante (`32px`, teclas `76px` de alto) en lugar del popup nativo de Android.
- **Sonidos y vibración háptica:** feedback sonoro + vibración diferenciada al pulsar (`sfxTap`), armar (`sfxArm`), desarmar (`sfxDisarm`), PGM (`sfxPgm`) y error (`sfxErr`) + refresco automático de zonas ante error.

## Build 58 — 2026-12-08
### Fix: Separación limpia de bloques Mi Alarma y Mis Cámaras (vinculado directo a LimenEyes)
- Removido el botón de cámaras de dentro de **Mi Alarma** para mantener cada módulo independiente.
- `GET /api/camaras` en `limen-ai` ahora consulta directo la misma tabla `camaras` de **LimenEyes** (incluyendo cámaras compartidas aceptadas en `dispositivos_compartidos`).

## Build 57 — 2026-12-08
### Feature: Mapa embebido en Mi GPS (sin WebGL), Ver Cámaras desde Alarma y Sync Zonas Receptor
- **📍 Mi GPS:** agregado mapa embebido OpenStreetMap (2D sin WebGL) y actualización in-place `🔄` con el spinner de 3 anillos.
- **🔔 Mi Alarma → 📷 Cámaras:** acceso directo para video-verificación en 1 toque.
- **Backend:** `limen-ai` ahora lee `gps_imei` como fallback de `gps_id` y sincroniza nombres de zonas bidireccionalmente con `limen.zonas_cliente` (Limen Receptor); JANO `webServer.js` busca clientes GPS por `gps_imei OR gps_id`.

## Build 56 — 2026-12-08
### Feature: Edición de Nombres de Zonas sincronizada con MySQL (Bunker Dome + Limen Receptor)
- Botón `✏️ Nombres` en la tarjeta de Estado de Zonas para renombrar zonas (Z1–Z8 y soporte hasta Z32) desde LIMA APK.
- Nuevo endpoint `PUT /api/modulo/alarma/zonas` en `limen-ai` que guarda directo en `limen.clientes.zonas` (sin riesgo para la EEPROM de la central).

## Build 55 — 2026-12-08
### UX Estilo Guardian: Zonas en texto limpio (hasta 48 zonas) con nombre personalizado
- Reemplazada la grilla de botones de zonas por una lista de texto limpia debajo de los botones: muestra `✅ Todas las zonas cerradas` o únicamente las zonas abiertas/en alarma/anuladas con su nombre personalizado desde MySQL (`clientes.zonas`).

## Build 54 — 2026-12-08
### UX & Control Completo: Botones Fijos, Spinner 3 Anillos, Zonas, Noche y Anular Zona
- Botones fijos en **Mi Alarma**: al enviar comandos o actualizar ya no se borra el contenido de la pantalla; aparece un indicador compacto con 3 semicírculos concéntricos girando en distintos sentidos y velocidades.
- Nueva grilla de **Estado de Zonas (Z1–Z8+)** debajo de los botones (OK / Abierta / Alarma / Anulada), con toque rápido para anular.
- Agregados los botones **🌙 Noche (Parcial)** y **⊘ Anular Zona (Bypass)**.

## Build 53 — 2026-12-08
### Feature: Control Nativo de Paneles Intelbras (AMT 1000 / AMT 2018 / 4010) vía `0xE9`
- `abrirModuloAlarma(forceLive)`: consulta en paralelo `/api/modulo/alarma/panel` (protocolo nativo `0xE9` vía JANO `:9010`), `/api/modulo/alarma` (eventos receptora) y `/api/modulo/alarma/bridge` (retrocompatible).
- Muestra modelo y firmware del panel en vivo, indicador en línea/offline y botón **🔄 Actualizar**.
- Soporte de **Particiones A/B** dinámicas si el panel está particionado.
- Visualización de **Zonas abiertas y en alarma** en vivo.
- Control de **Salidas Auxiliares PGM 1 y PGM 2** (encender/apagar con estado ON/OFF en tiempo real).
- `comandoAlarma(accion, extra)`: solicita PIN de usuario de 4 dígitos al desarmar y envía comandos explícitos confirmados (sin toggle ciego).
- Backend `limen-ai`: migradas todas las referencias `*.ldtp.com` restantes (`0` pendientes) hacia `bunkerdome.limenseguridad.com`, `gps.limenseguridad.com` y `159.112.139.247:3000`.

## Build 52 — 2026-06-06
### Fix: Botón Ver en Vivo no visible en Android
- cam-overlay: z-index:10 para quedar sobre el elemento video nativo.
- Video template: eliminado atributo autoplay (se activaba sin fuente y creaba surface hardware en WebView que tapaba el overlay).
- El botón Ver en Vivo ahora es visible al cargar la lista de camaras.
- Compatible con Dahua P2P directo (Novello cam1) y DoLynk (Fiorini 8 cams).


## Build 51 - 2026-05-31
### Feature: Modulo Camaras (DoLynk HLS)
- Boton Camaras reemplaza Mi Edificio en la barra lateral derecha.
- abrirModuloCamara(): lista camaras del cliente via GET /api/camaras.
- playCamera(): solicita URL HLS via POST /api/camaras/:id/hls (DoLynk cloud).
- Player con HLS.js (CDN); fallback nativo para Safari/iOS.
- destroyHls() al cerrar el modulo para liberar recursos.
- limen-ai/server.js: reemplazado go2rtc por dolynk.js.

## Build 50 — 2026-05-23
### Feature: VoIP — Comunicación Directa con el Receptor
- socket.io client (CDN 4.7.5) cargado en `<head>`.
- `voipConectar()`: al hacer login, conecta socket.io a `limaguard.ldtp.com/voip` con JWT.
- `voipAtender(data)`: al recibir `voip_llamada` del receptor, auto-responde:
  - getUserMedia(audio) + RTCPeerConnection (STUN Google)
  - Crea answer → emit `voip_answer`
  - ICE candidates enviados vía `voip_ice_apk`
- `voipColgar()`: cierra PC, stream y overlay. Emite `voip_colgar_apk` al receptor.
- Overlay flotante durante llamada activa: "Comunicación Directa — Operador conectado" + botón COLGAR.
- GPS polling: 30s → 15s para mapa más reactivo.
- `usuario_email` enviado al servidor en `POST /api/asistencia`.

## Build 49 — 2026-05-23
### Fix: regresión visual + Pedido de Ayuda (correcto)
- **REGRESIÓN REVERTIDA**: el build 48 había introducido una copia vieja de index.html
  que restauró el matrix rain, texto "LIMA" en la esfera, diamante de circuito y
  elipses orbitales — todos eliminados desde el build 23.
- Base correcta restaurada desde build 46 (V3 Shield, diseño limpio).
- Feature Pedido de Ayuda portado correctamente sobre la base limpia:
  - Botón "Pedir Ayuda" en el modal de pánico → `accionAyuda()` (flujo propio)
  - `confirmarAyuda()`: obtiene GPS, POST `/api/asistencia`, guarda `_asistenciaId`
  - Polling GPS cada 30s mientras asistencia activa
  - Pantalla "AYUDA ENVIADA" con botón "Estoy bien — Cancelar ayuda"
  - `cancelarAyuda()`: POST `/api/asistencia/:id/cancelar`, limpia interval

## Build 48 — 2026-05-22 ⚠ REGRESIÓN
- Pedido de Ayuda agregado sobre copia OLD del index.html → restauró efectos
  eliminados (matrix, LIMA text, diamante, elipses). Revertido en build 49.

## Build 47 — 2026-05-22
- Retry de build 46 por falla de infraestructura GitHub Actions.

## Build 46 — 2026-05-22
- Fix splash screen negro en Android.
- Fix mic NotReadableError en Android.

## Build 45 — 2026-05-22
- Fix botón HABLAR: feedback visual inmediato antes del await getUserMedia.

## Build 44 — 2026-05-21
- Fix LimaVoiceActivity: envía campo 'texto' al servidor (antes enviaba 'mensaje').

## Build 43 — 2026-05-21
- Fix widget Ayuda cold-start: guarda acción pendiente en SharedPreferences.

## Build 42 — 2026-05-21
- Widget Ayuda: salta opciones de pánico, va directo a confirmar.

## Build 41 — 2026-05-21
- Fix YAML: merge de patch LimaVoiceActivity en un solo comando.

## Build 40 — 2026-05-20
- Reemplaza vozContinua por botón PTT (push-to-talk).
- Agrega widget LimaVoiceActivity.

## Build 39 — 2026-05-20
- Widgets separados: SOS Ayuda (2×2) + Mic Lima (2×1).

## Build 29 — 2026-05-04
- Rediseño V3 Shield: data-lima-state, shield SVG, bg glow, colores por estado.
- **Elimina matrix rain** (caracteres cayendo en el fondo).

## Build 23 — 2026-05-01
- **Elimina**: texto LIMA dentro de la esfera, diamante de circuito, elipses
  orbitales animadas, anillos neon extra.
- Saludo LIMA solo en primer login (localStorage key por usuario).
- Botón cerrar sesión movido a la sección de configuración.

## Build 2 — 2026-04-23
- Rediseño: añade diamante de circuito, texto LIMA, botones neon, matrix rings.
  (Todo eliminado progresivamente entre builds 10 y 29.)

## Build 1 — 2026-04-23
- Versión inicial: Lima APK con Capacitor + GitHub Actions.
