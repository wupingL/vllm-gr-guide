# 读懂 vLLM-GR

[项目总览](https://wupingl.github.io/vllm-gr-guide/) · [学习手册](https://wupingl.github.io/vllm-gr-guide/#1) · [知识地图](https://wupingl.github.io/vllm-gr-guide/#map) · [算法图解](https://wupingl.github.io/vllm-gr-guide/#flow/beam/1) · [代码地图](https://wupingl.github.io/vllm-gr-guide/#code/beam/2) · [交互实验室](https://wupingl.github.io/vllm-gr-guide/#lab)

第一次访问时，在首页点击「跟随请求」即可从用户历史出发，依次查看请求入口、引擎调度、模型前向、选束、缓存和结果交付。每一步都有对应的源码和课程链接。

这份中文学习手册通过 16 章图解和自测，沿一次 OneRec 推荐请求介绍 vLLM-GR 的框架、束搜索、缓存、设备执行与部署。实验使用教学数据，源码讲解以 [vLLM-GR 的 708a4f2 版本](https://github.com/vllm-project/vllm-gr/tree/708a4f26bbe5e8dba64f3655d656603bd99531ec) 为准。

## 跟进社区和选择贡献方向

- [模型进展](https://wupingl.github.io/vllm-gr-guide/#models) 按 [Qwen3.5](https://wupingl.github.io/vllm-gr-guide/#models/qwen35)、[OneTrans](https://wupingl.github.io/vllm-gr-guide/#models/onetrans)、[LLM-like](https://wupingl.github.io/vllm-gr-guide/#models/llm-like) 和 [HSTU](https://wupingl.github.io/vllm-gr-guide/#models/hstu) 跟踪关键议题、PR、目标分支和更新时间。LLM-like 是本站对语言模型式推荐相关工作的归类。点星标可加入[我的关注](https://wupingl.github.io/vllm-gr-guide/#models/following)，仅保存在本浏览器中。
- 模型页会从公开 API 核对自快照以来的变化。「最近更新」同时显示按标题关键词匹配的新线索。可以按更新时间排序或手动刷新。星标条目有变化时，在「我的关注」筛选「有更新」，读完可标为已读。合入专题分支、合入主线和正式发布分别核实。
- [项目路线图](https://wupingl.github.io/vllm-gr-guide/#roadmap) 按方向和接纳状态筛选[上游路线图 #578](https://github.com/vllm-project/vllm-gr/issues/578)。勾选表示提案获接纳。代码是否合入、功能在哪一版发布需要分别核实。
- [发布历程](https://wupingl.github.io/vllm-gr-guide/#timeline) 区分正式版、候选版和选取的主线变更。[社区动态](https://wupingl.github.io/vllm-gr-guide/#news) 列出近期提交、开放议题和 PR。
- [贡献指南](https://wupingl.github.io/vllm-gr-guide/#contribute) 可按设备和技术方向筛选任务。点「核对进展」查看对应议题和关联 PR 的状态，参与前请阅读原讨论和[上游贡献清单](https://github.com/vllm-project/vllm-gr/issues/1133)。

在线版进入总览或社区页面时会向 GitHub 公开 API 请求版本、路线图勾选状态和近期活动。同一页面会话内，自动请求间隔至少 15 分钟，也可手动刷新。贡献任务的进展按需查询，缓存 5 分钟。断网或 API 限流时，总览和社区列表会保留最近可用的数据及 UTC 时间。阶段解读、关键节点说明和贡献建议由人工整理，核对日期见页面。

## 从算法追到源码

可以从[动态束搜索的第二步](https://wupingl.github.io/vllm-gr-guide/#flow/beam/2)开始。打开「模块关系」，在图中进入 `select()`，再选「动手实验」。对比「双束」和「目录过滤」，观察累计分最高的候选为何发生变化。

另外三条路径分别讲解 [Trie 目录约束](https://wupingl.github.io/vllm-gr-guide/#flow/trie/1)、[KV 缓存与注意力](https://wupingl.github.io/vllm-gr-guide/#flow/kv/1)和[异步调度](https://wupingl.github.io/vllm-gr-guide/#flow/async/1)。

代码地图按 Archify 生成的静态分析结果整理，覆盖 `vllm_gr` 包内 274 个 Python 文件和 2,062 个函数或方法。模块导入与函数调用分开显示。部分动态分派、跨进程通信和底层算子需结合运行时记录核实。

## 更新网站

在浏览器中预览新版 `index.html`，确认章节、图解和实验显示正常后，将它提交到本仓库 `main` 分支的根目录。GitHub Pages 从该目录发布，保留 `.nojekyll`。在 [Actions](https://github.com/wupingL/vllm-gr-guide/actions) 中查看部署进度。
