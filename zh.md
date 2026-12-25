# 如何真正玩转 Antigravity（完整实战教程 · 中文图文版）

> 🌐 **语言切换**：[首页 README](./README.md) | **🇨🇳 中文版** | [🇺🇸 English](./en.md) | [🌐 中英对照](./bilingual.md)

> **原视频出处**：Machina（[`@EXM7777`](https://x.com/EXM7777)）· [X 原帖链接](https://x.com/exm7777/status/2135770336826146830) · 时长 16:32  
> **说明**：本文仅作原视频的中文翻译与画面截图整理，方便不方便看视频的读者阅读；内容版权归原作者所有。

---

## 01. 开篇与项目目标

**[00:00]** Google 最近势头很猛，接连更新了 Antigravity、Gemini 4 Neon、Nano Banana 3，还有自家的 decision model。但大多数人只是随便丢几个 quick prompts 浅尝辄止，转头又切回 Claude 或 ChatGPT 了。这么用，基本等于把这套技术栈 90% 的真正实力都白白浪费了。

![Antigravity 模型选择器：Gemini 4 Neon / Carbon / Hydrogen 与 Orchestrator](./images/01-hero-models.jpg)
*Antigravity 模型选择器：Gemini 4 Neon / Carbon / Hydrogen 与 Orchestrator*

**[00:19]** 因为只要把这些工具串起来用，你几乎什么都能做出来。想想看，你能同时调用代码模型、图像模型、视频模型，再加上整个 Google Suite——Google Maps、Google Docs，Google 全家桶随便用。

**[00:34]** 论全套工具链的接入能力，没有哪家 AI 实验室能打得过它。这期视频里，我们要搭一套吃透整个 Google Suite 的系统。我们即将打造的这个 agent，可以扫遍像纽约市这样的一整片区域，挑出最值得开发的餐厅、酒吧和酒店，搭起一套冷启动获客（cold outreach）系统。

**[00:52]** 我们会结合 Nano Banana、Veo 3.1 和 Gemini 4 Neon，为这些商家重构网站，配上高质量的图片和视频。我会把整套配置的每个环节都一步步拆给你看，同时分享 Google 内部工程师用 Gemini 开发时的同款打法。内容涵盖最佳的 model routing 技巧、怎么写你自己的 `AGENTS.md`、我做的 5 个 skills、decision model 怎么用，还有 `/swarm` 这类命令、Nano Banana 3 等等干货。

**[01:18]** 接下来要演示的所有内容，包括全部链接和 prompts，都已经整理在一份免费指南里，链接就在视频下方简介栏。所以大家放松看就行，该准备的我都替你们备齐了。如果觉得这期有帮助，欢迎订阅频道、点个赞，有任何问题直接甩在评论区。

**[01:33]** 每条评论我都会看，也都会回。

## 02. 为什么选 Antigravity 和 T3 Code（核心在于 Harness）

**[01:35]** 好了，正式开始。你首先可能会问：为什么非要在 Antigravity 里跑这套东西，而不是直接在浏览器打开 Gemini 网页版？原因其实就一个：harness。拿做饭打个比方，假设 Gemini 是你的主厨，在网页聊天框里用它，就像让这位大厨站在一间空屋子里，手里只有一台微波炉。

**[01:55]** 而在 Antigravity 里用它，就等于给这同一位大厨配了一整套专业餐厅后厨。它可以读你的文件夹、开浏览器、跑命令、自己检查成果、自己纠错——而底层用的其实是同一个模型。你可以选择直接下载 Google 官方的 Antigravity 应用。

**[02:13]** 但我个人非常讨厌那个客户端，设计太烂了，又笨重，响应也不灵敏。所以我强烈推荐另一种方式：安装 T3 Code。它是一个开源的 AI agent 交互界面，你可以把手头已有的任何 provider——比如 Claude、ChatGPT、Google——全接进去，像用 Claude Code 一样驱动你的 AI agents，只不过里面想切什么模型都行。

![T3 Code 官网：面向 AI coding agents 的开源控制平面](./images/02-t3-code-home.jpg)
*T3 Code 官网：面向 AI coding agents 的开源控制平面*

**[02:36]** 它还自带额外的编排（orchestration）能力，能连云端不同的机器，好东西不少。不过这部分值得单独出一期视频细聊，想看的话在评论区告诉我，我就安排。这里我建议你先点进设置里的 provider 页面，把你的 Antigravity 接进来。

![T3 Code 设置页：通过 Providers 接入 Codex、Claude 与 Antigravity](./images/03-t3-code-providers.jpg)
*T3 Code 设置页：通过 Providers 接入 Codex、Claude 与 Antigravity*

**[02:53]** 它底层走的是官方的 Antigravity `agy` CLI，所以完全没有违反 Google 服务条款的风险。一连上，Google 所有最新模型就都能直接用了。

## 03. 模型路由策略：Gemini 4 Neon、Carbon、Hydrogen 与 Orchestrator

**[03:05]** 大家看，这里有 Gemini 4 Neon、Carbon 和 Hydrogen。有个地方可能会让你犯迷糊：同一个模型有两个版本，一个是 Gemini 4 Neon，一个是 Orchestrator Neon。我来解释一下区别。基础版 Gemini 4 Neon 不管遇到什么任务，全程都直接拿 Gemini 4 Neon 来干。

![Gemini 4 系列与 Orchestrator 模型路由菜单及 Thinking Level 选项](./images/04-model-routing.jpg)
*Gemini 4 系列与 Orchestrator 模型路由菜单及 Thinking Level 选项*

**[03:22]** 它就是直接上手干活，可以拉起 sub-agents，甚至可以调用 Claude Code 或 Codex 这类其他 harnesses，仅此而已。而 Orchestrator 则是让 Neon 负责规划和做困难决策，然后把读文件、翻目录、做基础编辑这些小活交给 Hydrogen 去跑，帮你省点 usage 额度。

**[03:41]** 说到 usage，Gemini 的个人订阅方案有好几档。我建议先从 Google AI Pro 起步，因为 Gemini 4 Neon 非常省，不至于一个 prompt 就把额度吃光。但如果你想要解锁在我看来几乎等同于无限 usage 的 Gemini，直接上 AI Ultra 方案。

![Google AI 个人订阅方案对比（Google AI Pro vs AI Ultra）](./images/05-google-ai-plans.jpg)
*Google AI 个人订阅方案对比（Google AI Pro vs AI Ultra）*

**[04:01]** 我几乎从没把额度用满过，基本就等于无限量。另外，Google 最近也开放了更多 provider 接入他们的订阅，比如现在可以在 OpenCode 里用了。但具体算不算官方正式授权、限额和 usage 怎么算，目前还有点模糊。

**[04:17]** 所以我建议还是稳稳地在 T3 Code 里跑 Antigravity，这是目前最安全也最高效的用法。回到模型选择，我推荐用哪个？我自己主力一直钉在 Gemini 4 Neon 上，遇到特定任务再调 Claude Code。具体来说，做规划、头脑风暴、构思复杂方案时，把 Gemini 4 Neon 开到 High。

**[04:37]** 到了执行阶段——写代码、写文案或者干其他具体活儿——切到 Medium 就够了。99% 的工作它都能轻松拿下，信我准没错。不过放到以后，假设 Gemini 5 Neon 变贵很多，同时官方又把 Carbon 和 Hydrogen 加强了，

**[04:53]** 那时候用 Orchestrator 来更精细地管好你的 usage 上限，就会是个很不错的主意。

## 04. Antigravity 之外的任务委派（Decision 2、Claude Opus 5.5、Claude Fable 5.2）

**[04:58]** 有三类特定任务，我习惯委派到 Antigravity 之外来做。第一是调用 Gemini Decisions API，待会儿我会演示它是干嘛的、怎么跑。第二，我所有的设计活都交给 Claude Opus，它在 UI/UX 上的整体审美明显高出一截。

**[05:15]** 最后，我喜欢叫上 Claude Fable，它在大型方案里查漏补缺、挑刺找问题强得离谱。我用 Gemini 拟出来的方案给它过一遍，总能挖出优化空间。接下来我再分享几个实用技巧，

![Antigravity 之外的三类分工：Gemini Decision 2、Claude Opus 5.5 与 Claude Fable 5.2](./images/06-outside-antigravity.jpg)
*Antigravity 之外的三类分工：Gemini Decision 2、Claude Opus 5.5 与 Claude Fable 5.2*

## 05. AGENTS.md 与 5 个垂直 Skill

**[05:28]** 帮你把这个模型和整个 Antigravity 的潜力彻底榨干。我觉得大家用 AI agents 时最常踩的一个大坑，就是把 `AGENTS.md` 写得太长。如果你把所有 prompt 和指令全都一股脑塞进 `AGENTS.md` 这一个文件里，对 agent 的记忆和实际表现伤害很大。

**[05:48]** 这只会让它越变越笨，整体成本也更高。`AGENTS.md` 最好控制在最多 50 到 60 行以内。应该让代码本身来给模型提供上下文知识——只要你的代码结构清晰、文档到位，再配合我接下来要讲的 workflow，模型完全没理由在 context 上犯迷糊。

**[06:10]** `AGENTS.md` 里只放四样东西：目录结构在哪、代码怎么验证、哪个模型负责哪块活，以及绝对不能绕过的安全红线。至于所有具体执行细节，统统拆成专注单一职责的 skills，放进 `.agents/skills` 目录，只有 agent 需要干那项特定任务时才按需加载。

![精简版 AGENTS.md 搭配 5 个垂直 focused skills 总览](./images/07-five-skills.jpg)
*精简版 AGENTS.md 搭配 5 个垂直 focused skills 总览*

**[06:29]** 拿我们搭的这套完整系统来说——先挖掘 leads，再做分类筛选，接着生成图片和视频素材，然后搭网站，最后跑触达（outreach）序列——每个阶段对应一个 skill，一共 5 个 skills。第一个叫 Scout Venues，负责从 Google Maps 拉取商家信息，并实时体检他们的官网。

![第一个 skill：`scout-venues`（抓取纽约商家并实时体检官网）](./images/08-scout-venues.jpg)
*第一个 skill：`scout-venues`（抓取纽约商家并实时体检官网）*

**[06:48]** 第二个负责给所有 leads 打分并剔除不匹配的商家，这里就用到了 decision model。第三个负责生成各类媒体素材，也就是视频和图片。第四个用来重做网站设计。最后一个则沉淀了高转化的话术模板，不管是发邮件、Instagram 私信，还是其他任何触达渠道都能直接用。

**[07:09]** 而且每当我做大型项目——

## 06. Matt Pocock 与 Emil Kowalski 的 Skills

**[07:11]** 或者说其实不管做什么项目，我都会用 Matt Pocock 做的那个插件。这是一套经过实战验证的方法论，一上来先过一轮“灵魂拷问”（grilling session）：模型会不断追问你，搞清楚你到底想做什么、打算怎么做、你的愿景是什么。

![Matt Pocock 的开源仓库：Skills For Real Engineers](./images/09-matt-pocock-skills.jpg)
*Matt Pocock 的开源仓库：Skills For Real Engineers*

**[07:26]** 聊完之后，它会输出一份 spec 文档，再把文档拆成一个个 ticket，然后你就可以拉起 sub-agents 或者开其他会话去逐个执行、把这些 ticket 落地。这是我一直沿用的核心开发方法论，既高效又有条理，能实打实帮模型把活干完。

**[07:45]** 你只需要去 GitHub 复制安装命令，或者干脆把 GitHub 链接直接丢给你的 AI agent。接着跑一下它自带的初始化 skill，就能把项目里的整套环境配好。这样一来，Gemini 自己就知道项目走到哪一步该调哪个 skill。

**[08:03]** 另外我还会加上另一个 GitHub 仓库，叫 Skills for Designers and Engineers，是一位审美极高的作者做的。它能给项目再叠一层丝滑的动效，让整体 UI 质感拉满。

![Emil Kowalski 的开源仓库：Skills For Designers and Engineers](./images/10-emil-skills.jpg)
*Emil Kowalski 的开源仓库：Skills For Designers and Engineers*

## 07. 实战演示与第一层：Apify Maps MCP / Google Maps API

**[08:15]** 在正式动手搭第一层之前，先带大家看看这套系统实战跑起来什么样。每当我启动对目标区域的 leads 扫描，它会先通过 Apify MCP 找出区域内所有商家，然后逐个查看他们的官网。

![实战演示面板（Atlas）：纽约 3D 地图、8 个高潜商家、Nano Banana 3 棚拍图与官网体检](./images/11-atlas-3d-map.jpg)
*实战演示面板（Atlas）：纽约 3D 地图、8 个高潜商家、Nano Banana 3 棚拍图与官网体检*

**[08:32]** 它会补全网站可能缺失的关键组件，修好坏掉的页面，给菜单或官网生成配套图片，有需要的话还会定制视频。多亏了 decision model，加上 Google 图像和视频模型极快的生成速度，这一整套活转眼就全搞定了。

**[08:50]** 第一层按定时任务启动，比如每周一早上 8 点。到点就会触发潜在客户挖掘（lead discovery）阶段，这里我们用的是 Apify Maps MCP。你可以去 Apify 注册个账号，新号会送一些免费请求额度，用来试跑这套系统绰绰有余。

![Apify MCP Server 官网与一键配置入口](./images/12-apify-mcp.jpg)
*Apify MCP Server 官网与一键配置入口*

**[09:07]** 接着只要复制他们 MCP 的配置 prompt，直接丢给 Antigravity 就行。我们可以用它的 Google Maps 抓取器拿到商家名称、官网、邮箱和电话，快速攒出一份潜在客户名单。不过 Google 自己也推出了 Google Maps API。

**[09:24]** 里面有文本搜索、附近搜索、地理编码 API、Routes API、地址校验 API 和自动补全，还能直接拉取商家的实景照片。这套 API 非常完备，如果你能申请到权限，我也建议一并试试。

![Google Maps Platform 官方文档：Places API、Routes API 与 Place Photos](./images/13-google-maps-api.jpg)
*Google Maps Platform 官方文档：Places API、Routes API 与 Place Photos*

## 08. 官网实时体检：Ardia Browser CLI 对比 Firecrawl Local

**[09:37]** 拿到这些商家之后——比如这里我们抓到了 36 家店——下一步就是打开并抓取他们的线上官网，做一次现状体检。实现方式基本有两种，我觉得最省事的是直接走浏览器，大多数人平时用的都是 Google Chrome。

**[09:52]** 但我个人已经受够 Google Chrome 和 AI agents 配合时的各种别扭了。最近我发现了一款叫 Ardia 的浏览器——如果你用过 Dia 或 Arc，会发现它长得挺像它们，但它专门针对 AI agents 做了深度优化。

![Ardia 浏览器官网：Arc 侧边栏 + Dia 视觉 + 为 AI agent 深度优化](./images/14-ardia-browser.jpg)
*Ardia 浏览器官网：Arc 侧边栏 + Dia 视觉 + 为 AI agent 深度优化*

**[10:09]** 你看，它自带一个叫 `ardia browse` 的 CLI。拿它跟 Aside（另一款也很不错的 AI 浏览器）或 OpenCode Browse 对比，几乎每一项 benchmark 都是它赢：速度更快，CPU 占用比 Dia 低，cold launch（冷启动）也快得多。

![`ardia browse` CLI 对比 Aside / OpenCode Browse 及 Cold Launch 性能基准](./images/15-ardia-benchmarks.jpg)
*`ardia browse` CLI 对比 Aside / OpenCode Browse 及 Cold Launch 性能基准*

**[10:25]** 从各项指标看它都非常能打，圈里不少靠谱的大佬也在推荐。关键它还是免费的，不妨试试。我现在录这期视频用的就是它，确实顺手，实在没理由不试一下。

**[10:37]** 另一个选择是 Firecrawl。它最早是个付费云服务，不过他们也推出了 Firecrawl Local，不用走云端，直接在你本地机器上就能跑他们的技术。这就是第二种方案：检查网页、抓取里面的各种表单，真正钻到网站深层结构里去。

![Firecrawl / Firecrawl Local GitHub 仓库与能力列表](./images/16-firecrawl.jpg)
*Firecrawl / Firecrawl Local GitHub 仓库与能力列表*

**[10:57]** 有时候我更偏爱 Ardia，因为跑的过程中我可以自己随时切过去看标签页。比如想快速看一眼某个 workflow 跑得怎么样，可以直接实时盯着它操作；而且我正常用浏览器的时候，agent 也能在后台操控浏览器，完全不会在我眼前乱切标签页。

**[11:12]** 它就在另一个标签页里默默干活，全程不打扰我，体验非常舒服。想装 Firecrawl 的话，直接把 GitHub 链接发给 agent，让它帮你配好 Firecrawl Local 就行。至于 Ardia，你在系统辅助功能设置里打开权限，然后直接让 agent 调用 Ardia CLI 就搞定了。

**[11:31]** 基本就这么简单。如果你想以后默认一直用 Ardia，把它写进全局 `AGENTS.md` 里，Antigravity 和 Gemini 就会记住你的选择了。

## 09. 深度解析 Gemini Decision Model

**[11:42]** 接下来讲讲 Gemini Decision 1 到底是什么、具体能干嘛——我看到 X 和 Instagram 上好多人都在问，这东西在日常 workflow 里到底有什么用。这么说吧，像 Claude 或 ChatGPT 这种常规 AI 是生成文本的，拿来开发、写作、写代码都很强，但拿来筛选分类数据就又慢又贵。

**[12:05]** 而 decision model 几乎是零 output tokens——它不会写内容，只会针对你提的具体问题给出判断结果或打分。所以你可以把任何输入丢给它，比如网页、邮件或截图，问它一个“是/否”问题，或者让它打个 1 到 10 分。

**[12:21]** 绝大多数时候，不到一秒它就能返回结果。举个例子，看它现在正在干的活：我们把纽约市的一批商家喂给它，按不同维度去评估——比如菜单有没有过时、移动端网页丑不丑、是不是缺在线预订、配图是不是拉胯。

![Gemini Decision 模型打分面板：216 次判断、0 output tokens、平均耗时 619ms](./images/17-decision-model-panel.jpg)
*Gemini Decision 模型打分面板：216 次判断、0 output tokens、平均耗时 619ms*

**[12:40]** 不到一秒，它就把 220 条评判标准全过了一遍。这一步直接帮我在获客流程里砍掉 28 到 30 家不合适的商家，让 Gemini 4 Neon 这种昂贵模型把火力全部集中在真正值得做的优质客户上。我喜欢把它叫做 AI workflow 的氮气加速。

**[13:01]** 假设你手里有一张一万行的数据表，就算用速度极快的 flash 模型，想瞬间按多个维度分析完也会慢得离谱。但只要接上 decision model，就能以几乎为零的成本把整个流程大幅提速。

**[13:19]** 我不是说每个项目都得硬上这个模型，但只要你在处理海量数据，不妨直接问问 Gemini：引入 decision model 能不能给当前系统带来质的提升。

## 10. 用 /swarm 并行执行、Nano Banana 3 与跨模型协作

**[13:32]** 等我们筛出所有优质目标——也就是那些在触达、重构官网或菜单上最有潜力的餐厅——接下来就要祭出 Antigravity 里一个超酷的功能，叫 `/swarm`。它本质上是一个 skill，可以并行拉起多个彼此隔离的 workers。

![完整系统流程图：Decision-2 筛选后触发 `/swarm Hero Workers` 并行构建](./images/18-workflow-swarm.jpg)
*完整系统流程图：Decision-2 筛选后触发 `/swarm Hero Workers` 并行构建*

**[13:49]** 当然，这种能力在 Claude Code 和其他 harnesses 里早就有了，但 Google 终于也补上了，还是挺赞的。简单来说，它能按需拉起任意数量的 sub-agents，围绕同一个目标并行推进，把整体速度拉满。

**[14:05]** 而且当你的 workflow 已经打磨得很成熟、SOP 和参考范例都很扎实的时候，可以试着换用比 Gemini 4 Neon 更小的模型，整套流程会跑得快得多。下一步，我们要吃透 Google 生态的多模态优势：看过我上期视频的朋友都知道，Nano Banana 3 在理解画面场景、做轻度编辑和渲染超写实图片方面强得离谱。

**[14:31]** 接着，我们可以用 T3 Code 的任务委派或编排功能，让 Gemini 4 Neon 去驱动一个 Claude Code 会话，里面挂上 Opus 5.5（比如开 Medium 档位），再配上前面提到的那些 skills，真正动手把商家的网站重新设计并开发出来。

![通过 T3 Code delegation 调用 Claude Opus 5.5 重构定制官网与菜单](./images/19-t3-delegation-opus.jpg)
*通过 T3 Code delegation 调用 Claude Opus 5.5 重构定制官网与菜单*

**[14:47]** 不管你平时用哪款 harness，都尽量养成拉起其他 provider 会话来交叉协作的习惯。如果你主力用 Claude，就试试拉上 ChatGPT 同台竞技。这能明显抬高你最终产出的水准——虽说各家顶级模型的智商水平差不多，但它们的思考方式截然不同。

**[15:04]** 打个比方，明天你让 Gemini 4 Neon 去审视一个由 Muse 模型设计的代码库，它对这个项目该怎么搭建往往会有完全不同的视角。所以一定要习惯在同一个任务上让不同模型互相碰撞、对比。最后一步，

![跨模型协作审查示例：Muse 构建的代码由 Gemini 4 Neon 进行 review](./images/20-muse-vs-neon.jpg)
*跨模型协作审查示例：Muse 构建的代码由 Gemini 4 Neon 进行 review*

## 11. 冷启动触达与总结

**[15:21]** 我还给大家配了一个写高质量冷启动触达（cold outreach）话术的 skill，你可以拿去在各种平台上联系客户。把邮箱或者各路社交媒体接到 Antigravity 上非常简单。你直接通过邮件，把刚为那家餐厅做好的短视频发过去，看看对方什么反应。

**[15:41]** 如果你帮他们重构了官网，也可以一并发过去，真正搭起一套能在多渠道大规模触达的强力系统。对比一下原网站和我们重构完的新站，差距一目了然——既有质感在线的视频，又有高颜值的页面设计。

![重构前后对比：Nano Banana 3 棚拍图 + 新站效果 vs 原官网实时截图](./images/21-before-after.jpg)
*重构前后对比：Nano Banana 3 棚拍图 + 新站效果 vs 原官网实时截图*

**[15:54]** 总之，今天基本把用 Antigravity 干活的方方面面都聊透了——怎么结合 Nano Banana、Veo、Decision API，怎么切换不同模型、怎么跨 harness 协同调用。这已经是一套非常完整的配置，能带你走得很远。其实回头看，今天搭的还只是一个很基础的雏形。

**[16:11]** 但我主要是想演示给你看，怎么把这些 skills 和 Antigravity 自带的能力全都串起来用。而且今天讲的所有方法，你都可以直接套用到 Claude Code、Codex 或者你手头任何其他 harness 上。关于 Antigravity、Gemini 或任何 AI 相关的问题，都欢迎留在评论区。

**[16:26]** 每一条我都会回复。别忘了去简介栏领全套 skills 和 prompts，我们下期视频见！

---

> 🌐 **语言切换**：[首页 README](./README.md) | **🇨🇳 中文版** | [🇺🇸 English](./en.md) | [🌐 中英对照](./bilingual.md)
