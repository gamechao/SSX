# StarSaviorX (SSX) / 星之救世主 MOD 工具箱

面向《星之救世主》（StarSavior）的社区 MOD 制作与管理工具套装，包含桌面端工具 **StarSaviorX Studio**、游戏内热重载与导出插件 **StarSaviorX.Plugin**、Blender 网格导入/导出脚本，以及基于 Blender 的外部体模自动换装嫁接脚本。免费提供使用，方便创作者更直观地浏览、编辑和检查自己的作品。

A free community MOD authoring and management toolkit for *StarSavior*, including the **StarSaviorX Studio** desktop application, the **StarSaviorX.Plugin** in-game export & hot-reload plugin, a Blender mesh import/export add-on, and Blender-based external 3D outfit rigging scripts.

> [!IMPORTANT]
> **本仓库仅分发二进制程序、配套脚本与使用说明，不公开桌面端与插件应用源码，不是开源项目。** 仅在取得必要授权、遵守适用法律与游戏协议的前提下用于学习、研究和技术交流。本仓库不包含任何游戏客户端文件、游戏 DLL、角色素材或第三方 MOD。
>
> **This repository distributes compiled binaries, companion scripts, and documentation only; application source code is not public.** It is not an open-source project. Use it for learning, research, and technical exchange only where authorized and permitted by applicable terms. No game binaries, game DLLs, game assets, or third-party MODs are included.

---

## 📦 下载 / Downloads

- **[📦 下载 StarSaviorX v1.0.1 (Windows x64)](https://github.com/gamechao/SSX/releases/download/v1.0.1/StarSaviorX-1.0.1-win-x64.zip)**
- **[🎬 B 站视频教程 / Video Tutorial (Bilibili)](https://www.bilibili.com/video/BV1NEScz9ESx/)**
- **[🔐 SHA-256 校验和 / Checksums](https://github.com/gamechao/SSX/releases/download/v1.0.1/SHA256SUMS.txt)**
- **[📄 二进制使用许可 / Binary License](LICENSE.txt)** · **[⚠️ 免责声明 / Disclaimer](DISCLAIMER.md)** · **[📜 第三方组件声明 / Third-Party Notices](THIRD_PARTY_NOTICES.md)**

---

## ✨ 主要功能 / Features

### 1. 游戏内插件 (`StarSaviorX.Plugin.dll`)
- **热重载与导出快捷键**：
  - **`F6`**：打开游戏内面板，查看当前捕获的角色资源地址与加载状态。
  - **`F7`**：热重载已启用的 MOD，或还原被禁用的角色外观（所有替换在实例材质与网格上进行，不改写原始游戏资源包）。
  - **`F8`**：导出当前活动角色的原始骨骼网格（`.ssmesh.json`）、贴图与 `inventory.json` 清单。
- **客户端指纹保护**：自动校验客户端 `NKC.dll` 指纹，指纹变化时记录警告并进入兼容模式，请先核对旧版 MOD 是否仍适用。
- **同角色冲突保护与扩展骨骼支持**：多启用项指向同一角色地址时自动拦截；支持继承同角色兄弟部件骨骼与动态软骨链。

### 2. 桌面工具箱 (`StarSaviorX-Tools/Studio/StarSaviorX.Studio.exe`)
- **角色库与我的 MOD**：浏览导出的角色库与本地 MOD，支持实时 3D 预览、一键新建/打开、指纹同步、游戏 MOD 启用/禁用切换与配置自动备份。
- **路线 A · 外部 3D 体模换装**：支持导入 `.fbx` / `.glb` / `.gltf` / `.obj` / `.vrm` / `.blend` 外部体模，调用本地 Blender 自动立正转正、去头、匹配目标角色骨架并生成多角度 QA 预览。
- **3D 部位工作台**：
  - 左侧按整件/骨骼解剖区域一键精准选区（支持 `Ctrl`/`Shift` 多选与 3D 视口直接点击）。
  - 支持局部隐藏、缩放/平移/法线推拉、**拆为半透/双层透肉材质槽**、挂载动态软骨链，以及导出 UV 局部遮罩用于外部重绘回导。
  - **动作蒙皮验证**：内置静止 A-Pose、自然垂臂、大厅站姿、迈步、单臂高举提剑、胸晃等实时动作预览，辅助提前排查拉扯与穿插。
  - **症状导向权重修复**：按常见变形症状归类 5 种修复模式（骨骼支链重绑、吸附底层权重、3D 空间平滑、刚性锁定单骨、剥离手臂串权并同步双层），清晰展示作用范围与注意事项，每次修复均支持撤销。
- **一键部署与无损回退**：自动同步当前游戏 `NKC.dll` 指纹、仅同步引用资产、自动备份并停用同角色旧版本，不覆盖历史文件夹。

### 3. Blender 配套脚本 (`StarSaviorX-Tools/blender/starsaviorx_mesh.py`)
- 面向 Blender 4.x+，`File → Import / Export → StarSaviorX (.ssmesh.json)`，完整保留原骨骼映射（`SSX_Bxxxx` 顶点组）、绑定矩阵、UV 通道、顶点色与 BlendShape。

---

## 🛠 运行环境与安装 / Requirements & Installation

### 运行依赖 / Prerequisites
- **Windows 10 / 11 (x64)**
- **.NET 8 Windows Desktop Runtime**（运行 `StarSaviorX.Studio.exe` 所需）
- **Blender 4.2+**（仅在使用「路线 A · 外部体模自动换装」或 `.ssmesh.json` 编辑时需要）
- **Steam Windows x64 / Unity 6000.0.61**：v1.0.1 已包含 BepInEx 兼容版、独立运行库及配置，不用另装加载器。若视频中的旧版安装方式不同，请以本页为准。 / Loader and compatibility runtime included.

### 安装与快速上手 / Quick Start

| 步骤 / Step | 中文说明 | English |
| :---: | :--- | :--- |
| **1** | 完全退出游戏，下载上方的 v1.0.1 整合包，不要下载 Source code。已有加载器或同名文件时先备份环境、MOD 和导出内容，不要直接覆盖。 | Close the game. Download the v1.0.1 ZIP above, not Source code. Back up existing loaders, mods and exports first. |
| **2** | 干净安装：将 ZIP 的全部内容直接解压至 `StarSavior.exe` 所在目录，确保 `winhttp.dll` 与它同级，不多套一层文件夹，不替换 `Data/Managed`。 | Extract all ZIP contents beside `StarSavior.exe` on a clean install. Keep `winhttp.dll` next to the executable. Do not replace `Data/Managed`. |
| **3** | 启动游戏，进入目标角色展示页，按 **`F6`** 确认插件就绪，按 **`F8`** 导出该角色的原始资源清单（`inventory.json`）。 | Launch the game, open a character screen, press **`F6`** to verify plugin status, and press **`F8`** to export the character's `inventory.json`. |
| **4** | 运行 `StarSaviorX-Tools/Studio/StarSaviorX.Studio.exe`，在角色库选择或导入目标角色创建 MOD，按需进行贴图/材质编辑、路线 A 换装或 3D 部位工作台精修。 | Launch `StarSaviorX-Tools/Studio/StarSaviorX.Studio.exe`, select or import the exported character, and edit textures, materials, Route A swaps, or 3D workbench refinements. |
| **5** | 点击 **「保存 Mod」** → **「一键部署到游戏」**，回到游戏按 **`F7`** 热重载生效。 | Click **Save Mod** → **Deploy to Game**, then press **`F7`** in-game to hot-reload. |

### 卸载与还原 / Uninstall & Restore
- **临时还原外观**：在 Studio「游戏 Mod 管理」中禁用对应 MOD，切回游戏按 **`F7`** 即可还原原始外观。
- **移除整合包**：退出游戏并备份个人内容。仅对安装前未使用其他加载器的干净环境，移出本包的 `BepInEx`、`StarSaviorX-Tools`、`winhttp.dll`、`doorstop_config.ini` 和 `.doorstop_version`。已有环境请还原原备份。

### F6 无反应 / Troubleshooting

确认焦点在游戏窗口，部分键盘需按 Fn + F6。查看本次启动的 `BepInEx/LogOutput.log` 是否出现 `Loaded v0.3.3`（插件内部版本）或 `Plugin disabled`。没有日志时，检查解压层级和游戏根目录的 `preloader_*.log`。F8 需要当前有活动角色，导出目录为 `BepInEx/plugins/StarSaviorX/exports/`。

---

## ⚠️ 已知边界与验证说明 / Known Limits

- 桌面工具内的 3D 视口与离线动作预览采用基础材质与近似姿态，**不能替代游戏内真实 Shader（如 NiloToon 描边/阴影）、动态物理骨及全动作验证**。
- 涉及大角度抬臂、扭腰或半透明双层材质的服装，请务必在游戏内使用多角度旋转与动态动作进行实机验收。
- 游戏客户端更新后，若 `NKC.dll` 指纹或内部结构发生变化，旧版 MOD 或插件可能失效，需重新核对兼容性后再使用。

---

## 📜 许可与免责声明 / License & Disclaimer

使用本工具前请先完整阅读 **[DISCLAIMER.md](DISCLAIMER.md)** 与 **[LICENSE.txt](LICENSE.txt)**。

Please read **[DISCLAIMER.md](DISCLAIMER.md)** and **[LICENSE.txt](LICENSE.txt)** carefully before downloading or using this software.
