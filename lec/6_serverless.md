# Lec 6: Serverless Computing

## Exam Facts

- ==**Serverless computing**==: cloud users are **agnostic to servers**, liberating them from managing resources.
  1. **no provisioning, reserving and configuring**
  2. **automatic and fast scaling from 0** (and back)
  3. **pay per use**, fine-grained billing → **no charge for idle**
- **In most cases, Serverless = FaaS + BaaS**:
  - ==**FaaS**== (Function-as-a-Service), compute:
    - users **simply write the code**, leaving **all server provisioning and administration** to the provider
    - they upload function code and get an **endpoint**
    - functions run when **triggered**: HTTP request, timer, or other event
    - **bounded-time**, with **no persistent state across invocations**
  - ==**BaaS**== (Backend-as-a-Service), storage: **domain-specific**, e.g. S3, DynamoDB

<img src="assets/lec6-serverful.png" alt="Serverful vs. serverless" style="zoom:40%;" />

In FaaS, providers handle all server tasks.

- ==**Cold start**==: function instance startup **delays the first execution**.
  - reduce its **overhead**: function startup optimizations
  - reduce its **frequency**: **keep functions alive** in memory → more **wasted memory**
- **Limitations**:
  1. **function startup overhead**
  2. **lack of efficient state management**
  3. **lack of efficient support for heterogeneous hardware**
  - → ill-suited for **latency-sensitive** applications and **data-intensive** workloads
- Isolation, flexibility and overhead (footprint, startup latency), low → high:

  $$
  \text{functions} < \text{containers} < \text{VMs}
  $$

- ==**Function orchestration**==: coordinates and synchronizes an app's functions, which **interact at runtime**.
  - every interaction adds its own delay
- **Lambda** monthly bill for $N$ requests:

  $$
  \frac{\max(N - 10^6, 0)}{10^6} \times \$0.2 + N \times \text{GB} \times \text{ms} \times \$0.0000000166667
  $$

> AWS also gives 400,000 GB-seconds free each month.

## 1. Why Serverless

- IaaS users pick 1) instance type, 2) count, 3) base image, 4) environment, 5) spot price → apps are **hard to deploy**.
- FaaS platforms: **AWS Lambda**, Google Cloud Functions, Azure Functions.

| The user does | IaaS | FaaS |
|---|---|---|
| Configure an instance | ✅ | ❌ |
| Update OS | ✅ | ❌ |
| Install the app platform | ✅ | ❌ |
| Build and deploy the app | ✅ | ✅ |
| Configure autoscaling and load balancing | ✅ | ❌ |
| Continuously secure and monitor instances | ✅ | ❌ |
| Monitor and maintain the app | ✅ | ✅ |

> [!NOTE]
>
> **Q. True or false: Lambda is attractive to customers because it lets them run cloud computations without having to provision a machine.** *(MIT 6.5840 2024 Exam 2, 2025 Exam 2)*
>
> ✅: **no provisioning, reserving and configuring**.

> [!NOTE]
>
> **Q. True or false: "Serverless setups in the cloud can substantially reduce resource wastage compared to classical IaaS."** *(UCSD DSC 102 sample MT1)*
>
> ✅: serverless is **pay per use**: **no charge for idle**, where IaaS is billed **per allocation**.

## 2. Platform Architecture

<img src="assets/lec6-architecture.png" alt="Serverless architecture" style="zoom:65%;" />

Edge → event queue → dispatcher → workers:

1. manage user-defined functions
2. take an event
3. pick its function(s)
4. ==**placement**== of a new instance on a worker, or ==**routing**== to an existing one
5. send it the event
6. wait for a response
7. gather execution logs
8. return the response
9. stop unneeded functions

- Platforms weigh 1) **scalability**, 2) **cost**, 3) **fault tolerance**.

## 3. Evolution of Virtualization

- After **bare metal**, 3 generations:
  1. VMs: **virtual hardware**
  2. containers: **virtual OS**
  3. functions: **virtual servers**

  → more focus on business logic, less stack control.

<img src="assets/lec6-evolution.png" alt="Evolution of virtualization" style="zoom:60%;" />

Startup falls from days to **10–100 ms**.

## 4. Real-World Workloads

- Azure Functions: **daily invocations per app span 8 orders of magnitude**.
  - **18% of apps** run over once a minute: **99.6% of invocations**
  - **82%** run less often: **0.4%**

> [!NOTE]
>
> **Q. Who should you design/optimize the system for?** *(slide question)*
>
> **Either**, or **mixing both**:
>
> - the 18%: 1) immediate cost reductions for the provider, 2) keeps the big users from migrating to competitors
> - the 82%: 1) more users shift to serverless → long-term profit, 2) reasonable when user valuation of QoS is unknown

<img src="assets/lec6-conflicting-goals.png" alt="Conflicting goals" style="zoom:30%;" />

Performant vs. efficient: **conflicting goals**.

<img src="assets/lec6-keepalive.png" alt="Keep-alive extremes" style="zoom:30%;" />

Neither keep-alive extreme works.

> [!NOTE]
>
> **Q. How should we set keep-alive policies?** *(slide question)*
>
> **Open question**: **keep functions alive** longer → fewer **cold starts**, but more **wasted memory**.

## 5. Serving ML Models on Lambda

- Functions suit real-time, dynamic ML serving: **high scalability**, **fine-grained billing**.
- ==**Firecracker**==: Lambda's microVMs, **isolation at low overhead**.
- **Thousands of Lambda instances start in under 1 s**, a VM in about **1 min** → no over-provisioning.

> [!NOTE]
>
> **Q. A classifier is deployed as a container-based AWS Lambda function, its image in ECR, exposed through API Gateway.**
>
> **(a) What is the role of each service?**
>
> 1. **Lambda** (FaaS): runs the model code when **triggered**, all server provisioning and administration left to AWS
> 2. **ECR**: the **registry** that stores the function's container image
> 3. **API Gateway**: the function's **endpoint**, turns each HTTP request into an event
>
> **(b) How is a request processed, from the client to its response?** *(HW3, 2024 HW3)*
>
> 1. client → API Gateway: an HTTP request with the input
> 2. API Gateway **triggers** the function with an **event**, the body being a JSON string
> 3. the function parses the body, runs the model, returns a status code and a JSON body
> 4. API Gateway → client: the HTTP response

> [!NOTE]
>
> **Q. The first requests to a Lambda function take about 3.7 s, later ones about 0.36 s.**
>
> **(a) Explain the difference.**
>
> **Cold start**: function instance startup **delays the first execution**. Later requests reuse the instance.
>
> **(b) Distinguish client latency from initialization time.**
>
> - **client latency**: the whole request, network and execution included
> - **initialization time**: the instance startup in it, only on a **cold start**
>
> **(c) How can cold starts affect applications?**
>
> **Function startup overhead** → ill-suited for **latency-sensitive** applications.
>
> **(d) Describe appropriate mitigation strategies and their tradeoffs.** *(HW3, 2024 HW3)*
>
> | | Strategy | Tradeoff |
> |---|---|---|
> | reduce its **overhead** | **function startup optimizations**: smaller image, fewer imports, more memory | engineering work<br>more memory costs more |
> | reduce its **frequency** | **keep functions alive**: provisioned concurrency, keep-warm requests | more **wasted memory**, paid for while idle |

## 6. Function Orchestration

- It **manages runtime states** and **controls the execution** of a **workflow** of functions.
- Representations: 1) **state machine** (AWS Step Functions), 2) **high-level language** (Azure Durable Functions).
- ==**Data-centric**== orchestration: a function's **output data triggers** the next functions → **fast data sharing**.
  - today's platforms follow the **invocation order**, unaware of the data functions exchange

> [!NOTE]
>
> **Q. Handing over from one function of a workflow to the next takes about 60 ms.**
>
> **Why can coordination latency be particularly costly for fine-grained, short-running functions?** *(HW3, orchestration tutorial)*
>
> **Every interaction adds its own delay**:
>
> - however short the function: 60 ms for a function of 1.5 ms is almost all waiting
> - fine-grained apps have **more functions**, so more interactions → the delays add up

## 7. Limitations

> [!NOTE]
>
> **Q. Explain the concept of Function as a Service (FaaS) and discuss advantages and disadvantages.** *(TU Berlin DIA Feb 2024)*
>
> **FaaS**: users **simply write the code**, leaving **all server provisioning and administration** to the provider. Functions run when **triggered**.
>
> - ➕
>   1. **no provisioning, reserving and configuring**
>   2. **automatic and fast scaling from 0** (and back)
>   3. **pay per use**, fine-grained billing → **no charge for idle**
> - ➖
>   1. **function startup overhead**
>   2. **lack of efficient state management**
>   3. **lack of efficient support for heterogeneous hardware**

> [!NOTE]
>
> **Q. A startup wants to launch a SaaS application for uploading files for temporary storage and sharing between users.**
>
> **It has no users and little funding yet, wants a low launch cost, and wants to scale easily once the number of users grows.**
>
> **Which model suits it better, IaaS or serverless/FaaS? Discuss the benefits and disadvantages of each for this case.** *(Tartu Cloud Computing 2022 model paper)*
>
> **Serverless**: FaaS for the upload and sharing code, BaaS such as S3 for the files.
>
> | | ➕ | ➖ |
> |---|---|---|
> | **Serverless** | **no provisioning, reserving and configuring**<br>**automatic and fast scaling from 0** → grows with the users<br>**pay per use**: **no charge for idle** → low launch cost | **cold starts** delay the first execution<br>**no persistent state across invocations** → files go to BaaS |
> | **IaaS** | flexibility: users select the instance, OS and libraries<br>no cold starts | users handle deployment, fault tolerance, monitoring, scaling<br>billed **per allocation** → pays from day one |
