<div align="center">

# 🎮 Controls Converter

### Pojav / Mojo → Zalith

Move your **Minecraft Java** touch controls on Android from PojavLauncher or MojoLauncher to ZalithLauncher in seconds.<br>
Pasa tus controles de **Minecraft Java** en Android de PojavLauncher o MojoLauncher a ZalithLauncher en segundos.

[![Open the converter](https://img.shields.io/badge/%F0%9F%8C%90_Open_the_converter-5d9b3a?style=for-the-badge)](https://ksymain.github.io/ControlsFormats/)

![Minecraft Java](https://img.shields.io/badge/Minecraft-Java_Edition-5d9b3a?style=flat-square)
![Android](https://img.shields.io/badge/Platform-Android-3ddc84?style=flat-square)
![Runs in browser](https://img.shields.io/badge/Runs-in_your_browser-4a3524?style=flat-square)
![No uploads](https://img.shields.io/badge/Files-never_uploaded-555555?style=flat-square)

</div>

---

## 🇬🇧 English

### What is this?

Control layouts (`controlmap` `.json` files) from Pojav/Mojo and Zalith look almost identical, but they store keys differently: Mojo uses **Android key codes** and Zalith uses **GLFW key codes**. If you import a Mojo layout straight into Zalith, buttons like WASD, jump or chat point to the wrong keys.

This tool fixes that for you.

### How to use it

1. Open the **[converter](https://ksymain.github.io/ControlsFormats/)**.
2. Choose your Pojav/Mojo `.json` (or drop it on the page).
3. Download the result, or copy it.
4. Import it from the Zalith controls editor.

Everything runs in your browser. Your file never leaves your device.

### What it changes

| Button | Android (Mojo) | GLFW (Zalith) |
|--------|:--------------:|:-------------:|
| W | 51 | 87 |
| A | 29 | 65 |
| S | 47 | 83 |
| D | 32 | 68 |
| Space | 62 | 32 |
| Shift (left) | 59 | 340 |
| E | 33 | 69 |
| T | 48 | 84 |
| Esc | 111 | 256 |
| Tab | 61 | 258 |
| Enter | 66 | 257 |
| F3 | 133 | 292 |
| F5 | 135 | 294 |

Mouse and special buttons (left click, right click, keyboard, scroll) use the same negative codes in both launchers, so they are kept as they are. Button positions and sizes are not touched. The file version is set to `8` and the info block Zalith expects is added.

### Good to know

- If your file already uses Zalith (or original Pojav) key codes, the tool tells you and does not change the keys.
- Keys with no known equivalent are left unchanged and listed in the result message.
- It was tested with a Mojo layout. If a button ends up wrong, change its key in the Zalith editor and please open an issue with the button name.

---

## 🇪🇸 Español

### ¿Qué es esto?

Los layouts de controles (archivos `.json` de `controlmap`) de Pojav/Mojo y de Zalith se parecen mucho, pero guardan las teclas distinto: Mojo usa **códigos de tecla de Android** y Zalith usa **códigos GLFW**. Si importas un layout de Mojo directo en Zalith, botones como WASD, saltar o chat apuntan a teclas equivocadas.

Esta herramienta lo arregla por ti.

### Cómo se usa

1. Abre el **[convertidor](https://ksymain.github.io/ControlsFormats/)**.
2. Elige tu `.json` de Pojav/Mojo (o suéltalo en la página).
3. Descarga el resultado, o cópialo.
4. Impórtalo desde el editor de controles de Zalith.

Todo se hace en tu navegador. Tu archivo nunca sale de tu dispositivo.

### Qué cambia

Mira la tabla de arriba. Los botones del mouse y los especiales (clic izquierdo, clic derecho, teclado, scroll) usan los mismos códigos negativos en los dos launchers, así que se dejan igual. La posición y el tamaño de los botones no se tocan. La versión del archivo se pone en `8` y se agrega el bloque de información que Zalith espera.

### Importante

- Si tu archivo ya usa códigos de Zalith (o de Pojav original), la herramienta te avisa y no cambia las teclas.
- Las teclas sin equivalente conocido se dejan igual y aparecen en el mensaje del resultado.
- Se probó con un layout de Mojo. Si algún botón queda mal, cambia su tecla en el editor de Zalith y abre un issue con el nombre del botón.

---

<div align="center">

Made with ♥ for the Minecraft community · Hecho con ♥ para la comunidad de Minecraft

</div>
