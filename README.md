<a href="https://yuerancao2001.github.io/en/"><picture><source media="(max-width: 1023px) and (prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v10/compact/still.svg"><source media="(prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v10/still.svg"><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v10/compact/signature.svg"><img src="https://yuerancao2001.github.io/assets/profile-v10/signature.svg" alt="Evren Cao · Forward Deployed Engineer. An illustrative AI workspace compares aisle widths in a 3D workshop layout, forecasts eight readings and finds the lowest-cost plan within a risk limit."></picture></a>

**[Website ↗](https://yuerancao2001.github.io/en/)** · [Projects](https://yuerancao2001.github.io/en/#projects) · [Experience](https://yuerancao2001.github.io/en/#experience) · [Contact](https://yuerancao2001.github.io/en/#contact)

<p align="justify">I’m a Forward Deployed Engineer leading an AI and automation upgrade across a production workshop with more than ten process units. I design the control architecture, develop the software and commission it on site. I also built an engineering workspace that turns design requests into CAD models and lets engineers trace a dimension back to its calculation and source specification.</p>

**Jincheng Technology** · Artificial Intelligence and Micro Structure Laboratory, Shanghai Jiao Tong University ·&nbsp;Minhang,&nbsp;Shanghai

### [Engineering agents and CAD automation](https://yuerancao2001.github.io/en/#projects/workspace)

<p align="justify">I built the workflow that connects a language model to a constraint solver and native CAD tools. The model extracts requirements from technical documents and design conversations. Engineers review the constraints before the solver evaluates alternatives. For a concentric shaft and bore, the radial clearance is half the difference between their diameters. The workspace <a href="https://yuerancao2001.github.io/en/#projects/generation/flow/4">measures the exported geometry</a> to verify the fit.</p>

<a href="https://yuerancao2001.github.io/en/#projects/generation/flow/3"><picture><source media="(max-width: 1023px) and (prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v11/compact/design-review-still.svg"><source media="(prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v11/design-review-still.svg"><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v11/compact/design-review.svg"><img src="https://yuerancao2001.github.io/assets/profile-v11/design-review.svg" alt="A shaft slides into a concentric bore. The radial clearance is half the difference between bore and shaft diameters."></picture></a>

<p align="justify">A simplified model can get the fit right and still underestimate weight. In CAD trials, I reopened assemblies, checked part references and used the full assembly mass to recalculate self-weight under the same load case. In the <a href="https://yuerancao2001.github.io/en/#projects/assembly/check">interactive example</a>, two internal rings add 4 kg without changing the external dimensions.</p>

<a href="https://yuerancao2001.github.io/en/#projects/assembly/check"><picture><source media="(max-width: 1023px) and (prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v11/compact/cad-review-still.svg"><source media="(prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v11/cad-review-still.svg"><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v11/compact/cad-review.svg"><img src="https://yuerancao2001.github.io/assets/profile-v11/cad-review.svg" alt="Illustrative CAD check. Two internal rings increase the mass from 20 to 24 kg and self-weight from 196.2 to 235.4 N."></picture></a>

<p align="justify">Large CAD jobs can outlast a browser session. I moved them to background workers so engineers can reconnect without restarting a build. A worker can save a result only if it still owns the job and the design revision is current. A late result cannot overwrite a newer edit.</p>

### [Time-series forecasting and constrained optimization](https://yuerancao2001.github.io/en/#projects/decisions)

<p align="justify">A lab result reported at 11:00 cannot inform a 10:00 forecast, even if the sample was collected at 09:00. My backtests reconstruct what was known at each decision point. For each operating condition, I measure both forecast error and the time operators have to intervene.</p>

<a href="https://yuerancao2001.github.io/en/#projects/alignment/flow"><picture><source media="(max-width: 1023px) and (prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/forecast-cutoff-still.svg"><source media="(prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/forecast-cutoff-still.svg"><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/forecast-cutoff.svg"><img src="https://yuerancao2001.github.io/assets/profile-v4/forecast-cutoff.svg" alt="At the 10:00 forecast cutoff, a result reported at 11:00 is unavailable even though the sample was collected at 09:00."></picture></a>

<p align="justify">I simulate changes in production load and rule out plans that miss quality or throughput targets. In the example below, the lowest-cost feasible plan changes from C to D as load shifts. Tightening the risk limit from 55 to 25 leaves F as the only feasible plan.</p>

<a href="https://yuerancao2001.github.io/en/#projects/decisions/flow/4"><picture><source media="(max-width: 1023px) and (prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/plan-choice-still.svg"><source media="(prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/plan-choice-still.svg"><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v12/compact/plan-choice.svg"><img src="https://yuerancao2001.github.io/assets/profile-v12/plan-choice.svg" alt="Illustrative optimization. At a risk limit of 55, the least-cost feasible plan changes from C to D under stress. With a limit of 25, only F is feasible."></picture></a>

### [Workshop automation and closed-loop control](https://yuerancao2001.github.io/en/#projects/integration)

<p align="justify">I designed the control platform around equipment dependencies. Each reading has a validity window tied to its sampling interval. When a unit disconnects, the platform pauses only the adjustments that need its feedback. For loops sharing an actuator, priorities and interlocks resolve competing demands, while hysteresis prevents rapid switching.</p>

<p align="justify">I commissioned multiple loops on one unit, starting in read-only mode to compare proposed actions with operator decisions. I then checked command acknowledgments, actuator output and sensor response separately. In the replay, the command is acknowledged after one second, but the sensor responds after four. Reading back the actuator output helps distinguish a communication delay from a slow process response.</p>

<a href="https://yuerancao2001.github.io/en/#projects/integration/flow/3"><picture><source media="(max-width: 1023px) and (prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v11/compact/commissioning-still.svg"><source media="(prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v11/commissioning-still.svg"><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v11/compact/commissioning.svg"><img src="https://yuerancao2001.github.io/assets/profile-v11/commissioning.svg" alt="Illustrative commissioning trace. The application sends a command at 0 s and receives a reply at 1 s. The sensor records the first change at 4 s."></picture></a>

<p align="justify">For coupled units, I designed an <a href="https://yuerancao2001.github.io/en/#projects/integration/check">acceptance test</a> that counts a sample as a pass only when every critical variable is in range. In this example, each unit passes 95 of 100 checks. Moving the same five violations per unit to different times lowers the joint pass rate from 95% to 85%.</p>

<a href="https://yuerancao2001.github.io/en/#projects/integration/check"><picture><source media="(max-width: 1023px) and (prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v11/compact/joint-review-still.svg"><source media="(prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v11/joint-review-still.svg"><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v11/compact/joint-review.svg"><img src="https://yuerancao2001.github.io/assets/profile-v11/joint-review.svg" alt="Illustrative acceptance test. Each unit passes 95 of 100 checks. Joint compliance falls from 95% to 85% as the three sets of violations move apart."></picture></a>

<p align="justify">I linked production monitoring to electronic batch records. When a <a href="https://yuerancao2001.github.io/en/#projects/systems/check">delayed reading</a> arrives, the service rechecks the field and its signature before writing. A correction preserves the signed original and reopens only the handoffs that relied on the changed value.</p>

### [Engineering knowledge bases and retrieval](https://yuerancao2001.github.io/en/#projects/retrieval)

<p align="justify">I built a shared engineering search service and an offline index. Both preserve the document revision, page, table headers and units behind each value. A revision may apply to only one of several components in a specification. The workspace matches each value to its component and flags conflicting sources for review.</p>

<p align="justify">I ran OCR on later pages while a vision model checked figures on earlier ones. This <a href="https://yuerancao2001.github.io/en/#projects/retrieval/check">parallel workflow</a> cut median machine processing time by <strong>about 51%</strong> on the same document set. Each version ran three times after startup with caching disabled. The timing excludes human review.</p>

<p align="justify">I tested two ways of answering questions about synthetic documents, using two phrasings of each of 12 questions. Both workflows used the same model and passages. A model judge, blind to the method, accepted 13 of 24 direct answers and all 24 answers from the workflow that extracted evidence, applied rules and verified citations.</p>

<a href="https://yuerancao2001.github.io/en/#projects/retrieval/flow/4"><picture><source media="(max-width: 1023px) and (prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/evidence-still.svg"><source media="(prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/evidence-still.svg"><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/evidence.svg"><img src="https://yuerancao2001.github.io/assets/profile-v4/evidence.svg" alt="In a synthetic retrieval test, a model judge accepted 13 of 24 direct answers and 24 of 24 evidence-first answers."></picture></a>

### [LLM training and evaluation](https://yuerancao2001.github.io/en/#projects/experiments)

<p align="justify">I fine-tune language and vision–language models with LoRA and QLoRA for document extraction, chart reading and intent routing. In one routing test across 11 supported intents, QLoRA raised macro F1 from 95.60% to 98.34%. False rejections fell from six to one on 330 supported requests. False acceptances rose from two to four on 200 unsupported requests. I weigh the costs of both errors when setting the routing threshold.</p>

### [Technology stack](https://yuerancao2001.github.io/en/#skills)

**Models and retrieval** · PyTorch, Transformers, PEFT, LoRA, QLoRA, DPO, LangGraph, OCR, BM25, pgvector, ONNX Runtime  
**Data and optimization** · Python, SQL, NumPy, SciPy, scikit-learn, time-series modeling  
**Industrial systems** · SCADA, system identification, multi-loop PI control, linear programming, rolling-horizon scheduling  
**Applications and 3D** · TypeScript, React, Electron, Three.js, WebGL, Web Workers, C++, C#, SOLIDWORKS, STEP, [parametric modeling](https://yuerancao2001.github.io/en/#projects/assembly/flow) and [spatial review](https://yuerancao2001.github.io/en/#projects/graphics/flow)  
**Services and delivery** · FastAPI, PostgreSQL, SQLite, Redis, Docker, Linux, Playwright, [resumable transfers](https://yuerancao2001.github.io/en/#projects/transfer/flow) and [offline deployment](https://yuerancao2001.github.io/en/#projects/deployment/flow)

### Research publication

**[SurgClip](https://ieeexplore.ieee.org/document/11582803)** · First author, CSCWD 2026 · [Code](https://github.com/YueranCao2001/surgclip) · [Retrieval results](https://github.com/YueranCao2001/surgclip/blob/main/results/overall_accuracy_summary.csv)

<p align="justify">I trained a lightweight adapter on a frozen CLIP backbone to rank surgical phase descriptions for video frames. Top-1 accuracy rose from 17.77% to 51.55% on the full Cholec80 index. Because the index includes training frames, these figures measure retrieval on that collection. Performance on unseen surgeries requires a separate test.</p>

<a href="https://yuerancao2001.github.io/projects/surgclip/en/"><picture><source media="(max-width: 1023px) and (prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/phase-ranking-still.svg"><source media="(prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/phase-ranking-still.svg"><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/phase-ranking.svg"><img src="https://yuerancao2001.github.io/assets/profile-v4/phase-ranking.svg" alt="Full Cholec80 index, including training frames. Top-1 rose from 17.77% to 51.55% and Top-5 from 83.96% to 96.18%."></picture></a>

<p align="justify"><a href="https://yuerancao2001.github.io/en/#projects/efficiency/flow/4">INT8 quantization</a> <a href="https://github.com/YueranCao2001/surgclip/blob/main/results/int8_benchmark_summary.json">reduced the adapter file size by <strong>74.7%</strong></a>. On the <a href="https://github.com/YueranCao2001/surgclip/blob/main/scripts/benchmark_int8_analysis.py#L144-L145">same CPU</a>, average adapter latency over 500 calls rose from 0.0474 ms in FP32 to 0.1605 ms in INT8, a <strong>3.39× slowdown</strong>.</p>

[LinkedIn](https://www.linkedin.com/in/yueran-cao-50bb88328/) · [Hugging Face](https://huggingface.co/YueranCao2001) · [Kaggle](https://www.kaggle.com/yuerancao2001)
