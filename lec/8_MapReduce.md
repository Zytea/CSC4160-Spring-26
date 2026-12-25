# Lec 8: MapReduce

## Exam Facts

- ==**Divide and conquer**==: **partition** the work among workers, then **combine** their results.
  - problems: 1) **communication between workers**, 2) **access to shared resources**
  - → we need a **synchronization mechanism**
- ==**MapReduce**==: a programming model from **functional programming**. Programmers specify:
  - **map** `(k1, v1) → [<k2, v2>]`: extract something from each record
  - **combine** `(k2, [v2]) → <k2, v2>`, optional
  - **partition** `(k2, # of partitions) → partition for k2`, optional, often `hash(k2) mod R`
  - **reduce** `(k2, [v2]) → [<k3, v3>]`: aggregate, summarize, filter, or transform
    - **all values with the same key are sent to the same reducer**
    - **keys arrive at each reducer sorted**, with no order across reducers
- The ==**execution framework**== handles everything else, on top of a **distributed filesystem**:
  1. **scheduling**: assigns workers to map and reduce tasks
  2. **data distribution**: moves processes to data
     - run a map task on a node holding its split, else in the same rack
  3. **synchronization**: gathers, sorts, and shuffles intermediate data
  4. **errors and faults**: detects worker failures and restarts
- ==**Job execution**==:
  1. **map** tasks, one per input split, read HDFS and emit pairs into a **memory buffer**
  2. the pairs are sorted, **combined**, and **spilled** to **local disk**, one partition per reducer
  3. ==**shuffle**==: each reducer fetches its partition from every mapper, over the **network**
  4. **reduce** tasks merge and sort by key, reduce, and write HDFS
  - ==**barrier**==: no reduce can start until map is complete, but shuffling can begin earlier
- **Counts**: $R$ reducers → $R$ output files, one `reduce()` call per **distinct key**.
- **Fault tolerance**: detect a failed worker by **heartbeat** → **reschedule its tasks** on other machines.
  - in-progress ones, and **completed maps**: their output was on its **local disk**
  - safe, since functions are 1) **deterministic**, 2) with **no side effects**:
    - they **never modify existing datasets**, but **create new ones**
- ==**Stragglers**==: tasks that take a long time to execute: bug, flaky hardware, or poor partitioning.
  - ==**backup tasks**==: when done with most tasks, reschedule any remaining executing tasks
    - the first copy to finish wins
    - fix flaky hardware, not poor partitioning: the copy gets the same data
- No **ideal scaling**: synchronization requires communication, **communication kills performance**.
  - → **reduce intermediate data via local aggregation**: combiners or in-mapper combining
- ==**Combiner**==: a mini-reducer that runs in memory on each map task's output → **reduces network traffic**.
  - **may be run 0, 1, or multiple times** → **should not affect correctness**:
    - takes and emits **the map output type**
    - **commutative and associative**, or **the order matters** and the results are indefinite:
      $$
      g(x, y) = g(y, x) \qquad g(g(x, y), z) = g(x, g(y, z))
      $$
  - the reducer can be the combiner only if it meets both: sum ✅, mean ❌
  - mean: pass (sum, count) pairs, divide only in the reducer
- ==**In-mapper combining**==: merge the combiner into the mapper by **preserving state across map calls**.
  - ➕ speed
  - ➖ explicit memory management required

## 1. Why a Framework

> [!NOTE]
>
> **Q. Parallelization challenges:**
>
> - **How do we assign work units to workers?**
> - **What if we have more work units than workers?**
> - **What if workers need to share partial results?**
> - **How do we aggregate partial results?**
> - **How do we know all the workers have finished?**
> - **What if workers die?**
>
> **What's the common theme of all of these problems?** *(slide question)*
>
> Problems: 1) **communication between workers**, 2) **access to shared resources** → we need a **synchronization mechanism**

## 2. Programming Model

<img src="assets/lec8-fold.png" alt="Map and fold" style="zoom:40%;" />

Map squares each $x_i$, fold adds them up.

> [!NOTE]
>
> **Q. Ideal for parallelization. What if a worker fails?** *(slide question)*
>
> **Do the work again, on some other machines**: functions **never modify existing datasets**.

> [!NOTE]
>
> **Q. Can we apply any function? What if $\boldsymbol{g(x, y) = x - y}$?** *(slide question)*
>
> ❌: **the order matters** and the results are indefinite → $g$ must be **commutative and associative**.

<img src="assets/lec8-mapreduce.png" alt="Map, shuffle, reduce" style="zoom:50%;" />

Shuffle and sort: `c` gets `[2, 3, 6, 8]`.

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

- **Reverse graph edges**: map emits `(n, node)` per neighbor `n`, reduce lists them.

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

> [!NOTE]
>
> **Q. Give an example of a computation that can be expressed in parallel with the MapReduce programming model but needs no Reduce functionality, and justify.**
>
> **High-level description or pseudocode, no code details.** *(Linköping BDA Jan 2017)*
>
> **Filtering**, e.g. a distributed grep: map **extracts something from each record**, the matching lines.
>
> Each output needs only **one input record** → no values to group by key.

> [!NOTE]
>
> **Q. True or false: The Map step of MapReduce provides a way to store and retrieve items according to their keys.** *(CMU 15-440 2011 final)*
>
> ❌: **map** extracts something from each record, and the **shuffle** groups the pairs by key.

## 3. Execution Framework

> [!NOTE]
>
> **Q. The execution framework handles everything else. What's "everything else"?** *(slide question)*
>
> 1. **scheduling**: assigns workers to map and reduce tasks
> 2. **data distribution**: moves processes to data
> 3. **synchronization**: gathers, sorts, and shuffles intermediate data
> 4. **errors and faults**: detects worker failures and restarts

> [!NOTE]
>
> **Q. Define function, task and phase in MapReduce, and say for each whether it exists for map, reduce and combine.** *(ETH Big Data Exercise 7)*
>
> | | Definition | Map | Reduce | Combine |
> |---|---|:---:|:---:|:---:|
> | **Function** | computes output pairs from input pairs | ✅ | ✅ | ✅ |
> | **Task** | the function calls on one partition of the data, run by one worker | ✅ | ✅ | ❌: runs inside each map task |
> | **Phase** | all tasks of one kind | ✅ | ✅ | ❌: during the map phase |

### 3.1 Combiner and Partitioner

> [!NOTE]
>
> **Q. The combiner is optional in MapReduce (be thorough):**
>
> **(a) What does it do?**
>
> A mini-reducer that runs in memory on each map task's output → **reduces network traffic**.
>
> **(b) Why can it be omitted from a correctness point of view?**
>
> It **may be run 0, 1, or multiple times** → it **should not affect correctness**.
>
> **(c) In what kinds of scenarios is it beneficial to use a combiner, and why?** *(Linköping BDA Jan 2017, Jun 2020, UT Arlington CSE 6331 Su12 quiz 2)*
>
> - each map task emits **many pairs per key** → **reduce intermediate data via local aggregation**
> - the function is **commutative and associative**

> [!NOTE]
>
> **Q. In a MapReduce phase with $\boldsymbol{M}$ mapper and $\boldsymbol{R}$ reducer nodes, each reducer node handles $\boldsymbol{\frac{1}{R}}$ of the intermediate key-value pairs by default. (✅/❌)** *(CMU 15-440 Fa16 MT2)*
>
> ✅: `hash(k2) mod R` gives each reducer $\frac{1}{R}$ of the keys, so of the pairs only on average: a hot key overloads its reducer.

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
> E. all of the above take the same time *(MIT 6.5840 2023 Exam 1)*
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

> [!NOTE]
>
> **Q. The MapReduce paper partitions the intermediate keys among the $\boldsymbol{R}$ reduce tasks with `hash(key) mod R`.**
>
> **Thea runs the paper's word-count job on 10 worker machines with $\boldsymbol{M = 20}$ and $\boldsymbol{R = 40}$: no failures, a reliable network, no slow machines and no competing work.**
>
> **The map input is 20 pieces of 16 MB each.**
>
> **By mistake, her `hash(key)` always returns 1. Compared with a well-behaved hash function, what is the effect? Circle the single best answer.**
>
> A. The job produces incorrect final output.
>
> B. 10 times as much total CPU time is needed for the reduce phase.
>
> **C. 10 times as much total wall-clock time is needed for the reduce phase.**
>
> D. 40 times as much total CPU time is needed for the reduce phase.
>
> E. 40 times as much total wall-clock time is needed for the reduce phase.
>
> F. The job never completes. *(MIT 6.5840 2025 Exam 1)*
>
> C ✅: every key goes to one reducer → one worker does all the reduce work, which 10 workers shared.
>
> - A ❌: **all values with the same key are sent to the same reducer** → correct output
> - B, D ❌: the same total work
> - E ❌: a good hash spreads the work over the 10 workers, not 40
> - F ❌: it completes, only slower

### 3.2 Job Execution

<img src="assets/lec8-timeline.png" alt="Timeline" style="zoom:40%;" />

Read $i.j$: reducer $i$ fetches map $j$'s output while other maps run.

> [!NOTE]
>
> **Q. A figure of the MapReduce paper plots, for a job that sorts a terabyte on 1,800 machines, the rate at which maps read their input, shuffle intermediate data, and reduces write their output, over time.**
>
> **Only this job uses the machines, and nothing fails.**
>
> **The maps read their input until about 200 s, and the shuffle starts at about 20 s. Why does the shuffle begin long before the map phase has finished?**
>
> **a. There are more map tasks ($\boldsymbol{M = 15{,}000}$) than machines.**
>
> b. There are more reduce tasks ($R = 4{,}000$) than machines.
>
> c. There are more map tasks than reduce tasks.
>
> d. The aggregate network throughput is smaller than the aggregate disk throughput.
>
> e. The map tasks consume more CPU time than the reduce tasks. *(MIT 6.5840 2024 Exam 1)*
>
> - a ✅: maps run in **waves** of 1,800, and shuffling can begin with the first wave's output
> - b–e ❌: none lets map output leave before map is complete

<img src="assets/lec8-execution.png" alt="Job execution" style="zoom:40%;" />

> [!NOTE]
>
> **Q. Why is it important to consider (operand) data locality when scheduling tasks, such as the mapper tasks of a MapReduce program, to the nodes of a cluster?** *(Linköping BDA Jun 2018)*
>
> **Move processes to data**: run a map task on a node holding its split, else in the same rack.
>
> - it reads the **local disk**, not the **network**
> - **communication kills performance**

### 3.3 Fault Tolerance and Stragglers

> [!NOTE]
>
> **Q. A Hadoop job with $\boldsymbol{M}$ tasks runs on a cluster with $\boldsymbol{N}$ task slots.**
>
> **(i) The process running a map task crashes: how is the failure detected and what does Hadoop do?**
>
> - its worker reports the failure in its next **heartbeat**
> - the master **reschedules the task**, which reads its split from HDFS again
>
> **(ii) The hardware of a worker node fails: detection and recovery?** *(CMU 15-719 Fa14 MT)*
>
> 1. detect the failed worker by **heartbeat**: none arrives before a timeout
> 2. **reschedule its tasks** on other machines:
>    - in-progress ones, and **completed maps**: their output was on its **local disk**
>    - not completed reduces: their output is in HDFS

> [!NOTE]
>
> **Q. MapReduce stores map output on the map worker's local disk, and a reduce worker fetches it over the network directly from that worker; map input and reduce output are stored in the replicated file system GFS.**
>
> **MapReduce could instead have had map workers write their output to GFS, and reduce workers read it from there.**
>
> **Give the main performance and fault-tolerance advantages and disadvantages of that switch.** *(MIT 6.824 2015 Exam 2)*
>
> - ➕
>   - **fault tolerance**: completed maps needn't be rescheduled: their output is in GFS, not on a **local disk**
> - ➖
>   - **performance**: map output crosses the network to its replicas, and **communication kills performance**

> [!NOTE]
>
> **Q. MapReduce runs on a cluster of 100 computers and has its own mechanism for recovering from failed workers.**
>
> **In theory, you could replace it by replicating each worker with VMware FT: a primary/backup pair of virtual machines.**
>
> **Which makes more sense for coping with worker failure, and why?** *(MIT 6.824 2018 Exam 1)*
>
> **MapReduce's own mechanism**: **reschedule the failed worker's tasks** on other machines.
>
> - MapReduce: all 100 computers do useful work, and a failure costs only a rerun
> - VMware FT: each worker needs a backup → only **half** of them do useful work

> [!NOTE]
>
> **Q. A Hadoop job has $\boldsymbol{M}$ tasks on a cluster with $\boldsymbol{N}$ task slots, and the job accepts any input split size, so $\boldsymbol{M}$ can be changed.**
>
> **(i) Compare node-failure recovery during the map phase when $\boldsymbol{M \gg N}$ (fine-grained tasks) and when $\boldsymbol{M = N}$ (coarse-grained tasks).**
>
> - $M \gg N$: a failed node loses a few **short** tasks, rescheduled on many nodes in parallel → **fast recovery**
> - $M = N$: it loses one **big** task, rerun from scratch → up to about **twice** the map phase
>
> **(ii) How does Hadoop exploit locality in the map phase?** *(CMU 15-719 Fa13 MT)*
>
> **Move processes to data**: run a map task on a node holding its split, else in the same rack.

> [!NOTE]
>
> **Q. Systems such as MapReduce use speculative task replication to cut the tail of task execution times.**
>
> **Name one cause of slow task execution that it fixes and one that it does not, and explain.** *(CMU 15-719 Sp17 Exam 2)*
>
> - fixes **flaky hardware**: the copy runs on another machine and finishes first
> - not **poor partitioning**: the copy gets the same data

> [!NOTE]
>
> **Q. A MapReduce job is split into many tasks run by workers.**
>
> **Even with identical machines and tasks, a few tasks take much longer than the rest, and a map or reduce stage cannot complete until all its tasks do.**
>
> **Describe a technique that both Google's MapReduce and Hadoop use against this, and explain why it is safe and effective.** *(CMU 15-719 Sp17 Exam 1)*
>
> **Backup tasks**: when done with most tasks, reschedule any remaining executing tasks, the first copy to finish wins.
>
> - **safe**: functions are 1) **deterministic**, 2) with **no side effects** → every copy emits the same output
> - **effective**: it fixes flaky hardware, and few tasks remain → little extra work

> [!NOTE]
>
> **Q. What is the problem with skewed data in MapReduce, when the key distribution is skewed?** *(KTH ID2221 review 2)*
>
> **All values with the same key are sent to the same reducer** → a hot key makes its reducer a **straggler**.
>
> - **backup tasks** can't fix poor partitioning: the copy gets the same data
> - a **combiner** shrinks the hot key's pairs, a custom **partitioner** spreads the keys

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
> **(ii) How is a worker failure detected and recovered from?** *(CMU 15-719 Fa13 practice MT)*
>
> No **heartbeat** → the master **reschedules its tasks** on the other worker: in-progress ones and **completed maps**.

> [!NOTE]
>
> **Q. MapReduce hides much of the pain of ganging thousands of nodes together:**
>
> **(a) Name two important restrictions MapReduce places on map functions so that the framework can hide failures.**
>
> 1. **deterministic**: rerun on the same input, it emits the same pairs
> 2. **no side effects**: it **never modifies existing datasets**, but **creates new ones**
>
> **(b) What advantage does this give MapReduce over MPI for failure handling and recovery?**
>
> Only the failed worker's tasks are **rescheduled** on other machines: the job never restarts.
>
> **(c) What is the problem with straggler tasks (for example on a slower machine or one with buggy hardware), and how does MapReduce handle them?**
>
> - **barrier**: no reduce can start until map is complete → one straggler holds up the job
> - **backup tasks**: when done with most tasks, reschedule any remaining executing tasks
>
> **(d) MapReduce and GFS were designed to work together. What important optimization does GFS enable by exposing block replica locations through an API?** *(CMU 15-440 2011 final, Fa16 MT2)*
>
> **Move processes to data**: run a map task on a node holding its split.

> [!NOTE]
>
> **Q. Your map and reduce functions analyze how words are used in documents; each input document is a separate map task.**
>
> **Reduce needs each word's total count over all documents, so the map function connects to a database server and increments a per-word count for every word it sees, and reduce reads the count from the database when it needs it.**
>
> **You reset the counts to zero before each job and run one job at a time. Sometimes the counts read by the reduces are higher than the real number of occurrences.**
>
> **Why?** *(MIT 6.824 2014 Exam 1, 2022 Exam 1)*
>
> Map has a **side effect**, so running a map task **twice** counts its document's words twice:
>
> 1. its worker fails → the task is **rescheduled**
> 2. it is a **straggler** → a **backup task** runs too

> [!NOTE]
>
> **Q. Alyssa's MapReduce worker writes each map task's intermediate output directly to files named `mr-{map task index}-{reduce task index}`:**
>
> ```go
> outputName := fmt.Sprintf("mr-%d-%d", mapIndex, reduceBucket)
> file, _ := os.Create(outputName)
> // write data to file, piece by piece ...
> file.Close()
> ```
>
> **She ignored the advice to write to a temporary file and then call `os.Rename()`; the rest of her implementation is correct.**
>
> **`os.Create()` truncates an existing file, and the intermediate files live in a file system shared by all workers.**
>
> **Why is this code wrong? Describe a scenario in which a job produces incorrect results.** *(MIT 6.824 2020 Exam 1)*
>
> A straggler and its **backup task** write the same file:
>
> 1. W1 runs map task X slowly → a backup task runs on W2
> 2. W2 finishes `mr-X-Y`, and reduce task Y starts reading it
> 3. W1 reaches `os.Create()`, which **truncates** `mr-X-Y` → Y reads an empty or partial file
>
> Fix: rename a complete temporary file → `mr-X-Y` appears whole or not at all.

> [!NOTE]
>
> **Q. Most fault tolerance comes from replicating data, communication or execution.**
>
> **For each of these mechanisms, say what is replicated and which failures are targeted:**
>
> **(i) checkpoints**
>
> The computation's **state** → a crash restarts from the last checkpoint.
>
> **(ii) MapReduce backup tasks** *(CMU 15-719 Fa13 MT2, Fa14 practice MT2)*
>
> A straggler's **execution** → **flaky hardware**.

> [!NOTE]
>
> **Q. (1) A cluster of 100 single-core machines runs Hadoop, with one worker and one DataNode per machine.**
>
> **Someone starts a VM on one of the 100 machines; it uses half of the CPU but very little memory.**
>
> **On average, how much slower will Hadoop jobs be than before?**
>
> About **0.5%**: a job is many short tasks, handed out as slots free up, so the shared machine just runs half as many:
>
> $$
> \frac{100}{99 + 0.5} \approx 1.005
> $$
>
> **(2) Suppose the cluster instead runs a high-performance-computing MPI program, a distributed simulation whose memory footprint fits comfortably in the memory of the 100 nodes together, and the same VM starts on one node.**
>
> **How much slower will the MPI job be on average?**
>
> About **twice** the run time: the work is split evenly and run in lockstep, so every step waits for the half-speed node.
>
> The key's "about 50% slower" is wrong: that node loses half its speed, so the job's run time doubles.
>
> **(3) A 100-machine cluster is heavily used: requests always ask for 80 or more machines in total, and most requests are for a single machine.**
>
> **How can the scheduler satisfy a request for 50 machines?** *(CMU 15-719 Fa13 practice MT)*
>
> **Hoarding**: hold machines idle as their jobs finish, until 50 are free.

## 4. Algorithm Design

- **All algorithms must be expressed in map, reduce, combine, partition**.
- You don't know where or when tasks run, or which input or key each gets.
- **But you can control**:
  1. data structures → bring partial results together
  2. sort order of intermediate keys → order in which reducers process keys
  3. partitioner → which reducer processes which keys
  4. preserving state in mappers and reducers → dependencies across keys and values
     - per task: `INITIALIZE` (`setup`), one call per pair or key, `CLOSE` (`cleanup`)

> [!NOTE]
>
> **Q. Given a large dataset of all English Wikipedia pages in plain text, compute the sets of English words that are anagrams of each other.**
>
> **They consist of the same letters, rearranged, for example $\boldsymbol{\{\textbf{soup}, \textbf{opus}, \textbf{oups}\}}$.**
>
> **Sketch a MapReduce program (in pseudocode, Python or plain English) that takes the Wikipedia dataset as input and outputs all the sets of anagrams.**
>
> **Each page is stored in a file, and each map task reads one page as a tuple (URL, text).** *(Twente MBD Jan 2018)*
>
> - anagrams ⟺ the same sorted letters → as the key, they bring each set to **one reduce call**
>
> ```c
> Map(String url, String text):
>     for each word w in text:
>         Emit(sorted letters of w, w);   // "opus" -> key "opsu"
>
> Reduce(String key, Iterator<String> words):
>     Set s = distinct words;
>     if (|s| >= 2) Emit(key, s);         // one anagram set
> ```

> [!NOTE]
>
> **Q. Briefly explain how MapReduce can compute the product of an $\boldsymbol{M \times N}$ matrix and an $\boldsymbol{N \times 1}$ vector.**
>
> **No code: say what the map and reduce functions do.** *(KTH ID2221 review 2)*
>
> The vector $v$ ($N \times 1$) is small: every map task loads a copy.
>
> - **map**: matrix entry $(i, j, m_{ij})$ → emit $(i, m_{ij} v_j)$
> - **reduce**: row $i$'s products → emit $(i, (Mv)_i)$:
>
>   $$
>   (Mv)_i = \sum_{j=1}^{N} m_{ij} v_j
>   $$

> [!NOTE]
>
> **Q. A Python helper runs MapReduce jobs:**
>
> - **`mapper(key, value, ctx)` and `reducer(key, values, ctx)` emit with `ctx.emit(key, value)`**
> - **`submit(pairs, mapper, reducer)` runs one job on a list of pairs and returns its output pairs**
>
> **Write mapper and reducer for:**
>
> **(1) The unique keys, as `[(key1, 1), ..., (keyN, 1)]`.**
>
> ```python
> def mapper(key, value, ctx):
>     ctx.emit(key, 1)
>
> def reducer(key, values, ctx):
>     ctx.emit(key, 1)    # one call per distinct key
> ```
>
> **(2) Per key, `(max, min, avg)` of the values.**
>
> ```python
> def mapper(key, value, ctx):
>     ctx.emit(key, value)
>
> def reducer(key, values, ctx):
>     ctx.emit(key, (max(values), min(values), sum(values) / len(values)))
> ```
>
> **(3) Per document, the number of words longer than 5 characters:**
>
> - **a document may come in several chunks**
> - **`" "` is the only delimiter**
> - **input `[(doc_id, text), ...]`, output `[(doc_id, n_words), ...]`**
>
> ```python
> def mapper(key, value, ctx):
>     ctx.emit(key, len([w for w in value.split(" ") if len(w) > 5]))   # per chunk
>
> def reducer(key, values, ctx):
>     ctx.emit(key, sum(values))                                        # add the chunks
> ```
>
> **(4) Per document, the case-insensitive letter counts `[n_a, ..., n_z]` (0 if absent; chunks possible).**
>
> ```python
> ALPHABET = [chr(i) for i in range(ord("a"), ord("z") + 1)]
>
> def mapper(key, value, ctx):
>     chars = [t for t in value.lower() if t.isalpha()]
>     ctx.emit(key, [chars.count(c) for c in ALPHABET])   # 26 counts per chunk
>
> def reducer(key, values, ctx):
>     ctx.emit(key, [sum(col) for col in zip(*values)])   # element-wise sum
> ```
>
> **(5) The scalar product of two vectors whose entries arrive mixed as `(i, v_i)` pairs, output `[(1, A * B)]` (more than one job may be needed).** *(ETH Big Data Exercise 7)*
>
> ```python
> def map1(key, value, ctx):
>     ctx.emit(key, value)                            # key = index i
>
> def reduce1(key, values, ctx):
>     a, b = values                                   # A_i and B_i
>     ctx.emit(key, a * b)
>
> def map2(key, value, ctx):
>     ctx.emit(1, value)                              # one key for all products
>
> def reduce2(key, values, ctx):
>     ctx.emit(1, sum(values))
>
> submit(submit(data, map1, reduce1), map2, reduce2)  # [(1, A * B)]
> ```
>
> **2 jobs**: the sum needs every product, which exists only after the first reduce.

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

> [!NOTE]
>
> **Q. A Twitter dataset has lines `postid <tab> status-message`. A repeated message (a retweet) is "RT" followed by the original message. Example:**
>
> ```text
> 142412141  I need puppies but youtube is blocked.
> 584923144  Puppies are awesome!
> 929483834  RT Puppies are awesome!
> 872935923  RT Puppies are awesome!
> 423135125  Meow mix meow mix please retwitter
> 723917388  RT I need puppies but youtube is blocked.
> 629359237  RT Puppies are awesome!
> 562983948  RT Meow mix meow mix please retwitter
> 729385724  RT Meow mix meow mix please retwitter
> 912383444  Taking 15-440 final exam, lolol.
> ```
>
> **Write one or more Map and Reduce functions whose final output lists the retweeted statuses sorted by their number of retweets, fewest first; only retweeted statuses appear. For the example:**
>
> ```text
> 1 I need puppies but youtube is blocked.
> 2 Meow mix meow mix please retwitter
> 3 Puppies are awesome!
> ```
>
> **Any reasonable pseudocode with `emit(key, value)` works: types `Integer` and `String`, STL-like string functions available.**
>
> **Given signatures: `Map(int postid, String status)` and `Reduce(<type> key, List<type> values)`.** *(CMU 15-440 2009 final)*
>
> - **job 1** counts each original's retweets
> - **job 2** makes the count the key → the framework's sort orders the output
>
> ```c
> // Job 1: (original message, number of retweets)
> Map(int postid, String status) {
>     if (status.substring(0, 3) == "RT ")
>         emit(status.substring(3), 1);     // drop "RT "
> }
>
> Reduce(String msg, List<int> ones) {
>     int sum = 0;
>     for (int v : ones) sum += v;
>     emit(msg, sum);
> }
>
> // Job 2: (count, message), run with 1 reducer
> Map2(String msg, int count) {
>     emit(count, msg);                     // the count becomes the key
> }
>
> Reduce2(int count, List<String> msgs) {
>     for (String m : msgs) emit(count, m);
> }
> ```
>
> - keys arrive at each reducer sorted, with no order across reducers → **1 reducer** for one sorted list
> - the official code's `emit(v.substring(3), 1)` uses an undefined `v`, and its `Reduce2` takes one status where a reduce gets a list

### 4.1 Local Aggregation

> [!NOTE]
>
> **Q. Ideal scaling characteristics:**
>
> - **twice the data, twice the running time**
> - **twice the resources, half the running time**
>
> **Why can't we achieve this?** *(slide question, review, 2024 review)*
>
> 1. synchronization requires communication
> 2. **communication kills performance**
>
> → **reduce intermediate data via local aggregation**

> [!NOTE]
>
> **Q. For the "Large Sort" Hadoop contest, you measure the total time to create and sort ten billion ($\boldsymbol{10^{10}}$) long integers.**
>
> **Creating the unsorted list takes 500 s, and you run on 100 nodes.**
>
> **Is the total time 100 times faster than on one node, slower than that, or faster? Why?** *(UT Arlington CSE 6331 Su12 quiz 2)*
>
> **Less than 100 times faster**:
>
> 1. **communication kills performance**: sorting shuffles almost every number over the network
>
>    $$
>    10^{10} \times 8\ \text{B} = 80\ \text{GB}
>    $$
>
> 2. **barrier**: no reduce can start until map is complete

<img src="assets/lec8-shuffle.png" alt="Spills and combiner" style="zoom:35%;" />

> [!NOTE]
>
> **Q. Explain in words how each mapper processes and prepares its intermediate data for the reducers, making clear where data is put (memory buffer or file).** *(CMU 15-719 Sp17 Exam 1)*
>
> 1. the pairs go into a **memory buffer**
> 2. when the buffer fills, its pairs are split into one partition per reducer and **sorted** by key
> 3. each partition is **combined**, if a combiner is set
> 4. the result is **spilled** to a file on **local disk**
> 5. the spill files are merged into one, whose partitions the reducers fetch

> [!NOTE]
>
> **Q. A Hadoop job runs over a 1 TB file on HDFS with the default block size; Hadoop uses default settings on a cluster of 1 master node and 1K data nodes.**
>
> **(a) Explain the flow of data (where it is read from and written to) in each step of the map and reduce phases.**
>
> 1. **map** tasks, one per input split, read **HDFS** and emit pairs into a **memory buffer**
> 2. the pairs are sorted, **combined**, and **spilled** to **local disk**, one partition per reducer
> 3. **shuffle**: each reducer fetches its partition from every mapper, over the **network**
> 4. **reduce** tasks merge and sort by key, reduce, and write **HDFS**, all replicas
>
> **(b) Which data does each reducer process, and how is that decided?**
>
> All pairs of its **partition**, decided by the **partitioner**: by default `hash(k2) mod R`.
>
> **(c) Do all reduce tasks process the same amount of data? Give an example.** *(CMU 15-719 Fa13 practice MT)*
>
> ❌: **all values with the same key are sent to the same reducer**, and a hot key has far more, e.g. "the" in word count.

> [!NOTE]
>
> **Q. List the stages of a Hadoop MapReduce job, and describe how computation or I/O in them can affect the performance of a large job running on top of HDFS.** *(CMU 15-719 Sp16 Exam 1)*
>
> | Stage | Effect on performance |
> |---|---|
> | 1. map reads its split | **local disk**, else the network |
> | 2. map output | **spilled** to local disk, less with a combiner |
> | 3. shuffle | all intermediate data over the **network**: the bottleneck |
> | 4. reduce | **barrier**: waits for the last map, then merges and sorts |
> | 5. write HDFS | all replicas, over the network |

> [!NOTE]
>
> **Q. Compare the performance of a Grep job and a Sort job run on the same Hadoop cluster at different times over the same dataset.** *(CMU 15-719 Sp16 Exam 1)*
>
> Both read the whole input, and **communication kills performance**:
>
> - **Grep** emits only the matching lines → little intermediate data: **fast**
> - **Sort** emits every record → all of them are spilled, shuffled, sorted, and written: **much slower**
>
> > The key's "both shuffle the same amount of data" is wrong.

> [!NOTE]
>
> **Q. What's the impact of combiners?**
>
> - **WordCount: baseline**
>
> ```python
> class MAPPER:
>     method MAP(docid a, doc d):
>         for all term t in doc d:
>             EMIT(term t, count 1)
>
> class REDUCER:
>     method REDUCE(term t, counts [c1, c2, ...]):
>         sum = 0
>         for all count c in counts [c1, c2, ...]:
>             sum = sum + c
>         EMIT(term t, count sum)
> ```
>
> *(slide question)*
>
> **Reduces network traffic**: one pair per word and map task.

> [!NOTE]
>
> **Q. Do combiners still help?**
>
> - **WordCount: version 1, `H{t}`: a hash table**
>
> ```python
> class MAPPER:
>     method MAP(docid a, doc d):
>         H = new AssociativeArray
>         for all term t in doc d:
>             H{t} = H{t} + 1
>         for all term t in H:
>             EMIT(term t, count H{t})
> ```
>
> *(slide question)*
>
> ✅: `H` aggregates **within one document** only, a map task has many.
>
> Version 2, **in-mapper combining**: `H` created in `INITIALIZE`, emitted in `CLOSE`.

### 4.2 Combiner Design

> [!NOTE]
>
> **Q. Why can't we use reducer as combiner?**
>
> - **Computing the mean: version 1**
>
> ```python
> class MAPPER:
>     method MAP(string t, integer r):
>         EMIT(string t, integer r)
>
> class REDUCER:
>     method REDUCE(string t, integers [r1, r2, ...]):
>         sum = 0; cnt = 0
>         for all integer r in integers [r1, r2, ...]:
>             sum = sum + r; cnt = cnt + 1
>         r_avg = sum / cnt
>         EMIT(string t, integer r_avg)
> ```
>
> *(slide question)*
>
> The mean is **not associative**: a mean of means is not the mean.

> [!NOTE]
>
> **Q. Why doesn't this work?**
>
> - **Computing the mean: version 2**
>
> ```python
> class MAPPER:
>     method MAP(string t, integer r):
>         EMIT(string t, integer r)
>
> class COMBINER:
>     method COMBINE(string t, integers [r1, r2, ...]):
>         sum = 0; cnt = 0
>         for all integer r in integers [r1, r2, ...]:
>             sum = sum + r; cnt = cnt + 1
>         EMIT(string t, pair (sum, cnt))
>
> class REDUCER:
>     method REDUCE(string t, pairs [(s1, c1), (s2, c2), ...]):
>         sum = 0; cnt = 0
>         for all pair (s, c) in pairs [(s1, c1), (s2, c2), ...]:
>             sum = sum + s; cnt = cnt + c
>         r_avg = sum / cnt
>         EMIT(string t, integer r_avg)
> ```
>
> A combiner must take and emit **the map output type**, this one takes integers and emits pairs:
>
> - run 0 times → the reducer gets integers, but expects pairs
> - run twice → the combiner gets pairs, but expects integers
>
> **Version 3: the mapper emits `pair (r, 1)`, the combiner sums pairs like the reducer. Fixed?** *(slide question)*
>
> ✅: it takes and emits **the map output type**, pairs, and adding pairs is **commutative and associative**.

> [!NOTE]
>
> **Q. Are combiners still needed?**
>
> - **Computing the mean: version 4**
>
> ```python
> class MAPPER:
>     method INITIALIZE:
>         S = new AssociativeArray; C = new AssociativeArray
>
>     method MAP(string t, integer r):
>         S{t} = S{t} + r; C{t} = C{t} + 1
>
>     method CLOSE:
>         for all term t in S:
>             EMIT(term t, pair (S{t}, C{t}))
> ```
>
> *(slide question)*
>
> ❌: in-mapper combining already emits each key once per map task.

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

> [!NOTE]
>
> **Q. (a) When can a reduce function be used as the combine (accumulate) function without changing the result? Give examples.**
>
> Only if it 1) takes and emits **the map output type**, 2) is **commutative and associative**: sum, max, min ✅, mean ❌.
>
> **(b) What arguments does every map and reduce function take, and how are their data types related?**
>
> - map: a key and a value, `(k1, v1) → [<k2, v2>]`
> - reduce: a key and all its values, `(k2, [v2]) → [<k3, v3>]`
>
> → the reduce input types are the map output types.
>
> **(c) When during a job can reduce functions be called, and why? And combine functions?** *(ETH Big Data Exercise 7)*
>
> - reduce: **barrier**: no reduce can start until map is complete, since any map may emit a value of its key
> - combine: during the map phase, on each map task's output, **0, 1, or multiple times**

> [!NOTE]
>
> **Q. Products.txt has one line "ProductID,Name,Category" per product: more than 5,000,000 products, too large for one in-memory Java variable (example "ID1,Galaxy S24 256GB Black,Smartphone"); many products share a category.**
>
> **Design one MapReduce application (mapper and reducer methods, with setup and cleanup if needed, no driver) that computes the number of products in each category and outputs only the categories with the largest number, one "Category,Number of products" per line.**
>
> **The distinct categories are few enough to fit in main memory.**
>
> **Also choose the number of reducer instances; with two jobs, say which methods belong to which job. Job 1:**
>
> (a) 0
>
> **(b) exactly 1**
>
> (c) any number $\ge 1$
>
> **Job 2:**
>
> **(a) one single job is needed**
>
> (b) 0
>
> (c) exactly 1
>
> (d) any number $\ge 1$ *(PoliTo Big Data 2024-09-12)*
>
> - **one job, exactly 1 reducer**: the maximum is global, so one instance must see every category's total
>
> ```python
> class MAPPER:
>     method INITIALIZE:
>         H = new AssociativeArray          # category -> count: few categories
>
>     method MAP(offset o, line l):
>         category = l.split(",")[2]
>         H{category} = H{category} + 1     # in-mapper combining
>
>     method CLOSE:
>         for all category c in H:
>             EMIT(category c, count H{c})
>
> class REDUCER:                            # the only instance: sees every category
>     method INITIALIZE:
>         max = 0; best = new List
>
>     method REDUCE(category c, counts [c1, c2, ...]):
>         n = sum of counts
>         if n > max:
>             max = n; best = [c]           # new maximum
>         else if n == max:
>             best.add(c)                   # tie
>
>     method CLOSE:
>         for all category c in best:
>             EMIT(c + "," + max)
> ```

> [!NOTE]
>
> **Q. A distributed dataset D (columns A and B) has three partitions (assume four rows each); its rows in order are (X,3), (X,4), (X,1), (Y,7), (X,2), (Y,3), (X,1), (X,2), (Y,5), (X,3), (Z,7), (X,4).**
>
> **The 2025 papers ask for max(B) or min(B) per group instead of sum(B); the AMLS paper asks only (a), for min(B) and max(B).**
>
> **(a) Describe the data-parallel (MapReduce-like) computation of "group by A, return sum(B) per group", including how shuffling works and the actual example results.**
>
> 1. **map** emits `(A, B)` for each row
> 2. the **combiner** makes one partial aggregate per group and partition
> 3. **shuffle**: each partial aggregate goes to reducer `hash(A) mod R`
>    - → **all values with the same key are sent to the same reducer**
> 4. **reduce** aggregates them
>
> | Step | sum | max | min |
> |---|---|---|---|
> | **P1** (X,3) (X,4) (X,1) (Y,7) | **X** 8<br>**Y** 7 | **X** 4<br>**Y** 7 | **X** 1<br>**Y** 7 |
> | **P2** (X,2) (Y,3) (X,1) (X,2) | **X** 5<br>**Y** 3 | **X** 2<br>**Y** 3 | **X** 1<br>**Y** 3 |
> | **P3** (Y,5) (X,3) (Z,7) (X,4) | **Y** 5<br>**X** 7<br>**Z** 7 | **Y** 5<br>**X** 4<br>**Z** 7 | **Y** 5<br>**X** 3<br>**Z** 7 |
> | **Shuffled** | **X** [8, 5, 7]<br>**Y** [7, 3, 5]<br>**Z** [7] | **X** [4, 2, 4]<br>**Y** [7, 3, 5]<br>**Z** [7] | **X** [1, 1, 3]<br>**Y** [7, 3, 5]<br>**Z** [7] |
> | **Reduced** | **X** 20<br>**Y** 15<br>**Z** 7 | **X** 4<br>**Y** 7<br>**Z** 7 | **X** 1<br>**Y** 3<br>**Z** 7 |
>
> **(b) Briefly name three conceptual techniques for improving the runtime of this computation.**
>
> 1. **local aggregation**: combiners or in-mapper combining → less intermediate data
> 2. **move processes to data**: each map task reads its split from the local disk
> 3. a custom **partitioner** that spreads hot keys → no **straggler** reducer
>
> **(c) Name and describe techniques that make distributed computation and distributed storage fault tolerant.** *(TU Berlin DIA Feb 2024, Feb 2025, TU Berlin AMLS Jul 2025)*
>
> - computation:
>   - detect a failed worker by **heartbeat** → **reschedule its tasks** on other machines
>   - **backup tasks** for stragglers
> - storage:
>   - **3-way replication**: 1 replica in the same rack, 2+ in other, different racks
>   - failed chunkserver: no **heartbeat** → master **re-replicates** its chunks elsewhere
>   - corrupted data: **checksum**

### 4.3 Debugging at Scale

> [!NOTE]
>
> **Q. Work on small datasets, won't scale… why?** *(slide question)*
>
> 1. memory management issues (buffering and object creation)
> 2. too much intermediate data
> 3. mangled input records

## 5. Hadoop

- ==**Hadoop**==: an open-source implementation of MapReduce in Java.
  - its workers run on the same machines as HDFS's DataNodes

> [!NOTE]
>
> **Q. HDFS folder `myFolder` holds NamesItaly.txt (3 lines: "Luis,Turin", "Luca,Rome", "Luca,Turin") and NamesFrance.txt (2 lines: "Paolo,Nice", "Luis,Paris").**
>
> **The cluster can run up to 20 mapper instances in parallel; block size 128 MB.**
>
> **For the lines starting with "L", the map phase emits four pairs in total: ("Turin", 1), ("Rome", 1), ("Turin", 1), ("Paris", 1).**
>
> **There are 10 reducer instances; reduce sums each key's values and emits (city, `NullWritable`) when the sum is below 2, so the reduce phase emits ("Rome", `NullWritable`) and ("Paris", `NullWritable`).**
>
> **Over all reducer instances, how many times is the reduce method invoked?**
>
> (a) 2
>
> **(b) 3**
>
> (c) 4
>
> (d) 10 *(PoliTo Big Data 2022-02-02, 2023-09-21, 2024-06-20)*
>
> (b) ✅: **one `reduce()` call per distinct key**, Turin, Rome and Paris, whether it emits or not.
>
> - (a) ❌: the output pairs
> - (c) ❌: the map output pairs
> - (d) ❌: the reducer instances
>
> The same rule in the other papers:
>
> - **2023-09-21**: 4 distinct names → **4** calls
> - **2024-06-20**: 4 distinct names on 4 instances → "**2, 2, 0, 0**", the only option summing to 4

> [!NOTE]
>
> **Q. `inputFolder` holds two files, one number per line:**
>
> - **HumidityA.txt (16 bytes): 51.45, 9.55, 8.15**
> - **HumidityB.txt (18 bytes): 40.53, 12.98, 52.99**
>
> **Up to 4 mappers in parallel; block size 2048 MB.**
>
> **The driver sets `job.setNumReduceTasks(N)` with `N = Integer.parseInt(args[2])`, here 3; map output and final output are (`NullWritable`, `DoubleWritable`).**
>
> ```java
> // Mapper<LongWritable, Text, NullWritable, DoubleWritable>
> protected void map(LongWritable key, Text value, Context context) {
>     Double val = new Double(value.toString());
>     context.write(NullWritable.get(), new DoubleWritable(val));
> }
>
> // Reducer<NullWritable, DoubleWritable, NullWritable, DoubleWritable>
> protected void reduce(NullWritable key, Iterable<DoubleWritable> values, Context context) {
>     double max = -1.0;
>     for (DoubleWritable v : values) {
>         if (v.get() > max)
>             max = v.get();
>     }
>     context.write(NullWritable.get(), new DoubleWritable(max));
> }
> ```
>
> **What is the output?**
>
> (a) one part file containing 52.99
>
> (b) two part files, containing 52.99 and 51.45
>
> (c) three part files, containing 52.99, 51.45 and nothing
>
> **(d) three part files, one containing 52.99 and two empty** *(PoliTo Big Data 2023-06-21)*
>
> (d) ✅: one key → **one `reduce()` call**, the global max 52.99, and 3 reducers → **3 part files**, two of them empty.
>
> - (a), (b) ❌: 3 reducers → 3 part files
> - (c) ❌: all 6 values share the one key → no second max such as 51.45

> [!NOTE]
>
> **Q. A MapReduce job reads `inputFolder/` and writes `outputFolder/` with `job.setNumReduceTasks(3)`; map output (`Text`, `NullWritable`), final output (`IntWritable`, `NullWritable`); HDFS block size 512 MB.**
>
> - **Mapper: emits (line, `NullWritable`) for every input line.**
> - **Reducer: `count = 0` in `setup()`, `count++` in each `reduce()` call, writes (`count`, `NullWritable`) once in `cleanup()`.**
>
> **Cities1.txt (77 bytes, 10 lines): Tokyo, Delhi, Shanghai, Sao Paulo, Mexico City, Cairo, Mumbai, Beijing, Dhaka, Osaka.**
>
> **Cities2.txt (56 bytes, 6 lines): Tokyo, Delhi, New York City, Karachi, Buenos Aires, Istanbul.**
>
> **Which output is possible (part-r-00000, part-r-00001, part-r-00002, plus an empty `_SUCCESS`)?**
>
> **(a) 3, 7, 4**
>
> (b) 5, 7, 4
>
> (c) 10, 6, 0
>
> (d) 16, 16, 16 *(PoliTo Big Data 2024-02-05, 2024-09-12, PoliTo DBD 2024-09-06, 2025-07-11)*
>
> Each reducer writes **one line**: its number of **distinct keys**, 0 if none.
>
> $$
> 16 \text{ lines} - 2 \text{ repeats (Tokyo, Delhi)} = 14 \text{ distinct cities}
> $$
>
> - (a) ✅: $3 + 7 + 4 = 14$
> - (b) ❌: $5 + 7 + 4 = 16$, the lines
> - (c) ❌: the lines per file
> - (d) ❌: all 16 lines in every file
>
> The same rule, only the counted keys change:
>
> - **2024-09-06** (lines starting with "D"): Delhi, Dhaka, Dortmund → "**1, 2, 0**"
> - **2024-09-12** (lines starting with "C"): Cairo, Chongqing → "**2, 0, 0**", never an empty file
> - **2025-07-11** (2 reducers, `numD++` for keys starting with "D"): Delhi, Dhaka, Dortmund → "**2, 1**"

> [!NOTE]
>
> **Q. A MapReduce job reads `inputFolder/` and writes `outputFolder/` with 2 reducers; map output (`Text`, `NullWritable`), final output (`IntWritable`, `NullWritable`); HDFS block size 1024 MB.**
>
> - **Mapper: emits (line, `NullWritable`) for every input line.**
> - **Reducer: `count = 0` in `setup()`, writes (`count`, `NullWritable`) once in `cleanup()`, and:**
>
> ```java
> protected void reduce(Text key, Iterable<NullWritable> values, Context context) {
>     int sum = 0;
>     if (key.toString().startsWith("M")) {
>         for (NullWritable value : values)
>             sum++;
>         if (sum >= 2)
>             count++;
>     }
> }
> ```
>
> **Cities1.txt (80 bytes, 10 lines): Beijing, Cairo, Delhi, Dhaka, Dortmund, Mexico City, Mumbai, Sao Paulo, Shanghai, Tokyo.**
>
> **Cities2.txt (60 bytes, 7 lines): Buenos Aires, Chongqing, Delhi, Istanbul, Karachi, Milan, Mumbai.**
>
> **Which output is possible (part-r-00000, part-r-00001)?**
>
> **(a) 1, 0**
>
> (b) 2, 2
>
> (c) 0, 0
>
> (d) part-r-00000 holding 3 and an empty part-r-00001 *(PoliTo Big Data 2025-02-04, 2025-02-21, 2026-06-23, PoliTo DBD 2025-02-10)*
>
> **All values of a key reach one reducer**, so Mumbai's 2 occurrences, one per file, are counted together:
>
> | "M" key | Occurrences | `count++` |
> |---|---|---|
> | Mexico City | 1 | ❌ |
> | Mumbai | 1 + 1 = 2 | ✅ |
> | Milan | 1 | ❌ |
>
> - (a) ✅: the two counts add up to 1
> - (b), (c) ❌: they don't add up to 1
> - (d) ❌: adds up to 3, and a keyless reducer still writes 0
>
> The same rule, "**2, 0**" each time:
>
> - **2025-02-10** ("D" keys, `sum > 1`): Delhi 2 ✅, Dortmund 3 ✅, Dhaka 1
> - **2025-02-21** ("B" keys, `sum >= 3`): Bari 4 ✅, Beijing 1 + 2 = 3 ✅, Buenos Aires 1
> - **2026-06-23** (3 files, any key, `occurrences > 2`): Cairo 3 ✅, Turin 3 ✅, the others 1

> [!NOTE]
>
> **Q. A MapReduce job reads `inputFolder/` and writes `outputFolder/` with 3 reducers; map output (`Text`, `NullWritable`), final output (`IntWritable`, `NullWritable`); HDFS block size 512 MB.**
>
> - **Mapper: emits (line, `NullWritable`) only for lines starting with "S".**
> - **Reducer: `counter = 0` in `setup()`, `counter++` for every value (not once per key), writes (`counter`, `NullWritable`) once in `cleanup()`.**
>
> **Names1.txt (33 bytes, 5 lines): Michael, Lucas, Sophia, Sophia, Simon.**
>
> **Names2.txt (24 bytes, 4 lines): Anna, Sophia, Simon, Samuel.**
>
> **Which output is possible?**
>
> **(a) 2, 0, 4**
>
> (b) 1, 0, 2
>
> (c) part-r-00000 holding 3 and two empty files
>
> (d) a single part-r-00000 holding 6 *(PoliTo Big Data 2026-02-10)*
>
> The 6 values split by key, Sophia 3, Simon 2, Samuel 1, each key's values in one reducer.
>
> - (a) ✅: Simon → 2, no key → 0, Sophia and Samuel → 4
> - (b) ❌: adds up to 3
> - (c) ❌: a keyless reducer still writes its counter
> - (d) ❌: 3 reducers → 3 part files
