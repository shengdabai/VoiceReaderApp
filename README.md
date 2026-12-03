# VoiceReaderApp

[简体中文](#中文) · [Run from Xcode](#run-from-xcode) · [Offline checks](#offline-checks)

An iOS reader that speaks PDF, EPUB, Markdown, TXT, and text extracted from web articles. It starts with **on-device speech**. Optional remote text-to-speech can play an existing provider voice when explicitly enabled. Voice selection supports Mandarin Chinese (`zh-CN`), US English (`en-US`), and German (`de-DE`). These are speech options, not a promise that the entire app interface is translated.

## Run from Xcode

1. Clone this repository on a Mac with full Xcode and open the checked-in [VoiceReaderApp.xcodeproj](VoiceReaderApp.xcodeproj/). Select the **VoiceReaderApp** scheme and an iOS 17.0 or newer destination. Xcode may need network access to resolve [ZIPFoundation](https://github.com/weichsel/ZIPFoundation) from the repo's [package resolution file](VoiceReaderApp.xcodeproj/project.xcworkspace/xcshareddata/swiftpm/Package.resolved).
2. Start in local mode. Import a small, non-sensitive document through Files, iCloud Drive or an app that offers to open the document in VoiceReader. To try a web article, paste a URL in the library's URL import dialog. The app must contact the website to fetch it.
3. Open the imported document and choose its speech language. In local mode, VoiceReader uses the system voice for that language. Try play, pause, the speed presets, and reopening at the saved position. A physical device with appropriate signing is needed to verify microphone access, background audio and lock-screen controls. Simulator or host tests do not replace these checks.

The checked-in project can be opened without [XcodeGen](https://github.com/yonaskolb/XcodeGen). Use XcodeGen 2.38.0 or later to regenerate it from [project.yml](project.yml) when changing project settings. The iOS targets use Swift 5 language mode. TestFlight, if used by a maintainer, is a separate signing, archive and App Store Connect workflow. This repository does not provide a public install link.

Text-based PDFs are supported, but there is no OCR for scanned pages. EPUB import follows the reading order and extracts text rather than preserving page layout. The HTML extractor is lightweight and is not a browser or a reliable importer for every site.

## Speech and data boundaries

- **On-device mode.** Reading a document already on the device can use iOS system voices without sending its text to a TTS provider. Website import and fetching an iCloud file are separate network operations. The library stores a local copy of imported content and saves the reading position.
- **Optional remote speech.** Settings starts with remote speech off. To use it, manually enable it for the current launch, apply a valid HTTPS endpoint and API key, and choose a remote voice profile. The endpoint is kept in memory for that session. The key is saved in the device-only Keychain, and **Delete saved API Key** removes the saved key. Old plaintext settings are removed at startup.
- **What leaves the device.** Remote synthesis sends the passage text, language, speed, optional provider voice ID, and bearer authorization to the configured endpoint. The app does not follow synthesis redirects. It can fall back to local speech when the synthesis request fails, but this does not undo a request already sent or guarantee uninterrupted playback.
- **Recording.** Microphone permission is requested only when recording. The app records a temporary sample locally and can reference it in a voice profile. It does not upload that recording or create a provider voice. The remote integration consumes an already configured voice.

The [remote audio contract](Docs/remote-clone-api-contract.md) describes the provider adapter. The [provider cost notes](Docs/provider-cost-notes.md) are an estimate, not current quotes or a guarantee of compatibility.

## Project map

| Entry | Purpose |
| --- | --- |
| [App entry](App/Sources/App/VoiceReaderApp.swift) and [Library](App/Sources/Features/Library/) | SwiftUI startup, incoming documents, Files and URL import |
| [Import](App/Sources/Services/Import/) and [parsers](App/Sources/Services/Parsing/) | Local copies, article text extraction and document formats |
| [Speech](App/Sources/Services/TTS/) and [playback](App/Sources/Services/Playback/) | Local and remote routing, audio lifecycle and system controls |
| [App tests](App/Tests/) and [project specification](project.yml) | iOS tests, targets and platform capabilities |
| [Security policy](SECURITY.md) | How to report a security issue |

## Offline checks

From the repository root on macOS, use Python 3 and a Swift toolchain that supports the harness's Swift tools version 5.10. The second check also requires XcodeGen.

```bash
bash scripts/test-core.sh
python3 scripts/test-project-config.py
```

The [core harness](scripts/test-core.sh) does not download packages. It covers reading progress, parsing and URL-import fixtures, EPUB reading order, speed presets, remote session and request fixtures, and mocked playback. It writes ignored test files and caches under `.omc/core-tests.nosync/`. The [project configuration check](scripts/test-project-config.py) checks the tracked project and regenerates temporary copies to verify microphone, background audio, document types and transport security. Neither command runs the iOS app, contacts a real provider, or tests actual PDF/ZIP-backed EPUB import, microphone recording, UI, and device audio.

## 中文

VoiceReaderApp 用 iOS 系统语音朗读 PDF、EPUB、Markdown、TXT 和从网页提取的文字。中文、美式英语、德语是朗读语言选项。应用默认本地朗读，不用账号，也不会向语音服务发送正文。导入网址或从 iCloud 下载文件另需网络。

- **运行**：用完整 Xcode 打开仓库自带的工程，选择 **VoiceReaderApp** scheme 和 iOS 17.0 或更新的运行目标。Swift Package 首次解析可能联网。只有调整项目设置时才需要用 XcodeGen 重新生成工程。
- **使用**：从「文件」或其他应用的「打开方式」选一份非敏感文档，或在书库粘贴网址。打开文档后选朗读语言，本地模式会使用对应的系统语音。再检查播放、语速和断点。扫描版 PDF 不做 OCR，EPUB 不保留复杂版式，网页不保证能提取。
- **远程朗读**：需在「设置 → 远程克隆」为本次启动手动启用并应用 HTTPS 端点和密钥，再在设置的声音档案中选择远程音色档案。密钥存本机钥匙串，可点「删除已保存的 API Key」移除。远端请求带上正文、语言、语速、可选音色 ID 和鉴权信息，不跟随重定向。请求失败可回退本地，不保证不中断。录音才请求麦克风权限，样本留在本机临时目录，应用不上传录音或生成远程音色。
- **验收**：上方两条命令验证离线逻辑和工程配置。真实音频、锁屏、录音、PDF/EPUB 导入与界面需另在适当的 iOS 设备上验证。仓库未提供公开安装链接。

## License and credits · 许可与致谢

Maintained by [Tony Sheng](https://github.com/shengdabai). Related projects include [QuickTranslate](https://github.com/shengdabai/QuickTranslate), [LinguaLens](https://github.com/shengdabai/LinguaLens) and [Chinese Learning App](https://github.com/shengdabai/chinese-learning-app). Released under the [MIT License](LICENSE).
