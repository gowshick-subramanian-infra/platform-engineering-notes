# Types of virtualization

`Infrastructure basics` · `Concept` · `Beginner`

**Virtualization** uses software to separate a resource from the hardware below it. It can **split** one thing into many, such as one server into several virtual machines. It can also **join** many things into one, such as many disks into one storage pool.

The result: better use of the hardware, easier scaling and more flexibility.

![Diagram: the seven types of virtualization. Server, operating system, desktop, network, storage, application and data, and what each one makes](../images/virtualization-types.svg)

## The seven types

**1. Server virtualization**

- Splits a physical server into several **virtual machines (VMs)**
- A **hypervisor** shares the CPU, memory and disk between them
- Each VM has its own operating system
- Examples: VMware ESXi, Microsoft Hyper-V, KVM

**2. Operating system virtualization (containers)**

- Runs isolated environments on **one shared Linux kernel**
- Needs no hypervisor
- Examples: Docker, Podman, LXC

**3. Desktop virtualization**

- Runs desktops in a data centre or cloud, and shows them on the user's device
- The data stays in the data centre
- Examples: Omnissa Horizon (formerly VMware Horizon), Citrix Virtual Apps and Desktops, Azure Virtual Desktop

**4. Network virtualization**

- Creates separate logical networks on the same physical network
- Technologies: VLAN, VXLAN
- Products: VMware NSX, Cisco ACI

**5. Storage virtualization**

- Joins disks or storage systems into one logical pool
- You take volumes from the pool, without choosing a disk
- Examples: VMware vSAN, Ceph, IBM Storage Virtualize (formerly Spectrum Virtualize)

**6. Application virtualization**

- Packs an app with its files and settings, so it runs without a normal installation
- Two versions of the same app can run on one PC
- Examples: Microsoft App-V, Omnissa ThinApp (formerly VMware ThinApp)

**7. Data virtualization**

- Gives one view of data from several sources
- The data stays where it is. Nothing has to be copied first
- Examples: Denodo, Trino

## Comparison: where they are used

| Type | Where it's used | Real example | Products |
|---|---|---|---|
| **Server** | Data centres, cloud | A bank runs 20 VMs on one large server instead of 20 small servers | ESXi, Hyper-V, KVM |
| **Operating system** | Microservices, CI/CD, Kubernetes | A payment API runs in 10 containers, and scales to 30 on a busy day | Docker, Podman, LXC |
| **Desktop** | Call centres, remote work, contractors | An agent works from home, and no customer data is saved on the laptop | Horizon, Citrix, Azure Virtual Desktop |
| **Network** | Cloud, data centres, clusters | Test and production share the same switches, but can't reach each other | NSX, ACI, VLAN, VXLAN |
| **Storage** | Clusters, databases, backup | 12 disks in 3 servers become one pool. The pool keeps copies, so one failed disk loses no data | vSAN, Ceph, IBM Storage Virtualize |
| **Application** | Company PCs with old Windows apps | An old finance app runs next to its new version | App-V, ThinApp |
| **Data** | Reports, analytics | One query reads customers from Oracle and payments from PostgreSQL | Denodo, Trino |

### Technical comparison

| Type | What is virtualized | Splits or joins | What makes it work |
|---|---|---|---|
| **Server** | CPU, memory, disk, network card | Splits | Hypervisor |
| **Operating system** | The view of the operating system | Splits | Kernel namespaces and cgroups |
| **Desktop** | The user's desktop | Splits | VMs or shared servers, and a remote display protocol |
| **Network** | Switches, routers, firewalls | Splits | VLAN tags, or tunnels such as VXLAN |
| **Storage** | Disks and storage systems | Joins | A storage software layer |
| **Application** | The files and settings an app sees | Separates | An isolated app package |
| **Data** | Access to data sources | Joins | A query engine with connectors |

## Virtual machine or container?

These two are used the most, and are often confused.

![Animated: on one server, a hypervisor runs virtual machines that each have their own operating system. On the other, containers share one Linux kernel](../images/virtualization-vm-container-animated.svg)

*The picture moves by itself. Look for the kernel on both sides.*

| | Virtual machine | Container |
|---|---|---|
| **Kernel** | Its own | Shared with the host |
| **Size** | Usually gigabytes | Usually megabytes |
| **Start time** | Often a minute or so | Often seconds or less |
| **Separation** | Stronger | Weaker, because the kernel is shared |
| **Operating system** | Linux, Windows and others | Must fit the kernel of the host |
| **Best for** | Full servers, old apps, other operating systems | Microservices, apps that scale |

**They work well together.** In the cloud, containers usually run inside VMs.

### Two kinds of hypervisor

| Kind | Runs on | Examples | Used for |
|---|---|---|---|
| **Type 1** | The hardware itself | ESXi, Hyper-V | Data centres, cloud |
| **Type 2** | A normal operating system | VirtualBox, VMware Workstation | Labs, laptops |

KVM is part of the Linux kernel, and is usually counted as Type 1.

## Which one do I need?

| I want to | Type |
|---|---|
| Run several operating systems on one server | Server |
| Run many small apps, and scale them quickly | Operating system |
| Give remote staff a safe desktop | Desktop |
| Separate teams or environments on one network | Network |
| Use many disks as one, and survive a disk failure | Storage |
| Run an old app without installing it | Application |
| Query several databases as one | Data |

## Remember this

- Virtualization can **split** one resource, or **join** many.
- **VMs** have their own kernel. **Containers** share one.
- A **hypervisor** is for VMs. Containers don't need one.
- Real platforms use several types together.

## Read more

- [KVM](https://linux-kvm.org/page/Main_Page)
- [Linux namespaces](https://man7.org/linux/man-pages/man7/namespaces.7.html)
- [Types of servers](types-of-servers.md)

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                      VIRTUALIZATION: FROM HARDWARE TO APP
================================================================================

[ 1. TWO WAYS TO RUN AN APP ]
=============================
Purpose: See where the kernel is.

  ONE PHYSICAL SERVER
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Virtual Machine                                                           │
│      Hardware > Hypervisor > VM with its own OS and kernel > App             │
│    - Stronger separation. Any operating system.                              │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Container                                                                 │
│      Hardware > One OS and kernel > Container engine > App                   │
│    - Smaller, and starts faster.                                             │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. CHOOSE THE TYPE ]
======================
Purpose: Start with the resource you need.

  WHAT DO I NEED?
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Computing                                                                 │
│      Several operating systems    : server virtualization (VMs)              │
│      Many small apps              : containers                               │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Users                                                                     │
│      A complete remote desktop    : desktop virtualization                   │
│      One app, not installed       : application virtualization               │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Infrastructure                                                            │
│      Separate networks            : network virtualization                   │
│      One pool from many disks     : storage virtualization                   │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 4. Data                                                                      │
│      One view of many databases   : data virtualization                      │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

## Example: four types in one OpenShift cluster

![Diagram: an OpenShift cluster uses containers, a Pod network, virtual machines as nodes and a storage pool together](../images/virtualization-in-openshift.svg)

| Layer | Type | In OpenShift |
|---|---|---|
| The app runs in Pods | Operating system | CRI-O starts the containers |
| Pods talk across nodes | Network | OVN-Kubernetes builds the Pod network, with Geneve tunnels |
| Nodes are VMs | Server | For example on vSphere or AWS |
| The database needs a disk | Storage | OpenShift Data Foundation, which uses Ceph |

It also works the other way round: **OpenShift Virtualization** runs VMs inside the cluster, with KVM.

### See it on your own Linux machine

**1. Is this machine virtual?**

```bash
systemd-detect-virt
```

| Answer | Meaning |
|---|---|
| `none` | A physical machine |
| `kvm`, `vmware`, `oracle`, `microsoft`, `amazon` | A virtual machine. The word names the platform. `oracle` is VirtualBox |

**2. Do containers share the kernel?** Compare the two answers:

```bash
uname -r
podman run --rm registry.access.redhat.com/ubi9/ubi uname -r
```

Both show the **same kernel version**, because a container has no kernel of its own. Run the first command inside a VM, and you get the VM's own kernel version.

On Windows and macOS, Podman and Docker run Linux containers inside a small VM, so do this test on Linux.
