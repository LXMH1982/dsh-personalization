# Changelog

本项目的主要变更记录在此文件。版本号遵循语义化版本；每条版本号对应仓库里一个同名 tag 与 GitHub Release。

## 0.2.1 — 2026-12-01

对外发布整理，功能与 0.2.0 相同。

### Added

- 新增本文件 `CHANGELOG.md`，并加入 `files` 白名单，随 tgz 一起分发。
- README 新增「方式 C：直接用 Release 里的 tgz」和「升级到新版本」，不 clone 也能装。
- `package.json` 补 `author`、`bugs` 两个发布字段。

### Changed

- README 安装说明里的 tgz 文件名改为版本无关写法，不再写死 `0.2.0`。

## 0.2.0 — 2026-11-18

首个发布版本。

### Added

- 设置分区「个性化 / *Personalization*」：等宽字体编辑器（最小高度 320 px，可拖高）、字节预算 `当前字节 / 65536`、**保存** / **清空** 两个动作。
- 原子保存：先写临时文件再 rename，`$DSH_HOME` 不存在时自动创建。
- 清空即删除 `$DSH_HOME/AGENTS.md`，其它文件不动。
- Host 启动时以文件为准：文件内容与表单不一致时导入文件，手改内容不被旧值覆盖。
- `content` 为 volatile 字段，保存时原地更新运行中的插件，不重启。
- 中英双语词条（`locale/en.json`、`locale/zh.json`），插件卡片标题与描述随界面语言切换。
- 配置项 `file`：可改为维护任意绝对路径，留空表示 `$DSH_HOME/AGENTS.md`。

### Notes

- 仓库初始提交即 0.2.0，没有 0.1.x 的历史版本。
