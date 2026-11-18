# CW3 工程规则

- 汉化仅支持 Windows 与原生 macOS 的 Steam 2.12 / build 22453699（Unity 5.2.3f1）。本机路径用 `config.local.json`，原版、产物、备份、缓存、日志、凭据和存档不入仓。
- 译文真源是 `translations/zh-CN.json`。用 `tools/workflow.py check` 校验，按 [构建说明](docs/build.md) 生成 TSV、C# 映射和补丁。
- 替换限于显示边界。保留内部 ID、状态、回调、资源键、Unity 脚本索引、引用与未声明字段，并核验版本和哈希。
- 游戏退出后才能替换资源。安装或更新保留 `zh-CN.user.json`、字体配置、自定义字体、存档和备份。
- 按影响选择契约、运行时结构、实机画面和真实输入验证，报告实际证据。非显然的资源数值、布局和渲染调整需记录症状、机制、取值依据、验证范围及撤销条件，见 [已有记录](docs/layout-and-rendering.md)。
- 用 `tools/dev.py` 处理 [日常开发](docs/development.md)，中断可用 `status` / `resume`。观察失败时先核实候选状态。调试默认关闭，`tools/package_player.py` 的玩家包只含补丁所需文件。
- 对外文案参考 `../private/backend/.agents/skills/cw3-public-copy/SKILL.md`（有本地私有库时）。保留自写代码 MIT 与字体 OFL 1.1 的声明及许可，字体来源见 `fonts/provenance.json`，许可范围见 [NOTICE](NOTICE.md)。
