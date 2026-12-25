# Lec 4: Virtualization

## Exam Facts

- ==**Virtualization**==: one computer **"looks like" multiple computers**, doing multiple jobs.
  - by **sharing the resources of a single machine across multiple environments**
  - for all types of resources: CPU, memory, network
  - an **enabling technology** for the IaaS cloud

| Component | What it is |
|---|---|
| ==**Host**== | the underlying hardware system |
| ==**VMM**== (virtual machine manager or monitor) or ==**hypervisor**== | creates and runs VMs by providing an interface **identical to the host** (==**fidelity**==), except in para-virtualization<br>**essentially a simple OS** |
| ==**VM**== | a software implementation of a real computer<br>in its pure form, boots **unmodified** OSs and apps |
| ==**Guest**== | usually an OS |

| Hypervisor | Runs | Examples | Use |
|---|---|---|---|
| ==**Type-0**== | **hardware-based**, via **firmware** | IBM LPARs, Oracle LDOMs | mainframes, large and medium servers |
| ==**Type-1**== | **a virtualization layer** directly on the hardware | VMware ESXi, Citrix XenServer | **production clouds** |
| ==**Type-2**== | as **a process on a host OS**<br>**indirect access** to HW → slow | VMware Workstation, VirtualBox | desktops, personal use |

- ➕
  1. ==**consolidation**==: one service per VM, many VMs per host → **improves utilization**, the big advantage
  2. ==**isolation**== (safety): the host is protected from VMs, and VMs from each other
  3. **highly elastic**: launching new VMs is **cheap and fast**
  4. ==**overcommit**==: virtual resources **can exceed** physical ones, e.g. CPUs time-multiplexed across VMs
- ==**Trap-and-emulate**==: the VMM provides the guest OS a **virtual HW/SW interface** by **trapping and emulating sensitive instructions**.
  1. **Trap**: the guest attempts a privileged instruction in user mode → an error → the host traps to kernel mode
  2. **Emulate**: the VMM gains control, analyzes the error, and **emulates** the instruction's effect
  3. **Return**: the VMM returns control to the guest in user mode
  - guest kernel and apps both run in **real user mode**, **only the VMM in kernel mode**
  - **almost no overhead** for non-sensitive instructions: they execute directly on the CPU
  - **significant performance hit** for sensitive ones: **I/O or system-call intensive** applications get hit hard
- ==**Popek & Goldberg (1974)**==: a VMM can be built **efficiently and safely** if

  $$
  \text{sensitive} \subseteq \text{privileged}
  $$

  - ==**privileged**== instruction: **traps when the CPU is in user mode**
  - ==**sensitive**== instruction: **modifies (virtual) HW configuration or resources**, or behaves depending on that configuration
- **x86 did not meet this requirement**: `popf` is **sensitive but not privileged** → **not virtualizable using trap-and-emulate**.
- 3 solutions:
  1. ==**full virtualization**==: hardware emulation + ==**binary translation**==, the guest OS is **unmodified**
  2. ==**para-virtualization**==: the guest OS is **modified** and **aware**, it runs privileged instructions through ==**hypercalls**==
     - no binary translation, no HW emulation, and one hypercall can **batch** many updates
  3. ==**hardware-assisted virtualization**==: **fix the CPUs**, a new mode for the VMM
     - a guest's privileged instruction traps to the hypervisor: a ==**VM exit**==

| Solution | Full | Para- | Hardware-assisted |
|---|---|---|---|
| **Handling privileged instructions** | **binary translation** | **hypercalls** | **non-root / root mode** |
| **Guest OS modifications** | ❌ | ✅ | ❌ |
| **Performance** | Good | **Best** | Better |
| **Examples** | VMware, VirtualBox | Xen | Xen, VMware, VirtualBox, KVM |
| **Guest OS kernel** | Ring 1, **tricked** | Ring 1, **aware** | non-root **Ring 0** |
| **Hypervisor** | Ring 0 | Ring 0 | root mode, **Ring $\boldsymbol{-1}$** |

- **Type-1** + **para-virtualization**: the most popular choices on the cloud.
  - today: **hardware-assisted** virtualization with para-virtualization **I/O drivers** → as fast as para-virtualization

## 1. Virtualization Concepts

> [!NOTE]
>
> **Q. Suppose that an IaaS provider owns a large datacenter and wants to provision cloud services for its users.**
>
> **Users demand…**
>
> - **Different machines with diverse computing capabilities, e.g., CPU, memory, networking, storage, etc.**
> - **Different OSs, e.g., CentOS, Ubuntu, Windows, etc.**
> - **Different softwares and libraries pre-installed, e.g., Python, Java, vim, git, etc.**
> - **Different networking requirement (topology, security, firewalls, etc.)**
>
> **Can any of these be easily provisioned with "bare metal?"** *(slide question)*
>
> ❌. **Virtualization** is the **enabling technology** for the IaaS cloud: one machine "looks like" multiple computers.
>
> → each VM gets its own CPU, memory, network and storage, OS, software and libraries.

<img src="assets/lec4-components.png" alt="Components" style="zoom:40%;" />

Each guest VM runs apps on a guest OS over a virtual CPU, memory, NIC and disk.

> [!NOTE]
>
> **Q. What is virtualization?** *(HKUST COMP 4651 sample final)*
>
> One computer **"looks like" multiple computers**, doing multiple jobs:
>
> - by **sharing the resources of a single machine across multiple environments**
> - for all types of resources: CPU, memory, network

### 1.1 Hypervisor Types

<img src="assets/lec4-hypervisor-types.png" alt="Type-1 and type-2 hypervisors" style="zoom:40%;" />

Type-1 (left) runs on the host hardware, type-2 (right) on a host OS.

- Type-1 also includes general-purpose OSs with VMM functions, e.g. Windows Server with Hyper-V, Red Hat Linux with KVM.
  - less feature-rich than dedicated type-1 hypervisors
- Type-2 is **simply another process**: even the host doesn't know it is a VMM running guests.
  - needs administration privilege granted by the host OS
- Other variations:
  - ==**Programming-environment virtualization**==: creates an optimized virtual system instead of virtualizing real hardware, e.g. JVM, .NET
  - ==**Emulators**==: run apps written for one hardware environment on another, e.g. an iOS emulator

## 2. Consolidation and Other Benefits

- **Enterprise consolidation**:

| | Old model | New model: consolidation |
|---|---|---|
| **Unit** | a server for every application | OS + apps encapsulated into a **VM** |
| **SW and HW** | **tightly coupled** | separated |
| **Services** | **one per machine**, the best admin practice | **one per VM**, many VMs per host |
| **Utilization** | **low** | **improved** |

> [!NOTE]
>
> **Q. Why virtualization?** *(review, 2024 review)*
>
> The big advantage: **consolidation improves utilization**.

<img src="assets/lec4-consolidation.png" alt="Consolidation" style="zoom:40%;" />

Four servers at 10%, 12%, 18% and 20% utilization become four VMs on one host at 60%, their sum.

> [!NOTE]
>
> **Q. In case of system virtualization, the hypervisor (or VMM) can only allocate and assign the actual number of physical processor resources it has available at its disposal to individual virtual machines (VMs).**
>
> **(✅/❌)** *(CMU 15-440 Fa16 MT2)*
>
> ❌: **overcommit**: virtual resources **can exceed** physical ones, e.g. CPUs time-multiplexed across VMs.

- Other benefits:
  - **freeze, suspend** a running VM, move or copy it elsewhere, and resume it
  - great for OS research and development efficiency
  - ==**templating**==: start new VMs from a saved VM
  - ==**live migration**==: move a running VM to another host

> [!NOTE]
>
> **Q. You are working on a MAC laptop and using it to develop and test a new Linux OS/kernel.**
>
> **You are worried about bugs since they will cause the Linux kernel to crash.**
>
> **Explain how the 'Isolation' property of hosted Virtualization solution like VMWare Workstation running on your MAC can help in this case.** *(CMU 15-440 Fa16 MT2)*
>
> **Isolation**: the host is protected from VMs.
>
> → run the new kernel as a VM's guest OS: a bug crashes only that VM, and the MAC keeps working.

## 3. How Virtualization Works

### 3.1 Protection on a Regular Machine

- Hardware is "just a bag of devices": 1) **CPU**, 2) **memory** with the **MMU**, 3) **I/O**, 4) other devices.
- The ==**OS**==: the layer of software that gives apps access to the HW.
  - runs in the **privileged (kernel) mode**
  - controls HW devices with **"sensitive" instructions**, through the **HW/SW interface**
  - gives apps a high-level programming interface, the **system-call interface**
    - e.g. file open/read/write, built on disk block read/write
- An ==**application**==: a program that relies on the system-call interface.
  - runs in the **unprivileged (user) mode**
  - calls into the OS with a syscall instruction
  - sees its own **virtual address space**, set up by the OS through the MMU

```asm
# write(1, "Hello World\n", 12)
li a7, 64      # the write syscall
li a0, 1       # to stdout
la a1, msg     # the string "Hello World\n"
li a2, 12      # 12 characters
ecall          # enters the kernel
```

> The slide's x86 uses `int 0x80` for `ecall`.

- **Fast and safe**:
  - most instructions run **directly** on the CPU: fast
  - a **sensitive** one, if privileged, throws an **exception** to the OS
  - address spaces keep programs off the OS's memory and each other's

  → each program runs as if on **its own private machine**, the ==**process**==

### 3.2 The Guest OS as a User-Level Program

<img src="assets/lec4-goofy-idea.png" alt="Guest OSs on a VMM" style="zoom:40%;" />

Guest OSs see the VMM's **virtual HW/SW interface**, and only the VMM uses the physical one.

### 3.3 Privileged and Sensitive Instructions

- Sensitive instructions are e.g. read, write and CPU register setting.
- Emulation is **only needed for sensitive instructions**.

<img src="assets/lec4-popek-goldberg.png" alt="Sensitive vs. privileged instructions" style="zoom:30%;" />

Left: Popek & Goldberg's requirement holds. Right: on some CPUs, some sensitive instructions are not privileged.

- Why the requirement: the guest kernel runs in user mode, so
  - a sensitive, privileged instruction **traps** → the VMM emulates it: **safe**
  - the non-sensitive rest runs natively: **efficient**

### 3.4 Trap-and-Emulate

- A guest VM needs two modes, **virtual user mode** and **virtual kernel mode**:
  - both run in **real user mode**: letting the guest kernel run in kernel mode is not safe
- Guest OS actions that cause a switch to kernel mode must switch the VM to virtual kernel mode, by trap-and-emulate.

<img src="assets/lec4-trap-and-emulate.png" alt="Trap-and-emulate" style="zoom:50%;" />

Trap → emulate, updating the guest's virtual CPU (**VCPU**) → return.

- **Most virtualization products** use trap-and-emulate, at least in part.

### 3.5 x86 Breaks Trap-and-Emulate

- x86 `popf` loads the CPU flags register from the stack:
  - in **kernel mode** → all flags replaced
  - in **user mode** → only some flags replaced, **without trapping**

  → in a guest kernel (real user mode), `popf` gets the user-mode effect, and the VMM never knows
- Such sensitive but unprivileged instructions are the ==**special instructions**==, **not virtualizable**.
- Intel CPUs were considered **not virtualizable until 1998**.

> [!NOTE]
>
> **Q. A goofy idea… What if we run Windows as a user-level program? It almost works, but…**
>
> **(a) What happens when Windows issues a sensitive instruction in kernel mode?**
>
> Windows' kernel runs in **real user mode**:
>
> - a privileged instruction **traps** → the VMM **emulates** its effect
> - a **sensitive but not privileged** one, e.g. `popf`, doesn't trap → wrong effect
>
> **(b) What (virtual) hardware devices should Windows use?**
>
> The VMM's **virtual HW/SW interface**: a virtual CPU, memory, NIC and disk.
>
> **(c) How do we prevent apps running on Windows from hurting Windows? or apps from hurting the VMM… or Windows from hurting Linux… or the VMM…** *(slide question)*
>
> - apps vs. Windows: apps run in **virtual user mode**, Windows in **virtual kernel mode**
> - all of them vs. the VMM: both run in **real user mode**, **only the VMM in kernel mode**
> - Windows vs. Linux: **isolation**: VMs are protected from each other

> [!NOTE]
>
> **Q. Which property of full virtualization is protected by preventing a guest OS from directly executing privileged instructions that:**
>
> **(a) modify privileged state?**
>
> **Safety**: the host is protected from VMs, and VMs from each other.
>
> **(b) read true values from privileged state?** *(CMU 15-719 Sp16 Exam 1)*
>
> **Fidelity**: the VMM provides an interface **identical to the host**, and the true values would show the guest it runs in a VM.

> [!NOTE]
>
> **Q. Four users each request a VM needing a quarter of a physical machine's CPU and RAM, and the cluster scheduler puts all four on one machine.**
>
> **What prevents one VM from using so much RAM that another cannot get enough?** *(CMU 15-719 Fa13 MT)*
>
> The **VMM**, by **isolation**: VMs are protected from each other.
>
> → changing the memory mapping is **sensitive**: it traps to the VMM, which maps only the VM's own quarter of the RAM.

## 4. Three Solutions for x86

- ==**x86 protection rings**==, enforced in hardware:
  - Ring 0: the kernel, **kernel mode**, most privileged
  - Rings 1–2: device drivers, rarely used
  - Ring 3: applications, **user mode**, least privileged

### 4.1 Full Virtualization

- What VMware did in 1998.
- **Binary translation** is simple in basics, complex to implement:
  - guest VCPU in user mode → guest instructions run **natively**
  - guest VCPU in (virtual) kernel mode → the hypervisor **examines every instruction** before it runs:
    - non-special ones run natively
    - special ones are **translated** into new instructions doing the same task on emulated hardware
- It has 2 steps:
  1. **trapping I/O calls**: **whenever the guest OS asks for hardware, it's trapped by the hypervisor**
     - e.g. asking BIOS for a list of hardware
  2. **emulate/translate**: non-virtualizable instructions become safe instructions

<img src="assets/lec4-binary-translation.png" alt="Binary translation" style="zoom:60%;" />

Ordinary instructions stay, `cli` and `sti` write a virtual interrupt flag (VIF), and the page-table read and `ret` call VMM functions.

- ==**Hardware emulation**==: the hypervisor presents **a complete set** of emulated hardware.
  - the same whatever the physical host

<img src="assets/lec4-hardware-emulation.png" alt="Hardware emulation" style="zoom:50%;" />

The VMM emulates the MMU on page faults, the CPU on undefined instructions, and I/O, which raises virtual interrupts (vIRQ).

- The guest OS is **tricked**: it thinks it runs privileged code in Ring 0, but runs in Ring 1.
  - the hypervisor emulates the hardware and traps privileged code
- ➕
  - keeps the guest OS **unmodified**
  - an unstable VM can't hurt system performance
  - VM portability
- ➖
  - performance not good without optimization

    → **cache the translations** of special instructions

### 4.2 Para-Virtualization

- Developed to overcome the **performance penalty of full virtualization with HW emulation**.
  - best-known implementation: **Xen**
- Its **modified** kernel includes **virtualization APIs and drivers**.
- Two ways:
  1. a **recompiled OS kernel**: easy for Linux, Windows doesn't support it
  2. **para-virtualization drivers** for some hardware, e.g. GPU, NIC
- The hypervisor can focus on isolating and coordinating VMs → better performance.

> [!NOTE]
>
> **Q. (a) Trap-and-emulate is a basic approach used to implement virtualization.**
>
> **(1) How does it work?**
>
> Instead of the OS providing high-level abstractions to processes via system calls, the VMM provides a **virtual HW/SW interface** to the guest OS, by **trapping and emulating sensitive instructions**:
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
> **What is the advantage of full virtualization over paravirtualization? Explain your answer.** *(slide question, review, 2024 review, CMU 15-719 Sp17 Exam 1)*
>
> **Ability to run unmodified OSs within guest VMs.**
>
> - para-virtualization: the guest OS is **modified** and **aware**, it runs privileged instructions through **hypercalls**
> - full virtualization: the guest OS need not be aware that it is not running on real hardware

> [!NOTE]
>
> **Q. True or false: the goal of paravirtualization (e.g., Xen) is to make the guest operating system completely unaware that it is running on a virtual machine.** *(CMU 15-440 2011 final)*
>
> ❌: the para-virtualized guest OS is **modified** and **aware**.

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

> [!NOTE]
>
> **Q. Why does a Xen I/O device hypercall behave more like an inter-process procedure call than like a non-virtual device-driver invocation?** *(CMU 15-719 Fa14 MT)*
>
> - non-virtual driver: drives the device itself, with sensitive instructions
> - **hypercall**: the guest OS only passes a request to the hypervisor, which drives the device and returns the result → a call into another party

### 4.3 Hardware-Assisted Virtualization

- Intel VT (2005) and AMD-V (2006) **added a new CPU mode** to distinguish the VMM from the guest and its apps:
  - ==**root mode**==, or "host" mode: the VMM, **Ring $\boldsymbol{-1}$**
  - ==**non-root mode**==, or "guest" mode: the guest, with its own Rings 0–3

- Building a VMM is now easy → likely the standard for server virtualization.
- How it runs:
  1. No guest: the hypervisor sits in root mode.
  2. The hypervisor launches a VM: guest OS kernel in non-root **Ring 0**, guest apps in Ring 3.
  3. The guest runs a privileged instruction → it traps to the hypervisor, a **VM exit**.
  4. The hypervisor finishes → back to non-root mode, a ==**VM entry**==, and the VM continues.

> [!NOTE]
>
> **Q. Why may para-virtualization perform better than hardware virtualization for an application that makes heavy use of system calls to manage a complex external device?** *(CMU 15-719 Sp16 Exam 1)*
>
> - **HW-assisted**: the guest's ordinary driver makes a **VM exit** per device access.
> - **Para-virtualization**: one **hypercall** can **batch** the whole request.

> [!NOTE]
>
> **Q. Describe a kind of workload for which hardware-assisted x86 virtualization performs better than software (binary translation) virtualization, and why.** *(UT Austin CS 395T Fa10 MT)*
>
> **System-call intensive**: the guest kernel runs in non-root **Ring 0** → a syscall goes straight to it.
>
> - binary translation: the guest kernel runs in Ring 1 → each syscall traps to the hypervisor first

## 5. Cloud Infrastructure

> [!NOTE]
>
> **Q. Services like EC2 give users virtual machines instead of physical machines.**
>
> **(a) Explain three major benefits of this to the provider.**
>
> 1. **highly elastic**
> 2. launching new VMs is **cheap and fast**
> 3. **consolidation** improves utilization
>
> **(b) What is the principal potential drawback of VMs, and why?** *(CMU 15-440 2011 final, CMU 15-719 Fa13 MT)*
>
> **Performance**: a guest's privileged instruction traps to the hypervisor: a **VM exit**.
>
> → **I/O intensive** applications get hit hard.

- A cloud infrastructure is in fact a ==**VM management infrastructure**==.
  - Internet requests → a provisioning node's web server → each machine's hypervisor

<img src="assets/lec4-iaas-cloud.png" alt="An IaaS cloud" style="zoom:40%;" />

A controller node manages the computing nodes that run the VMs, and a storage node keeps the VM images.

- ==**IaaS control flow**==:
  1. a client **picks an image file** to start a VM
  2. the controller **picks servers** to host the VMs
  3. **data transfer**: the image goes from the storage node to each chosen computing node
  4. **start VMs**
- ==**Storage area network (SAN)**==: usually a network of storage servers, connected by Fibre Channel.
  - computing nodes reach it via **iSCSI**: SCSI disk commands over IP

> [!NOTE]
>
> **Q. Virtualization used in cloud?** *(slide question)*
>
> - public cloud ✅
> - private cloud: it depends
>   - e.g. Google's clusters are all built on **bare metal**: high efficiency without performance penalty
