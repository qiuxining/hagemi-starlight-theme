<div align="center">

<img src="assets/logo.svg" width="96" alt="Hagemi Starlight Theme logo">

# Hagemi Starlight Theme for Antigravity

A paired **Dark & Light** Japanese anime watercolor starlight UI theme plugin for [Antigravity](https://antigravity.google), featuring soft fading side edges, a clean readable center, an animated chibi **Hagemi** right above the composer box, and a miniature iridescent 4-point starlet orbiting around her in 3D depth.

**English** · [简体中文](README.zh-CN.md)

<br>

<img src="docs/preview-demo.webp" width="760" alt="Hagemi Starlight Theme live demo (Light & Dark mode)">

</div>

---

## Highlights

- **Paired Dark & Light Palettes**: Carefully tuned deep starlight indigo (Dark) and soft pastel lavender sky (Light) color schemes with custom Prism syntax highlighting and WCAG AA verified contrast ratios (`>= 5.14:1` dark, `>= 4.67:1` light).
- **Soft Watercolor Edges, Crisp Center**: Custom Japanese anime watercolor wallpapers for Home and Chat that fade gently along the left and right margins so your code and conversations stay crisp and easy to read.
- **Animated Chibi Hagemi + 3D Orbiting Starlet**: Pure CSS-animated SVG overlay (`chatColumn` wallpaper — zero JavaScript, lightweight, native rendering) featuring a 16-second story loop:
  - Typing on her purple laptop (USB-C tail cable included!)
  - Double cheering bounce
  - True 3-frame alternating-leg walk across the composer and back
  - A miniature faceless pastel iridescent 4-point starlet orbiting Hagemi on a quasi-random 3D path (passing seamlessly both **in front of** and **behind** her)
- **Bonus Minimal Preset Included**: Prefer the starlight watercolor palettes without the animated character? Switch to **`Hagemi Starlight (Minimal)`** (Dark & Light) anytime — bundled in the same plugin.
- **Reduced Motion Friendly**: Automatically pauses animations when your OS has `prefers-reduced-motion: reduce` enabled.

---

## Wallpaper Previews

| Surface | Dark Mode (`Hagemi Starlight`) | Light Mode (`Hagemi Starlight`) |
| :---: | :---: | :---: |
| **Home** | <img src="assets/home-dark.webp" width="380" alt="Dark Home Wallpaper"> | <img src="assets/home-light.webp" width="380" alt="Light Home Wallpaper"> |
| **Chat** | <img src="assets/chat-dark.webp" width="380" alt="Dark Chat Wallpaper"> | <img src="assets/chat-light.webp" width="380" alt="Light Chat Wallpaper"> |

> *Tip: The animated Hagemi & orbiting starlet layer renders directly on top of the composer inside the Antigravity desktop app.*

---

## Included Theme Presets

| Preset Name | Modes | Includes Animated Hagemi & Starlet |
| --- | --- | :---: |
| **Hagemi Starlight** | Dark & Light | Yes |
| **Hagemi Starlight (Minimal)** | Dark & Light | No (watercolor backgrounds & palettes only) |

---

## Installation

### Method 1: Antigravity CLI (Recommended)

```bash
agy plugin install https://github.com/qiuxining/hagemi-starlight-theme
```

### Method 2: Download ZIP (No Git Required)

1. Click the green **`<> Code`** button at the top of this page and select **Download ZIP** (or download a `.zip` from **Releases**).
2. Extract the folder and place it inside your Antigravity global plugins directory:
   - **Windows**: `%USERPROFILE%\.gemini\config\plugins\hagemi-starlight-theme\`
   - **macOS / Linux**: `~/.gemini/config/plugins/hagemi-starlight-theme/`
3. Make sure `plugin.json` is directly inside that folder (e.g. `.../plugins/hagemi-starlight-theme/plugin.json`).

### Method 3: Git Clone

```bash
# macOS / Linux
git clone https://github.com/qiuxining/hagemi-starlight-theme.git ~/.gemini/config/plugins/hagemi-starlight-theme

# Windows (PowerShell)
git clone https://github.com/qiuxining/hagemi-starlight-theme.git "$env:USERPROFILE\.gemini\config\plugins\hagemi-starlight-theme"
```

---

## How to Apply the Theme

1. Open (or restart) **Antigravity**.
2. Make sure **`Hagemi Starlight Theme`** is enabled under **Plugins / Customizations**.
3. Open **Settings → Appearance (Theme)**, pick your preferred **Dark** or **Light** mode, and select **`Hagemi Starlight`** (or **`Hagemi Starlight (Minimal)`**).

---

## Adjusting Hagemi's Vertical Height

Depending on your window scale or composer box height, you can nudge Hagemi up or down in seconds:

1. Open `assets/chat-column-dark.svg` and `assets/chat-column-light.svg` in any text editor.
2. Find the line:
   ```xml
   <g transform="translate(0, -102)">
   ```
3. Change `-102` to tune the vertical anchor:
   - **More negative** (e.g. `-112`): moves Hagemi **higher**.
   - **Closer to `0`** (e.g. `-90`): moves Hagemi **lower**.
4. Save and re-select the theme in Antigravity to refresh.

---

## Uninstall

- Via CLI:
  ```bash
  agy plugin uninstall hagemi-starlight-theme
  ```
- Or manually delete the `hagemi-starlight-theme` folder inside `~/.gemini/config/plugins/`.

---

## License & Credits

This project uses a **dual license** (see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md) for full details):

- **MIT License**: `plugin.json`, `themes/`, `assets/logo.svg`, SVG/CSS layout & animations, and original watercolor backgrounds (`assets/home-*.webp`, `assets/chat-*.webp`).
- **CC BY-NC-SA 4.0** *(Non-Commercial, Share-Alike)*: Adapted Hagemi character sprites embedded inside `assets/chat-column-dark.svg` and `assets/chat-column-light.svg`.

Character design lineage & thanks:
- [hagemi-pet-agy](https://github.com/KCFindstr/hagemi-pet-agy) by KCFindstr
- [CrossPet](https://github.com/lokicorvus/crosspet) (`characters/gemini`) by lokicorvus and contributors
- Community Gemini-chan catgirl origin associated with [ZipZipPipe](https://www.bilibili.com/opus/1233069202138464289) on Bilibili

*Unofficial community fan theme for Antigravity. Not affiliated with or endorsed by Google.*
