# 来源与归属

`create-document-visuals` v0.3.2 的自建脚本、指南、模板和合成样例经权利人确认，按本库 MIT 许可提供。发布包适配通用安装路径和显式依赖准备，不包含内部项目、追踪状态或原文。

Mermaid 13.0.0 的[清单](skills/create-document-visuals/assets/vendor/mermaid/MANIFEST.json)、[MIT 许可](skills/create-document-visuals/assets/vendor/mermaid/LICENSE)和[官方第三方声明](skills/create-document-visuals/assets/vendor/mermaid/THIRD_PARTY_NOTICES.txt)随包保留。第三方声明列出 d3-sankey、d3-array、d3-shape、fmin 的 BSD-3-Clause 条款，d3-hierarchy、d3-format 的 ISC 条款，以及 venn.js、ZenUML Core 的 MIT 条款。旧版 12.2.0 使用的 DOMPurify 3.4.12 [Apache-2.0 许可](skills/create-document-visuals/assets/vendor/mermaid/notices/dompurify/LICENSE)仅作为历史记录保留。

使用者通过安装器从固定官方 npm 来源获取并校验 `mermaid.min.js`。本仓库不重分发该文件或 npm 压缩包。单独安装的 Graphviz/Viz、Sharp、Playwright、Marked 分别适用各自上游许可，不随本库捆绑。

本快照的 Skill、SOP 和说明为本集合的自有文本，按仓库 [MIT License](LICENSE) 提供。session-closeout、共用沉淀标准和会话交接 SOP 来自同一维护源的通用方法；公开快照没有包含私人任务回执、客户原文、账号或机器配置。

structured-analysis-discussion 吸收以下公开项目的方法概念，未复制或打包其代码，也不运行或安装这些框架：

| 概念来源 | 固定提交 | 吸收内容 |
| --- | --- | --- |
| [stanford-oval/storm](https://github.com/stanford-oval/storm) | `fb951af7744dab086e34962e9bc6fe878e145f83` | 多视角问题、证据整理、先结构后结论 |
| [stanfordnlp/dspy](https://github.com/stanfordnlp/dspy) | `4ed377ee9110e912d4f5e1be43b317b87455053c` | 固定任务和指标以比较候选方法 |
| [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) | `679e7ecb64a2e09042b009b549b81dc0d0b983bb` | 方法、模型、质量、耗时和成本的评估矩阵 |

固定提交沿用方法来源记录，本次整理没有更新上游版本。相关来源和维护边界也随单项 Skill 保存在其 [provenance-and-maintenance](skills/structured-analysis-discussion/references/provenance-and-maintenance.md) 中，便于单独采用。

新增 HTML 汇报模板、流程图与 SVG、文档转换包装器及发布准备工具为本集合独立原创的通用实现和合成示例。HTML 只采用阅读导航、长表、证据等高层需求，未复制公司内部模板的代码、图标或业务文本；图样不来自实际项目。

文档转换工具依赖单独安装的 [Microsoft MarkItDown 0.1.7](https://github.com/microsoft/markitdown/tree/v0.1.7)，其 [MIT 许可证](https://github.com/microsoft/markitdown/blob/v0.1.7/LICENSE) 由上游维护。此处仅分发自有包装器和依赖声明，不捆绑 MarkItDown 或其可选依赖；其他依赖的许可仍分别适用。

资产选择、需求到 Demo、网页研究回流三份 SOP，以及 PDF 按页读取包装器与合成样例生成脚本，均为本集合的原创通用说明或实现。没有直接再分发内部 SOP、真实 PDF、组织控制面或第三方 Skill。

PDF 工具的核心依赖 [pypdf 6.10.0](https://github.com/py-pdf/pypdf/tree/6.10.0) 采用 [BSD-3-Clause](https://github.com/py-pdf/pypdf/blob/6.10.0/LICENSE)；可选合成样例使用 [ReportLab 4.4.9](https://pypi.org/project/reportlab/4.4.9/)，沿上游 BSD 许可。两者均独立安装，不捆绑上游包、字体或素材。

Impeccable 的[安装与选用指南](docs/impeccable.md)为本集合的原创通用说明，按本库 MIT 许可提供。指南链接固定 pbakaus/impeccable 来源及其 Apache-2.0 许可、NOTICE中的 MIT 来源；本库不重分发其 Skill、引擎、插件或钩子，也不将上游内容改为 MIT。

## 旅行规划与路书交付（2026-11-11）

[旅行规划 SOP](sops/travel-planning.md)、travel-planning v0.1.0、离线数据检查器及合成示例为本集合独立编写，按 MIT 提供。只借鉴 Adaptive Travel Planner 的路线/行李/天气/疲劳联合判断，以及 Trip Planner Skill 的路线骨架和单一数据源概念；固定提交与边界见 [sources.md](skills/travel-planning/references/sources.md)。未复制或打包其 Skill 正文、实现、主题、图片或私人配置。参考上游未在本轮实际运行，不宣称兼容性或效果已验证。
