# Changelog

Todos los cambios notables de **eMulek** (`plugin.video.emulek`) y **Repositorio eMulek** (`repository.emulek`).

## `repository.emulek` — v1.0.1 (2026-12-26)
- Actualizada la URL oficial del repositorio a `https://raw.githubusercontent.com/salamanderken/eMulek/main/repo/`.
- Incrementada la versión a `1.0.1` para forzar la actualización limpia desde `1.0.0` en Kodi.

## `plugin.video.emulek` — v0.6.6 (2027-01-02)
- **Motor BitTorrent alineado con prácticas de clientes modernos (`libtorrent` / `rqbit` / `anacrolix/torrent`):**
  - `bt_engine.py`:
    - **Cola de peticiones adaptativa por par** (`compute_adaptive_queue_depth`): escala entre `16` y `128` bloques de `16 KiB` según velocidad EWMA × RTT y límite `reqq` anunciado en BEP 10 (en lugar de `48` fijo).
    - **Cancelación real (`MSG_CANCEL`)** con seguimiento de dueños por bloque (`block_owners`) en *endgame*, verificación de pieza, completado por WebSeed, *seek* y *snubbing*.
    - **Velocidad EWMA por par y *snubbing***: los pares atascados bajan su pipeline a `1` petición canario y cancelan/liberan sus bloques para pares rápidos; además se impide duplicar conexiones por IP normalizada (eximiendo loopback) y por `peer_id`.
    - **BEP 6 Fast Extension** (`HAVE_ALL`, `HAVE_NONE`, `REJECT_REQUEST`, `ALLOWED_FAST`) enviando `MSG_HAVE_NONE` obligatorio tras el handshake para compatibilidad estricta con clientes basados en `libtorrent`.
    - **Keep-Alive periódico** cada `75 s` de inactividad de envío y ciclo de announce correcto (`started` → periódico respetando `min interval`/`interval` → `completed`).
  - `bt_mse.py`: **Cifrado MSE/PE bidireccional** (DH 768-bit + RC4-drop1024 reutilizando `RC4Cipher`), con `prefer_plain` por defecto y *fallback* automático a MSE/PE en conexiones salientes (y en resolución `magnet:` BEP 9), prefiriendo `CRYPTO_PLAINTEXT` tras handshake ofuscado cuando ambos lo ofrecen para ahorrar CPU ARM en Android TV.
  - `bt_webseed.py` + `torrent.py`: **WebSeeds HTTP/HTTPS (BEP 19)** (`url-list` y `&ws=`/`&as=` en `magnet:`) con peticiones `Range` contiguas (hasta `2 MiB`), reserva anti-duplicado entre mirrors y ensamblado/verificación SHA-1 completa en piezas frontera multifichero; también soporte `&x.pe=` en `magnet:`.
  - `bt_dht.py` + `bt_metadata.py` + `plugin.py`: **caché persistente `dht_nodes.json`** con deduplicación anti-Sybil (`/24` IPv4 y `/48` IPv6), verificación estricta `(tx_id, src_ip, src_port)`, ordenación por RTT, `node_id` persistente y arranque sin DNS cuando hay caché caliente.
  - `bt_tracker.py`: `numwant=200`, `compact=1`, `no_peer_id=1`, lectura de `min interval` y errores UDP BEP 15 (`action=3`).
  - `cleanup.py`: limpieza de archivos `.info` / `.info.tmp` de caché de magnets.
- **Evaluación uTP (BEP 29):** descartado en Python puro sobre ARM 32-bit (`Mi Box`) por sobrecarga del GIL; se prioriza TCP + MSE/PE + WebSeeds + DHT persistente.
- **Verificación:** `98/98` tests unitarios/integración OK (`tests/test_bt_modern.py`) y prueba real en directo en **Xiaomi Box (`MiTV-AFMU0`, Android 14, Kodi 21.2 Omega)** con magnet de 13 GB (`dht_nodes.json` vivo, reproducción fluida y `0` errores).

## `plugin.video.emulek` — v0.6.5 (2027-01-01)
- **Corregido bloqueo/congelación de Kodi al abrir magnets grandes con miles de pares:**
  - `bt_engine.py`: nuevo seguimiento `_connecting_peers` para contabilizar también los hilos en `sock.connect()` dentro del límite `MAX_CONCURRENT_PEERS` (antes solo se contaban pares ya conectados, lo que podía lanzar cientos de hilos simultáneos contra IPs muertas y saturar el GIL/CPU en Mi Box).
  - `bt_engine.py`: selección **aleatoria** de pares desconocidos (priorizando siempre `good_peers` por bytes recibidos) en lugar de ordenarlos alfabéticamente por IP (`1.x.x.x`, `101.x.x.x`, `102.x.x.x`), y timeout de `connect()` reducido a `2,0 s`.

## `plugin.video.emulek` — v0.6.4 (2027-01-01)
- **Corregido error «sin pares BEP 9» en magnets grandes (metadatos `> 1 MiB`):**
  - `bt_metadata.py`: nuevo `_SharedMetadataState` que comparte la descarga de piezas `ut_metadata` (BEP 9) entre **24 pares en paralelo** en lugar de exigir todas las piezas a un único par dentro de `5 s` (en archivos de 13 GB con `67` piezas de `16 KiB` cada par solo alcanzaba a enviar parte de ellas antes de expirar).
  - `bt_metadata.py` + `plugin.py`: caché local verificada por SHA-1 (`torrents/<HASH>.info`) para abrir instantáneamente cualquier magnet ya resuelto en visitas posteriores, y timeout total ampliado a `45 s`.
- **88 tests unitarios** (88/88 OK).

## `plugin.video.emulek` — v0.6.3 (2027-01-01)
- **Optimización importante de velocidad y arranque en enlaces `magnet:` / BitTorrent:**
  - `bt_metadata.py`: resolución de metadatos BEP 9 en *streaming* (empieza a pedir `ut_metadata` desde el primer tracker que responda en lugar de esperar a que todos terminen/expiren), DHT en paralelo tras 1,5 s si faltan pares, y **`left=1`** en el announce (antes `left=0`, lo que hacía que algunos trackers nos trataran como *seeder* y ocultaran otros *seeders*).
  - `bt_engine.py`:
    - Pipeline dinámico de **`16 MiB`** entre todo el enjambre cuando la pieza actual está lista (antes limitado a 8 piezas fijas = solo `2 MiB` en torrents con piezas de `256 KiB` como archivos de 13 GB).
    - `BT_MAX_INFLIGHT_PER_PEER` ampliado de `24` a **`48`** bloques (`768 KiB` en vuelo por par) y `MAX_CONCURRENT_PEERS` de `28` a **`48`**.
    - Expulsión rápida de pares atascados (*choked* > 18 s o sin enviar bloques > 15 s) con *cooldown* largo (`90–120 s` para pares caídos vs `15 s` para buenos) para no bloquear huecos con IPs muertas.
    - *Endgame* urgente desde `1,0 s` (hasta `6` bloques) y DHT disparado cuando hay menos de `6` pares *unchoked*.
  - `bt_tracker.py`: hasta `16` trackers en paralelo con timeout por defecto de `3,5 s`.

## `plugin.video.emulek` — v0.6.2 (2026-12-31)
- **Corregido definitivamente el cierre `SIGSEGV` al pulsar Atrás dos veces durante la reproducción en Android TV (Kodi 21.2 ARM 32-bit):**
  - `plugin.py`: los elementos del **Historial** se reproducen ahora en modo directo (`direct="1"`, sin `IsPlayable="true"` ni `setResolvedUrl`). Esto evita que Kodi relance en segundo plano `GetDirectory(?action=history)` + `DialogBusy.xml` al salir de pantalla completa y elimine la condición de carrera con el segundo Atrás rápido.
  - `plugin.py`: las actualizaciones periódicas de `DialogProgressBG` (ED2K, BitTorrent y AceStream) solo se envían cuando la interfaz está en pantalla completa o en OSD/progreso (`12005`, `12901`, `10138`, `10142`), evitando colisiones en el hilo gráfico durante las transiciones de ventana `VideoFullScreen` → `MyVideoNav`.
  - Verificado en vivo en Xiaomi Box (`MiTV-AFMU0`, Android 14): **10/10 rondas** de doble Atrás rápido (`0,30 s`–`0,70 s`) superadas sin ningún cierre (`v0.6.1` caía en la ronda 1).
- **Web local (`service.py`, `web_ui.py`, `resources/web/index.html`):**
  - Al subir un archivo `.torrent` desde la Web local, ahora solo se guarda en el **Historial** (sin reproducirlo automáticamente ni cerrar el QR).
  - Añadida insignia dinámica con la versión instalada del add-on junto al título `eMulek para Kodi` (servida vía `/api/status` desde `addon.xml`).

## `plugin.video.emulek` — v0.6.1 (2026-12-31)
- **Corregido cierre inesperado (`SIGSEGV`) de Kodi al pulsar Atrás dos veces reproduciendo un torrent en Android TV:**
  - `addon.xml` + `plugin.py`: activado `<reuselanguageinvoker>true</reuselanguageinvoker>` junto con caché de instancia `xbmcaddon.Addon` e IP local (`_get_lan_ip`), evitando crear/destruir subintérpretes CPython (`Py_NewInterpreter` / `Py_EndInterpreter`) y eliminando el bloqueo `DialogBusy` de ~1,5 s al navegar hacia atrás mientras el motor de streaming está activo.
  - `bt_tracker.py`, `bt_metadata.py`, `upnp.py`: reemplazado `concurrent.futures.ThreadPoolExecutor` por colas ligeras `queue.Queue` + `threading.Thread(..., daemon=True)`, evitando hooks globales `atexit` incompatibles con subintérpretes embebidos en Kodi 21 (CPython 3.11).
  - `bt_engine.py`: reducido el bloqueo del GIL en dispositivos ARM de 32 bits mediante ruta rápida `0xFF` para *bitfields* de *seeders*, enfriamiento de selección en vacío (`next_pick_at`) y límite ajustado de pares concurrentes (`28`).
- **87 tests unitarios** (87/87 OK).

## `plugin.video.emulek` — v0.6.0 (2026-12-31)
- **Persistencia y recarga de mejores fuentes (*Save/Load Sources*):**
  - `ed2k_engine.py`: guarda en `<hash>.part.ranges.json` los 40 mejores pares clasificados por bytes subidos, `UserHash` y soporte RC4, priorizándolos al reanudar un vídeo para arrancar a máxima velocidad de inmediato.
  - `bt_engine.py`: nuevo estado `<hash>.part.bt_state.json` que conserva piezas SHA-1 ya verificadas y los 40 mejores pares IPv4/IPv6 para reanudación instantánea (incluido en `cleanup.py`).
- **Kad2 endurecido con `nodes.dat` vivo persistente + DirectCallback UDP (`kad.py`):**
  - Filtro anti-Sybil de máximo **1 nodo por subred `/24`**, medición de RTT, oleadas adaptativas (`0,40 s`–`1,15 s`) y escritura atómica en `nodes.dat` v2 de los nodos vivos verificados.
  - Soporte `OP_DIRECTCALLBACKREQ` (`0x35`) cifrado por UDP para solicitar conexión inversa a fuentes Kad tras firewall (`source_type = 6`).
- **Mapeo de puertos PCP (RFC 6887) + NAT-PMP (RFC 6886) en paralelo con UPnP (`upnp.py`):**
  - Carrera paralela entre PCP, NAT-PMP (puerto UDP `5351`) y UPnP IGD con detección de IP pública real frente a CG-NAT (`100.64.0.0/10`) o doble NAT.
- **BitTorrent IPv6 Dual-Stack (`torrent.py`, `bt_tracker.py`, `bt_dht.py`, `bt_metadata.py`, `bt_engine.py`):**
  - Soporte completo de `peers6` (BEP 7), trackers HTTP/UDP IPv6, nodos DHT `nodes6` (BEP 32), intercambio PEX `added6` (BEP 11), `ut_metadata` sobre IPv6 y listener TCP dual-stack (`::` + IPv4).
- **85 tests unitarios** (85/85 OK).

## `plugin.video.emulek` — v0.5.2 (2026-12-30)
- **Corregida espera de 20 s tras llenar el buffer y cierre prematuro al arrancar vídeos MKV/MP4 (`Buffermode 4` / `CFileCache`):**
  - `http_proxy.py`: las sondas de índice al final del archivo (`Cues` de Matroska / `moov` de MP4 en los últimos `8 MiB`) ahora notifican `on_probe_request` inmediatamente en lugar de quedarse bloqueadas sin avisar al motor (lo que provocaba timeout de 20 s en `CCurlFile` y que `CFileCache` marcara `EndOfInput()`, cerrando el vídeo a los ~2 s).
  - `ed2k_engine.py` y `bt_engine.py`: nuevo `prioritize_probe()` no destructivo (descarga con prioridad máxima y *endgame* los bloques del índice EOF sin mover el cabezal de reproducción secuencial), prefetch automático del final desde `2 MiB` (antes `16 MiB`, superior al buffer por defecto de `15 MiB`) aunque `_priority_offset` avance, y alineación estricta a límites de parte ED2K (`9,28 MiB`).
  - `plugin.py`: verificación/espera breve del índice final durante el prebuffer y seguimiento de actividad real del cliente HTTP (`session.is_client_active`) para no cerrar el proxy durante aperturas o *seeks* largos.
- **Validación de formatos reproducibles (`ed2k.py`):** rechazo inmediato con mensaje claro si se envía un enlace `ed2k://` no multimedia (p. ej. `.pdf`, `.zip`, `.exe`).

## `plugin.video.emulek` — v0.5.1 (2026-12-29)
- **Multiidioma (Kodi):** restaurado el sufijo `(Ko-fi · entrar para QR)` en la opción de invitar a un café en los 6 idiomas (`es`, `en`, `fr`, `de`, `it`, `pt`).
- **Web UI (móvil):** mejorada la maquetación responsive de las listas M3U guardadas en pantallas `<= 600 px` y botón **«Probar lista»** más compacto en todos los idiomas.

## `plugin.video.emulek` — v0.5.0 (2026-12-28)
- **Soporte multiidioma completo (`resources/lib/i18n.py`):** añadido **Español** (`es_es`, `es_mx`, `es_ar`), **Inglés** (`en_gb`), **Francés** (`fr_fr`), **Alemán** (`de_de`), **Italiano** (`it_it`) y **Portugués** (`pt_pt`, `pt_br`) con detección automática de idioma en Kodi y selector manual `ui_language` en Ajustes y en la **Web UI**.
- **AceStream:** si el canal termina el *prebuffer* sin pares disponibles, muestra un aviso claro (`Canal sin pares o no disponible`) y detiene el stream limpiamente.

## `plugin.video.emulek` — v0.4.3 (2026-12-28)
- **AceStream:** añadido bucle de *prebuffer* en vivo en el diálogo de progreso (estado, pares, velocidad `kB/s` y progreso) antes de lanzar el reproductor, con cancelación rápida y `stop_stream` automático si se aborta.

## `plugin.video.emulek` — v0.4.2 (2026-12-28)
- **Listas M3U en Web UI:** cancelación real de descarga/parseo (`M3uCancelled` + `cancel_event`), reporte de progreso adaptativo, **renombrado de listas guardadas** (`on_rename_m3u`) y **escritura atómica** (`tmp` + `os.replace`) para evitar corrupción de datos.

## `plugin.video.emulek` — v0.4.1 (2026-12-28)
- **Progreso en tiempo real al cargar listas M3U / M3U8:** `fetch_m3u_url` y `parse_m3u_text` reportan avance (`progress_cb`) en fases de descarga y parseo hacia la Web UI.
- **Aviso legal:** añadida sección de aviso legal neutral en el `README.md` (el add-on no aloja ni proporciona contenido ni enlaces de terceros).

## `plugin.video.emulek` — v0.4.0 (2026-12-28)
- **Actualizador integrado desde la Web local (`resources/lib/update_check.py`):** detecta automáticamente si hay una nueva versión del add-on o si falta instalar `repository.emulek`, mostrando el aviso en la Web UI (`/api/update`).
- **Instalación en 1 clic (`/api/update/install`):** descarga e instala la actualización del add-on o el repositorio oficial y dispara `UpdateLocalAddons` en Kodi.
- **8 nuevos tests unitarios** (73/73 OK).

## `plugin.video.emulek` — v0.3.4 (2026-12-28)
- **Listas M3U / IPTV / VOD gigantes:** límite ampliado a **`200 MB`**, `timeout=120 s` y lectura por bloques de `256 KiB`.
- **Paginación y filtrado en servidor en la Web UI** (`_m3u_groups` y `_page_m3u_entries` por búsqueda, grupo, `offset` y `limit`), evitando bloquear el navegador del móvil en listas con miles de canales.

## `plugin.video.emulek` — v0.3.3 (2026-12-28)
- **Diálogo QR en Kodi (`_QrDialog`):** añadido fondo oscuro opaco y tarjeta centrada con borde sutil (`_ensure_solid_bmp`), evitando que el texto del menú de Kodi se transparente por detrás del código QR y la URL.
- Añadidas capturas reales del menú principal y el diálogo QR de Kodi al `README.md`.

## `plugin.video.emulek` — v0.3.2 (2026-12-28)
- **Web local:** añadido botón **«Pegar»** en el campo de enlaces (añadiendo en nueva línea si ya hay contenido) y en el campo de URL **M3U / M3U8**, usando `navigator.clipboard.readText()` con fallback a `execCommand('paste')` y aviso claro si el navegador bloquea el portapapeles sobre HTTP.

## `plugin.video.emulek` — v0.3.1 (2026-12-28)
- **Mejoras en listas M3U / M3U8:** límite ampliado a **`50 MB`**, `timeout=60 s`, descompresión **`gzip`** automática, `User-Agent: VLC/3.0.20 LibVLC/3.0.20` y cuerpo JSON de hasta **`32 MB`** en la Web UI.
- **Reproducción de streams más rápida:** nuevo helper `detect_stream_mime()` para informar el tipo MIME a Kodi y evitar sondas `HEAD` / `Content-Lookup` innecesarias (`.m3u8`, `.ts`, `.mp4`, `.mkv`, `.mpd`).

## `plugin.video.emulek` — v0.3.0 (2026-12-28)
- **Soporte de listas M3U / M3U8 en la Web local:** nuevo módulo `resources/lib/m3u.py` con parser de `#EXTINF`, grupos, logos y cabeceras `#EXTVLCOPT` (límite de seguridad `5 MiB`), compatible con entradas `ed2k://`, `magnet:?`, `acestream://` y streams `http/https/rtmp/rtsp/mms/udp`.
- Integración completa en `service.py`, `web_ui.py` y la interfaz web para cargar, filtrar y reproducir canales/enlaces de listas M3U/M3U8 directamente en Kodi.
- Nuevos tests unitarios en `tests/test_m3u.py`.

## `plugin.video.emulek` — v0.2.0 (2026-12-28)
- **Salto a rama `0.2.x` (SemVer):** consolida los motores autónomos **ED2K** (Kad2, RC4, UPnP, `OP_FILESTATUS`), **BitTorrent** (`magnet:`, `.torrent`, DHT, PEX, TCP entrante), **AceStream** (externo), optimización para **dispositivos con poco almacenamiento** (ventana deslizante + *hole-punching*), **Web UI + QR**, gestión de historial y limpieza de temporales.
- **Puerto de la Web local más estable:** nuevo puerto fijo poco común **`28473`** (en lugar de `65221`) con **fallback automático** si ya está ocupado por otra aplicación en Kodi / Android TV.

## `plugin.video.emulek` — v0.1.34 (2026-12-27)
- **Gestión del historial en Kodi y Web UI:** opción para **eliminar enlaces individuales** (`history_delete` / menú contextual y `/api/history/delete`) y **vaciar el historial completo** (`history_clear` y `/api/history/clear`).
- Actualizada la descripción dentro del add-on (`addon.xml`) y del repositorio para destacar la **optimización para dispositivos con poco almacenamiento** (Android TV / Fire TV / Mi Box).

## `plugin.video.emulek` — v0.1.33 (2026-12-27)
- **Eliminado crash nativo de Kodi (`CPythonInvoker::stop` / `PyEval_ReleaseThread`) al adelantar o salir al menú:** el ciclo de vida de los motores (`Ed2kEngine`, `TorrentEngine`, `LocalStreamProxy` y telemetría) se aloja ahora en el servicio persistente `service.py`, de modo que `default.py` finaliza siempre con `0` hilos en segundo plano.
- **Saltos adelante y atrás instantáneos sin cortes en BitTorrent y ED2K:**
  - `http_proxy.py`: control de generación de peticiones `Range` (`claim_request` / `is_latest_request`, respetando sondas EOF de `Cues` MKV) para que conexiones antiguas de `CFileCache` no pisen el offset del nuevo salto, más reintento/fallback a puerto efímero si `65220` sigue cerrándose.
  - `bt_engine.py`: cancelación inmediata (`MSG_CANCEL` + `_seek_generation`) de bloques antiguos al saltar, foco de todos los pares en `start_piece` hasta verificarla, modo *endgame* (`1,5 s`) para piezas grandes (`4 MiB`), pipeline de `24` bloques/par y purga automática de `_worker_threads`.
  - `ed2k_engine.py`: liberación inmediata de bloques `_in_flight` lejanos en `prioritize_offset()` al saltar `>= 2 MiB`.
  - `plugin.py`: espera real de arranque (`_wait_for_playback_start` hasta `20 s`), tolerancia a microcortes en *seek*, `|connection-timeout=60` para `CCurlFile` y uso de `InfoTagVideo` en Kodi 20+.

## `plugin.video.emulek` — v0.1.32 (2026-12-27)
- **Estabilidad al arrancar / actualizar en Kodi:** carga *lazy* de `xbmcaddon.Addon()` en `plugin.py` (`_LazyAddon`) para evitar `RuntimeError: Unknown addon id 'plugin.video.emulek'` durante actualizaciones automáticas en segundo plano.
- **Servicio más robusto (`service.py`):** espera con reintentos si el add-on se está actualizando, `try/except OSError` con reintentos al iniciar la web local (puerto `65221`) y protección en la limpieza al inicio.

## `plugin.video.emulek` — v0.1.31 (2026-12-27)
- **BitTorrent con conexiones TCP entrantes:** añadido `_accept_loop`, mapeo UPnP y nuevos ajustes `bt_tcp_port` / `bt_upnp`.
- Actualizada la descripción del add-on (`addon.xml`) y del repositorio para mencionar **AceStream** manteniendo el foco en enlaces `ed2k://`.

## `plugin.video.emulek` — v0.1.30 (2026-12-27)
- **BitTorrent más rápido y resiliente:** arranque paralelo de trackers y DHT con callback en streaming (`on_peers`) y soporte de **PEX (BEP 10/11)** para intercambiar pares directamente.

## `plugin.video.emulek` — v0.1.29 (2026-12-27)
- **Carga diferida (*lazy imports*) en `plugin.py`:** al abrir el menú de eMulek o arrancar `service.py` ya no se importan `ed2k_engine`, `bt_engine`, `kad`, `upnp`, `http_proxy`, `qrcode_gen`, `torrent`, `acestream` ni `amule_client` hasta que realmente se necesitan. Evita bloqueos de `importlib` / `DialogBusy` en Android TV y hace que el arranque/cierre de `service.py` y la apertura del menú sean instantáneos.

## `plugin.video.emulek` — v0.1.28 (2026-12-27)
- **Soporte para enlaces y hashes AceStream** vía motor externo **Ace Stream Engine** (API HTTP puerto `6878`), compatible con Windows, Linux y Android TV.
- Nuevo módulo `resources/lib/acestream.py` con parser de enlaces `acestream://<40-hex>`, URLs `/ace/getstream?id=...`, `/ace/manifest.m3u8?id=...` y **hashes sueltos de 40 caracteres hex** (con soporte multilínea y deduplicación).
- Nueva categoría en Ajustes **«AceStream (Externo)»** (URL del motor, formato **MPEG-TS / HLS**, timeout y botón de prueba de conexión) y opción **«Probar conexión Ace Stream Engine»** en el menú principal.
- Reproducción en Kodi con telemetría en segundo plano (`speed_down`, pares) y parada automática (`method=stop`) al finalizar el vídeo.
- Soporte completo en la **Web local** (pegar enlaces o hashes AceStream, contador, filtro y etiqueta `AceStream` en el historial).

## `plugin.video.emulek` — v0.1.27 (2026-12-27)
- Añadida opción de limpieza de archivos `.torrent` guardados en Kodi y en la Web UI.

## `plugin.video.emulek` — v0.1.26 (2026-12-27)
- Añadida la opción **«Invítame a un café (Ko-fi)»** al final del menú principal de Kodi, con diálogo QR hacia `https://ko-fi.com/emulek`.
- Actualizada la descripción del add-on (`addon.xml`) y del repositorio para reflejar el soporte de **BitTorrent (`magnet:` y `.torrent`)** junto a `ed2k://`.

## `plugin.video.emulek` — v0.1.25 (2026-12-27)
- Corregida la codificación de URL (*percent-encoding*) del nombre de archivo en `LocalStreamProxy` para evitar fallos de reproducción en `CCurlFile` de Kodi con nombres con espacios o caracteres especiales.

## `plugin.video.emulek` — v0.1.24 (2026-12-27)
- Etiquetas visuales y contadores de tipo (**eMule / Torrent / Magnet**) en el historial, tanto en la **Web UI** como en **Kodi**.

## `plugin.video.emulek` — v0.1.23 (2026-12-27)
- Soporte completo en la **Web UI** para pegar enlaces `magnet:?` y subir archivos `.torrent` directamente (`/api/torrent`).

## `plugin.video.emulek` — v0.1.22 (2026-12-27)
- **Motor BitTorrent en Python puro integrado (`.torrent` y enlaces `magnet:`):**
  - Parser bencode y `.torrent`, trackers HTTP/UDP, motor TCP BEP 3 con verificación SHA-1.
  - Parser de enlaces `magnet:` y descarga de metadatos `ut_metadata` (BEP 9/10).
  - Descubrimiento descentralizado de pares vía **DHT (BEP 5)** en Python puro.
  - Liberación *sparse* para bajo espacio en disco (*low-disk hole-punch*) y reproducción directa desde Kodi y la Web UI.

## `plugin.video.emulek` — v0.1.20 (2026-12-26)
- **Conservación garantizada del puerto `4662` (`HighID`) al cambiar de película:** señalización inmediata `emulek_active_stream` entre invocaciones de Kodi para cerrar el listener anterior en `< 0,5 s` + reintento de `bind(preferred)` hasta `3 s` antes de caer a un puerto efímero.
- **Tope de adelanto previo a la parte 0 (`2 * ED2K_PART_SIZE` ≈ 19,5 MB) y separación `32-bit` / `64-bit` en archivos `> 4 GiB`:** mientras aún no haya llegado la cabecera, los pares sin parte 0 solo adelantan la parte 1; además, el prefetch del final (`EOF > 4 GiB`) espera a completar los primeros `16 MB` y nunca mezcla bloques `< 4 GiB` en paquetes `OP_REQUESTPARTS_I64`.

## `plugin.video.emulek` — v0.1.19 (2026-12-26)
- **TCP plano sin sobrecarga de CPU en Android TV (con fallback automático a RC4):** en Android 7+ el namespace Bionic bloquea `dlopen("/system/lib/libcrypto.so")`, por lo que cifrar 30+ pares simultáneos en Python saturaba la CPU del Mi Box (`183%`). Ahora se usa TCP plano por defecto (`0%` CPU de cifrado, alcanzando **`30+ MB/s`**) y RC4 únicamente cuando el par lo exige (`RequiresCryptLayer`) o como fallback automático si falla el handshake plano.
- **Ventana deslizante anti-llenado de disco en Android TV (`low_disk_mode`):** limita la descarga adelantada a `96–320 MiB` por delante del punto de reproducción cuando el archivo completo no cabe con holgura y adelanta el *sparse hole-punching* (`< 750 MiB` libres, desde `48 MiB` reproducidos) para que descargas a `20–30 MB/s` nunca agoten el almacenamiento interno del Mi Box.

## `plugin.video.emulek` — v0.1.18 (2026-12-26)
- **Corregido bug crítico de protocolo ED2K (`OP_REQUESTFILENAME` vs `ExtReqVer=2`):** anunciábamos `ExtendedRequestsVer=2` en `CT_EMULE_MISCOPTIONS1` pero enviábamos `OP_REQUESTFILENAME` de 16 bytes sin `part_status` ni `complete_sources_count`, provocando que el 95 % de clientes eMule/aMule lanzaran `CInvalidPacket("Wrong size on extended info packet")` y cortaran la conexión antes de procesar `OP_STARTUPLOADREQ` (pasando de `1–2` pares activos a **`22–41` pares simultáneos** y velocidades de varios MB/s).
- **Portado `BlockRequestDepth` de `amule-org/amule` (`RequestPacing.h`):** pipeline dinámico de bloques (`3` hasta `24` bloques en vuelo según BDP del par) y eliminación del `SO_RCVBUF` fijo de 256 KiB para permitir el auto-escalado de ventana TCP del kernel.
- **RC4 nativo vía `libcrypto.so`** en Android/Linux (con autodiagnóstico y fallback en Python puro), reduciendo el uso de CPU en Mi Box 4 de `131%` a `32–42%`.
- **Telemetría de velocidad en vivo** durante la reproducción (`DialogProgressBG`) y modo de espera sin cierre brusco cuando se agota temporalmente el buffer.

## `plugin.video.emulek` — v0.1.17 (2026-12-26)
- Parseo de `OP_FILESTATUS` (`0x50`) en el motor autónomo para pedir a cada par únicamente partes que realmente posee (evita bloqueos en `0 kB/s` con `up=1` cuando a un par le falta la parte 0).
- Mensaje claro en el diálogo de progreso (`Esperando parte 0 (X.X MB de otras partes)`) y `total=X.X MB` en el log cuando se descargan partes adelantadas mientras llega el inicio del archivo.

## `plugin.video.emulek` — v0.1.16 (2026-12-26)
- Persistencia de rangos descargados del motor autónomo en `.part.ranges.json` para reanudar descargas y streaming al instante tras pausar, reiniciar o cambiar de episodio.

## `plugin.video.emulek` — v0.1.15 (2026-12-26)
- **Cliente Kad2 en Python puro** para búsqueda descentralizada de fuentes (`nodes.dat` v1/v2/v3 con caché local, `KADEMLIA2_REQ`, `KADEMLIA2_SEARCH_SOURCE_REQ`, `KADEMLIA2_SEARCH_RES` y cifrado UDP RC4).
- Nuevos ajustes para activar/desactivar Kad2 y configurar el puerto UDP (`4672`).
- Telemetría de fuentes Kad2 en pantalla durante el buffering.

## v0.1.14 (2026-12-26)
- Expuestos el puerto TCP autónomo (HighID) y el interruptor de UPnP en los Ajustes de Kodi.

## v0.1.13 (2026-12-26)
- Rediseño de la Web UI local con estilo compacto (modo claro/oscuro), contador de enlaces pegados y filtro en historial.

## v0.1.12 (2026-12-26)
- Soporte para pegado multilínea de enlaces `ed2k://` (temporadas completas).
- Corregido fallo en `/api/add` en modo autónomo y mejor manejo de errores en respuestas JSON.

## v0.1.11 (2026-12-26)
- Traducciones completas al español en todos los archivos `strings.po` (`es_es`, `es_mx`, `es_ar` y fallback `en_gb`).

## v0.1.10 (2026-12-26)
- Corregido cooldown excesivo en pares tras desconexiones transitorias.
- Suprimido el traceback de `amulecmd` cuando se usa el modo autónomo.

## v0.1.9 (2026-12-26)
- Corregido crash del diálogo QR en Kodi Android (`useCache` no soportado), nombre único de BMP temporal y log de errores.

## v0.1.8 (2026-12-26)
- Añadido listener entrante HighID con mapeo UPnP IGD, `userhash.dat` persistente, callbacks LowID, búsqueda global UDP y liberación *sparse* para dispositivos con poco espacio.

## v0.1.7 (2026-12-26)
- Añadido botón de limpieza manual de archivos `.part` directamente desde Ajustes.

## v0.1.6 (2026-12-26)
- Corregidos opcodes ED2K (`OP_QUEUERANKING`, `_I64`), descriptor de archivo persistente sin buffer, mejoras de rendimiento en RC4/`RangeTracker` y ajuste de buffers TCP.

## v0.1.5 (2026-12-26)
- Autocierre del diálogo QR cuando empieza la reproducción o se envía un enlace desde la Web UI.

## v0.1.4 (2026-12-26)
- Corregido el orden de bits de formato del código QR (ISO/IEC 18004) para escaneo fiable.

## v0.1.3 (2026-12-26)
- Añadida ofuscación RC4, Source Exchange v2 (SX2), reensamblado de partes comprimidas `zlib` y script `build_zip.py` compatible con Kodi.
- Renombrado completo del proyecto y del ID del add-on a `eMulek` (`plugin.video.emulek`).

## v0.1.2 / v0.1.1 / v0.1.0 (2026-12-26)
- Versión inicial del add-on, icono personalizado `512×512`, motor ED2K autónomo en Python puro, descarga automática de `server.met`, Web UI local con QR, limpieza de `.part` y proxy HTTP local con soporte `Range`.
