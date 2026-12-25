# Lec 12: Cluster Management and Scheduling

## Exam Facts

- ==**Cluster management**==: run **multiple frameworks in a single cluster** to
  1. **maximize utilization**
  2. **share data between frameworks**
- Why: it is **very difficult and challenging for a single framework** (application-specific) to **efficiently manage the resources** of clusters.
- A cluster is managed as 1 or more ==**cells**==, each running ==**jobs**==, made up of **tasks**.
- ==**Scheduling problem**==: placing tasks onto machines, a **knapsack problem** with constraints.

| | ==**Batch job**== | ==**Service job**== |
|---|---|---|
| **What** | a computation that finishes, e.g. MapReduce | long-running, e.g. web services |
| **Share** | **most jobs** | **most resources** |
| **Runtime** (80th percentile) | 12–20 min | 29 days |
| **Inter-arrival time** (80th percentile) | 4–7 s | 2–15 min |

- **Stragglers** (slow tasks): **variability of response time** → **high tail latency**.
  - a job of $N$ tasks ends with its **slowest task**, each slow independently with probability $p$:

    $$
    \Pr[\text{job slow}] = 1 - (1 - p)^{N}
    $$

  - fixes:
    1. **redundancy**: ask 2 replicas, use the first reply → slow only if both are, $p^2$
       - ask the second only when the first is late → little extra load
    2. **short tasks** → **load balancing** and **fault recovery**

<img src="assets/lec12-arbitration.png" alt="Four scheduler architectures" style="zoom:40%;" />

| Arbitration | Who places tasks | ➖ |
|---|---|---|
| ==**Monolithic**==, e.g. Borg | one scheduler for every job | hard to diversify<br>code growth<br>scalability bottleneck |
| ==**Static partitioning**== | one scheduler per framework, on its fixed part of the cluster | poor utilization<br>inflexible |
| ==**Two-level**==, e.g. Mesos, YARN | a resource manager allots resources, framework schedulers pick | hoarding<br>information hiding |
| ==**Shared-state**==, e.g. Omega | every scheduler, on its own copy of the whole cluster state<br>then commits **atomically** | of conflicting commits, **at most one** succeeds<br>→ the others re-schedule |

- ==**Mesos**==: a thin **resource sharing layer** that enables **fine-grained sharing** across diverse cluster computing frameworks, by giving frameworks a **common interface** for accessing cluster resources.
  - ==**fine-grained sharing**==: allocation at the level of **tasks within a job** → **improved utilization, responsiveness, data locality**
  - ==**resource offers**==: the master decides **how many** resources to offer each framework, the frameworks' schedulers select **which** to use
  - ==**filters**==: a framework's **predicate** on the resources to be offered → **short-circuits rejection**
  - ==**revocation**==: the master can **revoke (kill) tasks** to meet organizational SLOs, after a **grace period** to clean up

<img src="assets/lec12-layer.png" alt="Static partitioning vs. Mesos" style="zoom:40%;" />

Each framework on its own nodes → Mesos shares all nodes dynamically.

- **Resource offers work well when**:
  1. frameworks can **grow and shrink elastically**
  2. **task durations are homogeneous**
  3. frameworks have **many preferred nodes**
- **Mesos's problems**:
  1. ==**hoarding**==: a resource is offered to **one framework at a time**, which **holds the lock** while it decides → **slow**
  2. ==**information hiding**==: a framework doesn't see the whole cluster state → hard to **preempt** or **get all resources**
- ==**Omega**==: **shared-state** scheduling.
  - ==**cell state**==: a **resilient master copy** of the cluster's resource allocations
  - **no centralized scheduler**: each framework's scheduler decides on its own **private, local, frequently-updated copy** of the cell state
  - a scheduling round:
    1. a scheduler makes a decision
    2. it updates the shared cell state in an **atomic commit**
    3. of conflicting commits, **at most one** succeeds
    4. the scheduler **resyncs** its copy and, if needed, **re-schedules**
  - → no hoarding: schedulers decide **in parallel**, with no lock
  - → no information hiding: each sees the **whole cell state**

## 1. Why Cluster Management

- Clusters of commodity HW run diverse apps (MapReduce, Spark, …), each with its **own execution framework**.

> [!NOTE]
>
> **Q. Why cluster management?** *(review, 2024 review)*
>
> - it is **very difficult and challenging for a single framework** (application-specific) to **efficiently manage the resources** of clusters
> - the aim: run **multiple frameworks in a single cluster** to 1) **maximize utilization**, 2) **share data between frameworks**

## 2. Cells, Jobs, Tasks

> [!NOTE]
>
> **Q. Cluster management: what is it?** *(slide question)*
>
> - A cluster is managed as 1 or more **cells**, each running **jobs**, made up of **tasks**.
>   - a cell: a manager plus machines, each running an agent
> - **Scheduling problem**: placing tasks onto machines, a **knapsack problem** with constraints.
>   - each machine is a knapsack: the CPU and RAM of its tasks must fit

## 3. Why It Is Hard

1. **diverse workloads**
2. **increasing cluster sizes**
3. **growing job arrival rates**

- Scale brings **faults** (a 2000-machine service has **$\boldsymbol{>10}$ machine crashes per day**) and **stragglers**.

> [!NOTE]
>
> **Q. A toy example: a task that**
>
> - **completes in 1s w/ probability 0.9**
> - **completes in 100s w/ probability 0.1**
>
> **For a job with $\boldsymbol{N}$ tasks, what's the distribution of the job completion time? $\boldsymbol{N = 10, 100, 1000}$** *(slide question)*
>
> The job ends with its **slowest task** → its completion time $T$ is 1 s only if all $N$ tasks take 1 s:
>
> $$
> \Pr[T = 1\ \text{s}] = 0.9^{N} \qquad \Pr[T = 100\ \text{s}] = 1 - 0.9^{N}
> $$
>
> | $N$ | $\Pr[T = 1\ \text{s}]$ | $\Pr[T = 100\ \text{s}]$ |
> |:---:|:---:|:---:|
> | 10 | 0.35 | 0.65 |
> | 100 | $2.7 \times 10^{-5}$ | $\approx 1$ |
> | 1000 | $1.7 \times 10^{-46}$ | $\approx 1$ |
>
> → with many tasks, almost every job waits for a **straggler**.

> [!NOTE]
>
> **Q. A figure plots the fraction of service requests that take more than 1 s against the number of servers involved, for servers slow on 1 in 100, 1 in 1,000 and 1 in 10,000 requests.**
>
> **An "x" marks 0.63 at 100 servers, an "o" 0.18 at 2,000 servers.**
>
> **Explain the figure and its implications for warehouse-scale computers.** *(CMU 15-719 Sp17 Exam 2)*
>
> A request ends with its **slowest** server:
>
> $$
> \Pr[\text{request} > 1\ \text{s}] = 1 - (1 - p)^{N}
> $$
>
> $$
> \text{x: } 1 - 0.99^{100} \approx 0.63 \qquad \text{o: } 1 - 0.9999^{2000} \approx 0.18
> $$
>
> → at warehouse scale, even rare slow servers give a **high tail latency**, fixed by **redundancy**.

> [!NOTE]
>
> **Q. In a service, every one of 10 servers must provide $\boldsymbol{\frac{1}{10}}$ of the answer to each client request.**
>
> **Each of the 10 servers is slow on 1% of requests because of an intermittent SSD cleaning process.**
>
> **The service's key designer proposes to reduce the 90th percentile of client response times by coordinating the cleaning so that it always happens at the same time on all servers.**
>
> **Do you agree? Explain.** *(CMU 15-719 Sp17 Exam 2)*
>
> ✅: compare the share of slow requests:
>
> $$
> \text{independent: } 1 - 0.99^{10} \approx 0.096 \qquad \text{coordinated: } 0.01
> $$
>
> - **independent**: a request is slow if **any** of the 10 servers is cleaning → 9.6%, just under the 10% that makes the 90th percentile slow
> - **coordinated**: all 10 are slow on the same 1% of requests
>
> Also accepted: since $0.096 < 0.1$, the 90th percentile is already fast and would not improve.

> [!NOTE]
>
> **Q. (I) Redundant data storage is a key mechanism for reliability. How can redundancy benefit tail latency?**
>
> **Redundancy**: ask 2 replicas, use the first reply → slow only if both are.
>
> **(II) 1000 machines each hold one shard of a search engine's index, and each machine's 99th-percentile latency for searching its shard is 1 s.**
>
> **Give the formula for the probability that a search using all the shards takes longer than 1 s.**
>
> The search ends with its **slowest** machine, $p = 0.01$, $N = 1000$:
>
> $$
> \begin{aligned}
> \Pr[\text{search} > 1\ \text{s}] &= 1 - (1 - 0.01)^{1000} = 1 - 0.99^{1000} \\
> &\approx 1 - 4.3 \times 10^{-5} \approx \boldsymbol{0.99996}
> \end{aligned}
> $$
>
> **(III) One way to reduce tail latency is to divide the index into 10,000 shards, 10 per machine. Explain two ways in which this might help.** *(CMU 15-719 Sp16 Exam 2)*
>
> **Short tasks** give:
>
> 1. **load balancing**: a slow machine's shards move to other machines, one by one
> 2. **fault recovery**: a failed machine's 10 shards go to 10 different machines, not all to one

> [!NOTE]
>
> **Q. Joe runs a web service and must minimize the number of requests with response times over 100 ms.**
>
> **It reads data from a distributed storage system that keeps three replicas of every block on different servers.**
>
> **Most requests are fast enough (under 35 ms), but about 3% take over a second because the storage read sometimes takes too long.**
>
> **His boss suggests always reading from two storage servers and using the first reply, but the storage system cannot handle double the load.**
>
> **Suggest a refinement of the boss's idea that reduces the impact of slow reads, and explain why it works.** *(CMU 15-719 Fa13 MT2, Fa14 practice MT2)*
>
> **Redundancy**: ask the second replica only when the first is late, over 35 ms, and use the first reply.
>
> - slow only if both are, and about 3% extra load, not double:
>
> $$
> \text{load} \approx 1 + 0.03 = 1.03 \qquad \Pr[\text{read slow}] \approx 0.03^{2} = 0.0009
> $$

> [!NOTE]
>
> **Q. (1) Give at least one reason why an application running in the cloud might see more operations with long-tail latencies than in the customer's own datacenter.**
>
> **Performance** is **never guaranteed**, since tenants share the HW → more **variability of response time**.
>
> **(2) Yelp shows on each home page 10 recommendations (restaurants, stores, attractions) based on the user's location and preferences.**
>
> **A single parallel query over 500 instances in a public IaaS cloud computes them, and the page displays the best 10 results; each query has a 99th-percentile latency of 1 s.**
>
> **Would you expect more than 90% of Yelp's customers to be satisfied with the home page's display time, and why?**
>
> ❌: the page ends with its **slowest** query, $p = 0.01$, $N = 500$:
>
> $$
> \Pr[\text{all 500 within 1 s}] = 0.99^{500} \approx 0.0066
> $$
>
> → over 99% of home pages take more than 1 s.
>
> **(3) Your boss wants more customers to get fast home-page displays. Give one technique that does not reduce the quality of the recommendations, and explain why it speeds up the displays.**
>
> **Redundancy**: ask 2 replicas, use the first reply. Same data, same quality, and slow only if both are, $0.01^2 = 10^{-4}$:
>
> $$
> \Pr[\text{page slow}] = 1 - \left(1 - 10^{-4}\right)^{500} \approx 0.05
> $$
>
> **(4) An engineer asserts that with solid-state disks for the data the algorithm reads, the number of instances would not matter, since SSDs have no mechanical positioning delays.**
>
> **Why might you disagree?** *(CMU 15-719 Fa14 MT2)*
>
> SSDs lower $p$, but other **variability of response time** stays (tenants share the HW, faults), and the page still ends with the slowest of $N$:
>
> $$
> \Pr[\text{page slow}] = 1 - (1 - p)^{N}
> $$

## 4. Goals

1. run everything
2. tolerate failures
3. predictable behavior
4. high utilization

All **with very few people!**

## 5. Scheduler Architectures

- One cluster scheduler places 1,000s of arriving jobs and tasks on 10,000s of machines.
  - one job can take it **60+ s**, while the others wait

> [!NOTE]
>
> **Q. Why might scheduling take 60+ s?** *(slide question)*
>
> **Large jobs**:
>
> 1. tens of thousands of tasks
> 2. optimization algorithms (constraints, bin packing w/ knock-on preemption: one preemption forcing more)
> 3. picky jobs in a full cluster
>
> → break up into **independent schedulers**, and **arbitrate resources** between them.

> [!NOTE]
>
> **Q. How to arbitrate resources?** *(slide question)*
>
> Existing approaches:
>
> 1. **two-level** (Mesos, YARN): a resource manager allots resources, framework schedulers pick
> 2. **shared-state** (Omega): every scheduler, on its own copy of the whole cluster state, then commits **atomically**

> [!NOTE]
>
> **Q. You are building a large cluster scheduler that allocates jobs to machines as tightly as possible, so that machines running jobs have as little unused resource as possible.**
>
> **Tight scheduling aims to maximize the revenue a busy cluster earns while minimizing operating costs.**
>
> **(a) Give and explain at least one reason why tight scheduling might fail in practice.**
>
> Scheduling is a **knapsack problem** with constraints → for large jobs one decision can take 60+ s, while machines and later jobs wait.
>
> **(b) As a financially poor user with a batch job that will consume a lot of resources over time, explain why you would or would not expect tight scheduling to benefit you.** *(CMU 15-719 Sp16 Exam 1)*
>
> ❌: tight scheduling **maximizes utilization** → no spare capacity is left for low-priority tasks, and theirs are the first to be **revoked**.

## 6. Mesos

- **Challenges and goals**:
  1. **high utilization**
  2. **support diverse frameworks**, each with different scheduling needs
  3. **scalability**: 1,000s of nodes running 100s of jobs with 1,000,000s of tasks
  4. **reliability**: all apps depend on Mesos → **fault-tolerant and highly available**

### 6.1 Fine-Grained Sharing

<img src="assets/lec12-fine-grained.png" alt="Coarse- vs. fine-grained sharing" style="zoom:30%;" />

Each framework owns whole machines (coarse-grained, HPC), or shares machines (fine-grained).

### 6.2 Resource Offers

- **Resource offers** are a simple, scalable, **application-controlled** scheduling mechanism.
  - an offer is a list of (node, available resources), e.g. `{(node1, <2 CPUs, 4 GB>), (node2, <3 CPUs, 2 GB>)}`
- ➕
  - keeps Mesos **simple**
  - lets it support **future frameworks**
- ➖
  - decentralized decisions might **not be optimal**

<img src="assets/lec12-mesos.png" alt="Mesos architecture" style="zoom:30%;" />

1. The master's **allocation module** picks a framework and sends it a **resource offer**.
2. The framework's scheduler picks **which resources to use** and **which tasks to launch**: **framework-specific scheduling**.
3. The master sends the tasks to the slave, which **launches and isolates** the framework's executor to run them.

> [!NOTE]
>
> **Q. A meta-scheduler manages a four-node cluster, m1 to m4, initially idle.**
>
> - **All four nodes have the "yellow" property, and only m1 and m2 also have the "blue" property.**
> - **Two frameworks each submit one job of two tasks, each task needing 1 node for 5 time steps:**
>   - **framework 1 submits job 1, requiring yellow nodes, at time step 1**
>   - **framework 2 submits job 2, requiring blue nodes, at time step 2**
>
> **(I) Draw all the possible schedules (which job's task runs on which node, and when).**
>
> At step 1, framework 1 is offered all four nodes and picks any 2:
>
> $$
> \binom{4}{2} = 6\ \text{schedules}
> $$
>
> At step 2, framework 2 can use only m1 and m2.
>
> A task started at step $s$ ends at $s + 5$:
>
> | # | Job 1 | Job 2 | Job 2 done |
> |:-:|---|---|:-:|
> | 1 | m1, m2: 1–6 | m1, m2: 6–11 | 11 |
> | 2 | m1, m3: 1–6 | m2: 2–7<br>m1: 6–11 | 11 |
> | 3 | m1, m4: 1–6 | m2: 2–7<br>m1: 6–11 | 11 |
> | 4 | m2, m3: 1–6 | m1: 2–7<br>m2: 6–11 | 11 |
> | 5 | m2, m4: 1–6 | m1: 2–7<br>m2: 6–11 | 11 |
> | 6 | m3, m4: 1–6 | m1, m2: 2–7 | 7 |
>
> With gang scheduling, job 2 in schedules 2–5 starts both tasks at 6, with the same completion time.
>
> **(II) Which schedules give the worst completion time, and with what probability does Mesos generate one of them?**
>
> Schedules **1–5**, where job 1 holds a blue node: job 2 completes at 11 instead of 7.
>
> Framework 1 picks any 2 nodes without knowing job 2's needs:
>
> $$
> \Pr[\text{worst}] = \frac{\binom{4}{2} - 1}{\binom{4}{2}} = \frac{5}{6}
> $$
>
> **(III) Suppose the meta-scheduler did not know about job 2's need for blue nodes, or that only two nodes are blue, and job 2's tasks simply fail on a node without the blue property.**
>
> **What is the probability that job 2 succeeds?** *(CMU 15-719 Fa14 MT)*
>
> Job 2 runs on the two nodes job 1 left free, so it succeeds only in schedule 6:
>
> $$
> \Pr[\text{job 2 succeeds}] = \frac{1}{\binom{4}{2}} = \frac{1}{6}
> $$

> [!NOTE]
>
> **Q. What are the similarities and differences among Mesos, YARN and Borg?** *(KTH ID2221 review 5)*
>
> All three are **cluster managers**: run **multiple frameworks in a single cluster**.
>
> | | Mesos | YARN | Borg |
> |---|---|---|---|
> | **Arbitration** | two-level | two-level | **monolithic** |
> | **Who places tasks** | each framework's scheduler, on the resources the master **offers** it | each job's App Master, on the containers it **requests** from the Resource Manager | one scheduler, for every job |

### 6.3 Filters and Revocation

- **Filters**: e.g. "nodes from list $L$" or "nodes with $>8$ GB RAM".
  - rejecting an offer still ensures correctness when needs can't be expressed by filters
- **Revocation**: a **"guaranteed share"** API lets frameworks avoid it by staying below a certain share.

> [!NOTE]
>
> **Q. A user submits a job to the Mesos scheduler that manages the company's cluster.**
>
> **The job must run on one of a particular subset of machines that have certain software preloaded and configured.**
>
> **If all those machines are currently fully allocated to other jobs of equal priority, what will happen to the new job?** *(CMU 15-719 Sp17 Exam 1)*
>
> It **waits** until a task on those machines ends:
>
> - **filters**: its framework takes only offers of "nodes from list $L$"
> - **revocation** kills tasks only to meet SLOs, not for a job of equal priority

> [!NOTE]
>
> **Q. Modern cluster schedulers mix jobs of different priorities, such as "business critical" and "best effort".**
>
> **Higher-priority jobs get the resources they need before lower-priority ones, and when no high-priority job is pending, resources go to lower-priority jobs.**
>
> **What should the scheduler do if a high-priority job is submitted when all resources are already allocated to lower-priority jobs?** *(CMU 15-719 Sp17 Exam 1)*
>
> **Revocation**: **revoke (kill) tasks** of the lowest priority, after a **grace period** to clean up, until the new job fits.
>
> The killed tasks run again later.

> [!NOTE]
>
> **Q. Borg may preempt a task (e.g. a map task) of a job (e.g. a MapReduce application with $\boldsymbol{m}$ map tasks and $\boldsymbol{r}$ reduce tasks).**
>
> **It puts the preempted task back in the pending queue and re-executes it later.**
>
> **(a) Ben worries that preemption may waste a lot of CPU time through re-execution. Is it better for his MapReduce application to split the work into lots of tasks or into just a few?**
>
> **Lots**: **short tasks** → a preempted one loses little work.
>
> **(b) Why would preempting a MapReduce master task be a particularly bad idea?** *(MIT 6.824 2016 Exam 2)*
>
> The master assigns and tracks every task → without it the **whole job** must re-execute.

### 6.4 When Resource Offers Work

- Data analytics frameworks (MapReduce, Dryad, …) meet all three conditions:
  - work divided into **short tasks** → frameworks scale **elastically**, with **homogeneous** durations
  - data **replicated** across multiple nodes → **many preferred nodes**
- **Speedup on Mesos** vs. static partitioning: Hadoop 1.14 and 2.10, Spark 1.26, MPI **0.96**.

> [!NOTE]
>
> **Q. YARN and Mesos are cluster managers that can run several parallel programming frameworks.**
>
> **Is each kind of job a good or a bad fit for a Mesos (or YARN) cluster, and why?**
>
> **(a) Sub-second jobs**
>
> ❌: an offer, a reply and a launch take as long as the job itself.
>
> **(b) Short-running batch jobs**
>
> ✅: **resource offers work well when** frameworks **grow and shrink elastically** and **task durations are homogeneous**: **short tasks** give both.
>
> **(c) Long-running service jobs** *(CMU 15-719 Sp16 Exam 1)*
>
> ❌: **task durations** are not **homogeneous**: a service holds its resources for weeks, so they rarely free up for others.

> [!NOTE]
>
> **Q. On systems such as Mesos and YARN:**
>
> **(a) What is their purpose?**
>
> **Cluster management**: run **multiple frameworks in a single cluster**.
>
> **(b) Which benefits do they bring to the owner or operator of a cluster computer in a datacenter?**
>
> 1. **maximize utilization** → fewer machines, lower costs
> 2. **share data between frameworks**
>
> **(c) Which benefits do they bring to the user running MapReduce jobs?** *(Linköping BDA Jan 2017, Jun 2018)*
>
> **Fine-grained sharing** → **improved utilization, responsiveness, data locality** → faster jobs.

## 7. Omega

> [!NOTE]
>
> **Q. Two equal-priority schedulers work in a distributed shared-state cluster management system such as Omega.**
>
> **One of them has a job that really needs a GPU; the other has already allocated the only GPU-enabled machine to a job that could run on any machine.**
>
> **What do you expect to happen?** *(CMU 15-719 Fa13 MT)*
>
> The GPU job **waits** until the machine frees up:
>
> 1. its scheduler sees the **whole cell state**: the machine is taken
> 2. **no centralized scheduler** moves the other job, and equal priority gives no right to revoke it
> 3. the scheduler **resyncs** its copy, and **re-schedules** later
