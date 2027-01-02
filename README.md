# 读懂 vLLM-GR

[项目总览](https://wupingl.github.io/vllm-gr-guide/) · [学习手册](https://wupingl.github.io/vllm-gr-guide/#1) · [知识地图](https://wupingl.github.io/vllm-gr-guide/#map) · [算法图解](https://wupingl.github.io/vllm-gr-guide/#flow/beam/1) · [全项目代码图谱](https://wupingl.github.io/vllm-gr-guide/graph.html) · [局部关系](https://wupingl.github.io/vllm-gr-guide/#graph) · [代码地图](https://wupingl.github.io/vllm-gr-guide/#code/beam/2) · [交互实验室](https://wupingl.github.io/vllm-gr-guide/#lab)

第一次访问时，在首页点击「跟随请求」即可从用户历史出发，依次查看请求入口、引擎调度、模型前向、选束、缓存和结果交付。每一步都有对应的源码和课程链接。

这份中文学习手册通过 16 章图解和自测，沿一次 OneRec 推荐请求介绍 vLLM-GR 的框架、束搜索、缓存、设备执行与部署。实验使用教学数据，源码讲解以 [vLLM-GR 的 708a4f2 版本](https://github.com/vllm-project/vllm-gr/tree/708a4f26bbe5e8dba64f3655d656603bd99531ec) 为准。

## 跟进社区和选择贡献方向

- [社区进展](https://wupingl.github.io/vllm-gr-guide/#progress) 根据上游路线图、贡献清单和主线变更整理研发专题。可以从[过滤已看物品](https://wupingl.github.io/vllm-gr-guide/#progress/exclude)、[候选打分](https://wupingl.github.io/vllm-gr-guide/#progress/ranking)或[用户历史复用](https://wupingl.github.io/vllm-gr-guide/#progress/cache)出发，了解原理、实现进度和下一步验证方法，也可按方向、模型、平台或编号查找。
- 专题划分与解读由本站整理。议题与 PR 的状态通过 GitHub 公开 API 核对，合入专题分支、合入主线和正式发布分别核实。点击星标加入[我的关注](https://wupingl.github.io/vllm-gr-guide/#progress/following)，筛选「有更新」并标为已读。关注记录仅保存在本浏览器。
- [项目路线图](https://wupingl.github.io/vllm-gr-guide/#roadmap) 按方向和接纳状态筛选[上游路线图 #578](https://github.com/vllm-project/vllm-gr/issues/578)。勾选表示提案获接纳。代码是否合入、功能在哪一版发布需要分别核实。
- [发布历程](https://wupingl.github.io/vllm-gr-guide/#timeline) 区分正式版、候选版和选取的主线变更。[社区动态](https://wupingl.github.io/vllm-gr-guide/#news) 列出近期提交、开放议题和 PR。
- [贡献指南](https://wupingl.github.io/vllm-gr-guide/#contribute) 可按设备和技术方向筛选任务。点「核对进展」查看对应议题和关联 PR 的状态，参与前请阅读原讨论和[上游贡献清单](https://github.com/vllm-project/vllm-gr/issues/1133)。

在线版进入总览或社区页面时会向 GitHub 公开 API 请求版本、路线图勾选状态和近期活动。同一页面会话内，自动请求间隔至少 15 分钟，也可手动刷新。贡献任务的进展按需查询，缓存 5 分钟。断网或 API 限流时，总览和社区列表会保留最近可用的数据及 UTC 时间。阶段解读、关键节点说明和贡献建议由人工整理，核对日期见页面。

## 用代码图谱寻找关联

[全项目总图](https://wupingl.github.io/vllm-gr-guide/graph.html) 展示教学版本中 788 个 Python 文件和 22 个 Shell 脚本的静态关系。覆盖核心包、测试、基准、示例和工具，共 9,369 个节点、33,221 处关联。颜色代表 Graphify 自动检测的 356 个分组，名称根据代表性代码整理。文档、配置、外部依赖和自环未计入。

滚轮或双指缩放，拖动画布平移。点击右侧组名聚焦，勾选框控制各组显隐。可切换到「仅核心包」，也可以从 [DynamicBeamState.select](https://wupingl.github.io/vllm-gr-guide/graph.html#f1434) 开始，查看相邻代码和测试。核心包节点可直接进入局部关系页。

[局部关系](https://wupingl.github.io/vllm-gr-guide/#graph) 使用 [Graphify](https://github.com/Graphify-Labs/graphify) 0.9.140 在教学版本 `708a4f2` 本地提取静态关系。直接搜索函数、类、文件或中文知识点，点击邻居继续追踪。点击连线上的关系名可打开对应源码行。

- [从选束到 KV 重排](https://wupingl.github.io/vllm-gr-guide/#graph/f1816/f1430) 追踪候选推进、父行选择和缓存继承。
- [从候选到目录行号](https://wupingl.github.io/vllm-gr-guide/#graph/f143/f225) 查看 CPU 后端如何找到合法候选。
- [从 CUDA 后端到约束 Top-K](https://wupingl.github.io/vllm-gr-guide/#graph/f159/f594) 核对调用点和设备实现。

「查找路径」可查两个节点的最短关联。选择「顺向调用」时只沿调用方向查找。实线表示静态提取，虚线表示推断，可关闭「含推断」。静态关联不能证明实际执行顺序。中文说明和课程关联由本站整理。

局部图谱包含 274 个文件、298 个类、2,056 个函数或方法、3 个类型别名和 8,616 处包内关系。省略了外部符号、没有包内源码锚点的关系以及自环，重复出现的调用按行保留。图谱数据内嵌于网页，可离线查询。原「代码地图」保留独立的 Archify 索引，二者对重载等同名定义的统计有所不同。

## 从算法追到源码

可以从[动态束搜索的第二步](https://wupingl.github.io/vllm-gr-guide/#flow/beam/2)开始。打开「模块关系」，在图中进入 `select()`，再选「动手实验」。对比「双束」和「目录过滤」，观察累计分最高的候选为何发生变化。

另外三条路径分别讲解 [Trie 目录约束](https://wupingl.github.io/vllm-gr-guide/#flow/trie/1)、[KV 缓存与注意力](https://wupingl.github.io/vllm-gr-guide/#flow/kv/1)和[异步调度](https://wupingl.github.io/vllm-gr-guide/#flow/async/1)。

代码地图按 Archify 生成的静态分析结果整理，覆盖 `vllm_gr` 包内 274 个 Python 文件和 2,062 个函数或方法。模块导入与函数调用分开显示。部分动态分派、跨进程通信和底层算子需结合运行时记录核实。

## 更新网站

在浏览器中预览 `index.html` 和 `graph.html`。确认章节、图解、实验与图谱双向跳转正常后，将更新的页面提交到本仓库 `main` 分支的根目录。GitHub Pages 从该目录发布，保留 `.nojekyll`。在 [Actions](https://github.com/wupingL/vllm-gr-guide/actions) 中查看部署进度。
