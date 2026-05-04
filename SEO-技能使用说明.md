# SEO 技能使用说明

本文档将介绍你目前已安装到 OpenCode 的两个 SEO 技能，以及它们的常见使用方式。

## 已安装技能

你目前已安装以下两个技能：

1. `seo-audit`
2. `seo-audit-full`

安装位置说明：

1. `C:\Users\Computer\.agents\skills\seo-audit`
2. `C:\Users\Computer\.agents\skills\seo-audit-full`

## 两个技能的区别

### 1. `seo-audit`

适用于快速、默认且轻量化的单页面 SEO 审计。

适用情境：

1. 想先快速排查某个页面的 SEO 基础问题
2. 主要想看标题、描述、H1、canonical、内链、字数等基础信息
3. 不需要过于深入的技术 SEO 分析

### 2. `seo-audit-full`

适用于更深入、更全面的 SEO 审计。

与基础版相比，它在基础检查的基础上增加了更多高级项目，例如：

1. 更全面的技术 SEO 视角
2. 社交标签核查，比如 `OG Tags`以及`Twitter Card`
3. 更全面的内容质量与页面质量深度分析

适用场景：

1. 你想进行一次全面的 SEO 体检
2. 你想了解更深入的技术问题
3. 如果你需要一份更全面的 HTML 审计报告

## 最常用的触发方式

安装完成后，一般只需在对话中输入自然语言即可直接触发。

### 基础审计

```text
audit this page: https://example.com
```

### 深度审计

```text
deep audit: https://example.com
```

## 推荐你直接复制使用的示例

### 示例 1：快速检查首页 SEO

```text
audit this page: https://你的网址.com
```

### 示例 2：深度检查某个落地页

```text
deep audit: https://你的网址.com/landing-page
```

### 示例 3：让审计重点关注某些项目

```text
audit this page: https://你的网址.com
重点看 title、meta description、H1、canonical、schema 和内链
```

### 示例 4：做更完整的技术 SEO 检查

```text
deep audit: https://你的网址.com
重点检查页面结构、社交标签、关键词覆盖和内容质量
```

## 审计后会输出什么

该技能会输出一份 HTML 报告，而不只是返回一段普通文本。

常见的输出路径格式如下：

### 基础版报告

```text
reports/<hostname>-audit.html
```

例如：

```text
reports/example-com-audit.html
```

### 深度版报告

```text
reports/<hostname>-full-audit.html
```

例如：

```text
reports/example-com-full-audit.html
```

如果是更复杂的页面路径，文件名里通常也会带上 slug。

## 基础版通常会检查什么

`seo-audit` 通常会覆盖这些方向：

1. `robots.txt`
2. `sitemap.xml`
3. 404 处理
4. URL 规范化
5. `hreflang`
6. `Title Tag`
7. `Meta Description`
8. `H1`
9. `Canonical`
10. 图片 `alt`
11. 字数统计
12. 关键词位置
13. 标题层级结构
14. 内部链接
15. `Schema (JSON-LD)`
16. `PageSpeed`

## 深度版通常会额外检查什么

`seo-audit-full` 除了基础版内容，通常还会补充：

1. `OG Tags`
2. `Twitter Card`
3. 更深入的内容质量判断
4. 更完整的页面质量分析

## 常见问法示例

你可以直接像下面这样对 OpenCode 说：

1. `audit this page: https://example.com`
2. `deep audit: https://example.com`
3. `帮我审计这个页面的 SEO：https://example.com`
4. `帮我做一个完整的技术 SEO 审计：https://example.com`
5. `检查这个页面的 title、描述、H1 和 schema：https://example.com`

## 使用建议

建议按下面顺序使用：

1. 先用 `seo-audit` 做一次快速检查
2. 看基础问题是否明显，比如标题、描述、H1、canonical
3. 如果页面很重要，再用 `seo-audit-full` 做完整审计

这样效率会更高。

## 依赖说明

这个技能的 Python 脚本依赖 `requests`。

如果后面运行技能时报缺少依赖，可以执行：

```bash
pip install requests
```

## 一个最简单的实际使用流程

### 第一步：快速跑基础审计

```text
audit this page: https://你的网址.com
```

### 第二步：查看生成的 HTML 报告

去项目中的 `reports` 目录里打开报告文件。

### 第三步：如果还想更深入

```text
deep audit: https://你的网址.com
```

## 总结

如果你只记住两句话，记这两句就够了：

### 基础版

```text
audit this page: https://example.com
```

### 深度版

```text
deep audit: https://example.com
```

如果以后你想，我也可以再帮你单独写一份：

1. 更短的极简版说明
2. 更适合小白看的中文教程版
3. 带截图步骤的使用手册版
