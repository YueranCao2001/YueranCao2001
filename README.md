<a href="https://yuerancao2001.github.io/en/"><picture><source media="(max-width: 1023px) and (prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v10/compact/still.svg"><source media="(prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v10/still.svg"><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v10/compact/signature.svg"><img src="https://yuerancao2001.github.io/assets/profile-v10/signature.svg" alt="Evren Cao · Forward Deployed Engineer. An illustrative AI workspace compares aisle widths in a 3D workshop layout, forecasts eight readings and finds the lowest-cost plan within a risk limit."></picture></a>

**[Website ↗](https://yuerancao2001.github.io/en/)** · [Projects](https://yuerancao2001.github.io/en/#projects) · [Experience](https://yuerancao2001.github.io/en/#experience) · [Contact](https://yuerancao2001.github.io/en/#contact)

<p align="justify">I’m a Forward Deployed Engineer responsible for the <strong>AI and automation upgrade of an entire production workshop</strong>. I build the control software, model how equipment responds and commission the system on site. I also built an <strong>LLM workspace for engineering design</strong> that lets engineers test a change in 3D and trace each dimension back to a calculation and a source clause.</p>

**Jincheng Technology** · Artificial Intelligence and Micro Structure Laboratory, Shanghai Jiao Tong University ·&nbsp;Minhang,&nbsp;Shanghai

### [Engineering agents and CAD automation](https://yuerancao2001.github.io/en/#projects/workspace)

<p align="justify">An engineer asks to change one dimension and keep another fixed. The agent checks the current design, <a href="https://yuerancao2001.github.io/en/#projects/workspace/flow/2">flags conflicting requirements</a> and runs independent tool calls in parallel. The solver supplies the numbers. An engineer approves the change.</p>

<p align="justify">For example, a 24 mm shaft needs a 26 mm bore for 1 mm of radial clearance. After the CAD update, the workspace independently measures the exported part to verify the fit.</p>

<a href="https://yuerancao2001.github.io/en/#projects/generation/flow/3"><picture><source media="(max-width: 1023px) and (prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/design-review-still.svg"><source media="(prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/design-review-still.svg"><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/design-review.svg"><img src="https://yuerancao2001.github.io/assets/profile-v4/design-review.svg" alt="A 24 mm shaft slides through a 26 mm bore with 1 mm of radial clearance."></picture></a>

<p align="justify"><strong>CAD jobs survive disconnects.</strong> Clients <a href="https://yuerancao2001.github.io/en/#projects/workspace/flow/3">resume progress updates</a> by event number. If a worker stops responding, another can take over. <a href="https://yuerancao2001.github.io/en/#projects/workspace/flow/4">Lease and revision checks</a> prevent a late result from replacing a newer design.</p>

<p align="justify">I moved mesh processing to a Web Worker, retaining a mapping from merged geometry to individual parts. Reviewers can select a component and inspect the drawings, calculations and materials affected by an edit.</p>

### [Engineering knowledge bases and local inference](https://yuerancao2001.github.io/en/#projects/retrieval)

<p align="justify">A clause can come from the right manual and still apply to the wrong revision. I link tables and amendments to specific equipment, dates and pages. Search filters by permissions and applicability before reranking keyword and vector matches. I test edition, clause location and evidence completeness separately.</p>

<p align="justify">The workspace runs on PostgreSQL and pgvector in shared environments, or SQLite, Tantivy and memory-mapped vectors offline. On one GPU, text generation and visual review take turns. Chat resumes even after a failed image task, and engineering calculations remain available during model warm-up.</p>

### [Workshop automation and closed-loop control](https://yuerancao2001.github.io/en/#projects/integration)

<p align="justify">I built a <a href="https://yuerancao2001.github.io/en/#projects/integration">central control platform</a> for a workshop with more than a dozen process units. Stale readings pause only the adjustments that depend on them. For competing demands on one actuator, I normalize deviations to each sensor’s operating band and use hysteresis to prevent rapid switching.</p>

<p align="justify">I ran PI controllers in shadow mode before commissioning interacting loops on one unit. In the illustration, a command is acknowledged after one second, but the sensor first changes at four seconds. Reading the actuator output independently helps distinguish communication delay from process lag.</p>

<a href="https://yuerancao2001.github.io/en/#projects/integration/flow/3"><picture><source media="(max-width: 1023px) and (prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/commissioning-still.svg"><source media="(prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/commissioning-still.svg"><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/commissioning.svg"><img src="https://yuerancao2001.github.io/assets/profile-v4/commissioning.svg" alt="Illustrative commissioning trace. The application sends a command at 0 s and receives a reply at 1 s. The sensor records the first change at 4 s."></picture></a>

<p align="justify">The <a href="https://yuerancao2001.github.io/en/#projects/systems/flow/3">electronic batch record system</a> preserves signed readings and reopens only the handoffs affected by a correction. For <a href="https://yuerancao2001.github.io/en/#projects/deployment/flow/3">offline updates</a>, I built a recovery path that can restore the previous version after an interrupted write without overwriting local edits.</p>

### [Time-series forecasting and constrained optimization](https://yuerancao2001.github.io/en/#projects/decisions)

<p align="justify">A sample collected at 09:00 and reported at 11:00 cannot inform a 10:00 forecast. I reconstruct what was available at each decision point and hold out complete trials or consecutive periods. Alongside <a href="https://yuerancao2001.github.io/en/#projects/forecast/flow/4">error by forecast horizon</a>, I measure whether the warning came early enough for an operator to act.</p>

<a href="https://yuerancao2001.github.io/en/#projects/alignment/flow"><picture><source media="(max-width: 1023px) and (prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/forecast-cutoff-still.svg"><source media="(prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/forecast-cutoff-still.svg"><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/forecast-cutoff.svg"><img src="https://yuerancao2001.github.io/assets/profile-v4/forecast-cutoff.svg" alt="At the 10:00 forecast cutoff, a result reported at 11:00 is unavailable even though the sample was collected at 09:00."></picture></a>

<p align="justify">Some manufacturing settings met the throughput target at nominal load and missed it under stress. I screened for feasibility across disturbances before comparing worst-case quality risk with adjustment cost.</p>

<a href="https://yuerancao2001.github.io/en/#projects/decisions/flow/4"><picture><source media="(max-width: 1023px) and (prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/plan-choice-still.svg"><source media="(prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/plan-choice-still.svg"><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/plan-choice.svg"><img src="https://yuerancao2001.github.io/assets/profile-v4/plan-choice.svg" alt="Illustrative optimization. At a risk limit of 55, the least-cost feasible plan changes from C to D under stress. With a limit of 25, only F is feasible."></picture></a>

<p align="justify">I optimized annual water allocation and replayed hourly balances to catch peaks hidden by daily averages. In a separate scheduling study, matched simulations exposed cases where lower energy use came with longer violations. <a href="https://yuerancao2001.github.io/en/#projects/decisions/flow/4">Change the sampling interval to see what an average can hide.</a></p>

### [Independent work on LLM training and evaluation](https://yuerancao2001.github.io/en/#projects/experiments)

<p align="justify"><strong><a href="https://github.com/YueranCao2001/learning-record/blob/main/practice/sft-extraction/closeout-20261222.md">Structured extraction.</a></strong> I fine-tuned Qwen3-0.6B with LoRA, scoring only the target JSON and end token during training. On 64 synthetic notices, exact matches rose from <strong>40 to 59</strong> over a DPO baseline. All 28 missing fields stayed blank.</p>

<p align="justify"><strong><a href="https://github.com/YueranCao2001/learning-record/blob/main/practice/intent-routing/model-card-rejection-v2.md">Intent routing.</a></strong> With 4-bit QLoRA on Qwen3-4B, macro F1 rose from 95.60% to 98.34% on 330 supported requests. False rejections fell from six to one, while false accepts rose from two to four on 200 unsupported requests.</p>

<p align="justify"><strong><a href="https://github.com/YueranCao2001/learning-record/blob/main/practice/chart-vlm/closeout-v68.md">Vision–language training.</a></strong> Training LoRA only on the visual feature merger raised correct answers from 35 to 44 on 48 synthetic charts. All nine additional correct answers came from charts without printed values.</p>

<p align="justify"><strong><a href="https://github.com/YueranCao2001/learning-record/blob/main/practice/rag-baseline/closeout-20261222.md">Evidence and citations.</a></strong> With the same model and retrieved passages, a blind model judge accepted 13 of 24 direct answers and 24 of 24 after evidence extraction, rule checks and citation verification. This synthetic benchmark has not had independent human review.</p>

<a href="https://yuerancao2001.github.io/en/#projects/retrieval/flow/4"><picture><source media="(max-width: 1023px) and (prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/evidence-still.svg"><source media="(prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/evidence-still.svg"><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/evidence.svg"><img src="https://yuerancao2001.github.io/assets/profile-v4/evidence.svg" alt="In a synthetic retrieval test, a model judge accepted 13 of 24 direct answers and 24 of 24 evidence-first answers."></picture></a>

<p align="justify"><strong><a href="https://github.com/YueranCao2001/learning-record/blob/main/practice/industrial-data-analyst/trials.md">Tool use for analytics.</a></strong> Pairing model-generated query plans with explicit rules for counting events raised correct answers from 25 to 36 on 40 questions over synthetic records. The change fixed 12 errors and introduced one regression.</p>

<p align="justify"><strong><a href="https://github.com/YueranCao2001/learning-record/blob/main/practice/local-inference/stage-report.md">Inference under burst traffic.</a></strong> At the same average rate of 1.25 requests per second, switching from steady arrivals to bursts of four raised the p90 wait in the client queue from 7.24 ms to 1,482.70 ms.</p>

### [Technology stack](https://yuerancao2001.github.io/en/#skills)

**Models and retrieval** · PyTorch, Transformers, PEFT, LoRA, QLoRA, DPO, LangGraph, OCR, BM25, pgvector, ONNX Runtime  
**Data and optimization** · Python, SQL, NumPy, SciPy, scikit-learn, time-series modeling  
**Industrial systems** · SCADA, system identification, multi-loop PI control, linear programming, rolling-horizon scheduling  
**Applications and 3D** · TypeScript, React, Electron, Three.js, WebGL, Web Workers, C++, [parametric modeling](https://yuerancao2001.github.io/en/#projects/assembly/flow) and [spatial review](https://yuerancao2001.github.io/en/#projects/graphics/flow)  
**Services and delivery** · FastAPI, PostgreSQL, SQLite, Redis, Docker, Linux, Playwright, [resumable transfers](https://yuerancao2001.github.io/en/#projects/transfer/flow) and [offline deployment](https://yuerancao2001.github.io/en/#projects/deployment/flow)

### Research publication

**[SurgClip](https://ieeexplore.ieee.org/document/11582803)** · First author, CSCWD 2026 · [Code](https://github.com/YueranCao2001/surgclip) · [Retrieval results](https://github.com/YueranCao2001/surgclip/blob/main/results/overall_accuracy_summary.csv)

<p align="justify">SurgClip ranks seven surgical phase descriptions per video frame. With the CLIP backbone frozen, I trained a lightweight adapter that raised Top-1 accuracy from 17.77% to 51.55% <strong>(+33.78 percentage points)</strong> on the full Cholec80 index. The index includes training frames, so the comparison cannot establish how well the model generalizes to unseen surgeries.</p>

<a href="https://yuerancao2001.github.io/projects/surgclip/en/"><picture><source media="(max-width: 1023px) and (prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/phase-ranking-still.svg"><source media="(prefers-reduced-motion: reduce)" srcset="https://yuerancao2001.github.io/assets/profile-v4/phase-ranking-still.svg"><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v4/compact/phase-ranking.svg"><img src="https://yuerancao2001.github.io/assets/profile-v4/phase-ranking.svg" alt="Full Cholec80 index, including training frames. Top-1 rose from 17.77% to 51.55% and Top-5 from 83.96% to 96.18%."></picture></a>

<p align="justify"><a href="https://yuerancao2001.github.io/en/#projects/efficiency/flow/4">INT8 quantization</a> <a href="https://github.com/YueranCao2001/surgclip/blob/main/results/int8_benchmark_summary.json">reduced the adapter file size by <strong>74.7%</strong></a>. On the <a href="https://github.com/YueranCao2001/surgclip/blob/main/scripts/benchmark_int8_analysis.py#L144-L145">same CPU</a>, average adapter latency over 500 calls rose from 0.0474 ms in FP32 to 0.1605 ms in INT8, a <strong>3.39× slowdown</strong>.</p>

[LinkedIn](https://www.linkedin.com/in/yueran-cao-50bb88328/) · [Hugging Face](https://huggingface.co/YueranCao2001) · [Kaggle](https://www.kaggle.com/yuerancao2001)
