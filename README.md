<div align="center">
  <img src="repository.emulek/icon.png" alt="eMulek Logo" width="140" />
  <h1>eMulek</h1>
  <p><strong>Streaming directo de enlaces <code>ed2k://</code> de eMule en Kodi 19+ (también compatible con <code>magnet:</code>, <code>.torrent</code> y <code>acestream://</code>).</strong></p>

  <p>
    <a href="https://github.com/salamanderken/eMulek/releases"><img src="https://img.shields.io/badge/plugin-v0.5.0-2ea44f?style=flat-square" alt="Plugin v0.5.0" /></a>
    <a href="https://github.com/salamanderken/eMulek/raw/main/repo/zips/repository.emulek/repository.emulek-1.0.1.zip"><img src="https://img.shields.io/badge/repository-v1.0.1-0969da?style=flat-square" alt="Repository v1.0.1" /></a>
    <img src="https://img.shields.io/badge/Kodi-19%2B%20(Matrix%20%7C%20Nexus%20%7C%20Omega)-17b2e7?style=flat-square&logo=kodi&logoColor=white" alt="Kodi 19+" />
    <img src="https://img.shields.io/badge/Python-3.x%20(puro)-3776ab?style=flat-square&logo=python&logoColor=white" alt="Python 3" />
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-yellow?style=flat-square" alt="MIT License" /></a>
    <a href="https://ko-fi.com/emulek"><img src="https://img.shields.io/badge/Ko--fi-Apoya%20eMulek-FF5E5B?style=flat-square&logo=ko-fi&logoColor=white" alt="Apoya eMulek en Ko-fi" /></a>
  </p>
</div>

---

## ¿Qué es eMulek?

**eMulek** (`plugin.video.emulek`) es un add-on de vídeo para **Kodi 19+** (Android TV, Fire TV, Windows, Linux) inspirado en Torrenter/Elementum centrado en la reproducción directa de enlaces **`ed2k://` de eMule** mediante un motor ED2K autónomo en Python puro (sin instalar aMule aparte), además de soporte opcional para `amuled` externo. Está **optimizado para dispositivos con poco almacenamiento** (Android TV / Fire TV / Xiaomi Mi Box) mediante ventana deslizante y liberación automática de espacio ya reproducido, y también permite abrir enlaces **`magnet:`**, archivos **`.torrent`** y enlaces/hashes **`AceStream`**.

Este repositorio aloja el **repositorio oficial de Kodi (`repository.emulek`)** para instalar y mantener actualizado el add-on automáticamente desde tu TV.

---

## ¿Por qué eMulek? (Qué lo hace diferente)

Para torrents siempre han existido opciones como Elementum o Torrenter, pero para **enlaces `ed2k://` (eMule)** en Kodi lo habitual era montar un `amuled` aparte en un NAS o PC — algo muy incómodo o inviable en Android TV / Fire TV. **eMulek** resuelve eso de raíz:

- **Sin instalar aMule aparte (Python puro):** motor ED2K completo integrado en el propio add-on (sin binarios compilados ni servidores externos). Funciona en cualquier **Kodi 19+** (Android TV, Fire TV, Windows, Linux) con `Kad2`, `RC4`, `server.met`, *Source Exchange* v2, `UPnP` (`HighID`) y `OP_FILESTATUS`.
- **Pensado para aparatos con poco disco duro:** combina **ventana deslizante + liberación *sparse* (`fallocate PUNCH_HOLE`)** en `ext4`, permitiendo reproducir películas grandes (`>4 GiB`) en un Mi Box o Fire TV con muy poco espacio libre sin llenar el dispositivo.
- **Todo en uno desde el móvil:** aunque su corazón es **`ed2k://`**, también abre **BitTorrent** (`magnet:` y `.torrent` con DHT/PEX), **AceStream** y **listas M3U / M3U8**. Todo se gestiona desde una **Web local (puerto `28473`) con código QR** y botones de **Pegar** sin usar el mando de la TV.
- **Base técnica sólida y estable:** proxy HTTP `Range` con control de saltos, motores aislados en `service.py` (evita crashes de hilos en Kodi), **77 tests unitarios** y repositorio oficial con actualizaciones automáticas.

| Capacidad | Otros add-ons | eMulek |
| --- | :---: | :---: |
| Streaming directo `ed2k://` sin `amuled` externo | ❌ | ✅ |
| Funciona en Android TV / Fire TV (Python puro) | ⚠️ Requiere binario/NAS | ✅ |
| Liberación automática de espacio (`PUNCH_HOLE`) | ❌ | ✅ |
| `magnet:` / `.torrent` (DHT + PEX) | ✅ | ✅ |
| `AceStream` y listas `M3U / M3U8` | ❌ | ✅ |
| Web local con QR + gestión desde el móvil | ⚠️ Variable | ✅ |

---

## Capturas de pantalla

<div align="center">
  <img src="docs/screenshots/web-ui-desktop.png" alt="Interfaz web remota de eMulek" width="760" />
  <p><em>Web local de eMulek (puerto <code>28473</code>): pega enlaces <code>ed2k://</code>, <code>magnet:</code> o <code>acestream://</code>, sube <code>.torrent</code>, carga listas <strong>M3U / M3U8</strong> y controla el historial con etiquetas por tipo.</em></p>
</div>

| Menú principal en Kodi | Diálogo QR de la Web local |
| :---: | :---: |
| <img src="docs/screenshots/kodi-menu.png" alt="Menú principal de eMulek en Kodi" width="420" /> | <img src="docs/screenshots/kodi-qr.png" alt="Diálogo QR de eMulek en Kodi" width="420" /> |

---

## Características principales

- **Optimizado para dispositivos con poco disco duro / almacenamiento** (Android TV, Fire TV, Xiaomi Mi Box):
  - **Ventana deslizante** que limita la descarga adelantada cuando el archivo completo no cabe con holgura.
  - **Liberación *sparse* automática (`fallocate PUNCH_HOLE`)** de las partes ya reproducidas en almacenamiento interno `ext4`, evitando llenar el dispositivo incluso con películas grandes (`>4 GiB`).
- **Motor ED2K autónomo en Python puro** — ideal para Android TV / Fire TV ARM64.
  - Ofuscación **RC4 CryptLayer** bidireccional (TCP drop1024 y UDP sin drop).
  - Búsqueda de fuentes en **servidores ED2K** (`server.met` automático), búsqueda global UDP y **Source Exchange v1/v2**.
  - **Cliente Kad2 descentralizado** (`nodes.dat` v1/v2/v3 con caché local) para encontrar fuentes extra sin depender solo de servidores.
  - **UPnP IGD automático** para intentar obtener **HighID** (TCP `4662` / UDP `4672` configurables).
  - Soporte para archivos grandes (`>4 GiB`), descompresión `zlib` multipaquete y liberación *sparse* automática en dispositivos con poco espacio libre.
- **Motor BitTorrent autónomo en Python puro** — reproduce enlaces `magnet:` y archivos `.torrent` directamente sin apps externas.
  - Parser `bencode` y `.torrent`, trackers HTTP/UDP y motor TCP **BEP 3** con verificación SHA-1.
  - Descarga de metadatos `ut_metadata` (**BEP 9/10**) y descubrimiento descentralizado de pares vía **DHT (BEP 5)**.
  - Liberación *sparse* automática en dispositivos con poco espacio libre (*low-disk hole-punch*).
- **Soporte AceStream (externo)** — reproduce enlaces `acestream://`, URLs `/ace/getstream` / `/ace/manifest.m3u8` o hashes hex de 40 caracteres vía Ace Stream Engine (puerto `6878`), en MPEG-TS o HLS con telemetría y parada automática.
- **Proxy HTTP local con bloqueo por `Range` (`206 Partial Content`)** — prioriza los bloques donde adelantas la reproducción.
- **Web remota local + código QR en pantalla** — pega enlaces `ed2k://`, `magnet:` o `acestream://` (individuales o multilínea), sube archivos `.torrent` o **carga listas M3U / M3U8** (por URL o archivo) desde el móvil sin usar el mando de la TV. Etiquetas y contadores **eMule / Torrent / Magnet / AceStream** en el historial.
- **Modo `amuled` externo opcional** — compatible con `amulecmd` si ya tienes aMule corriendo en un NAS o servidor.
- **Limpieza integrada** — borrado de archivos `.part` y `.part.met` al iniciar, al detener o manualmente desde el menú, Ajustes o la web local.

---

## Descarga rápida

| Componente | Versión | Descarga |
| --- | --- | --- |
| **Repositorio eMulek** (recomendado) | `1.0.1` | [`repository.emulek-1.0.1.zip`](https://raw.githubusercontent.com/salamanderken/eMulek/main/repo/zips/repository.emulek/repository.emulek-1.0.1.zip) |
| **Add-on eMulek** (instalación directa) | `0.5.0` | [`plugin.video.emulek-0.5.0.zip`](https://raw.githubusercontent.com/salamanderken/eMulek/main/repo/zips/plugin.video.emulek/plugin.video.emulek-0.5.0.zip) |

---

## Instalación en Kodi

### Opción 1: Añadir fuente en el Explorador de archivos (recomendado)

1. En Kodi ve a **Ajustes → Explorador de archivos → Añadir fuente**.
2. En `<Ninguno>` introduce exactamente esta dirección y ponle nombre **`eMulek`**:

```text
https://salamanderken.github.io/eMulek/
```

> **Importante:** la dirección debe terminar en `.io/eMulek/` (con barra final).

3. *(Asegúrate de tener activado "Orígenes desconocidos" en **Ajustes → Sistema → Add-ons**.)*
4. Ve a **Ajustes → Add-ons → Instalar desde un archivo .zip** → elige **eMulek** → selecciona **`repository.emulek-1.0.1.zip`**.
5. Ve a **Instalar desde repositorio → Repositorio eMulek → Add-ons de vídeo → eMulek** e instálalo.

### Opción 2: Descarga directa del repositorio o del add-on

- **Repositorio:** descarga [`repository.emulek-1.0.1.zip`](https://raw.githubusercontent.com/salamanderken/eMulek/main/repo/zips/repository.emulek/repository.emulek-1.0.1.zip) e instálalo desde **Instalar desde un archivo .zip**.
- **Add-on directo:** descarga [`plugin.video.emulek-0.5.0.zip`](https://raw.githubusercontent.com/salamanderken/eMulek/main/repo/zips/plugin.video.emulek/plugin.video.emulek-0.5.0.zip) e instálalo desde **Instalar desde un archivo .zip**.

---

## Puertos por defecto

| Servicio | Puerto | Protocolo | Configurable |
| --- | :---: | :---: | :---: |
| Proxy HTTP local (`Range`) | `65220` | TCP (`127.0.0.1`) | Sí |
| Web local + QR | `28473` | TCP (`0.0.0.0`) | Sí |
| ED2K entrante (HighID) | `4662` | TCP | Sí |
| Kad2 (búsqueda de fuentes) | `4672` | UDP | Sí |

---

## Estructura del repositorio

```text
.
├── repo/
│   ├── addons.xml
│   ├── addons.xml.md5
│   └── zips/
│       ├── plugin.video.emulek/
│       │   └── plugin.video.emulek-0.5.0.zip
│       └── repository.emulek/
│           └── repository.emulek-1.0.1.zip
├── repository.emulek/
│   ├── addon.xml
│   └── icon.png
├── CHANGELOG.md
├── LICENSE
└── README.md
```

### URLs internas de Kodi

- **Info:** `https://raw.githubusercontent.com/salamanderken/eMulek/main/repo/addons.xml`
- **Checksum:** `https://raw.githubusercontent.com/salamanderken/eMulek/main/repo/addons.xml.md5`
- **Datadir:** `https://raw.githubusercontent.com/salamanderken/eMulek/main/repo/zips/`

---

## Solución de problemas

- ***"No se pudo conectar al repositorio"***: Si tenías instalada la versión `1.0.0`, instala `repository.emulek-1.0.1.zip` encima y reinicia Kodi para limpiar la caché del repositorio.
- **Estado `LowID`**: Si tu router tiene doble NAT (IP WAN privada `192.168.x.x`), UPnP solo abrirá el puerto en el router secundario. Abre el puerto TCP `4662` y UDP `4672` hacia tu dispositivo en el router principal.
- **Poco espacio en Android TV / Fire TV**: Activa la limpieza automática al detener o pulsa **Limpiar archivos .part ahora** en Ajustes o en la web local.
- **Uso en móvil o tablet (Android / iOS)**: eMulek está pensado principalmente para **Android TV / Fire TV / PC** con la web abierta desde otro dispositivo. Si instalas Kodi en el mismo móvil o tablet y cambias al navegador para abrir la web local, el sistema puede suspender Kodi en segundo plano y cortar la conexión (especialmente en iOS/iPadOS). Para usarlo cómodamente en móvil/tablet: usa **pantalla dividida** (tablets Android), abre la web desde **otro dispositivo**, o usa el menú propio del add-on dentro de Kodi. En Android también ayuda configurar la batería de Kodi en **«Sin restricciones»**.

---

## Apoyar el proyecto

Si **eMulek** te resulta útil y quieres apoyar su desarrollo, puedes invitarme a un café en [Ko-fi](https://ko-fi.com/emulek) ☕ (sin necesidad de registrarse).

## Historial de cambios

Consulta [CHANGELOG.md](CHANGELOG.md) para ver todas las versiones y mejoras.

## Aviso legal

**eMulek** es una herramienta de software neutral y de código abierto para la reproducción de flujos y protocolos P2P/streaming (`ed2k://`, `magnet:`, `.torrent`, `acestream://`, `M3U`/`M3U8`). El add-on **no aloja, indexa, busca ni proporciona ningún tipo de contenido**, ni incluye enlaces o listas de terceros. Cada usuario es exclusivamente responsable de los enlaces que añade y reproduce, así como de cumplir la legislación vigente sobre derechos de autor en su país.

## Licencia

Distribuido bajo licencia [MIT](LICENSE) — © 2026 **kenyto**.
