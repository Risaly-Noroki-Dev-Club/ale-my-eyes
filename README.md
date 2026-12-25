# Ale, My Eyes!

Ale, My Eyes!（AME）是开源的非营利辅助软件，借助无障碍接口和人工智能，帮助视障与肢体障碍的人使用电脑。

本仓库是项目入口。

## 组件

### [桌面与 CLI](https://github.com/Risaly-Noroki-Dev-Club/AME-Desktop-NG)

使用 Python、C#、PowerShell、JS 和 CSS 构建的电脑端应用：语音、屏幕理解与已确认操作。工作区组件为 `ale-core`、`ale-gui`、`ale-cli` 和 `ale-modeld`。

请从该仓库的 README 开始。

### [Android 伴侣应用](https://github.com/Risaly-Noroki-Dev-Club/ale-my-eyes-mobile)

Android 应用，在手机上采集语音并通过局域网发送到电脑。模型推理不在手机上运行。工作区 crate 为 `ale-core` 和 `ale-gui`。

请从该仓库的 README 开始。架构与远程协议见其 `docs/` 目录。

### [无头服务器](https://github.com/Risaly-Noroki-Dev-Club/ale-server)

面向被操作电脑的服务：HTTP API、加密设备通道、屏幕捕获与受控自动化。运行于 Debian arm64，包括 Raspberry Pi。

请从该仓库的 README 开始。维护中的文档包括：

- [HTTP API](https://github.com/Risaly-Noroki-Dev-Club/ale-server/blob/master/docs/API.md)
- [部署](https://github.com/Risaly-Noroki-Dev-Club/ale-server/blob/master/docs/DEPLOY.md)
- [架构](https://github.com/Risaly-Noroki-Dev-Club/ale-server/blob/master/docs/ARCHITECTURE.md)

`master` 是 `ale-server` 的默认分支。

## 文档

[docs/README.md](docs/README.md) 列出了当前文档所在位置。本仓库中的其他页面是指向这些文档的指针。

## 贡献

请在负责该变更的组件仓库中提交 issue 和 pull request。对本入口点的变更——落地页以及 `docs/` 中的指针——应提交到这里。

## 许可证

MIT。参见 [LICENSE](LICENSE)。

---

# Ale, My Eyes!

Ale, My Eyes! (AME) is open-source nonprofit assistive software. It uses accessibility APIs and AI to help people with visual or physical disabilities use a computer.

This repository is the project entry point.

## Components

### [Desktop and CLI](https://github.com/Risaly-Noroki-Dev-Club/AME-Desktop-NG)

Application for the computer built with Python, C#, PowerShell, JS, and CSS: voice, screen understanding, and confirmed actions. Workspace components are `ale-core`, `ale-gui`, `ale-cli`, and `ale-modeld`.

Start from that repository's README.

### [Android companion](https://github.com/Risaly-Noroki-Dev-Club/ale-my-eyes-mobile)

Android app that collects voice on the phone and sends it to the computer over the local network. Model inference stays off the phone. Workspace crates are `ale-core` and `ale-gui`.

Start from that repository's README. Architecture and the remote protocol are in its `docs/` directory.

### [Headless server](https://github.com/Risaly-Noroki-Dev-Club/ale-server)

Service for the computer being used: an HTTP API, an encrypted device channel, screen capture, and guarded automation. It runs on Debian arm64, including Raspberry Pi.

Start from that repository's README. The maintained documents are:

- [HTTP API](https://github.com/Risaly-Noroki-Dev-Club/ale-server/blob/master/docs/API.md)
- [Deployment](https://github.com/Risaly-Noroki-Dev-Club/ale-server/blob/master/docs/DEPLOY.md)
- [Architecture](https://github.com/Risaly-Noroki-Dev-Club/ale-server/blob/master/docs/ARCHITECTURE.md)

`master` is the default branch of `ale-server`.

## Documentation

[docs/README.md](docs/README.md) lists where the current documents live. The other pages in this repository are pointers to those documents.

## Contributing

File issues and pull requests on the component repository that owns the change. Changes to this entry point — the landing page and the pointers in `docs/` — belong here.

## License

MIT. See [LICENSE](LICENSE).
