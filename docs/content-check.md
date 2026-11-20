# 内容检查的计划

检查范围包含 Markdown 和内嵌的 TeX。

## TeX

### TeX 方案计划

方案是 TypeScript + `remark-math` + `unified-latex`。

需要自己实现规则引擎，做到可以声明式地添加新规则，使用 TOML 作为配置文件。

### TeX 规则示例

- 把所有 `pmatrix` 改为 `bmatrix`
- 把表示集合的 `\{ ... \}` 改为 `\set{...}` 或 `\Set{...}`，并且集合里的 `|` 根据情况改为 `\mid` 或 `\vert`
- 把表示一次微分形式基的 `dx` / `dy` 等改为 `\mathrm{d}x` / `\mathrm{d}y`
- 把表示欧氏空间的 `R^n` 改为 `\mathbb{R}^n`
- `=` / `+` / `-` 等运算符前后留出空格

## Markdown

### Markdown 方案计划

方案是 TypeScript + `remark` + `unified`。

需要自己实现规则引擎，做到可以声明式地添加新规则，使用 TOML 作为配置文件。

### Markdown 规则示例

- 把所有代码块、表格、缩进外的连续空格改成单个空格
- 强调、加粗、代码块、链接、数学公式等内联 Markdown 语法前后增加一个空格
