<a href="https://yuerancao2001.github.io/en/"><picture><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v2/compact/signature.svg"><img src="https://yuerancao2001.github.io/assets/profile-v2/signature.svg" alt="Evren Cao · Forward Deployed Engineer. A point-cloud illustration of a robotic arm lifting a machined part."></picture></a>

**[Website ↗](https://yuerancao2001.github.io/en/)** · [Projects](https://yuerancao2001.github.io/en/#projects) · [Experience](https://yuerancao2001.github.io/en/#experience) · [Contact](https://yuerancao2001.github.io/en/#contact)

<p align="justify">I build <strong>AI tools and industrial software</strong> for the engineers who design equipment and the teams who run it. Projects include an LLM workspace for 3D design and systems that forecast production quality and compare operating strategies. I work directly with site teams from the first visit through system design, full-stack development, commissioning and handover.</p>

**Jincheng Technology** · Artificial Intelligence and Micro Structure Laboratory, Shanghai Jiao Tong University ·&nbsp;Minhang,&nbsp;Shanghai

### [Engineering design with language models](https://yuerancao2001.github.io/en/#projects/workspace)

<p align="justify">I designed and built a web and desktop workspace where engineers can revise a 3D assembly in conversation. The LLM connects design changes to the specifications behind them. If two sources disagree, the engineer resolves the conflict before the solver runs. Reviewers can then measure the exported part against the calculation and drawing.</p>

<a href="https://yuerancao2001.github.io/en/#projects/generation/flow/3"><picture><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v2/compact/design-review.svg"><img src="https://yuerancao2001.github.io/assets/profile-v2/design-review.svg" alt="Engineering tool calls and geometry verification. An illustrative 26 mm bore around a 24 mm shaft leaves 1 mm of radial clearance."></picture></a>

<p align="justify"><strong>A calculation can outlive the conversation that started it.</strong> I separated job state from chat history so a browser can <a href="https://yuerancao2001.github.io/en/#projects/workspace/flow/3">reconnect without restarting the job</a>. If a worker stalls, another can take over. The service <a href="https://yuerancao2001.github.io/en/#projects/workspace/flow/4">checks both the design revision and the current job owner</a> before accepting geometry.</p>

### [Forecasting and constrained optimization](https://yuerancao2001.github.io/en/#projects/decisions)

<p align="justify">A sample taken at 09:00 and reported at 11:00 is unavailable to a 10:00 forecast. My backtests reconstruct what operators knew at each decision point, hold out complete batches and compare errors by operating condition and <a href="https://yuerancao2001.github.io/en/#projects/forecast/flow/4">forecast horizon</a>. A model can predict the height of a peak and still miss the time to act.</p>

<a href="https://yuerancao2001.github.io/en/#projects/alignment/flow"><picture><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v2/compact/forecast-cutoff.svg"><img src="https://yuerancao2001.github.io/assets/profile-v2/forecast-cutoff.svg" alt="At the 10:00 forecast cutoff, a result reported at 11:00 is unavailable even though the sample was collected at 09:00."></picture></a>

<p align="justify">For manufacturing quality models, I use differential evolution to find settings that balance quality risk and adjustment cost, then test which remain feasible as conditions change. In separate offline studies of water treatment and utility scheduling, I compared energy use, resource demand and the frequency of equipment adjustments.</p>

<a href="https://yuerancao2001.github.io/en/#projects/decisions/flow/4"><picture><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v2/compact/plan-choice.svg"><img src="https://yuerancao2001.github.io/assets/profile-v2/plan-choice.svg" alt="Illustrative optimization. At a risk limit of 55, the least-cost feasible plan changes from C to D under stress. With a limit of 25, only F is feasible."></picture></a>

### [Production software and commissioning](https://yuerancao2001.github.io/en/#projects/integration)

<p align="justify">A controller can acknowledge a command seconds before the first change appears in the sensor data. I align the command, reply and sensor trace on one timeline, reproduce faults in simulation, verify fixes on site and turn confirmed incidents into regression tests.</p>

<a href="https://yuerancao2001.github.io/en/#projects/integration/flow/3"><picture><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v2/compact/commissioning.svg"><img src="https://yuerancao2001.github.io/assets/profile-v2/commissioning.svg" alt="Illustrative commissioning trace. A command at 0 s is acknowledged at 1 s. The sensor begins to respond at 4 s."></picture></a>

<p align="justify">The <a href="https://yuerancao2001.github.io/en/#projects/systems">electronic batch records</a> I built give each shift a history of corrections, including the original reading, reason for the change and review decisions. For <a href="https://yuerancao2001.github.io/en/#projects/deployment">offline installations</a>, I package models, indexes and dependencies together and test recovery with the maintenance team.</p>

### [Retrieval, model evaluation and inference](https://yuerancao2001.github.io/en/#projects/retrieval)

<p align="justify">My document pipelines trace claims back to the source page. In a separate synthetic evaluation, I held the model, questions and retrieved passages fixed. One pipeline generated answers directly. The other selected evidence first, then applied version rules and checked citations in code.</p>

<p align="justify">A model evaluating the answers without knowing which pipeline produced them accepted <strong>13 of 24 direct answers</strong> and <strong>24 of 24 structured answers</strong>. The test covered 12 questions in two phrasings each and compared complete pipelines. The answers have not undergone independent human review.</p>

<a href="https://yuerancao2001.github.io/en/#projects/retrieval/flow/4"><picture><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v2/compact/evidence.svg"><img src="https://yuerancao2001.github.io/assets/profile-v2/evidence.svg" alt="In a controlled synthetic RAG evaluation, 13 of 24 free responses and 24 of 24 structured responses passed review."></picture></a>

<p align="justify"><a href="https://github.com/YueranCao2001/learning-record/blob/main/practice/local-inference/stage-report.md">Local inference under burst traffic</a> · On the same machine, two runs of 80 requests each averaged 1.25 requests per second. Sending four requests together every 3.2 seconds instead of spacing them evenly raised p90 queue time from <strong>7.24 ms</strong> to <strong>1,482.70 ms</strong>.</p>

[Intent routing and out-of-scope requests](https://github.com/YueranCao2001/learning-record/blob/main/practice/intent-routing/model-card-rejection-v2.md) · [Retrieval and citation tests](https://github.com/YueranCao2001/learning-record/blob/main/practice/rag-baseline/closeout-20261222.md)

### [Technical stack](https://yuerancao2001.github.io/en/#skills)

**Models and inference** · PyTorch, Transformers, LoRA, OpenCLIP, ONNX Runtime  
**Data and optimization** · Python, SQL, NumPy, SciPy, scikit-learn, time-series modeling  
**Applications and 3D** · TypeScript, React, Electron, Three.js, WebGL, C++, [parametric modeling](https://yuerancao2001.github.io/en/#projects/assembly/flow) and [spatial review](https://yuerancao2001.github.io/en/#projects/graphics/flow)  
**Services and delivery** · FastAPI, PostgreSQL, SQLite, Redis, Docker, Linux, Playwright, [resumable transfers](https://yuerancao2001.github.io/en/#projects/transfer/flow) and [offline deployment](https://yuerancao2001.github.io/en/#projects/deployment/flow)

### Publication

**[SurgClip](https://ieeexplore.ieee.org/document/11582803)** · First author, CSCWD 2026 · [Code](https://github.com/YueranCao2001/surgclip) · [Retrieval results](https://github.com/YueranCao2001/surgclip/blob/main/results/overall_accuracy_summary.csv)

<p align="justify">SurgClip ranks seven surgical phase descriptions per video frame. My lightweight CLIP adapter raised Top-1 accuracy from 17.77% to 51.55% <strong>(+33.78 percentage points)</strong> on the full Cholec80 index. This index includes training frames, so the result does not measure generalization to unseen surgeries.</p>

<a href="https://yuerancao2001.github.io/projects/surgclip/en/"><picture><source media="(max-width: 1023px)" srcset="https://yuerancao2001.github.io/assets/profile-v2/compact/phase-ranking.svg"><img src="https://yuerancao2001.github.io/assets/profile-v2/phase-ranking.svg" alt="Full Cholec80 index, including training frames. Top-1 rose from 17.77% to 51.55% and Top-5 from 83.96% to 96.18%."></picture></a>

<p align="justify"><a href="https://yuerancao2001.github.io/en/#projects/efficiency/flow/4">INT8 quantization</a> <a href="https://github.com/YueranCao2001/surgclip/blob/main/results/int8_benchmark_summary.json">reduced the adapter file size by <strong>74.7%</strong></a>. On the <a href="https://github.com/YueranCao2001/surgclip/blob/main/scripts/benchmark_int8_analysis.py#L144-L145">same CPU</a>, adapter latency rose from 0.0474 ms per call in FP32 to 0.1605 ms in INT8, a <strong>3.39× slowdown</strong>.</p>

[LinkedIn](https://www.linkedin.com/in/yueran-cao-50bb88328/) · [Hugging Face](https://huggingface.co/YueranCao2001) · [Kaggle](https://www.kaggle.com/yuerancao2001)
