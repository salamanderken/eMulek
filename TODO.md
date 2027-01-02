# TODO — Próximas mejoras de eMulek

## Motor BitTorrent (alinear con prácticas de clientes modernos: libtorrent / rqbit / anacrolix)
- [x] **Cola de peticiones adaptativa por par (`request queue depth`)**: escalar entre `16` y `128` bloques de `16 KiB` según velocidad medida × RTT en lugar de un `48` fijo (`compute_adaptive_queue_depth` + soporte `reqq` de BEP 10).
- [x] **Cancelación real (`MSG_CANCEL`) en *endgame***: registrar dueño por bloque y cancelar copias duplicadas en cuanto llega el primero (y en *seeks*, verificación de pieza y WebSeeds).
- [x] **Velocidad EWMA por par y *snubbing***: puntuar pares por `kB/s` reales, expulsar/degradar pares lentos en la pieza urgente (pipeline = 1 y liberación de bloques) y evitar duplicados por IP y `peer_id`.
- [x] **Caché persistente de nodos DHT (`dht_nodes.json`)**: análoga a `nodes.dat` en Kad2 (deduplicación anti-Sybil `/24` y `/48`, RTT y `node_id` persistente) para acelerar arranque cuando fallan los trackers.
- [x] **Parámetros de announce óptimos**: enviar `numwant=200`, `compact=1` y `no_peer_id=1` en trackers HTTP/UDP, más ciclo de eventos `started` → periódico → `completed` y lectura de `min interval` / errores UDP.
- [x] **Cifrado MSE/PE (ofuscación BitTorrent)** y **WebSeeds (BEP 19)** cuando el `.torrent` o el `magnet:` (`&ws=`) los incluya (`bt_mse.py` bidireccional con fallback plano + `bt_webseed.py` con `Range` contiguo + BEP 6 Fast Extension).
- [x] *(Evaluado CPU en Mi Box)*: **uTP (BEP 29)** descartado en Python puro sobre ARM 32-bit (`Mi Box`, GIL compartido con Kodi UI/demuxer): procesar datagramas UDP de `~1400 B` con ACKs/retransmisión LEDBAT en espacio de usuario multiplica ~10–15× las llamadas Python por MiB frente a `recv()` TCP del kernel (`64–256 KiB` por syscall). Se prioriza TCP + MSE/PE (`CRYPTO_PLAINTEXT` preferido tras handshake ofuscado) + WebSeeds + DHT persistente.

## Pendiente de release
- [x] Commit y push a GitHub de los cambios locales (`v0.6.0` – `v0.6.6`).
