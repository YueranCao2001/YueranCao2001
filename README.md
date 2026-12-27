<a href="https://yuerancao2001.github.io/en/"><picture><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v2/compact/evren.svg"><img src="https://yuerancao2001.github.io/assets/profile-v2/evren.svg" alt="Evren Cao · Forward Deployed Engineer"></picture></a>

**[Website ↗](https://yuerancao2001.github.io/en/)** · [Projects](https://yuerancao2001.github.io/en/#projects) · [Experience](https://yuerancao2001.github.io/en/#experience) · [Contact](https://yuerancao2001.github.io/en/#contact)

<p align="justify">I build <strong>AI systems and industrial software for manufacturers</strong>, including an LLM workspace for engineering design, 3D modeling tools and software for monitoring and optimizing production. I work directly with engineers and operators from the first site visit through full-stack development, commissioning and handover.</p>

**Jincheng Technology** · Artificial Intelligence and Micro Structure Laboratory (AIMS-Lab), Shanghai Jiao Tong University · Minhang, Shanghai

### [Engineering design with language models](https://yuerancao2001.github.io/en/#projects/workspace)

<p align="justify">I built a web and desktop workspace where engineers can revise a design in conversation, compare alternatives and inspect the calculations behind a 3D assembly. The workspace distinguishes requested changes from constraints that must hold. The model links parameters to their sources and proposes tool calls. Engineers resolve conflicts before a solver or modeling tool acts on those inputs.</p>

<p align="justify"><strong>A modeling job can outlive a session or even the worker that started it.</strong> I separated job state from conversation history so a client can reconnect without starting another calculation. A replacement worker can take over a stalled job. Before accepting a result, the service checks whether the design has changed and whether the worker still owns the job.</p>

<p align="justify">For supported designs, the exported geometry can be reopened and measured independently. Before handover, reviewers check that the calculations, model, drawings and parts list all refer to the same design revision.</p>

<a href="https://yuerancao2001.github.io/en/#projects/generation/flow"><picture><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v2/compact/design-review.svg"><img src="https://yuerancao2001.github.io/assets/profile-v2/design-review.svg" alt="Engineering tool calls and geometry verification. An illustrative 26 mm bore around a 24 mm shaft leaves 1 mm of radial clearance."></picture></a>

### [Forecasting and constrained optimization](https://yuerancao2001.github.io/en/#projects/decisions)

<p align="justify">Industrial forecasts depend on when a reading became available. A sample collected at 09:00 but reported at 11:00 cannot inform a 10:00 forecast. I reconstruct those information boundaries in backtests, hold out complete runs or batches and examine errors by forecast horizon and operating condition.</p>

<a href="https://yuerancao2001.github.io/en/#projects/alignment/flow"><picture><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v2/compact/forecast-cutoff.svg"><img src="https://yuerancao2001.github.io/assets/profile-v2/forecast-cutoff.svg" alt="At the 10:00 forecast cutoff, a result reported at 11:00 is unavailable even though the sample was collected at 09:00."></picture></a>

<p align="justify">In offline studies of water treatment and utility scheduling, I compared energy use and adjustment frequency across plans that met equipment and quality limits. For a manufacturing quality model, I used differential evolution to explore the trade-off between quality risk and adjustment cost, then simulated disturbances to identify plans that no longer met the constraints.</p>

### [Production software and commissioning](https://yuerancao2001.github.io/en/#projects/integration)

<p align="justify">A controller can acknowledge a command before the process responds. Aligning commands, acknowledgements and sensor readings on one timeline helps distinguish communication failures from physical delays. I reproduce faults in a simulator, verify fixes with the site team and turn confirmed incidents into regression tests.</p>

<a href="https://yuerancao2001.github.io/en/#projects/integration/flow"><picture><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v2/compact/commissioning.svg"><img src="https://yuerancao2001.github.io/assets/profile-v2/commissioning.svg" alt="Illustrative commissioning trace. A command at 0 s is acknowledged at 1 s. The sensor begins to respond at 4 s."></picture></a>

<p align="justify">The <a href="https://yuerancao2001.github.io/en/#projects/systems">electronic batch records</a> I built support review across shifts. Corrections preserve the original entry, the reason for the change and both approval decisions. For <a href="https://yuerancao2001.github.io/en/#projects/deployment">offline installations</a>, I package models, indexes and dependencies together and test recovery with the people who will maintain the system.</p>

### [Retrieval, model evaluation and inference](https://yuerancao2001.github.io/en/#projects/retrieval)

<p align="justify">In a separate retrieval experiment, I held the questions, evidence and model constant. One pipeline generated an answer directly. The other asked the model to select supported facts and used code to resolve version rules and verify citations. On the final 12 pairs of synthetic questions, 13 of 24 direct answers and 24 of 24 structured answers passed review. This was an offline comparison of complete pipelines on a bounded set of rules.</p>

<a href="https://yuerancao2001.github.io/en/#projects/retrieval/flow"><picture><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v2/compact/evidence.svg"><img src="https://yuerancao2001.github.io/assets/profile-v2/evidence.svg" alt="In a controlled synthetic RAG evaluation, 13 of 24 free responses and 24 of 24 structured responses passed review."></picture></a>

<p align="justify"><a href="https://github.com/YueranCao2001/learning-record/blob/main/practice/local-inference/stage-report.md">Local inference under burst traffic</a> · Two runs sent 80 requests each to the same machine at an average of 1.25 requests per second. With evenly spaced requests, <strong>p90 queue time was 7.24 ms</strong>. With four requests arriving together every 3.2 seconds, it rose to <strong>1,482.70 ms</strong>.</p>

[Intent routing and out-of-scope requests](https://github.com/YueranCao2001/learning-record/blob/main/practice/intent-routing/model-card-rejection-v2.md) · [Retrieval and citation tests](https://github.com/YueranCao2001/learning-record/blob/main/practice/rag-baseline/closeout-20261222.md)

### [Technical stack](https://yuerancao2001.github.io/en/#skills)

**Models and inference** · PyTorch, Transformers, LoRA, OpenCLIP, ONNX Runtime  
**Data and optimization** · Python, SQL, NumPy, SciPy, scikit-learn, time-series modeling  
**Applications and 3D** · TypeScript, React, Electron, Three.js, WebGL, C++  
**Services and delivery** · FastAPI, PostgreSQL, SQLite, Redis, Docker, Linux, Playwright

### Publication

**[SurgClip](https://ieeexplore.ieee.org/document/11582803)** · First author, CSCWD 2026 · [Code](https://github.com/YueranCao2001/surgclip) · [Retrieval results](https://github.com/YueranCao2001/surgclip/blob/main/results/overall_accuracy_summary.csv)

<p align="justify">SurgClip ranks seven surgical phase descriptions for each video frame. I trained a lightweight adapter for CLIP that raised Top-1 accuracy from 17.77% to 51.55% <strong>(+33.78 percentage points)</strong> on the full Cholec80 index. The index includes training frames, so this comparison cannot establish performance on unseen surgeries.</p>

<a href="https://yuerancao2001.github.io/projects/surgclip/en/"><picture><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v2/compact/phase-ranking.svg"><img src="https://yuerancao2001.github.io/assets/profile-v2/phase-ranking.svg" alt="Full Cholec80 index, including training frames. Top-1 rose from 17.77% to 51.55% and Top-5 from 83.96% to 96.18%."></picture></a>

<p align="justify">INT8 quantization <a href="https://github.com/YueranCao2001/surgclip/blob/main/results/int8_benchmark_summary.json">reduced the adapter file size by <strong>74.7%</strong></a>. When I <a href="https://github.com/YueranCao2001/surgclip/blob/main/scripts/benchmark_int8_analysis.py#L144-L145">timed both versions on the same CPU</a>, the adapter alone took <strong>0.0474 ms</strong> per call in FP32 and <strong>0.1605 ms</strong> in INT8.</p>

[LinkedIn](https://www.linkedin.com/in/yueran-cao-50bb88328/) · [Hugging Face](https://huggingface.co/YueranCao2001) · [Kaggle](https://www.kaggle.com/yuerancao2001)
