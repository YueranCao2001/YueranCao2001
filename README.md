<a href="https://yuerancao2001.github.io/en/"><picture><source media="(max-width: 700px)" srcset="./figures/compact/evren.svg"><img src="./evren.svg" alt="Evren Cao · Forward Deployed Engineer"></picture></a>

**[Website ↗](https://yuerancao2001.github.io/en/)** · [Projects](https://yuerancao2001.github.io/en/#projects) · [Experience](https://yuerancao2001.github.io/en/#experience) · [Contact](https://yuerancao2001.github.io/en/#contact)

I build **AI systems and industrial software for manufacturers**. Recent work includes a design workspace powered by language models, forecasting tools and production monitoring software. I work with engineers and operators from the first site visit through model validation, full-stack development and commissioning.

**Jincheng Technology** · Artificial Intelligence and Micro Structure Laboratory (AIMS-Lab), Shanghai Jiao Tong University · Minhang, Shanghai

### [An AI workspace for engineering design](https://yuerancao2001.github.io/en/#projects/workspace)

Engineers use the web and desktop workspace I built to search specifications, run calculations and inspect 3D models in one conversation. The language model finds source passages and extracts parameters. The software checks units, limits and permissions.

Suppose an engineer changes a bore from 24 to 30 mm while the first modeling job is still running. Before saving a result, the system checks that the job is still valid and the revision is current. An older job cannot overwrite the new design, even if it finishes last.

<a href="https://yuerancao2001.github.io/en/#projects/assembly"><picture><source media="(max-width: 700px)" srcset="./figures/compact/design-review.svg"><img src="./figures/design-review.svg" alt="Illustrative revision from a 24 mm bore to 30 mm. The older model is superseded and the current one goes to review. Explore the 3D assembly."></picture></a>

### [Forecasting and process optimization](https://yuerancao2001.github.io/en/#projects/decisions)

I paired multi-step forecasts with offline simulations to compare energy use across water treatment schedules that met the same quality limits. In a separate manufacturing study, I tested a quality model on held-out production batches. A Pareto frontier showed the cost of adjusting process settings to reduce quality risk.

Backtests use the time each reading became available. A sample taken at 09:00 cannot inform a 10:00 forecast if the lab reports the result at 11:00.

<a href="https://yuerancao2001.github.io/en/#projects/forecast"><picture><source media="(max-width: 700px)" srcset="./figures/compact/forecast-cutoff.svg"><img src="./figures/forecast-cutoff.svg" alt="Illustrative water treatment forecast. The 10:00 forecast excludes the result reported at 11:00. Explore forecasting and historical replay."></picture></a>

### [Production monitoring and on-site integration](https://yuerancao2001.github.io/en/#projects/integration)

Equipment can acknowledge a command before a sensor registers any change. The monitoring tools I built align commands, device replies and sensor readings on one timeline. That helps site engineers distinguish a communication fault from a normal process delay.

<a href="https://yuerancao2001.github.io/en/#projects/integration"><picture><source media="(max-width: 700px)" srcset="./figures/compact/commissioning.svg"><img src="./figures/commissioning.svg" alt="Illustrative sequence. A command is sent at 0.0 seconds, acknowledged at 0.2 seconds and followed by a sensor response at 2.4 seconds. Explore on-site integration."></picture></a>

I also developed [electronic batch records](https://yuerancao2001.github.io/en/#projects/systems) that preserve original values and flag corrections for review. For sites with limited connectivity, I package inference services for [offline installation](https://yuerancao2001.github.io/en/#projects/deployment) and test recovery after network interruptions.

### [Tools and open experiments](https://yuerancao2001.github.io/en/#skills)

**Models and data** · Python, PyTorch, Transformers, LoRA, scikit-learn, SciPy, SQL  
**Applications and 3D** · TypeScript, React, Electron, Three.js, WebGL, C++  
**Services and deployment** · FastAPI, PostgreSQL, SQLite, Redis, Docker, Linux, Playwright

[Local inference under burst traffic](https://github.com/YueranCao2001/learning-record/blob/main/practice/local-inference/stage-report.md) · [Intent routing and rejection](https://github.com/YueranCao2001/learning-record/blob/main/practice/intent-routing/model-card-rejection-v2.md) · [Retrieval and citation checks](https://github.com/YueranCao2001/learning-record/blob/main/practice/rag-baseline/closeout-20261222.md)

### Publication

**[SurgClip](https://ieeexplore.ieee.org/document/11582803)** · First author, CSCWD 2026 · [Code](https://github.com/YueranCao2001/surgclip) · [Retrieval results](https://github.com/YueranCao2001/surgclip/blob/main/results/overall_accuracy_summary.csv)

SurgClip ranks seven surgical phase descriptions for each video frame. On the full Cholec80 index, the lightweight CLIP adapter I trained raised Top-1 accuracy by **33.78 percentage points**. The index includes training frames, so these scores do not measure performance on unseen videos.

<a href="https://yuerancao2001.github.io/projects/surgclip/en/"><picture><source media="(max-width: 700px)" srcset="./figures/compact/phase-ranking.svg"><img src="./figures/phase-ranking.svg" alt="On 184,578 frames, Top-1 rose from 17.77% to 51.55% and Top-5 from 83.96% to 96.18%. See the paper, methods and evaluation."></picture></a>

In a separate [CPU benchmark](https://github.com/YueranCao2001/surgclip/blob/main/results/int8_benchmark_summary.json), INT8 quantization reduced the adapter file size by **74.7%**, while latency rose from **0.0474 to 0.1605 ms** per call. Both measurements cover the adapter alone.

[LinkedIn](https://www.linkedin.com/in/yueran-cao-50bb88328/) · [Hugging Face](https://huggingface.co/YueranCao2001) · [Kaggle](https://www.kaggle.com/yuerancao2001)
