# Lec 7: Cloud Storage Systems

## Exam Facts

- ==**Scale out, not up**==: lots of cheap, commodity PCs instead of one **BIG disk**.
  - a BIG disk: 1) **I/O is a bottleneck**, 2) **cost**, 3) **risk**: putting all eggs in one basket
  - **high aggregate storage capacity**
  - **spread search processing across many machines**: I/O bandwidth proportional to the # of machines
    $$
    T_{\text{scan}} = \frac{\text{data size}}{\text{machines} \times \text{disk bandwidth}}
    $$
- ==**GFS (Google File System)**==: a **highly reliable storage system** atop **highly unreliable hardware**.
  1. **thousands of computers**, each with its own disks
  2. **failures are the norm** → reliability has to come from the software
     - one server may stay up 3 years (1,000 days) → 10k servers lose **10 a day**
  3. **files are huge, but not many**
  4. **write-once, read-many**: files are mutated by **appending**
     - ==**record append**==: supports concurrent appends by many clients
  5. **I/O bandwidth is more important than latency**: batch processing, log analytics

| GFS | ==**HDFS**==, the open-source implementation |
|---|---|
| master | ==**NameNode**== |
| chunkserver | ==**DataNode**== |
| chunk, 64 MB | ==**block**==, 128 MB |

- **Large chunks**:
  1. **minimize the cost of disk seeks** → pushes up the file transfer rate to the disk transfer rate
  2. **minimize master involvement**: less seeking/indexing time, less metadata in its memory
  3. Hadoop MapReduce runs **one task per block** → no millions of tiny tasks
- **3-way replication**: 1 replica in the same rack, 2+ in other, different racks.
  - HDFS ==**block placement**==: one on the local node, two on two nodes of the same remote rack, any others randomly
  - assumes **independent failures**
  - a write goes to **all** replicas, a read to the **closest** one
- **Single master**: keeps **metadata only**, in memory, file data is stored in **chunkservers**.
  1. file and chunk namespaces
  2. mappings from files to chunks
  3. locations of each chunk's replicas
  - 1 and 2 are made persistent via an ==**operation log**==
    - HDFS's ==**Secondary NameNode**== merges it into a checkpoint, and never takes over
  - 3 is learned by **polling chunkservers at startup**, then by ==**heartbeats**==
- The single master's problems:
  - ==**single point of failure**== → add a ==**shadow master**==: read-only access
    - HDFS with **HA** (high availability, Hadoop 2+): a ==**standby NameNode**== takes over
      - it also does the checkpoints, in place of the Secondary NameNode
      - without HA the NameNode stays a single point of failure
  - ==**scalability bottleneck**== → **minimize master involvement**:
    1. **never move data through it**, use it only for metadata
    2. **large chunks**
    3. ==**chunk leases**==: master delegates authority to primary replicas in data mutations
       - the ==**primary**== determines their serial order → all replicas end up identical
- **Read**:
  1. client → master: (file name, chunk index)
  2. master → client: (==**chunk handle**==, the chunk's unique ID, replica locations)
  3. client → **closest** replica: (chunk handle, byte range)
  4. chunkserver → client: chunk data
- **Fault tolerance**:
  - failed chunkserver: no **heartbeat** → master **re-replicates** its chunks elsewhere
  - corrupted data: **checksum**
  - ==**stale replica**==, which missed a write: chunk **version number**
- **Limitations**:
  1. assumes **write-once, read-many** workloads
  2. assumes a **modest number of large files**
  3. emphasizes **throughput over latency**
- **Counting**: a file of size $S$, chunks of size $C$, $r$ replicas, $b$ chunks on different machines, each failing with $p$.
  $$
  \left\lceil \frac{S}{C} \right\rceil \text{ chunks} \qquad r \times S \text{ of disk} \qquad P(\text{file survives}) = (1 - p^{r})^{b}
  $$
  - the last chunk takes only its data: 129 MB = 128 MB + 1 MB
  - the master keeps **one in-memory entry per chunk**, shared by its replicas:
    $$
    \text{max file size} = \min\left(\frac{\text{total disk}}{r}, \frac{\text{master memory}}{\text{entry size}} \times C\right)
    $$
- ==**Replication**==: load balancing and fault tolerance, with data redundancy.
  - clients send **writes** to the ==**leader**==, which synchronizes with the **followers**, and **read** from any

| Replication | ➕ | ➖ |
|---|---|---|
| ==**Single-leader**== | simplicity<br>consistency | single point of failure |
| ==**Multi-leader**==, one per DC | performance (latency)<br>tolerance of DC outages | potential write conflicts → **only use it if necessary** |

- ==**Partitioning**==: load balancing across partitions.
  - ==**hot spot**==: a partition with disproportionately high load

| Partition by | How | ➕ | ➖ |
|---|---|---|---|
| ==**Key range**== | continuous key ranges | range queries | uneven ranges → hot spots<br>manual, needs domain expertise<br>hard to rebalance |
| ==**Hash of key**== | ranges of hashes | automatic<br>easy to balance | no efficient range queries |
| ==**Hash of key + key range**==, e.g. DynamoDB | hash key → partition<br>sort key → order inside | balanced<br>range queries within a hash key | no range queries across hash keys |

- ==**Consistent hashing**==: every node and every data item gets a point on a ring.
  - an item goes to the **first node at or after** its point, wrapping past the largest node to the smallest
  - adding or deleting a node moves **only part of the data**, where hash mod $N$ remaps most objects
  - ==**virtual nodes**==: several ring points per physical node → **better load balancing**

## 1. Scalable Storage

**Metrics to evaluate distributed systems**: 1) scalability, 2) correctness and consistency, 3) fault tolerance and high availability, 4) performance and latency.

## 2. Scale Out, Not Up

> [!NOTE]
>
> **Q. Can we just have a BIG disk for scalable storage? Does it scale?** *(slide question)*
>
> ❌:
>
> 1. **I/O is a bottleneck**: one 3 Gbps disk takes **9.3 hours** to scan 100 Tb
> 2. **cost**: a high-end supercomputer costs much, much more
> 3. **risk**: **putting all eggs in one basket**

100 Tb on 1000 nodes: 3 Tbps aggregated I/O → **33 seconds**.

> [!NOTE]
>
> **Q. Explain and compare the concepts of vertical and horizontal scalability.** *(Linköping BDA Jan 2017, Jun 2018)*
>
> | | Scale up (vertical) | Scale out (horizontal) |
> |---|---|---|
> | **How** | a bigger machine, e.g. a BIG disk | lots of cheap, commodity PCs |
> | ➕ | no SW change | **high aggregate storage capacity**<br>I/O bandwidth proportional to the # of machines |
> | ➖ | **I/O is a bottleneck**<br>**cost**<br>**risk** | **failures are the norm** → reliability has to come from the software |

> [!NOTE]
>
> **Q. Describe a concrete application or use case for which data scalability is important (at most 200 words).**
>
> **Scalability is the key word: an application that merely involves a huge amount of data does not suffice.** *(Linköping BDA Jun 2020)*
>
> **Web search**: the crawl keeps growing, yet every index rebuild must scan all of it in a fixed time.
>
> → **scale out**: I/O bandwidth proportional to the # of machines, so $k$ times the data needs $k$ times the machines.

### 2.1 Failures Are the Norm

> [!NOTE]
>
> **Q. Briefly explain why fault tolerance in distributed systems is important.** *(Buffalo CSE 4/587 Fa22 final)*
>
> **Failures are the norm** → reliability has to come from the software.
>
> One server may stay up 3 years (1,000 days) → 10k servers lose **10 a day**.

- **"Ultra-reliable" HW doesn't really help**: at large scales it still fails, albeit less often.
- Commodity machines give better performance per dollar.
- ~20 **rack failures** in a cluster's 1st year, 40–80 machines each.

## 3. GFS Design

- MapReduce on GFS is a ==**BSP (Bulk Synchronous Processing)**== system: read the entire dataset, compute over it.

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
> P = (1 - 0.01^3)^{1000} = 0.999999^{1000} \approx 0.999 \approx 1
> $$

> [!NOTE]
>
> **Q. Single master to coordinate access: keep metadata only, file data stored in chunkservers (Why?)** *(review, 2024 review)*
>
> To **minimize master involvement**: never move data through it → no **scalability bottleneck**.

> [!NOTE]
>
> **Q. Each Raft peer stores its persistent state in its own set of GFS files and appends new log entries at the end of its own log file.**
>
> **Must it use GFS's "record append" mode?** *(MIT 6.824 2018 Exam 1)*
>
> ❌: **record append** supports concurrent appends by many clients, and each peer is the **only writer** of its log file.

> [!NOTE]
>
> **Q. Which of the following design assumptions apply to HDFS/GFS? (Circle all that apply)**
>
> A. Only amazingly powerful servers can handle the size and complexity of the workload.
>
> B. Any use of a centralized server would cause too much of a bottleneck.
>
> **C. Component failures are expected.**
>
> **D. Files are huge by traditional standards.**
>
> E. File contents are often updated and overwritten. *(CMU 15-440 2010 final)*
>
> - A ❌: lots of cheap, commodity PCs
> - B ❌: a **single master**
> - C ✅: **failures are the norm**
> - D ✅: **files are huge, but not many**
> - E ❌: **write-once, read-many**

## 4. GFS Architecture

<img src="assets/lec7-gfs-architecture.png" alt="GFS architecture" style="zoom:50%;" />

The client asks the master for metadata and the chunkservers for data.

### 4.1 Single Master

> [!NOTE]
>
> **Q. Single master, multiple chunkservers.**
>
> **(a) Anyone can see the potential problem of this design?**
>
> - **single point of failure**: what if master goes offline?
> - **scalability bottleneck**: what if master is overloaded?
>
> **(b) Any solutions?** *(slide question)*
>
> - offline → add a **shadow master**: read-only access
> - overloaded → **minimize master involvement**:
>   1. **never move data through it**, use it only for metadata
>   2. **large chunks**: minimize seeking/indexing time
>   3. **chunk leases**: master delegates authority to primary replicas in data mutations

> [!NOTE]
>
> **Q. Which statements about GFS are true?**
>
> C. A chunkserver uses 64 MB of disk space for each chunk.
>
> **D. Leases help ensure that each chunk has only one primary.** *(MIT 6.5840 2023 Exam 1, 2025 Exam 1)*
>
> - C ❌: the last chunk takes only its data
> - D ✅: **chunk leases**: the master delegates authority to one primary replica at a time

### 4.2 Metadata

> [!NOTE]
>
> **Q. On GFS:**
>
> **(1) Summarize the metadata the master keeps.**
>
> 1. file and chunk namespaces
> 2. mappings from files to chunks
> 3. locations of each chunk's replicas
>
> **(2) In what type of memory does the master store it, and why is that advantageous?**
>
> **Main memory** → master operations are fast.
>
> **(3) If two or more applications overwrite the same chunk data (starting at the same offset) concurrently, what does GFS guarantee about the resulting chunk data?** *(Twente MBD Jan 2019)*
>
> **Consistent but undefined**:
>
> - consistent: the **primary** determines the serial order → all replicas end up identical
> - undefined: the region may mix fragments of the writes

- A chunkserver is the **final arbiter** of what chunks it holds → replica locations aren't logged.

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
> B ✅: the NameNode keeps **one in-memory entry per block**, and larger files have more blocks.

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
> **Q. A NameNode starts on a freshly formatted cluster (empty namespace file, empty operation log). Then:**
>
> 1. **a client creates `/data`**
> 2. **writes `/data/a.txt`**
> 3. **a checkpoint is taken**
> 4. **a client writes `/data/b.txt`**
> 5. **deletes `/data/a.txt`**
> 6. **the NameNode loses power**
> 7. **it restarts**
> 8. **its memory is brought up to date and it continues**
>
> **(a) After a restart, how does the NameNode learn where the block replicas are?**
>
> By **polling the DataNodes at startup**, then by **heartbeats**.
>
> **(b) If it wrote the namespace file only at checkpoints and kept no operation log, what would be wrong after the restart?** *(ETH Big Data Exercise 3)*
>
> The namespace is made persistent via the **operation log** → without it, every change since step 3 is lost:
>
> - `/data/a.txt` reappears, although deleted
> - `/data/b.txt` is missing, although its blocks sit on the DataNodes

> [!NOTE]
>
> **Q. (1) Why does the hardware cost of HDFS grow linearly with the amount of data?**
>
> **Scale out**: lots of cheap, commodity PCs, each with its disks → their number, and so the cost, grows with the data.
>
> **(2) Why is the NameNode a single point of failure?**
>
> A **single master** keeps the metadata → offline, no file can be read or written.
>
> **(3) How is this addressed?** *(ETH Big Data Exercise 3)*
>
> 1. with **HA**, a **standby NameNode** takes over
> 2. the **operation log** makes the metadata persistent → the NameNode can restart

> [!NOTE]
>
> **Q. Describe a detailed scenario in which a system deployed in the cloud must be scaled, but horizontal scaling alone is not sufficient and vertical scaling is needed.**
>
> **Argue why.** *(Tartu Cloud Computing 2022 model paper)*
>
> **An HDFS cluster whose number of files keeps growing**:
>
> 1. **scale out**: more DataNodes → more storage capacity and I/O bandwidth
> 2. but the **single master** keeps **one in-memory entry per block** → its memory fills up, however many DataNodes there are
> 3. → **scale up** the NameNode: an instance type with more RAM

> [!NOTE]
>
> **Q. A GFS cluster has:**
>
> - **300 chunkservers, each with 10 TB of free disk space and 10 GB of available RAM**
> - **a chunk size of 100 MB, with the standard replication factor of 3**
> - **about 10 KB of metadata to store per chunk handle**
>
> **You want to store one very big file. What is the maximum possible file size, and why?** *(Twente MBD Jan 2019, Feb 2022)*
>
> The smaller of two limits, with the master's RAM also 10 GB:
>
> $$
> \begin{aligned}
> \text{disk} &= \frac{300 \times 10\ \text{TB}}{3} = 1000\ \text{TB}\\
> \text{memory} &= \frac{10\ \text{GB}}{10\ \text{KB}} \times 100\ \text{MB} = 10^{6} \times 100\ \text{MB} = 100\ \text{TB}
> \end{aligned}
> $$
>
> → **100 TB**, limited by the **master's memory**.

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
> **Large blocks** → less metadata in the NameNode's memory.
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

### 4.3 Master, Chunkserver, Client

- **Master's responsibilities**:
  1. metadata storage
  2. namespace management/locking
  3. **heartbeats** with chunkservers: give instructions, collect state, track cluster health
  4. chunk creation, re-replication, rebalancing
     - spread replicas across racks to reduce **correlated failures**
     - **re-replicate** data if redundancy falls below a threshold
  5. ==**garbage collection**==, simpler and more reliable than file delete
     - master logs the deletion, renames the file to a hidden name
     - lazily garbage collects hidden files
  6. stale replica deletion
- **Chunkserver**: stores chunks on local disk, each with a **version number** and **checksum**.
  - no file data caching
- **Client**: control requests to the master, e.g. `ls`, data requests to chunkservers, e.g. `cat`.
  - **caches no file data, but metadata**

> [!NOTE]
>
> **Q. GFS chunkservers store each chunk's version number persistently on disk. What would break if they kept version numbers only in memory?** *(MIT 6.824 2017 Exam 1)*
>
> **Stale replica** deletion: after a restart, the master can't tell which replicas missed a write → clients may read stale data.

## 5. File Read and Write

### 5.1 File Read

> [!NOTE]
>
> **Q. (a) Briefly explain the read operation in GFS.**
>
> 1. client → master: (file name, chunk index)
> 2. master → client: (**chunk handle**, replica locations)
> 3. client → **closest** replica: (chunk handle, byte range)
> 4. chunkserver → client: chunk data
>
> **(b) What is the role of the primary?** *(KTH ID2221 review 1)*
>
> None in reads: any replica serves them.
>
> **Chunk leases**: master delegates authority to it in data mutations, and it determines their serial order.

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

> [!NOTE]
>
> **Q. In Google File System (GFS), when a client needs to access data, it contacts the master and gets the data from the master. (✅/❌)** *(CMU 15-440 2009 final)*
>
> ❌: the **single master** keeps **metadata only**, file data is stored in **chunkservers**.

> [!NOTE]
>
> **Q. True or false, with a short reason for each. In the Google File System:**
>
> **(1) A client application can append to existing files.**
>
> ✅: files are mutated by **appending**.
>
> **(2) Client applications need to know the chunk index in order to read or write in a file.**
>
> ❌: the application gives a byte range, and the GFS client computes the chunk index:
>
> $$
> \text{chunk index} = \left\lfloor \frac{\text{byte offset}}{64\ \text{MB}} \right\rfloor
> $$
>
> **(3) The master keeps a record of all chunk locations at all times.** *(Twente MBD Jan 2018)*
>
> ❌: replica locations are learned by **polling chunkservers at startup**, then by **heartbeats**.

### 5.2 File Write

1. application originates the request: (file name, data)
2. GFS client translates the request and sends the master (file name, chunk index)
3. master responds with chunk handle and primary and secondary replica locations
4. client pushes the data to all replicas' **buffers**
   - **may form a pipeline**: client → one replica → the next
5. client sends the write command to the primary
6. **primary determines serial order for data mutations** in its buffers, writes them in that order
7. primary sends the serial order to the secondaries, which write in that order
8. secondaries respond to the primary
9. primary responds to the client

> [!NOTE]
>
> **Q. The customers will use a low-latency cloud storage system to capture Facebook status updates: propagating them is not critical, and losing a set of updates is acceptable in rare cases.**
>
> **Draft a modified GFS write protocol that improves write latency when the application tolerates non-atomic distribution of changes.** *(CMU 15-719 Fa13 practice MT, Fa14 practice MT2)*
>
> Replicate in the **background**:
>
> 1. client ↔ master: (file name, chunk index), then primary and secondary replica locations
> 2. the client pushes the data to the **primary only**
> 3. the primary writes it and **responds at once**
> 4. the primary sends it to the secondaries in the background
>
> A primary crash before step 4 loses those updates, which is acceptable here.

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
> ✅: the 3 replicas on **3 different racks** → a rack failure takes out only one: less **correlated failure**.
>
> - ➖ slower writes: the pipeline crosses racks twice instead of once
>
> **(3) A block is stored on Nodes 3, 4 and 5, and a task on Node 6 must process it; Nodes 4, 5 and 6 share a rack. Which replica does Node 6 read?** *(ETH Big Data Exercise 3)*
>
> **Node 4 or 5**: a read goes to the **closest** replica, at distance 2, where Node 3 is at 4.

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
> **(3) Why does the client write data directly to the DataNodes instead of through the NameNode?** *(ETH Big Data Exercise 3)*
>
> **Minimize master involvement**: never move data through it → no **scalability bottleneck**.

> [!NOTE]
>
> **Q. True or false?**
>
> **(1) The HDFS namespace is a hierarchy of files and directories.**
>
> (2) All blocks of an HDFS file are stored sequentially on a single disk for faster access.
>
> (3) A client writing a file contacts the NameNode and then sends the data to it; the NameNode writes the data to several DataNodes in a pipeline.
>
> (4) With a block size of 64 MB, an 80 MB file actually takes 128 MB of physical space (two 64 MB blocks).
>
> **(5) A cluster can have thousands of DataNodes and tens of thousands of HDFS clients.**
>
> **(6) NameNodes keep the namespace in DRAM and on disk.**
>
> (7) The locations of block replicas are part of the persistent checkpoint the NameNode stores in its local file system. *(ETH Big Data Exercise 3)*
>
> - (1) ✅: file namespaces are metadata of the NameNode
> - (2) ❌: a file's blocks are spread across many DataNodes
> - (3) ❌: never move data through the **single master**, the client pushes it to the DataNodes
> - (4) ❌: the last block takes only its data: $64 + 16 = 80$ MB
> - (5) ✅: **thousands of computers**
> - (6) ✅: in memory, made persistent via an **operation log**
> - (7) ❌: learned by **polling the DataNodes at startup**

## 6. Fault Tolerance

- **Write fails** → rewrite.
  - replicas are then **not bitwise identical**
  - checksums skip inconsistent file regions

> [!NOTE]
>
> **Q. A MapReduce task overwrites an existing GFS file `out.txt` with a single write call, and the write returns an error.**
>
> **Meanwhile, a check program on another machine opens `out.txt`, reads it and closes it, and sees the new bytes the failed write tried to write; run again, it reads the old bytes.**
>
> **Describe a scenario in which this happens.** *(MIT 6.824 2016 Exam 1, 2020 Exam 1)*
>
> 1. the write goes to **all** replicas, but one secondary misses it, e.g. through a network failure → the write returns an error
> 2. a read goes to the **closest** replica → one run reads a replica with the new bytes, the next one the replica that missed them

- **Chunkserver fails**:
  1. master detects a failed **heartbeat**
  2. decrements the replica count of all chunks on the dead chunkserver
  3. **re-replicates** chunks missing replicas elsewhere
- **High availability**:
  1. **fast recovery**: master and chunkservers restart in seconds
  2. **3 replicas** by default
  3. **shadow master**
- **Data integrity**: **checksum** every 64 KB block in each chunk.
- **Benchmarks**:
  - reads reach **75–80%** of the network limit, writes **50%**
  - kill 1 chunkserver: **15,000 chunks (600 GB) restored in 23.2 mins**
  - kill 2: 266 chunks left with 1 replica, **restored to at least 2 within 3 mins**

> [!NOTE]
>
> **Q. Ben replaces GFS chunk replication with Raft.**
>
> **Each chunk is assigned to one Raft cluster, a leader and two followers; clients send writes and appends for a chunk to its leader, which replicates them through Raft, so there is no separate data flow.**
>
> **Everything else stays: leases to the leader, clients caching chunkserver locations, reading from the closest server. Which are true?**
>
> B. Unlike the old design, Ben's design keeps operating despite the failure of one chunkserver.
>
> C. Raft lets clients perform more mutating chunk operations per second than the old design. *(MIT 6.5840 2024 Exam 1)*
>
> - B ❌: the old design does too: 3 replicas, and the master **re-replicates** the failed chunkserver's chunks
> - C ❌: all data now passes through the leader, where the old design pushes it as a **pipeline**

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
> - no **heartbeat** → the NameNode **re-replicates** the DataNode's blocks elsewhere
>
> **(3) high sequential read/write performance?** *(ETH Big Data Exercise 3, CMU 15-719 Sp17 Exam 1)*
>
> - **large blocks** minimize the cost of disk seeks
> - **scale out**: a file's blocks are read and written on many DataNodes in parallel

> [!NOTE]
>
> **Q. The frameworks for distributed storage of big data in the course are at least partly centralized (they have a single managing machine).**
>
> **(1) List the distributed storage frameworks for big data that you know.**
>
> **GFS**, and its open-source implementation **HDFS**.
>
> **(2) For each, which aspects of the system (storage of what, which operations) are centralized?**
>
> The **single master** (HDFS: NameNode):
>
> - storage: **metadata only**, in memory: 1) namespaces, 2) mappings from files to chunks, 3) replica locations
> - operations: namespace management, chunk creation, re-replication, garbage collection, chunk leases
>
> File data isn't centralized: it is stored in **chunkservers**.
>
> **(3) For each, what measures, if any, achieve fault tolerance when the master fails?** *(Twente MBD Jan 2018)*
>
> 1. **shadow master**: read-only access (HDFS with **HA**: a **standby NameNode** takes over, the Secondary NameNode only makes checkpoints)
> 2. **operation log**: makes namespaces and mappings persistent
> 3. **polling chunkservers at startup**: replica locations

## 7. Limitations

- **Large chunk size**: a small file can be a **hot spot** on its chunkservers if many clients access it.

## 8. Designs for Scalable Storage

**Replication + partitioning → scalability + availability**

> [!NOTE]
>
> **Q. Correct or wrong?**
>
> **Justify in two to four sentences: "While read scalability can be achieved by scaling horizontally (scale out), it cannot be achieved by scaling vertically (scale up)."** *(Linköping BDA Jun 2020)*
>
> ❌: a bigger machine also serves more reads, up to the biggest one that exists.
>
> **Scale out** has no such limit: clients **read** from the leader or any follower.

> [!NOTE]
>
> **Q. Replicating and sharding data over thousands of servers are the two main tools for serving a high request rate. True or false?**
>
> **(a) Sharding is likely to perform better than replication when the same few items are the targets of most read requests.**
>
> ❌: **partitioning** puts each popular item on one partition, a **hot spot**, where **replication** balances its load.
>
> **(b) Sharding lets more distinct items be stored in a given amount of RAM than replication.**
>
> ✅: **partitioning** stores each item once, **replication** has data redundancy.
>
> **(c) Sharding requires more work than replication when the underlying data is written.** *(MIT 6.5840 2023 Exam 2)*
>
> ❌: the leader must synchronize a write with every follower, where partitioning touches one partition.

> [!NOTE]
>
> **Q. Critics say elasticity only helps the simplest applications, and that even there an important back-end component is not elastic.**
>
> **Argue in favour, name the component, and say why this is still not a major obstacle.** *(CMU 15-719 Sp16 Exam 1, Sp17 Exam 1)*
>
> - **In favour**: web servers only read → they **scale out** by adding servers.
> - **The component**: the back-end **database**, which takes the writes.
>   - clients send **writes** to the **leader** → more replicas don't help
> - **Not a major obstacle**: orders are a small part of the load next to reading pages.

> [!NOTE]
>
> **Q. On storing big data reliably on a cluster:**
>
> **(a) Name the storage frameworks you know that can store big datasets reliably and long-term on a cluster.**
>
> 1. distributed file systems: **GFS**, **HDFS**
> 2. key-value stores: **DynamoDB**
>
> **(b) Which types of write operation does each support, that is, where in the dataset can each write?**
>
> - GFS, HDFS: **write-once, read-many**, files are mutated by **appending**
> - key-value store: put or delete **any item, by key**
>
> **(c) A company stores a large number of user emails: new emails must be added to the dataset, and when users delete old emails that data must be erased.**
>
> **Which framework is the best choice, why, and how would you organize the data? An email has a sender, one or more destinations, a body of text and a date.** *(Twente MBD Feb 2022)*
>
> **A key-value store**: erasing one email is a delete by key, which **write-once** files don't support.
>
> Partition by **hash of key + key range**:
>
> - hash key = the owner's **user ID** → balanced
> - sort key = **date** + email ID → range queries within a user
> - value: sender, destinations, body

### 8.1 Adding or Removing Nodes

- **Rebalancing goals**: 1) share the load fairly, 2) keep accepting reads and writes, 3) minimize data moving (network and disk I/O).

> [!NOTE]
>
> **Q. Strawman solution, hash mod $\boldsymbol{N}$: objects 5, 7, 10, 11, 27, 29, 36, 38, 40 go to node**
>
> $$
> i = h(x) \bmod 4, \qquad h(x) = x + 1
> $$
>
> **What happens if a computer joins or fails ($\boldsymbol{k \pm 1}$) or different clients have different estimate of $\boldsymbol{k}$?** *(slide question)*
>
> **Many objects get remapped to new nodes** → they must **move over the network**, e.g. add one machine:
>
> | $x$ | 5 | 7 | 10 | 11 | 27 | 29 | 36 | 38 | 40 |
> |---|---|---|---|---|---|---|---|---|---|
> | $h(x) \bmod 4$ | 2 | 0 | 3 | 0 | 0 | 2 | 1 | 3 | 1 |
> | $h(x) \bmod 5$ | 1 | 3 | 1 | 2 | 3 | 0 | 2 | 4 | 1 |
>
> - 8 of the 9 objects move
> - clients with **different estimates** of $k$ send most objects to different nodes

> [!NOTE]
>
> **Q. When assigning keys to the nodes of a key-value store cluster, what important property does consistent hashing provide compared with the traditional $\boldsymbol{\textbf{hash}(\textbf{key}) \bmod n}$ mapping, for $\boldsymbol{n}$ nodes?**
>
> **Explain informally how it works.** *(CMU 15-719 Fa13 MT, Fa14 practice MT2, KTH ID2221 review 1)*
>
> **Property**: adding or deleting a node moves **only part of the data**, where hash mod $n$ remaps most objects.
>
> 1. every node and every data item (by the hash of its key) gets a point on a **ring**
> 2. an item goes to the **first node at or after** its point, wrapping past the largest node to the smallest

<img src="assets/lec7-consistent-hashing.png" alt="Consistent hashing ring" style="zoom:30%;" />

Clockwise: node 1 holds A and E, node 2 B, node 3 C and D.

> [!NOTE]
>
> **Q. Many distributed systems use consistent hashing instead of traditional hashing.**
>
> **(A) Give one way it performs better when failures occur (e.g. in DHTs or CDNs).**
>
> A failed node moves **only part of the data**, its own items, to the next node, where hash mod $N$ remaps most objects.
>
> **(B) Give one way it performs better when nodes have different views of which servers are available.** *(CMU 15-440 Fa16 MT2, Linköping BDA Jun 2020)*
>
> Views differing by one node disagree **only on part of the data**, where hash mod $N$ sends most objects to different nodes.

> [!NOTE]
>
> **Q. A Chord ring has identifiers 0 to 11 and four nodes, at 0, 3, 6 and 9.**
>
> **(a) At which node do you expect to find key 10?**
>
> **Node 0**: no node is at or after 10 → wrapping past the largest node to the smallest.
>
> **(b) At which node do you expect to find key 9?** *(CMU 15-440 2010 final, UIUC CS 425 Sp16 MT2)*
>
> **Node 9**: the **first node at or after** its point.

> [!NOTE]
>
> **Q. A "smart highway" system stores large amounts of immutable image data: photos of cars and of car tags.**
>
> **(a) Would you hold this data in a KVT, a scalable key-value store such as a distributed hash table? If so, what exactly are the key and the value?**
>
> ✅, each image is written once and read by its ID:
>
> - **key**: a unique image ID
> - **value**: the image
>
> **(b) Why does this avoid a scalability limit that would be a show-stopper?**
>
> **Partitioning**: load balancing across partitions, and **consistent hashing** lets nodes be added, moving **only part of the data**.
>
> **(c) Define a KVT "hot spot".**
>
> A node (partition) with **disproportionately high load**.
>
> **(d) Is this KVT at risk of hot spots? Explain why not, or give two concrete examples of how they could arise.** *(Cornell CS 5412 2018 prelim)*
>
> ✅:
>
> 1. **uneven ring points**: one node owns a far larger range → **virtual nodes**
> 2. **popular images**: one car's photos are requested far more often → their node is hot

> [!NOTE]
>
> **Q. A KVT stores (key, value) pairs with string keys and integer values. A task must scan from key A to key B in alphabetical order and sum the values.**
>
> **Do you prefer a highly random key-hashing function, or one that preserves key order, so that the node owning A is first in a sequential list of nodes and the last one owns B?** *(Cornell CS 5412 2018 prelim, CMU 15-719 Sp16 Exam 1)*
>
> **Key order**: partitioning by **key range** supports **range queries** → only the nodes from A to B are scanned.
>
> **Hash of key** has **no efficient range queries**: every node must be asked.

> [!NOTE]
>
> **Q. You want to build a large distributed system that stores cookie recipes, each under its recipe's full name.**
>
> **Recipes are small, so the recipe data itself goes into the P2P system instead of staying on the original nodes.**
>
> **A friend points out that Chord is very efficient: few lookups find the node that holds the data.**
>
> **In about two sentences, explain to your friend why putting this data straight into a DHT such as Chord, with `key = recipe name, value = recipe data`, is a really bad design decision.** *(CMU 15-440 2010 final)*
>
> A DHT partitions by **hash of key** → it finds a recipe only by its **exact** name.
>
> **No efficient range queries**: a search by partial name or ingredient must ask **all nodes**.

### 8.2 Routing Requests

1. **contact any node** (e.g. a round-robin load balancer): it responds if it has the data, else forwards and relays the reply
2. send all requests to a **routing tier** first, which forwards them
3. the **client is aware** of the assignment of partitions to nodes: no intermediary

> [!NOTE]
>
> **Q. In a DHT using a ring mapping:**
>
> **(a) How is a key mapped to a node?**
>
> Nodes and keys get points on a **ring**, and a key goes to the **first node at or after** its point.
>
> **(b) In the most basic DHT, each node tracks only its predecessor and successor. What problem appears as the network grows?** *(CMU 15-440 2011 final)*
>
> **Slow lookups**: a request is forwarded node by node → up to $N - 1$ hops for $N$ nodes.
