# Changelog

Todos los cambios notables de **eMulek** (`plugin.video.emulek`) y **Repositorio eMulek** (`repository.emulek`).

## `repository.emulek` — v1.0.1 (2026-12-26)
- Actualizada la URL oficial del repositorio a `https://raw.githubusercontent.com/salamanderken/eMulek/main/repo/`.
- Incrementada la versión a `1.0.1` para forzar la actualización limpia desde `1.0.0` en Kodi.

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
