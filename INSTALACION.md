# Instalación de Max Racer 7 (v0.1.1)

🇬🇧 [English](INSTALL.md) · 🇪🇸 **Español**

## 1. Requisitos

- Windows 10 u 11 de 64 bits y 8,4 GB libres.
- Tarjeta gráfica con DirectX 12.
- Tu copia original de Ridge Racer 7 para PS3, **versión europea BCES00009**,
  en ISO descifrada o en una carpeta que contenga `PS3_GAME`.

Nada más: ya no se necesitan RPCS3, `EBOOT.elf` ni Visual C++.

## 2. Instalar

1. Descarga `MaxRacer7_Instalador_v0.1.1.exe` de
   [Releases](https://github.com/kensaiken/max-racer-7/releases).
2. Ábrelo. Si Windows muestra «Windows protegió su PC», pulsa *Más información →
   Ejecutar de todas formas*: el programa no lleva el certificado de pago de
   Microsoft. Comprueba que la ventana dice **«Copia oficial, firmada por
   ilesraider»**.
3. Elige tu ISO o carpeta, o arrástrala a la ventana. El instalador comprueba
   que es la versión correcta.
4. Elige dónde instalar y pulsa **INSTALAR**.

Los datos se copian de tu disco, así que la ISO no hace falta para jugar.

## 3. El launcher

Abre **Ridge Racer 7** desde el acceso directo del escritorio.

| Botón | Qué hace |
|---|---|
| JUGAR | Arranca el juego |
| Buscar actualizaciones | Descarga e instala la última versión; conserva partidas, ajustes y música |
| Mi música | Abre la carpeta de tus canciones |
| Importar partidas | Trae partidas y ajustes de una versión anterior |
| Abrir carpeta | Abre la carpeta de instalación |
| Reparar | Restaura archivos dañados o modificados |
| Desinstalar | Quita el juego; pregunta si conservas las partidas |

### Si vienes de la v0.0.8 o anterior

Instala la v0.1.1, pulsa **Importar partidas** y elige tu carpeta antigua (la que
tiene `MaxRacer7.exe`). Cuando compruebes tus partidas, puedes borrarla.

## 4. Tu propia música

1. Pulsa **Mi música** y copia ahí hasta 20 canciones (MP3, M4A, AAC, WMA, WAV o FLAC).
2. Arranca el juego. Al elegir la música de la carrera, cambia al **Disco 2**.

La carpeta se lee al arrancar: reinicia el juego después de añadir canciones.

## 5. Opciones

Pulsa **F1**, o **L3 + R3** en el mando. Las marcadas con *REINICIO* se aplican al
reiniciar el juego (Avanzado > Reiniciar el juego).

**Idioma:** Sistema > Idioma del juego: inglés, francés, alemán, italiano o
español, con textos y voces. Por defecto usa el de Windows.

El suavizado DLSS y la generación de fotogramas AMD FSR 3 funcionan con DirectX 12
y con Vulkan, y se pueden combinar. La generación de fotogramas NVIDIA DLSS
necesita DirectX 12 y una RTX 40/50.

### Controles

Mando XInput (Xbox) recomendado. Con teclado:

| Tecla | Botón PS3 |
|---|---|
| Flechas | Cruceta |
| Z | ✕ (cruz) |
| X | ○ (círculo) |
| A | □ (cuadrado) |
| S | △ (triángulo) |
| Q / W | L1 / R1 |
| 1 / 2 | L2 / R2 |
| Enter | START |
| Tab | SELECT |
| F11 / Alt+Enter | Pantalla completa |

## 6. Problemas frecuentes

| Síntoma | Solución |
|---|---|
| «Hace falta la versión europea, BCES00009» | Tu copia es de otra región; no es compatible. |
| «ISO cifrada» | Usa una ISO descifrada o la carpeta del disco. |
| «Copia modificada o no oficial» | Descárgala de nuevo de [Releases](https://github.com/kensaiken/max-racer-7/releases). |
| `MaxRacer7.exe` dice que el juego no está instalado | Ese archivo es solo el programa: abre el instalador. |
| El Disco 2 sale en gris | La carpeta de música estaba vacía al arrancar. Añade canciones y reinicia. |
| Pantalla negra o cierre | Abre un [issue](https://github.com/kensaiken/max-racer-7/issues) con `juego\informe_error.txt` o `juego\log_err.txt` y tu tarjeta gráfica. |
| Ventana negra en OBS | Usa **Captura de ventana** en vez de Captura de juego. |

## Apoya el proyecto

[patreon.com/cw/ilesraider](https://www.patreon.com/cw/ilesraider/membership)
