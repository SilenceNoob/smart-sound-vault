# Smart Sound Vault

[English](README.md) · [简体中文](README.zh-CN.md)

Smart Sound Vault 是一款为独立游戏开发者和声音设计师打造的桌面音效库工具。记不清文件名？试着用 `boots crunching on gravel`（靴子踩过碎石的声音）这样的描述在自己的素材库里找音效。找到合适的声音后，可以直接试听、处理，再拖进 DAW。

[下载最新版本](https://github.com/SilenceNoob/smart-sound-vault/releases/latest) · [全部版本与更新日志](https://github.com/SilenceNoob/smart-sound-vault/releases)

这是 Smart Sound Vault 的公开发布仓库，用于提供应用下载、更新日志和应用内自动更新所需的安装包。目前不在此仓库公开应用源码。

## 主要功能

- **整理音效库** — 扫描现有文件夹并跟踪文件变化，用标签、批量打标签和收藏夹整理素材。
- **按关键词或声音描述查找** — 支持关键词和 `#标签` 筛选，也可以按声音描述做语义搜索，或将两种方式结合起来。还可以用库里已有的一段声音来找相似素材。
- **试听和处理** — 在波形上框选片段，查看频谱，试听淡入淡出、均衡（EQ）、增益和无缝循环的效果。
- **将处理结果带进工程** — 把选区或整段声音连同处理效果导出为 WAV，也可以直接拖进 DAW 或文件管理器。
- **按描述生成音效** — 可选接入 ElevenLabs，需要自行配置 API 密钥。

软件界面支持简体中文和英文。

## 下载与安装

打开版本发布页，在 **Assets** 下选择与你的平台对应的安装包。GitHub 自动生成的 **Source code** 压缩包只是发布仓库的快照，不包含应用程序或应用源码。

| 平台 | 安装包 | 首次安装 |
| --- | --- | --- |
| Windows（x64） | `smart-sound-vault-v*-x86_64-pc-windows-msvc.zip` | 将 ZIP 完整解压到一个文件夹，运行 `Install.cmd` 安装随包附带的 Visual C++ 运行库，再打开 `smart-sound-vault.exe`。 |
| macOS（Apple 芯片） | `smart-sound-vault-v*-arm64.dmg` | 打开 DMG，把 **Smart Sound Vault** 拖到**应用程序**文件夹。 |
| Linux（x86_64，部分版本提供） | `smart-sound-vault-v*-x86_64-unknown-linux-gnu.tar.gz` | 解压后运行 `./smart-sound-vault`。如需在应用菜单中添加启动入口，可运行 `./install.sh`。 |

不同版本提供的平台安装包可能不同。如果最新版没有对应的安装包，可以在[全部版本](https://github.com/SilenceNoob/smart-sound-vault/releases)中查找最近一次发布的可用版本。

## 快速上手

1. 通过 **库 → 设置库文件夹** 索引整个素材库，或通过 **文件 → 打开** 试听单个音频。
2. 不下载模型也可以使用**关键词**搜索。需要语义搜索时，在 **工具 → 资源管理器** 下载模型，等待应用为素材建立语义索引。模型下载完成后，推理在本机运行。
3. 语义搜索可以直接使用英文描述。想用中文等非英文描述时，在**设置**中配置 DeepSeek API 密钥来翻译查询。关键词搜索不需要密钥。

## 更新与回退

打开 **关于 → 检查更新**。如果你的平台有新版，软件会从 GitHub Releases 下载并安装，完成后点击**立即重启**生效。如果保留了上一版本的备份，可以在 **关于 → 还原上一版本** 中回退。

## 支持开发

Smart Sound Vault 可以免费下载和使用。如果它帮你省下了找音效的时间，欢迎通过 **关于 → 捐赠** 自愿支持后续开发。是否捐赠不影响使用。
<img width="898" height="598" alt="NewCover" src="https://github.com/user-attachments/assets/be160705-122a-4944-9fad-b444ab974778" />
<img width="416" height="584" alt="ScreenShot01" src="https://github.com/user-attachments/assets/9f6d4527-1dd6-4e0a-bf99-d5a1487e9d26" />
<img width="956" height="298" alt="ScreenShot02" src="https://github.com/user-attachments/assets/2ea12a9f-0bd9-46b9-bbc4-2e716626c58c" />
