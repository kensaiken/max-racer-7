<p align="center">
  <img src="assets/banner.webp" alt="Max Racer 7 - Native Port" width="100%">
</p>

# Max Racer 7

🇬🇧 [English](README.md) · 🇪🇸 **Español**

Port nativo a PC (Windows) del juego de carreras de PS3 **Ridge Racer 7**,
hecho por recompilación estática del ejecutable con un runtime C/C++ propio
(basado en [ps3recomp](https://github.com/sp00nznet/ps3recomp)). No es un
emulador: el código del juego se traduce a código nativo x86-64 y el render
va por DirectX 12 (o Vulkan).

> **Versión v0.1.4 — alfa.**
> Se instala con unos clics y va a 60 fps estables en menús y carreras, pero
> quedan fallos y no se ha comprobado de principio a fin.

## Novedades de la v0.1.4

- **Arreglado:** con la generación de fotogramas, a veces aparecían manchas
  oscuras y trozos del escenario rotos durante un instante.
- **Menos memoria de la tarjeta gráfica** en los circuitos más cargados.
- **Pantallas que no son 16:9:** la barra de título ya no aparece sobre las
  franjas negras a pantalla completa.

## Novedades de la v0.1.3

- **NVIDIA DLSS con modos:** DLAA (máxima calidad), Calidad, Equilibrado y
  Rendimiento, en F1 > Avanzado, con DirectX 12 y con Vulkan.
- **Arreglado:** la memoria de la tarjeta gráfica crecía con cada carrera.
- **AMD FSR 3 con Vulkan en ventana:** ritmo mucho más regular en pantallas de
  120 Hz.

Vulkan está comprobado en NVIDIA. En AMD e Intel sigue en pruebas. DirectX 12 es
la opción por defecto.

## Novedades de la v0.1.2

- **Arreglado:** al activar el nitro, el marcador y los filtros desaparecían
  durante unos fotogramas.
- **Pantallas que no son 16:9:** a pantalla completa la imagen mantiene su
  proporción, con franjas negras. Para estirarla: F1 > Pantalla > «Imagen a
  pantalla completa».

## Novedades de la v0.1.1

- **Generación de fotogramas mucho mejor:** ahora se mueve toda la escena.
- **AMD FSR 3 también con Vulkan** y **NVIDIA DLSS también con DirectX 12**.
- **FSR 3 más ligero:** usa menos procesador.
- **Arreglado:** puntos, manchas y cortes en la llama del nitro, el marcador que
  se deformaba y las bajadas de FPS con la generación de fotogramas.
- **Arreglado:** las pantallas de vídeo del circuito se congelaban a partir de la
  segunda vuelta.
- **Arreglado:** huecos en voces y música. Tu propia música suena más alta.

## Novedades de la v0.1.0

- **Instalador y launcher nuevos.** Solo hace falta tu copia del juego (ISO o
  carpeta). Ya no se necesitan RPCS3, `EBOOT.elf` ni Visual C++.
- **Actualizaciones desde el launcher**, que también importa tus partidas.
- **Tu propia música:** hasta 20 canciones (MP3, M4A, WMA, WAV, FLAC) en el
  Disco 2 del selector del juego.
- **Selector de idioma** (F1 > Sistema): inglés, francés, alemán, italiano y
  español, con textos y voces. El menú F1 también está ya en inglés.
- **Generación de fotogramas** (de 60 a 120 fps): AMD FSR 3 en cualquier
  tarjeta o NVIDIA DLSS en RTX 40/50. *En pruebas.*
- **Vulkan** y **NVIDIA DLSS (DLAA)**. *En pruebas.*
- **Imagen más nítida:** SMAA, nitidez, escalado AMD FSR 1 y realce de color.
- **Todo desbloqueado** (opcional), en una partida aparte.
- **Menú F1 rediseñado**, en 4 pestañas.
- **Arreglado:** voces y música entrecortadas tras varios minutos de juego.
- **Arreglado:** el cuelgue del logo (0 de 30 arranques en las pruebas), el
  parón del primer nitro de cada carrera, "Borrar datos", que colgaba el juego,
  y objetos que faltaban en escenas muy cargadas.
- Unos 5 segundos menos de carga por carrera.

Historial completo: [Releases](https://github.com/kensaiken/max-racer-7/releases).

## ❤️ Apoya el proyecto

Si quieres que el port siga avanzando con nuevas actualizaciones, puedes
apoyarlo en Patreon:

**👉 [patreon.com/cw/ilesraider](https://www.patreon.com/cw/ilesraider/membership)**

## Autor y descarga oficial

**Max Racer 7 — por ilesraider.** La única descarga oficial es la de este
repositorio: [github.com/kensaiken/max-racer-7/releases](https://github.com/kensaiken/max-racer-7/releases).
Es gratis. Si lo has bajado de otro sitio, puede estar modificado o presentarse
como obra de otra persona.

Cada versión va **firmada digitalmente por ilesraider** (ECDSA P-256). El
instalador, el launcher y el juego comprueban esa firma y muestran «Copia
oficial, firmada por ilesraider», o un aviso si los archivos se han modificado.
El launcher tampoco instala actualizaciones sin una firma válida.

Para comprobarlo a mano, compara esto con el `SHA256SUMS.txt` de la versión:
`certutil -hashfile MaxRacer7_Instalador_v0.1.4.exe SHA256`

## Instalación

1. Descarga `MaxRacer7_Instalador_v0.1.4.exe` de
   [Releases](https://github.com/kensaiken/max-racer-7/releases).
2. Ábrelo y elige tu copia del juego (ISO o carpeta).
3. Pulsa **INSTALAR** y después **JUGAR**.

**No incluye el juego.** Necesitas tu propia copia original (disco europeo
**BCES00009**), descifrada. Guía completa: [INSTALACION.md](INSTALACION.md).

## Estado (v0.1.4)

| Área | Estado |
|---|---|
| Instalador, launcher y actualizaciones | OK |
| Menús y HUD | OK |
| Carreras en 3D | Funcionan, con algún fallo gráfico |
| Velocidad | 60 fps estables (hasta 120 con generación de fotogramas) |
| Audio (música, efectos, voces) | OK |
| Tu propia música | OK |
| Vídeos | OK, con algún fallo ocasional |
| Pantallas de vídeo del circuito | OK (arregladas en la v0.1.1) |
| NVIDIA DLSS (DLAA, Calidad, Equilibrado, Rendimiento) | OK |
| Generación de fotogramas | OK, con algún fotograma suelto imperfecto |
| Vulkan | OK en NVIDIA; en pruebas en AMD e Intel |

Para grabar con OBS usa **Captura de ventana**.

## Requisitos

- Windows 10/11 de 64 bits y 8,4 GB libres
- GPU con DirectX 12
- Mando XInput recomendado (también funciona con teclado, ver [INSTALACION.md](INSTALACION.md#controles))
- Generación de fotogramas: monitor de 120 Hz o más

## Reportar fallos

Abre un [issue](https://github.com/kensaiken/max-racer-7/issues) con una
descripción, tu GPU y el archivo `juego\informe_error.txt` (o `juego\log_err.txt`)
de la carpeta de instalación.

## Documentos técnicos

- `INFORME_FASE4A.md` — bitácora técnica de la primera puesta en marcha (noviembre).
- `ESTADO.md` — estado y pendientes.
- `INFORME_FASE1.md`, `PLAN_FASE2.md`, `FORMATOS.md`, `COMPILACION.md`, `DEPURACION.md`, `LEGAL.md`.

## Aviso legal

Proyecto no oficial, sin afiliación con Bandai Namco ni Sony. Ni el
repositorio ni las descargas incluyen el ejecutable del juego, sus datos,
texturas, música, vídeos ni firmware: todo eso sale de la copia del propio
usuario. "Ridge Racer" es marca de Bandai Namco; "PlayStation" es marca de
Sony Interactive Entertainment. Más detalles en [LEGAL.md](LEGAL.md).
