# Kubernetes architecture

`Kubernetes` · `Concept` · `Beginner`

**Kubernetes runs your apps on a group of machines.** This group is called a **cluster**, and each machine in it is called a **node**.

A cluster has two sides:

- The **control plane** manages the cluster. It decides what runs where.
- The **worker nodes** do the work. Your apps run there.

Each side has its own parts, called **components**. Each component has one job:

![Diagram: the control plane has the kube-apiserver, etcd, kube-scheduler and kube-controller-manager. The worker node has the kubelet, container runtime and kube-proxy, and runs the Pods with your app](../../images/kubernetes-cluster-parts.svg)

> **What about "master node"?** It's the older name for a node that runs the control plane. You still hear it at work and see it in older guides. The official Kubernetes name is **control plane**, so this page uses that.

## Words to know first

| Word | Meaning |
|---|---|
| **Container** | Your app, packed together with everything it needs |
| **Image** | The package that a container is started from |
| **Pod** | The smallest thing Kubernetes runs. It holds one or more containers |
| **Node** | One machine in the cluster: a virtual machine or a real server |
| **Cluster** | All the nodes together |
| **Deployment** | Your order: "run this app, and keep 2 Pods of it" |
| **Service** | One fixed name and address for a group of Pods |

## Official names

These are the names in the official Kubernetes documentation. In daily work, people often use the short ones:

| Official name | People also say | Where |
|---|---|---|
| **Control plane** | Master (older name) | |
| **kube-apiserver** | API server | Control plane |
| **etcd** | etcd | Control plane |
| **kube-scheduler** | Scheduler | Control plane |
| **kube-controller-manager** | Controller manager | Control plane |
| **cloud-controller-manager** | Cloud controller | Control plane, optional |
| **kubelet** | Node agent | Every node |
| **Container runtime** | Runtime | Every node |
| **kube-proxy** | Proxy | Every node, optional |

This page uses the official name in the headings, and the short one in the text.

## Control plane components

The control plane is the manager. In most production clusters, your own apps don't run there. It has four main components:

### 1. kube-apiserver

- **Job:** receives every request, checks who you are and what you may do, and answers.
- **Example:** you type `kubectl get pods`. The API server sends you the list.
- **Remember:** it's the only way in. Everybody must go through it.

### 2. etcd

- **Job:** saves everything about the cluster: what you want, and what is running.
- **Example:** you ask for 2 Pods. This wish is saved in etcd.
- **Remember:** it's the memory of the cluster. If it's lost and there's no backup, the cluster forgets everything.

### 3. kube-scheduler

- **Job:** chooses a worker node for each new Pod. It looks at how much CPU and memory is still free to reserve.
- **Example:** `worker-1` is full, so the new Pod goes to `worker-2`.
- **Remember:** it only chooses. It doesn't start anything.

### 4. kube-controller-manager

- **Job:** compares what you want with what is there, again and again, and corrects it.
- **Example:** you want 2 Pods, but one is lost. It creates a new one.
- **Remember:** it keeps the number right.

**In a cloud, there's often a fifth one:** the **cloud-controller-manager**. It talks to the cloud, for example to create a load balancer. A home lab doesn't have it.

**How many control plane nodes?** One is enough for practice. Companies usually have **3**, so that the cluster continues when one fails.

## Node components

These run on every node, and keep the Pods running. There are three:

### 5. kubelet

- **Job:** takes care of the Pods on its node. It has them started, checks their health, and reports to the API server.
- **Example:** a container crashes. The kubelet has it started again.
- **Remember:** there's one on every node.

### 6. Container runtime

- **Job:** downloads the image, and runs the container.
- **Example:** containerd and CRI-O are container runtimes.
- **Remember:** the kubelet gives the order, and the runtime does it.

### 7. kube-proxy (optional)

- **Job:** writes network rules on the node, so that a request to a Service reaches one of its Pods.
- **Example:** a user opens the shop. The request reaches one of the two shop Pods.
- **Remember:** it's about the network, not about starting Pods.

**Why optional?** Some network plugins, such as Cilium, can do this job themselves. Then the cluster doesn't need kube-proxy.

**Do control plane nodes have these too?** Usually yes, because the control plane components often run as Pods.

**How many worker nodes?** As many as your apps need. With 2 or more, your app can continue when one fails.

## Addons

Addons add more functions to the cluster. These two are in almost every cluster:

| Addon | Job |
|---|---|
| **Network plugin (CNI)** | Gives each Pod an IP address, and connects Pods on different nodes |
| **Cluster DNS**, usually CoreDNS | Lets apps use names such as `web` instead of IP addresses |

Other addons are for example the web dashboard, monitoring and logging.

## How they work together

Now you know the components. This is what they do when you start an app with 2 Pods:

![Animated: a Deployment goes to the API server and is saved in etcd. The controller manager creates two Pods, the scheduler chooses nodes, the kubelets start the containers and report back, and users reach the Pods](../../images/kubernetes-architecture-animated.svg)

*The picture moves by itself. All steps are listed at the bottom. Watch what is saved in etcd.*

> The names `worker-1`, `web-1` and `web-2` are made up to keep it simple.

### The same in a table

| Step | What happens | Who does it | Where |
|---|---|---|---|
| 1 | You run `kubectl apply -f web.yaml` | You | Your computer |
| 2 | The request is checked and saved | API server, etcd | Control plane |
| 3 | A ReplicaSet is created, and then 2 Pods. They have no node yet | Controller manager | Control plane |
| 4 | Each Pod gets a node | Scheduler | Control plane |
| 5 | The image is downloaded, and the containers start | kubelet, container runtime | Worker node |
| 6 | The status `Running` is reported and saved | kubelet, API server, etcd | Worker node and control plane |
| 7 | The Service gets the addresses of the Pods, and the network rules are written | Controller manager, kube-proxy | Control plane and worker nodes |

A **ReplicaSet** is a helper of the Deployment. It counts the Pods.

**Users don't go through the control plane.** Their requests go from the Service to the Pods directly. So your app usually keeps working when the control plane has a problem.

### How do users from outside reach the app?

| Object | Who can reach it |
|---|---|
| **Service, type ClusterIP** | Only apps inside the cluster. This is the default |
| **Service, type NodePort** | Anyone who can reach a node, on a high port |
| **Service, type LoadBalancer** | Users outside, through a load balancer |
| **Ingress** | Users outside, with a web address. It isn't a Service type. It stands in front of a Service, and needs an ingress controller |
| **Gateway** | The newer way for the same job. Kubernetes recommends it for new setups |

## Who talks to whom?

![Diagram: users, scheduler, controller manager, kubelet and kube-proxy all talk to the API server. Only the API server talks to etcd](../../images/kubernetes-who-talks-to-whom.svg)

**The most important rule: everything goes through the API server.** Only the API server reads and writes etcd.

The other parts don't call each other. They **watch** the API server: "tell me when something changes for me". That's why each part can stop and start again without breaking the others.

## What if one part stops?

![Diagram: what stops working when the API server, etcd, scheduler, controller manager, kubelet, container runtime, kube-proxy or cluster DNS stops](../../images/kubernetes-part-stops.svg)

This helps you to find the cause:

| You see | Look at |
|---|---|
| `kubectl` gives no answer, but the app works | API server, then etcd |
| New Pods stay `Pending`, and `kubectl describe pod` shows **no events** | Scheduler |
| You delete a Pod, and no new one comes | Controller manager |
| A node is `NotReady` | kubelet, container runtime or network plugin on that node |
| Pods stay in `ContainerCreating` | kubelet, container runtime, network plugin or storage |
| An IP address works, but the name doesn't | Cluster DNS |

**`Pending` with events is a different case.** Then the scheduler works, but finds no node with enough room. See [Pod stuck in Pending](../production-issues/pod-stuck-in-pending.md).

**Protect etcd.** It's the only place where the cluster is saved. Back it up, and keep the copy outside the cluster.

## Basic syntax

### Tell Kubernetes what you want

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
```

This is only the first part. The complete file is in [Try it yourself](#try-it-yourself).

| Line | What it means | Who uses it |
|---|---|---|
| `apiVersion: apps/v1` | Which part of the API this belongs to | API server |
| `kind: Deployment` | What you want to create | API server |
| `name: web` | Its name. It's saved under this name | etcd |
| `replicas: 2` | How many Pods you want | Controller manager |

### Look at the parts

| I want to | Command |
|---|---|
| See the nodes | `kubectl get nodes -o wide` |
| See the control plane components | `kubectl get pods -n kube-system` |
| Ask the API server if it's healthy | `kubectl get --raw='/readyz?verbose'` |
| See what happened | `kubectl get events -n <namespace>` |

**In a managed cluster, such as EKS or AKS, you don't see the control plane components.** The cloud provider runs them for you.

## Try it yourself

Use a practice cluster, never one at work.

### 1. Find the parts

```bash
kubectl get nodes -o wide
kubectl get pods -n kube-system -o wide
```

In the first list, look at the column `ROLES`. A control plane node shows `control-plane`. Very old clusters show `master`. Worker nodes often show `<none>`, and that's normal. The column `CONTAINER-RUNTIME` shows the runtime. In the second list, look for `kube-apiserver`, `etcd`, `kube-scheduler` and `kube-controller-manager`.

You won't find the **kubelet** there. It isn't a Pod. It runs directly on each node, because something must start the first Pod.

### 2. Ask the API server

```bash
kubectl get --raw='/readyz?verbose'
```

```text
[+]ping ok
[+]log ok
[+]etcd ok
[+]etcd-readiness ok
...
```

`etcd ok` means that the API server can reach etcd.

### 3. Start an app

Save this as `web.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: web
          image: nginxinc/nginx-unprivileged:1.28
          ports:
            - containerPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 8080
```

```bash
kubectl create namespace arch-lab
kubectl apply -f web.yaml -n arch-lab
kubectl get deployments,replicasets,pods -n arch-lab -o wide
```

### 4. See who did what

```bash
kubectl get events -n arch-lab -o custom-columns='WHO:.reportingComponent,WHAT:.reason,MESSAGE:.message'
```

```text
WHO                     WHAT                MESSAGE
deployment-controller   ScalingReplicaSet   Scaled up replica set web-5c5bbff656 from 0 to 2
replicaset-controller   SuccessfulCreate    Created pod: web-5c5bbff656-6pr8q
replicaset-controller   SuccessfulCreate    Created pod: web-5c5bbff656-tccsk
default-scheduler       Scheduled           Successfully assigned arch-lab/web-5c5bbff656-6pr8q to worker-3
default-scheduler       Scheduled           Successfully assigned arch-lab/web-5c5bbff656-tccsk to worker-1
```

You also see lines from the `kubelet`, such as `Pulled` and `Started`. The order of the lines can be different. **These are the same steps as in the first picture:** controllers, scheduler, kubelet.

### 5. Clean up

```bash
kubectl delete namespace arch-lab
```

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
               KUBERNETES ARCHITECTURE: FROM FILE TO RUNNING APP
================================================================================

[ 1. CONTROL PLANE ]
====================
Purpose: Manages the cluster.

  YOU RUN KUBECTL APPLY
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. kube-apiserver                                                            │
│    - Checks the request. Everything goes through it.                         │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. etcd                                                                      │
│    - Saves it: "2 Pods wanted". Only the API server writes here.             │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. kube-controller-manager                                                   │
│    - Creates a ReplicaSet, and then 2 Pods.                                  │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 4. kube-scheduler                                                            │
│    - Chooses a node for each Pod. It doesn't start them.                     │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. WORKER NODE ]
==================
Purpose: Runs the app.

  THE POD HAS A NODE
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. kubelet                                                                   │
│    - Sees its Pod, and asks the container runtime to start it.               │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Container Runtime                                                         │
│    - Downloads the image, and starts the container.                          │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. kubelet Reports                                                           │
│    - Running. The API server saves it in etcd.                               │
└──────────────────────────────────────────────────────────────────────────────┘


[ 3. USERS ]
============
Purpose: They don't go through the control plane.

  A USER OPENS THE APP
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Service                                                                   │
│    - Gives the Pods one fixed name and address.                              │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. kube-proxy                                                                │
│    - Its rules send the request to one of the Pods.                          │
└──────────────────────────────────────────────────────────────────────────────┘


[ 4. SOMETHING IS WRONG ]
=========================
Purpose: Which part should I look at?

  LOOK AT THE SYMPTOM
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Find the Part                                                             │
│      kubectl gives no answer         : kube-apiserver, etcd                  │
│      Pending without events          : kube-scheduler                        │
│      Deleted Pods don't come back    : kube-controller-manager               │
│      Node is NotReady                : kubelet, runtime, network plugin      │
│      Names aren't found              : cluster DNS                           │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

## Check yourself

<details><summary>1. Which part writes to etcd?</summary>

Only the API server. All other parts ask the API server.
</details>

<details><summary>2. Does the scheduler start the Pod?</summary>

No. It only chooses the node. The kubelet on that node has the container runtime start it.
</details>

<details><summary>3. The control plane is down for 10 minutes. Is your app down too?</summary>

Usually not. Running Pods continue. But you can't change anything, and a Pod that's lost isn't replaced until it's back.
</details>

<details><summary>4. Why isn't the kubelet in the list of Pods?</summary>

It runs directly on the node as a normal service. It's the part that starts Pods, so it can't be one itself.
</details>

## Remember this

- The **control plane** manages. The **worker nodes** run your apps.
- **Everything goes through the API server.** Only it talks to etcd.
- The **controller manager** creates Pods, the **scheduler** chooses the node, the **kubelet** has them started.
- **etcd** is the memory. Back it up.
- If the control plane stops, apps usually keep running, but nothing can be changed or repaired.

## Read more

- [Kubernetes components](https://kubernetes.io/docs/concepts/overview/components/)
- [Cluster architecture](https://kubernetes.io/docs/concepts/architecture/)
- [Official glossary](https://kubernetes.io/docs/reference/glossary/?fundamental=true)
- [What happens after `kubectl apply`?](deployment-flow-food-delivery.md): the same flow, told as a food delivery
- [Kubernetes words](../glossary.md)
