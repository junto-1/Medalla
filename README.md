# Medalla

Clipper de instant-replay para Windows, escrito en Rust. Graba un buffer circular continuo en disco y, al pulsar un atajo global, guarda los últimos segundos como un `.mp4` listo para compartir — con audio del sistema y del micrófono mezclados, y un overlay opcional de webcam.

Incluye **Medalla Studio** (`medalla-gui.exe`): una interfaz gráfica completa para explorar clips, ajustar la configuración y controlar el motor en vivo.

## Características

- Captura de pantalla por Windows Graphics Capture, sin inyectar nada en el juego.
- Codificación por hardware: HEVC por defecto con fallback automático a H.264.
- Buffer circular en disco: uso de RAM constante sin importar la duración del clip.
- Audio mezclado: loopback del sistema + micrófono (ganancia y dispositivo configurables).
- Overlay de webcam picture-in-picture opcional (la cámara se libera de verdad al apagarlo).
- Detección de juegos en pantalla completa (`record_mode = "game_only"`).
- Icono en bandeja: guardar clip, pausar/reanudar, toggle de webcam, abrir carpeta y salir.
- Medalla Studio: bóveda de clips con thumbnails y hover-scrubbing, reproductor con loop A–B y velocidad variable, ajustes visuales con probador de hotkeys, telemetría del motor y consola de log en vivo.

## Instalación

**Opción A — Junto Hub** (recomendado):

```powershell
irm https://raw.githubusercontent.com/junto-1/junto-hub/main/install.ps1 | iex
```

Elige `medalla` en el menú.

**Opción B — manual:** descarga `Medalla-v0.1.0-win64.zip` desde [Releases](https://github.com/junto-1/Medalla/releases), descomprímelo y ejecuta `medalla-gui.exe` (o `medalla.exe` para solo el motor en bandeja).

**Requisitos:** Windows 10/11 x64 y GPU con codificador de vídeo por hardware (HEVC o H.264).

## Uso rápido

1. Ejecuta `medalla-gui.exe`.
2. Pulsa **End** para guardar el último clip (atajo configurable en `%APPDATA%\medalla\config.toml`).
3. Los clips quedan en la carpeta configurada; ábrelos y gestiónalos desde Studio.

## Código fuente / Patreon

Medalla es *source-available*: el código fuente completo está disponible para supporters en [Patreon](https://www.patreon.com/c/Junto777). El binario de este repositorio es gratuito.
