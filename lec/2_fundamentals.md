# Lec 2: Cloud Computing Fundamentals

## Exam Facts

- ==**Cloud computing**==: a model for enabling **ubiquitous, convenient, on-demand network access** to a **shared pool** of configurable computing resources.
  - resources: networks, servers, storage, applications, and services
  - **rapidly provisioned and released** with **minimal management effort** or service provider interaction
- **Computing as a utility**: deliver computing resources over the **Internet**, as a **metered service**.
  1. ==**dynamic provisioning**==: **pay-as-you-go**, with **no up-front commitment**
  2. ==**scalability**==: **"infinite" capacity**, available on demand
  3. ==**elasticity**==: **scale up or down** with demand

- **Same cost, result 1000 times sooner** if perfectly parallel:
  $$
  1\ \text{instance} \times 1000\ \text{h} = 1000\ \text{instances} \times 1\ \text{h}
  $$

<img src="assets/lec2-provisioning.png" alt="Provisioning strategies" style="zoom:20%;" />

Capacity vs. demand:

1. **provisioning for peak load** → **unused resources**
2. **underprovisioning** → demand **not served**, then users leave
3. **on demand** (cloud) → **pay for what you used**

- **Move to the cloud** if, with the same user-hours and revenue:

  $$
  \text{Cost}_{\text{cloud}} \ll \frac{\text{Cost}_{\text{datacenter}}}{\text{Util}}
  $$

  - $\text{Util}$: the fraction of paid hours used → the right side is the cost per **useful** hour
  - **steady** load ($\text{Util} \approx 1$) → own datacenter, **peaky** load → cloud

- **Users** get:
  1. **better capital utilization**: **no charge when capacity is not used**
  2. **elasticity**: easy to scale up and down
  3. **access to complex infrastructure** without internal resources
- **Providers** run a **highly profitable business**:
  1. ==**resource pooling**==: resources are pooled to serve consumers in a **multi-tenant** model → **high utilization**
  2. ==**economy of scale**==: 50K vs. 1K servers → **cost 5 to 7 times lower**
  3. ==**statistical multiplexing**==: users peak at different times → **fewer servers than the sum of their peaks**

<img src="assets/lec2-pricing.png" alt="Pricing summary" style="zoom:40%;" />

The **?** on Reserved: $U$ upfront, then $\text{discount} \times R$ per hour ($R$: on-demand rate) → cheaper only after enough hours $t$:

$$
\text{Cost}(t) = \boldsymbol{U} + \textbf{discount} \times R \times t \le Rt \iff t \ge \frac{U}{(1 - \text{discount})R}
$$

| | ==**Reserved**== | ==**On-demand**== | ==**Spot**== |
|---|---|---|---|
| **Cost** | an **up-front fee** for 1 to 3 years, then a **significant discount** | **pay-as-you-go** | **much cheaper** |
| **Service guarantee** | **always serviced**, regardless of the datacenter load | never terminated, but may find no capacity | **none**: **revoked** whenever the cloud needs the capacity back |
| **For the provider** | **locks in long-term users**, **predicts future demand** | the **fundamental** business model | **leftover capacity on sale** → higher utilization |

- **EC2 performance** is **never guaranteed**, since tenants share the HW:
  - CPU: set by the **vCPU count** and the **clock speed**
  - network: farther apart → **RTT ↑** → less **bandwidth** for a TCP connection:

    $$
    \text{bandwidth} \le \frac{\text{window}}{\text{RTT}}
    $$

- ==**Security group**==: a **virtual firewall** of an instance: rules allow traffic by protocol, port and address, the rest is blocked.

## 1. Datacenters

- ==**Datacenter**==: **commodity servers** in **racks**, racks in **cells**, linked by a **tree** of switches.

> [!NOTE]
>
> **Q. Barroso et al. write that an application needing more servers than fit in one rack must cope with large discrepancies in latency, bandwidth and capacity.**
>
> **Give an example of where these come from in a warehouse-scale computer, and what they imply for applications.** *(CMU 15-719 Sp17 Exam 2)*
>
> - **Where**: a rack's servers share one switch, and racks are linked by a **tree** of switches.
>   - farther apart → **RTT ↑** → less **bandwidth**, while capacity grows: a server's, a rack's, a cell's
> - **Implication**: keep computation **near its data**, on the same server, else in the same rack.

## 2. Definitions

- ==**Utility computing**==: computing as the **5th utility**, after water, electricity, gas and telephony (McCarthy, 1961).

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

## 3. Elasticity

- **With cloud**: a consumer **unilaterally** provisions servers **as needed, automatically**, without human interaction.
  - ➕
    1. flexible
    2. minimal overhead
    3. quick and easy
- Demand is **elastic**: a startup needs its 100 servers only at **peak**.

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
> **Longer**: too much capacity only means **unused resources**, and scaling too often wastes started minutes.

> [!NOTE]
>
> **Q. A system that runs batch machine-learning training on Spot instances (Proteus) and an elastic web service both change their number of machines over time.**
>
> **How does the main consideration of the scaling policy differ?** *(CMU 15-719 Sp17 Exam 2)*
>
> - **Batch training**: a fixed amount of work → minimize its **cost and time**, e.g. add machines while **Spot** is cheap.
> - **Web service**: **elasticity**: scale up or down with demand, or it is **not served** in time.

## 4. Cloud Economics

- **Better capital utilization**: the unit cost of on-demand capacity may be **higher**, offset by **no charge when capacity is not used**.
- **Resource pooling**: resources are allocated dynamically by demand → **illusion of infinite resources**.
  - ==**location independence**==: **no control or knowledge** of the exact location, but may specify the country, state or datacenter

<img src="assets/lec2-multiplexing.png" alt="Stacked server requests" style="zoom:25%;" />

The stack peaks at about 270 servers, while the 3 users' peaks sum to about 380.

> [!NOTE]
>
> **Q. Give two advantages of cloud computing that prompted the Obama for America campaign to adopt the cloud model.** *(CMU 15-719 Fa14 MT)*
>
> 1. **Elasticity**: scale up for the peaks (debates, election night), down after them.
> 2. **Dynamic provisioning**: **pay-as-you-go**, with **no up-front commitment** to servers useless after the election.

> [!NOTE]
>
> **Q. You consult for a medium-sized company shipping to a stable set of customers.**
>
> **It owns about 100 servers (HPC, EMC, VMware) used for software development, financial modelling, payroll and pension, order taking, vendor and customer management; a small IT staff reliably meets its needs.**
>
> **The CEO has been told that smart companies use the cloud. If you may ask one question, what is it and why?** *(CMU 15-719 Fa13 MT)*
>
> **"Is your load peaky, or will it become so?"**
>
> - **peaky** load → cloud
> - **steady** load → own datacenter: 100 servers kept busy by a stable set of customers have $\text{Util} \approx 1$, and the cloud saves nothing

> [!NOTE]
>
> **Q. An oil and gas company: each site it explores costs \$1M per day for the drilling rig and is never explored for less than a month.**
>
> **Drilling decisions come from simulations that run on thousands of nodes for months at a time. It operates in almost all time zones.**
>
> **Should it convert its computing to the public cloud?** *(CMU 15-719 Sp16 Exam 1)*
>
> ❌: a **steady** load → own datacenter: thousands of nodes for months at a time, in all time zones.
>
> $$
> \text{Util} \approx 1 \implies \frac{\text{Cost}_{\text{datacenter}}}{\text{Util}} \approx \text{Cost}_{\text{datacenter}}
> $$
>
> Thousands of nodes also get the **economy of scale** themselves.

> [!NOTE]
>
> **Q. Kayvon Inc., a startup, is asked by a city to record near misses and accidents at busy intersections 24 hours a day, 365 days a year.**
>
> **Cameras and dedicated computers at each intersection capture 20 frames per second, denature the video for privacy and detect the interesting cases locally, because bandwidth to the cloud is limited; only the data of interesting cases goes to the cloud for storage and possible further analysis.** *(CMU 15-719 Sp17 Exam 1)*
>
> **(i) For each cloud benefit, say whether it matters to the company and why: VM elasticity; no upfront cost; reduced IT maintenance.**
>
> - **VM elasticity** ❌: the cloud only stores and analyzes uploads, a slowly growing load with no peaks to scale up for.
> - **No upfront cost** ✅: **pay-as-you-go**, with **no up-front commitment** → a startup's money goes into its product.
> - **Reduced IT maintenance** ✅: **access to complex infrastructure** without internal resources.
>
> **(ii) The company grows to cover 75% of the world's big cities. Should it build its own private cloud?**
>
> ✅: a **steady** load, 24 hours a day → own datacenter, and with that many servers the **economy of scale** too.

> [!NOTE]
>
> **Q. The lecturer's claim: to experience elastic cloud computing there must be (1) many users, (2) each with small computing needs, (3) with unrelated and different workloads.** *(CMU 15-719 Sp16 Exam 1)*
>
> **(a) Why are these three features needed?**
>
> A user can **scale up** only if the **pooled** resources have spare capacity:
>
> 1. **many users** → a large pool
> 2. **small needs** → one user's growth is small next to the pool
> 3. **unrelated workloads** → **statistical multiplexing**: users peak at different times, so some capacity is always free
>
> **(b) Give a usage scenario that does not enjoy elasticity, say which feature it violates and why.**
>
> **Netflix** violates "small": no provider keeps spare capacity for ten times its growth → capacity is planned ahead by contract.

> [!NOTE]
>
> **Q. A colleague says cloud computing was invented because of special shopping days: Cyber Monday (Amazon, over \$3B of online sales) and Singles' Day (Alibaba, over \$14B).** *(CMU 15-719 Sp17 Exam 1)*
>
> **(a) One reason this might be false.**
>
> **Statistical multiplexing** needs users who peak at different times, but all shops peak on the **same day**.
>
> **(b) One reason it might be true.**
>
> **Provisioning for peak load** → **unused resources** the rest of the year → the shop rents them out, as Amazon did.

> [!NOTE]
>
> **Q. A database vendor says the cloud is only timesharing, client/server and leased computers, yet its product can back up to Amazon S3.** *(CMU 15-719 Fa13 practice MT)*
>
> **(I) Why would a customer back up to S3 instead of using the vendor's backup solution?**
>
> **Pay-as-you-go** per GB, with **no up-front commitment**: no backup servers of its own to buy and run.
>
> **(II) How is cloud computing like timesharing?**
>
> **Resource pooling**: many users share the same resources in a **multi-tenant** model.
>
> **(III) How is it like leased computers?**
>
> The customer pays a periodic fee for HW it doesn't own → **no up-front commitment**.

## 5. Cloud Pricing

| Cost driver | Charged |
|---|---|
| **Compute** (EC2) | per hour/second, by **instance type** |
| **Storage** (S3, EBS) | per GB, tiered |
| **Data transfer** | **outbound** per GB<br>**inbound** mostly free |

- **Price by location** (**N. Virginia < Tokyo**): 1) cooling, 2) manpower, 3) land, 4) policy.
- **Spot** used to be **auction-like**:
  1. users **bid**
  2. the cloud posts a **spot price** periodically
  3. **bids above that price** win and pay it
  4. running instances with a **lower bid** are **terminated**
  - today: **no bidding**, the cloud sets the spot price by supply and demand
- Users combine Spot with periodic **checkpointing** and recovery upon revocation → **over 50% saved**.

> [!NOTE]
>
> **Q. Does it make sense to have a higher spot price than on-demand?** *(slide question)*
>
> ❌: Spot has **no service guarantee** → users would pick on-demand.

> [!NOTE]
>
> **Q. Why so many different pricing models?** *(slide question)*
>
> ==**Market segmentation**==:
>
> 1. **reserved**: **locks in long-term users**, **predicts future demand** → capacity planning
> 2. **on-demand**: the **fundamental** business model
> 3. **spot**: **leftover capacity on sale** → higher utilization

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

## 6. EC2 Instances

- ==**Instance type**==, e.g. `c5.large`: a **family** (C) and a **size** (`large`: how many vCPUs, how much memory).
- ==**Region**==: a location, e.g. N. Virginia, made of isolated ==**availability zones**==, each one or more datacenters.

| Family | Suits |
|---|---|
| **General purpose** (T, M) | a **balance** of compute, memory and network, e.g. web servers |
| **Compute optimized** (C) | **CPU-bound** apps, e.g. batch processing |
| **Memory optimized** (R) | **large data sets in memory**, e.g. Spark |
| **Storage optimized** (I) | heavy **reads and writes on local disks**, e.g. HDFS |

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
> CPU performance is set by the **vCPU count** and the **clock speed**. Same vCPU count → the clock speed decides, in both tests:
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
> **Explain the differences in RTT and bandwidth.** *(HW1, 2024 HW1, 2024 EC2 measurement tutorial)*
>
> **Farther apart → RTT ↑ → less bandwidth**, whatever the instance type:
>
> $$
> \text{bandwidth} \le \frac{416\ \text{KiB}}{60\ \text{ms}} \approx 57\ \text{Mbps}
> $$

> [!NOTE]
>
> **Q. (a) Is network performance consistent over time (e.g., time of day, different pairs of instances, etc.)?**
>
> ❌: **never guaranteed**, since tenants share the HW → it varies with their load.
>
> **(b) Give one service-level property that course projects assumed EC2 provides but that is not guaranteed.** *(2024 EC2 measurement tutorial, CMU 15-719 Sp17 Exam 2)*
>
> **Performance**: **never guaranteed**, since tenants share the HW.

> [!NOTE]
>
> **Q. What are security groups used for?** *(EC2 tutorial, 2024 EC2 tutorial)*
>
> A **virtual firewall** of an instance: rules allow traffic by protocol, port and address, the rest is blocked.
