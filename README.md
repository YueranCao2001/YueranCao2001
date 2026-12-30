<a href="https://yuerancao2001.github.io/en/"><picture><source media="(max-width: 1023px) and (prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v10/compact/still.svg"><source media="(prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v10/still.svg"><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v10/compact/signature.svg"><img src="https://yuerancao2001.github.io/assets/profile-v10/signature.svg" alt="Evren Cao · Forward Deployed Engineer. An illustrative AI workspace compares aisle widths in a 3D workshop layout, forecasts eight readings and finds the lowest-cost plan within a risk limit."></picture></a>

**[Website ↗](https://yuerancao2001.github.io/en/)** · [Projects](https://yuerancao2001.github.io/en/#projects) · [Experience](https://yuerancao2001.github.io/en/#experience) · [Contact](https://yuerancao2001.github.io/en/#contact)

<p align="justify">I’m a Forward Deployed Engineer responsible for automating a production workshop with more than a dozen process units. My work spans process modeling, control software and on-site commissioning. I also built an AI workspace where engineers can test design changes in 3D and trace dimensions back to the calculations and specifications behind them.</p>

**Jincheng Technology** · Artificial Intelligence and Micro Structure Laboratory, Shanghai Jiao Tong University ·&nbsp;Minhang,&nbsp;Shanghai

### [Engineering agents and CAD automation](https://yuerancao2001.github.io/en/#projects/workspace)

<p align="justify">An engineer asks for more clearance without changing the shaft diameter. The agent retrieves the relevant specification and passes the constraints to a solver. A 24 mm shaft needs a 26 mm bore for 1 mm of radial clearance. Once the engineer approves the change, the workspace updates the CAD model and <a href="https://yuerancao2001.github.io/en/#projects/generation/flow/4">measures the exported geometry</a> to verify the fit.</p>

<a href="https://yuerancao2001.github.io/en/#projects/generation/flow/3"><picture><source media="(max-width: 1023px) and (prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/design-review-still.svg"><source media="(prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/design-review-still.svg"><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/design-review.svg"><img src="https://yuerancao2001.github.io/assets/profile-v4/design-review.svg" alt="A 24 mm shaft slides through a 26 mm bore with 1 mm of radial clearance."></picture></a>

<p align="justify">Rebuilding a large assembly can outlast a browser session. I moved CAD jobs to background workers so engineers can reconnect without restarting the build. The service saves a result only if the design revision is still current and the worker still owns the job. That keeps a late result from overwriting a newer edit.</p>

### [Time-series forecasting and constrained optimization](https://yuerancao2001.github.io/en/#projects/decisions)

<p align="justify">A sample collected at 09:00 and reported at 11:00 cannot inform a 10:00 forecast. My backtests reconstruct what was known at each decision point. For each operating condition, I measure both forecast error and the time operators have to intervene.</p>

<a href="https://yuerancao2001.github.io/en/#projects/alignment/flow"><picture><source media="(max-width: 1023px) and (prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/forecast-cutoff-still.svg"><source media="(prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/forecast-cutoff-still.svg"><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/forecast-cutoff.svg"><img src="https://yuerancao2001.github.io/assets/profile-v4/forecast-cutoff.svg" alt="At the 10:00 forecast cutoff, a result reported at 11:00 is unavailable even though the sample was collected at 09:00."></picture></a>

<p align="justify">I simulate changes in production load and rule out plans that miss quality or throughput targets. In the example below, the lowest-cost feasible plan changes from C to D as load shifts. Tightening the risk limit from 55 to 25 leaves F as the only feasible plan.</p>

<a href="https://yuerancao2001.github.io/en/#projects/decisions/flow/4"><picture><source media="(max-width: 1023px) and (prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/plan-choice-still.svg"><source media="(prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/plan-choice-still.svg"><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/plan-choice.svg"><img src="https://yuerancao2001.github.io/assets/profile-v4/plan-choice.svg" alt="Illustrative optimization. At a risk limit of 55, the least-cost feasible plan changes from C to D under stress. With a limit of 25, only F is feasible."></picture></a>

### [Workshop automation and closed-loop control](https://yuerancao2001.github.io/en/#projects/integration)

<p align="justify">I brought new and existing controllers onto a common platform. If a unit goes offline, only the adjustments that depend on its readings pause. When two loops call for opposite actions from the same actuator, the controller weighs each deviation against its operating range and uses hysteresis to avoid rapid switching.</p>

<p align="justify">Before enabling automatic control, I ran the new controllers in shadow mode and compared their recommendations with operator actions. During commissioning, I checked the controller’s acknowledgment, actuator output and sensor reading separately. In the replay below, the application sends a command at 0 s, receives the acknowledgment at 1 s and sees the first change in the sensor reading at 4 s. An independent check of the actuator output helps locate the delay.</p>

<a href="https://yuerancao2001.github.io/en/#projects/integration/flow/3"><picture><source media="(max-width: 1023px) and (prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/commissioning-still.svg"><source media="(prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/commissioning-still.svg"><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/commissioning.svg"><img src="https://yuerancao2001.github.io/assets/profile-v4/commissioning.svg" alt="Illustrative commissioning trace. The application sends a command at 0 s and receives a reply at 1 s. The sensor records the first change at 4 s."></picture></a>

<p align="justify">I also linked production monitoring to electronic batch records. When a reading is corrected, the original signed value remains available and only the handoffs that used it need a new signature.</p>

### [Engineering knowledge bases and retrieval](https://yuerancao2001.github.io/en/#projects/retrieval)

<p align="justify">I built a shared search service for design teams and a local index for engineers working offline. Both let engineers trace an answer to the source document’s revision, page and table headings. I test whether each passage applies to the equipment in question and provides enough evidence to support the calculation.</p>

<p align="justify">I compared two workflows on synthetic documents using the same model and source passages. Each of 12 questions had two phrasings. An evaluator model scored the answers without knowing which workflow produced them. It accepted 13 of 24 direct answers and all 24 answers from the workflow that extracted evidence, applied rules and checked citations.</p>

<a href="https://yuerancao2001.github.io/en/#projects/retrieval/flow/4"><picture><source media="(max-width: 1023px) and (prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/evidence-still.svg"><source media="(prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/evidence-still.svg"><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/evidence.svg"><img src="https://yuerancao2001.github.io/assets/profile-v4/evidence.svg" alt="In a synthetic retrieval test, a model judge accepted 13 of 24 direct answers and 24 of 24 evidence-first answers."></picture></a>

### [LLM training and evaluation](https://yuerancao2001.github.io/en/#projects/experiments)

<p align="justify">I fine-tune language and vision–language models with LoRA and QLoRA for document extraction, chart reading and intent routing. In one routing test across 11 supported intents, QLoRA raised macro F1 from 95.60% to 98.34%. False rejections fell from six to one on 330 supported requests. False acceptances rose from two to four on 200 unsupported requests. I weigh the costs of both errors when setting the routing threshold.</p>

### [Technology stack](https://yuerancao2001.github.io/en/#skills)

**Models and retrieval** · PyTorch, Transformers, PEFT, LoRA, QLoRA, DPO, LangGraph, OCR, BM25, pgvector, ONNX Runtime  
**Data and optimization** · Python, SQL, NumPy, SciPy, scikit-learn, time-series modeling  
**Industrial systems** · SCADA, system identification, multi-loop PI control, linear programming, rolling-horizon scheduling  
**Applications and 3D** · TypeScript, React, Electron, Three.js, WebGL, Web Workers, C++, [parametric modeling](https://yuerancao2001.github.io/en/#projects/assembly/flow) and [spatial review](https://yuerancao2001.github.io/en/#projects/graphics/flow)  
**Services and delivery** · FastAPI, PostgreSQL, SQLite, Redis, Docker, Linux, Playwright, [resumable transfers](https://yuerancao2001.github.io/en/#projects/transfer/flow) and [offline deployment](https://yuerancao2001.github.io/en/#projects/deployment/flow)

### Research publication

**[SurgClip](https://ieeexplore.ieee.org/document/11582803)** · First author, CSCWD 2026 · [Code](https://github.com/YueranCao2001/surgclip) · [Retrieval results](https://github.com/YueranCao2001/surgclip/blob/main/results/overall_accuracy_summary.csv)

<p align="justify">I trained a lightweight adapter on a frozen CLIP backbone to rank surgical phase descriptions for video frames. Top-1 accuracy rose from 17.77% to 51.55% on the full Cholec80 index. Because the index includes training frames, these figures measure retrieval on that collection. Performance on unseen surgeries requires a separate test.</p>

<a href="https://yuerancao2001.github.io/projects/surgclip/en/"><picture><source media="(max-width: 1023px) and (prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/phase-ranking-still.svg"><source media="(prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/phase-ranking-still.svg"><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/phase-ranking.svg"><img src="https://yuerancao2001.github.io/assets/profile-v4/phase-ranking.svg" alt="Full Cholec80 index, including training frames. Top-1 rose from 17.77% to 51.55% and Top-5 from 83.96% to 96.18%."></picture></a>

<p align="justify"><a href="https://yuerancao2001.github.io/en/#projects/efficiency/flow/4">INT8 quantization</a> <a href="https://github.com/YueranCao2001/surgclip/blob/main/results/int8_benchmark_summary.json">reduced the adapter file size by <strong>74.7%</strong></a>. On the <a href="https://github.com/YueranCao2001/surgclip/blob/main/scripts/benchmark_int8_analysis.py#L144-L145">same CPU</a>, average adapter latency over 500 calls rose from 0.0474 ms in FP32 to 0.1605 ms in INT8, a <strong>3.39× slowdown</strong>.</p>

[LinkedIn](https://www.linkedin.com/in/yueran-cao-50bb88328/) · [Hugging Face](https://huggingface.co/YueranCao2001) · [Kaggle](https://www.kaggle.com/yuerancao2001)
