# 规则库

每套游戏规则放在独立目录中，入口文件名为 `rules.md`。

推荐结构：

```text
rules/<rule-id>/rules.md
```

规则文件应包含机器可识别的 YAML Front Matter，并在正文中清楚区分公开规则、身份私密信息和裁判专用信息。

使用 [`_template/rules.md`](./_template/rules.md) 创建新规则。
