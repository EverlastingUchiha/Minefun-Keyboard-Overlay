# Visual Keyboard Overlay

A draggable, fully customizable on‑screen keyboard overlay for web pages – built as a Tampermonkey userscript.

Press `Alt + Ctrl + K` to toggle visibility.  
Works on **minefun.io** and all its subdomains.

---

## Features

- Real-time display of pressed keys on a virtual keyboard.
- Draggable panel – position saved automatically.
- Fully customizable appearance via built‑in settings modal:
  - Panel and key size, opacity
  - Key background, active key colour, text colours
  - Gradient support (keys and/or panel background)
  - Background image upload
  - Glow, panel glow, drop shadow toggles
  - Key press animations: lift, bounce, rotate, pulse, shake, wobble
  - Animation speed control
- All preferences saved to `localStorage` and survive page reloads.
- Toggle hotkey: `Alt + Ctrl + K` (ignored while typing in input fields).
- No external dependencies – lightweight vanilla JavaScript.

---

## Installation

1. Install a userscript manager like Tampermonkey, Greasemonkey, or Violentmonkey.
2. Create a new script and paste the full source code.
3. Save the script – it will run automatically on `minefun.io` and its subdomains.

---

## Usage

Once installed, press `Alt + Ctrl + K` to show the keyboard overlay.  
The panel can be dragged by its top area (the header) to any position.

- Click the **gear icon** to open the settings modal and customise the look.
- All changes are applied instantly and remembered between sessions.

---

## Customization Reference

All settings are adjustable through the in‑panel settings modal.  
If you prefer, you can pre‑set the following `localStorage` keys:

| Key                   | Type    | Default  | Description                                 |
|-----------------------|---------|----------|---------------------------------------------|
| `vk_visible`          | string  | `"false"`| Panel visibility (`"true"`/`"false"`)        |
| `vk_x`                | number  | `100`    | Panel X position (px)                       |
| `vk_y`                | number  | `100`    | Panel Y position (px)                       |
| `vk_scale`            | number  | `0.6`    | Panel scale factor                          |
| `vk_keyBg`            | hex     | `#111`   | Inactive key background colour              |
| `vk_keyActive`        | hex     | `#0ff`   | Active key background colour                |
| `vk_keyText`          | hex     | `#e0e0ff`| Inactive key text colour                    |
| `vk_keyTextActive`    | hex     | `#000`   | Active key text colour                      |
| `vk_useGradient`      | string  | `"false"`| Enable key gradient                         |
| `vk_gradientMode`     | string  | `"active"`| `"active"` or `"inactive"`                |
| `vk_gradientStart`    | hex     | `#0ff`   | Gradient start colour                       |
| `vk_gradientEnd`      | hex     | `#f0f`   | Gradient end colour                         |
| `vk_usePanelGradient` | string  | `"false"`| Enable panel gradient                       |
| `vk_opacity`          | number  | `0.95`   | Panel background opacity                    |
| `vk_keyOpacity`       | number  | `0.9`    | Key background opacity (non‑gradient)       |
| `vk_glowEnabled`      | string  | `"true"` | Key glow                                    |
| `vk_panelGlowEnabled` | string  | `"true"` | Panel glow                                  |
| `vk_shadowEnabled`    | string  | `"false"`| Drop shadow                                 |
| `vk_animation`        | string  | `"lift"` | Key animation type                          |
| `vk_anim_speed`       | number  | `100`    | Animation speed (ms)                        |
| `vk_bgImage`          | string  | `null`   | Data URL of uploaded background image       |

---

## Author

**Itz_Krishna AKA Everlasting**
