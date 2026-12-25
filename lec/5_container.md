# Lec 5: Containers and Kubernetes

## Exam Facts

<img src="assets/lec5-vm-vs-containers.png" alt="VMs vs. containers" style="zoom:40%;" />

- ==**Container**==: a **light form of resource virtualization** based on cgroups and namespaces.
  - containers are **isolated**, but **share OS** and, where appropriate, **bins/libraries** → no guest OS
  - → 1) significantly **faster deployment**, 2) much **less overhead**, 3) **easier migration**, 4) **faster restart**
- Linux kernel mechanisms:
  1. ==**cgroups**==: **manage resources for groups of processes**, i.e. **how much** they use
  2. ==**namespaces**==: **per process resource isolation**, i.e. **what** a process sees

<img src="assets/lec5-orchestrator.png" alt="An orchestrator over three nodes" style="zoom:50%;" />

- ==**Orchestrator**==: manages and organizes **both hosts and containers** running on a cluster.
  - main issue: **resource allocation**
    1. where a container can be scheduled, to fulfill its requirements (CPU/RAM/disk)
    2. how to keep track of nodes and scale

| **Control plane** | Role |
|---|---|
| ==**kube-apiserver**== | REST interface, **all components go through it** |
| ==**etcd**== | consistent, highly available key-value store of **all cluster data** |
| ==**kube-scheduler**== | selects a node for each new pod |
| ==**kube-controller-manager**== | steers the cluster toward the **desired state** |
| ==**cloud-controller-manager**== | manages cloud nodes, **load balancers**, volumes |

| **Node** | Role |
|---|---|
| ==**kubelet**== | keeps its pods' containers running |
| ==**kube-proxy**== | forwards and load-balances Service traffic |
| ==**container runtime**== | runs containers, e.g. containerd |

- ==**Pod**==: the **smallest deployable unit**, ephemeral.
  - **one or MORE containers** that share **volumes and namespace**
  - **all or nothing** for **symbiotic containers**: a pod runs only if all its containers are scheduled and running
- ==**Service**==: a **unified method of accessing** the pods its **selector** matches.
  - **durable**: a static cluster IP and DNS name
  - has its own port, forwarded to the port where its pods' containers listen

| Service type | Access |
|---|---|
| ==**ClusterIP**== (default) | **only from within the cluster** |
| ==**NodePort**== | also from outside, at **every node's IP** and one port |
| ==**LoadBalancer**== | also from outside, through the cloud's load balancer |
| ==**ExternalName**== | a DNS name for a service outside the cluster |

- **`kubectl port-forward`**: tunnels a **local port** to a pod, so your machine reaches even a ClusterIP Service.
- ==**ReplicaSet**==: **always ensures the desired number of pods are running** (`replicas`).
- ==**Deployment**==: manages pods **via ReplicaSets**, with **rollback** and **update control**.
- ==**Rolling update**==: a new ReplicaSet **progressively** replaces the old one's pods.

  $$
  \begin{gathered}
  \text{available pods} \ge \text{replicas} - \text{maxUnavailable} \\
  \text{non-terminating pods} \le \text{replicas} + \text{maxSurge}
  \end{gathered}
  $$

  - each limit: a number or a % of `replicas`, by default **25%**
  - a % rounds `maxSurge` **up**, `maxUnavailable` **down**
  - `minReadySeconds`: how long a new pod must stay ready to count as **available**

- ==**Bottleneck**==: the service that caps the whole app's rate.
  - if each pod serves one request at a time, in $t$ s:

    $$
    \text{requests/s} \le \frac{\text{pods}}{t}
    $$

  - more load only **waits** there: latency ↑, CPU use flat → add pods to **that** service
- ==**HPA**== (Horizontal Pod Autoscaler): scales the **number of pods** within min/max, by CPU use as a % of the **CPU request**:

  $$
  \text{pods} = \left\lceil \text{current pods} \times \frac{\text{current \%}}{\text{target \%}} \right\rceil
  $$

## 1. Why Containers

- ==**Matrix from hell**==: every service must work and migrate on every hardware environment.
- Containers **eliminate** it: **configure once, run anything anywhere**.

## 2. Container Implementation

- Multiple containers run **on the same kernel**, each with the illusion of being the only one using the resources.
- **cgroups**: limit usage at the group level, share fairly, and track utilization.
  - each subsystem (CPU, memory, block I/O) has its own **hierarchy (a tree)**, with each process in one node of it
- **namespaces**: limit the scope of kernel-side **names** and **data structures**.
  - mnt (mount points), pid, net (network stack), ipc, uts (domain name), user (UIDs)
- Other kernel mechanisms: 1) seccomp: limit system calls, 2) capabilities: limit privileges, 3) CRIU: checkpoint/restore.

| System call | Path |
|---|---|
| **VM** | app → hypervisor (or host OS) → handed back to the guest OS<br>hardware-assisted: app → guest OS |
| **Container** | app → OS → results returned to the app<br>**no binary translation, no emulation** |

> [!NOTE]
>
> **Q. Name an alternative to VMware/Xen-style virtualization. How is it different, and why might it have advantages?** *(CMU 15-719 Fa13 practice MT)*
>
> **Containers**: **isolated**, but **share OS** and, where appropriate, **bins/libraries** → no guest OS.
>
> - ➕
>   1. significantly **faster deployment**
>   2. much **less overhead**
>   3. **easier migration**
>   4. **faster restart**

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
> **(b) Which of the three provides the most isolation and independence for a customer's virtual machine?** *(CMU 15-719 Fa14 MT)*
>
> **Full virtualization**: the guest OS is **unmodified** and runs on emulated HW, independent of the host.
>
> - para-virtualization: the guest OS is **modified** to work with the hypervisor
> - containers **share OS** with the host

## 3. Docker

- Images are **built layer by layer**, **tagged**, stored in **registries**: local, Docker Hub, private.
  - each layer has a **256-bit hash** and is **shared** among containers
- Each container writes to its own layer (**copy-on-write**) → updates ship **only the diffs**.
  - it can be **saved as an image**
- ==**Dockerfile**==: describes the app, its dependencies, and how to run it.
  - `FROM`, `RUN`, `COPY` add **layers**
  - `WORKDIR`, `EXPOSE`, `ENTRYPOINT` only **metadata** ("tags")

> [!NOTE]
>
> **Q. A phone application does real-time, user-trained speech translation and voice-stress analysis with cloud help, and you rely on it while travelling.**
>
> **Your supervisor suggests Linux containers (for example Docker) as its encapsulation technology. Agree or disagree?** *(CMU 15-719 Sp16 Exam 1)*
>
> ✅: the server must be **near** you for real time, so the app follows you as you travel, and containers give:
>
> 1. **easier migration**
> 2. **faster deployment** and **faster restart**: no guest OS

## 4. Networking

| Mode | Network | Port conflicts handled | Minimal overhead |
|---|---|---|---|
| ==**Host network**== | the host's IP and networking stack | ❌ | ✅ |
| ==**Bridge**== | internal, on one host<br>NAT to the outside | ✅ | ❌ |
| ==**Overlay**== | private, across hosts<br>often VXLAN | ✅ | ❌ |

## 5. Orchestration

- Humans and scripts neither **self-heal** nor **scale**:
  - humans (SSH): **not reproducible**
  - scripts: **manual scheduling**

## 6. Kubernetes

- ==**Kubernetes**==: a **production-grade container orchestration system**, based on **Borg** and **Omega**.
- ==**Node**==: a worker machine (VM or physical), runs many pods, while each pod runs on **one node**.

> [!NOTE]
>
> **Q. (a) Can we deploy a container in Kubernetes?**
>
> ❌ not directly, ✅ inside a pod.
>
> **(b) Why not?**
>
> The **smallest deployable unit** of computing is not a container, but a **pod**.
>
> **(c) So, why a pod and not container directly?** *(slide question)*
>
> **All or nothing** for **symbiotic containers**: a pod runs only if all its containers are scheduled and running.

- Creating a pod, **everything through the apiserver**:
  1. user → **kube-apiserver**: create a pod → written to **etcd**
  2. **kube-scheduler** watches for new pods, selects a node, and binds the pod to it → etcd
  3. the node's **kubelet** watches for bound pods, and starts the containers through the **container runtime**
  4. kubelet → kube-apiserver: the pod's status → etcd

## 7. Services

- ==**Labels**==: key-value metadata for identity, **the only grouping mechanism**.
  - ==**selectors**== query them like SQL `select … where …`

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
> ❌: each Service has its own **static cluster IP**.
>
> **(c) What does `kubectl port-forward` do?**
>
> Tunnels a **local port** to a pod, so your machine reaches even a ClusterIP Service.
>
> **(d) Prometheus's UI opens by forwarding a local port to port 9090 of its pod, or to port 80 of its Service. Why the difference?** *(HW2, 2024 HW2, 2024 Kubernetes lab 1, 2024 Kubernetes lab 2)*
>
> A **Service** has its own port, 80, forwarded to the port where its pods' containers listen, 9090.

## 8. Workloads

- **ReplicaSet**: manages **ALL** pods its `selector` matches, desired or not.
- **Deployment**:
  - each template version gets a **pod-template-hash** label, on its ReplicaSet and pods
  - `revisionHistoryLimit`: how many old versions to keep
  - `strategy`: **Recreate** (downtime) or **RollingUpdate**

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

- ==**DaemonSet**==: a pod per matching node, for **cluster-wide services**, e.g. log forwarding or monitoring.
- ==**StatefulSet**==: pods that must **keep state**, ordered, named `<name>-<ordinal>`.
- ==**Job**==: batch pods, retried until enough succeed.
- ==**CronJob**==: Jobs on a cron-like schedule.

## 9. Monitoring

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

> [!NOTE]
>
> **Q. An HPA keeps `rng` between 1 and 10 pods, with `averageUtilization: 5` for CPU. What does the 5 mean, and what does the HPA do at 6 pods and 7%?** *(DockerCoins tutorial)*
>
> The target: an average CPU use of **5% of the CPU request**. At 7% it scales out:
>
> $$
> \left\lceil 6 \times \frac{7}{5} \right\rceil = 9\ \text{pods}
> $$
