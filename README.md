# SignalRGB Plugins: Colorful RTX 50-Series (Blackwell) + MSI X870E Fix

Custom SignalRGB plugins to enable full real-time RGB synchronization for:
1. **Colorful iGame RTX 50-Series (Blackwell) GPUs** — including the **Colorful iGame GeForce RTX 5080 Ultra Black OC (`SubDevice 0x1510`)**
2. **MSI X870E Motherboards (761-byte Mystic Light USB protocol)** — verified on **MSI X870E GAMING PLUS WIFI (`MS-7E70`)**, fixing 3 bugs in the official SignalRGB plugin that caused fake subdevices, solid-color overrides, and frozen/stuttering ARGB headers.

> **PT-BR:** Plugins corrigidos para sincronizar no SignalRGB placas de vídeo **Colorful RTX 5080 Ultra Preta (`0x1510`)** e placas-mãe **MSI X870E (`MS-7E70`)** em tempo real, sem precisar do MSI Bridge.

---

## 1. Colorful Blackwell GPU Plugin (`Plugins/Colorful/Colorful_Blackwell_GPU.js`)

Based on [Angrem/SignalRGB_Colorful_Blackwell_GPU](https://github.com/Angrem/SignalRGB_Colorful_Blackwell_GPU) and WhirlwindFX's official Colorful GPU plugin.

### Improvements
- Added **`SubDevice 0x1510`** (`Colorful 5080 iGame Ultra Black OC`, `Vendor: 0x10DE`, `Device: 0x2C02`, `SubVendor: 0x7377`).
- Fixed missing `.js` file extension.
- **SMBus write deduplication:** skips redundant I2C/SMBus writes when the RGB color hasn't changed (with a periodic refresh every 100 frames and forced writes on `Initialize`/`Shutdown`), reducing I2C bus contention with monitoring tools (HWiNFO64, MSI Afterburner, GPU-Z).
- Safe `hexToRgb()` fallback and restored Vulcan `modelBytes` (`[0x01, 0x04]`).

### Known Limitation
- **Single Zone (1 LED):** The GPU's SMBus RGB controller accepts an 11-byte color payload at register `0x0B` (address `0x61`), controlling the entire RGB strip as a unified color zone.

### Supported GPUs

| GPU Model | Vendor ID | Device ID | SubDevice ID | SubVendor ID |
| :--- | :--- | :--- | :--- | :--- |
| Colorful 5060Ti iGame Ultra White DUO OC 16G | `0x10DE` | `0x2D04` | `0x1500` | `0x7377` |
| Colorful 5060Ti iGame Ultra White OC 16G | `0x10DE` | `0x2D04` | `0x1501` | `0x7377` |
| Colorful 5070 iGame Ultra White OC 12G | `0x10DE` | `0x2F04` | `0x1500` | `0x7377` |
| Colorful 5070 iGame Ultra White OC | `0x10DE` | `0x2F04` | `0x1501` | `0x7377` |
| Colorful 5070 iGame Vulcan | `0x10DE` | `0x2F04` | `0x1201` | `0x7377` |
| Colorful 5070Ti iGame Ultra White OC | `0x10DE` | `0x2C05` | `0x1500` | `0x7377` |
| Colorful 5070Ti iGame Ultra White OC | `0x10DE` | `0x2C05` | `0x1501` | `0x7377` |
| Colorful 5080 iGame Ultra White OC | `0x10DE` | `0x2C02` | `0x1500` | `0x7377` |
| Colorful 5080 iGame Ultra White OC | `0x10DE` | `0x2C02` | `0x1501` | `0x7377` |
| **Colorful 5080 iGame Ultra Black OC (Verified)** | `0x10DE` | `0x2C02` | **`0x1510`** | `0x7377` |
| Colorful 5080 iGame Ultra OC | `0x10DE` | `0x2C02` | `0x1511` | `0x7377` |
| Colorful 5080 Advanced OC | `0x10DE` | `0x2C02` | `0x1401` | `0x7377` |

---

## 2. MSI X870E Native Plugin Fix (`Plugins/Msi/MSI_185Byte_Controller_0x0DB0.js`)

If you have an **MSI X870E** motherboard (tested on **MSI X870E GAMING PLUS WIFI / MS-7E70**, `VID: 0x0DB0`, `PID: 0x0076`) and want to control **both** your motherboard ARGB headers **and** an SMBus GPU (like the Colorful RTX 5080) in SignalRGB, you **must disable MSI Bridge** (because MSI Bridge disables all SMBus discovery in SignalRGB).

However, SignalRGB's built-in `MSI_185Byte_Controller_0x0DB0.js` (tested on SignalRGB `2.5.86`) had **3 bugs** on X870E boards, all fixed here:
1. **Initialization order bug:** `permissionManager.Register()` triggered `initializeMotherboard()` *before* `checkProtocolVersion()` detected the new 761-byte protocol, running the legacy 185-byte protocol first and creating 4 bogus subdevices (`5v ARGB Header 1/2`, `12v RGB Header 1/2`).
2. **`SelectAll` (`0x06, 0x00`) overwrite bug:** `MysticLight761.sendColors()` sent the 1-LED color of `JRGB1` to `0x06, 0x00` (`SelectAll`) on every frame right after updating `JARGB1/2/3`, overwriting all per-LED ARGB animations with a single solid color.
3. **Render stall from `get_report([0x51], 727)`:** calling `device.get_report([0x51], 727)` after every `send_report` stalled the render loop to `< 0.5 FPS`, making ARGB fans appear frozen. Removing `get_report` and adding a `1 ms` pause restores smooth real-time effects.

---

## Installation

1. Copy the plugin file(s) you need into your SignalRGB **User Plugins** directory:
   - Standard path: `C:\Users\<YourUsername>\Documents\WhirlwindFX\Plugins\`
   - **OneDrive path (if your Documents folder is synced with OneDrive):**
     `C:\Users\<YourUsername>\OneDrive\Documents\WhirlwindFX\Plugins\`
   - Keep the subfolders:
     - `Plugins\Colorful\Colorful_Blackwell_GPU.js`
     - `Plugins\Msi\MSI_185Byte_Controller_0x0DB0.js` *(only needed if you have an MSI 761-byte motherboard like X870E)*
2. **If you use MSI Center:** uninstall the **Mystic Light** module inside MSI Center so `LEDKeeper2.exe` does not conflict with SignalRGB.
3. **Disable MSI Bridge** in SignalRGB (**Settings → Addons → MSI Bridge → Off**).
   - *Note for SignalRGB `2.5.86`:* if a UI bug (`AddonSettings.qml: ReferenceError: restartRequiredDialog is not defined`) prevents saving the toggle, quit SignalRGB completely and set the registry value:
     `HKCU\Software\WhirlwindFX\SignalRgb\addons\52abdf2dc66c4e506d1aeabd38444565` → `enabled` = `false`.
4. **Quit SignalRGB completely** (right-click system tray icon → **Quit**) and reopen it.
5. In SignalRGB → **Devices → MSI X870E... → Components**, add your fans/strips to `ARGB Header 1/2/3`.

---

## Credits
- Colorful Blackwell GPU SMBus protocol & base plugin: [Angrem/SignalRGB_Colorful_Blackwell_GPU](https://github.com/Angrem/SignalRGB_Colorful_Blackwell_GPU)
- Base MSI 185Byte / 761Byte controller plugin & Colorful Ampere plugin: **WhirlwindFX / SignalRGB**
