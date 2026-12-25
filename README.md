![Evren Cao · Forward Deployed Engineer](./evren.svg)

I build **AI systems and industrial software for manufacturers**. On the factory floor, I work with operators to decide which tasks call for rules, predictive models or human judgment. My role spans system design, model validation, full-stack development and commissioning.

**Jincheng Technology** · Artificial Intelligence and Micro Structure Laboratory (AIMS-Lab), Shanghai Jiao Tong University · Minhang, Shanghai

### Engineering design with language models

In the web and desktop workspace I built, engineers can request a design change in plain language. The language model locates the specification and extracts parameters. The software checks units, limits and permissions before calculations begin.

Each 3D modeling job is tied to a revision. If the engineer changes a dimension mid-calculation, a late result cannot overwrite the new design. Engineers can check the model, drawing and parts list against the same revision before sign-off.

![Illustrative design change from a 24 mm bore to a 30 mm bore, traced from the specification to the 3D model and drawing.](./figures/design-review.svg)

### Forecasting and process optimization

I built multi-step forecasting models and tested operating strategies in offline simulations. One study compared energy use across water treatment schedules that met the same quality limits. Another mapped the trade-off between product quality risk and the cost of adjusting process settings.

My backtests use reporting times to prevent data leakage. In this example, a sample collected at 09:00 cannot inform a 10:00 forecast because the lab reports the result at 11:00.

![Illustrative timeline showing why a lab result reported at 11:00 cannot inform a 10:00 forecast, even if the sample was collected at 09:00.](./figures/forecast-cutoff.svg)

### Production software and field integration

Equipment can acknowledge a command before a sensor registers the change. The monitoring tools I built put commands, acknowledgments and readings on one timeline, helping the site team distinguish communication faults from ordinary process delays.

![Illustrative sequence. A command is sent at 0.0 seconds, acknowledged at 0.2 seconds and followed by a sensor response at 2.4 seconds.](./figures/commissioning.svg)

I also developed electronic batch records that preserve each correction and flag affected entries for review. At sites with limited connectivity, I package inference services for offline installation and test recovery after a disconnect.

### Tools and public benchmarks

**Models and data** · Python, PyTorch, Transformers, LoRA, scikit-learn, SciPy, SQL  
**Applications and 3D** · TypeScript, React, Electron, Three.js, WebGL, C++  
**Services and deployment** · FastAPI, PostgreSQL, SQLite, Redis, Docker, Linux, Playwright

[Local inference under burst traffic](https://github.com/YueranCao2001/learning-record/blob/main/practice/local-inference/stage-report.md) · [Intent routing and rejection](https://github.com/YueranCao2001/learning-record/blob/main/practice/intent-routing/model-card-rejection-v2.md) · [Retrieval and citation checks](https://github.com/YueranCao2001/learning-record/blob/main/practice/rag-baseline/closeout-20261222.md)

### Publication

**[SurgClip](https://ieeexplore.ieee.org/document/11582803)** · First author, CSCWD 2026 · [Code](https://github.com/YueranCao2001/surgclip) · [Retrieval results](https://github.com/YueranCao2001/surgclip/blob/main/results/overall_accuracy_summary.csv)

The same instrument can appear in two consecutive surgical phases. SurgClip ranks seven phase descriptions for each frame. On the full Cholec80 index, the lightweight adapter I trained raised Top-1 accuracy by **33.78 percentage points**. The index includes training frames, so the comparison does not measure performance on unseen videos.

[![Across 184,578 frames, Top-1 rose from 17.77% to 51.55% and Top-5 from 83.96% to 96.18%.](./figures/phase-ranking.svg)](https://github.com/YueranCao2001/surgclip/blob/main/results/overall_accuracy_summary.csv)

In a separate [CPU benchmark](https://github.com/YueranCao2001/surgclip/blob/main/results/int8_benchmark_summary.json), INT8 quantization reduced the adapter file size by **74.7%**, while latency rose from **0.0474 to 0.1605 ms** per call. Both measurements cover the adapter alone.

[LinkedIn](https://www.linkedin.com/in/yueran-cao-50bb88328/) · [Hugging Face](https://huggingface.co/YueranCao2001) · [Kaggle](https://www.kaggle.com/yuerancao2001)
