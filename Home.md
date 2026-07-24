# Skills 分类清单

这份清单把你当前本地纳管的 skills 按用途重新整理，方便以后快速判断“这次任务该叫谁”。

**设计与前端**

`impeccable`：前端设计主 skill。用于新页面、新组件、界面重构、设计系统、交互设计和明确要求的视觉审计或润色。普通 CSS 小改动不会自动触发。

`canvas-design`：制作海报、封面、单页视觉稿等静态 PNG/PDF 视觉物料，不用于网页界面和 PPT。

`impeccable` 内部还包含 `adapt`、`animate`、`audit`、`clarify`、`critique`、`delight`、`distill`、`extract`、`harden`、`optimize`、`polish`、`typeset` 等命令。这些是内部设计流程，不是独立 skill。

**Office 与文档**

`docx`：读取、编辑、创建 Word 文档。Codex 中优先使用第一方文档插件，本地 skill 作为显式调用或后备方案。

`xlsx`：处理 Excel、CSV、TSV，包括清洗、分析、制表和转换。Codex 中优先使用第一方表格插件。

`pptx`：读取、编辑和创建可继续修改的 PowerPoint 文件。Codex 中优先使用第一方演示文稿插件。

`pdf`：处理 PDF 提取、OCR、合并、拆分、旋转、水印、表单和创建。Codex 中优先使用第一方 PDF 插件。

`officecli`：仅在明确要求 `officecli`、OpenXML 检查、XML 修改、schema 验证或跨 Office 格式的底层操作时使用，不处理普通 Office 任务。

`html-ppt`：制作浏览器运行的 HTML 演示文稿、在线幻灯片、小红书图文或多页 HTML 报告，不用于要求可编辑 `.pptx` 的任务。

**SEO 与网络**

`seo-audit`：默认 SEO 诊断 skill，用于排名、收录、抓取、页面 SEO 和技术 SEO 检查。

`schema`：专门处理 Schema.org、JSON-LD、结构化数据和富媒体搜索结果资格，不代替完整 SEO 审计。

`ai-seo`：处理 AI 搜索、AI Overviews、LLM 引用、AEO、GEO、LLMO，以及在 ChatGPT、Perplexity 等答案引擎中的可见性。

`web-access`：统一负责所有联网操作，包括搜索、网页抓取、动态页面、登录后操作和社交媒体内容读取。

**工程与质量**

`systematic-debugging`：仅用于根因不明、难以复现、反复修复失败、跨组件故障、生产事故或复杂构建失败。原因清楚的小 bug 直接最小修复。

`webapp-testing`：仅在明确要求浏览器测试、本地运行验证，或者交互行为无法通过代码确认时使用。文案、CSS 和小组件修改不会自动触发。

`mcp-builder`：用于设计和开发生产级 MCP Server，包括工具接口、外部服务连接和 MCP 工程规范。

`receiving-code-review`：收到代码审查意见后，先判断建议是否正确、是否适合当前代码，再实施修改，避免盲目接受 review。

**研究、写作与人格**

`hv-analysis`：使用横纵分析法研究产品、公司、人物、技术或概念，适合深度调研、竞品分析和 PDF 研究报告。

`khazix-writer`：按“数字生命卡兹克”风格撰写公众号长文、稿件、续写和扩写，不用于普通摘要或研究报告。

`luo-xiang-perspective`：从罗翔的法治、刑法、社会正义和人生哲学视角分析问题，不替代律师的个案法律意见。

`create-crush`：把聊天记录、照片和社交内容整理成人格化 AI Skill，生成 Relationship Memory 和 Persona。

**中文协作规范**

`chinese-code-review`：中文代码审查话术、问题分级和国内团队沟通规范。只有显式调用 `/chinese-code-review` 才触发。

`chinese-commit-conventions`：中文 Conventional Commits、commitlint、husky、commitizen 和 changelog 规范。只有显式调用时触发。

`chinese-documentation`：中文技术文档的中英文空格、标点、术语和链接排版规范。只有显式调用时触发。
