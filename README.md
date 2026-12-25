![Evren Cao · Forward Deployed Engineer](./evren.svg)

**Jincheng Technology** · Artificial Intelligence and Micro Structure Laboratory (AIMS-Lab), Shanghai Jiao Tong University · Minhang, Shanghai

I build AI systems and industrial software for manufacturers. Working alongside engineers and operators, I turn observations from the production floor into prototypes, validate the models and develop the software through on-site trials and handover.

### An LLM workspace for engineering design

In the web and desktop workspace I built, engineers can search specifications, run calculations and inspect 3D models in one conversation. The language model locates the source and extracts the proposed change. The software checks values, units, permissions and physical constraints before running a calculation.

For example, an engineer can trace a revised bore diameter from the specification to the model and drawing, then check the calculation report and parts list before signing off.

![Illustrative example of a 30 mm bore traced from a revised specification to a 3D model and its drawing.](./figures/design-review.svg)

### Forecasting and production decisions

My backtests use only the data available when each forecast was made. In this example, a sample was collected at 09:00, but the lab reported the result at 11:00. Only the sensor readings were available for the 10:00 forecast.

![Illustrative timeline showing why a lab result reported at 11:00 cannot inform a 10:00 forecast, even if the sample was collected at 09:00.](./figures/forecast-cutoff.svg)

I paired multi-step forecasts with offline simulations to compare operating strategies. One study examined energy use under water quality constraints. Another estimated how much a change in process settings could reduce quality risk and what the adjustment would cost.

### Production software and deployment

I developed monitoring tools that align commands, equipment acknowledgments and sensor readings to distinguish a missed command from a delayed response. Electronic batch records preserve the reason for each correction and the original value, then flag affected entries for review.

For sites with limited connectivity, I package inference services for offline installation and test recovery after network interruptions.

### Publication

**[SurgClip](https://ieeexplore.ieee.org/document/11582803)** · First author, CSCWD 2026 · [Code](https://github.com/YueranCao2001/surgclip) · [Retrieval results](https://github.com/YueranCao2001/surgclip/blob/main/results/overall_accuracy_summary.csv)

SurgClip ranks seven surgical phase descriptions for each video frame. I trained a lightweight CLIP adapter that raised Top-1 accuracy from **17.77% to 51.55%**. The full Cholec80 index includes training frames, so these scores do not measure generalization to unseen videos.

[![Across 184,578 frames, Top-1 rose from 17.77% to 51.55% and Top-5 from 83.96% to 96.18%.](./figures/phase-ranking.svg)](https://github.com/YueranCao2001/surgclip/blob/main/results/overall_accuracy_summary.csv)

In a separate [CPU benchmark](https://github.com/YueranCao2001/surgclip/blob/main/results/int8_benchmark_summary.json), INT8 quantization shrank the adapter file by **74.7%** but more than tripled its latency. This test covered the adapter alone.

### Tools and open experiments

**Models and data** · Python, PyTorch, Transformers, LoRA, scikit-learn, SciPy, SQL  
**Applications and 3D** · TypeScript, React, Electron, Three.js, WebGL, C++  
**Services and deployment** · FastAPI, PostgreSQL, SQLite, Redis, Docker, Linux, Playwright

[Local inference under burst traffic](https://github.com/YueranCao2001/learning-record/blob/main/practice/local-inference/stage-report.md) · [Intent routing and rejection](https://github.com/YueranCao2001/learning-record/blob/main/practice/intent-routing/model-card-rejection-v2.md) · [Retrieval and citation checks](https://github.com/YueranCao2001/learning-record/blob/main/practice/rag-baseline/closeout-20261222.md)

[LinkedIn](https://www.linkedin.com/in/yueran-cao-50bb88328/) · [Hugging Face](https://huggingface.co/YueranCao2001) · [Kaggle](https://www.kaggle.com/yuerancao2001)
