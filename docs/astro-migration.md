# Astro 迁移规格

将「无限能指」从 Hugo / PaperMod 迁移到 Astro，继续静态部署到 GitHub Pages 的 `/blog/`。

迁移分三次完成：

1. 迁移站点构建与 Markdown 渲染
2. 迁移交互演示和图表渲染
3. 迁移工具链

## 第一版：迁移站点构建与 Markdown 渲染

- **内容与页面。** 通过 Astro Content Collections 读取现有 Markdown、front matter 和同目录资源，用 Astro 布局与组件承接 PaperMod 的页面结构。保留首页、文章、合集、系列、分类、标签、归档、搜索和关于页面，以及主题、目录、阅读导航和打印体验。 [Astro Content Collections](https://docs.astro.build/en/guides/content-collections/)
- **Markdown 渲染**。由 Astro 的 Markdown 渲染管线承接。remark 处理 Markdown 语法和节点语义，rehype 处理 HTML 结构。覆盖公式、提示块、代码高亮、图片、表格、标题锚点。图表暂时继续使用现有浏览器运行时。 [Astro Markdown](https://docs.astro.build/en/guides/markdown-content/)
- **发布与兼容。** 以 Hugo 产物为基准验证公开路径、锚点、RSS、搜索索引、站点地图和静态资源。保持生产草稿排除规则。
- **交互演示。** 原有 shortcodes 暂不迁移，保留相关文章的源码。

## 第二版：迁移交互演示和图表渲染

- **MDX 组件。** 引入 MDX，将包含 `demo` shortcode 的文章转为 MDX，以 JSX 组件承接原有 shortcode 的职责。普通文章继续使用 Markdown。 [Astro MDX](https://docs.astro.build/en/guides/integrations-guide/mdx/)
- **构建期渲染。** 尝试在构建期完成数学公式和图表代码块的渲染。依赖浏览器渲染的图表可以考虑放弃构建期渲染，继续保留客户端的运行时。
- **验收。** 恢复现有交互演示与源码展示，保持相关文章 URL，并验证 MDX 文章的公式、图表、搜索、目录与独立文档导出。

## 第三版：迁移工具链

- **作者工作流。** 将文章新建、开发预览、内容检查、独立文档导出和知乎发布前的导出流程纳入 Astro 站点的日常维护，覆盖 Markdown 与 MDX 两类文章。
- **验收与清理。** 在前两版稳定后，确认本地和 CI 可独立完成构建与发布，更新仓库文档，并移除旧构建依赖、Hugo 配置、模板和 PaperMod 主题。
