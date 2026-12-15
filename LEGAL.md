# Legal, descifrado y distribución

## 1. Principios

- Ni el repositorio ni las descargas contienen el ejecutable del juego, sus
  datos, firmware de Sony ni otros activos con copyright del juego.
- El usuario debe poseer una copia legítima de Ridge Racer 7 (BCES00009).
- El port no incluye RPCS3 ni depende de él.

## 2. El ejecutable del juego

El `EBOOT.BIN` del disco va cifrado y el port necesita su contenido. Hasta la
v0.0.8 lo descifraba el usuario por su cuenta. Desde la v0.1.0 lo hace el
instalador, en el PC del usuario y a partir de su propio `EBOOT.BIN`:

- el instalador lleva los datos de descifrado de **ese único archivo**, no las
  claves generales de la consola, y no sirve para otros juegos;
- el archivo de entrada y el resultado se comprueban por su huella SHA-256;
- el resultado se queda en el PC del usuario y no se envía a ningún sitio.

La legalidad de descifrar una copia propia depende de cada país; es
responsabilidad del usuario comprobarlo.

## 3. Para desarrollo

Las herramientas de análisis esperan el ELF descifrado en
`RR7-Native/game/EBOOT.ELF`. No se distribuye.

## 4. Distribución

### Permitido

- Distribuir el código fuente y los binarios compilados del port (MIT).
- Distribuir herramientas propias y documentación.
- Distribuir shaders propios, configuración e iconos originales.

### No permitido

- Distribuir `EBOOT.BIN`, `EBOOT.ELF`, `RR7.DAT`, `.nub`, `.pam`, texturas,
  modelos, música ni voces.
- Incluir firmware, código propietario de Sony/Namco o las claves generales de la consola.
- Empaquetar los activos extraídos en el instalador.

### Instalación del usuario

El instalador copia los datos de la ISO o carpeta del usuario y verifica que es
la versión correcta. Nunca descarga activos del juego de Internet.

### Autoría

Max Racer 7 es obra de **ilesraider**. Las versiones oficiales van firmadas
digitalmente y solo se publican en
[github.com/kensaiken/max-racer-7](https://github.com/kensaiken/max-racer-7/releases).

## 5. Atribuciones

| Proyecto | Uso | Licencia |
|---|---|---|
| [sp00nznet/ps3recomp](https://github.com/sp00nznet/ps3recomp) | runtime, lifters, HLE, backend RSX | MIT |
| [Nenkai/RRUnpacker](https://github.com/Nenkai/RRUnpacker) | referencia de formato `.DAT`/RRLZ | MIT |
| [vgmstream](https://github.com/losnoco/vgmstream) | referencia de formato `.nub` | permisiva (ver repo) |
| [RPCS3](https://github.com/RPCS3/rpcs3) | referencia de comportamiento PAMF | GPLv2 (no se copia código) |
| [FFmpeg](https://ffmpeg.org) | decodificación MPEG-2/ATRAC3plus | LGPL/GPL según build; se carga en runtime |
| Digital Foundry | análisis técnico 1080p60 | cita editorial |

`ps3recomp` declara explícitamente que no contiene código GPL de RPCS3; este
proyecto mantiene la misma política.

## 6. Marcas

“Ridge Racer”, “Ridge Racer 7”, “PlayStation” y “Cell” son marcas de sus
respectivos propietarios. Este proyecto no está afiliado a Sony, Bandai Namco ni
NVIDIA.
