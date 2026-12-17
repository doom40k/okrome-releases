<div align="center">

# Okrome — 本地优先的桌面端 AI 摄影精修与色彩工作台

**智能审片诊断 · 端侧智能主体选区 · 线性光色彩科学 · 3D LUT · 无损广色域导出**

[![Latest Release](https://img.shields.io/github/v/release/doom40k/okrome-releases?label=Latest%20Release&color=111111&style=flat-square)](https://github.com/doom40k/okrome-releases/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-macOS%20%7C%20Windows-222222?style=flat-square)](https://github.com/doom40k/okrome-releases/releases)
[![Privacy](https://img.shields.io/badge/Privacy-Local%20Processing-0A84FF?style=flat-square)](https://doom40k.github.io/okrome-homepage/)
[![Official Site](https://img.shields.io/badge/Official%20Site-Okrome%20Homepage-black?style=flat-square)](https://doom40k.github.io/okrome-homepage/)

[官方网站与功能演示](https://doom40k.github.io/okrome-homepage/) · [下载最新版本](https://github.com/doom40k/okrome-releases/releases/latest) · [查看全部历史版本](https://github.com/doom40k/okrome-releases/releases)

<br />

<img src="./assets/okrome-banner.jpg" alt="Okrome 桌面端 AI 摄影智能精修与色彩工作台暗黑界面展示 — 支持前后分屏对比、直方图分析、色彩科学预设与 AI 诊断清单" width="100%" />

</div>

---

## 简介｜What is Okrome?

**Okrome** 是一款专为摄影师、摄影爱好者及视觉创作者打造的 **本地优先桌面端 AI 摄影快速精修与色彩科学工作台**（支持 macOS 与 Windows 原生安装）。

不同于将原图上传云端的黑盒一键滤镜，也不同于门槛高企的传统大型后期软件，Okrome 将 **视觉大模型审美诊断**、**端侧高精度智能选区** 与 **专业线性光色彩管理管线** 结合在一起：

1. **AI 先读懂照片问题再给建议**：自动分析光影反差、过曝高光、主体暗部与白平衡偏差，给出有理有据的分级调色清单，而不是盲目套滤镜。
2. **局部选区精准不越界**：自动区分天空、人像肤色、花鸟、建筑与前后景层次，独立润饰目标区域而不污染周边画面。
3. **专业级色彩工程与全参数精修**：内置电影/相机风格色彩科学预设、`.cube` 3D LUT 支持与完整暗房参数微调台，原图始终留在本机，在本地直接无损导出高画质成片。

---

## 立即下载｜Download (`v0.1.3`)

> 前往 [Releases 页面](https://github.com/doom40k/okrome-releases/releases/latest) 随时获取最新签名/安装包，或直接点击下方对应系统版本下载：

| 操作系统 | 芯片 / 架构 | 安装包文件 | 文件大小 | 下载链接 |
| --- | --- | --- | --- | --- |
| **macOS** | Apple Silicon | `okrome_0.1.3_aarch64.dmg` | 13.1 MB | [立即下载 (.dmg)](https://github.com/doom40k/okrome-releases/releases/download/v0.1.3/okrome_0.1.3_aarch64.dmg) |
| **macOS** | Intel (x86_64) | `okrome_0.1.3_x64.dmg` | 14.6 MB | [立即下载 (.dmg)](https://github.com/doom40k/okrome-releases/releases/download/v0.1.3/okrome_0.1.3_x64.dmg) |
| **Windows** | 64-bit (安装向导推荐) | `okrome_0.1.3_x64-setup.exe` | 8.6 MB | [立即下载 (.exe)](https://github.com/doom40k/okrome-releases/releases/download/v0.1.3/okrome_0.1.3_x64-setup.exe) |
| **Windows** | 64-bit (MSI 安装包) | `okrome_0.1.3_x64_en-US.msi` | 12.2 MB | [立即下载 (.msi)](https://github.com/doom40k/okrome-releases/releases/download/v0.1.3/okrome_0.1.3_x64_en-US.msi) |

### macOS 首次打开提示说明

当前安装包暂未配置 Apple 商店公证签名。如果在 macOS 上将 `okrome.app` 拖入「应用程序」后，首次双击提示「无法验证开发者」或「已损坏」，请在系统「终端（Terminal）」中执行一次以下命令即可正常打开：

```bash
xattr -cr /Applications/okrome.app
```

> 注：早期历史版本 `v0.1.1` 的应用名称为 `/Applications/Lumina.app`。

---

## 核心能力｜Key Features

### 1. AI 审片诊断与局部智能选区
- **可解释的 AI 诊断清单**：基于全局影调统计与画面内容，输出包含光影评价与分级优化建议的清单（全局影调、高光压暗、主体提亮、色温矫正等），可逐项勾选或微调权重，也能直观预览每条建议对应的选区范围。
- **多维度场景与主体分离**：端侧智能解析前景、中景、远景、天空与人像区域，精准锁定人物、建筑、花鸟与大片天空，大幅减少边缘白边光晕与误调问题。
- **本地画质守门自检**：自动识别潜在过曝、过饱和溢出与整体偏灰，稳住自然耐看的出片底线。

### 2. 线性光色彩科学与广色域管理
- **全链路色彩管理**：原生读取原图内嵌 ICC 色彩配置（兼容 Display P3 / Adobe RGB / sRGB），支持导出时保留或转换嵌入目标色域，并完整写回 EXIF 拍摄信息。
- **内置 5 套经典色彩科学引擎**：标准直出、哈苏自然、富士经典正片、柯达 Portra、电影青橙、莱卡德味，一键切换全局色彩风格并可自由调节应用强度。
- **专业 3D LUT 与三段式色轮**：支持导入行业通用 `.cube` 3D LUT 文件，提供阴影 / 中间调 / 高光三段式色轮、8 通道 HSL 精准控色及减色密度调整。

### 3. 完整桌面级暗房参数精修台
- **影调与色彩基础**：曝光、对比度、高光 / 阴影、白场 / 黑场 / 伽马色阶、顺滑色调曲线、色温与色调平衡。
- **质感与空气感调节**：自然去雾（Dehaze）、微纹理增强、防光晕清晰度、高光柔光（Glow）以及边缘保护锐化。
- **实时分屏对照与本地高性能渲染**：支持左右拖拽分屏对比、原图 / 优化预览即时切换，单遍多线程渲染直接输出高画质 JPEG / WebP / PNG。

### 4. 原图零上传 · 自由接入主流视觉大模型
- **隐私优先架构**：所有高像素原图解码、局部抠图、色彩演算与成片导出均 100% 在本机完成；仅在调用 AI 审片时按需发送压缩预览图。
- **灵活兼容多协议模型**：支持配置个人 API Key 接入 **DeepSeek**、**OpenAI / 兼容接口**、**Google Gemini**、**Anthropic Claude** 或本机 **Ollama** 多模态模型。

---

## 快速上手｜Quick Start

1. **安装软件**：从上方下载对应系统的 `.dmg` / `.exe` / `.msi` 安装包并打开 Okrome。
2. **配置模型接口**：点击右上角设置图标，填入你常用的视觉大模型 API Key（或连接本地 Ollama）。
3. **导入与精修**：拖入任意照片 → 点击 **「AI 审片」** 获取优化清单与推荐色彩科学 → 按需勾选或切换至「手动微调」精修 → 一键导出无损广色域成品。

---

## 常见问题｜FAQ

<details>
<summary><strong>1. Okrome 会把我的高清原图上传到服务器吗？</strong></summary>

不会。高像素原图始终保存在你的本地设备中，图像解码、选区计算、色彩科学渲染与导出均在本机离线运行；只有触发「AI 审片」向你配置的视觉大模型请求建议时，才会发送轻量化压缩预览图。

</details>

<details>
<summary><strong>2. 支持哪些图片格式与色彩空间？</strong></summary>

支持常见的 JPEG、PNG、WebP、TIFF 等主流格式，自动识别图片内嵌的 sRGB、Display P3、Adobe RGB 等 ICC 色彩配置文件，并支持按需无损导出与回写 EXIF 元数据。

</details>

<details>
<summary><strong>3. 适合摄影新手还是专业摄影师？</strong></summary>

两者皆宜：如果你刚入门后期修图，可以直接参考 AI 审片给出的问题诊断与分项建议一键出片；如果你习惯精确控色，可以使用内置色彩科学、`.cube` 3D LUT、色阶曲线、三段式色轮与 8 通道 HSL 进行深度精调。

</details>

<details>
<summary><strong>4. 为什么官网或这里只有安装包，没有源代码？</strong></summary>

Okrome 是一款闭源桌面端影像软件，`doom40k/okrome-releases` 为官方公开二进制安装包与版本发布归档仓库。如需了解产品详情与交互演示，欢迎访问 [Okrome 官方网站](https://doom40k.github.io/okrome-homepage/)。

</details>

---

## English Overview

**Okrome** is a local-first desktop **AI photo editor and color grading darkroom** for **macOS** (Apple Silicon & Intel) and **Windows** (64-bit).

- **AI Aesthetic Review & Smart Masking**: Analyzes lighting, exposure, and tonal balance with your preferred Vision LLM (OpenAI-compatible, DeepSeek, Gemini, Claude, or local Ollama), then applies local subject, sky, and portrait masking for clean regional adjustments.
- **Linear-Light Color Science & ICC Workflow**: Full Display P3 / Adobe RGB / sRGB color management, 5 curated camera & cinema color profiles, `.cube` 3D LUT import, shadow/midtone/highlight color wheels, and 8-channel HSL control.
- **Complete Non-Destructive Retouching**: Exposure, tone curves, levels, dehaze, micro-texture, clarity, highlight glow, sharpening, and real-time split comparison—with fast multi-threaded local export and EXIF preservation.

Download the latest installers from [GitHub Releases](https://github.com/doom40k/okrome-releases/releases/latest) or explore the studio preview on the [Official Website](https://doom40k.github.io/okrome-homepage/).
