# Plain Craft Launcher Clock

简体中文 | [English](README-EN.md) | [繁體中文](README-ZH_TW.md)

> 在 **PCL CE** 基础上做的第三方修改版：**把服务器 / 可执行 `.jar` 的启动直接集成进启动器，当然，我们也更新了新的功能，也可以用于普通启动游戏。**。
> 不是原版 PCL，也不是原版 PCL CE，与原作者无隶属关系。

PCL / PCL CE 本身是 Minecraft 客户端启动器。Clock 加的是「开服」这一侧——让启动器能拉起服务端或任意可执行 `.jar`，并围绕它补了服务器管理、联机和界面相关的东西，也会为普通玩家更新，有有趣的更新内容。

---

## 一、服务器与联机

| 功能 | 版本 | 说明 |
| --- | --- | --- |
| 「服务器」页面 | `v0.19beta` / `v0.20beta` | 最早的地基版本里就有这个页面。v0.20beta 只修了「页面打不开」，维护者当时明确写了「不建议使用」 |
| FRP 内网映射 | `v1.0.0` | 设置位于「更多工具」，用于把服务端暴露给外网联机 |
| Web 服务器管理界面 | `v1.20.0beta` | 用网页管理服务器，可在局域网内访问；走公网需要自己搭 Web 托管环境。**该版本明确说明密码不是以不可逆格式保存**，公网暴露请谨慎，别复用重要密码 |
| 三端互通 | `v1.26.0` | 服务端 / 桌面端 / 移动端互通，目前主要做两件事：局域网文件传输、服务器管理。维护者说后续会按反馈继续加功能 |
| HTTPS 协议与证书支持 | `v1.26.0` | 该版本的修复项之一 |
| 基岩版支持 | `v1.26.0` | **目前只是框架和空壳，没有实际功能**——维护者特意单独说明，以免误会 |

## 三、界面与个性化

- `v1.0.0`：UI 整体现代化、更好看的透明玻璃效果；更完整的管理界面与详细信息页；新增若干特殊 UI 控件页，位于「个性化」。
- `v1.26.0`：更自由的自定义页面、插件下载页、更多动画。另有一条实用提示：**把视频放进背景图片文件夹，点「刷新」即可把视频当背景加载**。
- `v1.27.0`：亚克力（透明）模式下给字体加上彩色，解决透明背景下字体看不清的问题。
- 维护者在 `v1.26.0` 提过一个**尚未实现的设想**：以后可能做与 Wallpaper Engine 交互的插件
---
## 版本更新记录

完整发布说明与安装包见 [Releases](https://github.com/klnalortk/Plain-Craft-Launcher-Clock/releases)。

---

## 下载与运行

版本 **[下载](https://github.com/klnalortk/Plain-Craft-Launcher-Clock/releases)**（2026-11-21）：


- 目前发行 Windows 程序，安卓仍然在开发。按上游要求准备 **.NET 10 Desktop Runtime**；exe 是否自带运行时未经确认，装上运行时更稳妥。
- 平台支持沿用 PCL CE：**Windows 10 1809 (17763) 及以上完整支持**；Windows 8 ~ 1809 理论能跑但不保证；Windows 7 及以下不支持；macOS / Linux 只能交叉编译、产物仍需拿到 Windows 测试。本修改版没有 Linux / macOS 包。
- `v1.26.0` 发布说明另给了站外下载：https://wwbmg.lanzouv.com/b01i60cnif ，密码 `pclc`。优先用本仓库 Releases。
- **没有自动更新**，升级请回 Releases 页手动下载。

| 想下载 | 地址 |
| --- | --- |
| 原版 PCL | https://afdian.com/a/LTCat |
| PCL CE 官方 | https://github.com/PCL-Community/PCL-CE/releases/latest |
| **Clock（本版）** | [本仓库 Releases](https://github.com/klnalortk/Plain-Craft-Launcher-Clock/releases) |

**请不要在别的网站下载 PCL / PCL CE / Clock，有盗号风险。**

---

## 几句必要的提醒

- 这是**非官方修改版**，不得以任何方式暗示原作者为您背书；本版问题请提到 [本仓库 Issues](https://github.com/klnalortk/Plain-Craft-Launcher-Clock/issues)，不要提交到上游仓库
- 单人维护，产物未附签名校验文件；代码可能存在错误，也不保证运行稳定，**使用风险自负**。
- 原作者 **龙腾猫跃** —— https://afdian.com/a/LTCat 。许可证沿用上游：`Plain Craft Launcher 2/` 主体程序适用自定义许可证（现行文本见 [PCL.Launcher/LICENCE](https://github.com/PCL-Community/PCL-CE/blob/dev/PCL.Launcher/LICENCE)），其余目录适用 Apache-2.0；任何修改、分发须遵守相应条款。

 ---
 
##  支持平台

| 操作系统 | 支持情况 | 环境要求 |
|---|---|---|
| Windows 10 1809 (17763) 或更高 | ✅ 完整支持 | [.NET 10 Desktop Runtime](https://get.dot.net/10) |
| Windows 8 - Windows 10 1809 (17763) | ⚠️ 理论能跑，酌情提供社区支持 | [.NET 10 Desktop Runtime](https://get.dot.net/10) |
| Windows 7 或更低版本 | ❌ 不支持 | / |
| macOS / Linux / 其他操作系统 | ⚠️ 仅跨平台开发支持（交叉编译） | [.NET 10 SDK](https://get.dot.net/10) |

**✅ 完整支持**：尽可能提供一切相关支持，但必须确保启动器为最新版本。

**⚠️ 理论能跑，酌情提供社区支持**：PCL CE 应该可以在这些平台上运行，但不保证功能完全可用。你可能需要升级到完整支持的系统版本以获得进一步社区技术支持。

**❌ 不支持**：PCL CE 在这些平台的可用性较低，甚至压根打不开。请升级操作系统以使用 PCL CE。

**⚠️ 仅跨平台开发支持（交叉编译）**：PCL CE 的源代码可以在 macOS 与 Linux 平台编译，但无法直接运行。作为开发者，你可以在这些平台上进行开发，然后将编译产物转移到 Windows 系统测试。


## 正式说明页
 **项目名称**：Plain Craft Launcher Clock
- **原作者**：龙腾猫跃，https://afdian.com/a/LTCat
- **开源义务**：本仓库代码完全公开，任何修改、分发必须同样遵守上述许可证条款。
- **非官方性**：不得以任何方式暗示原作者为您背书或认可此修改版。
- ## 免责声明

代码可能存在错误，也不保证运行稳定。使用风险自负
温馨提示：请不要在别的网站下载PCL或PCL CE！！！有盗号风险。
PCL下载地址：https://afdian.com/a/LTCat
PCL CE下载地址：https://pclce-web.demo.fis.ink/
如果你也喜欢Minecraft，不妨购买正版和伙伴们一起游玩吧
## 不是原版的PCL CE/PCL是修改版！
## 它只是为原来的PCL CE 添加了jar服务器启动的功能
This is a project to add brand-new features to the Plain Craft Launcher (PCL CE)! It’s designed to launch servers or any executable .jar files, and it integrates server startup directly into PCL.
