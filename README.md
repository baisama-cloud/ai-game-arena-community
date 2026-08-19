# AI Game Arena Community

AI Game Arena 的社区内容库，专门收录不同作者提交的规则 Markdown 和 Mods。

本仓库独立于 [AI Game Arena](https://github.com/baisama-cloud/ai-game-arena) 游戏源码仓库。它不是 DSH 插件库，也不会注册到 DSH 插件市场。

## 内容

- [`rules/`](./rules)：可供 AI Game Arena 使用的规则文件
- [`mods/`](./mods)：Mod 清单、说明和兼容性规范

## 如何贡献

任何人都可以 Fork 本仓库，在自己的分支添加规则或 Mod，然后提交 Pull Request：

1. Fork 本仓库。
2. 创建分支，例如 `add/your-rule-name` 或 `add/your-mod-name`。
3. 规则放入 `rules/<rule-id>/rules.md`。
4. Mod 放入 `mods/<mod-id>/`，至少包含 `mod.json` 和 `README.md`。
5. 不要提交 API 密钥、Token、个人信息或未经授权的内容。
6. 提交 Pull Request，说明内容、作者和测试方式。

维护者会检查格式、规则是否完整、权限声明是否明确，以及内容是否适合公开收录。

## 规则要求

规则应说明：

- 玩家数量与真人玩家限制
- 身份和身份分发方式
- 公开规则与隐藏规则
- 发言顺序和时间窗口
- 会话结束 Token
- 裁判权限和介入条件
- 胜利、失败与终局判定

## Mod 要求

当前 Mod 目录主要收录清单与行为规范。应用尚未执行仓库中的未知代码。每个 Mod 必须声明兼容版本和权限，不得读取或记录 API 密钥。

## 本地验证

规则 Markdown 可以人工检查；Mod 清单应符合 [`mods/mod.schema.json`](./mods/mod.schema.json)。

游戏项目本地构建：

```bash
npm install
npm run build
```

## 许可

除各内容目录另有声明外，本仓库的目录规范、模板和示例文档使用 MIT License。提交者需要确保自己拥有所提交内容的发布权限。
