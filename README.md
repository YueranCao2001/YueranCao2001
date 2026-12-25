![Evren · Forward Deployed Engineer · Industrial AI, software and process control](https://raw.githubusercontent.com/YueranCao2001/YueranCao2001/0c6229c9fdc435a614b13fe97fe188ff4024bf90/engineering.svg)

I work across machine learning, full-stack software and interactive graphics. Here are two questions behind my public projects.

### Can a model read a chart correctly and still get the answer wrong?

In [one of six independent LLM studies](https://github.com/YueranCao2001/learning-record/blob/main/practice/chart-vlm/overview.md), I tested a vision-language model on 48 chart questions. With a common answer format, LoRA tuning raised the score from **35 to 44 correct**. Asking for each value separately exposed a remaining failure mode. The model could read both numbers correctly and still calculate the wrong difference.

[Explore all six studies](https://github.com/YueranCao2001/learning-record/tree/main/practice) · [Learning notes](https://github.com/YueranCao2001/learning-record)

### How much can we compress a vision-language model?

[**SurgClip**](https://github.com/YueranCao2001/surgclip) · First author, CSCWD 2026 · [Paper](https://ieeexplore.ieee.org/document/11582803)  
I adapted CLIP to match surgical video frames to text descriptions, then tested how quantization and vector compression affected retrieval accuracy, storage and inference time.

At Georgetown, I taught parts of the NLP and LLM courses and received **two Outstanding Teaching Assistant Awards**. My earlier research covered surgical video analysis and financial NLP.

<details>
<summary>中文简介与公开研究</summary>

我从事机器学习、全栈开发和交互式图形相关工作。公开作品主要围绕视觉语言模型、模型压缩和大模型评测。

- **六组大模型实验**　覆盖图表问答、意图路由、结构化抽取、领域适配、引用核验与推理压测。在 48 道独立图表题上，统一答案格式后，LoRA 微调让答对的题目从 35 道增加到 44 道。逐项追问后发现，模型可能读对两个数，却算错差值。
- **SurgClip**　作为第一作者在 CSCWD 2026 发表研究，探索如何让手术视频关键帧与文字描述准确匹配，分别评估量化和向量压缩对检索质量、存储和推理耗时的影响。
- **研究与教学**　曾参与手术视频分析和金融自然语言处理研究。在乔治城大学承担自然语言处理和大语言模型课程的部分授课工作，两次获得优秀助教奖。

</details>

<details>
<summary>Technical interests · 技术方向</summary>

- Language models, retrieval, multimodal learning and evaluation
- Time-series modeling, simulation and optimization
- Full-stack software, computer graphics and spatial interaction

</details>
