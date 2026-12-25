# Evren · Forward Deployed Engineer

I build industrial AI software with the people who use it. My work spans LLM applications, time-series forecasting and full-stack development.

I built a **web and desktop workspace for engineering teams**. Project files, conversations and long-running jobs share a history, so users can pick up where they left off, trace a result to its sources and compare revisions before approving a change.

### How I test these systems

- **Language models** — I check retrieval, routing and abstention separately. Comparing a base model and its adapters on the same cases makes it easier to tell what changed.
- **Forecasts** — I replay past decisions using only information available at the time, then compare errors across forecast horizons and operating conditions.
- **Software** — I test retries and dropped connections, check for duplicate work and verify that a previous version can be restored.

### Open work

[**SurgClip**](https://github.com/YueranCao2001/surgclip) · First author, CSCWD 2026 · [Paper](https://ieeexplore.ieee.org/document/11582803)  
How well can a lightweight CLIP adapter match surgical video frames to phase descriptions? I measured retrieval quality, storage and latency in separate experiments.

[**Learning Record**](https://github.com/YueranCao2001/learning-record) · [Experiments](https://github.com/YueranCao2001/learning-record/tree/main/practice)  
Notes and reproducible comparisons on fine-tuning, citation quality, structured extraction and inference under load.

<details>
<summary>中文简介</summary>

我做工业 AI 与全栈开发，工作从客户现场的需求讨论开始，一直延伸到系统联调和交付。

我搭建的大模型工作台同时支持浏览器与桌面端。工程人员可以沿用之前的会话和项目资料，跟踪后台任务，回查证据，对照不同版本的结果。

做时序预测与决策系统时，我会把数据还原到做出判断的那一刻，检查预测误差、约束条件和异常时的回退策略。我的公开研究聚焦视觉语言检索和模型压缩。

</details>

<sub>Python · TypeScript · SQL · PyTorch · React · Electron · FastAPI · Docker</sub>
