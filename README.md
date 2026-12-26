<a href="https://yuerancao2001.github.io/en/"><picture><source media="(max-width: 1023px)" srcset="https://raw.githubusercontent.com/YueranCao2001/YueranCao2001/37eb15ae18ef864d83fb1e11d7708382acd1992d/figures/compact/evren.svg"><img src="https://raw.githubusercontent.com/YueranCao2001/YueranCao2001/37eb15ae18ef864d83fb1e11d7708382acd1992d/evren.svg" alt="Evren Cao · Forward Deployed Engineer"></picture></a>

**[Website ↗](https://yuerancao2001.github.io/en/)** · [Projects](https://yuerancao2001.github.io/en/#projects) · [Experience](https://yuerancao2001.github.io/en/#experience) · [Contact](https://yuerancao2001.github.io/en/#contact)

I build **AI systems and industrial software for manufacturers**, including an LLM workspace for engineering design, 3D modeling tools and software for monitoring and optimizing production. I work directly with engineers and operators from the first site visit through full-stack development, commissioning and handover.

**Jincheng Technology** · Artificial Intelligence and Micro Structure Laboratory (AIMS-Lab), Shanghai Jiao Tong University · Minhang, Shanghai

### [An LLM workspace for engineering design](https://yuerancao2001.github.io/en/#projects/workspace)

In the web and desktop workspace I built, engineers can look up a specification, run a calculation and start a 3D modeling job in one conversation. The language model links each parameter to its source. Software checks units, limits and permissions. If two specifications disagree, an engineer resolves the conflict before the calculation runs.

**Modeling jobs can finish out of order.** Each job carries the revision it started from. Before saving a result, the service checks that the revision is current and the worker’s lease is valid. That keeps a late result from overwriting a newer model. For supported designs, the calculations, model, drawings and parts list share one revision for review.

<a href="https://yuerancao2001.github.io/en/#projects/assembly"><picture><source media="(max-width: 1023px)" srcset="https://raw.githubusercontent.com/YueranCao2001/YueranCao2001/37eb15ae18ef864d83fb1e11d7708382acd1992d/figures/compact/design-review.svg"><img src="https://raw.githubusercontent.com/YueranCao2001/YueranCao2001/37eb15ae18ef864d83fb1e11d7708382acd1992d/figures/design-review.svg" alt="Illustrative revision from a 24 mm bore to 30 mm. The older model is superseded and the current one goes to review. Explore the 3D assembly."></picture></a>

### [Forecasting and production decisions](https://yuerancao2001.github.io/en/#projects/decisions)

**A sample has two timestamps.** If a sample is taken at 09:00 and the lab reports the result at 11:00, the 10:00 forecast must exclude that result. The same rule applies when replaying historical data.

I used rolling forecasts in an offline water treatment simulator to compare energy use across schedules that met water quality and equipment limits. In a separate manufacturing study, I held out entire production batches to validate a quality model. Simulating disturbances showed how the cost of adjusting the process changes as quality risk falls.

<a href="https://yuerancao2001.github.io/en/#projects/alignment"><picture><source media="(max-width: 1023px)" srcset="https://raw.githubusercontent.com/YueranCao2001/YueranCao2001/37eb15ae18ef864d83fb1e11d7708382acd1992d/figures/compact/forecast-cutoff.svg"><img src="https://raw.githubusercontent.com/YueranCao2001/YueranCao2001/37eb15ae18ef864d83fb1e11d7708382acd1992d/figures/forecast-cutoff.svg" alt="Illustrative water treatment forecast. The 10:00 forecast excludes the result reported at 11:00. Explore how forecast inputs are aligned by availability time."></picture></a>

### [Monitoring and commissioning](https://yuerancao2001.github.io/en/#projects/integration)

A controller can acknowledge a command well before a sensor registers a change. I put commands, replies and readings on one timeline so the site team could tell a communication fault from a normal process delay. Once we verified a fix, we turned the incident into a regression test.

<a href="https://yuerancao2001.github.io/en/#projects/integration"><picture><source media="(max-width: 1023px)" srcset="https://raw.githubusercontent.com/YueranCao2001/YueranCao2001/37eb15ae18ef864d83fb1e11d7708382acd1992d/figures/compact/commissioning.svg"><img src="https://raw.githubusercontent.com/YueranCao2001/YueranCao2001/37eb15ae18ef864d83fb1e11d7708382acd1992d/figures/commissioning.svg" alt="Illustrative sequence. A command is sent at 0.0 seconds, acknowledged at 0.2 seconds and followed by a sensor response at 2.4 seconds. Explore on-site integration."></picture></a>

The [electronic batch records](https://yuerancao2001.github.io/en/#projects/systems) I built support sign-off across shifts. Correcting an approved entry preserves the original value and the reason for the change, then sends the record back for review. For [offline deployments](https://yuerancao2001.github.io/en/#projects/deployment), I package the model and its dependencies and test recovery with the people who will run the system.

### [Tools and benchmarks](https://yuerancao2001.github.io/en/#skills)

**Models and data** · Python, PyTorch, Transformers, LoRA, scikit-learn, SciPy, SQL  
**Applications and 3D** · TypeScript, React, Electron, Three.js, WebGL, C++  
**Services and deployment** · FastAPI, PostgreSQL, SQLite, Redis, Docker, Linux, Playwright

[Local inference under burst traffic](https://github.com/YueranCao2001/learning-record/blob/main/practice/local-inference/stage-report.md) · Two runs sent 80 requests each to the same machine at an average of 1.25 requests per second. With evenly spaced requests, **p90 queue time was 7.24 ms**. With four requests arriving together every 3.2 seconds, it rose to **1,482.70 ms**.

[Intent routing and out-of-scope requests](https://github.com/YueranCao2001/learning-record/blob/main/practice/intent-routing/model-card-rejection-v2.md) · [Retrieval and citation tests](https://github.com/YueranCao2001/learning-record/blob/main/practice/rag-baseline/closeout-20261222.md)

### Publication

**[SurgClip](https://ieeexplore.ieee.org/document/11582803)** · First author, CSCWD 2026 · [Code](https://github.com/YueranCao2001/surgclip) · [Retrieval results](https://github.com/YueranCao2001/surgclip/blob/main/results/overall_accuracy_summary.csv)

SurgClip ranks seven surgical phase descriptions for each video frame. I trained a lightweight adapter for CLIP that raised Top-1 accuracy from 17.77% to 51.55% **(+33.78 percentage points)** on the full Cholec80 index. The index includes training frames, so this comparison cannot establish performance on unseen surgeries.

<a href="https://yuerancao2001.github.io/projects/surgclip/en/"><picture><source media="(max-width: 1023px)" srcset="https://raw.githubusercontent.com/YueranCao2001/YueranCao2001/37eb15ae18ef864d83fb1e11d7708382acd1992d/figures/compact/phase-ranking.svg"><img src="https://raw.githubusercontent.com/YueranCao2001/YueranCao2001/37eb15ae18ef864d83fb1e11d7708382acd1992d/figures/phase-ranking.svg" alt="On 184,578 frames, Top-1 rose from 17.77% to 51.55% and Top-5 from 83.96% to 96.18%. See the paper, methods and evaluation."></picture></a>

INT8 quantization [reduced the adapter file size by **74.7%**](https://github.com/YueranCao2001/surgclip/blob/main/results/int8_benchmark_summary.json). When I [timed both versions on the same CPU](https://github.com/YueranCao2001/surgclip/blob/main/scripts/benchmark_int8_analysis.py#L144-L145), the adapter alone took **0.0474 ms** per call in FP32 and **0.1605 ms** in INT8.

[LinkedIn](https://www.linkedin.com/in/yueran-cao-50bb88328/) · [Hugging Face](https://huggingface.co/YueranCao2001) · [Kaggle](https://www.kaggle.com/yuerancao2001)
