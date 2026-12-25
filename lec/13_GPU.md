# Lec 13: GPUs and Machine Learning Systems

## Exam Facts

| | CPU | GPU |
|---|---|---|
| **Threads** | few per core | **thousands**, running concurrently at GHz |
| **Caches** | big | small |
| **Memory bandwidth** | modest | huge |
| **Relies on** | caches and prefetching | multi-threading |
| **Energy per operation** | 2 nJ | 200 pJ |
| **Power budget** | 100 W | TDP ~300 W |
| **Adding 1 billion floats** | **2.14 s**, i7 | **29.16 s**, one NVIDIA Turing thread<br>→ fast only with **many threads** |

- GPU: a **much simpler processor architecture**.
  - dozens of threads scheduled together in a **SIMD** fashion: one operation on many elements
  - simpler microarchitecture: **doesn't need to boot Linux**
- **GPUs match deep learning**: DNNs are **matrix multiplication-intensive**.

| GPU virtualization | How | ➕ | ➖ |
|---|---|---|---|
| ==**API remoting**==, front-end | API calls run elsewhere, e.g. the VMM | easy implementation | large data transfer<br>low interposition |
| ==**Device emulation**==, front-end | the CPU emulates the graphics card | good interposition | complicated, undocumented behavior |
| ==**Fixed pass-through**==, back-end | a VM owns a physical GPU, $1{:}1$ | full exclusive access | no multiplexing |
| ==**Mediated pass-through**==, back-end | each VM gets a GPU context, $1{:}N$ | multiplexing | hard to map to VMs at low overhead<br>the host must manage GPU contexts |

- ==**Front-end**==: a **front-end driver** in the guest OS, the real GPU driver in the host/VMM.
- ==**Back-end**==: the physical GPU is **passed through** to the VM, which uses the real GPU driver → **hard to multiplex and interpose**.
- ==**Hybrid**== (driver VM): combines front-end and back-end.

- ==**Data parallelism**==: **split the data** across workers/GPUs that keep the **same model**.
  - ==**parameter server (PS)**==: receives gradients from the workers, sends back the **aggregated results**
    - workers compute gradients on their data split, and send them to the PS
    - **centralized communication** → **cannot scale to large numbers of workers**
  - ==**AllReduce**==: perform **element-wise reduction across multiple devices**, with no PS
- $N$ workers, $M$ parameters, bandwidth $B$:

| | 1. Aggregation | 2. Broadcast | Overall communication | Latency |
|---|---|---|:---:|:---:|
| **Parameter server** | all send $M$ to the servers | all receive $M$ | $2NM$ | $\frac{M \times N}{B}$ |
| **Naive AllReduce** | each sends $M$ to the $N - 1$ others | — | $N(N - 1)M \approx N^2 M$ | **same scalability issue as the PS** |
| ==**Ring AllReduce**== | each sends a slice, $\frac{M}{N}$, to the next<br>$N$ times<br>→ each has one aggregated slice | each sends an aggregated slice<br>$N$ times | $2NM$ | $\frac{M}{N} \times \frac{2N}{B} = \frac{2M}{B}$ |
| ==**Tree AllReduce**== | each sends $M$ to its parent<br>$\log N$ times | each sends $M$ to its children<br>$\log N$ times | $2NM$ | $\frac{M \times 2 \log N}{B}$ |

- **Ring AllReduce** is the best:
  1. **best latency**
  2. **balanced workload** across workers
  3. **more scalable**: each worker sends $2M$ parameters, **independent of the number of workers**
- ==**Model parallelism**==: **partition the model** into multiple workers, since **a single GPU cannot fit it**.
  - ==**tensor model parallelism**==: split each layer across devices, which **transfer intermediate results**
  - ==**pipeline model parallelism**==: each GPU holds a group of layers, a stage
    - a ==**mini-batch**== (the samples processed in each iteration) is divided into multiple ==**micro-batches**==
    - forward and backward computations are **pipelined across micro-batches** → utilization ↑
    - issue: the activations of **all micro-batches** are kept before back propagation
      - → **limit the number of in-flight micro-batches**, e.g. the **1F1B** (one forward, one backward) schedule
    - $p$ stages, $m$ micro-batches per mini-batch, a stage takes $t_f$ forward, $t_b$ backward per micro-batch:

      $$
      \text{BubbleFraction} = \frac{\text{idle}}{\text{busy}} = \frac{(p - 1)(t_f + t_b)}{m t_f + m t_b} = \frac{p - 1}{m}
      $$

- ==**Model inference**==: the trained model deployed as an online service, with 3 goals:
  1. **auto-scale** to dynamic user requests
  2. **performance/SLO-aware**: meet ==**SLOs**== (service-level objectives), e.g. **98% of requests served in 500 ms**, at high throughput
  3. **cost-effective**: improve resource utilization
- ==**Batching**==: process inference requests **in batches**.
  - more work to parallelize → **throughput ↑**
  - more work before any answer → **latency ↑**
- LLM inference is ==**autoregressive**==: each iteration generates one token, the next iteration's input.
  - ==**prefill phase**==: processes **all** input tokens at once → sets ==**TTFT**== (time to first token)
  - ==**decoding phase**==: each iteration processes the **single** token of the previous one → sets ==**TPOT**== (time per output token)
- ==**Continuous batching**==: at every iteration, finished requests leave and waiting ones join.
  - ➕
    - handles **early-finished and late-arrived** requests more efficiently
    - **higher GPU utilization**
  - ➖
    - **prefill and decoding may interfere with each other** → hurts both TTFT and TPOT
  - → ==**disaggregated prefill and decoding**==: on separate GPUs, the **KV cache** is **transferred** between them
- ==**KV cache**==: **saves the attention keys and values** for the following iterations → **avoids recomputation**.
  - prefill builds it, decoding reuses and extends it
  - grows with **context length** and **concurrency**, 2 for K and V, head dimension $d$:

    $$
    \begin{gathered}
    \text{KV bytes per token} = 2 \times \text{layers} \times \text{KV heads} \times d \times \text{bytes per value}\\
    2 \times 32 \times 8 \times 128 \times 2\ \text{B (BF16)} = 128\ \text{KiB}
    \end{gathered}
    $$

    - 8K tokens → 1 GiB, 64 such requests → 64 GiB

## 1. GPUs

- ==**GPU**== (Graphics Processing Unit): an accelerator for raster-based graphics (OpenGL, DirectX).
  - **100s of ALUs, 10s of 1000s of concurrent threads**
- **Why GPU?**
  1. a **larger fraction of silicon for computation** than a CPU
  2. an **order of magnitude less energy per operation** at peak
- ==**CUDA**== (2007), ==**OpenCL**== (2008): run custom programs as a **massive number of threads**.

> [!NOTE]
>
> **Q. True or false: tensor arithmetic is not amenable to SIMD.** *(UCSD DSC 102 sample MT2)*
>
> ❌: **SIMD** is one operation on many elements, and tensors are many elements: **GPUs match deep learning**.

## 2. GPU Architecture

- ==**TDP**== (thermal design power): the **safe level of power consumption** for effective cooling.

<img src="assets/lec13-system.png" alt="GPU system" style="zoom:40%;" />

The GPU reaches the CPU and host memory over **PCIe**, far slower than GPU memory.

- ==**HBM**==: **3D-stacked memory** via a silicon interposer → a very wide bus, very high bandwidth.
- ==**NVLink**==: a bidirectional, direct GPU-to-GPU interconnect.
- ==**NVSwitch**==: connects NVLinks for **all-to-all** GPU communication at full NVLink speed.

## 3. GPU Virtualization

- **GPU sharing among cloud users**: by HW vendors (NVIDIA MPS, MIG) or apps (vCUDA).
- **GPU virtualization is more like I/O virtualization**: the GPU connects to the CPU via PCIe.
- Criteria, as for the CPU: **fidelity**, **performance**, **safety**, with safety split into:
  - ==**multiplexing**==: many VMs share one physical GPU
  - ==**interposition**==: the VMM mediates between guest and GPU
- **Unique challenges**:
  - HW specs: 1) diverse, change frequently, 2) closely guarded secret, 3) speed vs. portability
  - HW state: 1) up to gigabytes, 2) highly device-specific format, 3) in-progress DMA and computation

<img src="assets/lec13-taxonomy.png" alt="GPU virtualization taxonomy" style="zoom:50%;" />

Front-end ranges from API remoting, virtualized by GPU, to device emulation, virtualized by CPU.

## 4. Distributed Training

- **Larger models take longer to train**: GPT-3 175B, **over 330 years** on an A100.
  - → distribute the training across parallel workers

> [!NOTE]
>
> **Q. Which statements about distributed systems are true?**
>
> **(a) A reliable distributed system expects faults and errors to happen, but prevents them from escalating into failures.**
>
> (b) A distributed system that uses data parallelism must replicate data to different nodes. *(HPI DDM 2021)*
>
> - (a) ✅: **failure is a norm, not an exception** → reliability has to come from the software, e.g. GFS **re-replicates** a failed chunkserver's chunks
> - (b) ❌: **data parallelism** **splits** the data across workers that keep the **same model**

### 4.1 Data Parallelism

> [!NOTE]
>
> **Q. Describe the basic overall system architecture of a data-parallel parameter server, explain its components and the interaction among them.** *(TU Berlin DIA Feb 2025, TU Berlin AMLS Jul 2025)*
>
> - **Parameter server (PS)**: the central controller of the whole training process
>   - receives gradients from the workers, sends back the **aggregated results**
> - **Workers**: keep the **same model**, each with its own data split
>   - compute gradients on their data split, and send them to the PS

> [!NOTE]
>
> **Q. Parameter server: Any problems?** *(slide question)*
>
> **Centralized communication**: all workers communicate with the PS for weights update → **cannot scale to large numbers of workers**.

> [!NOTE]
>
> **Q. How can we decentralize communication in DNN training?** *(slide question)*
>
> **AllReduce**: perform **element-wise reduction across multiple devices**.
>
> $$
> \text{out}[i] = \sum_{k=0}^{N-1} \text{in}_k[i] \quad \text{on every device}
> $$

<img src="assets/lec13-allreduce.png" alt="Ring, tree, parameter servers" style="zoom:35%;" />

The tree sends 11 and 14 up, then 35 down to every worker.

> [!NOTE]
>
> **Q. Ring AllReduce is more efficient and scalable than Tree AllReduce and Parameter Server, why?** *(slide question)*
>
> 1. **best latency**: $\frac{2M}{B}$
> 2. **balanced workload** across workers
> 3. **more scalable**: each worker sends $2M$ parameters, **independent of the number of workers**

### 4.2 Model Parallelism

- **A single GPU cannot fit the model**:

  $$
  \text{GPT-3: } 175\text{B} \times 16\ \text{bits} = 350\ \text{GB} > 80\ \text{GB of an A100}
  $$

<img src="assets/lec13-schedules.png" alt="Pipeline schedules" style="zoom:50%;" />

One batch at a time (top): **under-utilization**, **low overall throughput**. Micro-batches (bottom) shrink the **bubble**.

- Fewer bubbles:
  - $m$ ↑ by larger mini-batches → **accuracy loss**
  - $m$ ↑ by smaller micro-batches → **lower GPU utilization**
  - $p$ ↓, a shallower pipeline → **larger stages**

> [!NOTE]
>
> **Q. How can we reduce memory footprint?** *(slide question)*
>
> **Limit the number of in-flight micro-batches**, e.g. the **1F1B** (one forward, one backward) schedule.

- **Challenges**: 1) hybrid parallelism's large search space, 2) resource utilization, e.g. bubbles, 3) diverse topologies, storage and HW.

## 5. Model Inference

### 5.1 LLM Inference

> [!NOTE]
>
> **Q. Describe the concept of key-value (KV) caching in LLM inference.** *(TU Berlin AMLS Jul 2025)*
>
> **KV cache**: **saves the attention keys and values** for the following iterations → **avoids recomputation**.
>
> - prefill builds it, decoding reuses and extends it
> - grows with **context length** and **concurrency**

- GPT-3 175B in half precision needs **at least ten** A100-40GB GPUs.
  - **~20 s** to generate 256 tokens
  - **3 GB** of KV cache per request → few requests in parallel

### 5.2 Continuous Batching

<img src="assets/lec13-batching.png" alt="Static vs. continuous batching" style="zoom:40%;" />

Static batching (left) leaves finished slots idle, continuous (right) refills them at once.

- **Static batching** issues: 1) **requests may complete at different iterations**, 2) **idle GPU cycles**, 3) **new requests cannot start immediately**.

> [!NOTE]
>
> **Q. Continuous batching: Limitations?** *(slide question)*
>
> **Prefill and decoding may interfere with each other** → hurts both TTFT and TPOT.

- **Disaggregated prefill and decoding**:
  - the interference is **immediately eliminated**
  - prefill instances optimize **TTFT**, decoding instances **TPOT**
  - each phase gets its own parallelism and resource allocation

| Requests per second (RPS) for P90 TTFT $\le 400$ ms, P90 TPOT $\le 40$ ms | Prefill | Decoding | Per GPU |
|---|:---:|:---:|:---:|
| Colocated | 3 | 1.6 | $\min(3, 1.6) = 1.6$ |
| 2 prefill + 1 decoding GPUs | 5.6 each | 10 | $\frac{\min(5.6 \times 2, 10)}{3} \approx 3.3$ |

### 5.3 KV Cache Management

- ==**PagedAttention**==: allocates KV **on demand** through a **block table** of logical → physical blocks.
- ==**RadixAttention**==: shares cached KV for **identical token prefixes**.
  - a radix tree supports lookup, reuse and eviction
- ==**Distributed KV cache**==: Mooncake separates KV storage from inference workers.
  - pools host memory and storage
  - schedules by cache location, transfer cost and worker load
- **Inference system designs**: 1) scheduling and batching, 2) memory/network resource management, 3) operator optimization.

> [!NOTE]
>
> **Q. A model M is deployed in a cloud serving environment with thousands of concurrent client requests.**
>
> **Name three strategies for improving model-scoring throughput at the serving site, and the reason each improves it.** *(TU Berlin AMLS Jul 2025)*
>
> 1. **Batching**: process inference requests **in batches** → more work to parallelize → **throughput ↑**
> 2. **Continuous batching**: at every iteration, finished requests leave and waiting ones join → **higher GPU utilization**
> 3. **Auto-scale** to dynamic user requests → more instances serve more requests
