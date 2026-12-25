# Lec 1: Introduction

## Exam Facts

The course answers 3 questions about big data, one per part:

| Part | Question | Answer | Topics |
|---|---|---|---|
| 1. **Basics of cloud computing** | how can we **crunch** the massive amount of data? | ==**Cloud datacenters**==:<br>1) **over 100K servers**<br>2) costs in **billions of dollars**<br>3) **geographically distributed** | cloud concept and fundamentals<br>service models<br>virtualization<br>container & Kubernetes<br>serverless computing |
| 2. **Cloud storage systems** | how to **store and access** big data? | ==**Distributed cloud storage**==: **partition** the data across many machines, access the parts **in parallel** | GFS/HDFS<br>scalable storage designs |
| 3. **Big data and AI systems** | how to **process** big data? | ==**Distributed computing**==: **big data and AI systems** split one job across many machines | MapReduce<br>Spark<br>cluster management<br>GPU cloud and AI systems |

- ==**Cloud-scale AI systems**==:
  - manage **hundreds of thousands of GPUs**
  - expose AI services to users, such as **training jobs** and **LLM serving APIs**

## 1. Big Data Needs Cloud Datacenters

> Data outgrows any one machine: the Large Hadron Collider generates 40 TB per second, and a search index holds over 100 PB.

> [!NOTE]
>
> **Q. How can we crunch the massive amount of data?** *(slide question)*
>
> **Cloud datacenters**:
>
> 1. **over 100K servers**
> 2. costs in **billions of dollars**
> 3. **geographically distributed**

## 2. Storing and Processing Big Data

> [!NOTE]
>
> **Q. Now that we have computing resources in cloud. What's next?**
>
> **(a) How to store and access big data?**
>
> **Distributed cloud storage**: **partition** the data across many machines, access the parts **in parallel**.
>
> - e.g. HDFS, Amazon DynamoDB, Alluxio
>
> **(b) How to process big data?** *(slide question)*
>
> **Distributed computing**: **big data and AI systems** split one job across many machines.
>
> - e.g. Spark, TensorFlow, PyTorch

<img src="assets/lec1-pai.png" alt="ML platform running users' jobs on GPU servers" style="zoom:45%;" />

A user's training job is split into tasks (a parameter server PS, workers, an evaluator), and the **resource scheduler and monitor** launches them on shared GPU servers.
