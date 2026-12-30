# 标准 Mermaid 的独立本地路线

普通流程优先用这条路线。Skill v0.4.0 使用本地固定的 Mermaid 13.0.0，只开放下列图型与受限语法。已有 Mermaid-lite 图按[兼容说明](flowchart-guide.md#兼容已有-mermaid-lite-图)处理。

| 图型 | 源首行 | 使用条件与最低语义 |
| --- | --- | --- |
| 流程图 | `flowchart TD` 或 `graph LR` 等 | 声明方向 TD、TB、BT、LR 或 RL。保留判断出口和回路。支持圆角、菱形、箭头条件、分区和下述节点配色 |
| 时序图 | `sequenceDiagram` | 关心参与方按时间交互；写清参与者、消息顺序、返回、条件与失败分支 |
| 状态机 | `stateDiagram-v2`（也识别 stateDiagram） | 关心对象生命周期；写清状态、触发事件、条件、起止及允许的返回 |
| 实体关系 | `erDiagram` | 关心对象关系；默认只列主要对象、用途和一对一/一对多/多对多等数量关系；修改、发布、停用或删除的影响以必要文字说明，详细字段设计仅用户明确要求时展开 |

图型以所问问题和维护者决定，不以图名或模板凑内容。不要把顺序交互、生命周期状态、数量关系互相近似替换。实际需求未明确的关系保留未知，不用示例补造。

## 流程图语法与配色

~~~mermaid
flowchart LR
    A("提交申请") --> B{"资料齐全吗？"}
    B -->|缺项，补齐后重提| A
    B -->|齐全| C("登记结果")
~~~

此例用形状和条件区分判断与步骤，不需为返回线新增异常色。需要突出差异时，见[前后对比示例](flowchart-guide.md#前后对比示例)。

- 一行一条 `classDef` 或 `class`。例如先写 `classDef step fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A`，再另起一行写 `class A,C step`。节点和类名用英文字母开头，后续用英文字母、数字、下划线或连字符。多个编号用半角逗号连接且不加空格，每个节点最多分配一个类。
- 配色只开放 `fill`、`stroke`、`color` 的六位十六进制色值及 `stroke-width` 的 `1px`、`1.5px` 或 `2px`。不要重复定义、使用未声明的类或用 `:::`、`style`、`linkStyle` 代替。无分色需要时省略样式。
- 在对话中给出 Mermaid 代码块。外部文件保存块内的同一份纯文本，去掉围栏，不复制网页样式。标签写短句，不嵌 HTML。若原稿有不支持的语法，先保留原件并说明限制，核对等价写法后再输出。

## 本地执行

公开安装包首次使用本路线前，显式运行 `node <Skill目录>/scripts/install_mermaid_bundle.mjs --download`。此准备步骤从固定官方 npm 来源取回并核验 bundle，需要联网；清单与完整许可已随包保留，之后渲染保持离线。依赖与准备见[安装说明](../../../docs/document-visuals.md)。

依赖为现有 Node、Playwright 与本地 Chrome/Edge，路径通过依赖定位能力取得。`CODEX_VIS_NODE_MODULES` 指向现有 node_modules，可选 `CODEX_VIS_BROWSER` 指向浏览器；不全局安装，不访问在线渲染服务。

~~~powershell
& $node $renderer mermaid "source\流程.mmd" "export\流程.svg" "export\流程.png"
& $node $renderer check-layout "export\流程.svg" --width 1000 --output "export\流程.qa.json"
& $node $renderer mermaid "source\申请交互.mmd" "export\申请交互.svg" "export\申请交互.png"
& $node $renderer check-layout "export\申请交互.svg" --width 1000 --output "export\申请交互.qa.json"
~~~

`mermaid` 独立于 `diagram` 和 `inspect`。同一份 `.mmd` 导出带原生文字的 SVG 和兼容 PNG。普通流程图的 PNG 宽高各为 SVG 逻辑尺寸的两倍，嵌入时按目标阅读宽度显示。路径必须相互独立，目标已存在时改用新目标，核验后再按父文档约定替换引用。语法或资源被拒绝时保留旧结果。

## 实际限制

- 适配器固定安全配置。仅流程图开放上面的节点配色。禁止源内 frontmatter、初始化配置、HTML、点击、回调、外部 URL、图标、图片和任意 CSS。
- 原生 SVG text 与本地字体，不用 foreignObject。库完整性按随包 SHA-256 检查；浏览器禁止外部请求。有网络尝试或输出为空则拒绝导出。
- 时序、状态与ER的几何结构不同于简单流程。检查器可能仅覆盖部分结构或返回 structural-only；必须目视实际图及最终容器，并核对语义/数量关系，不把零几何错误当完整通过。
- 源大小与导出尺寸有本地资源上限；复杂图应拆概览/局部。其他图型、源配置放开或更换版本属于后续有界验证，不自动同步上游到运行副本。

## 合成样例与来源

样例用于验证引擎，不是当前客户或公司规则：[时序](../evals/mermaid-fixtures/sequence.mmd)、[状态](../evals/mermaid-fixtures/state.mmd)、[实体关系](../evals/mermaid-fixtures/er.mmd)。先按实际需求改写语义，不复制示例角色或字段作为事实。

官方库与许可位于 [vendor目录](../assets/vendor/mermaid/)，依实际保留的 provenance/NOTICE 查看固定版本、完整性和第三方归属。共享保存/嵌入/清单与验收见 [共享工作流](workflow-reference.md)。
