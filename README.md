<a href="https://yuerancao2001.github.io/en/"><picture><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v1/figures/compact/evren.svg?v=34"><img src="https://yuerancao2001.github.io/assets/profile-v1/evren.svg?v=34" alt="Evren Cao · Forward Deployed Engineer"></picture></a>

**[Website ↗](https://yuerancao2001.github.io/en/)** · [Projects](https://yuerancao2001.github.io/en/#projects) · [Experience](https://yuerancao2001.github.io/en/#experience) · [Contact](https://yuerancao2001.github.io/en/#contact)

<p align="justify">I build <strong>AI systems and industrial software for manufacturers</strong>, including an LLM workspace for engineering design, 3D modeling tools and software for monitoring and optimizing production. I work directly with engineers and operators from the first site visit through full-stack development, commissioning and handover.</p>

**Jincheng Technology** · Artificial Intelligence and Micro Structure Laboratory (AIMS-Lab), Shanghai Jiao Tong University · Minhang, Shanghai

### [An LLM workspace for engineering design](https://yuerancao2001.github.io/en/#projects/workspace)

<p align="justify">In the web and desktop workspace I built, engineers can look up a specification, run a calculation and start a 3D modeling job in one conversation. The language model links each parameter to its source. Software checks units, limits and permissions. If two specifications disagree, an engineer resolves the conflict before the calculation runs.</p>

<p align="justify"><strong>Modeling jobs can finish out of order.</strong> Each job carries the revision it started from. Before saving a result, the service checks that the revision is current and the worker’s lease is valid. That keeps a late result from overwriting a newer model. For supported designs, the calculations, model, drawings and parts list share one revision for review.</p>

<a href="https://yuerancao2001.github.io/en/#projects/assembly"><picture><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v1/figures/compact/design-review.svg?v=34"><img src="https://yuerancao2001.github.io/assets/profile-v1/figures/design-review.svg?v=34" alt="Illustrative revision from a 24 mm bore to 30 mm. The older model is superseded and the current one goes to review. Explore the 3D assembly."></picture></a>

### [Forecasting and production decisions](https://yuerancao2001.github.io/en/#projects/decisions)

<p align="justify"><strong>A sample has two timestamps.</strong> If a sample is taken at 09:00 and the lab reports the result at 11:00, the 10:00 forecast must exclude that result. The same rule applies when replaying historical data.</p>

<p align="justify">I used rolling forecasts in an offline water treatment simulator to compare energy use across schedules that met water quality and equipment limits. In a separate manufacturing study, I held out entire production batches to validate a quality model. Simulating disturbances showed how the cost of adjusting the process changes as quality risk falls.</p>

<a href="https://yuerancao2001.github.io/en/#projects/alignment"><picture><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v1/figures/compact/forecast-cutoff.svg?v=34"><img src="https://yuerancao2001.github.io/assets/profile-v1/figures/forecast-cutoff.svg?v=34" alt="Illustrative water treatment forecast. The 10:00 forecast excludes the result reported at 11:00. Explore how forecast inputs are aligned by availability time."></picture></a>

### [Monitoring and commissioning](https://yuerancao2001.github.io/en/#projects/integration)

<p align="justify">A controller can acknowledge a command well before a sensor registers a change. I put commands, replies and readings on one timeline so the site team could tell a communication fault from a normal process delay. Once we verified a fix, we turned the incident into a regression test.</p>

<a href="https://yuerancao2001.github.io/en/#projects/integration"><picture><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v1/figures/compact/commissioning.svg?v=34"><img src="https://yuerancao2001.github.io/assets/profile-v1/figures/commissioning.svg?v=34" alt="Illustrative sequence. A command is sent at 0.0 seconds, acknowledged at 0.2 seconds and followed by a sensor response at 2.4 seconds. Explore on-site integration."></picture></a>

<p align="justify">The <a href="https://yuerancao2001.github.io/en/#projects/systems">electronic batch records</a> I built support sign-off across shifts. Correcting an approved entry preserves the original value and the reason for the change, then sends the record back for review. For <a href="https://yuerancao2001.github.io/en/#projects/deployment">offline deployments</a>, I package the model and its dependencies and test recovery with the people who will run the system.</p>

### [Tools and benchmarks](https://yuerancao2001.github.io/en/#skills)

**Models and data** · Python, PyTorch, Transformers, LoRA, scikit-learn, SciPy, SQL  
**Applications and 3D** · TypeScript, React, Electron, Three.js, WebGL, C++  
**Services and deployment** · FastAPI, PostgreSQL, SQLite, Redis, Docker, Linux, Playwright

<p align="justify"><a href="https://github.com/YueranCao2001/learning-record/blob/main/practice/local-inference/stage-report.md">Local inference under burst traffic</a> · Two runs sent 80 requests each to the same machine at an average of 1.25 requests per second. With evenly spaced requests, <strong>p90 queue time was 7.24 ms</strong>. With four requests arriving together every 3.2 seconds, it rose to <strong>1,482.70 ms</strong>.</p>

[Intent routing and out-of-scope requests](https://github.com/YueranCao2001/learning-record/blob/main/practice/intent-routing/model-card-rejection-v2.md) · [Retrieval and citation tests](https://github.com/YueranCao2001/learning-record/blob/main/practice/rag-baseline/closeout-20261222.md)

### Publication

**[SurgClip](https://ieeexplore.ieee.org/document/11582803)** · First author, CSCWD 2026 · [Code](https://github.com/YueranCao2001/surgclip) · [Retrieval results](https://github.com/YueranCao2001/surgclip/blob/main/results/overall_accuracy_summary.csv)

<p align="justify">SurgClip ranks seven surgical phase descriptions for each video frame. I trained a lightweight adapter for CLIP that raised Top-1 accuracy from 17.77% to 51.55% <strong>(+33.78 percentage points)</strong> on the full Cholec80 index. The index includes training frames, so this comparison cannot establish performance on unseen surgeries.</p>

<a href="https://yuerancao2001.github.io/projects/surgclip/en/"><picture><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v1/figures/compact/phase-ranking.svg?v=34"><img src="https://yuerancao2001.github.io/assets/profile-v1/figures/phase-ranking.svg?v=34" alt="On 184,578 frames, Top-1 rose from 17.77% to 51.55% and Top-5 from 83.96% to 96.18%. See the paper, methods and evaluation."></picture></a>

<p align="justify">INT8 quantization <a href="https://github.com/YueranCao2001/surgclip/blob/main/results/int8_benchmark_summary.json">reduced the adapter file size by <strong>74.7%</strong></a>. When I <a href="https://github.com/YueranCao2001/surgclip/blob/main/scripts/benchmark_int8_analysis.py#L144-L145">timed both versions on the same CPU</a>, the adapter alone took <strong>0.0474 ms</strong> per call in FP32 and <strong>0.1605 ms</strong> in INT8.</p>

[LinkedIn](https://www.linkedin.com/in/yueran-cao-50bb88328/) · [Hugging Face](https://huggingface.co/YueranCao2001) · [Kaggle](https://www.kaggle.com/yuerancao2001)
