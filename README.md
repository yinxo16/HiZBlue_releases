# BlueRetro Control — Descargas Oficiales (APK Android)

Repositorio público de **Releases (APK)** para la aplicación **BlueRetro Control** (Android), diseñada para controlar, editar y flashear adaptadores **BlueRetro HW1 (ESP32)** directamente desde tu teléfono.

### Descargar la última versión
➡️ **[Ir a la última versión (Releases)](https://github.com/yinxo16/Blueretro_releases/releases/latest)**

---

## Créditos y Licencia

Este proyecto está basado en **BlueRetro**, creado por **Jacques Gagnon (`darthcloud`)**:
- **Proyecto original:** https://github.com/darthcloud/BlueRetro
- **Licencia del firmware BlueRetro:** **Apache License 2.0** (ver copia íntegra en [LICENSE-BLUERETRO-APACHE-2.0.txt](LICENSE-BLUERETRO-APACHE-2.0.txt))
- **Aviso de modificaciones y atribuciones de terceros (`usb_serial`, etc.):** ver [NOTICE.md](NOTICE.md)

> Esta aplicación y sus firmwares HW1 modificados son un proyecto independiente de la comunidad y no están afiliados ni respaldados oficialmente por Jacques Gagnon.

---

## Consolas Compatibles (Hardware BlueRetro HW1 · ESP32 4 MB)

El APK incluye **4 firmwares BlueRetro HW1 modificados** listos para flashear desde el teléfono:

| Opción en la app | Consolas compatibles | Control cableado en paralelo (Hi-Z) | Funciones destacadas |
| :--- | :--- | :---: | :--- |
| **Nintendo 64 (`N64`)** | Nintendo 64 (P1–P4) | Sí | Rumble Pak, Controller Pak (4 bancos), botones C |
| **GameCube (`GameCube`)** | Nintendo GameCube (P1–P4) | Sí | Vibración, gatillos L/R de 2 etapas (ej. *Super Mario Sunshine*), modo GamePad Alt |
| **PlayStation 1 / 2 (`PS1 / PS2`)** | PlayStation 1 (PSX) y PlayStation 2 | Sí | Vibración DualShock, remapeo completo |
| **Universal (`Universal`)** | Autodetección HW1: N64, GameCube, PS1, PS2, NES, SNES, Mega Drive/Genesis, Saturn, Dreamcast, PCE/TG16, 3DO, Jaguar, CD-i, PC-FX, Virtual Boy, Wii Ext, Parallel 1P/2P | Sí en N64, GameCube, PS1 y PS2 | Todas las de BlueRetro HW1 |

### Mandos Bluetooth soportados
Xbox One / Series X|S, PS3, PS4, PS5, Nintendo Switch Pro / Joy-Con, Wii / Wii U Pro y mandos HID Bluetooth genéricos.

---

## Instrucciones de Uso

### Paso 1 — Instalar la app
1. Descarga el archivo `BlueRetro_Controller_vX.Y.Z.apk` desde **[Releases](https://github.com/yinxo16/Blueretro_releases/releases/latest)**.
2. Instálalo en tu teléfono Android (permite instalar desde fuentes desconocidas si Android lo solicita).
3. Concede los permisos de **Bluetooth** cuando la app los pida.

### Paso 2 — Flashear tu ESP32 desde la app
1. Toca el ícono de **chip (`Flashear ESP32`)** en la barra superior.
2. Elige el firmware para tu consola: **Universal**, **N64**, **GameCube** o **PS1 / PS2**.
3. **Por USB OTG (ESP32 nuevo o vacío):**
   - Conecta el ESP32 a tu teléfono con un **cable/adaptador USB OTG de datos** (CH340 / CP2102 / FTDI) y acepta el permiso USB.
   - Pulsa **`Flashear [Consola] por USB`**. *(Si tu placa no entra sola en bootloader, mantén presionado el botón **BOOT** del ESP32 al iniciar el flasheo.)*
   - Al llegar al 100%, el ESP32 reiniciará y encenderá el LED azul.
4. **Por Bluetooth (`BLE OTA`):**
   - Si tu ESP32 ya tiene BlueRetro (original o modificado), conéctalo por Bluetooth y pulsa **`Instalar [Consola] por BLE`**.
5. **Formatear / Borrar ESP32:**
   - Desde la pestaña **`USB (OTG)`**, el botón **`Formatear / Borrar ESP32`** borra los 4 MB de la flash dejando el ESP32 completamente vacío.

### Paso 3 — Controlar Puertos (Bluetooth vs. Cable Original)
1. Pulsa **`Conectar`** en la pantalla principal y elige tu adaptador BlueRetro.
2. Para cada puerto (**P1–P4**):
   - **Activado (`ON / BT`):** usa controles Bluetooth en ese puerto.
   - **Desactivado (`OFF / Hi-Z`):** libera físicamente los pines en alta impedancia para usar un **control original con cable** sin desconectar el ESP32.
3. Cambia el preajuste rápido (**Xbox**, **Switch** o **PS4**) en tiempo real cuando cambies de mando.

### Paso 4 — Editar Controles (Botones, Joysticks, Rumble Pak y Gatillos GameCube)
Toca el ícono de ajustes (**`Editar Controles`**) en la barra superior o dentro de cualquier puerto **P1–P4**:
- **Joysticks y Accesorios:**
  - Selecciona **Rumble Pak (Vibración)**, **Controller Pak (Memoria)**, **Ambos** o **Ninguno**, y elige el **Banco de memoria N64 (1–4)**.
  - Ajusta la **Zona Muerta (0.0%–25.5%)** (incluye botón rápido **`Anti-drift 15%`** para mandos de Xbox), **Sensibilidad (Max %)** e **Invertir eje X / Y**.
- **Gatillos GameCube (2 etapas, ej. *Super Mario Sunshine*):**
  - En mandos de **Xbox / PS4**, elige **2 etapas en el mismo gatillo**: presión suave corre y echa agua, presión al fondo (ej. `> 90%`) activa el **Click** para plantarse quieto.
  - En **Switch Pro** (gatillos digitales), elige **Separado: Bumper suave + Gatillo Click** (`R1` echa agua corriendo, `R2` se planta).
- **Botones:**
  - Remapea cualquier botón del mando, agrega dobles asignaciones y configura **Max %**, **Umbral %** y **Turbo**.
- Toca **`Guardar en ESP32`** para guardar los cambios de forma permanente.

---

## Acerca del desarrollo

Esta aplicación y las modificaciones sobre el firmware BlueRetro fueron desarrolladas en estilo **vibecoded con Gemini** (Google). Si encuentras algún error o tienes sugerencias, puedes reportarlo en los Issues del repositorio.
