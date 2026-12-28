<a href="https://yuerancao2001.github.io/en/"><picture><source media="(max-width: 1023px) and (prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v10/compact/still.svg"><source media="(prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v10/still.svg"><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v10/compact/signature.svg"><img src="https://yuerancao2001.github.io/assets/profile-v10/signature.svg" alt="Evren Cao · Forward Deployed Engineer. An illustrative AI workspace compares aisle widths in a 3D workshop layout, forecasts eight readings and finds the lowest-cost plan within a risk limit."></picture></a>

**[Website ↗](https://yuerancao2001.github.io/en/)** · [Projects](https://yuerancao2001.github.io/en/#projects) · [Experience](https://yuerancao2001.github.io/en/#experience) · [Contact](https://yuerancao2001.github.io/en/#contact)

<p align="justify">I build <strong>industrial AI systems and engineering software</strong> for design, production monitoring and decision support. As a Forward Deployed Engineer, I work on site with engineers and operators to test feasibility, identify risks and agree on what the software can do automatically and when a person needs to decide. That work shapes the architecture, the full-stack implementation and the acceptance tests we run during commissioning.</p>

**Jincheng Technology** · Artificial Intelligence and Micro Structure Laboratory, Shanghai Jiao Tong University ·&nbsp;Minhang,&nbsp;Shanghai

### [LLM orchestration for engineering design](https://yuerancao2001.github.io/en/#projects/workspace)

<p align="justify">I built an engineering workspace that translates natural-language requests into coordinated changes to 3D models and drawings. For example, an engineer can change the clearance around a shaft while keeping its diameter fixed. The language model identifies dependencies and flags conflicting specifications. Once the engineer confirms the constraints, a solver calculates the bore diameter. The workspace then measures the exported geometry and checks it against the calculation and drawing.</p>

<a href="https://yuerancao2001.github.io/en/#projects/generation/flow/3"><picture><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/design-review.svg"><img src="https://yuerancao2001.github.io/assets/profile-v4/design-review.svg" alt="A 24 mm shaft slides through a 26 mm bore with 1 mm of radial clearance."></picture></a>

<p align="justify"><strong>A long calculation can outlast the session that started it.</strong> After a disconnect, web and desktop clients <a href="https://yuerancao2001.github.io/en/#projects/workspace/flow/3">resume progress updates</a> without resubmitting the job. Before saving a result, the service <a href="https://yuerancao2001.github.io/en/#projects/workspace/flow/4">checks job ownership and the design revision</a> so an older calculation cannot overwrite a newer design.</p>

### [Time-series forecasting and constrained optimization](https://yuerancao2001.github.io/en/#projects/decisions)

<p align="justify">A sample collected at 09:00 and reported at 11:00 cannot inform a 10:00 forecast. For quality forecasting and equipment scheduling, my backtests reconstruct the inputs available at each decision point and hold out entire batches or consecutive time periods. I measure errors by operating condition and <a href="https://yuerancao2001.github.io/en/#projects/forecast/flow/4">forecast horizon</a>. A forecast can get the peak value right and still miss the window for intervention.</p>

<a href="https://yuerancao2001.github.io/en/#projects/alignment/flow"><picture><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/forecast-cutoff.svg"><img src="https://yuerancao2001.github.io/assets/profile-v4/forecast-cutoff.svg" alt="At the 10:00 forecast cutoff, a result reported at 11:00 is unavailable even though the sample was collected at 09:00."></picture></a>

<p align="justify">In offline manufacturing studies, I combined predictive models with differential evolution to weigh quality risk against adjustment cost. Simulating disturbances showed when the least expensive feasible plan would cross the risk limit. In water treatment and utility scheduling, I evaluated equipment schedules and load allocations by energy use, adherence to operating limits and the frequency of adjustments.</p>

<a href="https://yuerancao2001.github.io/en/#projects/decisions/flow/4"><picture><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/plan-choice.svg"><img src="https://yuerancao2001.github.io/assets/profile-v4/plan-choice.svg" alt="Illustrative optimization. At a risk limit of 55, the least-cost feasible plan changes from C to D under stress. With a limit of 25, only F is feasible."></picture></a>

### [Industrial software, integration and commissioning](https://yuerancao2001.github.io/en/#projects/integration)

<p align="justify">I develop control software and integrate existing equipment with production monitoring systems. During commissioning, I align application commands, controller acknowledgments and sensor readings on one timeline. In the example below, the application receives a reply after one second. The first sensor change appears three seconds later. Replaying the sequence in a simulator helps distinguish communication delays from physical response and sampling delays. Cases verified on site become regression tests.</p>

<a href="https://yuerancao2001.github.io/en/#projects/integration/flow/3"><picture><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/commissioning.svg"><img src="https://yuerancao2001.github.io/assets/profile-v4/commissioning.svg" alt="Illustrative commissioning trace. The application sends a command at 0 s and receives a reply at 1 s. The sensor records the first change at 4 s."></picture></a>

<p align="justify">In the <a href="https://yuerancao2001.github.io/en/#projects/systems/flow/3">electronic batch record systems</a> I built, each shift can trace a correction to the signed reading, the reason for the change and the review decision. In the linked example, a retry after a lost acknowledgment leaves just one request awaiting review. For <a href="https://yuerancao2001.github.io/en/#projects/deployment/flow/3">offline deployments</a>, I package dependencies, models and indexes, then run acceptance and recovery tests with the maintenance team.</p>

### [Document retrieval, LLM evaluation and inference](https://yuerancao2001.github.io/en/#projects/retrieval)

<p align="justify">Technical requirements can span text, tables and footnotes. I combine OCR, layout analysis and retrieval so engineers can trace each answer to its source page. An analytics prototype uses read-only query tools to trace reported figures to the underlying records.</p>

<p align="justify">In a separate test, two pipelines used the same model and retrieved passages to answer 12 synthetic questions phrased two ways. One generated answers directly. The other extracted evidence and used code to check which terms applied and verify citations. A model judge scored completeness and citation support without knowing which pipeline produced each answer. It accepted <strong>13 of 24 direct answers</strong> and <strong>24 of 24 evidence-first answers</strong>. The comparison covered each pipeline as a whole and did not include independent human review.</p>

<a href="https://yuerancao2001.github.io/en/#projects/retrieval/flow/4"><picture><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/evidence.svg"><img src="https://yuerancao2001.github.io/assets/profile-v4/evidence.svg" alt="In a synthetic retrieval test, a model judge accepted 13 of 24 direct answers and 24 of 24 evidence-first answers."></picture></a>

<p align="justify"><a href="https://github.com/YueranCao2001/learning-record/blob/main/practice/local-inference/stage-report.md">Local inference under burst traffic</a> · Two test runs each sent 80 requests to the same machine at an average of 1.25 requests per second. With evenly spaced arrivals, p90 queue time was <strong>7.24 ms</strong>. Sending four requests every 3.2 seconds raised it to <strong>1,482.70 ms</strong>.</p>

[Validated tool calls for data analysis](https://github.com/YueranCao2001/learning-record/blob/main/practice/industrial-data-analyst/README.md) · [Intent routing and out-of-scope requests](https://github.com/YueranCao2001/learning-record/blob/main/practice/intent-routing/model-card-rejection-v2.md) · [Retrieval and citation tests](https://github.com/YueranCao2001/learning-record/blob/main/practice/rag-baseline/closeout-20261222.md)

### [Technology stack](https://yuerancao2001.github.io/en/#skills)

**Models and inference** · PyTorch, Transformers, LoRA, OpenCLIP, ONNX Runtime  
**Data and optimization** · Python, SQL, NumPy, SciPy, scikit-learn, time-series modeling  
**Applications and 3D** · TypeScript, React, Electron, Three.js, WebGL, C++, [parametric modeling](https://yuerancao2001.github.io/en/#projects/assembly/flow) and [spatial review](https://yuerancao2001.github.io/en/#projects/graphics/flow)  
**Services and delivery** · FastAPI, PostgreSQL, SQLite, Redis, Docker, Linux, Playwright, [resumable transfers](https://yuerancao2001.github.io/en/#projects/transfer/flow) and [offline deployment](https://yuerancao2001.github.io/en/#projects/deployment/flow)

### Research publication

**[SurgClip](https://ieeexplore.ieee.org/document/11582803)** · First author, CSCWD 2026 · [Code](https://github.com/YueranCao2001/surgclip) · [Retrieval results](https://github.com/YueranCao2001/surgclip/blob/main/results/overall_accuracy_summary.csv)

<p align="justify">SurgClip ranks seven surgical phase descriptions per video frame. With the CLIP backbone frozen, I trained a lightweight adapter that raised Top-1 accuracy from 17.77% to 51.55% <strong>(+33.78 percentage points)</strong> on the full Cholec80 index. The index includes training frames, so the comparison cannot establish how well the model generalizes to unseen surgeries.</p>

<a href="https://yuerancao2001.github.io/projects/surgclip/en/"><picture><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/phase-ranking.svg"><img src="https://yuerancao2001.github.io/assets/profile-v4/phase-ranking.svg" alt="Full Cholec80 index, including training frames. Top-1 rose from 17.77% to 51.55% and Top-5 from 83.96% to 96.18%."></picture></a>

<p align="justify"><a href="https://yuerancao2001.github.io/en/#projects/efficiency/flow/4">INT8 quantization</a> <a href="https://github.com/YueranCao2001/surgclip/blob/main/results/int8_benchmark_summary.json">reduced the adapter file size by <strong>74.7%</strong></a>. On the <a href="https://github.com/YueranCao2001/surgclip/blob/main/scripts/benchmark_int8_analysis.py#L144-L145">same CPU</a>, adapter latency rose from 0.0474 ms per call in FP32 to 0.1605 ms in INT8, a <strong>3.39× slowdown</strong>.</p>

[LinkedIn](https://www.linkedin.com/in/yueran-cao-50bb88328/) · [Hugging Face](https://huggingface.co/YueranCao2001) · [Kaggle](https://www.kaggle.com/yuerancao2001)
