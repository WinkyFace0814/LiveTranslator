# LiveTranslator · AI 实时同传

## R8.4 · 最新测试版 / Latest preview

**[从 GitHub 下载 R8.4 / Download R8.4](https://github.com/WinkyFace0814/LiveTranslator/releases/tag/r8.4)**

- Windows 原生 WASAPI 声音回环，默认无需 VB-CABLE；支持系统默认输出、指定设备与支持系统上的指定应用捕获。
- 新增启动调优进度条、加载/就绪状态；保留 8B 与 Qwen4 本地模型、混合和云端、字幕、问答与课程摘要。
- 完整 ZIP 通过分卷下载，按 Release 说明合并与校验。主页网盘目前可能仍提供旧版本；R8.4 网盘链接待作者更新。
- 非商业研究/评估预发布，未签名；已在开发机通过安装文件校验和设备自检，不保证所有其他设备的兼容性。

Native Windows loopback audio, per-device and supported per-app capture, and visible model warm-up progress. Download the GitHub parts and verify the ZIP before installation.


Windows 桌面端个人开发的实时双语字幕与 AI 应答应用，用于外语课程、会议及媒体内容。它不是官方翻译服务或考试辅助工具。

[项目介绍](https://winkychai.cn/live-translator/) · [R8.1 测试版](../../releases/tag/r8.1) · [R7 轻装版](../../releases/tag/r7-lite) · [R7 完整版](../../releases/tag/r7-full)

> 三版本均为非商业研究/评估预发布版本。安装器未签名，其他机器与干净 Windows 环境测试尚未全部覆盖，源码未公开。

**网盘整包下载（免分卷）**：前往 [个人主页 · LiveTranslator](https://winkychai.cn/live-translator/) 获取三个版本共用的百度网盘链接。选择对应文件名，下载后完整解压并运行安装器，无需合并 GitHub 分卷。

## 选择版本 / Choose an edition

| | R7 轻装版 Lite | R7 完整版 Full | R8.1 测试版 Preview |
|---|---|---|---|
| 原始 ZIP | 246 MB | 13.60 GB（7卷） | 34.80 GB（18卷） |
| 建议空间 | 3 GB | 45 GB | 115 GB（原包、解压与全量安装同盘；分卷留存另需约35 GB） |
| 识别 | Whisper Base | Whisper Base / large-v3 | Whisper Base / large-v3 |
| 显卡 | 无需独显 | NVIDIA CUDA | 离线建议 NVIDIA CUDA |
| 轻量混合 / 纯云端 | 支持 | 支持 | 支持 |
| 全离线 | 不支持 | Qwen 3B / 8B | Qwen 8B / Qwen4 35B |
| 模型管理 | — | 按显存推荐 | 自动性能调优、个人资料/场景应答、独立模型管理 |

R8.1 实测基础安装 4.19 GB、8B 与大语音模型 12.50 GB、全量 35.90 GB。旗舰实测参考 RTX 5070 12 GB 显存、24 GB 内存，非最低配置保证。3B 权重不随 R8.1 包提供，只可自行导入合法非商业评估副本。

支持双语实时字幕、AI 应答、可选历史记录和课后摘要。实际功能取决于运行模式、模型与网络。默认采集电脑播放声音，不是麦克风同传。

## 安装与卸载

1. 从对应 Release 下载 ZIP 或全部分卷。R8.1 运行 Join-R81.cmd，R7 完整版运行 Join-Full.cmd，核验每卷及原 ZIP 的 SHA-256。
2. 完整解压后阅读随包指南、条款和第三方许可。R8.1 运行 LiveTranslator-R81-Setup.exe；R7 运行 LiveTranslator-Setup.exe。
3. 按指引从官方渠道安装缺失的 VB-CABLE 及适用 NVIDIA 驱动，保持系统安全防护开启。
4. 联网模式需自备 DeepSeek API Key，纯云端另需 Azure Speech Key 和区域；完全离线无需 API Key。
5. 通过 Windows 已安装应用卸载。R8.1 保留 data、logs、用户新增文件与凭据。详见随包指南。

## 隐私、费用与限制

默认不保存课堂字幕。联网模式可能将识别文本、上下文、语音片段发送至对应服务，API 费用由使用者承担；全离线模式本机处理。请保护个人信息、获得适当许可，禁止考试违规使用。

仅供非商业研究或评估测试，不保证准确性、可用性或持续维护。第三方组件受各自许可证约束；3B 仅限非商业研究或评估。VB-CABLE 为捐赠软件；驱动不随 R8.1 分发。未签名安装器请先核对 SHA-256；未完成全面安全或法律审计。未授权第三方再分发。

## English summary

LiveTranslator is a Windows x64 real-time bilingual subtitle and AI Q&A application. R7 Lite offers CPU speech recognition with cloud translation; R7 Full adds local 3B/8B translation. R8.1 adds optional 8B and Qwen4 35B, automatic performance tuning, context-aware answers and model management. R8.1 ships no 3B weights; legal evaluation copies may be imported separately. Cloud modes require personal API keys and may incur charges. Non-commercial research/evaluation preview; unsigned installer. Verify checksums and respect consent, privacy and third-party licenses. No continuing maintenance is promised.

Legacy docs: [R7 Lite](docs/Lite.md) · [R7 Full](docs/Full.md).
