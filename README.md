# Okrome Releases

> **Okrome**（`okrome`）桌面端 AI 智能审片与色彩科学精修工具的官方公开安装包分发仓库。

- 官方网站与使用说明：[https://doom40k.github.io/okrome-homepage/](https://doom40k.github.io/okrome-homepage/)
- 最新版本下载：[GitHub Releases](https://github.com/doom40k/okrome-releases/releases)

## 安装包说明

| 平台 | 文件后缀 | 适用环境 |
| --- | --- | --- |
| macOS (Apple Silicon) | `*_aarch64.dmg` | M1 – M4 系列芯片（支持 CoreML 硬件加速） |
| macOS (Intel) | `*_x64.dmg` | Intel x86_64 芯片 Mac |
| Windows (推荐向导) | `*_x64-setup.exe` | Windows 10 / 11 (64-bit) |
| Windows (MSI 安装包) | `*_x64_en-US.msi` | Windows 10 / 11 (64-bit) |

> **macOS 首次打开提示「无法验证开发者」或「已损坏」**  
> 将应用拖入「应用程序」后，在终端执行一次以下命令即可正常打开：
>
> ```bash
> xattr -cr /Applications/okrome.app
> ```
> （注：`v0.1.1` 历史包应用名为 `/Applications/Lumina.app`）
