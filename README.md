# 众神派对 · 日常挂机

[![Release](https://img.shields.io/github/v/release/DADiDiDiDA/Xgame?label=release)](https://github.com/DADiDiDiDA/Xgame/releases/latest)
[![License](https://img.shields.io/github/license/DADiDiDiDA/Xgame?label=license)](LICENSE)
[![MaaFramework](https://img.shields.io/badge/framework-MaaFramework-blueviolet)](https://github.com/MaaXYZ/MaaFramework)
![Platform](https://img.shields.io/badge/platform-Android%20(ADB)-3ddc84)

> 个人自用存档：基于 [MaaFramework](https://github.com/MaaXYZ/MaaFramework) 把《众神派对》的日常任务自动化。
> 任务逻辑都写在 `assets/` 里，欢迎直接 copy 改造，无需询问，也无需另行告知。
> 仅在 MuMu 模拟器上测试过。

## 它能做什么

基于 `assets/interface.json` 共提供 **10 项任务**，**默认全部勾选**；在 MAA 启动器（MFAAvalonia）的任务列表中勾选 / 取消对应项，即可自定义要运行的任务。

| 任务 | 说明 | 默认勾选 | 相关选项 |
| --- | --- | --- | --- |
| **🎮 进入游戏** | 启动并进入游戏主界面，可在选项中跳过启动 | 是 | 是否需要启动游戏 |
| **🛒 购物中心日常领取** | 进入购物中心领取每日免费礼包 | 是 | — |
| **📮 友情点领取** | 进入好友界面领取友情点 | 是 | — |
| **🚀 区域派遣** | 进入区域探索进行派遣 | 是 | — |
| **🏛️ 联邦悬赏** | 进入联邦悬赏进行派遣 | 是 | — |
| **⚔️ 刷体力-声波裂隙** | 刷取声波裂隙副本 | 是 | 副本类型（固定） |
| **⚔️ 刷体力-声之神迹** | 刷取声之神迹副本 | 是 | 副本类型（固定） |
| **⚔️ 刷体力-祭祀神迹** | 刷取祭祀神迹副本，可在选项中选择具体关卡 | 是 | 副本类型（固定）、选择祭祀神迹关卡 |
| **📋 领取任务奖励** | 进入任务界面领取循环任务奖励 | 是 | — |
| **📮 领取邮箱** | 领取邮箱内的全部奖励 | 是 | — |

## 任务选项

| 适用任务 | 选项 | 可选值 | 默认 |
| --- | --- | --- | --- |
| 🎮 进入游戏 | 是否需要启动游戏 | 🚀 启动游戏 / ⏭️ 跳过启动 | 🚀 启动游戏 |
| ⚔️ 刷体力-声波裂隙 | 副本类型（固定） | 🌊 声波裂隙 | 🌊 声波裂隙 |
| ⚔️ 刷体力-声之神迹 | 副本类型（固定） | 🔊 声之神迹 | 🔊 声之神迹 |
| ⚔️ 刷体力-祭祀神迹 | 副本类型（固定） | 🕯️ 祭祀神迹 | 🕯️ 祭祀神迹 |
| ⚔️ 刷体力-祭祀神迹 | └ 选择祭祀神迹关卡 | ⏳ 克洛诺斯 / 🐍 阿佩普 / 🐉 法芙娜 / 🐲 应龙 | ⏳ 克洛诺斯 |

- **是否需要启动游戏**：选择「进入游戏」任务是否由脚本启动游戏，默认启动游戏。
- **副本类型**：声波裂隙副本固定为唯一选项，无需调整。
- **副本类型**：声之神迹副本固定为唯一选项，无需调整。
- **副本类型**：祭祀神迹副本固定为唯一选项，选择后继续选择具体关卡。
- **选择祭祀神迹关卡**：选择「祭祀神迹」要刷取的首领关卡，默认克洛诺斯。

> 「刷体力-声波裂隙」「刷体力-声之神迹」的副本类型固定为同名副本，无需额外选择。

## 使用前准备

- **控制器**：安卓端（ADB），`display_short_side: 720`
- **模拟器**：MuMu 模拟器，分辨率建议 **1080 × 1920**
- 确保关卡扫荡可以正常执行，否则会卡住
- 建议单开一个竖屏模拟器：模拟器横竖屏切换会导致多种截图方式失败

## 安装与运行

### 下载发布包（推荐）

1. 前往 [Releases](https://github.com/DADiDiDiDA/Xgame/releases/latest)，按操作系统与架构下载对应压缩包：
    - Windows 通常选择 `xgame-win-x86_64-v*.zip`（ARM 设备选 `aarch64`）
    - macOS / Linux / Android 同理，按 `<os>-<arch>` 选择
2. 解压后运行目录中的 MFAAvalonia 启动器（Windows 为 `MFAAvalonia.exe`）。
    - 启动器为非自包含发布，若提示缺少运行时，请先安装 [.NET 10 Runtime](https://dotnet.microsoft.com/download/dotnet/10.0)
    - Android 平台压缩包不含桌面启动器，仅包含 MaaFramework 资源文件
3. 按「使用前准备」完成模拟器与游戏设置，在启动器中勾选任务后开始运行

### 从源码运行与打包

本仓库基于 [MaaPracticeBoilerplate](https://github.com/MaaXYZ/MaaPracticeBoilerplate) 模板：本地调试与构建流程见 [开发文档](docs/zh_cn/develop/how_to_develop.md)；推送 `v*` 标签后由 [install 工作流](.github/workflows/install.yml) 自动打包并发布 Release。

## 项目结构

```text
assets/
├── interface.json      # 任务、选项与控制器定义（Project Interface V2）
└── resource/
    ├── pipeline/       # 任务流水线
    ├── image/          # 图像模板
    └── model/          # OCR 等模型
agent/                  # Python 自定义动作 / 识别器
docs/zh_cn/develop/     # 开发与打包说明
```

## 说明

- 自用稳定，日常够用；遇到问题会更新修复。
- 长期不更新，即视为弃坑。
- 本项目以 [MIT License](LICENSE) 开源，仅供学习与个人使用；请遵守游戏用户协议，使用脚本产生的账号风险由使用者自行承担。
