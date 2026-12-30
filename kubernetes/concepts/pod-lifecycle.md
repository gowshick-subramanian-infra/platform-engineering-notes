# Pod lifecycle: from Pending to deleted

`Kubernetes` · `OpenShift` · `Concept` · `Beginner`

A **Pod** is the smallest thing you can run in Kubernetes. It holds one or more containers. Every Pod has a life: it's created, it starts, it runs, and one day it ends.

If you know these steps, you can look at a broken Pod and say **where it's stuck**. The steps are the same in Kubernetes and OpenShift.

![Animated: seven steps side by side. A Pod is Pending while a node is found and the image is downloaded, then Running, then Ready, and at the end Terminating and deleted](../../images/pod-lifecycle-animated.svg)

*All seven steps are in one picture, so you don't have to wait. Watch how the phase, `READY` and `STATUS` change from one step to the next.*

## New to this? Words to know first

If Kubernetes itself is new to you, read [Start here](../../start-here.md) first.

| Word | Meaning |
|---|---|
| **Container** | The running app, started from an image |
| **Node** | A server that runs Pods |
| **Scheduler** | Chooses a node for each new Pod |
| **Kubelet** | The program on every node that starts and watches the containers |
| **Phase** | One word that says how far the Pod is in its life |
| **Readiness probe** | A check that decides if a Pod may get traffic |

## The life of a Pod, step by step

| Step | What happens | Phase | `STATUS` shows |
|---|---|---|---|
| 1 | You create the Pod. The scheduler looks for a node | Pending | `Pending` |
| 2 | The node downloads the image, and prepares network and storage | Pending | `ContainerCreating` |
| 3 | The container starts | Running | `Running`, with `0/1` |
| 4 | The readiness probe succeeds. The Pod gets traffic | Running | `Running`, with `1/1` |
| 5 | You delete the Pod. The app gets time to stop | Running | `Terminating` |
| 6 | The Pod is gone | | |

A Pod never moves to another node. If it's lost, a Deployment makes a **new** Pod, with a new name and a new IP address.

## The phases

| Phase | In simple words | Usual reasons |
|---|---|---|
| **Pending** | Accepted, but not started yet | No node has enough CPU or memory, a taint or node label doesn't fit, storage isn't ready, or the image can't be downloaded |
| **Running** | On a node, and at least one container runs, starts or restarts | Normal for web apps |
| **Succeeded** | All containers finished without an error, and won't restart | Normal for Jobs |
| **Failed** | All containers stopped, at least one with an error, and won't restart | An error exit code, too much memory used, or the node removed the Pod |
| **Unknown** | The state can't be read | You won't see it: Kubernetes no longer sets this phase |

**Running doesn't mean that the app works.** Look at `READY` too: `0/1` means that the Pod gets no traffic.

### What if a node goes down?

You might expect `Unknown`, but that isn't what happens:

1. The node becomes `NotReady`, and its Pods get no more traffic.
2. For about 5 minutes, the Pods can still show `Running`. This is old information.
3. Then they're marked for deletion and show `Terminating`. A Deployment creates new Pods on other nodes.

## Phase and STATUS: the difference

This confuses many people. The `STATUS` column of `kubectl get pods` isn't the phase. It shows the **most useful word** kubectl can find, often the reason why a container is waiting.

![Diagram: the phases Pending, Running, Succeeded and Failed, each with the words that kubectl shows in the STATUS column](../../images/pod-phase-and-status.svg)

| `STATUS` | Real phase | What it means | Read more |
|---|---|---|---|
| `ContainerCreating` | Pending | The node downloads the image, or prepares network and storage | |
| `Init:0/1` | Pending | A preparation container must finish first | |
| `ImagePullBackOff` | Pending | The image can't be downloaded | [ErrImagePull](../production-issues/errimagepull.md) |
| `CrashLoopBackOff` | **Running** | The container keeps stopping. Kubernetes waits before the next try | [CrashLoopBackOff](../production-issues/crashloopbackoff.md) |
| `Completed` | Succeeded | Finished without an error | |
| `Error` | Failed, or Running if it will restart | Finished with an error | |
| `OOMKilled` | Failed, or Running if it will restart | It used more memory than its limit | |
| `Evicted` | Failed | The node was short of memory or disk, and removed the Pod | |
| `Terminating` | Usually Running | The Pod is being deleted | |

To see the real phase:

```bash
kubectl get pod <pod> -o jsonpath='{.status.phase}{"\n"}'
```

## Basic syntax

### A Pod in YAML

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-1
spec:
  restartPolicy: Always
  terminationGracePeriodSeconds: 30
  containers:
    - name: web
      image: nginxinc/nginx-unprivileged:1.28
      readinessProbe:
        httpGet:
          path: /
          port: 8080
```

| Line | What it means |
|---|---|
| `kind: Pod` | The type of object you create |
| `name: web-1` | The name of the Pod |
| `restartPolicy: Always` | Restart the container whenever it stops. This is the default |
| `terminationGracePeriodSeconds: 30` | Time the app gets to stop cleanly. 30 seconds is the default |
| `containers:` | The list of containers in this Pod |
| `image:` | The app to start |
| `readinessProbe:` | Ask for `/` on port 8080. The Pod is Ready when the app answers |

You rarely create a Pod by itself. Use a **Deployment** for a web app and a **Job** for a task. They create new Pods when one is lost.

### Read the output

```text
NAME    READY   STATUS    RESTARTS   AGE
web-1   0/1     Running   3          5m
```

| Column | What it tells you |
|---|---|
| `READY 0/1` | 0 of 1 containers are Ready, so it gets no traffic |
| `STATUS Running` | The container is running at this moment |
| `RESTARTS 3` | The container has been restarted 3 times. Find out why |
| `AGE 5m` | The Pod was created 5 minutes ago |

## What happens when a container stops?

![Diagram: restartPolicy Always restarts the container every time, OnFailure only after an error, and Never does not restart it](../../images/pod-restart-policy.svg)

The container ends with an **exit code**: `0` means OK, and any other number means an error.

After a crash, Kubernetes restarts it, but waits longer each time: 10 seconds, 20, 40, and so on, up to **5 minutes**. That waiting is `CrashLoopBackOff`. After 10 minutes without a crash, the waiting time starts again at 10 seconds.

**The container is restarted, not the Pod.** The Pod keeps its name, its IP address and its node.

## What happens when you delete a Pod?

1. The Pod shows `Terminating`.
2. The Service stops sending new traffic to it. This happens at the same time as the next steps.
3. A `preStop` command runs, if you have set one.
4. The app gets the signal **SIGTERM**: "please stop". It should finish its open requests.
5. If it still runs after **30 seconds**, it gets **SIGKILL** and stops at once.
6. The Pod disappears from the list.

**Stuck in `Terminating`?** Look at the node first, then at `metadata.finalizers` in `kubectl get pod <pod> -o yaml`. Don't start with `--force`: it removes the Pod from the list, but the app may still be running on the node.

## Find out where it's stuck

| You see | Look here first | Command |
|---|---|---|
| `Pending` | The event from the scheduler | `kubectl describe pod <pod>` |
| `ContainerCreating` for minutes | The events: volume, network or a missing Secret | `kubectl describe pod <pod>` |
| `ImagePullBackOff` | The event: image name, login or network | `kubectl describe pod <pod>` |
| `CrashLoopBackOff` | The log of the container **before** the restart | `kubectl logs <pod> --previous` |
| `Running`, but `0/1` | The readiness probe | `kubectl describe pod <pod>`, then `kubectl logs <pod>` |
| `Completed` | Nothing, if it's a Job | `kubectl logs <pod>` |

**Remember the order:** no container yet? Read the **events**. Has it started? Read the **logs**.

### The same commands in Kubernetes and OpenShift

| I want to | Kubernetes | OpenShift |
|---|---|---|
| See Pods and their nodes | `kubectl get pods -o wide` | `oc get pods -o wide` |
| Watch them change | `kubectl get pods -w` | `oc get pods -w` |
| Read the events of a Pod | `kubectl describe pod <pod>` | `oc describe pod <pod>` |
| See all events by time | `kubectl events` | `oc get events --sort-by=.lastTimestamp` |
| Read the log | `kubectl logs <pod>` | `oc logs <pod>` |
| Read the log before the restart | `kubectl logs <pod> --previous` | `oc logs <pod> --previous` |
| Check the nodes | `kubectl get nodes` | `oc get nodes` |

## Kubernetes and OpenShift

| | Kubernetes | OpenShift |
|---|---|---|
| **Phases and restart rules** | The five phases above | The same |
| **Who may run as root** | Allowed, unless you set a rule | Not allowed by default. **SCCs** (Security Context Constraints) decide |
| **Traffic from outside** | Ingress or Gateway API, with a controller you install | Routes are built in |
| **Monitoring** | You add it | Built in |

**What this means for a Pod in OpenShift:** an image that needs root may crash with `Permission denied` in its log. If the Pod asks for more rights than its SCC allows, it isn't created at all. Then there's no Pod to look at, so check the events of the ReplicaSet:

```bash
oc describe replicaset <replicaset>
```

See [OpenShift vs Kubernetes](../../openshift/concepts/openshift-vs-kubernetes.md) for more.

## Try it yourself

**The problem: the app is deployed, but its Pod stays in `Pending`**

Use a practice cluster, never one at work. In OpenShift, use `oc` in place of `kubectl`.

### 1. Create it

Save this as `web.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 1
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
          resources:
            requests:
              cpu: "100"        # the mistake: 100 whole CPUs
```

```bash
kubectl create namespace life-lab
kubectl apply -f web.yaml -n life-lab
kubectl get pods -n life-lab
```

```text
NAME                   READY   STATUS    RESTARTS   AGE
web-8557fdb557-lr8tj   0/1     Pending   0          6s
```

### 2. Read the event

There's no container yet, so there's no log. The events have the answer:

```bash
kubectl describe pod -n life-lab -l app=web | tail -4
```

```text
Warning  FailedScheduling  6s  default-scheduler  0/3 nodes are available: 3 Insufficient cpu. ...
```

**In simple words:** there are 3 nodes, and none has 100 free CPUs. The author wanted `100m`, which is a tenth of one CPU.

### 3. Fix it

```bash
kubectl set resources deployment/web --requests=cpu=100m -n life-lab
kubectl get pods -n life-lab -w
```

You'll see `Pending`, `ContainerCreating` and `Running`. Press `Ctrl+C` to stop watching. Correct the YAML file too.

If the event names something else, such as a taint or a volume, read [Pod stuck in Pending](../production-issues/pod-stuck-in-pending.md).

### 4. See `Succeeded` and `Failed`

```bash
kubectl run good --image=busybox:1.37 --restart=Never -n life-lab -- sh -c 'exit 0'
kubectl run bad --image=busybox:1.37 --restart=Never -n life-lab -- sh -c 'exit 1'
```

Wait a few seconds, then compare the `STATUS` word with the real phase:

```bash
kubectl get pods -n life-lab
kubectl get pods -n life-lab -o custom-columns=NAME:.metadata.name,PHASE:.status.phase
```

| Pod | `STATUS` | Phase |
|---|---|---|
| `good` | `Completed` | Succeeded |
| `bad` | `Error` | Failed |

### 5. Clean up

```bash
kubectl delete namespace life-lab
```

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                     POD LIFECYCLE: FROM PENDING TO DELETED
================================================================================

[ 1. THE POD STARTS ]
=====================
Purpose: The phase is Pending.

  YOU CREATE A POD
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Find a Node                                                               │
│      STATUS : Pending                                                        │
│      Stuck? : read the event. CPU, memory, taint, label or storage           │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Prepare the Container                                                     │
│      STATUS : ContainerCreating                                              │
│      Stuck? : read the event. Image, volume, network or Secret               │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. THE POD WORKS ]
====================
Purpose: The phase is Running.

  THE CONTAINER HAS STARTED
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Is It Ready?                                                              │
│      READY 0/1 : no traffic yet. Check the readiness probe and the log       │
│      READY 1/1 : the Service sends traffic                                   │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. The Container Stops With an Error                                         │
│    - It's restarted, with longer and longer waiting.                         │
│    - STATUS shows CrashLoopBackOff. Read the log with --previous.            │
└──────────────────────────────────────────────────────────────────────────────┘


[ 3. THE POD ENDS ]
===================
Purpose: It can end in three ways.

  THE LIFE IS OVER
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. The Task Is Finished                                                      │
│      Exit code 0     : phase Succeeded, STATUS Completed                     │
│      Any other code  : phase Failed, STATUS Error                            │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. You Delete It                                                             │
│    - STATUS shows Terminating. The app gets 30 seconds to stop.              │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. The Node Is Lost                                                          │
│    - After about 5 minutes, a Deployment makes a new Pod elsewhere.          │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

## Check yourself

<details><summary>1. Is <code>ContainerCreating</code> a Pod phase?</summary>

No. The phase is still <code>Pending</code>. <code>ContainerCreating</code> is the reason why the container is waiting.
</details>

<details><summary>2. A Pod shows <code>Running</code> and <code>0/1</code>. Do users reach it?</summary>

No. The container runs, but the Pod isn't Ready, so the Service sends it no traffic.
</details>

<details><summary>3. A web app in a Deployment crashes every minute. Is its phase <code>Failed</code>?</summary>

No, it stays <code>Running</code>. A Deployment always restarts its containers, so you see <code>CrashLoopBackOff</code>.
</details>

## Remember this

- The normal way: **Pending → Running → deleted**. Jobs end in **Succeeded** or **Failed**.
- `STATUS` is a helpful word, not always the phase.
- `Running` isn't enough. Check `READY` too.
- No container yet: **events**. Container started: **logs**.
- The lifecycle is the same in Kubernetes and OpenShift.

## Read more

- [Pod lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [Startup, liveness and readiness probes](../../openshift/concepts/health-probes.md)
- [What happens after `kubectl apply`?](deployment-flow-food-delivery.md)
