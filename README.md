<a href="https://yuerancao2001.github.io/en/"><picture><source media="(max-width: 700px)" srcset="./figures/compact/evren.svg"><img src="./evren.svg" alt="Evren Cao · Forward Deployed Engineer"></picture></a>

**[Website ↗](https://yuerancao2001.github.io/en/)** · [Projects](https://yuerancao2001.github.io/en/#projects) · [Experience](https://yuerancao2001.github.io/en/#experience) · [Contact](https://yuerancao2001.github.io/en/#contact)

I design, build and commission **AI systems and industrial software for manufacturers**. My work spans the full stack, from model services and data pipelines to 3D design tools and production dashboards. On site, I work with engineers and operators to define what to automate, which decisions need human approval and how to verify the system before handover.

**Jincheng Technology** · Artificial Intelligence and Micro Structure Laboratory (AIMS-Lab), Shanghai Jiao Tong University · Minhang, Shanghai

### [Engineering design with language models](https://yuerancao2001.github.io/en/#projects/workspace)

The web and desktop workspace I built brings specifications, calculations and 3D modeling into one conversation. A language model extracts design parameters and links them to the source text. The software checks units, limits and permissions. If two sources disagree, the engineer resolves the conflict before calculations run.

**3D modeling jobs can finish out of order.** I tied each job to the design revision it started from. Before accepting a result, the service checks that the revision is current and the job’s lease is still valid. This keeps a late result from overwriting a newer design. For supported designs, engineers can check the model, drawings and parts list against the same revision before sign-off.

<a href="https://yuerancao2001.github.io/en/#projects/assembly"><picture><source media="(max-width: 700px)" srcset="./figures/compact/design-review.svg"><img src="./figures/design-review.svg" alt="Illustrative revision from a 24 mm bore to 30 mm. The older model is superseded and the current one goes to review. Explore the 3D assembly."></picture></a>

### [Forecasting and process optimization](https://yuerancao2001.github.io/en/#projects/decisions)

In offline simulations for water treatment, I used rolling forecasts to compare energy use across schedules that met water quality and equipment limits. In a separate manufacturing study, I validated a quality model on entire batches held out from training. I simulated process disturbances to quantify the trade-off between quality risk and the cost of adjusting process settings.

**Backtests use only data available at forecast time.** For a sample collected at 09:00, a lab result reported at 11:00 cannot inform the 10:00 forecast.

<a href="https://yuerancao2001.github.io/en/#projects/alignment"><picture><source media="(max-width: 700px)" srcset="./figures/compact/forecast-cutoff.svg"><img src="./figures/forecast-cutoff.svg" alt="Illustrative water treatment forecast. The 10:00 forecast excludes the result reported at 11:00. Explore how forecast inputs are aligned by availability time."></picture></a>

### [Production monitoring and on-site integration](https://yuerancao2001.github.io/en/#projects/integration)

A device can acknowledge a command well before a sensor registers the effect. I aligned commands, device replies and readings on one timeline to distinguish communication faults from normal process delays. Once the site team and I verified a fix, we added the failure case to the regression suite.

<a href="https://yuerancao2001.github.io/en/#projects/integration"><picture><source media="(max-width: 700px)" srcset="./figures/compact/commissioning.svg"><img src="./figures/commissioning.svg" alt="Illustrative sequence. A command is sent at 0.0 seconds, acknowledged at 0.2 seconds and followed by a sensor response at 2.4 seconds. Explore on-site integration."></picture></a>

The [electronic batch records](https://yuerancao2001.github.io/en/#projects/systems) I developed support sign-off across shifts. Corrections preserve the original values and return affected records to reviewers. For sites with limited connectivity, I package inference services for [offline installation](https://yuerancao2001.github.io/en/#projects/deployment) and test recovery after interruptions.

### [Technical stack and benchmarks](https://yuerancao2001.github.io/en/#skills)

**Models and data** · Python, PyTorch, Transformers, LoRA, scikit-learn, SciPy, SQL  
**Applications and 3D** · TypeScript, React, Electron, Three.js, WebGL, C++  
**Services and deployment** · FastAPI, PostgreSQL, SQLite, Redis, Docker, Linux, Playwright

[Local inference under burst traffic](https://github.com/YueranCao2001/learning-record/blob/main/practice/local-inference/stage-report.md) · Two runs each averaged 1.25 requests per second over 80 requests. Sending four requests every 3.2 seconds instead of spacing them evenly raised **p90 queue time from 7.24 ms to 1,482.70 ms** on the same machine.

[Intent routing and rejection](https://github.com/YueranCao2001/learning-record/blob/main/practice/intent-routing/model-card-rejection-v2.md) · [Retrieval and citation checks](https://github.com/YueranCao2001/learning-record/blob/main/practice/rag-baseline/closeout-20261222.md)

### Publication

**[SurgClip](https://ieeexplore.ieee.org/document/11582803)** · First author, CSCWD 2026 · [Code](https://github.com/YueranCao2001/surgclip) · [Retrieval results](https://github.com/YueranCao2001/surgclip/blob/main/results/overall_accuracy_summary.csv)

SurgClip ranks seven surgical phase descriptions for each video frame. The lightweight CLIP adapter I trained improved Top-1 accuracy by **33.78 percentage points** across the full Cholec80 index. The index includes training frames, so the gain does not establish performance on unseen videos.

<a href="https://yuerancao2001.github.io/projects/surgclip/en/"><picture><source media="(max-width: 700px)" srcset="./figures/compact/phase-ranking.svg"><img src="./figures/phase-ranking.svg" alt="On 184,578 frames, Top-1 rose from 17.77% to 51.55% and Top-5 from 83.96% to 96.18%. See the paper, methods and evaluation."></picture></a>

In a separate [CPU benchmark](https://github.com/YueranCao2001/surgclip/blob/main/results/int8_benchmark_summary.json) of the adapter alone, INT8 quantization cut file size by **74.7%** but increased latency from **0.0474 to 0.1605 ms** per call.

[LinkedIn](https://www.linkedin.com/in/yueran-cao-50bb88328/) · [Hugging Face](https://huggingface.co/YueranCao2001) · [Kaggle](https://www.kaggle.com/yuerancao2001)
