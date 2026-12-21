<div align="center">

<img src="assets/logo.svg" width="96" alt="Hagemi Starlight Theme 图标">

# Hagemi Starlight Theme（哈基米星光主题）

一款专为 [Antigravity](https://antigravity.google) 打造的**深浅双色**日系水彩星光 UI 主题插件：两侧柔和渐隐、中间纯净易读，输入框上方还有会打字、欢呼、散步的 Q 版 **Hagemi（哈基米）**，以及一颗围绕她做 3D 前后立体环绕的迷你七彩星光小精灵。

[English](README.md) · **简体中文**

<br>

<img src="docs/preview-demo.webp" width="760" alt="Hagemi Starlight Theme 深浅双色实机动态演示">

</div>

---

## 主题亮点

- **深浅双色配套配色**：深邃星夜靛紫（深色模式）+ 温柔晴空淡紫（浅色模式），全套自定义 Prism 代码语法高亮，主文字与强调色均通过 WCAG AA 对比度校验（深色 `>= 5.14:1`，浅色 `>= 4.67:1`）。
- **日系水彩渐隐边框，阅读无干扰**：主页与聊天页均采用专属日系动漫水彩壁纸，色彩柔和地隐入左右边缘，中间阅读与代码区域始终清爽干净。
- **动态 Q 版 Hagemi + 3D 环绕星光小精灵**：纯 SVG + CSS 驱动的 `chatColumn` 动态图层（零脚本、无性能负担），内置 16 秒循环小剧场：
  - 坐在输入框上方用紫色小笔记本打字（带尾巴 USB-C 数据线！）
  - 开心双连跳欢呼
  - 真实 3 帧交替迈腿散步（左右往返）
  - 迷你七彩四角星小精灵沿三互质周期轨迹随机飞舞，并实现**自然穿过人物前方与背后**的 3D 立体遮挡层次
- **附赠极简无角色版**：喜欢这套水彩星光配色、但想要纯静界面的朋友，可以随时切换到同插件内置的 **`Hagemi Starlight (Minimal)`**（同样支持深浅双色）。
- **无障碍动效适配**：当系统开启「减少动态效果（`prefers-reduced-motion: reduce`）」时自动静止，照顾视觉敏感用户。

---

## 壁纸预览

| 页面 | 深色模式（`Hagemi Starlight`） | 浅色模式（`Hagemi Starlight`） |
| :---: | :---: | :---: |
| **主页（Home）** | <img src="assets/home-dark.webp" width="380" alt="深色主页壁纸"> | <img src="assets/home-light.webp" width="380" alt="浅色主页壁纸"> |
| **对话页（Chat）** | <img src="assets/chat-dark.webp" width="380" alt="深色对话壁纸"> | <img src="assets/chat-light.webp" width="380" alt="浅色对话壁纸"> |

> *提示：动态 Q 版 Hagemi 与环绕星光小精灵图层会在 Antigravity 桌面客户端的输入框正上方实时渲染。*

---

## 内置主题预设

| 主题名称 | 支持模式 | 包含动态 Hagemi 与小精灵 |
| --- | --- | :---: |
| **Hagemi Starlight** | 深色 & 浅色 | 包含 |
| **Hagemi Starlight (Minimal)** | 深色 & 浅色 | 不包含（仅保留水彩壁纸与配色） |

---

## 安装方式

### 方式一：通过 Antigravity CLI 一键安装（推荐）

```bash
agy plugin install https://github.com/qiuxining/hagemi-starlight-theme
```

### 方式二：直接下载 ZIP 手动安装（无需 Git）

1. 点击本仓库右上角绿色 **`<> Code`** 按钮 → 选择 **Download ZIP**（或从右侧 **Releases** 下载压缩包）。
2. 解压后，将插件文件夹放到 Antigravity 全局插件目录中：
   - **Windows**：`%USERPROFILE%\.gemini\config\plugins\hagemi-starlight-theme\`
   - **macOS / Linux**：`~/.gemini/config/plugins/hagemi-starlight-theme/`
3. 请确认文件夹内**直接包含 `plugin.json`**（例如 `.../plugins/hagemi-starlight-theme/plugin.json`，不要多套一层目录）。

### 方式三：Git 克隆安装

```bash
# macOS / Linux
git clone https://github.com/qiuxining/hagemi-starlight-theme.git ~/.gemini/config/plugins/hagemi-starlight-theme

# Windows (PowerShell)
git clone https://github.com/qiuxining/hagemi-starlight-theme.git "$env:USERPROFILE\.gemini\config\plugins\hagemi-starlight-theme"
```

---

## 如何启用主题

1. 打开（或重启一次）**Antigravity** 桌面端。
2. 在 **Plugins / Customizations（插件管理）** 中确认 **`Hagemi Starlight Theme`** 已开启。
3. 打开 **Settings（设置）→ Appearance（外观 / 主题）**，按喜好选择深色或浅色模式，然后选中 **`Hagemi Starlight`**（或无角色版 **`Hagemi Starlight (Minimal)`**）即可生效。

---

## 微调 Hagemi 高度（贴合不同输入框尺寸）

如果你调整过窗口缩放比例或输入框高度，3 秒即可自己微调猫猫离输入框的距离：

1. 用记事本或任意编辑器打开 `assets/chat-column-dark.svg` 和 `assets/chat-column-light.svg`。
2. 搜索下面这一行：
   ```xml
   <g transform="translate(0, -102)">
   ```
3. 修改 `-102` 的数值：
   - **数字更负**（如 `-112`）：猫猫位置**更高**；
   - **数字更接近 `0`**（如 `-90`）：猫猫位置**更低**。
4. 保存后在 Antigravity 中重新切换一下主题即可看到效果。

---

## 卸载方式

- 命令行卸载：
  ```bash
  agy plugin uninstall hagemi-starlight-theme
  ```
- 或直接删除 `~/.gemini/config/plugins/hagemi-starlight-theme` 文件夹即可。

---

## 开源协议与致谢

本项目采用**双重开源协议**（完整条款请查阅 [LICENSE](LICENSE) 与 [NOTICE.md](NOTICE.md)）：

- **MIT 协议**：`plugin.json`、主题配色与代码高亮配置（`themes/`）、图标（`assets/logo.svg`）、SVG/CSS 动画布局以及原创水彩壁纸（`assets/home-*.webp`、`assets/chat-*.webp`）。
- **CC BY-NC-SA 4.0**（署名-非商业性使用-相同方式共享）：嵌入在 `assets/chat-column-dark.svg` 与 `assets/chat-column-light.svg` 中的 Hagemi 角色二创精灵图帧。

角色灵感来源与鸣谢：
- [hagemi-pet-agy](https://github.com/KCFindstr/hagemi-pet-agy)（作者：KCFindstr）
- [CrossPet](https://github.com/lokicorvus/crosspet)（`characters/gemini`，作者：lokicorvus 及贡献者）
- B 站社区 Gemini 娘猫娘设定源头：[ZipZipPipe](https://www.bilibili.com/opus/1233069202138464289)

*本项目为非官方社区同人主题插件，与 Google 无隶属或官方背书关系。*
