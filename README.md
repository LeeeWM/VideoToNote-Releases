# VideoToNote · Windows 64 位

把 B 站和 YouTube 视频整理成带时间戳的全文，按模板生成笔记，审阅后保存到 Obsidian 笔记库。也可以导入本地音频、网页、文字版 PDF 和字幕文件。

**[下载最新版](https://github.com/LeeeWM/VideoToNote-Releases/releases/latest)** · 在 Assets 中选择文件名含 `portable-win64` 的 ZIP 包。GitHub 自动生成的 Source code 压缩包只含本页说明。

## 第一次使用

1. 将 ZIP 完整解压到可写目录，打开 `win-unpacked` 文件夹，双击 `VideoToNote.exe`。请保留同目录下的所有文件。
2. 在设置向导中选择笔记保存目录和转写模型。没有合适的显卡时可选择 CPU。生成 AI 笔记或使用问答功能时，需要配置模型服务和自己的 API 密钥。
3. 粘贴视频链接，先选择「只提取文字」检查全文。程序优先读取字幕，缺少字幕时使用 Whisper 转写。首次使用转写模型需要联网下载。
4. 选择笔记模板生成草稿，核对内容后确认入库。按 Ctrl+K 搜索已保存的笔记。

## 数据与更新

应用数据保存在 `%APPDATA%\VideoToNote`。更新前请退出应用，备份此目录和笔记库，再将新版解压到新目录。使用云端模型时，相关内容会发送给所选服务商。请勿公开密钥、Cookie 或个人配置。

本仓库仅提供桌面版下载和使用说明。便携包未签名，不含 Whisper 模型或独立的 ChatGPT 插件。
