# Lec 14: AI Cloud

## Exam Facts

| Resource state | Metric | Definition | Granularity |
|---|---|---|---|
| **Allocated** | ==**GPU Time**==, in GPU-hours | $\text{allocated GPUs} \times \text{observed lifetime}$ | daily metadata |
| **Occupied** | ==**GPU memory occupancy**== | $\frac{\text{occupied GPU memory}}{\text{total GPU memory}}$ | 2-second telemetry |
| **Actually used** | ==**SM activity**== (also SM utilization, compute activity) | fraction of time an SM (streaming multiprocessor) is active, averaged over all SMs | 2 s |
| **Actually used** | ==**KV pool occupancy**== | $\frac{\text{used (live) KV pool}}{\text{reserved KV pool}}$ | 60-min serving metrics |

- **High occupancy** can coexist with **low live use**.

**LLM development** (the Acme trace), 4 findings:

| Finding | Explanation | Key insight |
|---|---|---|
| **Shorter GPU job duration**: on average **12.8 times shorter** than in Philly | more advanced hardware<br>abundant resources of each job<br>extensive small-scale jobs<br>**many failed jobs (~40%)** | need for a **fault-tolerant system**<br>← many failed jobs |
| ==**Polarized GPU utilization**==: either **almost entirely idle** or **fully active**<br>median GPU utilization: Seren 99%, Kalos 97%, Philly 48%, PAI 4% | fully active ← the computationally intensive nature of LLMs<br>idle ← many jobs fail at initialization | **GPU-sharing techniques** (NVIDIA MPS, MIG) **may not be optimal** for LLM development<br>← fully active GPUs leave little to share |
| ==**High-skewed workload distribution**==<br>Kalos: top 5% of jobs, using over 256 GPUs, take **~96% of GPU Time**<br>Seren: top 2% of jobs, using over 64 GPUs, take ~75% | **most jobs use a single GPU** | design **scheduler optimizations** for LLM clusters considering **the skew in GPU usage** |
| **Job failures** cause **GPU Time wastage** and **training progress loss** | failures happen **across the stack** | build a system that **minimizes the failure recovery overhead** |

**Production LLM inference**, ==**MaaS**== (Model-as-a-Service: a platform that serves LLM inference to applications):

- **Why characterize it at scale**: benchmarks miss what emerges only in **real production fleets**: 1) **scale**, 2) **diversity**, 3) **time**.
  - → 1) **diagnose bottlenecks**, 2) **test assumptions**
- **Four optimizations** (the xMaaS trace):

| Optimization | Finding | Implication | Open problem |
|---|---|---|---|
| **KV cache management** | GPU memory is **~99% full**, live KV can sit in **single digits** | manage **KV reservations** | reclaim **idle KV** while preserving isolation |
| **Autoscaling** | allocation **barely tracks daily traffic**, **cold models stay resident** | manage **model residency** | reclaim **cold-model memory** with safe scale-down |
| **PD disaggregation** (prefill, decoding) | used on **large models (over 235B)**, with **no fixed P/D ratio** | use PD **selectively**, resize P/D **elastically** | elastically resize P/D pools while preserving KV locality |
| **Heterogeneous scheduling** | the best GPU type is **app- and metric-dependent**, with only **53.4% coverage** of model-GPU pairs | **broaden runtime support** to give the scheduler more options | adapt placement to apps, metrics, evolving GPUs, and incomplete runtime support |

- Efficiency must preserve **latency, availability, and isolation**.

## 1. LLM Development in the Datacenter

- ==**Acme**==: a GPU datacenter with two clusters for LLM development, Seren and Kalos, **4,704 A100 GPUs**.
- **Trace**: Mar–Aug 2023, **684K GPU jobs** and **410K CPU jobs**.
  - compared with **general DL workload** traces: Helios, PAI, Philly

### 1.1 LLMs versus Prior DL Workloads

- **Higher GPU utilization in LLM development**:
  - median **SM activity ~40%** in both clusters, 20% in PAI
  - most GPUs consume **over 75% GPU memory** in Kalos, under 25% in PAI
- **GPU utilization** (97–99%): fraction of time **any kernel** runs, above SM activity (~40%).

### 1.2 Job Failures

<img src="assets/lec14-failure.png" alt="Training timeline" style="zoom:35%;" />

One training run over time: green is normal training.

- **Checkpointing** ①: training **gets stuck during checkpoint saving** (purple).
- **Failure recovery** ②–④:
  - **GPU Time wastage** (red): during manual troubleshooting
  - **training progress loss** (red cross): the work since the last checkpoint is redone

| Source of failures | Failed jobs | Share of failed jobs' GPU Time (Total %) |
|---|---:|---:|
| **User script** | 1,454 | 3% |
| **Framework**: InternEvo, PyTorch, eval framework | 404 | 15% |
| **Infrastructure**: scheduler, storage, network, CPUs, memory, NVLink | 281 | **82%** |

- Infrastructure failures are **the fewest** but take **the most GPU Time**.
  - the top four: **NVLinkError 30%**, **CUDAError 16%**, **NodeFailure 14%**, **ECCError 11%**

## 2. Model-as-a-Service in Production

<img src="assets/lec14-platform.png" alt="MaaS platform" style="zoom:30%;" />

An application calls one or more model deployments, each on one cluster's GPUs.

- ==**Online**== applications need **latency and availability**, ==**offline**== ones **throughput**.
- A ==**base model**== gets ==**model variants**== by post-training customization.
- ==**xMaaS**==: a six-month trace of a production MaaS platform.
  - **100K+ GPUs**, **56** clusters, **30** GPU types, **~300K** applications, **~70K** model variants
  - ~75% of GPU Time is on models of **up to 32B** parameters

> [!NOTE]
>
> **Q. Why characterize production MaaS at scale?** *(slide question)*
>
> Benchmarks miss what emerges only in **real production fleets**:
>
> 1. **scale**: long-tail apps and variants stay invisible in small samples
> 2. **diversity**: mixed hardware and workloads create distinct regimes
> 3. **time**: model residency and long lifetimes emerge over weeks or months
>
> It matters to:
>
> 1. **diagnose bottlenecks**: pinpoint which system layer drives waste
> 2. **test assumptions**: verify when optimizations pay off in practice

### 2.1 Cluster Level

- ==**Cluster level**==: hardware supply and overall utilization.
- A **higher online share** of GPU Time tends to coincide with **lower SM activity**.
- Online workloads show **lower SM activity** than offline ones, and **daily cycles**.
- GPU memory occupancy stays **high** in both, while SM activity varies.

### 2.2 Application Level

- ==**Application level**==: service demand and resource allocation.
- GPU allocation **changes much less** than traffic.
- The lowest TTFT (time to first token) and TPOT (time per output token) can come from **different GPU types**, even with similar token lengths.

  → placement must be **application-aware and metric-aware**

- ==**KV pool**==: the GPU memory an inference engine reserves for the KV cache, often a large pool **at startup**.
  - the whole reservation counts as occupied → high GPU memory occupancy, **low KV-pool use**

- ==**PD disaggregation**==: prefill (P) and decoding (D) run on **separate instances**, connected by **KV transfer**.
  - ==**PD-collocated**==: both in the **same instance**
- ➕
  - **phase-specific sizing**
- ➖
  - **KV transfer** and **operational complexity**
- PD-disaggregated prefill and decoding differ **about tenfold** in live KV pool occupancy.
  - decoding: **30–60%**
  - prefill: a peak of **6.5%** → **substantial unused KV capacity even under peak load**
- Layer-wise KV transfer **overlaps with prefill compute** → no full sequential delay.

### 2.3 Model Level

- ==**Model level**==: model distribution and serving requirements.
- Post-training customization creates a **long tail of deployable variants**.
  - **~55%** of base models have only one variant
  - the most customized models have **over 5K** variants
  - **5.5 times more offline variants** than online, **yet only 1.5 times the GPU Time**
- ==**Hot**== models are the top 10% of model variants by GPU Time, ==**cold**== models the other 90%.
  - the hot 10% take **84.3%** of online and **97.3%** of offline GPU Time
  - cold online models **retain GPUs for long periods**: they stay resident as long as hot online ones
    - **50–65%** of their GPU Time has low SM activity and high GPU memory occupancy
- PD disaggregation is **a small minority of deployments**: **14.4M** online GPU-hours vs 133.6M collocated.
  - **over 50%** of its GPU Time runs on **models over 235B** and higher-end GPUs
  - a 1:1 P/D ratio: only **~20%** of it, prefill-heavy ratios: **over 50%**

### 2.4 Deployment Questions

> [!NOTE]
>
> **Q. Each optimization raises a deployment question. Request traces alone cannot answer these questions.**
>
> **(a) KV cache management: How much reserved KV is actually live?**
>
> GPU memory is **~99% full**, live KV can sit in **single digits**.
>
> **(b) Autoscaling: Does allocation follow traffic? When is scale-down safe?**
>
> ❌: allocation **barely tracks daily traffic**, and **cold models stay resident**.
>
> **(c) PD disaggregation: Where is it used, and how should P/D be sized?**
>
> Used on **large models (over 235B)**, with **no fixed P/D ratio**.
>
> **(d) Heterogeneous scheduling: Is any GPU type consistently best?** *(slide question)*
>
> ❌: the best GPU type is **app- and metric-dependent**, with only **53.4% coverage** of model-GPU pairs.
