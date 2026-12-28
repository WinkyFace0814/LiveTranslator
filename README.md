# LiveTranslator · AI 实时同传

Windows 桌面端个人开发的实时双语字幕与 AI 应答应用，用于外语课程、会议及媒体内容。不是官方翻译服务或考试辅助工具。

## R8.4.1 OnDemand · 推荐按需安装版 / Latest preview

**[官网直接下载安装](https://download.winkychai.cn/LiveTranslator-R84-OnDemand-Setup.exe)**（2.81 GB 单个 EXE，无需分卷） · **[GitHub Release](https://github.com/WinkyFace0814/LiveTranslator/releases/tag/r8.4.1)** · [项目介绍及网盘入口](https://winkychai.cn/live-translator/)

安装主程序后，在应用内模型中心按需选择模型，无须下载 30 多 GB 的整包。支持断点续传、SHA-256 校验、按文件修复、离线导入及模型卸载；保留启动自适应调优、同传字幕、AI 应答与课程摘要。

- **原生音频输入**：Windows WASAPI 系统回环、指定设备以及兼容系统的指定应用捕获，原生模式无需虚拟声卡。
- **三种运行模式**：完全离线（模型下载后无需 API Key）、本地识别 + 在线翻译、纯云端。在线服务需要自己的 API Key，费用由服务提供商收取。
- **按需安装**：主程序安装约 4.04 GB；模型可分别下载，不必全部安装。以下为下载大小约值。

| 模型 | 下载大小 | 主要用途 |
|---|---:|---|
| Whisper Base | 146 MB | CPU 识别、轻量模式 |
| Whisper large-v3 | 3.09 GB | 高质量识别，兼容 GPU 加速 |
| Qwen3 8B | 5.23 GB | 日常本地翻译 |
| Qwen4 35B | 23.40 GB | 旗舰本地翻译、自适应性能调优 |

Windows x64。基础模式无需独显；本地大模型建议兼容 NVIDIA CUDA GPU 及充足内存/磁盘。指定应用捕获需要支持该功能的 Windows 版本。RTX 5070 12 GB / 24 GB RAM 为开发测试环境，不代表最低配置保证。

### 安装

- 推荐从官网获取单个 EXE。GitHub 单附件大小受限，本版为两个二进制分卷；下载两卷与 `Join-R841.cmd`、清单和 SHA-256 文件，放在一起，运行脚本核验再合并。预留合并所需的额外约 2.81 GB 空间。
- 原始 EXE SHA-256：`cd94dd4c6cebff84892665046fbd36816df94588d3b7bf9223bcb5398ebec3f6`。
- 验证后手动运行安装器，打开模型中心并按需下载；可插入已拥有的合法模型副本。卸载、升级前按随包说明备份数据及模型，不删除个人历史。
- 中国大陆下载直链可能受到跨境网络影响，可查看[官网的网盘入口](https://winkychai.cn/live-translator/)（确认版本和文件名）。

## 历史版本 / Earlier previews

| 版本 | 下载 | 特点 |
|---|---|---|
| [R8.4](../../releases/tag/r8.4) | 完整 ZIP 分卷 | WASAPI 原生回环、8B/旗舰可选、启动调优 |
| [R8.1](../../releases/tag/r8.1) | 34.80 GB ZIP 分卷 | 本地 8B/35B、自动调优及独立模型管理 |
| [R7 Lite](../../releases/tag/r7-lite) | 246 MB ZIP | CPU 识别 + 云端翻译 |
| [R7 Full](../../releases/tag/r7-full) | 13.60 GB ZIP 分卷 | 可选本地翻译组件 |

历史版本按其独立 Release 说明安装。R8.4.1 不随包提供研究用途的 3B 模型权重；如自行导入第三方模型，请遵守相应许可。

## 隐私、费用与限制

默认不保存课堂字幕。联网模式可能将识别文本、上下文或语音片段发送至相应服务；完全离线模式在本机处理。请保护个人信息、获得适当许可，禁止考试违规使用。

仅供非商业研究或评估测试，不保证准确性、可用性或持续维护。第三方组件受各自许可证约束；未授权第三方再分发。安装器未使用受信任代码签名，下载后请先核验 SHA-256，保持系统安全防护开启。R8.4.1 已在开发机验证空安装、4619 个名单文件完整性、模型与本地模式、重装及卸载；其他设备、全新 Windows、长时间课堂未全面覆盖。

[官方技术支持](https://winkychai.cn/live-translator/support/) · [隐私政策](https://winkychai.cn/live-translator/privacy/) · [用户协议](https://winkychai.cn/live-translator/terms/) · [第三方许可](https://winkychai.cn/live-translator/legal/)

## English summary

LiveTranslator is a Windows x64 real-time bilingual subtitle and AI Q&A application. R8.4.1 OnDemand is a 2.81 GB model-free installer: download selected Whisper and Qwen models in the app, with checksum verification, resume, repair, import and removal. Native WASAPI audio capture, offline, hybrid and cloud modes, local performance tuning, captions, Q&A and summaries. Cloud modes require user-provided API keys and may incur charges. **[Official single-file download](https://download.winkychai.cn/LiveTranslator-R84-OnDemand-Setup.exe)** or [GitHub two-part release](https://github.com/WinkyFace0814/LiveTranslator/releases/tag/r8.4.1). Non-commercial research/evaluation preview; unsigned installer. Respect privacy, consent and third-party licenses. R8.5 Store testing is separate; this is not a Store-certified package.

Legacy docs: [R7 Lite](docs/Lite.md) · [R7 Full](docs/Full.md).
