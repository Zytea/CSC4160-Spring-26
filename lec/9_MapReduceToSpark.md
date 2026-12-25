# Lec 9: MapReduce to Spark

## Exam Facts

- **Hadoop is way too low level** → a **higher-level language**, **compiled** into MapReduce jobs:
  - ==**Hive**==: SQL, ==**Pig**==: scripts
  - ==**programming at a high level**==: specify **"what"**, let the system figure out **"how"**
  - slower, but C can be slower than assembly too: **productivity** over **efficiency**
- A **database** can't keep up: **load, index and aggregation** of a day's 400 GB took over 24 hours.
- ==**Data-parallel dataflow language**==: applies transformations to a collection of **records**, so it needs:
  1. per-record processing → **map**
  2. grouping of partial results → intermediate **(key, value)** pairs
  3. a computation for each key → **reduce**
- MapReduce is a restrictive model for **batch** jobs:
  - a job is **one map, one reduce** → map-map (MM), map-reduce-reduce (MRR) need **2 jobs**
  - jobs share data only through **stable storage** → **disk I/O is way too slow**
  - → slow for **iterative** machine learning and **interactive** analytics
- ==**Spark**== stores intermediate results **in memory** as ==**Resilient Distributed Datasets (RDDs)**==.
  - ==**in-memory data sharing**==: **10–100 times faster than network/disk**
- ==**Memory hierarchy**==: higher levels are **faster**, lower levels are **larger and cheaper**.
  - serves programs that **reuse the same data**, kept in the higher levels

Spark has a **rich set of operations**, not only map and reduce:

| Family | Operators |
|---|---|
| **map-like** | `map`, `filter`, `flatMap`, `mapPartitions` |
| **reduce-like** | `groupByKey`, `reduceByKey`, `aggregateByKey` |
| **sort** | `sortByKey` |
| **join-like** | `join` → `(K, (V, W))`, `cogroup` → `(K, (Iterable[V], Iterable[W]))` |
| **set-ish** | `union` keeps duplicates<br>`intersection`, `distinct` drop them<br>`cartesian` |

## 1. Higher-Level Languages

> [!NOTE]
>
> **Q. Briefly explain how Hive improves programmer productivity compared with MapReduce.** *(Buffalo CSE 4/587 Fa22 final)*
>
> - **Hadoop is way too low level** → a **higher-level language** (Hive: SQL), **compiled** into MapReduce jobs
> - **programming at a high level**: specify **"what"**, let the system figure out **"how"**

> [!NOTE]
>
> **Q. Why not just use a database?** *(slide question)*
>
> It can't keep up: **load, index and aggregation** of a day's 400 GB took over 24 hours.

> [!NOTE]
>
> **Q. But isn't Pig slower?** *(slide question)*
>
> ✅, but C can be slower than assembly too: **productivity** over **efficiency**.

## 2. Why MapReduce Is the Way It Is

> [!NOTE]
>
> **Q. MapReduce workflows:**
>
> ```text
> HDFS ─► map ─► reduce ─► HDFS ─► map ─► reduce ─► HDFS
> ```
>
> **What's wrong?** *(slide question)*
>
> - a job is **one map, one reduce** → map-map (MM), map-reduce-reduce (MRR) need **2 jobs**
> - jobs share data only through **stable storage** → **disk I/O is way too slow**

## 3. In-Memory Data Sharing

> [!NOTE]
>
> **Q. Explain why Spark is considered "in-memory" compared with Hadoop.** *(CMU 15-719 Sp17 Exam 1)*
>
> - Hadoop jobs share data only through **stable storage** → **disk I/O is way too slow**
> - Spark stores intermediate results **in memory** as RDDs → **10–100 times faster than network/disk**
>
> <img src="assets/lec9-in-memory.png" alt="In-memory data sharing" style="zoom:40%;" />
>
> Iterations and queries share the data in memory.

> [!NOTE]
>
> **Q. Why is Spark more suitable than MapReduce for implementing many machine-learning algorithms?** *(Linköping BDA Jun 2018)*
>
> Machine learning is **iterative**: every iteration reads the same data.
>
> - MapReduce jobs share data only through **stable storage** → **disk I/O is way too slow**
> - Spark stores intermediate results **in memory** → **10–100 times faster than network/disk**

> [!NOTE]
>
> **Q. Memory hierarchy:**
>
> **(a) Explain, including an annotated drawing, the principle of the memory hierarchy as used in modern server computers.**
>
> <img src="assets/lec9-memory.png" alt="Memory hierarchy" style="zoom:40%;" />
>
> Higher levels are **faster**, lower levels are **larger and cheaper**.
>
> **(b) What is the purpose of the memory hierarchy in computer architecture, which kinds of programs are expected to benefit from it, and why?** *(Linköping BDA Jun 2018)*
>
> - purpose: the **speed** of the higher levels with the **size and cost** of the lower ones
> - it serves programs that **reuse the same data**, e.g. iterations: the data is kept in the higher levels

## 4. Spark Operators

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
> **Q. The lecture called MapReduce the "Swiss Army knife" of distributed parallel big-data computing over distributed files.**
>
> **(a) Why (at most 50 words)?**
>
> - programmers specify only **map** and **reduce**, which fit any data-parallel computation
> - the **execution framework** handles everything else: scheduling, data distribution, synchronization, errors and faults
>
> **(b) Explain how the Spark programming interface differs, and what the benefit could be (at most 150 words).** *(Linköping BDA Jun 2020)*
>
> - a **rich set of operations**, not only map and reduce: map-like, reduce-like, sort, join-like, set-ish
>   - → many steps in **one program**, easier to write
> - intermediate results stay **in memory** → **10–100 times faster than network/disk**
