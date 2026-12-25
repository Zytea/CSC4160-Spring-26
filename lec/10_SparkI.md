# Lec 10: RDD and Spark APIs

## Exam Facts

- ==**RDD**== (Resilient Distributed Dataset): a **restricted form of distributed shared memory**.
  - **immutable, partitioned** collections of records
  - built through **coarse-grained, deterministic transformations**
  - efficient fault recovery using ==**lineage**==:
    - **log one operation** to apply to many elements
    - **recompute lost partitions** on failure
    - **no cost if nothing fails**

| | ==**Transformation**== | ==**Action**== |
|---|---|---|
| **Returns** | a **new RDD** | a value to the **driver**, or data to storage |
| **Runs** | **lazily**: only a recipe until an action<br>→ **optimization opportunities**<br>→ **recovery from failures and slow workers** | **executes the recipe** |
| **Reduce** | `reduceByKey`: one value **per key**,<br>possibly a **large distributed collection** | `reduce`: **one value** |
| **Others** | `map`, `flatMap`, `filter`, `distinct`, `join` | `count`, `collect`, `foreach`, `saveAsTextFile` |

- ==**`cache()`**==: keeps an RDD **in memory** for reuse.
  - without it, **each action recomputes the RDD from scratch**
  - lazy: the **1st action** stores the RDD
- **Shuffle**: equal keys or elements must meet in **one partition** → data crosses the network.
  - `distinct`, `groupByKey`, `reduceByKey`, `join`
  - `groupByKey` also creates **large iterables at workers**
- The function of `reduce`, `reduceByKey` or an accumulator must be **associative and commutative**:

  $$
  \text{associative: } f(f(a, b), c) = f(a, f(b, c)) \qquad \text{commutative: } f(a, b) = f(b, a)
  $$

  - **you don't know when** tasks begin, end, interrupt each other, or when data arrive
  - Spark doesn't check it: **your responsibility**
- ==**Closure**==: a function run on RDDs at executors, with the global variables it uses.
  - **sent with every task** → inefficient for large data
    - → ==**broadcast variable**==: a large **read-only** value, sent to each executor **only once** and cached there
  - **one way**, driver → worker: changes to global variables at executors are **not sent to the driver**
    - → ==**accumulator**==: tasks only **add** to it, **only the driver** reads it
      - in an action: each task's update is applied **only once**
      - in a transformation: **no guarantees**, each rerun adds again → only for debugging
- ==**PageRank**==: ranks web pages by importance for search engines.
  1. start each page with a rank
  2. on each iteration, update each page's rank:

     $$
     \text{rank} \leftarrow \sum_{i \in \text{neighbors}} \frac{\text{rank}_i}{|\text{neighbors}_i|}
     $$

  - ==**co-partitioning**==: hash `links` and `ranks` alike, on URL or, with app knowledge, DNS name
    - → the `join` **avoids the shuffle**, else a reshuffle to match pairs
    - `reduceByKey` still shuffles

<img src="assets/lec10-pagerank.png" alt="Pages linking to x" style="zoom:50%;" />

Each $t_i$ splits its rank over its links.

- ==**Spark program lifecycle**==:
  1. **create** RDDs from external data, or `parallelize()` a collection
  2. **lazily transform** them
  3. **`cache()`** some for reuse
  4. perform **actions**

Step 2 "per key": `filter` the entries that count, `map` each to `(key, value)`, `reduceByKey`:

| Per key | `map` each entry to | `reduceByKey(lambda a, b: …)` |
|---|---|---|
| **count** | `(key, 1)` | `a + b` |
| **sum** | `(key, v)` | `a + b` |
| **max** | `(key, v)` | `max(a, b)` |
| **average, %** | `(key, (v, 1))` | `(a[0]+b[0], a[1]+b[1])`<br>then `mapValues(lambda v: v[0] / v[1])` |

- the largest: `takeOrdered(1, key=lambda x: -x[1])`
- two RDDs by key: `join` → `(key, (v, w))`

## 1. RDDs

> [!NOTE]
>
> **Q. What is a Resilient Distributed Dataset (RDD) in Spark?** *(Linköping BDA Jan 2017)*
>
> A **restricted form of distributed shared memory**.
>
> - **immutable, partitioned** collections of records
> - built through **coarse-grained, deterministic transformations**
> - efficient fault recovery using **lineage**:
>   - **log one operation** to apply to many elements
>   - **recompute lost partitions** on failure
>   - **no cost if nothing fails**

> [!NOTE]
>
> **Q. TempReadings1.txt and TempReadings2.txt are in HDFS, and this application runs once:**
>
> ```python
> inputRDD1 = sc.textFile("TempReadings1.txt")                     # line
> inputRDD2 = sc.textFile("TempReadings2.txt")                     # line
> inputRDD = inputRDD1.union(inputRDD2)                            # line
> tempsRDD = inputRDD.map(lambda line: float(line.split(",")[1]))  # temp
> highTempsRDD = tempsRDD.filter(lambda temp: temp>40)             # temp > 40
> lowTempsRDD = tempsRDD.filter(lambda temp: temp<-20)             # temp < -20
> ```
>
> **How many times are TempReadings1.txt and TempReadings2.txt read?**
>
> **(a) 0 and 0**
>
> (b) 1 and 1
>
> (c) 4 and 4
>
> (d) 5 and 5 *(PoliTo Big Data 2023-09-21)*
>
> (a) ✅: transformations run **lazily**: only a recipe until an action, and there is no action.

- `map`: **one-to-one**, `flatMap`: **one-to-many**.

```python
rdd = sc.parallelize([1, 2, 3])
rdd.map(lambda x: [x, x + 5])      # [[1, 6], [2, 7], [3, 8]]
rdd.flatMap(lambda x: [x, x + 5])  # [1, 6, 2, 7, 3, 8]
```

> [!NOTE]
>
> **Q. `distinct()` can be expensive, why?** *(slide question)*
>
> **Shuffle**: equal keys or elements must meet in **one partition** → data crosses the network.

- ==**Pair RDD**==: each element is a (key, value) tuple.

```python
rdd = sc.parallelize([(1, 2), (3, 4), (3, 6)])
rdd.mapValues(lambda v: v * 10)      # [(1, 20), (3, 40), (3, 60)]
rdd.reduceByKey(lambda a, b: a + b)  # [(1, 2), (3, 10)]

rdd2 = sc.parallelize([(1, 'a'), (2, 'c'), (1, 'b')])
rdd2.sortByKey()                     # [(1, 'a'), (1, 'b'), (2, 'c')]
rdd2.groupByKey()                    # [(1, ['a', 'b']), (2, ['c'])]
rdd.join(rdd2)                       # [(1, (2, 'a')), (1, (2, 'b'))]
```

> [!NOTE]
>
> **Q. Why is `reduceByKey` a transformation but `reduce` an action?** *(slide question)*
>
> - `reduceByKey`: one value **per key**, possibly a **large distributed collection** → a **new RDD**
> - `reduce`: **one value** → to the **driver**

- Actions on a small RDD:

```python
rdd = sc.parallelize([5, 3, 1, 2])
rdd.take(2)                           # [5, 3]
rdd.collect()                         # [5, 3, 1, 2]: must fit in the driver
rdd.reduce(lambda a, b: a * b)        # 30
rdd.takeOrdered(3, key=lambda x: -x)  # [5, 3, 2]: the 3 largest
```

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
> Fix: `lines = sc.textFile("ReadMe.md", 4).cache()`

> [!NOTE]
>
> **Q. True or false, with a reason:**
>
> **(1) Each RDD is split into several partitions, which may be processed on different nodes of the cluster.**
>
> (2) Transformations build a new RDD from a previous one and compute the result immediately.
>
> (3) After computing an RDD, Spark stores its contents in memory and reuses them in future actions.
>
> **(4) When you derive new RDDs with transformations, Spark keeps track of the dependencies between the RDDs.** *(ETH Big Data Exercise 8)*
>
> - (1) ✅: **partitioned** collections of records
> - (2) ❌: transformations run **lazily**: only a recipe until an action
> - (3) ❌: without `cache()`, **each action recomputes the RDD from scratch**
> - (4) ✅: **lineage**: log one operation to apply to many elements

> [!NOTE]
>
> **Q. True or false?**
>
> **(a) Spark executes MapReduce-style applications such as K-means faster than MapReduce because intermediate data is stored in memory instead of on disk.**
>
> (b) Every Spark transformation materializes its output RDD.
>
> (c) Invoking the default persist on an RDD avoids recomputing the RDD from its inputs through the lineage graph when a node fails.
>
> (d) Spark stores the data of an RDD on a single node. *(MIT 6.5840 2023 Exam 2)*
>
> - (a) ✅: **in-memory data sharing**: 10–100 times faster than network/disk
> - (b) ❌: transformations run **lazily**: only a recipe until an action
> - (c) ❌: the failed node's memory is lost → **recompute lost partitions** using the lineage
> - (d) ❌: **partitioned** collections of records

> [!NOTE]
>
> **Q. Humidity.txt and Temperature.txt are in HDFS, and this application runs once:**
>
> ```java
> JavaRDD<String> HumRDD = sc.textFile("Humidity.txt");            // line
> JavaRDD<String> TempRDD = sc.textFile("Temperature.txt");        // line
>
> long numLinesHumidity = HumRDD.count();
> long numLinesTemperature = TempRDD.count();
> System.out.println(numLinesHumidity - numLinesTemperature);
>
> JavaRDD<String> IntersectionRDD = HumRDD.intersection(TempRDD);  // line in both
> System.out.println("Size intersection: "+ IntersectionRDD.count());
> IntersectionRDD.saveAsTextFile("outputFolder/");
> ```
>
> **How many times are Humidity.txt and Temperature.txt read?**
>
> (a) 1 and 1
>
> (b) 2 and 2
>
> **(c) 3 and 3**
>
> (d) 4 and 4 *(PoliTo Big Data 2023-02-15, 2023-06-21, 2024-02-05, 2024-09-12, PoliTo DBD 2022-02-10, 2022-07-18)*
>
> | Action | Humidity.txt | Temperature.txt |
> |---|---|---|
> | `HumRDD.count()` | 1 | 0 |
> | `TempRDD.count()` | 1 | 1 |
> | `IntersectionRDD.count()` | 2 | 2 |
> | `IntersectionRDD.saveAsTextFile(...)` | 3 | 3 |
>
> (c) ✅: without `cache()`, **each action recomputes the RDD from scratch** → each reads its files again.
>
> > Real Spark reads each file only twice: the save reuses the intersection's shuffle files.
>
> The same rule in the other papers:
>
> - **2022-02-10** (HumidityValues.txt): `count()`, `reduce()`, then `count()` → **3**
> - **2022-07-18**: `count()` on Temperature1.txt and on Temperature2.txt, then `union(...).distinct().count()` → **2 and 2**
> - **2023-06-21** (Java): `reduce()` on each file, `union(...).distinct().reduce(...)`, then `unionRDD.saveAsTextFile(...)` → **3 and 3**
> - **2024-02-05** (Java, Robots.txt): its `count()`, the distinct-countries `count()`, then the final `reduce()` → **3**
> - **2024-09-12**: `count()` on each file, `UnionRDD.count()`, then `UnionRDD.saveAsTextFile(...)` → **3 and 3**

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
> (d) 4 *(PoliTo Big Data 2025-02-04, 2025-02-21, 2026-06-23, PoliTo DBD 2025-02-10, 2026-06-18)*
>
> | Action | Reads so far | `highTempRDD` |
> |---|---|---|
> | `tempRDD.count()` | 1 | not computed |
> | `highTempRDDCached.count()` | 2 | computed from the file, **stored** |
>
> (b) ✅: `cache()` is lazy: the **1st action** stores the RDD.
>
> The same rule in the other papers:
>
> - **2025-02-10**: one more `highTempRDDCached.saveAsTextFile(...)` → **2**: it reads the cached partitions
> - **2025-02-21**: `count()`, then `count()`, `reduce()` and `saveAsTextFile()` on the cached `mediumTempRDD` → **2**
> - **2026-06-23**: `RDD_B.count()`, then 2 `reduce()`s on the cached `RDD_D` → **2**
> - **2026-06-18**: the same with `RDD_A.count()` first → **3**

## 2. Associativity and Commutativity

> [!NOTE]
>
> **Q. What's the output of the following `reduce()`?**
>
> ```python
> data = [1, 2, 3, 4, 5]
> rDD = sc.parallelize(data, 4)
> ```
>
> *(slide question)*
>
> | `rDD.reduce(lambda a, b: …)` | Associative and commutative | Output |
> |---|---|---|
> | `a + b` | ✅ | 15 |
> | `a * b` | ✅ | 120 |
> | `a - b` | ❌ | depends |
> | `a / b` | ❌ | depends |
>
> Folding each partition, then the results:
>
> $$
> ((1 - 2) - 3) - (4 - 5) = -3
> $$

> [!NOTE]
>
> **Q. On MapReduce and Spark:**
>
> **(a) Which parallel algorithmic design pattern (name and short explanation) is used for the parallel reduction algorithm?**
>
> **Divide and conquer**: **partition** the work among workers, then **combine** their results.
>
> **(b) What properties must functions used in the Combine or Reduce steps of MapReduce have, and why?**
>
> **Associative and commutative**:
>
> - **you don't know when** tasks begin, end, interrupt each other, or when data arrive
> - a combiner **may be run 0, 1, or multiple times** → it should not affect correctness
>
> **(c) Which steps of MapReduce involve disk I/O, and for what purpose?**
>
> 1. **map** tasks read **HDFS**: their input splits
> 2. the pairs are sorted, **combined**, and **spilled** to **local disk**: the **memory buffer** is full, and the reducers fetch them from there
> 3. **shuffle**: each reducer fetches its partition from every mapper, over the **network**, onto its **local disk**
> 4. **reduce** tasks write **HDFS**: the output, replicated, for later jobs
>
> **(d) Spark classifies its functions on RDDs into two main categories, "transformations" and "actions". Describe the main differences between them, and give one example operation of each.**
>
> | | Transformation | Action |
> |---|---|---|
> | **Returns** | a **new RDD** | a value to the **driver**, or data to storage |
> | **Runs** | **lazily**: only a recipe until an action | **executes the recipe** |
> | **Example** | `map` | `count` |
>
> **(e) For what type of computations (structural property) will Spark outperform MapReduce considerably, and why?** *(Linköping BDA Jun 2018, Jun 2020, Buffalo CSE 4/587 Fa22 final)*
>
> **Iterative** and **interactive** ones, which reuse the same data:
>
> - MapReduce jobs share data only through **stable storage** → **disk I/O is way too slow**
> - Spark stores intermediate results **in memory** → **10–100 times faster than network/disk**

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
> # ("productA", 8), ("productB", 21), ("productC", 13), ("productD", 12)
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
> q1 = de.count()
> ```
>
> - **(2) How many games had German as the target language and DE as the country?**
>
> ```python
> q2 = de.filter(lambda e: e["target"] == "German").count()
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
> q5 = pct.sortBy(lambda x: -x[1]).collect()                     # largest first
> q5[1]                                                          # the second
> ```

> [!NOTE]
>
> **Q. Graded quiz: using only PySpark RDDs, on `dataset` (the same records):**
>
> - **(1) Count the games answered correctly that offered more than 4 choices.**
>
> ```python
> correct = dataset.filter(lambda e: e["guess"] == e["target"])  # e answered right
> correct.filter(lambda e: len(e["choices"]) > 4).count()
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
> big.filter(lambda x: x[1][0] == x[1][1]).count()               # right == games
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
> ones = docs.flatMap(lambda x: [((x[0], t), 1) for t in x[1].split()])  # ((d, t), 1)
> tf = ones.reduceByKey(lambda a, b: a + b).cache()                      # ((d, t), tf)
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
> ```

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
> ```python
> lines = sc.textFile("Sales.txt")                                  # "ID1,2021/04/30,1234"
> rows = lines.map(lambda line: line.split(","))                    # [pid, date, n]
> days = rows.map(lambda r: ((r[1][:4], r[0]), int(r[2])))          # ((year, pid), n)
> sums = days.reduceByKey(lambda a, b: a + b)                       # ((year, pid), total)
> years = sums.map(lambda x: (x[0][0], (x[0][1], x[1]))).cache()    # (year, (pid, total))
>
> # (1)
> y19 = years.filter(lambda x: x[0] == "2019").map(lambda x: x[1])  # (pid, t19)
> y21 = years.filter(lambda x: x[0] == "2021").map(lambda x: x[1])  # (pid, t21)
> both = y19.join(y21)                                              # (pid, (t19, t21))
> less = both.filter(lambda x: x[1][1] < x[1][0])                   # t21 < t19
> less.map(lambda x: x[0]).saveAsTextFile(out1)                     # pid
>
> # (2)
> best = years.mapValues(lambda v: v[1]).reduceByKey(max)           # (year, max)
> M = dict(best.collect())                                          # {year: max}
> top = years.filter(lambda x: x[1][1] == M[x[0]])                  # total == max
> top.mapValues(lambda v: v[0]).saveAsTextFile(out2)                # (year, pid)
> ```

## 3. Closures and Shared Variables

> [!NOTE]
>
> **Q. (a) Explain briefly why the following code does not work correctly on a cluster of computers.**
>
> ```scala
> val uni = sc.parallelize(Seq(("SICS", 1), ("KTH", 2)))
> uni.foreach(println)
> ```
>
> **Closure**: a function run on RDDs **at executors** → `println` prints there, not at the driver.
>
> **(b) How can it be fixed?** *(KTH ID2221 review 2)*
>
> Bring the data to the driver first:
>
> ```scala
> uni.collect().foreach(println)   // must fit in the driver; take(n) for a large RDD
> ```

> [!NOTE]
>
> **Q. Consider these use cases: counting events that occur during job execution, and iterative or single jobs with large global variables.**
>
> **What's wrong here?** *(slide question)*
>
> Closures are:
>
> - **one way**, driver → worker: changes to global variables at executors are **not sent to the driver**
>   - → **accumulator**
> - **sent with every task** → inefficient for large data
>   - → **broadcast variable**

```python
table = sc.broadcast(loadCallSignTable())         # {prefix: country}
rdd.map(lambda s: lookupCountry(s, table.value))  # call sign → country
```

```python
accum = sc.accumulator(0)
total = 0

def f(x):
    global accum, total
    accum += x
    total += x  # the executor's copy only
    return x

rdd = sc.parallelize([1, 2, 3, 4])
rdd.foreach(f)  # action: accum.value = 10, total = 0

m = rdd.map(f)  # lazy: accum.value = 10
m.count()       # accum.value = 20
m.count()       # accum.value = 30: no cache(), map reruns
```

> [!NOTE]
>
> **Q. Mike wrote the code below to compute the sum of the numbers in the array `data`.**
>
> - **he runs it on Spark in client mode**
> - **the rest of his program has no mistakes**
>
> ```python
> counter = 0
> rdd = sc.parallelize(data)
>
> def increment_counter(x):
>     global counter
>     counter += x
>
> rdd.foreach(increment_counter)
> print("computed sum: ", counter)
> ```
>
> **Which option best describes what happens? Explain.**
>
> (a) The sum is computed correctly.
>
> (b) The program throws an exception because the variable is read before it is initialized.
>
> **(c) The program runs without exception, but the sum is not computed correctly.**
>
> (d) None of the above. *(CMU 15-719 Sp17 Exam 1)*
>
> (c) ✅: `increment_counter` is a **closure**: changes to global variables at executors are **not sent to the driver** → it prints 0.
>
> Fix: an **accumulator**: tasks only **add** to it, **only the driver** reads it.
>
> ```python
> counter = sc.accumulator(0)
> rdd.foreach(lambda x: counter.add(x))
> print("computed sum: ", counter.value)
> ```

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

> [!NOTE]
>
> **Q. What does the driver of this program print?**
>
> - **both cached RDDs fit in memory**
>
> ```python
> nonItalianCitiesAcc = sc.accumulator(0)
> citiesRDD = sc.parallelize([
>     (1, "Turin", "IT"), (2, "Rome", "IT"), (3, "Florence", "IT"),
>     (4, "Paris", "FR"), (5, "London", "UK")]).cache()
> profilesRDD = sc.parallelize([
>     ("U1", "Paolo", 2), ("U2", "Luca", 2),
>     ("U3", "William", 1), ("U4", "John", 5)]).cache()
>
> def italianCities(tupleCity):
>     country = tupleCity[2]
>     if (country == "IT"):
>         return True
>     else:
>         nonItalianCitiesAcc.add(1)
>         return False
>
> italianCitiesRDD = citiesRDD.filter(italianCities)
> print("non-Italian cities: ", nonItalianCitiesAcc.value)
>
> numberOfItalianCities = italianCitiesRDD.count()
> print("Italian cities: ", numberOfItalianCities)
>
> cityID_NameRDD = italianCitiesRDD.map(lambda t: (t[0], t[1]))
> cityID_UserNameRDD = profilesRDD.map(lambda t: (t[2], t[1]))
> userName_CityNameRDD = cityID_UserNameRDD.join(cityID_NameRDD).values()
> citiesOccsPythonDictionary = userName_CityNameRDD.values().countByValue()
> print("Cities - Occurrences: " + str(citiesOccsPythonDictionary))
> print("***************\nFinal summary\n***************")
> print("non-Italian cities: ", nonItalianCitiesAcc.value)
> print("Italian cities: ", numberOfItalianCities)
> print("Cities - Occurrences: " + str(citiesOccsPythonDictionary))
> ```
>
> **(a) "non-Italian cities: 0", "Italian cities: 3", "Cities - Occurrences: {'Turin': 1, 'Rome': 2}", then in the final summary "non-Italian cities: 4", "Italian cities: 3" and the same dictionary**
>
> (b) the same as (a), except "non-Italian cities: 2" in the summary
>
> (c) "non-Italian cities: 2" in both places, with "Italian cities: 3" and the same dictionary
>
> (d) none of the other answers is correct
>
> **(The dictionary prints as `defaultdict(<class 'int'>, {'Turin': 1, 'Rome': 2})`.)** *(PoliTo Big Data 2026-02-10)*
>
> | Statement | `nonItalianCitiesAcc` | Printed |
> |---|---|---|
> | `filter(italianCities)` | 0: lazy | nothing |
> | 1st `print` | 0 | `non-Italian cities: 0` |
> | `italianCitiesRDD.count()` | 2: Paris, London | `Italian cities: 3` |
> | `countByValue()` reruns the filter | 4 | `{'Turin': 1, 'Rome': 2}` |
> | summary | 4 | `non-Italian cities: 4` |
>
> | RDD | Entries |
> |---|---|
> | `cityID_NameRDD` | `(1, "Turin")`, `(2, "Rome")`, `(3, "Florence")` |
> | `cityID_UserNameRDD` | `(2, "Paolo")`, `(2, "Luca")`, `(1, "William")`, `(5, "John")` |
> | `join` | `(2, ("Paolo", "Rome"))`, `(2, ("Luca", "Rome"))`, `(1, ("William", "Turin"))` |
> | `.values()` | `("Paolo", "Rome")`, `("Luca", "Rome")`, `("William", "Turin")` |
> | `.values()` | `"Rome"`, `"Rome"`, `"Turin"` |
> | `.countByValue()` | `{"Turin": 1, "Rome": 2}` |
>
> - (a) ✅: no `cache()` on `italianCitiesRDD` → each rerun of the filter adds 2 again
> - (b) ❌: 2 needs `italianCitiesRDD.cache()`
> - (c) ❌: the filter runs **lazily**: only a recipe until an action → the 1st `print` shows 0

## 4. PageRank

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
> ```python
> links = links.groupByKey().cache()                     # (page, neighbors)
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
> On `links`: `cache()` keeps an RDD **in memory** for reuse, and every iteration joins `links`.

> [!NOTE]
>
> **Q. PageRank joins `links` with `ranks` in every iteration. Add appropriate custom RDD partitioning, and explain the changes it brings.** *(HW4, 2024 HW4)*
>
> ```python
> links = edges.partitionBy(8).groupByKey().cache()    # (page, neighbors), hashed by page
> ranks = contribs.reduceByKey(lambda a, b: a + b, 8)  # (page, sum), hashed alike
> ```
>
> - **co-partitioning** → the `join` **avoids the shuffle**
> - `reduceByKey` still shuffles
> - one task for each partition → more partitions, **more parallelism**

> [!NOTE]
>
> **Q. The RDD paper's PageRank program builds `links` once, then runs a loop whose every iteration joins `links` with `ranks`.**
>
> **Ben changes the line `val links = spark.textFile(...).map(...).persist()` to `val links = spark.textFile(...).map(...)`.**
>
> **(A) Is his program still correct?**
>
> ✅: **recompute** using the lineage, whose transformations are **deterministic** → the same `links`.
>
> **(B) What is the downside of the change? Be specific.** *(MIT 6.824 2021 Exam 2)*
>
> **Slower**: without `cache()`, every iteration's `join` recomputes `links` **from scratch**: the file is read and parsed again.

> [!NOTE]
>
> **Q. Ben computes PageRank on a huge link database with code like the RDD paper's.**
>
> **A `for` loop's body joins the persisted `links` RDD with `ranks`, turns the result into contributions, and computes the new `ranks` with `reduceByKey` and `mapValues`.**
>
> **The job takes hours. He times every line: each line in the loop takes a fraction of a second, and the whole loop less than a second.**
>
> **(1) Why does the loop take so much less time than the whole job?**
>
> The loop has only transformations, which run **lazily**: only a recipe until an action. The action after the loop **executes the recipe**.
>
> **(2) Ben then adds `ranks.persist()` after each of the two assignments to `ranks`, since `ranks` is used in every iteration, but the job takes just as long. Explain.** *(MIT 6.824 2020 Exam 2)*
>
> `cache()` keeps an RDD in memory **for reuse**, but each iteration creates a **new RDD** `ranks`, used only once.

> [!NOTE]
>
> **Q. Kevin's Spark driver works on an RDD of key-value pairs.**
>
> **To keep every partition small, he repartitions the RDD by key with `partitionBy`, but some partitions always hold a huge number of records, however many partitions he asks for.**
>
> **Give one possible reason and explain.** *(CMU 15-719 Sp17 Exam 1)*
>
> **Skewed keys**: equal keys must meet in **one partition** → a key with a huge number of records makes one huge partition, whatever the number of partitions.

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
> - one job per `count()`, over the **cached** training data
> - `x` and `h` reach the executors in the closure
>
> ```python
> lines = sc.textFile("train.txt")                                    # "x1,x2,...,t"
> rows = lines.map(lambda line: [float(v) for v in line.split(",")])  # [x1, x2, ..., t]
> train = rows.map(lambda r: (r[:-1], r[-1])).cache()                 # (xn, tn)
>
> def distance(a, b):
>     return sum((a[i] - b[i]) ** 2 for i in range(len(a))) ** 0.5
>
> def MWC(x, h):
>     S = train.filter(lambda p: distance(p[0], x) <= h)              # (xn, tn) in S(x, h)
>     ones = S.filter(lambda p: p[1] == 1).count()
>     zeros = S.filter(lambda p: p[1] == 0).count()
>     return 0 if ones < zeros else 1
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
> - `folds.cache()`: without it, each action recomputes `folds` from scratch, with **new random folds**
> - `MWC` runs Spark jobs itself → called at the driver, so the test fold is `collect()`ed
>
> ```python
> lines = sc.textFile("train.txt")                                    # "x1,x2,...,t"
> rows = lines.map(lambda line: [float(v) for v in line.split(",")])  # [x1, x2, ..., t]
> points = rows.map(lambda r: (r[:-1], r[-1]))                        # (xn, tn)
> folds = points.map(lambda p: (randint(1, K), p)).cache()            # (fold, (xn, tn))
>
> total = 0
> for i in range(1, K + 1):
>     l = [j for j in range(1, K + 1) if j != i]                      # the training folds
>     test = folds.filter(lambda p: p[0] == i).collect()              # [(i, (xn, tn)), ...]
>     wrong = 0
>     for fold, (x, t) in test:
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
>
> - classifier: `train.cache()`, scanned by every `MWC` call
> - cross-validation: `folds.cache()`, scanned in every round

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
> - each average: `(p, 1)` pairs → `(sum, count)` → divide
> - `C` is small: `collect()`ed to the driver, sent to the executors in the closure
>
> ```python
> lines = sc.textFile("points.txt")                                  # "1.5,2.0"
> points = lines.map(lambda line: np.array(line.split(","), float))  # p
> points.cache()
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
> C = centroids(points.map(lambda p: (randint(1, k), p)))            # lines 1, 2
> for i in range(l):                                                 # line 3
>     C = centroids(points.map(lambda p: (closest(p), p)))           # lines 4, 5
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
> - each `count()` is one job over the **cached** `rows`
>
> ```python
> lines = sc.textFile("data.txt")                                   # "0;1;1"
> rows = lines.map(lambda line: [int(v) for v in line.split(";")])  # [a, b, c]
> rows.cache()
> N = rows.count()
>
> def joint(c):
>     inC = rows.filter(lambda r: r[2] == c)                        # [a, b, c], C = c
>     Nc = inC.count()
>     Nac = inC.filter(lambda r: r[0] == 0).count()                 # A = 0, C = c
>     Nbc = inC.filter(lambda r: r[1] == 0).count()                 # B = 0, C = c
>     return Nac * Nbc / (Nc * N)
>
> print(joint(0) / (joint(0) + joint(1)))
> ```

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
> ```python
> lines = sc.textFile("train.txt")                                    # "x1,x2,t"
> train = lines.map(lambda line: float(line.split(",")[-1])).cache()  # t
> y = train.reduce(lambda a, b: a + b) / train.count()                # the model: the mean
>
> lines = sc.textFile("test.txt")                                     # "x1,x2,t"
> test = lines.map(lambda line: float(line.split(",")[-1]))           # t
> errors = test.map(lambda t: abs(y - t)).cache()                     # |y - t|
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
> - each iteration runs 2 jobs over the **cached** `data`
> - `w` is updated at the driver, sent to the executors in the closure
>
> ```python
> lines = sc.textFile("train.txt")                                    # "x1,x2,t"
> data = lines.map(lambda line: [float(v) for v in line.split(",")])  # p = [x1, x2, t]
> data.cache()
> w = [0, 0]
>
> def y(p):
>     return 1 if w[0] * p[0] + w[1] * p[1] >= 0 else -1
>
> while True:
>     M = data.filter(lambda p: y(p) != p[2])                         # p, misclassified
>     if M.count() == 0:                                              # converged
>         break
>     xt = M.map(lambda p: (p[0] * p[2], p[1] * p[2]))                # (x1 t, x2 t)
>     g = xt.reduce(lambda a, b: (a[0]+b[0], a[1]+b[1]))              # the sum over M
>     w = [w[0] + eta * g[0], w[1] + eta * g[1]]
> print(w)
> ```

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
> def GiniIndex(D):  # (features, label)
>     N = D.count()
>     if N == 0:     # an empty part
>         return 0
>     f1 = D.filter(lambda r: r[1] == 1).count() / N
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
>     a = D.filter(lambda r: r[0][i] < t)   # (features, label), feature i < t
>     b = D.filter(lambda r: r[0][i] >= t)  # (features, label), the rest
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
>     D.cache()                       # scanned once per candidate
>     lowest = GiniIndex(D)           # the parent's
>     best = None
>     for i in range(n):
>         for t in thresholds(D, i):  # a few values of feature i
>             G = Split(D, i, t)
>             if G < lowest:
>                 lowest = G
>                 best = (i, t)
>     if best is None:                # no split is lower: a leaf
>         return majority(D)          # its most frequent label
>
>     i, t = best                     # a node, then both of its parts
>     left = train(D.filter(lambda r: r[0][i] < t))
>     right = train(D.filter(lambda r: r[0][i] >= t))
>     return (i, t, left, right)
> ```
>
> - efficient per split: each `count()` is a **distributed** scan of the cached `D`
> - not efficient over all: several jobs **per candidate per node**, one node after another at the driver
> - limitations:
>   1. greedy, with thresholds only among the candidates
>   2. Gini is concave → a split is never higher than its parent, so stop when none is **lower**
