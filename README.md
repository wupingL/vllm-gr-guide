# 读懂 vLLM-GR

[在线阅读学习手册](https://wupingl.github.io/vllm-gr-guide/) · [知识地图](https://wupingl.github.io/vllm-gr-guide/#map) · [算法图解](https://wupingl.github.io/vllm-gr-guide/#flow/beam/1) · [代码地图](https://wupingl.github.io/vllm-gr-guide/#code/beam/2) · [交互实验室](https://wupingl.github.io/vllm-gr-guide/#lab)

这份中文学习手册通过 16 章图解和自测，沿一次 OneRec 推荐请求介绍 vLLM-GR 的框架、束搜索、缓存、设备执行与部署。实验使用教学数据，源码讲解以 [vLLM-GR 的 708a4f2 版本](https://github.com/vllm-project/vllm-gr/tree/708a4f26bbe5e8dba64f3655d656603bd99531ec) 为准。

## 从算法追到源码

可以从[动态束搜索的第二步](https://wupingl.github.io/vllm-gr-guide/#flow/beam/2)开始。打开「模块关系」，在图中进入 `select()`，再选「动手实验」。对比「双束」和「目录过滤」，观察累计分最高的候选为何发生变化。

另外三条路径分别讲解 [Trie 目录约束](https://wupingl.github.io/vllm-gr-guide/#flow/trie/1)、[KV 缓存与注意力](https://wupingl.github.io/vllm-gr-guide/#flow/kv/1)和[异步调度](https://wupingl.github.io/vllm-gr-guide/#flow/async/1)。

代码地图按 Archify 生成的静态分析结果整理，覆盖 `vllm_gr` 包内 274 个 Python 文件和 2,062 个函数或方法。模块导入与函数调用分开显示。部分动态分派、跨进程通信和底层算子需结合运行时记录核实。

## 更新网站

在浏览器中预览新版 `index.html`，确认章节、图解和实验显示正常后，将它提交到本仓库 `main` 分支的根目录。GitHub Pages 从该目录发布，保留 `.nojekyll`。在 [Actions](https://github.com/wupingL/vllm-gr-guide/actions) 中查看部署进度。
