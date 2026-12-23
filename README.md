# Killer-Instinct-PC-NoXeth-Edition
Recompilación estática nativa para Windows x64 de Killer Instinct (Arcade 1994) a 60 FPS con Netplay Online P2P y remapeo de controles.
# Killer Instinct Arcade PC — NoXeth Edition (v1.i)

Recompilación estática nativa para **Windows x64** de *Killer Instinct* (Arcade L1.5D, 1994). Traduce el código original MIPS R4600 y el subsistema de sonido DCS (ADSP-2105) directamente a **C++20 + SDL2 + Dear ImGui**, logrando **60 FPS nativos** sin necesidad de emuladores.

> **Aviso Legal:** Este repositorio/lanzamiento no contiene ni distribuye ROMs, imágenes de disco (`.chd`) ni activos propietarios originales. Debes proporcionar tus propios archivos extraídos legalmente para ejecutar el binario.

---

## ✨ Novedades y Características (Versión `v1.i`)

* **Núcleo Nativo Windows x64:** Ejecutable autónomo (`ki.exe`) compilado en C++20 con emulación de placa `KinstBoard` (VBLANK a 60 Hz, controlador IDE PIO y DSP de audio a 10 MHz).
* **Netplay Online P2P Determinista (`F1`):**
  * Sincronización lockstep frame-a-frame sobre UDP (Winsock2) con redundancia de paquetes y detección de desync.
  * Sistema de salas por código con botón integrado de **"Copiar código"**.
  * **Privacidad en pantalla:** Oculta automáticamente la IP pública y los puertos en la interfaz, mostrando únicamente el estado de NAT.
  * Compatible con redes virtuales LAN (como Radmin VPN) y servidores relay UDP.
* **Menú de Remapeo de Controles (`F5`):**
  * Interfaz gráfica dedicada para asignar botones de **Teclado** y **Gamepads** (XInput / DirectInput vía SDL2).
  * Guardado automático y persistente en `controls.cfg`.
* **Interfaz Visual Personalizada:**
  * Indicador superior de estado (`OFFLINE [F1: Red | F5: Mapping]` / `ONLINE P1|P2 | Ping`).
  * Ventanas superpuestas con bordes neón redondeados y arte personalizado (`ART\net_bg.bmp`).

---

## 🎮 Atajos de Teclado

| Tecla | Función |
| :--- | :--- |
| **`F1`** | Abrir / Cerrar menú **Red P2P - NoXeth Version** (Host, Cliente, Código de Sala) |
| **`F5`** | Abrir / Cerrar menú **Controles - NoXeth Edition** (Remapeo P1 / P2) |
| **`F3` / `F4`** | Disminuir / Aumentar **Input Delay** durante partidas online |

---

## 🚀 Cómo Ejecutar

1. Descarga la última versión desde la sección **Releases**.
2. Coloca tus archivos originales del juego (`kinst.zip` y `kinst.chd`) en la carpeta indicada junto a `ki.exe`.
3. Ejecuta `ki.exe` (no requiere instalación ni consolas adicionales).
4. Presiona **`F5`** para configurar tu mando o teclado y **`F1`** para jugar en línea.

---

## 🛠️ Stack Técnico

* **Lenguaje:** C++20 (MSVC x64)
* **Gráficos, Ventana y Entrada:** SDL2 + Dear ImGui
* **Audio:** Núcleo ADSP-2105 (DCS Sound System)
* **Lectura de Discos:** `libchdr` + `miniz`
* **Red:** Winsock2 UDP (Lockstep determinista)

---

## 🗺️ Hoja de Ruta (Próximas Versiones)

- [ ] Menú **Settings** con modo panorámico **16:9**, escalado y filtros gráficos.
- [ ] **Modo Espectador en Vivo** habilitado al detectar salas activas con P1 y P2 conectados.

---

## 👥 Créditos

* **Desarrollo NoXeth Edition:** Gandaro & Nosewito
* **Pruebas de Red y QA:** Juanes (Ecuador) & Juanes (Colombia)
