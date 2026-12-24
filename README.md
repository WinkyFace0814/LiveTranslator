# LiveTranslator · AI 实时同传（R7 邀测版）

本项目是 Windows 桌面端个人开发的 AI 实时双语字幕应用，用于理解外语课程、在线会议和媒体内容。它不是官方翻译服务，也不是考试辅助工具。

[项目介绍](https://winkychai.cn/live-translator/) · [轻量版 / Lite](docs/Lite.md) · [完整版 / Full](docs/Full.md)

> **发布状态 / Release status：** 轻量版与完整版均已公开：[Lite Release](../../releases/tag/r7-lite) · [Full Release](../../releases/tag/r7-full)。两者均为非商业研究/评估预发布版；安装器未签名，干净 Windows 端到端复测尚未全部覆盖，源码未公开。

**网盘整包下载（免分卷）**：也可前往 [个人主页 · LiveTranslator](https://winkychai.cn/live-translator/)，按页面提示获取百度网盘下载链接。网盘提供完整压缩包，下载后直接解压并运行安装器，无需下载、合并 GitHub 的 7 个分卷。具体版本以网盘文件名为准。

**Single-archive alternative:** Visit the [project website](https://winkychai.cn/live-translator/) for the Baidu Netdisk download. No GitHub split-file joining is required; download the archive, extract it and run the installer. Check the archive filename for its version.

## 选择版本 / Choose an edition

| | 轻量版 Lite | 完整版 Full |
|---|---|---|
| 安装包 | 约 246 MB | 约 13.6 GB（分卷） |
| 空间建议 | 3 GB | 45 GB |
| 显卡 | 不需要独显；CPU 识别 | NVIDIA CUDA 兼容显卡及驱动 |
| 本地识别 | Whisper Base | Whisper Base / large-v3 |
| 轻量混合 | 本地识别 + DeepSeek | 支持 |
| 纯云端 | Azure Speech + DeepSeek | 支持 |
| 全离线 | 不支持 | Qwen 3B / 8B，自动推荐或手动选择，只安装所选档位 |

所有模式都支持双语实时字幕、源语言选择、对话式 AI 应答/重答、可选历史记录和课后摘要；具体功能取决于模型、运行模式及网络。云端语音模式需手动指定语种（当前 23 种语种/地区），本地识别覆盖更多语言。F4 开关同传、F5 自动应答、F7 手动应答、F8 字幕专注。该版本默认采集电脑播放声音，不是麦克风同传。

## 安装与卸载

1. 正式开放下载后，从对应 Release 下载安装包（完整版按说明下载全部分卷并合并），解压至独立目录。
2. 阅读原包中的 `先读我-安装与卸载.txt` 和第三方许可证，运行 `LiveTranslator-Setup.exe`。
3. 缺少 VB-CABLE 时，安装器引导安装原厂基础版；完整版需要可用 NVIDIA 驱动，必要时按安装引导重启。不要关闭系统安全防护；自制安装器未签名，请先核对 SHA-256。
4. 若使用联网模式，用户需提供自己的 DeepSeek API Key；纯云端还需 Azure Speech Key 和区域。离线模式无需 API Key。
5. 卸载：Windows 已安装应用或 `卸载同传.cmd`。可选是否保留课堂记录；共享驱动和共享已存凭据不会自动删除，清除密钥请使用应用内入口。

## 隐私、费用与限制

默认不保存课堂字幕。轻量混合将识别文本及所需上下文发送 DeepSeek；纯云端还向 Azure 发送音频片段；联网应答、摘要可能发送相关文本。全离线模式本机处理。API 费用由使用者账户承担。在授课、会议或录音前取得适当许可；禁止在不允许使用辅助软件的考试期间使用。

本版仅供非商业研究或评估邀测，不保证准确性、可用性或持续维护；自动应答可能误判，翻译与摘要均可能出错。3B 模型仅限非商业研究或评估。第三方组件仍受各自许可证约束，VB-CABLE 为捐赠软件，NVIDIA 驱动不随包提供。未授权第三方再分发，也不附加新的开源许可。安装器未签名；请核对哈希及原包许可。请勿传播尚未公开的邀测下载链接或密钥。

## English summary

LiveTranslator R7 is a Windows x64 real-time bilingual subtitle and optional AI Q&A application. Lite runs CPU speech recognition with cloud translation (DeepSeek), or Azure Speech plus DeepSeek. Full adds local/offline speech recognition and Qwen 3B/8B inference; it needs a compatible NVIDIA CUDA GPU and approximately 45 GB of free disk space. Lite needs about 3 GB, no dedicated GPU. Cloud APIs require your own keys and may incur charges. The installer is unsigned; keep security protection enabled and verify SHA-256. This is a non-commercial research/evaluation preview, not a guaranteed translation service. Do not use during prohibited exams. Respect consent, privacy and bundled third-party licenses. No continuing maintenance is promised.
