# LiveTranslator R7 · 完整版 / Full

> 安装包及分卷已公开：[下载 Full Release](https://github.com/chaijingjie280-ship-it/LiveTranslator/releases/tag/r7-full)。非商业研究/评估预发布版；安装器未签名，干净 Windows 端到端复测尚未全部覆盖。


Windows x64；约 13.6 GB 下载，建议原包解压和安装预留 45 GB。需要 NVIDIA CUDA 兼容显卡与驱动。包含轻量混合、纯云端及完全离线模式；安装器按可用显存推荐 3B/8B，亦可手动选择，仅安装所选模型。3B 仅限非商业研究或评估；8B 模型许可及各组件详细条款随包。

## 下载和安装

**网盘整包下载（免分卷）**：也可前往 [个人主页 · LiveTranslator](https://winkychai.cn/live-translator/)，按页面提示获取百度网盘下载链接。网盘提供完整压缩包，下载后直接解压并运行安装器，无需下载、合并 GitHub 的 7 个分卷。具体版本以网盘文件名为准。

**Single-archive alternative:** Visit the [project website](https://winkychai.cn/live-translator/) for the Baidu Netdisk download. No GitHub split-file joining is required; download the archive, extract it and run the installer. Check the archive filename for its version.

**GitHub 分卷下载：**

1. 下载 `.zip.001` 到 `.zip.007` 七个分卷、`Join-Full.cmd` 及 `Full-SHA256SUMS.txt` 到同一目录。每个分卷不超过 GitHub 2 GiB 限制。不要下载其他版本的分卷。
2. 双击 `Join-Full.cmd`，它先核对每个分卷 SHA-256，再合并为原始 ZIP 并核验完整 ZIP 哈希；如果不能运行，可使用支持分卷 ZIP 的 7-Zip，从 `.zip.001` 打开，核验分卷哈希。为合并 ZIP 另预留约 14 GB，合并后可自行清除下载分卷以节约空间。
3. 完整解压合并生成的 ZIP，阅读原包 `先读我-安装与卸载.txt`，运行 `LiveTranslator-Setup.exe`。安装器未签名，保持系统防护开启。缺少 NVIDIA 驱动或 VB-CABLE 时按引导操作。

离线模式无需 API Key；联网模式使用自己的 DeepSeek/Azure Key，可能计费。禁止考试违规使用；默认不保存课堂字幕，联网所需音频/文本可能发送服务商，尊重隐私和第三方许可。不承诺持续维护。

English: Download all seven parts to the same folder, verify checksums and join the original ZIP before extracting. Full adds offline local 3B/8B translation, CUDA-compatible GPU required. Cloud APIs use your own keys. Non-commercial research/evaluation preview; unsigned installer.

Original ZIP SHA-256: `a28c12b5bff1e2a3e33e9e3c7c39385a89587f9aa38d6cb263d51c208a3d8d19`
