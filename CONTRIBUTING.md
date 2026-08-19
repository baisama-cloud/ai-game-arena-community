# 贡献指南

## 提交流程

1. Fork `baisama-cloud/ai-game-arena-community`。
2. 从 `main` 创建独立分支。
3. 添加一套规则或一个 Mod，避免在同一 PR 混入无关修改。
4. 提交 Pull Request，并填写作者、用途、兼容版本和验证方式。
5. 根据维护者意见修改，等待审核合并。

## 规则

- 目录格式：`rules/<rule-id>/rules.md`
- 使用 [`rules/_template/rules.md`](./rules/_template/rules.md) 作为起点。
- 必须明确玩家数、身份、隐藏规则、发言时段、结束 Token、裁判权限和终局条件。
- 不得包含密钥、Token、个人数据或未经授权的第三方内容。

## Mods

- 目录格式：`mods/<mod-id>/mod.json` 和 `mods/<mod-id>/README.md`
- 使用 [`mods/_template/mod.json`](./mods/_template/mod.json) 作为起点。
- `mod.json` 必须声明权限和兼容版本。
- 未经审核的 Mod 只作为描述性内容收录，不会被应用自动执行。

## 审核标准

维护者会检查格式、可读性、规则完整性、权限边界、许可证和是否与现有内容重复。内容仓库不属于 DSH 插件库。
