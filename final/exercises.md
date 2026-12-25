# Exercises: the HKUST Sample Final, the 2026 Final Review, HW1–HW4, Tutorials and Related Courses' Exams

One section per paper, its questions in paper order. Related courses' papers keep only what the decks teach.

## HKUST COMP 4651 Sample Final

> [!NOTE]
>
> **Q. What is cloud computing?** *(review, 2024 review, HKUST COMP 4651 sample final)*
>
> A model for enabling **ubiquitous, convenient, on-demand network access** to a **shared pool** of configurable computing resources (networks, servers, storage, applications, and services), **rapidly provisioned and released** with **minimal management effort** or service provider interaction.
>
> **Computing as a utility**: deliver computing resources over the **Internet**, as a **metered service**:
>
> 1. **dynamic provisioning**: **pay-as-you-go**, with **no up-front commitment**
> 2. **scalability**: **"infinite" capacity**, available on demand
> 3. **elasticity**: **scale up or down** with demand

> [!NOTE]
>
> **Q. What is virtualization?** *(HKUST COMP 4651 sample final)*
>
> One computer **"looks like" multiple computers**, doing multiple jobs:
>
> - by **sharing the resources of a single machine across multiple environments**
> - for all types of resources: CPU, memory, network

> [!NOTE]
>
> **Q. Why does GFS/HDFS employ a large block?** *(review, 2024 review, HKUST COMP 4651 sample final, Linköping BDA Jan 2017, Jun 2020)*
>
> 1. **minimizes the cost of disk seeks** → pushes up the file transfer rate to the disk transfer rate:
>
>    $$
>    T_{\text{file transfer}} = T_{\text{disk transfer}} + T_{\text{disk seek}} \approx T_{\text{disk transfer}}
>    $$
>
> 2. **minimizes master involvement**: less seeking/indexing time, less metadata in its memory
> 3. Hadoop MapReduce runs **one task per block** → no millions of tiny tasks

> [!NOTE]
>
> **Q. The function of Secondary NameNode in HDFS is to**
>
> A. Serve as a backup for NameNode
>
> B. Continue the functioning of NameNode
>
> **C. Serve as a checkpoint mechanism for primary NameNode**
>
> D. Provide advanced technology as compared with primary *(HKUST COMP 4651 sample final)*
>
> - C ✅: it merges the **operation log** into a checkpoint
> - A, B ❌: it never takes over

> [!NOTE]
>
> **Q. If we increase the size of files stored in HDFS without increasing the number of files, then the memory required by NameNode**
>
> A. Decreases
>
> **B. Increases**
>
> C. Remains unchanged
>
> D. Cannot be decided *(HKUST COMP 4651 sample final)*
>
> B ✅: the master keeps **one in-memory entry per chunk**, and larger files have more blocks.

> [!NOTE]
>
> **Q. What's the output of the following code?**
>
> - **`data.txt`:**
>
> ```text
> Bob 23
> Jimmy 32
> Jason 27
> Bob 26
> Jason 75
> Jimmy 24
> Jason 45
> ```
>
> ```python
> data = sc.textFile("data.txt").map(lambda line: line.split(" "))  # ["Bob", "23"]
> data.map(lambda x: (x[0], [int(x[1]), 1])) \
>     .reduceByKey(lambda x, y: [x[0] + y[0], x[1] + y[1]]) \
>     .map(lambda x: [x[0], x[1][0] / x[1][1]]) \
>     .collect()
> ```
>
> *(HKUST COMP 4651 sample final)*
>
> | | Bob | Jimmy | Jason |
> |---|---|---|---|
> | `map` | `("Bob", [23, 1])`<br>`("Bob", [26, 1])` | `("Jimmy", [32, 1])`<br>`("Jimmy", [24, 1])` | `("Jason", [27, 1])`<br>`("Jason", [75, 1])`<br>`("Jason", [45, 1])` |
> | `reduceByKey` | `("Bob", [49, 2])` | `("Jimmy", [56, 2])` | `("Jason", [147, 3])` |
> | `map` | `["Bob", 24.5]` | `["Jimmy", 28.0]` | `["Jason", 49.0]` |
>
> `[['Bob', 24.5], ['Jimmy', 28.0], ['Jason', 49.0]]`, in any order: the average per name.
>
> > Python 2's integer `/` floors: `24`, `28`, `49`.

> [!NOTE]
>
> **Q. Write a MapReduce pseudo-code to count the occurrence of each word in a text file. What to emit? How to reduce?** *(slide question, HKUST COMP 4651 sample final)*
>
> - emit `(w, 1)` per word, reduce adds them up
>
> ```c
> Map(String docid, String text):
>     for each word w in text:
>         Emit(w, 1);
>
> Reduce(String term, Iterator<Int> values):
>     int sum = 0;
>     for each v in values:
>         sum += v;
>     Emit(term, sum)
> ```

> [!NOTE]
>
> **Q. The following code is inefficient. Explain why and how it can be fixed.**
>
> ```python
> lines = sc.textFile("ReadMe.md", 4)
> comments = lines.filter(isComment)
> print lines.count(), comments.count()
> ```
>
> *(slide question, HKUST COMP 4651 sample final)*
>
> Without `cache()`, **each action recomputes the RDD from scratch** → the 2 `count()`s read `ReadMe.md` twice.
>
> Fix: `lines.cache()` right after the line that builds it.

> [!NOTE]
>
> **Q. Complete the following WordCount code:**
>
> ```python
> text_file = sc.textFile("hdfs://...")
> # Your code goes here:
> counts =
>
> counts.saveAsTextFile("hdfs://...")
> ```
>
> *(HKUST COMP 4651 sample final, HW4, 2024 HW4)*
>
> - one entry of `text_file`: a line, `"to be or not to be"`
>
> ```python
> words = text_file.flatMap(lambda line: line.split(" "))  # word
> pairs = words.map(lambda word: (word, 1))                # (word, 1)
> counts = pairs.reduceByKey(lambda a, b: a + b)           # (word, count)
> ```

## Final Review 2026

> [!NOTE]
>
> **Q. Why virtualization?** *(review, 2024 review)*
>
> The big advantage: **consolidation improves utilization**.

> [!NOTE]
>
> **Q. Single master, multiple chunkservers.**
>
> **(a) Single master to coordinate access: keep metadata only, file data stored in chunkservers (Why?)**
>
> To **minimize master involvement**: never move data through it → no **scalability bottleneck**.
>
> **(b) Anyone can see the potential problem of this design?**
>
> - **single point of failure**: what if master goes offline?
> - **scalability bottleneck**: what if master is overloaded?
>
> **(c) Any solutions?** *(review, 2024 review, slide question, ETH Big Data Exercise 3, Twente MBD Jan 2018)*
>
> - offline → add a **shadow master**: read-only access, and the **operation log** makes the metadata persistent → the master can restart
> - overloaded → **minimize master involvement**:
>   1. **never move data through it**, use it only for metadata
>   2. **large chunks**
>   3. **chunk leases**: master delegates authority to primary replicas in data mutations
>
> The same rule in the other papers:
>
> - **Twente Jan 2018** (which aspects of GFS/HDFS are centralized): the **single master**: **metadata only** (namespaces, mappings, replica locations) and its operations, while file data is stored in **chunkservers**
> - **ETH** (why the hardware cost of HDFS grows linearly with the amount of data, why the NameNode is a single point of failure, how this is addressed):
>   - cost: **scale out**: lots of cheap, commodity PCs, each with its disks → their number, and so the cost, grows with the data
>   - the rest: (b), (c), and in HDFS with **HA** a **standby NameNode** takes over

> [!NOTE]
>
> **Q. Ideal scaling characteristics:**
>
> - **twice the data, twice the running time**
> - **twice the resources, half the running time**
>
> **Why can't we achieve this?** *(slide question, review, 2024 review, UT Arlington CSE 6331 Su12 quiz 2)*
>
> 1. synchronization requires communication
> 2. **communication kills performance**
>
> → **reduce intermediate data via local aggregation**
>
> The same rule in the other papers:
>
> - **UT Arlington** (creating and sorting $10^{10}$ long integers, 500 s to create, on 100 nodes: 100 times faster?): **less than 100 times faster**
>   1. sorting shuffles almost every number over the network: $10^{10} \times 8\ \text{B} = 80\ \text{GB}$
>   2. **barrier**: no reduce can start until map is complete

> [!NOTE]
>
> **Q. Why cluster management?** *(review, 2024 review, Linköping BDA Jan 2017, Jun 2018)*
>
> - it is **very difficult and challenging for a single framework** (application-specific) to **efficiently manage the resources** of clusters
> - the aim: run **multiple frameworks in a single cluster** to 1) **maximize utilization**, 2) **share data between frameworks**
>
> The same rule in the other papers:
>
> - **Linköping** (the purpose of systems such as Mesos and YARN, and their benefits to the cluster's operator and to a user running MapReduce jobs):
>   - operator: **maximize utilization** → fewer machines, lower costs
>   - user: **fine-grained sharing** → **improved utilization, responsiveness, data locality** → faster jobs

> [!NOTE]
>
> **Q. (a) SmartHealth Inc. has many departments that run different types of analytics applications on large patient data sets.**
>
> **These data sets contain sensitive personal information that is highly private to patients.**
>
> **On the other hand, technical consultations suggest significant cost savings if the company were to adopt the cloud model.**
>
> **Which deployment model would you recommend for SmartHealth to adopt, and why?**
>
> **Private cloud**: used **solely by an organization** → **greater control, security, and resilience**, with the benefits of **on-demand provisioning**.
>
> → it runs analytics on its private patient data **internally**, and **still saves**.
>
> **(b) What are the possible reasons that could dissuade a company from the adoption of the cloud model? Please list two reasons and explain.** *(review, 2024 review, CMU 15-719 Fa14 MT, Fa13 practice MT, UCSD DSC 102 sample MT2)*
>
> 1. **Vendor lock-in**: different cloud platforms have different **features, APIs, and ecosystems** that could **lock in the customer**.
> 2. **Privacy/security**: customers **can't be assured** that their data are **securely stored without a privacy leakage**.
>
> The same rule in the other papers:
>
> - **UCSD DSC 102** (true or false: being locked in by a cloud vendor is one of the key disadvantages of public clouds): ✅
> - **CMU 15-719 Fa13 practice MT** (HealthSolutions expects ten times more customers and considers moving its retail portal to the cloud: two advantages and two disadvantages):
>   - ➕ 1) **elasticity**: **scale up or down** with demand, 2) **pay-as-you-go**, with **no up-front commitment**
>   - ➖ the two reasons above

> [!NOTE]
>
> **Q. (a) Trap-and-emulate is a basic approach used to implement virtualization.**
>
> **(1) How does it work?**
>
> The VMM provides the guest OS a **virtual HW/SW interface** by **trapping and emulating sensitive instructions**:
>
> 1. **Trap**: the guest attempts a privileged instruction in user mode → an error → the host traps to kernel mode
> 2. **Emulate**: the VMM gains control, analyzes the error, and **emulates** the instruction's effect
> 3. **Return**: the VMM returns control to the guest in user mode
>
> **(2) How about its performance?**
>
> - **almost no overhead** for non-sensitive instructions: they execute directly on the CPU
>   - e.g. scientific simulations run as fast as on bare metal
> - **significant performance hit** for sensitive ones: **I/O or system-call intensive** applications get hit hard
>   - each traps and is emulated by the VMM, which can take **tens of native instructions**
>
> **(b) While para-virtualization generally outperforms full virtualization, the latter is still widely used in many systems.**
>
> **What is the advantage of full virtualization over paravirtualization? Explain your answer.** *(slide question, review, 2024 review, CMU 15-719 Sp17 Exam 1, CMU 15-440 2011 final)*
>
> **Ability to run unmodified OSs within guest VMs.**
>
> - para-virtualization: the guest OS is **modified** and **aware**, it runs privileged instructions through **hypercalls**
> - full virtualization: the guest OS is **unmodified** and **tricked**: it need not know it runs on a VM
>
> The same rule in the other papers:
>
> - **CMU 15-440 2011 final** (true or false: the goal of paravirtualization, e.g. Xen, is to make the guest OS completely unaware that it runs on a VM): ❌: the guest OS is **modified** and **aware**

> [!NOTE]
>
> **Q. (a) Justify if HDFS is suitable for the following cases:**
>
> **A. A data-intensive application that batch processes the dynamically generated log messages in a large web service cluster.**
>
> **B. An interactive data analytics job that responds to user queries in sub-seconds.** *(review, 2024 review, CSC 4303 sample exam, CMU 15-719 Fa13 practice MT, Fa14 practice MT2)*
>
> - A ✅: log messages are **write-once, read-many**, mutated by **appending**
>   - batch processing: **I/O bandwidth is more important than latency**
> - B ❌: HDFS emphasizes **throughput over latency**, and sub-second queries need low latency
>
> **(b) Your company uses a distributed data processing system based on Hadoop, deployed on Amazon EC2 instances with all data stored in an HDFS file system running on those same instances.**
>
> **Your colleague argues that, because HDFS maintains three replicas of each block, it is safe to use Spot instances instead of on-demand instances.**
>
> **Do you agree? Explain your answer.** *(review, 2024 review, CMU 15-719 Sp17 Exam 2)*
>
> ❌: 3-way replication assumes **independent failures**, but Amazon could take back all Spot instances **at the same time**.
>
> → every replica of a block is lost, with no time to **re-replicate** it.

> [!NOTE]
>
> **Q. (a) Assume you run a word count MapReduce program with $\boldsymbol{M}$ mappers and $\boldsymbol{R}$ reducers.**
>
> **There are $\boldsymbol{K}$ different words each occurring one or multiple times in the input file, where $\boldsymbol{K \gg R}$.**
>
> **How many output files will you get at the end of the job? And how many key-value pairs will there be in each file?**
>
> There will be **$\boldsymbol{R}$ output files**, each having **$\boldsymbol{\frac{K}{R}}$ key-value pairs**.
>
> - one pair per **distinct key**, spread by `hash(k2) mod R`
>
> **(b) Consider the Hadoop pseudo code shown below. It computes, for each key, the log average across all values associated with that key. The formula for the log average is:**
>
> $$
> \text{logAvg} = \exp\left(\frac{1}{n} \sum_{i=1}^{n} \log a_i\right)
> $$
>
> ```c
> map(string t, int r):
>     emit(string t, int r)
>
> reduce(string t, ints [r1, r2, r3, ...]):
>     float sum = 0.0;
>     int count = 0;
>     foreach int r in ints:
>         sum += log(r);
>         count++;
>     float logAvg = exp( 1/(float)count * sum );
>     emit(string t, float logAvg);
> ```
>
> **Rewrite the pseudo-code above and include a combiner to speed up the job. Make sure that both versions of the code, with and without the combiner, give the same final results.** *(review, 2024 review)*
>
> - the map emits `(log r, 1)`: a combiner takes and emits **the map output type**
>
> ```c
> map(string t, int r):
>     emit(string t, pair((float) log(r), 1))
>
> combiner(string t, pairs [p1, p2, p3, ...]):
>     float sum = 0.0; int count = 0;
>     foreach pair p in pairs:
>         sum += p._1; count += p._2;
>     emit(string t, pair(sum, count))
>
> reduce(string t, pairs [p1, p2, p3, ...]):
>     float sum = 0.0; int count = 0;
>     foreach pair p in pairs:
>         sum += p._1; count += p._2;
>     float logAvg = exp( 1/(float)count * sum );
>     emit(string t, float logAvg);
> ```
>
> > The official combiner's `count++` is wrong: it counts a pair of 2 values as 1.

> [!NOTE]
>
> **Q. (a) Spark has many benefits over MapReduce. List and explain three of them.**
>
> Any three:
>
> 1. **in-memory computing**: frequently used RDDs are cached for reuse
> 2. **rich set of operations** → easier to program
> 3. **multiple languages**: Scala, Java, Python, R
> 4. **diverse computing models**: stream analytics, machine learning, graph analytics
>
> **(b) Write down the output of the following code snippets, and justify your answer:**
>
> ```python
> odd = sc.accumulator(0)
> even = 0
>
> def count(element):
>     global even
>     if element % 2 == 0:
>         even += 1
>     else:
>         odd.add(1)
>
> sc.parallelize([1, 6, 7, 8, 3, 4, 4, 2]).foreach(count)
> print odd,even
> ```
>
> *(review, 2024 review, CMU 15-719 Sp17 Exam 1)*
>
> `3 0`
>
> - `odd`, an **accumulator**: tasks only **add** to it, **only the driver** reads it → **3** (1, 7, 3)
> - `even`, a global variable: changes at executors are **not sent to the driver** → **0**
>
> The same rule in the other papers:
>
> - **CMU** (Mike sums `data` with `rdd.foreach(increment_counter)`, which adds each `x` to a global `counter`, then prints `counter`, in client mode): it runs without exception, but the sum is wrong: it prints 0
>   - fix: `counter = sc.accumulator(0)`, `rdd.foreach(lambda x: counter.add(x))`, print `counter.value`

## HW1 (2024 HW1)

> [!NOTE]
>
> **Q. One benchmark runs on three instance types with 2 vCPUs each:**
>
> | Instance type | Memory | Clock speed | CPU test (events/s) | Memory test (MiB/s) |
> |---|---|---|---|---|
> | `t3.medium` | 4 GiB | 3.1 GHz | 1652 | 6908 |
> | `m5.large` | 8 GiB | 3.1 GHz | 1649 | 6883 |
> | `c5d.large` | 4 GiB | 3.4 GHz | 1806 | 7527 |
>
> **(a) Explain the differences in CPU and memory performance.**
>
> CPU: set by the **vCPU count** and the **clock speed**. Same vCPU count → the clock speed decides, in both tests:
>
> $$
> \frac{1806}{1652} \approx \frac{7527}{6908} \approx \frac{3.4}{3.1} \approx 1.1
> $$
>
> - `c5d.large`, compute optimized: the **fastest**
> - `t3.medium` and `m5.large`, general purpose: a **tie**
>
> **(b) Does the performance increase commensurate with resource increase?** *(HW1, 2024 HW1, 2024 EC2 measurement tutorial)*
>
> ❌: `m5.large` has twice `t3.medium`'s memory and the same scores. More of a resource helps only an app that **lacks** it.

> [!NOTE]
>
> **Q. Two instances exchange data over one TCP connection with a 416 KiB window:**
>
> | Placement | RTT | Bandwidth |
> |---|---|---|
> | same zone, same or different types | 0.2 ms | 5 Gbps |
> | two regions, N. Virginia and Oregon | 60 ms | 47 Mbps |
>
> **(a) Explain the differences in RTT and bandwidth.**
>
> Farther apart → **RTT ↑** → less **bandwidth**, whatever the instance type:
>
> $$
> \text{bandwidth} \le \frac{416\ \text{KiB}}{60\ \text{ms}} \approx 57\ \text{Mbps}
> $$
>
> **(b) Is network performance consistent over time (e.g., time of day, different pairs of instances, etc.)?**
>
> ❌: **never guaranteed**, since tenants share the HW → it varies with their load.
>
> **(c) Give one service-level property that course projects assumed EC2 provides but that is not guaranteed.** *(HW1, 2024 HW1, 2024 EC2 measurement tutorial, CMU 15-719 Sp17 Exam 2)*
>
> **Performance**: **never guaranteed**, since tenants share the HW.

## HW2 (2024 HW2)

> [!NOTE]
>
> **Q. `kubectl get svc` shows two Services of one app:**
>
> ```text
> NAME    TYPE        CLUSTER-IP     PORT(S)
> rng     ClusterIP   10.96.41.7     80/TCP
> webui   NodePort    10.96.122.34   80:30163/TCP
> ```
>
> **(a) From where can we access each one?**
>
> - `rng`, **ClusterIP**: **only from within the cluster**, at `10.96.41.7:80`
> - `webui`, **NodePort**: also from outside, at **every node's IP** and port 30163
>
> **(b) Is port 80 in different Services the same?**
>
> ❌: each Service is **durable**, with its own static cluster IP.
>
> **(c) What does `kubectl port-forward` do?**
>
> Tunnels a **local port** to a pod, so your machine reaches even a ClusterIP Service.
>
> **(d) Prometheus's UI opens by forwarding a local port to port 9090 of its pod, or to port 80 of its Service. Why the difference?** *(HW2, 2024 HW2, 2024 Kubernetes lab 1, 2024 Kubernetes lab 2)*
>
> A **Service** has its own port, 80, forwarded to the port where its pods' containers listen, 9090.

> [!NOTE]
>
> **Q. In DockerCoins, each `worker` pod makes one hash per loop: sleep 0.1 s, call `rng` (0.1 s), call `hasher` (0.1 s). `hasher` serves requests concurrently, `rng` one at a time.**
>
> | `worker` pods | 1 | 2 | 3 | 4 | 5 | 10 |
> |---|---|---|---|---|---|---|
> | hashes/s | 3.27 | 6.40 | 9.46 | 9.75 | 9.76 | 9.73 |
>
> **With 10 workers, and a CPU request of 200m per pod:**
>
> | Service | Latency | CPU use |
> |---|---|---|
> | `rng` | 748 ms | 12m |
> | `hasher` | 1.4 ms | 11m |
>
> **(a) What is the speedup when you have 10x workers, and why not 10x?**
>
> $$
> \text{speedup} = \frac{9.73}{3.27} \approx 3
> $$
>
> - 1 worker: $\frac{1}{0.1 + 0.1 + 0.1} \approx 3.3$ hashes/s
> - `rng`, the **bottleneck**: at most $\frac{1}{0.1} = 10$ hashes/s
>
> **(b) Which service is the bottleneck?**
>
> **`rng`**: more load only **waits** there: its latency is 748 ms, `hasher`'s 1.4 ms.
>
> **(c) Is the high latency caused by the service being CPU-bound?**
>
> ❌: its CPU use is flat, 12m, 6% of its CPU request. Its requests **wait**.
>
> **(d) Does scaling it on CPU utilization make sense? If not, what alternative metric could we use?** *(HW2, DockerCoins tutorial, 2024 HW2)*
>
> ❌: its CPU use stays flat, however many requests wait. Scale on:
>
> 1. request **latency**
> 2. **requests/s per pod**
> 3. **queue length**

## HW3 (2024 HW3)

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

## HW4 (2024 HW4)

> [!NOTE]
>
> **Q. A PageRank job runs on two workers, and one Worker process is killed halfway. Explain the changes.** *(HW4, 2024 HW4)*
>
> 1. its running tasks, cached partitions and shuffle files are lost
> 2. the DAG scheduler **resubmits failed stages**: **replay the lineage** to recompute lost partitions
> 3. **same result, but slower**: work is redone, by one worker

> [!NOTE]
>
> **Q. PageRank keeps two collections, (pageID, linkList) and (pageID, rank):**
>
> - **initialize every rank to 1.0**
> - **in each iteration, page $\boldsymbol{x}$ sends $\boldsymbol{\frac{\textbf{rank}(x)}{\textbf{numNeighbors}(x)}}$ to each page it links to**
> - **then set each page's rank to $\boldsymbol{0.15 + 0.85 \times}$ (contributions received)**
>
> **(a) Implement it with RDDs for a fixed number of iterations on `links = sc.parallelize([(1, 2), (1, 4), (2, 1), (2, 3), (3, 2)])`, where 1 to 4 are page IDs.**
>
> - one entry of `links`: `(page, neighbor)`
>
> ```python
> links = links.groupByKey()                             # (page, neighbors)
> links.cache()                                          # used in every round
> ranks = links.mapValues(lambda v: 1.0)                 # (page, rank)
>
> def contrib(x):
>     page, (neighbors, rank) = x
>     return [(n, rank / len(neighbors)) for n in neighbors]
>
> for i in range(10):
>     both = links.join(ranks)                           # (page, (neighbors, rank))
>     contribs = both.flatMap(contrib)                   # (neighbor, contribution)
>     sums = contribs.reduceByKey(lambda a, b: a + b)    # (page, sum)
>     ranks = sums.mapValues(lambda s: 0.15 + 0.85 * s)  # (page, rank)
>
> ranks.collect()
> # [(1, 0.4915), (2, 0.7568), (3, 0.4915), (4, 0.3523)]
> ```
>
> - page 4 has no out-links: not in `links`, so the `join` drops it
>
> **(b) Where might we have placed `persist()`?** *(slide question, HW4, 2024 HW4, ETH Big Data Exercise 9)*
>
> On `links`: it is **used more than once**, in every round of the loop.
>
> - `cache()` is `persist()` with the default storage level

> [!NOTE]
>
> **Q. PageRank joins `links` with `ranks` in every iteration. Add appropriate custom RDD partitioning, and explain the changes it brings.** *(HW4, 2024 HW4)*
>
> - one entry of `edges`: `(page, neighbor)`
>
> ```python
> hashed = edges.partitionBy(8)                       # (page, neighbor), hashed by page
> links = hashed.groupByKey()                         # (page, neighbors), hashed alike
> links.cache()                                       # used in every round
> sums = contribs.reduceByKey(lambda a, b: a + b, 8)  # (page, sum), hashed alike
> ```
>
> - **co-partitioning** → the `join` **avoids the shuffle**
> - `reduceByKey` still shuffles
> - one task for each partition → more partitions, **more parallelism**

## Tutorials and Labs

> [!NOTE]
>
> **Q. What are security groups used for?** *(EC2 tutorial, 2024 EC2 tutorial)*
>
> A **virtual firewall** of an instance: rules allow traffic by protocol, port and address, the rest is blocked.

> [!NOTE]
>
> **Q. The Deployment `pingpong` runs 8 pods.**
>
> **(a) What happens if pods disappear, e.g. by `kubectl delete pod`?**
>
> Its **ReplicaSet** **always ensures the desired number of pods are running** → new pods, with new names, at once.
>
> **(b) What if we tried to scale its ReplicaSet?** *(2024 Kubernetes lab 1)*
>
> The **Deployment** manages pods **via ReplicaSets** → it scales the ReplicaSet back.

> [!NOTE]
>
> **Q. A Deployment's YAML file says `replicas: 1`. We scale it to 10 with `kubectl scale`, then set a new image version in the file and run `kubectl apply`.**
>
> **We're left with 1 pod, why?** *(2024 Kubernetes lab 2)*
>
> `kubectl apply` makes the file the **desired state**, `replicas: 1` included, and the **kube-controller-manager** steers the cluster toward it.

> [!NOTE]
>
> **Q. A Deployment with 1 replica and the default limits of 25% is updated to a non-existent image. What happens to the rollout? Is the app dead?** *(2024 Kubernetes lab 2)*
>
> $$
> \text{maxUnavailable} = \lfloor 0.25 \times 1 \rfloor = 0 \qquad \text{maxSurge} = \lceil 0.25 \times 1 \rceil = 1
> $$
>
> - the 1 extra pod can't pull its image → **the rollout is stuck**
> - 0 pods may be unavailable → the old pod stays → **the app is not dead**

> [!NOTE]
>
> **Q. Write the rollout parameters of a Deployment that should:**
>
> - **be conservative on availability (always have desired number of available workers)**
> - **go slow on rollout speed (update only one pod at a time)**
> - **give some time to our workers to "warm up" before starting more** *(2024 Kubernetes lab 2)*
>
> ```yaml
> spec:
>     minReadySeconds: 10           # warm up for 10 s
>     strategy:
>         rollingUpdate:
>             maxUnavailable: 0     # never below the desired number
>             maxSurge: 1           # one extra pod at a time
> ```

> [!NOTE]
>
> **Q. An HPA keeps `rng` between 1 and 10 pods, with `averageUtilization: 5` for CPU. What does the 5 mean, and what does the HPA do at 6 pods and 7%?** *(DockerCoins tutorial)*
>
> The target: an average CPU use of **5% of the CPU request**. At 7% it scales out:
>
> $$
> \left\lceil 6 \times \frac{7}{5} \right\rceil = 9\ \text{pods}
> $$

## CMU 15-719 Practice Midterm Fall 2013

> [!NOTE]
>
> **Q. A Hadoop job runs over a 1 TB file on HDFS with the default block size; Hadoop uses default settings on a cluster of 1 master node and 1K data nodes.**
>
> **(a) Explain the flow of data (where it is read from and written to) in each step of the map and reduce phases.**
>
> 1. **map**, one task per input split: **HDFS** → **memory buffer**
> 2. **spill**: one partition per reducer, **sorted** by key, **combined** → **local disk**
> 3. **shuffle**: each reducer fetches its partition from every mapper, over the **network**
> 4. **reduce**: merged and sorted by key, reduced → **HDFS**, all replicas
>
> **(b) Which data does each reducer process, and how is that decided?**
>
> All pairs of its **partition**, decided by the **partitioner**: by default `hash(k2) mod R`.
>
> **(c) Do all reduce tasks process the same amount of data? Give an example.** *(CMU 15-719 Fa13 practice MT, Sp16 Exam 1, Sp17 Exam 1)*
>
> ❌: **all values with the same key are sent to the same reducer**, and a hot key has far more, e.g. "the" in word count.
>
> The same rule in the other papers:
>
> - **Sp17** (how each mapper prepares its intermediate data, memory buffer or file): steps 1–2, the spills merged into one file
> - **Sp16** (the stages, and how their computation or I/O affects a large job's performance):
>   1. map reads the **local disk**, else the network
>   2. spill: less data with a combiner
>   3. shuffle: the bottleneck, **communication kills performance**
>   4. reduce: **barrier**, waits for the last map

> [!NOTE]
>
> **Q. A client submits a job to MapReduce on a three-node cluster: one master, two workers.**
>
> **(i) Describe the scheduling process for a single job and a single task.**
>
> 1. the client submits the job to the master
> 2. the master **assigns workers to map and reduce tasks**
>    - **moves processes to data**: a map task to the worker holding its split
> 3. the worker runs the task and reports its status by **heartbeat**
>
> **(ii) How is a worker failure detected and recovered from?** *(CMU 15-719 Fa13 practice MT, Fa14 MT)*
>
> 1. detect the failed worker by **heartbeat**: none arrives before a timeout
> 2. **reschedule its tasks** on other machines:
>    - in-progress ones, and **completed maps**: their output was on its **local disk**
>    - not completed reduces: their output is in HDFS
>
> The same rule in the other papers:
>
> - **Fa14** (the process running a map task crashes): its worker reports the failure in its next **heartbeat** → the master **reschedules the task**, which reads its split from HDFS again
> - **Fa14** (the hardware of a worker node fails): (ii)

> [!NOTE]
>
> **Q. Xen is said to feature para-virtualization. How does it work?**
>
> **State two reasons why it performs so much better in execution time than the full virtualization of its competitors at the time.** *(CMU 15-719 Fa13 practice MT, UT Austin CS 395T Fa10 MT)*
>
> The guest OS is **modified** and **aware**: it runs privileged instructions through **hypercalls**.
>
> 1. **no binary translation**, and one hypercall can **batch** many updates
> 2. **no HW emulation**

## CMU 15-719 Midterm Fall 2013

> [!NOTE]
>
> **Q. Why do hybrid clouds make more sense in an IaaS model than in a SaaS model?** *(CMU 15-719 Fa13 MT)*
>
> - **Hybrid cloud**: **applications and data flow across clouds**.
> - **IaaS**: **full control** of OS, storage, applications → the same ones run in both clouds.
> - **SaaS**: **simply use it through the Internet** → nothing to run in your private cloud.

> [!NOTE]
>
> **Q. When assigning keys to the nodes of a key-value store cluster, what important property does consistent hashing provide compared with the traditional $\boldsymbol{\textbf{hash}(\textbf{key}) \bmod n}$ mapping, for $\boldsymbol{n}$ nodes?**
>
> **Explain informally how it works.** *(CMU 15-719 Fa13 MT, Fa14 practice MT2, KTH ID2221 review 1, CMU 15-440 Fa16 MT2, Linköping BDA Jun 2020)*
>
> **Property**: adding or deleting a node moves **only part of the data**, where hash mod $n$ remaps most objects.
>
> 1. every node and every data item (by the hash of its key) gets a point on a **ring**
> 2. an item goes to the **first node at or after** its point, wrapping past the largest node to the smallest
>
> The same rule in the other papers:
>
> - **CMU 15-440 Fa16** (better when failures occur): a failed node moves only its own items, to the next node
> - **CMU 15-440 Fa16** (better when nodes have different views of which servers are available): views differing by one node disagree **only on part of the data**

> [!NOTE]
>
> **Q. In a course project, two MapReduce jobs process Wikipedia page-view logs: the first prepares the input and partially aggregates page views; the second computes, per article, a time series and the total of page views.**
>
> **(1) Could one job (one map phase and one reduce phase) produce the second job's output? If not, why; if so, describe the output of each map task and what each reduce task does.**
>
> ✅:
>
> - **map**: filter and sanitize each log line, emit `(article, (date, views))`
> - **reduce**: one call per article → sort its `(date, views)` by date for the time series, sum them for the total
>
> **(2) Without Hive, how would you count the unique articles that start with each letter of the alphabet?**
>
> **Input lines are pre-sanitized `<article name>, <hourly pageviews>` in English. Write pseudo-code for map and reduce; if you need several jobs, explain why.** *(CMU 15-719 Fa13 MT)*
>
> **Two jobs**: removing duplicates needs the article as the key, counting needs the letter.
>
> ```python
> # job 1: each article once
> def map1(line):                  # "<article name>, <hourly pageviews>"
>     name, views = line.split(", ")
>     emit(name, None)
>
> def reduce1(name, values):       # one call per article
>     emit(name, None)
>
> # job 2: count per first letter
> def map2(name, _):
>     emit(name[0], 1)
>
> def reduce2(letter, ones):
>     emit(letter, sum(ones))
> ```
>
> One job also works: map emits `(name[0], name)`, and each reduce call counts the distinct names in a set.

## CMU 15-719 Midterm 2 Fall 2013

> [!NOTE]
>
> **Q. List and justify two security threats that are specific to the cloud.** *(CMU 15-719 Fa13 MT2, Fa14 MT2)*
>
> 1. **Security**: a **co-located tenant**, whose VM runs on the same physical machine, gets my data.
> 2. **Privacy**: the **provider** looks at my data, or gives it to the government or other parties.
>
> The same rule in the other papers:
>
> - **Fa14 MT2** (a web service in the cloud, the provider not malicious): the attacks left are a **co-located tenant** and an **intruder/attacker** → dedicated VMs on known hardware remove the first.

## CMU 15-719 Midterm Fall 2014

> [!NOTE]
>
> **Q. Give two advantages of cloud computing that prompted the Obama for America campaign to adopt the cloud model.** *(CMU 15-719 Fa14 MT)*
>
> 1. **Elasticity**: **scale up or down** with demand → up for the debates and election night, down after them.
> 2. **Dynamic provisioning**: **pay-as-you-go**, with **no up-front commitment** → no servers left useless after the election.

> [!NOTE]
>
> **Q. (a) What is the difference between containers, full virtualization and para-virtualization?**
>
> | | Full virtualization | Para-virtualization | Containers |
> |---|---|---|---|
> | **Guest OS** | **unmodified** | **modified** and **aware** | none: they **share OS** |
> | **Privileged instructions** | **binary translation** | **hypercalls** | system calls to the host OS |
> | **Overhead** | highest | lower | **lowest** |
>
> **(b) Which of the three provides the most isolation and independence for a customer's virtual machine?** *(CMU 15-719 Fa14 MT, Fa13 practice MT)*
>
> **Full virtualization**: the guest OS is **unmodified** and runs on emulated HW, independent of the host.
>
> - para-virtualization: the guest OS is **modified** to work with the hypervisor
> - containers **share OS** with the host
>
> The same rule in the other papers:
>
> - **Fa13 practice MT** (an alternative to VMware/Xen-style virtualization: how it differs, why it might have advantages): containers are **isolated**, but **share OS** → 1) significantly **faster deployment**, 2) much **less overhead**, 3) **easier migration**, 4) **faster restart**

> [!NOTE]
>
> **Q. A CPU-intensive web application runs on AWS `m3.large` instances with autoscaling. Every request costs about the same CPU, and one `m3.large` handles 500 requests per second.**
>
> **A plot of the load over 60 minutes (y-axis 0 to 3500 requests/s) repeats every hour: most of the time above 1000 and below 1500 requests/s, with alternating low and high periods.**
>
> **AWS bills every started minute in full, and always has idle instances.** *(CMU 15-719 Fa14 MT)*
>
> **(1) How many instances do you start with?**
>
> $$
> \left\lceil \frac{1500\ \text{requests/s}}{500\ \text{requests/s}} \right\rceil = \boldsymbol{3}
> $$
>
> **(2) After a load change, how long do you wait before scaling up?**
>
> **As little as possible**: **underprovisioning** → demand **not served**, then users leave.
>
> **(3) Before scaling down?**
>
> **Longer**: **provisioning for peak load** → only **unused resources**, while scaling too often wastes started minutes.

## CMU 15-719 Exam 1 Spring 2016

> [!NOTE]
>
> **Q. The lecturer's claim: to experience elastic cloud computing there must be (1) many users, (2) each with small computing needs, (3) with unrelated and different workloads.** *(CMU 15-719 Sp16 Exam 1, Sp17 Exam 1)*
>
> **(a) Why are these three features needed?**
>
> A user can **scale up** only if the **pooled** resources have spare capacity:
>
> 1. **many users** → a large pool
> 2. **small needs** → one user's growth is small next to the pool
> 3. **unrelated workloads** → **statistical multiplexing**: users peak at different times → **fewer servers than the sum of their peaks**
>
> **(b) Give a usage scenario that does not enjoy elasticity, say which feature it violates and why.**
>
> **Netflix** violates "small": no provider keeps spare capacity for ten times its growth → capacity is planned ahead by contract.
>
> The same rule in the other papers:
>
> - **Sp17 Exam 1** ("cloud computing was invented for Cyber Monday and Singles' Day"):
>   - false: **statistical multiplexing** needs users who peak at different times, but all shops peak on the **same day**
>   - true: **provisioning for peak load** → **unused resources** the rest of the year → the shop rents them out, as Amazon did

> [!NOTE]
>
> **Q. Spark is an in-memory implementation of MapReduce. For each application type, say whether Spark or Hadoop MapReduce suits it better, and why:**
>
> **(a) a non-iterative job**
>
> **Spark**: a **rich set of operations**, and it **pipelines** operations within a stage.
>
> **(b) an iterative machine-learning (ML) job**
>
> **Spark**: **in-memory computing**: frequently used RDDs are cached for reuse.
>
> **(c) an iterative ML job on a cluster that suffers frequent failures**
>
> **Hadoop**: its data has **replication** in HDFS, so only the failed tasks rerun, while Spark **replays the lineage** at every failure.
>
> **(d) an iterative ML job whose data set is larger than the aggregate memory of the cluster's nodes** *(CMU 15-719 Sp16 Exam 1, slide question)*
>
> **Spark**: **cache in part**, **spill** the remaining partitions **to disk**.
>
> - an RDD spills only with `rdd.persist(StorageLevel.MEMORY_AND_DISK)`
>
> > The key says Spark often fails to run here.
> > With `cache()` alone, an RDD recomputes what doesn't fit, in every iteration.
>
> The same rule in the other papers:
>
> - **slide question** (the RDDs are too large to be cached in memory?): **cache in part**, **spill** the remaining partitions **to disk**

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
> **Q. Which property of full virtualization is protected by preventing a guest OS from directly executing privileged instructions that:**
>
> **(a) modify privileged state?**
>
> **Safety** (isolation): the host is protected from VMs, and VMs from each other.
>
> **(b) read true values from privileged state?** *(CMU 15-719 Sp16 Exam 1)*
>
> **Fidelity**: the VMM provides an interface **identical to the host**, and the true values would show the guest it runs in a VM.

> [!NOTE]
>
> **Q. Why may para-virtualization perform better than hardware virtualization for an application that makes heavy use of system calls to manage a complex external device?** *(CMU 15-719 Sp16 Exam 1)*
>
> - **HW-assisted**: the guest's ordinary driver makes a **VM exit** per device access.
> - **Para-virtualization**: one **hypercall** can **batch** the whole request.

## CMU 15-719 Exam 1 Spring 2017

> [!NOTE]
>
> **Q. Kayvon Inc., a startup, is asked by a city to record near misses and accidents at busy intersections 24 hours a day, 365 days a year.**
>
> **Cameras and dedicated computers at each intersection capture 20 frames per second, denature the video for privacy and detect the interesting cases locally, because bandwidth to the cloud is limited; only the data of interesting cases goes to the cloud for storage and possible further analysis.** *(CMU 15-719 Sp17 Exam 1, Sp16 Exam 1, Fa13 MT)*
>
> **(i) For each cloud benefit, say whether it matters to the company and why: VM elasticity; no upfront cost; reduced IT maintenance.**
>
> - **VM elasticity** ❌: the cloud only stores and analyzes uploads, a slowly growing load with no peaks to scale up for.
> - **No upfront cost** ✅: **pay-as-you-go**, with **no up-front commitment** → a startup's money goes into its product.
> - **Reduced IT maintenance** ✅: **access to complex infrastructure** without internal resources.
>
> **(ii) The company grows to cover 75% of the world's big cities. Should it build its own private cloud?**
>
> ✅: a **steady** load ($\text{Util} \approx 1$) → own datacenter, and with that many servers the **economy of scale** too.
>
> The same rule in the other papers:
>
> - **Sp16 Exam 1** (an oil and gas company runs simulations on thousands of nodes for months, in almost all time zones: move to the public cloud?): ❌: a **steady** load → own datacenter.
> - **Fa13 MT** (a company with about 100 busy servers and a stable set of customers: the one question to ask its CEO): "Is your load **peaky**, or will it become so?"

> [!NOTE]
>
> **Q. Explain why Spark is considered "in-memory" compared with Hadoop.** *(CMU 15-719 Sp17 Exam 1, Linköping BDA Jun 2018)*
>
> - Hadoop jobs share data only through **stable storage** → **disk I/O is way too slow**
> - Spark stores intermediate results **in memory** as RDDs → **10–100 times faster than network/disk**
>
> The same rule in the other papers:
>
> - **Linköping** (why Spark suits many machine-learning algorithms better than MapReduce): machine learning is **iterative**: every iteration reads the same data, kept in memory

> [!NOTE]
>
> **Q. Spark keeps track of the lineage of each RDD. What is the lineage information used for?** *(CMU 15-719 Sp17 Exam 1, slide question)*
>
> - **recompute lost partitions** on failure, with **no cost if nothing fails**
> - **lazy** transformations: only a recipe until an action, and the lineage is the recipe
>
> The same rule in the other papers:
>
> - **slide question** (does replaying the lineage work for any transformations, e.g. deterministic, randomized?): ❌: only for **deterministic** transformations, a randomized one gives different data

> [!NOTE]
>
> **Q. A MapReduce job is split into many tasks run by workers.**
>
> **Even with identical machines and tasks, a few tasks take much longer than the rest, and a map or reduce stage cannot complete until all its tasks do.**
>
> **Describe a technique that both Google's MapReduce and Hadoop use against this, and explain why it is safe and effective.** *(CMU 15-719 Sp17 Exam 1, Sp17 Exam 2, KTH ID2221 review 2)*
>
> **Backup tasks**: when done with most tasks, reschedule any remaining executing tasks, the first copy to finish wins.
>
> - **safe**: functions are 1) **deterministic**, 2) with **no side effects** → every copy emits the same output
> - **effective**: it fixes flaky hardware, and few tasks remain → little extra work
>
> The same rule in the other papers:
>
> - **Sp17 Exam 2** (one cause of slow tasks that speculative replication fixes, one it does not):
>   - fixes **flaky hardware**: the copy runs on another machine
>   - not **poor partitioning**: the copy gets the same data
> - **KTH** (the problem with a skewed key distribution): **all values with the same key are sent to the same reducer** → a hot key makes its reducer a **straggler**
>   - **backup tasks** can't fix poor partitioning
>   - a **combiner** shrinks the hot key's pairs, a custom **partitioner** spreads the keys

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
> **Q. Kevin's Spark driver works on an RDD of key-value pairs.**
>
> **To keep every partition small, he repartitions the RDD by key with `partitionBy`, but some partitions always hold a huge number of records, however many partitions he asks for.**
>
> **Give one possible reason and explain.** *(CMU 15-719 Sp17 Exam 1)*
>
> **Skewed keys**: equal keys must meet in **one partition** → a key with a huge number of records makes one huge partition, whatever the number of partitions.

## CSC 4303 Sample Exam

> [!NOTE]
>
> **Q. Assume that our university has built a HDFS cluster with 5,000 machines, and for each machine, the monthly failure rate is 1%.**
>
> **Suppose a large file consisting of 1000 HDFS blocks is stored in the cluster.**
>
> **What is the probability that the file can survive machine failures throughout the entire month? Please justify your calculation.**
>
> **(Note: for simplicity, you can assume that no two file blocks are placed on the same machine.)** *(CSC 4303 sample exam)*
>
> 1. each block has 3 replicas → the file spans 3000 machines
> 2. a block is lost only if all 3 replicas are lost
>
> $$
> \Pr[\text{file survives}] = (1 - 0.01^3)^{1000} = 0.999999^{1000} \approx 0.999 \approx 1
> $$

## CMU 15-440 Final 2011

> [!NOTE]
>
> **Q. Services like EC2 give users virtual machines instead of physical machines.**
>
> **(a) Explain three major benefits of this to the provider.**
>
> 1. **consolidation**: one service per VM, many VMs per host → **improves utilization**
> 2. **highly elastic**: launching new VMs is **cheap and fast**
> 3. **overcommit**: virtual resources **can exceed** physical ones
>
> **(b) What is the principal potential drawback of VMs, and why?** *(CMU 15-440 2011 final, CMU 15-719 Fa13 MT)*
>
> **Performance**: a guest's privileged instruction traps to the hypervisor: a **VM exit**.
>
> → **I/O intensive** applications get hit hard.

## MIT 6.824 Exam 1 2020

> [!NOTE]
>
> **Q. Find the maximum of a very long list of numbers, split over 100 files in GFS with one number per line. The output must be a single number.**
>
> **Design the map and reduce functions: what does each do, and how many times does MapReduce call your reduce function in one execution?** *(MIT 6.824 2020 Exam 1)*
>
> - map emits its file's maximum, always under the same key `""`
> - reduce takes the maximum of those: one `reduce()` call per **distinct key** → called **once**
>
> ```c
> Map(String file, String text):
>     Emit("", max of the numbers in text);
>
> Reduce(String key, Iterator<Int> values):
>     Emit(key, max of values);
> ```

## MIT 6.5840 Exam 1 2023

> [!NOTE]
>
> **Q. The map phase of a small job produces six intermediate pairs: `a/1`, `c/2`, `b/3`, `c/4`, `b/5`, `b/6`.**
>
> **$\boldsymbol{R = 2}$, with reduce tasks numbered 0 and 1, and two single-core workers are available for reduces.**
>
> **A worker takes one second per intermediate pair, so one worker alone would need six seconds.**
>
> **Pick the hash function that makes the reduce phase shortest in wall-clock time for this data:**
>
> A. a → 0, b → 0, c → 0
>
> B. a → 0, b → 0, c → 1
>
> **C. a → 0, b → 1, c → 0**
>
> D. a → 0, b → 1, c → 1
>
> E. all of the above take the same time *(MIT 6.5840 2023 Exam 1, 2025 Exam 1, CMU 15-440 Fa16 MT2)*
>
> Pairs per key: a 1, b 3, c 2. The phase lasts as long as the busier task:
>
> | | Task 0 | Task 1 | Wall-clock |
> |:---:|---|---|:---:|
> | A | **a** 1<br>**b** 3<br>**c** 2 | none | 6 s |
> | B | **a** 1<br>**b** 3 | **c** 2 | 4 s |
> | **C** | **a** 1<br>**c** 2 | **b** 3 | **3 s** |
> | D | **a** 1 | **b** 3<br>**c** 2 | 5 s |
>
> C ✅: 3 pairs per task → both workers finish together.
>
> The same rule in the other papers:
>
> - **MIT 2025** (word count, 10 workers, $M = 20$, $R = 40$, `hash(key)` always returns 1): **10 times the wall-clock time** of the reduce phase: one worker does all the reduce work, which 10 shared
>   - correct output: **all values with the same key are sent to the same reducer**
>   - the same total CPU time, and the job completes
> - **CMU 15-440** (✅/❌: each of $R$ reducers handles $\frac{1}{R}$ of the intermediate pairs by default): ✅: `hash(k2) mod R` gives each $\frac{1}{R}$ of the keys, so of the pairs only on average: a hot key overloads its reducer

## Tartu Cloud Computing Model Paper 2022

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

## ETH Zurich Big Data Exercise 3

> [!NOTE]
>
> **Q. How does HDFS achieve:**
>
> **(1) scalability?**
>
> - **scale out**: I/O bandwidth proportional to the # of machines
> - **minimize master involvement**: never move data through it
>
> **(2) durability?**
>
> - **3-way replication** across racks
> - no **heartbeat** → the master **re-replicates** the chunkserver's chunks elsewhere
>
> **(3) high sequential read/write performance?** *(ETH Big Data Exercise 3, CMU 15-719 Sp17 Exam 1)*
>
> - **large chunks** minimize the cost of disk seeks
> - **scale out**: a file's blocks are read and written on many DataNodes in parallel

> [!NOTE]
>
> **Q. Block size 128 MB, replication factor 3, 1 GB = $\boldsymbol{10^3}$ MB, 1 TB = $\boldsymbol{10^3}$ GB.**
>
> **(1) A client uploads a 1 GB file: how many blocks, how many block replicas, how much raw disk space in total?**
>
> $$
> \left\lceil \frac{1000\ \text{MB}}{128\ \text{MB}} \right\rceil = 8\ \text{blocks} \qquad 8 \times 3 = 24\ \text{replicas} \qquad 3 \times 1\ \text{GB} = 3\ \text{GB}
> $$
>
> **(2) Give the number of blocks, disk space per replica and total disk space for files of 1 KB, 128 MB, 129 MB and 1 TB (a partly filled block occupies only the space of its data).**
>
> | File | Blocks | Disk per replica | Total disk |
> |---|:---:|---|---|
> | 1 KB | 1 | 1 KB | 3 KB |
> | 128 MB | 1 | 128 MB | 384 MB |
> | 129 MB | 2 | 128 MB + 1 MB | 387 MB |
> | 1 TB | 7813 | $7812 \times 128\ \text{MB} + 64\ \text{MB}$ | 3 TB |
>
> **(3) The NameNode keeps one in-memory entry of about 150 bytes per block (ignore files, directories and replica locations).**
>
> **(a) How much memory for 1 TB of data with 128 MB blocks, and with 4 kB blocks?**
>
> $$
> \begin{aligned}
> 128\ \text{MB blocks:}\quad & 7813 \times 150\ \text{B} \approx 1.17\ \text{MB}\\
> 4\ \text{kB blocks:}\quad & \frac{10^{12}\ \text{B}}{4 \times 10^{3}\ \text{B}} \times 150\ \text{B} = 37.5\ \text{GB}
> \end{aligned}
> $$
>
> **(b) What does this say about the block size?**
>
> **Large chunks** → less metadata in its memory.
>
> **(4) A disk reads 100 MB/s. How long does it take to scan 1 TB from one disk, and from 100 DataNodes each reading its share in parallel (ignore the network)?**
>
> **Which design goal does this illustrate?** *(ETH Big Data Exercise 3)*
>
> $$
> \begin{aligned}
> \text{one disk:}\quad & \frac{10^{6}\ \text{MB}}{100\ \text{MB/s}} = 10^{4}\ \text{s} \approx 2.8\ \text{h}\\
> \text{100 nodes:}\quad & \frac{79 \times 128\ \text{MB}}{100\ \text{MB/s}} \approx 101\ \text{s}
> \end{aligned}
> $$
>
> The busiest node reads $\left\lceil \frac{7813}{100} \right\rceil = 79$ blocks → about 100 times faster: **scale out**.

> [!NOTE]
>
> **Q. (1) Give the main sequence of events when a client writes a file to HDFS.**
>
> For each block:
>
> 1. client → NameNode: (file name, block index)
> 2. NameNode → client: replica locations
> 3. the client pushes the data as a **pipeline**: client → DataNode → DataNode → DataNode
> 4. the DataNodes write the block and respond back to the client
>
> **(2) Give the main sequence of events when it reads one.**
>
> 1. client → NameNode: (file name, block index)
> 2. NameNode → client: replica locations
> 3. client → **closest** replica: (block, byte range)
> 4. DataNode → client: block data
>
> **(3) Why does the client write data directly to the DataNodes instead of through the NameNode?** *(ETH Big Data Exercise 3, KTH ID2221 review 1)*
>
> **Minimize master involvement**: never move data through it → no **scalability bottleneck**.
>
> The same rule in the other papers:
>
> - **KTH ID2221** (the role of the primary):
>   - reads: none, any replica serves them
>   - writes: the master delegates authority to it by **chunk leases**, and it determines the serial order

> [!NOTE]
>
> **Q. A cluster has 3 racks of 3 DataNodes each, block size 100 MB.**
>
> **The client connects from outside the datacenter: no DataNode is privileged.**
>
> **(1) The client uploads a 150 MB file: give a possible placement under the default replica policy; how many replicas per block, and where?**
>
> 2 blocks, 100 MB and 50 MB, **3 replicas each**:
>
> 1. one on the local node: here a random one, since no node is local
> 2. two on two nodes of the same remote rack
>
> E.g. with racks of Nodes 1–3, 4–6, 7–9: block 1 on Nodes 1, 4, 5, block 2 on Nodes 8, 2, 3.
>
> **(2) Is there a policy with the same number of replicas that improves a block's expected availability, and what is its drawback?**
>
> ✅: the 3 replicas on **3 different racks** → a rack failure takes out only one: less correlated failure.
>
> - ➖ slower writes: the pipeline crosses racks twice instead of once
>
> **(3) A block is stored on Nodes 3, 4 and 5, and a task on Node 6 must process it; Nodes 4, 5 and 6 share a rack. Which replica does Node 6 read?** *(ETH Big Data Exercise 3)*
>
> **Node 4 or 5**: a read goes to the **closest** replica, at distance 2, where Node 3 is at 4.

> [!NOTE]
>
> **Q. How to choose the "closest" block?** *(slide question, ETH Big Data Exercise 3)*
>
> By ==**distance**==, the edges between two nodes, `/d1/r1/n1` being node `n1` on rack `r1` in datacenter `d1`:
>
> | Distance | From `/d1/r1/n1` to | Case |
> |:---:|---|---|
> | 0 | `/d1/r1/n1` | **process on the same node** |
> | 2 | `/d1/r1/n2` | **different nodes on the same rack** |
> | 4 | `/d1/r2/n3` | **nodes on different racks in the same datacenter** |
> | 6 | `/d2/r3/n4` | **nodes in different datacenters** |

## ETH Zurich Big Data Exercise 7

> [!NOTE]
>
> **Q. For each map/reduce pair, can the reduce function also be used as the combine function? Justify.**
>
> - **(1) Key is the constant 1, value is an integer:**
>
> ```python
> function map(key, value):
>     emit(1, value)
>
> function reduce(key, values[]):
>     emit(1, sum(values))
> ```
>
> ✅: takes and emits **the map output type**, and sum is **commutative and associative**.
>
> - **(2) Key is the constant 1, value is an integer:**
>
> ```python
> function map(key, value):
>     emit(1, value)
>
> function reduce(key, values[]):
>     emit(1, sort(values)[0])
> ```
>
> ✅: takes and emits **the map output type**, and the minimum is **commutative and associative**.
>
> - **(3) Key is a float, value is an integer:**
>
> ```python
> function map(key, value):
>     emit(1, value)
>
> function reduce(key, values[]):
>     emit(1, sum(values)/len(values))
> ```
>
> ❌: the mean is **not associative**, and a float is not **the map output type**:
>
> $$
> \text{mean}(\text{mean}(1, 2), \text{mean}(3)) = \frac{1.5 + 3}{2} = 2.25 \ne 2 = \text{mean}(1, 2, 3)
> $$
>
> - **(4) Key is a string, value is a string (the `+` operator is string concatenation):** *(ETH Big Data Exercise 7)*
>
> ```python
> function map(key, value):
>     emit(key, value)
>
> function reduce(key, values[]):
>     res = key
>     for val in sort(values):
>         res = res + val
>     res = res + key
>     emit(key, res)
> ```
>
> ❌: **not associative**: a combined value is wrapped in the key again:
>
> - values `a`, `b` of key `k`, no combiner: `"kabk"`
> - combiner on `[a]` gives `"kak"`, then the reducer sorts `["kak", "b"]` → `"kbkakk"`

## ETH Zurich Big Data Exercise 8

> [!NOTE]
>
> **Q. (1) What does the code do?**
>
> ```python
> text = sc.textFile('fruits.txt')
> words = text.flatMap(lambda x: x.split(" "))
> result = words.map(lambda x: (x, 1)).reduceByKey(lambda x, y: x + y)
> result.collect()
> ```
>
> **Word count** of `fruits.txt`: each word with its number of occurrences.
>
> **(2) Draw its lineage graph.**
>
> ```text
> text ──flatMap──► words ──map──► pairs ══reduceByKey══► result
> line              word           (word, 1)              (word, count)
> stage 1                                  │ stage 2
> ```
>
> - `flatMap`, `map`: narrow → **pipelined** in one stage
> - `reduceByKey`: wide → **shuffle** → a **stage boundary**
>
> **(3) List the actions and transformations it uses.**
>
> - transformations: `flatMap`, `map`, `reduceByKey`
> - action: `collect`
>
> **(4) When are all the computations executed?** *(ETH Big Data Exercise 8)*
>
> At `result.collect()`: transformations run **lazily**: only a recipe until an action.

> [!NOTE]
>
> **Q. Sums and averages per key:**
>
> - **(1) What does this code do?**
>
> ```python
> rdd = sc.parallelize([
>     ("key1", 0), ("key2", 3), ("key1", 8), ("key3", 3), ("key3", 9)])
> rdd2 = rdd.mapValues(lambda x: (x, 1)) \
>     .reduceByKey(lambda x, y: (x[0] + y[0], x[1] + y[1]))
> ```
>
> | | `key1` | `key2` | `key3` |
> |---|---|---|---|
> | `rdd` | `0`, `8` | `3` | `3`, `9` |
> | `mapValues` | `(0, 1)`, `(8, 1)` | `(3, 1)` | `(3, 1)`, `(9, 1)` |
> | `reduceByKey` | `(8, 2)` | `(3, 1)` | `(12, 2)` |
>
> → per key, **(sum, count)**.
>
> - **(2) Given**
>
> ```python
> sales_rdd = sc.parallelize([
>     ("productA", 5), ("productB", 3), ("productA", 2), ("productC", 7),
>     ("productB", 1), ("productC", 4), ("productC", 2), ("productD", 12),
>     ("productA", 1), ("productB", 8), ("productB", 9)])
> ```
>
> **write a Spark program that computes the total quantity sold for each product.**
>
> ```python
> totals = sales_rdd.reduceByKey(lambda a, b: a + b)  # (product, total)
> totals.collect()                                    # 4 products: a short list
> # ("productA", 8), ("productB", 21), ("productC", 13), ("productD", 12), in any order
> ```
>
> - **(3) Extend it to also compute the average quantity per transaction for each product, returning an RDD of the form `[("productA", (total_quantity, average_quantity)), ...]`.** *(ETH Big Data Exercise 8)*
>
> ```python
> pairs = sales_rdd.mapValues(lambda q: (q, 1))                  # (product, (q, 1))
> sums = pairs.reduceByKey(lambda a, b: (a[0]+b[0], a[1]+b[1]))  # (product, (total, count))
> stats = sums.mapValues(lambda v: (v[0], v[0] / v[1]))          # (product, (total, average))
> # A (8, 2.67), B (21, 5.25), C (13, 4.33), D (12, 12.0)
> ```

> [!NOTE]
>
> **Q. (1) How many jobs does this program launch?**
>
> ```python
> rdd = sc.parallelize(range(100), 4)
> result = rdd.map(lambda x: (x % 3, x)).reduceByKey(lambda a, b: a + b, 2)
> result.count()
> result.collect()
> ```
>
> **2**: one **job** per action, `count()` and `collect()`.
>
> **(2) How many stages does each job have, and where is the boundary between them?**
>
> **2 stages**, split at the **shuffle** of `reduceByKey` (wide):
>
> ```text
> range ──map──► pairs ══reduceByKey══► result
> x              (x % 3, x)             (0, 1683), (1, 1617), (2, 1650)
> stage 1                  │ stage 2
> ```
>
> **(3) How many tasks run in each stage?** *(ETH Big Data Exercise 8, CMU 15-719 Sp17 Exam 1)*
>
> One **task** for each partition: **4** in stage 1, **2** in stage 2.
>
> - the 2nd job, `collect()`: the shuffle's files are still there → it **skips** stage 1, only 2 tasks run
>
> The same rule in the other papers:
>
> - **CMU** (what the number of tasks in a stage depends on: records, **partitions**, CPU cores, executor memory): the number of **partitions** of the stage's RDDs

> [!NOTE]
>
> **Q. The RDD `entries = sc.textFile(path).map(json.loads).cache()` holds one record per game, with the fields `guess`, `target`, `country`, `choices` (the list of languages offered), `sample` and `date`.**
>
> - **one entry `e`:**
>
> ```python
> {
>     "country": "DE", "target": "German", "guess": "Dutch",
>     "choices": ["Dutch", "German", "Thai"], "date": "2013-08-19", "sample": "48f9c9"
> }
> ```
>
> **Using the RDD API only:**
>
> - **(1) How many games were played by Germans (country "DE")?**
>
> ```python
> de = entries.filter(lambda e: e["country"] == "DE")  # e from DE
> de.cache()                                           # used again in (2)
> q1 = de.count()
> ```
>
> - **(2) How many games had German as the target language and DE as the country?**
>
> ```python
> german = de.filter(lambda e: e["target"] == "German")  # e from DE, target German
> q2 = german.count()
> ```
>
> - **(3) In what percentage of their games did Germans hear their native language (rounded to an integer)?**
>
> ```python
> q3 = round(100 * q2 / q1)
> ```
>
> - **(4) Among the games of Swiss players (country "CH") whose target is in `official_swiss_languages = ["German", "French", "Italian", "Romansh"]`, count the games per language and return the language with the most.**
>
> ```python
> ch = entries.filter(lambda e: e["country"] == "CH")                   # e from CH
> swiss = ch.filter(lambda e: e["target"] in official_swiss_languages)  # e, Swiss target
> pairs = swiss.map(lambda e: (e["target"], 1))                         # (language, 1)
> counts = pairs.reduceByKey(lambda a, b: a + b)                        # (language, games)
> q4 = counts.takeOrdered(1, key=lambda x: -x[1])                       # the most games
> ```
>
> - **(5) For each country, compute the percentage of its games that offered more than 3 choices, and list (country, percentage) in decreasing order of percentage. Which country is second?** *(ETH Big Data Exercise 8)*
>
> ```python
> def many(e):
>     return 1 if len(e["choices"]) > 3 else 0
>
> pairs = entries.map(lambda e: (e["country"], (many(e), 1)))    # (country, (1 or 0, 1))
> sums = pairs.reduceByKey(lambda a, b: (a[0]+b[0], a[1]+b[1]))  # (country, (many, games))
> pct = sums.mapValues(lambda v: 100 * v[0] / v[1])              # (country, percentage)
> ranked = pct.sortBy(lambda x: -x[1])                           # largest first
> q5 = ranked.collect()                                          # [(country, percent), ...]
> q5[1]                                                          # the second
> ```

> [!NOTE]
>
> **Q. `docs = sc.wholeTextFiles("gutenberg/*.txt", minPartitions=100)` yields (docName, content) pairs for 3036 books.**
>
> **Compute, as the basis of a search engine for the books most relevant to a query:**
>
> $$
> \text{tf-idf}(t, d) = \text{tf}(t, d) \times \log \frac{\lvert D \rvert}{\text{df}(t)}
> $$
>
> - **$\boldsymbol{\textbf{tf}(t, d)}$: the number of times term $\boldsymbol{t}$ occurs in document $\boldsymbol{d}$**
> - **$\boldsymbol{\lvert D \rvert}$: the number of documents**
> - **$\boldsymbol{\textbf{df}(t)}$: the number of documents that contain $\boldsymbol{t}$** *(ETH Big Data Exercise 8)*
>
> ```python
> import math
>
> docs.cache()                                                           # used by ones and D
> ones = docs.flatMap(lambda x: [((x[0], t), 1) for t in x[1].split()])  # ((d, t), 1)
> tf = ones.reduceByKey(lambda a, b: a + b)                              # ((d, t), tf)
> tf.cache()                                                             # used 2 times
>
> terms = tf.map(lambda x: (x[0][1], 1))                                 # (t, 1), once per d
> df = terms.reduceByKey(lambda a, b: a + b)                             # (t, df)
>
> byTerm = tf.map(lambda x: (x[0][1], (x[0][0], x[1])))                  # (t, (d, tf))
> both = byTerm.join(df)                                                 # (t, ((d, tf), df))
> D = docs.count()                                                       # |D|
>
> def score(x):
>     t, ((d, tf), df) = x
>     return ((d, t), tf * math.log(D / df))
>
> tfidf = both.map(score)                                                # ((d, t), tf-idf)
> tfidf.saveAsTextFile("tfidf")                                          # a whole RDD
> ```

> [!NOTE]
>
> **Q. Graded quiz: using only PySpark RDDs, on `dataset` (the same records, cached):**
>
> - **(1) Count the games answered correctly that offered more than 4 choices.**
>
> ```python
> correct = dataset.filter(lambda e: e["guess"] == e["target"])  # e answered right
> many = correct.filter(lambda e: len(e["choices"]) > 4)         # e, more than 4 choices
> many.count()
> ```
>
> - **(2) Which language is most often given as a wrong guess (guess different from target), and how many times?**
>
> ```python
> wrong = dataset.filter(lambda e: e["guess"] != e["target"])  # e answered wrong
> pairs = wrong.map(lambda e: (e["guess"], 1))                 # (language, 1)
> counts = pairs.reduceByKey(lambda a, b: a + b)               # (language, times)
> counts.takeOrdered(1, key=lambda x: -x[1])                   # the most times
> ```
>
> - **(3) For each country, count the distinct target languages its players were shown; return the country with the most and its count (on a tie, the alphabetically first country).**
>
> ```python
> shown = dataset.map(lambda e: (e["country"], e["target"]))  # (country, language)
> once = shown.distinct()                                     # (country, language), each once
> pairs = once.mapValues(lambda v: 1)                         # (country, 1)
> counts = pairs.reduceByKey(lambda a, b: a + b)              # (country, languages)
> counts.takeOrdered(1, key=lambda x: (-x[1], x[0]))          # the most, then A to Z
> ```
>
> - **(4) Count the unordered language pairs {A, B} confused in both directions: A was mistaken for B at least 100 times and B for A at least 100 times (hint: join).**
>
> ```python
> wrong = dataset.filter(lambda e: e["guess"] != e["target"])  # e answered wrong
> pairs = wrong.map(lambda e: ((e["target"], e["guess"]), 1))  # ((A, B), 1): A taken for B
> counts = pairs.reduceByKey(lambda a, b: a + b)               # ((A, B), times)
> often = counts.filter(lambda x: x[1] >= 100)                 # ((A, B), times)
> often.cache()                                                # used by back and both
> back = often.map(lambda x: ((x[0][1], x[0][0]), x[1]))       # ((B, A), times)
> both = often.join(back)                                      # ((A, B), (times, times))
> both.count() // 2                                            # (A, B) and (B, A) are 1 pair
> ```
>
> - **(5) Group the games by their number of choices, keep the groups with at least 1,000 games, and return the number of choices with the lowest accuracy (fraction of correct guesses) together with that accuracy rounded to 4 decimal places.**
>
> ```python
> def right(e):
>     return 1 if e["guess"] == e["target"] else 0
>
> pairs = dataset.map(lambda e: (len(e["choices"]), (right(e), 1)))  # (n, (1 or 0, 1))
> sums = pairs.reduceByKey(lambda a, b: (a[0]+b[0], a[1]+b[1]))      # (n, (right, games))
> big = sums.filter(lambda x: x[1][1] >= 1000)                       # (n, (right, games))
> acc = big.mapValues(lambda v: v[0] / v[1])                         # (n, accuracy)
> n, a = acc.takeOrdered(1, key=lambda x: x[1])[0]                   # the lowest accuracy
> print(n, round(a, 4))
> ```
>
> - **(6) Count the (country, date) pairs on which the country played at least 10 games and answered every one of them correctly.** *(ETH Big Data Exercise 8)*
>
> ```python
> def day(e):
>     return ((e["country"], e["date"]), (right(e), 1))
>
> pairs = dataset.map(day)                                       # (key, (1 or 0, 1))
> sums = pairs.reduceByKey(lambda a, b: (a[0]+b[0], a[1]+b[1]))  # (key, (right, games))
> big = sums.filter(lambda x: x[1][1] >= 10)                     # games >= 10
> perfect = big.filter(lambda x: x[1][0] == x[1][1])             # right == games
> perfect.count()
> ```

## UCSD DSC 102 Sample Midterm 2

> [!NOTE]
>
> **Q. Answer one: briefly explain one pro and one con of:** *(UCSD DSC 102 sample MT2)*
>
> **(1) On-Demand versus Spot instances on AWS**
>
> - ➕
>   - never terminated
> - ➖
>   - Spot is **much cheaper**
>
> **(2) Reserved versus Spot**
>
> - ➕
>   - **always serviced**, regardless of the datacenter load
> - ➖
>   - an **up-front fee** for 1 to 3 years
>
> **(3) Reserved versus On-Demand**
>
> - ➕
>   - a **significant discount**, and **always serviced**
> - ➖
>   - an **up-front fee** for 1 to 3 years, paid even if unused

## Buffalo CSE 4/587 Final Fall 2022

> [!NOTE]
>
> **Q. Briefly explain how Hive improves programmer productivity compared with MapReduce.** *(Buffalo CSE 4/587 Fa22 final, slide question)*
>
> - **Hadoop is way too low level** → a **higher-level language** (Hive: SQL), **compiled** into MapReduce jobs
> - **programming at a high level**: specify **"what"**, let the system figure out **"how"**
>
> The same rule in the other papers:
>
> - **slide question** (why not just use a database?): it can't keep up: **load, index and aggregation** of a day's 400 GB took over 24 hours
> - **slide question** (but isn't Pig slower?): ✅, but C can be slower than assembly too: **productivity** over **efficiency**

## TU Berlin DIA Exam February 2024

> [!NOTE]
>
> **Q. Explain the concept of Function as a Service (FaaS) and discuss advantages and disadvantages.** *(TU Berlin DIA Feb 2024, MIT 6.5840 2024 Exam 2, 2025 Exam 2, UCSD DSC 102 sample MT1)*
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
>
> The same rule in the other papers:
>
> - **MIT 6.5840** (true or false: Lambda is attractive because it lets customers run cloud computations without having to provision a machine): ✅
> - **UCSD DSC 102** (true or false: serverless setups can substantially reduce resource wastage compared to classical IaaS): ✅: **no charge for idle**, where IaaS is billed **per allocation**

## TU Berlin DIA Exam February 2025

> [!NOTE]
>
> **Q. Describe the basic overall system architecture of a data-parallel parameter server, explain its components and the interaction among them.** *(TU Berlin DIA Feb 2025, TU Berlin AMLS Jul 2025)*
>
> - **Parameter server (PS)**: receives gradients from the workers, sends back the **aggregated results**
> - **Workers**: keep the **same model**
>   - compute gradients on their data split, and send them to the PS

## Linköping Big Data Analytics Exam January 2017

> [!NOTE]
>
> **Q. What is a Resilient Distributed Dataset (RDD) in Spark?** *(Linköping BDA Jan 2017, slide question)*
>
> A **restricted form of distributed shared memory**.
>
> - **immutable, partitioned** collections of records
> - built through **coarse-grained, deterministic transformations**
> - efficient fault recovery using **lineage**:
>   - **log one operation** to apply to many elements
>   - **recompute lost partitions** on failure
>   - **no cost if nothing fails**
>
> The same rule in the other papers:
>
> - **slide question** (an RDD is a distributed collection of objects A on disk, B in memory, C in Cassandra?): A, B, C ✅: an RDD is **5 properties**, wherever its data is

> [!NOTE]
>
> **Q. Implement in PySpark the moving-window classifier: it considers only the training points at Euclidean distance at most $\boldsymbol{h}$ from the point $\boldsymbol{x}$ to classify and issues their majority class label.**
>
> **For two classes:**
>
> $$
> y(x) = \begin{cases} 0 & \text{if } \sum_{n=1}^{N} \mathbf{1}\{t_n = 1,\ x_n \in S(x, h)\} < \sum_{n=1}^{N} \mathbf{1}\{t_n = 0,\ x_n \in S(x, h)\} \\ 1 & \text{otherwise} \end{cases}
> $$
>
> **where $\boldsymbol{\{x_n, t_n\}_{n=1}^{N}}$ is the training data, $\boldsymbol{t_n}$ the class label of the $\boldsymbol{n}$-th training point, $\boldsymbol{S(x, h)}$ the closed $\boldsymbol{D}$-dimensional ball of radius $\boldsymbol{h}$ centred at $\boldsymbol{x}$, and $\boldsymbol{\mathbf{1}\{\textbf{condition}\}}$ is 1 if the condition holds and 0 otherwise.** *(Linköping BDA Jan 2017)*
>
> - `train.cache()`: used by every call of `MWC`
> - `S.cache()`: used by `S1` and `S0` → the 2 `count()`s compute it once
> - `x` and `h` reach the executors in the closure
>
> ```python
> from pyspark import SparkContext
> sc = SparkContext(appName="classifier")
>
> lines = sc.textFile("train.txt")                                    # "x1,x2,...,t"
> rows = lines.map(lambda line: [float(v) for v in line.split(",")])  # [x1, x2, ..., t]
> train = rows.map(lambda r: (r[:-1], r[-1]))                         # (xn, tn)
> train.cache()                                                       # used per MWC call
>
> def distance(a, b):
>     return sum((a[i] - b[i]) ** 2 for i in range(len(a))) ** 0.5
>
> def MWC(x, h):
>     S = train.filter(lambda p: distance(p[0], x) <= h)              # (xn, tn) in S(x, h)
>     S.cache()                                                       # used by S1 and S0
>     S1 = S.filter(lambda p: p[1] == 1)                              # (xn, 1) in S(x, h)
>     S0 = S.filter(lambda p: p[1] == 0)                              # (xn, 0) in S(x, h)
>     return 0 if S1.count() < S0.count() else 1
> ```

> [!NOTE]
>
> **Q. Cross-validation estimates a classifier's error:**
>
> ```text
> 1  split the training data into K folds of roughly equal size
> 2  for i in 1, ..., K:
> 3      train the classifier on all the folds but the i-th
> 4      test it on the i-th fold
> 5  report the average of the K test errors
> ```
>
> **Implement cross-validation in PySpark to estimate the error of the classifier of the previous question.**
>
> **To run the classifier, call `MWC(x, l, h)`, where `x` is the point to classify, `l` is a list with the indexes of the folds to use as training data, and `h` is the radius of the ball.** *(Linköping BDA Jan 2017)*
>
> - `folds.cache()`: used in every round, and recomputing it would draw **new random folds**
> - `MWC` uses RDDs → no call inside another RDD's function: the test fold is `collect()`ed first
>
> ```python
> from pyspark import SparkContext
> sc = SparkContext(appName="cv")
>
> lines = sc.textFile("train.txt")                                    # "x1,x2,...,t"
> rows = lines.map(lambda line: [float(v) for v in line.split(",")])  # [x1, x2, ..., t]
> points = rows.map(lambda r: (r[:-1], r[-1]))                        # (xn, tn)
> folds = points.map(lambda p: (randint(1, K), p))                    # (fold, (xn, tn))
> folds.cache()                                                       # used in every round
>
> total = 0
> for i in range(1, K + 1):
>     l = [j for j in range(1, K + 1) if j != i]                      # the training folds
>     fold = folds.filter(lambda p: p[0] == i)                        # (i, (xn, tn))
>     test = fold.collect()                                           # [(i, (xn, tn)), ...]
>     wrong = 0
>     for f, (x, t) in test:
>         if MWC(x, l, h) != t:
>             wrong += 1
>     total += wrong / len(test)                                      # fold i's test error
> print(total / K)                                                    # the average
> ```

> [!NOTE]
>
> **Q. What is the main feature that distinguishes the Spark framework from the MapReduce framework?**
>
> **Show where this feature occurs in your solutions to the two previous questions.** *(Linköping BDA Jan 2017)*
>
> **In-memory data sharing**:
>
> - Spark stores intermediate results **in memory** → **10–100 times faster than network/disk**
> - MapReduce jobs share data only through **stable storage** → **disk I/O is way too slow**
>
> It occurs in:
>
> - classifier: `train.cache()`, scanned by every `MWC` call
> - cross-validation: `folds.cache()`, scanned in every round

## Linköping Big Data Analytics Exam June 2018

> [!NOTE]
>
> **Q. Implement in PySpark the following k-means algorithm:**
>
> ```text
> 1  assign each point to a cluster at random
> 2  compute the cluster centroids as the averages of the points assigned to each cluster
> 3  repeat lines 4 and 5 l times:
> 4      assign each point to the cluster with the closest centroid
> 5      update the cluster centroids as the averages of the points assigned to each cluster
> ```
>
> **You may use `randint(A, B)`, which returns a random integer in the given interval, and `distance(A, B)`, which returns the distance between two points.** *(Linköping BDA Jun 2018)*
>
> - one entry of `points`: a numpy array `p`, so `+` and `/` work on every coordinate
> - each average: `(p, 1)` pairs → `(sum, count)` → divide
> - `C` is small: `collect()`ed to the driver, sent to the executors in the closure
>
> ```python
> from pyspark import SparkContext
> sc = SparkContext(appName="kmeans")
>
> lines = sc.textFile("points.txt")                                  # "1.5,2.0"
> points = lines.map(lambda line: np.array(line.split(","), float))  # p
> points.cache()                                                     # used in every round
>
> def centroids(assigned):                                           # (c, p): p in cluster c
>     pairs = assigned.mapValues(lambda p: (p, 1))                   # (c, (p, 1))
>     sums = pairs.reduceByKey(lambda a, b: (a[0]+b[0], a[1]+b[1]))  # (c, (sum, count))
>     means = sums.mapValues(lambda v: v[0] / v[1])                  # (c, centroid)
>     return dict(means.collect())                                   # {c: centroid}
>
> def closest(p):
>     return min(C, key=lambda c: distance(p, C[c]))                 # c
>
> assigned = points.map(lambda p: (randint(1, k), p))                # (c, p): line 1
> C = centroids(assigned)                                            # line 2
> for i in range(l):                                                 # line 3
>     assigned = points.map(lambda p: (closest(p), p))               # (c, p): line 4
>     C = centroids(assigned)                                        # line 5
> print(C)
> ```

> [!NOTE]
>
> **Q. Implement in PySpark a naive Bayes classifier with two binary predictor variables $\boldsymbol{A}$ and $\boldsymbol{B}$ and a binary class variable $\boldsymbol{C}$.**
>
> **It classifies by the posterior (the predictors are assumed independent given the class):**
>
> $$
> p(c \mid a, b) = \frac{p(a \mid c)\, p(b \mid c)\, p(c)}{p(a \mid c)\, p(b \mid c)\, p(c) + p(a \mid c')\, p(b \mid c')\, p(c')}, \qquad c' = 1 - c
> $$
>
> **The probabilities are replaced by maximum-likelihood estimates, where $\boldsymbol{N_{ac}}$ counts the points with $\boldsymbol{A = a}$ and $\boldsymbol{C = c}$ and $\boldsymbol{N_c}$ the points with $\boldsymbol{C = c}$; similarly for $\boldsymbol{p(b \mid c)}$ and $\boldsymbol{p(c)}$:**
>
> $$
> \hat{p}(a \mid c) = \frac{N_{ac}}{N_c}
> $$
>
> **The learning data is in `data.txt`, one row `a;b;c` per point. Compute $\boldsymbol{p(0 \mid 0, 0)}$, that is, $\boldsymbol{p(C = 0 \mid A = 0, B = 0)}$.** *(Linköping BDA Jun 2018)*
>
> $$
> \hat{p}(a \mid c)\, \hat{p}(b \mid c)\, \hat{p}(c) = \frac{N_{ac}}{N_c} \cdot \frac{N_{bc}}{N_c} \cdot \frac{N_c}{N} = \frac{N_{ac}\, N_{bc}}{N_c\, N}
> $$
>
> - `rows` and `inC` are each **used more than once** → `cache()`
>
> ```python
> from pyspark import SparkContext
> sc = SparkContext(appName="bayes")
>
> lines = sc.textFile("data.txt")                                   # "0;1;1"
> rows = lines.map(lambda line: [int(v) for v in line.split(";")])  # [a, b, c]
> rows.cache()                                                      # used by N and joint()
> N = rows.count()
>
> def joint(c):
>     inC = rows.filter(lambda r: r[2] == c)                        # [a, b, c], C = c
>     inC.cache()                                                   # used 3 times
>     a0 = inC.filter(lambda r: r[0] == 0)                          # A = 0, C = c
>     b0 = inC.filter(lambda r: r[1] == 0)                          # B = 0, C = c
>     return a0.count() * b0.count() / (inC.count() * N)            # N_ac N_bc / (N_c N)
>
> print(joint(0) / (joint(0) + joint(1)))
> ```

## Linköping Big Data Analytics Exam June 2020

> [!NOTE]
>
> **Q. Implement in PySpark a very simple regression algorithm and estimate its generalization error.**
>
> - **training data: $\boldsymbol{\{(x_1, t_1), \dots, (x_N, t_N)\}}$**
> - **test data: $\boldsymbol{\{(x_1, t_1), \dots, (x_M, t_M)\}}$**
>
> **The regressor learned from the training data is simply the mean of its target values; estimate the generalization error on the test data as the mean absolute error (the mean of the absolute difference between predicted and true target).**
>
> **The code need not compile but must be code rather than pseudocode, using transformations and actions properly; comment it.** *(Linköping BDA Jun 2020)*
>
> $$
> \hat{y} = \frac{1}{N} \sum_{n=1}^{N} t_n \qquad \text{MAE} = \frac{1}{M} \sum_{m=1}^{M} \lvert \hat{y} - t_m \rvert
> $$
>
> - one entry of the files: `"x1,x2,t"`
>
> ```python
> from pyspark import SparkContext
> sc = SparkContext(appName="regression")
>
> lines = sc.textFile("train.txt")                            # "x1,x2,t"
> train = lines.map(lambda line: float(line.split(",")[-1]))  # t
> train.cache()                                               # used by reduce and count
> y = train.reduce(lambda a, b: a + b) / train.count()        # the model: the mean
>
> lines = sc.textFile("test.txt")                             # "x1,x2,t"
> test = lines.map(lambda line: float(line.split(",")[-1]))   # t
> errors = test.map(lambda t: abs(y - t))                     # |y - t|
> errors.cache()                                              # used by reduce and count
> MAE = errors.reduce(lambda a, b: a + b) / errors.count()
> print(y, MAE)
> ```

> [!NOTE]
>
> **Q. Implement in PySpark the perceptron algorithm for binary classification with class labels $\boldsymbol{t \in \{-1, +1\}}$.**
>
> **A point $\boldsymbol{x}$ gets the label:**
>
> $$
> y(x) = \begin{cases} +1 & w^{T} x \ge 0 \\ -1 & w^{T} x < 0 \end{cases}
> $$
>
> **The parameters $\boldsymbol{w}$ are learned from data $\boldsymbol{\{(x_1, t_1), \dots, (x_N, t_N)\}}$ by minimizing $\boldsymbol{E(w)}$, where $\boldsymbol{\mathcal{M}}$ is the set of misclassified instances (correctly classified ones contribute zero), with batch gradient descent for a given learning rate $\boldsymbol{\eta}$:**
>
> $$
> \begin{gathered}
> E(w) = -\sum_{n \in \mathcal{M}} w^{T} x_n t_n \\
> w^{\text{new}} = w^{\text{old}} - \eta \nabla E(w^{\text{old}}) = w^{\text{old}} + \eta \sum_{n \in \mathcal{M}} x_n t_n
> \end{gathered}
> $$
>
> **$\boldsymbol{x}$ and $\boldsymbol{w}$ are two-dimensional, and the data is linearly separable, so learning converges.**
>
> **The code need not compile but must use transformations and actions properly; comment it.** *(Linköping BDA Jun 2020)*
>
> - `data` is used in every round, `M` by the round's 2 jobs → `cache()` both
> - `w` is updated at the driver, sent to the executors in the closure
>
> ```python
> from pyspark import SparkContext
> sc = SparkContext(appName="perceptron")
>
> lines = sc.textFile("train.txt")                                    # "x1,x2,t"
> data = lines.map(lambda line: [float(v) for v in line.split(",")])  # p = [x1, x2, t]
> data.cache()                                                        # used in every round
> w = [0, 0]
>
> def y(p):
>     return 1 if w[0] * p[0] + w[1] * p[1] >= 0 else -1
>
> while True:
>     M = data.filter(lambda p: y(p) != p[2])                         # p, misclassified
>     M.cache()                                                       # used by count() and xt
>     if M.count() == 0:                                              # converged
>         break
>     xt = M.map(lambda p: (p[0] * p[2], p[1] * p[2]))                # (x1 t, x2 t)
>     g = xt.reduce(lambda a, b: (a[0]+b[0], a[1]+b[1]))              # the sum over M
>     w = [w[0] + eta * g[0], w[1] + eta * g[1]]
> print(w)
> ```

## PoliTo Distributed Big Data Exam 2020-06-27

> [!NOTE]
>
> **Q. `emailsRDD` is created with `sc.parallelize` from five strings:**
>
> - **three contain "@", for example "test@polito.it"**
> - **two do not, for example "test_polito.it"**
>
> ```python
> invalidEmails = sc.accumulator(0)
>
> def validEmailFunc(line):
>     if (line.find('@') < 0):
>         invalidEmails.add(1)
>         return False
>     else:
>         return True
>
> validEmailsRDD = emailsRDD.filter(validEmailFunc)
> print("Invalid emails: ", invalidEmails.value)
> print("Valid emails: ", validEmailsRDD.count())
> validEmailsRDD.saveAsTextFile("outFolder")
> ```
>
> **Which statement is true?**
>
> **(a) The driver prints "Invalid emails: 0" and "Valid emails: 3".**
>
> (b) The driver prints "Invalid emails: 2" and "Valid emails: 3".
>
> (c) The driver prints "Invalid emails: 4" and "Valid emails: 3".
>
> (d) Accumulators cannot be incremented in the function of a filter transformation. *(PoliTo DBD 2020-06-27)*
>
> | Statement | `invalidEmails` | Printed |
> |---|---|---|
> | `filter(validEmailFunc)` | 0: lazy | nothing |
> | 1st `print` | 0 | `Invalid emails: 0` |
> | `count()` runs the filter | 2 | `Valid emails: 3` |
> | `saveAsTextFile` reruns it: no `cache()` | 4 | nothing |
>
> - (a) ✅
> - (b), (c) ❌: transformations run **lazily**: only a recipe until an action → the 1st `print` shows 0
> - (d) ❌: they can, with **no guarantees**: each rerun adds again

## PoliTo Big Data Exam 2024-09-12

> [!NOTE]
>
> **Q. Sales.txt holds one line "ProductID,Date,NumberOfProductsSold" for every combination of product and day over the last 30 years:**
>
> - **0 when nothing was sold that day**
> - **example "ID1,2021/04/30,1234"**
> - **dates are YYYY/MM/DD**
> - **too large for one in-memory variable**
>
> **Products.txt and Prices.txt are also given, not needed here.**
>
> **Write one application (Java expected; RDDs or Spark SQL allowed) with two outputs:**
>
> 1. **the products whose total sales in 2021 were lower than their total sales in 2019, one product per line, in the first output folder**
> 2. **for each year, the product(s) with the highest total annual sales (the sum over all days of that year), as (year, ProductID) pairs in the second output folder. Several products may tie for a year, and the maximum differs from year to year.** *(PoliTo Big Data 2024-09-12)*
>
> - one entry of `lines`: `"ID1,2021/04/30,1234"`
>
> ```python
> import sys
> from pyspark import SparkContext
> sc = SparkContext(appName="sales")
> out1, out2 = sys.argv[1], sys.argv[2]                     # the two output folders
>
> lines = sc.textFile("Sales.txt")                          # "ID1,2021/04/30,1234"
> rows = lines.map(lambda line: line.split(","))            # [pid, date, n]
> days = rows.map(lambda r: ((r[1][:4], r[0]), int(r[2])))  # ((year, pid), n)
> sums = days.reduceByKey(lambda a, b: a + b)               # ((year, pid), total)
> years = sums.map(lambda x: (x[0][0], (x[0][1], x[1])))    # (year, (pid, total))
> years.cache()                                             # used 4 times
>
> # (1)
> r19 = years.filter(lambda x: x[0] == "2019")              # ("2019", (pid, t19))
> r21 = years.filter(lambda x: x[0] == "2021")              # ("2021", (pid, t21))
> y19 = r19.map(lambda x: x[1])                             # (pid, t19)
> y21 = r21.map(lambda x: x[1])                             # (pid, t21)
> both = y19.join(y21)                                      # (pid, (t19, t21))
> less = both.filter(lambda x: x[1][1] < x[1][0])           # t21 < t19
> pids = less.map(lambda x: x[0])                           # pid
> pids.saveAsTextFile(out1)
>
> # (2)
> totals = years.mapValues(lambda v: v[1])                  # (year, total)
> best = totals.reduceByKey(lambda a, b: max(a, b))         # (year, max)
> M = dict(best.collect())                                  # {year: max}
> top = years.filter(lambda x: x[1][1] == M[x[0]])          # (year, (pid, max))
> out = top.mapValues(lambda v: v[0])                       # (year, pid)
> out.saveAsTextFile(out2)
> ```

## PoliTo Big Data Exam 2025-02-04

> [!NOTE]
>
> **Q. Temperature.txt is in HDFS, and this application runs once; `highTempRDD` fits in memory:**
>
> ```python
> tempRDD = sc.textFile("Temperature.txt")                            # line
> numLinesTemp = tempRDD.count()
>
> highTempRDD = tempRDD.map(lambda v: int(v)).filter(lambda v: v>35)  # v > 35
> highTempRDDCached = highTempRDD.cache()
> numHighTemp = highTempRDDCached.count()
>
> print("Num lines: " + str(numLinesTemp))
> print("Num high temperatures: " + str(numHighTemp))
> ```
>
> **How many times is Temperature.txt read?**
>
> (a) 1
>
> **(b) 2**
>
> (c) 3
>
> (d) 4 *(PoliTo Big Data 2025-02-04)*
>
> | Action | Reads so far | `highTempRDD` |
> |---|---|---|
> | `tempRDD.count()` | 1 | not computed |
> | `highTempRDDCached.count()` | 2 | computed from the file, **stored** |
>
> (b) ✅: `cache()` is lazy: the **1st action** stores the RDD.

## Twente Managing Big Data Exam January 2019

> [!NOTE]
>
> **Q. Answer succinctly:**
>
> **(1) What does wide dependency mean in Spark?**
>
> A parent partition feeds **several** child partitions → **shuffle** → a **stage boundary**.
>
> **(2) Give examples of Spark transformations with a wide dependency.**
>
> `groupByKey`, `reduceByKey`, `distinct`, `sortByKey`, any `join` of inputs not co-partitioned
>
> **(3) What is a partitioning function (partitioner) in Spark?**
>
> **Partitioner**: maps each key to a partition.
>
> **(4) Give two examples of partitioning functions commonly used by Spark and, for each, at least one Spark method that uses it.**
>
> - **hash**: $\text{hash}(k) \bmod n$, for `reduceByKey`, `groupByKey`, `join`
> - **range**: ranges of sorted keys, for `sortByKey`
>
> **(5) In which type of memory does Spark store intermediate results?**
>
> **In memory** (RAM), as **RDDs**.
>
> **(6) What are the differences between RDDs and DataFrames?** *(Twente MBD Jan 2019)*
>
> | | RDD | DataFrame |
> |---|---|---|
> | **Data** | **opaque** | **RDD with schema**: grouped into **named columns** |
> | **Expresses** | the **how** | the **what** |
> | **Optimized by Spark** | hard | by **Catalyst**, e.g. **pushes filters down** |
> | **Non-JVM languages like Python** | slow | fast |

> [!NOTE]
>
> **Q. Which of these four Spark programs is a correct word count over the input text file, and why? If none is correct, describe a correct program.**
>
> - **each starts with `text = sc.textFile("file.txt")`**
>
> ```python
> # (a)
> map = text.flatMap(lambda line: line.split(" ")) \
>     .flatMap(lambda word: (word, 1))
> reduce = map.reduce(lambda (a, b): a + b)
>
> # (b)
> map = text.map(lambda line: line.split(" ")) \
>     .map(lambda word: (word, 1))
> reduce = map.reduceByKey(lambda (a, b): a + b)
>
> # (c)
> map = text.map(lambda line: line.split(" ")) \
>     .flatMap(lambda word: (word, 1))
> reduce = map.reduce(lambda (a, b): a + b)
>
> # (d)
> map = text.flatMap(lambda line: line.split(" ")) \
>     .map(lambda word: (word, 1))
> reduce = map.reduceByKey(lambda (a, b): a + b)
> ```
>
> *(Twente MBD Jan 2019)*
>
> One entry after each step, for the line `a b a`:
>
> | | `split` | `(word, 1)` | Reduce | |
> |---|---|---|---|---|
> | (a) | `"a"`, `"b"`, `"a"` | `"a"`, `1`, `"b"`, `1`, `"a"`, `1`:<br>`flatMap` flattens the pairs | `reduce`: **one value** | ❌ |
> | (b) | `["a", "b", "a"]`:<br>`map` keeps one list per line | `(["a", "b", "a"], 1)` | a list can't be a key | ❌ |
> | (c) | `["a", "b", "a"]` | `["a", "b", "a"]`, `1` | `reduce`: **one value** | ❌ |
> | (d) | `"a"`, `"b"`, `"a"` | `("a", 1)`, `("b", 1)`, `("a", 1)` | `("a", 2)`, `("b", 1)` | ✅ |
>
> - (d) as printed is Python 2: `lambda (a, b)` takes 1 tuple, but `reduceByKey` passes 2 arguments
>
> ```python
> words = text.flatMap(lambda line: line.split(" "))  # word
> pairs = words.map(lambda word: (word, 1))           # (word, 1)
> counts = pairs.reduceByKey(lambda a, b: a + b)      # (word, count)
> counts.collect()                                    # an action
> ```

## Twente Managing Big Data Exam February 2022

> [!NOTE]
>
> **Q. Write from scratch basic Spark code to train a distributed decision-tree binary classifier.**
>
> **The training dataset $\boldsymbol{D}$ has $\boldsymbol{N}$ records ($\boldsymbol{N}$ large), each with $\boldsymbol{n}$ real-valued features and one label (1 or 2), and is already loaded into Spark with a library of your choice (say which).**
>
> **(1) Write `GiniIndex()`, which takes $\boldsymbol{D}$ and returns $\boldsymbol{G}$, where $\boldsymbol{f_c}$ is the fraction of $\boldsymbol{D}$'s records in class $\boldsymbol{c}$:**
>
> $$
> G = \sum_{c \in \{1, 2\}} f_c (1 - f_c)
> $$
>
> - PySpark RDDs, one entry of `D`: `(features, label)`
>
> ```python
> def GiniIndex(D):                         # (features, label)
>     D.cache()                             # used by 2 counts
>     N = D.count()
>     if N == 0:                            # an empty part
>         return 0
>     ones = D.filter(lambda r: r[1] == 1)  # (features, 1)
>     f1 = ones.count() / N
>     f2 = 1 - f1
>     return f1 * (1 - f1) + f2 * (1 - f2)
> ```
>
> **(2) A split, an internal node of the tree, is defined by a feature $\boldsymbol{f_i}$ and a threshold $\boldsymbol{t_i}$ (for example $\boldsymbol{f_1}$ and 0.56).**
>
> **Write `Split()`, which takes $\boldsymbol{D}$, $\boldsymbol{f_i}$ and $\boldsymbol{t_i}$, divides $\boldsymbol{D}$ into (a) the records with $\boldsymbol{f_i < t_i}$ and (b) the rest, and returns $\boldsymbol{G_a w_a + G_b w_b}$, where $\boldsymbol{G_a}$ is the Gini index of part (a) and $\boldsymbol{w_a}$ the fraction of $\boldsymbol{D}$'s records in part (a), and likewise for (b).**
>
> ```python
> def Split(D, i, t):
>     D.cache()                             # used 3 times
>     a = D.filter(lambda r: r[0][i] < t)   # (features, label), feature i < t
>     b = D.filter(lambda r: r[0][i] >= t)  # (features, label), the rest
>     a.cache()                             # used by a count and GiniIndex
>     wa = a.count() / D.count()
>     return GiniIndex(a) * wa + GiniIndex(b) * (1 - wa)
> ```
>
> **(3) Training is greedy: start with $\boldsymbol{D}$, propose a number of splits across all features (how is up to you), keep the split with the lowest Gini index as a new node of the tree, and iterate on both of its parts; stop when the Gini index of a proposed split is higher than that of the unsplit (parent) data.**
>
> **Sketch code for this procedure, say whether it would run efficiently in distributed mode, and name its limitations.** *(Twente MBD Feb 2022)*
>
> ```python
> def train(D):
>     D.cache()                             # scanned once per candidate
>     lowest = GiniIndex(D)                 # the parent's
>     best = None
>     for i in range(n):
>         for t in thresholds(D, i):        # a few values of feature i
>             G = Split(D, i, t)
>             if G < lowest:
>                 lowest = G
>                 best = (i, t)
>     if best is None:                      # no split is lower: a leaf
>         return majority(D)                # its most frequent label
>
>     i, t = best                           # a node, then both of its parts
>     a = D.filter(lambda r: r[0][i] < t)   # (features, label), feature i < t
>     b = D.filter(lambda r: r[0][i] >= t)  # (features, label), the rest
>     return (i, t, train(a), train(b))
> ```
>
> - efficient per split: each `count()` is a **distributed** scan of the cached `D`
> - not efficient over all: several jobs **per candidate per node**, one node after another at the driver
> - limitations:
>   1. greedy, with thresholds only among the candidates
>   2. Gini is concave → a split is never higher than its parent, so stop when none is **lower**
