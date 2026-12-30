# 文档制图：选用与安装

## 先选用法

**有自己的输入，需要 AI 帮你制作、导出和检查图形，默认走本页的 Skill 路线。** 只想参考或改写现成流程，可直接取[流程图样](../diagrams/flowcharts/README.md)，不必安装 Skill；看 SVG 预览无需渲染环境，修改图源后重新生成则需要兼容工具。

Skill 与图样是同一任务的两种起步方式，不是两套都要安装的产品。图样只覆盖主流程、角色协作和状态异常，不能代替全部图型的制作能力；两者也不保证使用相同语法入口。

[Skill 入口](../skills/create-document-visuals/SKILL.md) · [更新与上游追踪](diagram-skill-updates.md)

## Skill 的制作路线

`create-document-visuals` v0.4.0 优先用标准 Mermaid 画普通流程和前后对比，渲染器版本为 0.4.0，固定使用 Mermaid 13.0.0。将对话里确认的代码块正文保存为一份 `.mmd`，从它导出 SVG 和 PNG。修改时只改这份源码。不同客户端的字体、主题和间距可能不同。

| 需求 | 使用路线 | 产物与边界 |
| --- | --- | --- |
| 步骤、判断、返回、前后对比 | `mermaid`，标准流程图 | `flowchart` 或 `graph`，支持条件、回路、分区及受限的 `classDef`、`class`。流程图 PNG 宽高各为 SVG 逻辑尺寸的两倍 |
| 已有 Mermaid-lite 图 | `inspect`、`diagram` | 保留原有轻量语法和布局，不接受标准配色指令 |
| 角色交接或复杂布局 | 显式 SVG，按模板改写 | SVG 唯一源，PNG 兼容；模板角色按事实增减 |
| 时序、状态、ER | `mermaid`，固定本地引擎 | 沿用各自语法，不套用流程图配色指令。所有图型禁用源配置、HTML、外链和点击 |
| 文字越框、节点相交与部分连线疑点 | `check-layout` | 可保存 JSON；部分覆盖保留 structural-only，仍需语义与实际容器目视 |

**先看这张图要区分什么。** 单色能说明就用单色。需要分色时按一个维度，通常突出两三组。前后对比以同一输入为准，标出旧问题和对应改进，未变步骤弱化。若颜色承载额外含义，列出实际用色的图例。黑白打印也应能读懂。直接试用[前后对比示例](../skills/create-document-visuals/references/flowchart-guide.md#前后对比示例)或[单色判断与返回](../skills/create-document-visuals/references/mermaid-standard.md#流程图语法与配色)。

## 现成图样与 Skill 的兼容边界

[现成图样](../diagrams/flowcharts/README.md)均使用标准语法。下表说明改写时需要核对的地方。

| 图样 | 当前怎样使用 |
| --- | --- |
| `main-flow.mmd` | 用 `mermaid` 导出。按节点功能区分起止、判断和操作。检查两个返回点，退回补充也是允许的流程分支。 |
| `role-collaboration.mmd` | 用 `mermaid` 可渲染分区。此例的自动布局会使复核后的两条线相交，优先参考配套 SVG。需要固定泳道时用[显式 SVG](../skills/create-document-visuals/references/svg-layout-guide.md)。 |
| `states-and-exceptions.mmd` | 图型对应标准 `mermaid` 路线，不能交给 `diagram`；仍须先准备依赖并检查实际导出，不据图型匹配宣称已运行通过。 |
| 已有 `.svg` 预览 | 可直接离线查看。主流程从同名源码生成，角色协作及状态图保留手工布局。 |

如需复用旧版轻量图，见[兼容样例](../skills/create-document-visuals/references/flowchart-guide.md#合成样例)。

## 取用与依赖

保留完整 `skills/create-document-visuals/` 目录，复制到宿主支持的 Skill 位置。已存在同名 Skill 时先保留原件，核对自己的适配再替换。也可先在隔离任务明确读取入口试用。目录包含原创 MIT 许可及固定第三方许可；本机压力/拒绝测试和私人运行记录不在发布包内。

本次在 Windows、Node 24 和本地 Chrome 环境验证。运行依赖为 `@viz-js/viz 3.25.0`、`sharp 0.35.5`、`playwright 1.62.1`、`marked 17.0.5`；这些包独立安装，不随本仓库捆绑。其他系统、浏览器和版本需要在当地验证。公开包保留固定 Mermaid 13.0.0 清单、MIT 许可和官方第三方声明，首次使用标准路线前按下方步骤从官方 npm 下载并核验 bundle；准备完成后渲染不通过 CDN 或在线绘图服务加载。

**从旧版升级时，请将新目录和旧目录分开。** 保留旧目录及其中的 `mermaid.min.js`，在新的完整 Skill 目录中执行下方准备步骤。安装器会拒绝覆盖不同版本的文件。不要把 12.2.0 的脚本和 13.0.0 的库混合使用。安装与导出需要目标目录支持同目录硬链接。

已有 Codex 捆绑运行时时，优先通过宿主的依赖定位能力取得 Node 和 node_modules；否则可在独立用户目录安装固定依赖。下面是由使用者执行的安装示例，安装阶段需要网络；渲染阶段保持本地。

~~~powershell
$runtimeDir = Join-Path $env:LOCALAPPDATA "document-visuals-runtime"
npm install --prefix $runtimeDir --no-audit --no-fund @viz-js/viz@3.25.0 sharp@0.35.5 playwright@1.62.1 marked@17.0.5
$env:CODEX_VIS_NODE_MODULES = Join-Path $runtimeDir "node_modules"
$skillDir = Join-Path $env:USERPROFILE ".codex\skills\create-document-visuals"
$renderer = Join-Path $skillDir "scripts\render_visuals.mjs"
node $renderer version
node (Join-Path $skillDir "scripts\install_mermaid_bundle.mjs") --download
~~~

下载脚本只取固定官方 npm 压缩包，核对 SHA512 后只提取唯一目标文件，再核对 bundle SHA256 和字节数。没有 npm 安装脚本、账号、上传或全局配置写入；已有相同 bundle 直接返回，已有不同文件拒绝覆盖。离线电脑可在允许联网的环境按同一固定清单准备，再通过当地获准方式放入 vendor 目录。

安装后可以先运行下面的状态图样例。确认输出的引擎版本是 `13.0.0`，并打开导出的 SVG 和 PNG 查看中文、分支和返回线。确认新版本可用后再切换使用目录。需要回退时，恢复完整旧目录及其匹配的依赖。

~~~powershell
$example = Join-Path $skillDir "evals\mermaid-fixtures\state.mmd"
$preview = Join-Path ([IO.Path]::GetTempPath()) ("document-visuals-" + [guid]::NewGuid())
New-Item -ItemType Directory -Path $preview | Out-Null
node $renderer mermaid $example (Join-Path $preview "state.svg") (Join-Path $preview "state.png")
~~~

需要既有本地 Chrome 或 Edge；找不到时用 `CODEX_VIS_BROWSER` 指定其 executable。该 Skill 不自动下载浏览器、不写全局 PATH、不接云账号。字体采用系统本地字体；中文显示需当地有可用的 CJK 字体。

## 调用与输出

先保存图源，按需运行下列命令。普通流程用第一条导出，第二条检查。最后两条仅供已有 Mermaid-lite 图使用。

~~~powershell
node $renderer mermaid ".\source\flow.mmd" ".\export\flow.svg" ".\export\flow.png"
node $renderer check-layout ".\export\flow.svg" --width 1000 --output ".\export\flow.qa.json"
node $renderer inspect ".\source\legacy.mmd"
node $renderer diagram ".\source\legacy.mmd" ".\export\legacy.svg" ".\export\legacy.png"
~~~

`mermaid` 拒绝覆盖已存在的目标；选择新目标后核验，再更新父文档引用。`--width` 是容器宽度上限，不强制放大小图；父文档 CSS 缩放时还要检查实际容器。几何命令退出码 0 为已覆盖几何通过、2 为需修正、3 为部分/不支持或待复核、1 为运行失败，不能统一把非零写成同一种结果。

重要图保留源引用、替代文本、图注与必要文字解释。需要 PDF 时才生成，不能用图片替代精确规则或验收条款。

## 已知限制与许可

合成试用曾出现“几何通过但返回线穿主链”，因此自动检查不替代业务语义、所有连线歧义或目视。分区自动布局仍可能穿标题；转显式 SVG 或拆图是可用的处理路径，不承诺自动修图。没有开放全部 Mermaid 图型、拖拽编辑器或第三方图片 API。

自建代码、指南、模板和合成样例按 [MIT](../skills/create-document-visuals/LICENSE) 提供。固定 Mermaid 的来源、版本、哈希见 [MANIFEST](../skills/create-document-visuals/assets/vendor/mermaid/MANIFEST.json)，[MIT 许可](../skills/create-document-visuals/assets/vendor/mermaid/LICENSE)和[官方第三方声明](../skills/create-document-visuals/assets/vendor/mermaid/THIRD_PARTY_NOTICES.txt)随包保留。DOMPurify 3.4.12 的 Apache-2.0 许可仅对应旧版 12.2.0。独立安装的 Node 包分别适用其上游许可。
