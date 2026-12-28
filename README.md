<a href="https://yuerancao2001.github.io/en/"><picture><source media="(max-width: 1023px) and (prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v10/compact/still.svg"><source media="(prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v10/still.svg"><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v10/compact/signature.svg"><img src="https://yuerancao2001.github.io/assets/profile-v10/signature.svg" alt="Evren Cao · Forward Deployed Engineer. An illustrative AI workspace compares aisle widths in a 3D workshop layout, forecasts eight readings and finds the lowest-cost plan within a risk limit."></picture></a>

**[Website ↗](https://yuerancao2001.github.io/en/)** · [Projects](https://yuerancao2001.github.io/en/#projects) · [Experience](https://yuerancao2001.github.io/en/#experience) · [Contact](https://yuerancao2001.github.io/en/#contact)

<p align="justify">I build <strong>industrial AI systems and engineering software</strong>, from engineering design tools to production monitoring and decision support. As a Forward Deployed Engineer, I work on site with engineers and operators to identify constraints, assess feasibility and define acceptance tests. I carry those decisions through system architecture, full-stack development, model evaluation, commissioning and handover.</p>

**Jincheng Technology** · Artificial Intelligence and Micro Structure Laboratory, Shanghai Jiao Tong University ·&nbsp;Minhang,&nbsp;Shanghai

### [Engineering design and LLM tool orchestration](https://yuerancao2001.github.io/en/#projects/workspace)

<p align="justify">The engineering workspace I built connects natural-language requests to specifications, calculations, 3D models and drawings. A change to one dimension can affect several parts. The model identifies dependencies and flags conflicting requirements for review. Once an engineer approves the constraints, solvers compute the new dimensions. The workspace then measures the exported geometry and checks it against the calculations and drawings. In a separate analytics prototype, the model calls read-only query tools and returns statistics that users can trace to the underlying records.</p>

<a href="https://yuerancao2001.github.io/en/#projects/generation/flow/3"><picture><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/design-review.svg"><img src="https://yuerancao2001.github.io/assets/profile-v4/design-review.svg" alt="Engineering tool calls and geometry verification. A 26 mm bore around a 24 mm shaft leaves 1 mm of radial clearance in this example."></picture></a>

<p align="justify"><strong>Long-running jobs survive a lost connection.</strong> The web and desktop clients can <a href="https://yuerancao2001.github.io/en/#projects/workspace/flow/3">resume progress updates</a> without resubmitting a job. The service <a href="https://yuerancao2001.github.io/en/#projects/workspace/flow/4">checks job ownership and the design revision</a> before accepting a result. A result from a previous revision cannot overwrite the current design.</p>

### [Time-series forecasting and constrained optimization](https://yuerancao2001.github.io/en/#projects/decisions)

<p align="justify">Quality forecasting, production monitoring and equipment scheduling all depend on what was known at the time of a decision. A sample collected at 09:00 and reported at 11:00 cannot inform a 10:00 forecast. I reconstruct the available inputs, hold out entire batches or consecutive time periods and compare errors by operating condition and <a href="https://yuerancao2001.github.io/en/#projects/forecast/flow/4">forecast horizon</a>. A late prediction can miss the window for intervention even when the predicted value is close.</p>

<a href="https://yuerancao2001.github.io/en/#projects/alignment/flow"><picture><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/forecast-cutoff.svg"><img src="https://yuerancao2001.github.io/assets/profile-v4/forecast-cutoff.svg" alt="At the 10:00 forecast cutoff, a result reported at 11:00 is unavailable even though the sample was collected at 09:00."></picture></a>

<p align="justify">In offline manufacturing studies, I combined predictive models with differential evolution to compare quality risk and adjustment cost. Simulating disturbances revealed which settings remained feasible as conditions changed. In water treatment and utility scheduling, I evaluated how equipment schedules and load allocation affected energy use, operating limits and the frequency of adjustments.</p>

<a href="https://yuerancao2001.github.io/en/#projects/decisions/flow/4"><picture><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/plan-choice.svg"><img src="https://yuerancao2001.github.io/assets/profile-v4/plan-choice.svg" alt="Illustrative optimization. At a risk limit of 55, the least-cost feasible plan changes from C to D under stress. With a limit of 25, only F is feasible."></picture></a>

### [Industrial software, integration and commissioning](https://yuerancao2001.github.io/en/#projects/integration)

<p align="justify">I develop control software and connect existing equipment to monitoring systems. To distinguish a communication delay from a slow physical response, I align application commands, controller acknowledgements and sensor readings on a common timeline. Replaying those events in a simulator helps isolate faults before on-site verification. Confirmed cases become regression tests.</p>

<a href="https://yuerancao2001.github.io/en/#projects/integration/flow/3"><picture><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/commissioning.svg"><img src="https://yuerancao2001.github.io/assets/profile-v4/commissioning.svg" alt="Illustrative commissioning trace. The application sends a command at 0 s and receives a reply at 1 s. The sensor records the first change at 4 s."></picture></a>

<p align="justify">The <a href="https://yuerancao2001.github.io/en/#projects/systems/flow/3">electronic batch record systems</a> I built preserve signed readings, corrections and review decisions across shifts. For <a href="https://yuerancao2001.github.io/en/#projects/deployment/flow/3">offline deployments</a>, I package the required dependencies, models and indexes, then run acceptance and recovery tests with the team responsible for maintenance.</p>

### [Document intelligence, LLM evaluation and inference](https://yuerancao2001.github.io/en/#projects/retrieval)

<p align="justify">Technical documents often split a requirement across a paragraph, a table and a footnote. I combine OCR, layout analysis and retrieval so engineers can trace an answer to the original page. In a separate synthetic study, I compared direct generation with a pipeline that selected evidence and used code to resolve document versions and verify citations. Both used the same model, questions and retrieved passages.</p>

<p align="justify">A model judge evaluated each answer for completeness and citation support without knowing which pipeline produced it. It accepted <strong>13 of 24 direct answers</strong> and <strong>24 of 24 evidence-first answers</strong>. This comparison covered 12 synthetic questions phrased two ways. It measured the two pipelines as a whole and did not include independent human review.</p>

<a href="https://yuerancao2001.github.io/en/#projects/retrieval/flow/4"><picture><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/evidence.svg"><img src="https://yuerancao2001.github.io/assets/profile-v4/evidence.svg" alt="In a synthetic retrieval test, a model judge accepted 13 of 24 direct answers and 24 of 24 evidence-first answers."></picture></a>

<p align="justify"><a href="https://github.com/YueranCao2001/learning-record/blob/main/practice/local-inference/stage-report.md">Local inference under burst traffic</a> · Two runs on the same machine each sent 80 requests at an average of 1.25 requests per second. Grouping requests into bursts of four every 3.2 seconds raised p90 queue time from <strong>7.24 ms</strong> with evenly spaced requests to <strong>1,482.70 ms</strong>.</p>

[Validated tool calls for data analysis](https://github.com/YueranCao2001/learning-record/blob/main/practice/industrial-data-analyst/README.md) · [Intent routing and out-of-scope requests](https://github.com/YueranCao2001/learning-record/blob/main/practice/intent-routing/model-card-rejection-v2.md) · [Retrieval and citation tests](https://github.com/YueranCao2001/learning-record/blob/main/practice/rag-baseline/closeout-20261222.md)

### [Technology stack](https://yuerancao2001.github.io/en/#skills)

**Models and inference** · PyTorch, Transformers, LoRA, OpenCLIP, ONNX Runtime  
**Data and optimization** · Python, SQL, NumPy, SciPy, scikit-learn, time-series modeling  
**Applications and 3D** · TypeScript, React, Electron, Three.js, WebGL, C++, [parametric modeling](https://yuerancao2001.github.io/en/#projects/assembly/flow) and [spatial review](https://yuerancao2001.github.io/en/#projects/graphics/flow)  
**Services and delivery** · FastAPI, PostgreSQL, SQLite, Redis, Docker, Linux, Playwright, [resumable transfers](https://yuerancao2001.github.io/en/#projects/transfer/flow) and [offline deployment](https://yuerancao2001.github.io/en/#projects/deployment/flow)

### Research publication

**[SurgClip](https://ieeexplore.ieee.org/document/11582803)** · First author, CSCWD 2026 · [Code](https://github.com/YueranCao2001/surgclip) · [Retrieval results](https://github.com/YueranCao2001/surgclip/blob/main/results/overall_accuracy_summary.csv)

<p align="justify">SurgClip ranks seven phase descriptions for each video frame. A lightweight adapter I trained for CLIP raised Top-1 accuracy from 17.77% to 51.55% <strong>(+33.78 percentage points)</strong> on the full Cholec80 index. This index includes training frames, so the result does not measure generalization to unseen surgeries.</p>

<a href="https://yuerancao2001.github.io/projects/surgclip/en/"><picture><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/phase-ranking.svg"><img src="https://yuerancao2001.github.io/assets/profile-v4/phase-ranking.svg" alt="Full Cholec80 index, including training frames. Top-1 rose from 17.77% to 51.55% and Top-5 from 83.96% to 96.18%."></picture></a>

<p align="justify"><a href="https://yuerancao2001.github.io/en/#projects/efficiency/flow/4">INT8 quantization</a> <a href="https://github.com/YueranCao2001/surgclip/blob/main/results/int8_benchmark_summary.json">reduced the adapter file size by <strong>74.7%</strong></a>. On the <a href="https://github.com/YueranCao2001/surgclip/blob/main/scripts/benchmark_int8_analysis.py#L144-L145">same CPU</a>, adapter latency rose from 0.0474 ms per call in FP32 to 0.1605 ms in INT8, a <strong>3.39× slowdown</strong>.</p>

[LinkedIn](https://www.linkedin.com/in/yueran-cao-50bb88328/) · [Hugging Face](https://huggingface.co/YueranCao2001) · [Kaggle](https://www.kaggle.com/yuerancao2001)
