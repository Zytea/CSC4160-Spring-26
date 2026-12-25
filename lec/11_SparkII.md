# Lec 11: Spark Internals and DataFrames

## Exam Facts

- An RDD is **5 properties**, wherever its data is (disk, memory, Cassandra):
  1. set of **partitions**, e.g. one per HDFS block
  2. list of **dependencies** on parent RDDs
  3. **function** to compute a partition given its parents
  4. optional ==**partitioner**==: maps each key to a partition
     - **hash**: $\text{hash}(k) \bmod n$, for `reduceByKey`, `groupByKey`, `join`
     - **range**: ranges of sorted keys, for `sortByKey`
  5. optional **preferred locations**, e.g. where the HDFS block is
- 1–3 are the **lineage**, 4–5 serve **optimized execution**.
  - **replay the lineage** to recompute lost partitions: only for **deterministic** transformations
- RDDs too large for memory: **cache in part**, **spill** the remaining partitions **to disk**.
  - an RDD spills only with `rdd.persist(StorageLevel.MEMORY_AND_DISK)`
  - `cache()` on an RDD is `MEMORY_ONLY`: a partition that doesn't fit is **not cached**, recomputed each time
  - `cache()` on a DataFrame is `MEMORY_AND_DISK`: it is **spilled to disk**

<img src="assets/lec11-dependencies.png" alt="Dependencies" style="zoom:40%;" />

| | ==**Narrow dependency**== | ==**Wide dependency**== |
|---|---|---|
| **A parent partition feeds** | **at most one** child partition | **several** child partitions |
| **Examples** | `map`, `flatMap`, `filter`, `union`,<br>`join` of **co-partitioned** inputs | `groupByKey`, `reduceByKey`, `distinct`,<br>`sortByKey`, any other `join` |
| **Execution** | **pipelined** in one stage | **shuffle** → a **stage boundary** |
| **Lost partition** | recomputed from **its** parent partitions | recomputed from **all** parent partitions |

- The driver turns functions into **physical operators** in a ==**DAG**== (directed acyclic graph).
  - one ==**job**== per action, split into ==**stages**== at its shuffles
  - ==**task**==: a unit of work to execute in an executor thread, **one for each partition**
    - → more partitions, **more parallelism**
- ==**DAG scheduler**==:
  1. builds **stages** of tasks
  2. submits tasks to a lower-level scheduler
  3. **resubmits failed stages**
- Its optimizations:
  1. **pipelines** operations within a stage
  2. picks **join algorithms** by partitioning → fewer shuffles
  3. **reuses cached data**
- ==**Data locality**==: move computation close to data, first to a node with the partition **in memory**.
  - ==**delay scheduling**==: **wait a bit** (3 s) for a free executor before downgrading to the next level: disk, same rack, …
  - tasks are **short-running** and **many** → the wait **shouldn't take long**
- ==**YARN**==: handles **scheduling and resource requests** for any distributed app, e.g. MapReduce, Spark.
  - ==**Resource Manager**==, one per cluster: **allots containers**, the 1st for the App Master
  - ==**App Master**==, one per job: **requests** containers, **tracks** its tasks, **reruns** failed ones
  - ==**Node Manager**==, one per node: **launches** containers, **reports** node status

| Shuffle | Each mapper writes | ➕ | ➖ |
|---|---|---|---|
| ==**Hash**==, the default before 1.2.0, removed in 2.0 | a file **per reducer**: $M \times R$ files | **fast**: no sorting, no hash table | **doesn't scale** with large $M$ and $R$<br>many files → **random I/O**, 100 times slower |
| ==**Sort**==, the default since 1.2.0 | a **single file**, ordered by reducer id | **fewer files**<br>mostly **sequential** I/O | sorting is **slower than hashing** |

- **Combiner**: in the mapper's hash table, `AppendOnlyMap`, each new value is **combined in place** with its key's value.
  - your own logic: **`combineByKey`**

| Spark's benefits | MapReduce |
|---|---|
| **in-memory computing**: frequently used RDDs are cached for reuse | disk only → long I/O overhead |
| **rich set of operations** → easier to program | map and reduce |
| **multiple languages**: Scala, Java, Python, R | Java |
| **diverse computing models**: stream analytics, machine learning, graph analytics | batch |

| | RDD | DataFrame |
|---|---|---|
| **Data** | **opaque** | ==**RDD with schema**==: grouped into **named columns** |
| **Expresses** | the **how** | the **what** |
| **Optimized by Spark** | hard | by ==**Catalyst**==, e.g. **pushes filters down** |
| **Non-JVM languages like Python** | slow | fast |

## 1. RDD Internals

> [!NOTE]
>
> **Q. The RDDs are too large to be cached in memory?** *(slide question)*
>
> **Cache in part**, **spill** the remaining partitions **to disk**.

> [!NOTE]
>
> **Q. Replay the lineage to recompute lost RDD partitions.**
>
> **Does this work for any transformations (e.g., deterministic, randomized)?** *(slide question)*
>
> ❌: only for **deterministic** transformations: a randomized one gives different data.

> [!NOTE]
>
> **Q. Spark keeps track of the lineage of each RDD. What is the lineage information used for?** *(CMU 15-719 Sp17 Exam 1)*
>
> - **recompute lost partitions** on failure, with **no cost if nothing fails**
> - **lazy** transformations: only a recipe until an action, and the lineage is the recipe

> [!NOTE]
>
> **Q. In one sentence each, explain the primary way fault tolerance is achieved in:**
>
> **(i) HDFS**
>
> **3-way replication**: 1 replica in the same rack, 2+ in other, different racks, so a lost one is read from another.
>
> **(ii) Spark** *(Buffalo CSE 4/587 Fa22 final)*
>
> **Lineage**: log one operation to apply to many elements, and **recompute lost partitions** on failure.

> [!NOTE]
>
> **Q. A Spark program:**
>
> - one entry of `lines`: a log line of tab-separated fields
>
> ```scala
> 1. lines = spark.textFile("hdfs://...")          // line
> 2. errors = lines.filter(_.startsWith("ERROR"))  // line with ERROR
> 3. errors.persist()
> 4. errors.filter(_.contains("MySQL")).count()
> 5. errors.filter(_.contains("HDFS"))
>     .map(_.split('\t')(3)).collect()             // field 3 of each line
> ```
>
> **(1) Mark the lines during whose execution an RDD is materialized, that is, computed and saved in memory or on disk for use in future transformations. Explain briefly.**
>
> **Line 4** only:
>
> - lines 1–3 run **lazily**: only a recipe until an action
> - line 4: `count()` is the **1st action** → it stores `errors`
> - line 5: its new RDDs are not persisted
>
> **(2) The input file is split into 100 pieces in HDFS.**
>
> **The program is executing line 5 on a cluster of 100 worker machines, not the HDFS servers, when one worker loses power and does not restart.**
>
> **What data, if any, must be recomputed to recover? Explain briefly.** *(MIT 6.824 2017 Exam 2)*
>
> **Only the failed worker's partition of `errors`**:
>
> - **narrow** dependencies → recomputed from **its** parent partitions: its piece of the input, in HDFS
> - then line 5 for that partition
> - the other 99 partitions of `errors` are still cached

> [!NOTE]
>
> **Q. Quiz: What is an RDD?**
>
> **A: distributed collection of objects on disk**
>
> **B: distributed collection of objects in memory**
>
> **C: distributed collection of objects in Cassandra** *(slide question)*
>
> A, B, C ✅: an RDD is **5 properties**, wherever its data is.

## 2. Spark Architecture

<img src="assets/lec11-architecture.png" alt="Architecture" style="zoom:40%;" />

- ==**SparkContext**==: tells the framework where to find the cluster, and creates RDDs.
- Cluster manager: standalone, Mesos, YARN, Borg, Kubernetes.
  - today: only standalone, **YARN** and **Kubernetes**

> [!NOTE]
>
> **Q. How memory is managed in Spark?** *(slide question)*
>
> <img src="assets/lec11-memory.png" alt="Memory" style="zoom:40%;" />
>
> **Moving boundary** between the cached RDDs (LRU) and the shuffle's intermediate buffer.

> [!NOTE]
>
> **Q. (I) Discuss the main motivation behind Hadoop YARN.**
>
> - original Hadoop can **only run MapReduce** → YARN handles **scheduling and resource requests** for any distributed app
> - one cluster for all frameworks → 1) **maximize utilization**, 2) **share data** between frameworks
>
> **(II) Discuss a main feature of YARN.**
>
> **Two-level** scheduling:
>
> - the **Resource Manager** **allots containers** over the cluster
> - each job's **App Master** **requests** containers, **tracks** its tasks, **reruns** failed ones
>
> **(III) To migrate your new, better-than-MapReduce framework to YARN, which protocols would you have to develop?** *(CMU 15-719 Fa14 MT)*
>
> 1. App Master ↔ Resource Manager: **request** containers
> 2. App Master ↔ Node Managers: **launch** the tasks in them
> 3. tasks → App Master: report status, so it **tracks** them and **reruns** failed ones

> [!NOTE]
>
> **Q. (I) Name and explain two limitations of Hadoop 1.0 MapReduce that led to the development of YARN.**
>
> Any two:
>
> 1. it can **only run MapReduce**: other frameworks need their own clusters
> 2. **static partitioning** of machines among those clusters → **poor utilization**
> 3. one master, the **JobTracker**, schedules every job's tasks → **scalability bottleneck**
>
> **(II) How does YARN handle a failed worker node in a MapReduce job?** *(CMU 15-719 Fa13 MT, ETH Big Data Exercise 8)*
>
> The job's **App Master** **tracks** its tasks and **reruns** the node's, in containers requested from the Resource Manager.

> [!NOTE]
>
> **Q. For each task, say which YARN component is responsible: Resource Manager, App Master or Node Manager.**
>
> **(a) Asking for the resources an application needs.**
>
> **App Master**: **requests** containers from the Resource Manager.
>
> **(b) Tracking the status and progress of running applications.**
>
> **App Master**: **tracks** its tasks.
>
> **(c) Launching a new job.** *(ETH Big Data Exercise 8)*
>
> **All three**:
>
> 1. the **Resource Manager** allots a container for the job's App Master
> 2. the **App Master** requests containers for the tasks
> 3. the **Node Managers** launch them

> [!NOTE]
>
> **Q. Match each component with its typical number of instances in a cluster.**
>
> - **Components: (1) Resource Manager, (2) App Master, (3) Node Manager, (4) Container**
> - **Numbers: (a) one per cluster, (b) one per node, (c) many per cluster, but usually not one per node, (d) many per node** *(ETH Big Data Exercise 8)*
>
> | Component | Number |
> |---|---|
> | (1) Resource Manager | (a) one per cluster |
> | (2) App Master | (c) one per job → many per cluster |
> | (3) Node Manager | (b) one per node |
> | (4) Container | (d) many per node |

> [!NOTE]
>
> **Q. (I) Describe the life cycle of a MapReduce job in YARN.**
>
> 1. the client submits the job to the **Resource Manager**
> 2. the Resource Manager allots a container for the job's **App Master**
> 3. the App Master **requests** containers for the map and reduce tasks
> 4. the **Node Managers** **launch** the tasks in them
> 5. the App Master **tracks** its tasks until the job ends
>
> **(II) How does Hadoop YARN tolerate faults?** *(CMU 15-719 Fa13 practice MT)*
>
> - failed task: the **App Master** **reruns** it in a new container
> - failed node: its **Node Manager** stops **reporting** node status → the App Masters rerun its tasks on other nodes
> - failed App Master: the **Resource Manager** restarts it

> [!NOTE]
>
> **Q. Spark driver: What's happening to the functions?** *(slide question)*
>
> They become **physical operators** in a **DAG**.

- **Beware of the collection action**: `collect()` brings the whole RDD into the driver.

## 3. Execution

> [!NOTE]
>
> **Q. Name one transformation that results in a narrow dependency, and draw a DAG showing how it acts on the RDDs and their partitions.** *(Buffalo CSE 4/587 Fa22 final)*
>
> **`map`**: a parent partition feeds **at most one** child partition → **pipelined** in one stage.
>
> ```text
> A (parent)        B = A.map(f)
> P1: 1 2  ──────►  P1': f(1) f(2)
> P2: 3 4  ──────►  P2': f(3) f(4)
> P3: 5 6  ──────►  P3': f(5) f(6)
> ```

> [!NOTE]
>
> **Q. Name one transformation that results in a wide dependency, and draw a DAG showing how it acts on the RDDs and their partitions.** *(Buffalo CSE 4/587 Fa22 final)*
>
> **`groupByKey`**: a parent partition feeds **several** child partitions → **shuffle** → a **stage boundary**.
>
> ```text
> A (parent)                                    B = A.groupByKey()
> P1: (a,1) (b,2) ─┐
> P2: (a,3) (b,4) ─┼─ shuffle by hash(key) ─┬─► P1': (a, [1, 3, 5])
> P3: (a,5) (b,6) ─┘                        └─► P2': (b, [2, 4, 6])
> ```

> [!NOTE]
>
> **Q. Some dependencies, such as `join`, are sometimes wide and sometimes narrow. (`join` brings together the records of its two key-value input RDDs that share the same key.)**
>
> **Circle the single answer that best explains when `join` is wide and when it is narrow:**
>
> A. narrow when executed lazily, wide when forced to materialize by an action such as `collect()`
>
> B. narrow when its two input RDDs resulted from narrow dependencies, wide otherwise
>
> **C. narrow when both preceding RDDs are partitioned by key in the same way and the join is on that key, wide otherwise**
>
> D. narrow when the preceding RDD is persistent, wide otherwise
>
> E. none of the above *(MIT 6.824 2022 Exam 2)*
>
> C ✅: **co-partitioned** inputs → a parent partition feeds **at most one** child partition, no shuffle.

> [!NOTE]
>
> **Q. Transformations can be classified by:**
>
> - **arity: unary (one input RDD) or binary (two)**
> - **input type: any values, or key-value pairs only**
> - **dependency:**
>   - **narrow: each output partition can be computed from a single input partition, with no communication between nodes, like the map phase of MapReduce**
>   - **wide: needs data from many input partitions, hence a shuffle over the network**
>
> **(1) Without running any code, classify `filter`, `map`, `flatMap`, `distinct`, `union`, `intersection`, `reduceByKey`, `groupByKey`, `sortByKey`, `mapValues`, `join` on all three dimensions.**
>
> | | Any values | Key-value pairs |
> |---|---|---|
> | **Unary** | narrow: `filter`, `map`, `flatMap`<br>wide: `distinct` | narrow: `mapValues`<br>wide: `reduceByKey`, `groupByKey`, `sortByKey` |
> | **Binary** | narrow: `union`<br>wide: `intersection` | `join`: narrow if both inputs are **co-partitioned**<br>wide otherwise |
>
> > The key lists `join` as wide only: its test inputs weren't co-partitioned.
>
> **(2) Explain why `union` is narrow while `intersection` is wide, although both combine two RDDs.** *(ETH Big Data Exercise 8)*
>
> - `union`: a parent partition feeds **at most one** child partition
> - `intersection`: equal elements must meet in **one partition** → **shuffle**

<img src="assets/lec11-stages.png" alt="Stages" style="zoom:40%;" />

B is cached (black), so only stages 2 and 3 run.

> [!NOTE]
>
> **Q. Circle the true statements (there may be more than one):**
>
> **A. A wide dependency requires data to be moved across the network, while a narrow dependency does not.**
>
> B. A narrow dependency can be executed lazily, while a wide dependency must be executed immediately.
>
> C. A narrow dependency requires its input RDD data to be key/value pairs, while a wide dependency's input can be arbitrary records.
>
> D. A narrow dependency is likely to execute more slowly than a wide dependency.
>
> **E. If a worker fails, narrow RDD partitions for which it was responsible may have to be recomputed starting with the original inputs.** *(MIT 6.824 2022 Exam 2)*
>
> - A ✅: wide → **shuffle**, narrow → **pipelined** in one stage
> - B ❌: all transformations run **lazily**: only a recipe until an action
> - C ❌: `map` is narrow on any records
> - D ❌: narrow is **pipelined** in one stage, wide needs a **shuffle**
> - E ✅: **replay the lineage** to recompute lost partitions, back to the original inputs

> [!NOTE]
>
> **Q. (a) How to assign tasks to executors?**
>
> By **data locality**: move computation close to data, first to a node with the partition **in memory**.
>
> **(b) Spark adopts delay scheduling. Why it works?** *(slide question)*
>
> Tasks are **short-running** and **many** → the wait **shouldn't take long**.

> [!NOTE]
>
> **Q. During the execution of a Spark program, what does the number of tasks in a stage depend on? Pick the single most important option and explain.**
>
> (a) The number of records in the RDDs that the stage operates on
>
> **(b) The number of partitions of those RDDs**
>
> (c) The number of CPU cores in the Spark cluster
>
> (d) The memory size provisioned for each Spark executor *(CMU 15-719 Sp17 Exam 1)*
>
> (b) ✅: **task**: a unit of work to execute in an executor thread, **one for each partition**.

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
> **(3) How many tasks run in each stage?** *(ETH Big Data Exercise 8)*
>
> One **task** for each partition: **4** in stage 1, **2** in stage 2.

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
> **Q. Assume that the list `files` holds 2 files and that `fullOuterJoin` is a transformation with a narrow dependency.**
>
> ```python
> 1  result = None
> 2  for file in files:
> 3      start = sc.textFile(file)
> 4      middle = start.flatMap(lambda x: x.split(' ')) \
> 5                    .map(lambda x: (x, 1)) \
> 6                    .reduceByKey(lambda a,b: a + b)
> 7
> 8      if result == None:
> 9          result = middle
> 10     else:
> 11         result = result.fullOuterJoin(middle)
> 12 result.collect()
> ```
>
> **(a) Draw the lineage graph of `result` just before the call to `result.collect()`, with nodes for all intermediate RDDs, even unnamed ones.**
>
> ```text
> line             word        (word, 1)     (word, count)
> textFile(f1) ──► flatMap ──► map ══► reduceByKey ─┬─► fullOuterJoin = result
> textFile(f2) ──► flatMap ──► map ══► reduceByKey ─┘   (word, (count 1, count 2))
> ```
>
> 9 RDDs: 4 per file, plus the join's.
>
> **(b) How many stages will the DAG be broken into? Draw the stage boundaries.**
>
> **3**: a **stage boundary** at the **shuffle** (══) of each `reduceByKey`.
>
> - stages 1, 2: `textFile`, `flatMap`, `map` of one file
> - stage 3: both `reduceByKey`s and the narrow `fullOuterJoin`
>
> **(c) Excluding line 11, identify:**
>
> **(i) a transformation with a wide dependency**
>
> `reduceByKey` (line 6)
>
> **(ii) one with a narrow dependency**
>
> `flatMap` (line 4) or `map` (line 5)
>
> **(iii) an action**
>
> `collect` (line 12)
>
> **(d) How many jobs will the code run?**
>
> **1**: one **job** per action, `collect()`.
>
> **(e) What algorithm does it implement?** *(Buffalo CSE 4/587 Fa22 final)*
>
> **Word count** of each file, joined by word, `None` where a file lacks the word.

## 4. Shuffle

> [!NOTE]
>
> **Q. (a) How shuffle is implemented in Spark?**
>
> - **sort**, the default since 1.2.0: each mapper writes a **single file**, ordered by reducer id
> - **hash**, the default before 1.2.0, removed in 2.0: each mapper writes a file **per reducer**
>
> **(b) Hash shuffle: $\boldsymbol{M \times R}$ total files shuffled, e.g., 46k mappers and 46k reducers generate 2b files on a Yahoo! cluster.**
>
> **Could this be a problem?** *(slide question)*
>
> ✅: it **doesn't scale** with large $M$ and $R$: many files → **random I/O**, 100 times slower.

> [!NOTE]
>
> **Q. (a) Where are the combiners in Spark?**
>
> In the mapper's hash table, `AppendOnlyMap`: each new value is **combined in place** with its key's value.
>
> **(b) Wanna customize your own "combiner" logic?** *(slide question)*
>
> **`combineByKey`**

> [!NOTE]
>
> **Q. A PageRank job runs on two workers, and one Worker process is killed halfway. Explain the changes.** *(HW4, 2024 HW4)*
>
> 1. its running tasks, cached partitions and shuffle files are lost
> 2. the DAG scheduler **resubmits failed stages**: **replay the lineage** to recompute lost partitions
> 3. **same result, but slower**: work is redone, by one worker

> [!NOTE]
>
> **Q. `campus.txt` in HDFS has lines such as "SICS CSL", "KTH CSC", "UCL NET", "SICS DNA", ...**
>
> ```scala
> val file = sc.textFile("hdfs://campus.txt")
> val pairs = file.map(x => (x.split(" ")(0), x.split(" ")(1)))
> val groups = pairs.groupByKey()
> val uni = sc.parallelize(Seq(("SICS", 1), ("KTH", 2)))
> val joins = groups.join(uni)
> val sics = joins.filter(x => x.contins("SICS"))
> val list = sics.map(x => x._2)
> vali result = list.count
> ```
>
> **`contins` and `vali` are typos in the original; the filter keeps the records with key SICS.**
>
> **(a) Draw the lineage graph of the code.**
>
> ```text
> file ─map─► pairs ═groupByKey═► groups ─┬─join─► joins ─filter─► sics ─map─► list ─count─► result
> uni ════════════════════════════════════┘
> ```
>
> | RDD | One entry |
> |---|---|
> | `file` | `"SICS CSL"` |
> | `pairs` | `("SICS", "CSL")` |
> | `groups` | `("SICS", ["CSL", "DNA"])` |
> | `uni` | `("SICS", 1)` |
> | `joins`, `sics` | `("SICS", (["CSL", "DNA"], 1))` |
> | `list` | `(["CSL", "DNA"], 1)` |
>
> - wide (═): `groupByKey`, and `join` for `uni` only, since `groups` is already hash-partitioned by key
>
> **(b) Explain how Spark uses it to handle failures.** *(KTH ID2221 review 2)*
>
> **Replay the lineage** to recompute lost partitions:
>
> - narrow: recomputed from **its** parent partitions
> - wide: recomputed from **all** parent partitions
> - **no cost if nothing fails**

> [!NOTE]
>
> **Q. A big text file of lecture notes is stored in HDFS, and Spark runs this program on 100 machines:**
>
> ```scala
> 1 lines = spark.textFile(input_file)            // line
> 2 words = lines.flatMap(txt => txt.split(' '))  // w
> 3 kvwords = words.map(w => (w, 1))              // (w, 1)
> 4 counts = kvwords.reduceByKey((x,y) => x+y)    // (w, count)
> 5 counts.lookup("consistency")
> ```
>
> - **line 1 makes each machine read part of the file and split it into lines**
> - **line 2 splits each line into words**
> - **line 3 produces `(w, 1)` for each word**
> - **line 4 adds up the 1s per word, giving one `(word, count)` pair per word**
>
> **There are no calls to `persist()`.**
>
> **Just after all 100 machines finish their part of line 3, one machine crashes, and Spark must recover the part of `kvwords` that was in its memory.**
>
> **Then, just after all machines finish line 4, the machine holding the count for "consistency" crashes, and Spark must recover its part of `counts`.**
>
> **Which crash takes more work (computation and network communication) to recover from, and why?** *(MIT 6.824 2016 Exam 2)*
>
> **The second**, recovering `counts`:
>
> - `kvwords`: **narrow** → recomputed from **its** parent partitions: one machine's part of the file
> - `counts`: **wide** → recomputed from **all** parent partitions: pairs from all 100 machines, over the network

> [!NOTE]
>
> **Q. Ben finds this Spark (Scala) code for processing ad-click logs:**
>
> ```scala
> 1  // click logs: DATE,TIME,USER,AD_ID
> 2  clog_may = spark.textFile("hdfs:///prod/logs/2018/05/click*.log", 10)
> 3  clog_jun = spark.textFile("hdfs:///prod/logs/2018/06/click*.log", 10)
> 4  // ads: AD_ID,PRICE_PER_CLICK
> 5  ads = spark.textFile("hdfs:///proc/ads/current", 10)
> 6             .map(_.split(","))
> 7             .map(x => (x(0), x(2).toFloat))
> 8  // clogs: (AD_ID, USER)
> 9  clogs = clog_may.union(clog_jun)
> 10            .map(x => { val f = x.split(","); (f(3), f(2)) })
> 11            .persist()
> 12 // combined: (USER, PRICE_PER_CLICK)
> 13 combined = clogs.join(ads) // by AD_ID
> 14            .map(x => x._2)
> 15 // user_rev: (USER, aggregate click revenue)
> 16 user_rev = combined.reduceByKey((x, y) => x + y)
> 17 // save user with the maximum aggregate click revenue
> 18 user_rev.max().saveAsTextFile("hdfs:///tmp/top_revenue_user")
> ```
>
> **Field numbers and array indices are zero-based, `x._2` is the second element of a tuple, and the number passed to `textFile` is the number of partitions.**
>
> **(a) Spark builds a lineage graph of 11 RDDs for this code. For which operators will Spark shuffle data?**
>
> The **wide** ones, `join` and `reduceByKey`: equal keys must meet in **one partition**.
>
> - `join` (line 13): `clogs` and `ads` are not **co-partitioned** on `AD_ID`
> - `textFile`, `map`, `union`: narrow
>
> > The official key also lists `max`: wrong, an action sends results to the driver, with no shuffle.
>
> **(b) Alyssa proposes three MapReduce jobs instead:**
>
> - **the first runs lines 1–11 in its map phase and lines 12–14 in its reduce phase**
> - **the second runs an identity map phase and line 16 as its reduce phase**
> - **the third runs line 18 with a map and a reduce phase**
>
> **She argues that Spark gains only modestly over this. Where does Spark's performance gain come from?**
>
> **In-memory computing**:
>
> - MapReduce jobs share data only through **stable storage**: each of the 3 jobs writes HDFS for the next to read
> - Spark stores intermediate results **in memory** → **10–100 times faster than network/disk**
>
> **(c) Ben runs the code on his ten-server cluster, and a machine fails while processing a task of the `reduceByKey` step.**
>
> **The Spark scheduler assigned one task of each stage to each machine, and no further failures occur.**
>
> **Must Spark recompute none, some or all partitions of the `clogs` RDD? Explain.** *(MIT 6.824 2018 Exam 2)*
>
> **Some: only the failed machine's partition**:
>
> 1. the failed machine's shuffle files and cached `clogs` partition are lost
> 2. `reduceByKey` is **wide** → recomputed from **all** parent partitions, so the lost `join` partition too
> 3. that one needs the shuffle files of all `clogs` partitions: only the failed machine's is recomputed, from HDFS
>
> Line 7's `x(2)` is a typo for `x(1)`: an ads line has two fields.
>
> Line 18's `max()` compares the tuples by USER first, and the tuple it returns has no `saveAsTextFile`.

## 5. Spark vs. MapReduce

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
> *(review, 2024 review)*
>
> `3 0`
>
> - `odd`, an **accumulator**: tasks only **add** to it, only the **driver reads** it → **3** (1, 7, 3)
> - `even`, a global variable: changes at executors are **not sent to the driver** → **0**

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
> **(d) an iterative ML job whose data set is larger than the aggregate memory of the cluster's nodes** *(CMU 15-719 Sp16 Exam 1)*
>
> **Spark**: **cache in part**, **spill** the remaining partitions **to disk**.
>
> - an RDD spills only with `rdd.persist(StorageLevel.MEMORY_AND_DISK)`
>
> > The key says Spark often fails to run here.
> > With `cache()` alone, an RDD recomputes what doesn't fit, in every iteration.

> [!NOTE]
>
> **Q. A company's cluster runs HDFS with 1 PB of free disk space and 1 TB of free memory; no big-data processing framework is installed yet.**
>
> **For each future program, choose MapReduce or Spark and explain briefly:**
>
> **(1) a distributed sort of 100 GB of the company's weekly logs, run overnight, with the results picked up every morning;**
>
> **MapReduce**: one **batch** pass, no data is reused → nothing to cache.
>
> **(2) a word count over 10 TB of input from the company's web crawl, also run overnight;**
>
> **MapReduce**: one **batch** pass, no data is reused → nothing to cache.
>
> **(3) in-depth statistics (aggregation and regression) over 10 GB of the latest log data, run every 2 hours and as fast as possible.** *(Twente MBD Jan 2019)*
>
> **Spark**: **in-memory computing**: the 10 GB fit in memory and are cached for reuse by every iteration.

> [!NOTE]
>
> **Q. Why is fault tolerance an important aspect of big-data computations?**
>
> **Failures are the norm** → reliability has to come from the software: a long job on thousands of computers must survive them.
>
> **Compare the fault-tolerance mechanisms of MapReduce and Spark to each other ("compare" means compare, not present each one by itself; at most 300 words).** *(Linköping BDA Jun 2020)*
>
> | | MapReduce | Spark |
> |---|---|---|
> | **Mechanism** | **replication** in HDFS, failed tasks rerun | **lineage**: recompute lost partitions |
> | **Cost if nothing fails** | disk I/O for every replica | **no cost** |
> | **Cost of a failure** | only the failed tasks | narrow: **its** parent partitions<br>wide: **all** parent partitions |
>
> Both rerun **deterministic** functions, so the result is the same.

## 6. DataFrames and Spark SQL

- ==**DataFrame API**==: a **domain-specific language** (DSL), ==**Spark SQL**==: a **SQL-like** interface.
  - anything one can do, the other can too
  - a SQL query goes through `spark.sql(...)`, which **returns a DataFrame**
    - `spark`: the ==**SparkSession**==, in place of SQLContext and HiveContext since Spark 2.0

```python
young = users.filter(users["age"] < 21)
young.select(young["name"], young["age"] + 1)  # (name, age + 1)
young.groupBy("gender").count()                # (gender, count)

df.groupBy("name").avg("age").collect()        # (name, avg(age))
df.createOrReplaceTempView("people")
spark.sql("SELECT name, avg(age) FROM people GROUP BY name").show()
```

> The slides' `df.registerTempTable("people")` and `sqlContext.sql(...)` are the two calls' names before Spark 2.0.

> [!NOTE]
>
> **Q. Three Spark DataFrames are read from CSV files, all columns as strings:**
>
> - **`students(ID, Name, Semester, Supervisor)`**
> - **`enrollments(StudentID, CourseID, Credits)`**
> - **`courses(ID, Title, Teacher, Topic)`**
>
> **Use the DataFrame API, no SQL.**
>
> **List all students who did not finish their studies in 10 semesters (`Semester > 10`) with their supervisors, anonymizing the names with a `hash()` call on `Name`.**
>
> **The result must have the schema `(HashedName, Supervisor)` and be copied into a local variable of the driver.** *(HPI DDM 2021)*
>
> ```python
> from pyspark.sql import functions as F
>
> late = students.filter(students["Semester"].cast("int") > 10)  # Semester > 10
> hashed = F.hash("Name").alias("HashedName")                    # a column
> anon = late.select(hashed, "Supervisor")                       # (HashedName, Supervisor)
> result = anon.collect()                                        # rows to the driver
> ```

> [!NOTE]
>
> **Q. `dataset = spark.read.json(path)` has the columns `choices`, `country`, `date`, `guess`, `sample`, `target`.**
>
> **With the DataFrame API and then in Spark SQL:**
>
> - **(1) The number of games where the guessed language and the target language are both Maltese.**
>
> ```python
> m = dataset.filter(dataset["guess"] == "Maltese")  # all 6 columns
> m.filter(m["target"] == "Maltese").count()
>
> dataset.createOrReplaceTempView("games")
> spark.sql("""SELECT COUNT(*) FROM games
>     WHERE guess = 'Maltese' AND target = 'Maltese'""").show()
> ```
>
> - **(2) The number of distinct target languages.** *(ETH Big Data Exercise 9)*
>
> ```python
> dataset.select("target").distinct().count()  # (target), each once
>
> spark.sql("SELECT COUNT(DISTINCT target) FROM games").show()
> ```

**Catalyst** optimizes a query on its way to RDDs:

<img src="assets/lec11-catalyst.png" alt="Catalyst" style="zoom:40%;" />

> [!NOTE]
>
> **Q. Inefficient transformation chain:**
>
> ```python
> joined = users.join(events, users.id == events.uid)
> filtered = joined.filter(events.date >= "2015-01-01")
> ```
>
> **(a) What's the problem?**
>
> **Join before filter**: the expensive join runs on rows the filter then drops.
>
> **(b) Optimized plan: push filter down. Can we do a better job?** *(slide question)*
>
> ✅, with intelligent data sources: the source filters, e.g. RDBMS via JDBC.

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
> **Q. A short quiz on practical Spark:**
>
> **(a) Is an RDD partition big data?**
>
> ❌: it is the part **one task** works on, e.g. one HDFS block.
>
> **(b) Give two ways in which the Spark map operation differs from the MapReduce map task.**
>
> 1. Spark's `map` runs **lazily**: only a recipe until an action. A map task runs at once.
> 2. Spark's `map` is **pipelined** within a stage, in memory. A map task writes its output to local disk.
>
> **(c) What is a task in Spark vocabulary?**
>
> A unit of work to execute in an executor thread, **one for each partition**.
>
> **(d) Why is a Spark join expensive?**
>
> **Wide** dependency → **shuffle**: equal keys must meet in **one partition** → data crosses the network.
>
> **(e) If a join is really needed, what can the programmer do to make it less expensive?** *(Twente MBD Jan 2018)*
>
> 1. **co-partition** both RDDs → the `join` **avoids the shuffle**
> 2. **filter before the join**
> 3. a small table: a **broadcast variable**, sent to each executor **only once**

> [!NOTE]
>
> **Q. On the design of Spark:**
>
> **(a) What design choices might make a Spark program faster than MapReduce code that does the same calculations?**
>
> 1. **in-memory computing**: frequently used RDDs are cached for reuse
> 2. **lazy** → the DAG scheduler optimizes the whole program:
>    - **pipelines** operations within a stage
>    - picks **join algorithms** by partitioning → fewer shuffles
>    - **reuses cached data**
> 3. lower overhead for starting jobs: map-map (MM) is one job, not **2 jobs** through **stable storage**
>
> **(b) The input data is in a simple .csv format. What design choices might make a Spark SQL program faster than a core Spark program doing the same calculations on the same input?**
>
> - DataFrame: an **RDD with schema**, optimized by **Catalyst**, e.g. **pushes filters down**
> - RDD: **opaque** data, hard to optimize, slow on non-JVM languages like Python
>
> **(c) Execution in Spark is lazy. Which of these DataFrame operations would trigger an execution of the program?**
>
> **Explain briefly: `df.write.save()`, `df.groupby()`, `df.show()`, `df.coalesce()`, `df.drop()`, `df.select()`.** *(Twente MBD Feb 2022, ETH Big Data Exercise 8, Buffalo CSE 4/587 Fa22 final, Linköping BDA Jan 2017)*
>
> - ✅: `df.write.save()`, `df.show()`: **actions**: they execute the recipe
> - ❌: `df.groupby()`, `df.coalesce()`, `df.drop()`, `df.select()`: **transformations**: **lazily**, only a recipe
