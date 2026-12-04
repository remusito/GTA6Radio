# 📻 Radio ESP para GTA VI (PS5)

Pon **tus propias canciones** y **15 emisoras de radio españolas** dentro de la rueda de radio de GTA VI.

Aparece una emisora nueva llamada **Radio ESP** con dos listas:

- **Radios**: LOS40, Cadena Dial, Rock FM, M80, Cadena 100, Radiolé, Cadena SER… (necesitan internet)
- **Mi música**: las canciones que tú metas

> ### ⭐ Basado en el mod original de mastersword64
>
> Este proyecto es una **versión modificada** de **[GTA6-FM](https://github.com/mastersword64/GTA6-FM)**, creado por **[mastersword64](https://github.com/mastersword64)**.
> Todo el trabajo difícil es suyo: meter la emisora en la rueda de radio del juego, reproducir el audio y las emisoras por internet.
> Aquí solo se han añadido cambios encima (las emisoras españolas, las dos listas, los controles y los textos en español).
> **Si te gusta, dale una estrella ⭐ al [proyecto original](https://github.com/mastersword64/GTA6-FM).**
>
> Modificado por **remusito**.

---

## 🎬 Así se ve

![Cambiando de canción y de emisora en la rueda de radio](docs/demo.gif)

| Radios | Mi música |
|---|---|
| ![Chocolate FM en la rueda](docs/radio_chocolatefm.jpg) | ![Melendi en la rueda](docs/mimusica_melendi.jpg) |
| ![LOS40 Dance en la rueda](docs/radio_los40dance.jpg) | ![Estopa en la rueda](docs/mimusica_estopa.jpg) |

📹 **[Ver el vídeo completo (1:53)](https://github.com/remusito/GTA6Radio/releases/download/v1.0/RadioESP_GTA6_demo.mp4)**

Debajo de los logos sale lo que está sonando: el nombre de la emisora o el de tu canción.

---

## ✅ Lo que necesitas

1. Una **PS5 con jailbreak** que pueda lanzar payloads (`.elf`), por ejemplo con **pldmgr** o un cargador en el puerto 9021.
2. Un **servidor FTP** activo en la PS5 (puerto 2121, normalmente).
3. **GTA VI versión 01.002.001**. Con otras versiones puede no funcionar.
4. Un ordenador con un programa de FTP, por ejemplo **[FileZilla](https://filezilla-project.org/)** (gratis).

---

## 📥 Qué descargar

Entra en **[Releases](../../releases)** y descarga estos archivos:

| Archivo | Para qué sirve |
|---|---|
| `GTA6Radio.elf` | El mod |
| `stations.txt` | La lista de emisoras españolas |
| `radio.txt` | Los ajustes (botones, volumen…) |
| `meta.json` | Solo si usas **pldmgr** |

---

## 🛠️ Instalación (solo la primera vez)

### 1. Conecta el ordenador a la PS5 por FTP

En FileZilla pon:

- **Servidor:** la IP de tu PS5 (la ves en *Ajustes → Red → Ver estado de la conexión*)
- **Puerto:** `2121`
- Usuario y contraseña: vacíos

### 2. Copia los archivos

En la PS5 crea la carpeta **`/data/gta6-fm/`** y copia dentro:

```
/data/gta6-fm/stations.txt
/data/gta6-fm/radio.txt
/data/gta6-fm/(tus canciones .mp3)
```

Y el mod:

- **Con pldmgr:** crea la carpeta `/data/pldmgr/payloads/local/GTA6Radio/` y copia dentro `GTA6Radio.elf` y `meta.json`.
- **Con otro cargador:** solo necesitas tener a mano `GTA6Radio.elf` para enviarlo.

### 3. Lánzalo

1. Abre **GTA VI** y espera a estar jugando.
2. Lanza **GTA6Radio** desde pldmgr (o envía `GTA6Radio.elf` al puerto 9021).
3. Saldrá el aviso **"Radio ESP by remusito lista"**.
4. Súbete a un coche, abre la rueda de radio y elige **Radio ESP**.

> ⚠️ Lánzalo **siempre con el juego ya abierto**. Al cerrar GTA el mod se para solo a los pocos segundos.

---

## 🎮 Controles

Manteniendo la **cruceta IZQUIERDA** (la rueda de radio abierta) con **Radio ESP** seleccionada:

| Botón | Qué hace |
|---|---|
| **△ Triángulo** | Siguiente emisora / canción |
| **○ Círculo** | Anterior |
| **□ Cuadrado** | Cambiar entre **Radios** y **Mi música** |
| **L2** | Recargar canciones y emisoras (después de añadir canciones nuevas) |

Al cambiar sale un aviso en pantalla con el nombre de lo que suena.

---

## 🎵 Añadir tus canciones

1. Copia las canciones por FTP a **`/data/gta6-fm/`**.
2. Dentro del juego pulsa **izquierda + L2**. Saldrá *"Recargado: X canciones, Y radios"*.

Reglas importantes:

- ✅ Formatos que funcionan: **MP3, FLAC, WAV, OGG**
- ❌ **No funcionan M4A / AAC** (lo que suele salir al bajar música de YouTube). Conviértelas antes a MP3, por ejemplo con un conversor online o con:
  ```
  ffmpeg -i cancion.m4a -b:a 192k cancion.mp3
  ```
- 📁 Las canciones tienen que estar **sueltas** en `/data/gta6-fm/`, **sin subcarpetas**.
- 🏷️ Ponles nombre tipo **`Artista - Canción.mp3`**: ese nombre es el que sale en pantalla.
- 💾 También puedes usar un **USB** con una carpeta `radio/` en la raíz.

---

## 📻 Cambiar las emisoras

Edita `stations.txt` (una emisora por línea):

```
Nombre de la emisora=http://direccion-del-stream
```

Solo sirven emisoras que:

- empiecen por **`http://`** (no `https://`)
- emitan en **MP3**
- sean una dirección **directa** (sin redirecciones)

Puedes buscar emisoras en [radio-browser.info](https://www.radio-browser.info/). Después pulsa **izquierda + L2** en el juego para recargar.

> Kiss FM, Europa FM, Onda Cero y las de RNE **no funcionan** porque solo emiten por https o en otro formato.

---

## ❓ Problemas

| Problema | Solución |
|---|---|
| No aparece Radio ESP | Lánzalo con el juego ya abierto. Comprueba que tu GTA VI es la versión 01.002.001. |
| "Radio ESP ya esta en marcha" | Ya está funcionando. Espera unos segundos tras cerrar GTA antes de volver a lanzarlo. |
| No sale mi canción | Mira que sea MP3/FLAC/WAV/OGG, que no esté en una subcarpeta y pulsa izquierda + L2. |
| Una emisora no suena | Puede haber cambiado de dirección. Pasa a la siguiente con △. |

Si algo falla, el registro está en `/data/gta6-fm/radio.log`.

---

## 👩‍💻 Compilar tú mismo (opcional)

Necesitas Linux, `clang`, `lld` y `llvm` (`sudo apt install clang lld llvm`) y el [PS5 Payload SDK](https://github.com/ps5-payload-dev/sdk/releases):

```bash
make SDK=/ruta/al/ps5-payload-sdk
```

Cambios respecto a GTA6-FM original:

- Dos listas separadas (Radios / Mi música) y botones configurables en `radio.txt`
- Controles con △ ○ □ L2 manteniendo la cruceta izquierda
- Recarga de canciones y emisoras sin reiniciar
- Se para solo al cerrar GTA VI
- Nombre "Radio ESP" y avisos en español
- 15 emisoras españolas comprobadas

## 🙏 Créditos

- **[GTA6-FM](https://github.com/mastersword64/GTA6-FM)** de **mastersword64**: el mod original en el que se basa todo esto. Todo el mérito de la integración con el juego y del reproductor es suyo.
- **[VI-Patch](https://github.com/ZiZc3/VI-Patch)** de ZiZc3, la investigación de la rueda de radio de GTA VI
- [dr_libs](https://github.com/mackron/dr_libs) y [stb_vorbis](https://github.com/nothings/stb) para leer el audio
- [PS5 Payload SDK](https://github.com/ps5-payload-dev/sdk)
- Las emisoras pertenecen a sus cadenas. Solo se enlazan sus emisiones públicas en directo.

Para uso personal en consolas con jailbreak. No modifica archivos del juego: todo funciona en memoria y desaparece al reiniciar.
