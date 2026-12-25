# Lec 3: Service Models and Challenges

## Exam Facts

| Deployment model | Definition | Property |
|---|---|---|
| ==**Public cloud**== | made available to the **general public**, via the Internet | **multi-tenant** virtualization, global-scale infrastructure |
| ==**Private cloud**== | used **solely by an organization** | **greater control, security, and resilience**<br>with the benefits of **on-demand provisioning** |
| ==**Hybrid cloud**== | **multiple clouds** (private, public, etc.) that **remain independent entities, but interoperate** | **applications and data flow across clouds** |

| Service model | Providers give you | You control | Example |
|---|---|---|---|
| ==**IaaS**== (Infrastructure-as-a-Service) | the **computing infrastructure**: "bare-metal" machines | **full control** of OS, storage, applications,<br>and some networking components (e.g., firewalls) | Amazon EC2, used by Netflix |
| ==**PaaS**== (Platform-as-a-Service) | a **software platform**, or **middleware**, where applications run<br>**automatic scalability** | the deployed applications and host environment<br>**no control of OS, storage, or network** | Google App Engine |
| ==**SaaS**== (Software-as-a-Service) | a **piece of software/application** | nothing: **simply use it through the Internet** | Gmail, Office 365 |

<img src="assets/lec3-responsibilities.png" alt="Separation of responsibilities" style="zoom:40%;" />

You manage all 9 layers on-premises, down to O/S with IaaS, applications and data with PaaS, none with SaaS.

<img src="assets/lec3-comparison.png" alt="A comparison" style="zoom:40%;" />

A **tradeoff between flexibility and "built-in" functionality**.

- **Other X-as-a-Service**, **closer to PaaS than IaaS**: you manage only applications and data.
  - **FaaS** (Function-as-a-Service), e.g. AWS Lambda: users **simply write the code**, leaving **all server provisioning and administration** to the provider
  - ==**MLaaS**== (Machine-Learning-as-a-Service): **cloud-based ML tools** covering **most of the ML pipeline**
- **Issues of cloud**:
  1. **availability**: always-on services can sometimes go **offline**
     - **SLA** (service level agreement): promises an uptime, e.g. 99.99% a month
  2. **data loss**
  3. ==**vendor lock-in**==: different cloud platforms have different **features, APIs, and ecosystems** that could **lock in the customer**
     - proprietary services, APIs and hardware, e.g. Google TPUs
     - ==**data gravity pricing**==: **free to move data into the cloud but expensive to move data out**
  4. **privacy/security**: customers **can't be assured** that their data are **securely stored without a privacy leakage**
     - security: an **intruder/attacker** gets my data, or a **co-located tenant**, whose VM runs on the same physical machine
     - privacy: the **provider** looks at my data, or gives it to the government or other parties
  5. **cost of migration**: a one-time but significant effort
  6. **software licensing**: licenses restrict which computers may run the software
- ==**Sky computing**==: **use multiple cloud providers** → availability, and **standardize APIs** → no lock-in.
- **Failure is a norm, not an exception!** → any datacenter needs **redundancy**, and its replicas also **share the load**.
  - **2 crashes per machine-year** → a 2000-node cluster has

    $$
    \frac{2 \times 2000}{365} \approx 11 > 10 \text{ crashes per day}
    $$

## 1. Deployment Models

- **Public**, e.g. AWS: functions and pricing vary by provider.
- **Private**, e.g. Facebook: may reside **in-house or on-premise**, free of public clouds' bandwidth, availability and security issues.
- **Hybrid**, e.g. banks, hospitals, government: its clouds interoperate using standard or proprietary protocols.

## 2. Service Models

- **IaaS**: providers manage a large **pool of resources**, and use **virtualization** to allocate them dynamically.
  - customers "rent" them to build their own infrastructure: 1) computation, 2) storage, 3) network
- **PaaS**: the platform manages the hardware → you **can't explicitly ask for resources**.
  - **best for web apps**
- **SaaS**: providers **update and maintain** the software.

> [!NOTE]
>
> **Q. Why do hybrid clouds make more sense in an IaaS model than in a SaaS model?** *(CMU 15-719 Fa13 MT)*
>
> - **Hybrid cloud**: **applications and data flow across clouds**.
> - **IaaS**: **full control** of OS, storage, applications → the same ones run in both clouds.
> - **SaaS**: the provider's software, you **simply use it through the Internet** → nothing to run in your private cloud.

- **MLaaS**: the **ML pipeline** is 1) data pre-processing, 2) model training, 3) model evaluation, 4) prediction serving.
- **Cloud services for generative AI** provide **pre-trained models**.
  - they streamline fine-tuning, inference, and large-scale deployment

## 3. Issues of Cloud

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
> → it runs analytics on its regulated patient data **internally**, and **still saves**.
>
> **(b) What are the possible reasons that could dissuade a company from the adoption of the cloud model? Please list two reasons and explain.** *(review, 2024 review, CMU 15-719 Fa14 MT)*
>
> 1. **Vendor lock-in**: different cloud platforms have different **features, APIs, and ecosystems** that could **lock in the customer**.
> 2. **Privacy/security**: customers **can't be assured** that their data are **securely stored without a privacy leakage**.

> [!NOTE]
>
> **Q. HealthSolutions sells pharmaceuticals through a web portal hosted on its own servers, and processes gigabytes of user-activity data weekly on its own commodity analytics cluster.**
>
> **It expects ten times more customers within a year, and considers moving the retail portal to the cloud.**
>
> **Give at least two advantages and two disadvantages to consider.** *(CMU 15-719 Fa13 practice MT)*
>
> - ➕
>   1. **elasticity**: **scale up or down** with demand → ready for ten times more customers
>   2. **pay-as-you-go**, with **no up-front commitment** → no servers bought for a growth that may not come
> - ➖
>   1. **vendor lock-in**: different cloud platforms have different **features, APIs, and ecosystems** that could **lock in the customer**
>   2. **privacy/security**: customers **can't be assured** that their data are **securely stored without a privacy leakage**

> [!NOTE]
>
> **Q. True or false: being locked in by a cloud vendor is one of the key disadvantages of public clouds.** *(UCSD DSC 102 sample MT2)*
>
> ✅: different cloud platforms have different **features, APIs, and ecosystems** that could **lock in the customer**.

> [!NOTE]
>
> **Q. What popular type of service level agreement can a customer expect from most cloud providers?** *(CMU 15-719 Fa14 MT2)*
>
> **Availability**: the SLA promises an uptime, e.g. 99.99% a month.

> [!NOTE]
>
> **Q. List and justify two security threats that are specific to the cloud.** *(CMU 15-719 Fa13 MT2)*
>
> 1. **Security**: a **co-located tenant**, whose VM runs on the same physical machine, gets my data.
> 2. **Privacy**: the **provider** looks at my data, or gives it to the government or other parties.

> [!NOTE]
>
> **Q. A web service was moved to the cloud, and the provider is assumed not to be malicious.** *(CMU 15-719 Fa14 MT2)*
>
> **(1) Which two types of attack remain a worry?**
>
> **Security**:
>
> 1. a **co-located tenant**, whose VM runs on the same physical machine
> 2. an **intruder/attacker**
>
> **(2) Which threat is mitigated by provisioning dedicated VMs on known hardware?**
>
> The first: no other customer's VM runs on dedicated hardware.

<img src="assets/lec3-obstacles.png" alt="Top 10 obstacles and opportunities" style="zoom:40%;" />

The circled opportunities are **sky computing**.

## 4. Challenges Facing Cloud Providers

- **Storage**: a large dataset can't fit into local storage → **persistent storage must be distributed**, e.g. GFS, HDFS, S3.
  - **local storage** holds only **volatile** data: a cache, and logs copied **asynchronously** to persistent storage
- **Scale**: a large cluster hosts **petabytes** of data.
  - a **10k-node cluster** is considered **small- to medium-sized**
- **Faults and failures**:

| Rate | Event |
|---|---|
| $>1\%$ | DRAM errors per year |
| $2$–$10\%$ | annual failure rate of disk drives |
| $2$ | crashes per machine-year |
| $2$–$6$ | OS upgrades per machine-year |
| $>1$ | power utility events per year |

> [!NOTE]
>
> **Q. The Obama for America campaign used redundancy extensively.**
>
> **If the cloud is about lowering customer cost, why is redundancy not wasting the cloud's efficiency?** *(CMU 15-719 Fa13 MT)*
>
> **Failure is a norm, not an exception!** → any datacenter needs **redundancy** for availability, and its replicas also **share the load**.

- **Networking**:
  - fast connections for **hundreds of millions of clients** worldwide
  - inside a cloud: move bits **from anywhere to anywhere**, fast and robust
  - **fairness** of the bandwidth among tenants
- **Heterogeneity**:
  - ==**machine heterogeneity**==: machines span **multiple generations**, each with different CPUs, memory and GPUs
  - ==**workload heterogeneity**==: tasks demand very different amounts of each resource

<img src="assets/lec3-workload-heterogeneity.png" alt="Workload heterogeneity" style="zoom:45%;" />

A task needs up to 7 cores or up to 9 GB of memory, never both.

- **Challenges due to heterogeneity**: hard to
  1. provide **predictable and consistent** services
  2. **monitor** the system, identify the performance **bottleneck**, or reason about the **stragglers** (slow tasks)
  3. achieve **fair sharing** among users

- **Provider objectives**, all **with the minimum human intervention**:
  1. run everything at scale
  2. fault tolerance
  3. predictable services
  4. high utilization
  5. a network with high ==**bisection bandwidth**==: the worst-case bandwidth between two halves of the servers
