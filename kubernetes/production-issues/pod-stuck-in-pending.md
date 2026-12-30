# Pod stuck in Pending: the flash sale that ran out of seats

`Kubernetes` · `Production issue` · `Beginner`

Have you ever stood on a platform while full trains went past? You haven't done anything wrong. There's just no seat for you yet.

A Pod in `Pending` is in the same position. It hasn't failed. It's waiting for a place to run. This page shows how to find out why, and how to fix it.

![Animated: eight steps side by side. A passenger who needs two seats tries three trains. One is full, one has half a seat and one is reserved. The passenger waits, a new train arrives, and the passenger gets in](../../images/pending-trains-animated.svg)

*All eight steps are in one picture, so you don't have to wait. The blue lines say what happens in Kubernetes.*

> The shop in this story is made up, but the problem is a common one. The error messages come from a test cluster set up with the same numbers.

## New to this? Six words first

If Kubernetes itself is new to you, read [Start here](../../start-here.md) first.

| Word | Meaning |
|---|---|
| **Pod** | The smallest thing Kubernetes runs. It usually holds one container |
| **Node** | A computer in the cluster that runs Pods |
| **Scheduler** | The part that picks a node for each new Pod |
| **Request** | How much CPU and memory a Pod asks to have reserved |
| **Taint** | A "reserved" sign on a node that keeps Pods away |
| **Toleration** | A pass that lets a Pod ignore a certain taint |

## Think of a train

A passenger with luggage needs two seats. Train A is full. Train B has half a seat left. Train C has plenty of room, but it's reserved for someone else. So the passenger waits on the platform.

The passenger is your Pod, the trains are your nodes, and the seats are CPU and memory.

## What happened

It's a flash sale. Traffic jumps, and the autoscaler, which adds Pods when an app gets busy, asks for another `checkout` Pod. The Pod needs 2 CPU.

| Node | CPU | Reserved | Free | Result |
|---|---|---|---|---|
| worker-1 | 8 | 7.9 | 0.1 | Full |
| worker-2 | 8 | 7.5 | 0.5 | Not enough room |
| worker-3 | 8 | 4.5 | 3.5 | Room, but reserved for the payments team |

No node fits, so the Pod stays `Pending`. The Pods already running have to handle all the traffic, and customers see a slow checkout.

## Find the reason

**1. Is it really Pending?**

```bash
kubectl get pods -n prod
```

**2. Read the event. This is the important step.**

```bash
kubectl describe pod <pod> -n prod
```

At the bottom you'll see something like this:

```text
Warning  FailedScheduling  default-scheduler  0/3 nodes are available:
1 node(s) had untolerated taint(s), 2 Insufficient cpu.
```

Read it like a sentence: none of the 3 nodes will do. One is reserved, and two don't have enough CPU.

**3. Look at the nodes**

```bash
kubectl describe node worker-2
```

Find `Allocated resources`. It shows how much is already reserved:

```text
Resource  Requests     Limits
cpu       7500m (93%)  0 (0%)
```

`7500m` means 7.5 CPU, because 1000m is one CPU. For reserved nodes, look at the `Taints` line near the top.

## Don't be fooled by `kubectl top`

`kubectl top nodes` shows what's **in use**. The scheduler looks at what's **reserved**.

![The same 8 CPU node is 20 percent in use but 93 percent reserved, so a Pod that needs 2 CPU doesn't fit](../../images/pending-reserved-vs-used.png)

A node can be 20% busy and still be full, because its Pods have reserved the rest. It's like seats that are booked but empty: you still can't sit there.

## Match the message to the fix

![A new Pod that needs 2 CPU is refused by three nodes: one is full, one doesn't have enough room, and one has room but is reserved. Below, a table matches event messages to their meaning and fix](../../images/pod-stuck-in-pending.png)

The same information as text, so you can copy it:

| The event says | It means | What to do |
|---|---|---|
| `Insufficient cpu` or `Insufficient memory` | No node has enough left | Lower the request if it's too high, or add a node |
| `untolerated taint(s)` | The node is reserved, **or it isn't healthy** | Check `kubectl get nodes` first, then see reasons 3 and 5 below |
| `didn't match Pod's node affinity/selector` | No node has the label the Pod asks for | Fix the selector or the node's label |
| `persistentvolumeclaim ... not found` or `unbound` | The disk isn't ready | Check `kubectl get pvc -n prod`, and the StorageClass (the kind of disk it asks for) |
| `were unschedulable` | The node is closed for maintenance | Finish the work, then `kubectl uncordon <node>` |

One message can list several reasons. You only need **one** node to fit, so fix the easiest one.

## The commands for each reason

Start from what the event says, then run the commands for that reason.

### 1. Not enough CPU or memory

```bash
kubectl get pod <pod> -n prod -o jsonpath='{.spec.containers[*].resources.requests}'    # what it asks for
kubectl describe nodes | grep -A 8 "Allocated resources"                                # what's reserved on each node
```

Only **requests** matter here. Changing the limits won't help the Pod find a node.

### 2. The node label doesn't match

```bash
kubectl get pod <pod> -n prod -o jsonpath='{.spec.nodeSelector}{"\n"}{.spec.affinity}'    # what it wants
kubectl get nodes --show-labels                                                          # what the nodes have
kubectl label node <node> disk=ssd                                                       # add a missing label
```

Look for small differences, such as `disk=SSD` and `disk=ssd`. Capital letters count.

### 3. The node is reserved with a taint

```bash
kubectl get nodes -o custom-columns='NAME:.metadata.name,TAINTS:.spec.taints[*].key'
kubectl get pod <pod> -n prod -o jsonpath='{.spec.tolerations}'
```

Every Pod has two tolerations that Kubernetes adds by itself, `not-ready` and `unreachable`. You can ignore them.

### 4. The disk isn't ready

```bash
kubectl get pvc -n prod
kubectl describe pvc <pvc> -n prod      # the real reason is here
kubectl get storageclass
```

The Pod's event only says `unbound immediate PersistentVolumeClaims`. The claim's own event tells you why, for example `storageclass "fast" not found`.

### 5. The node is closed or not healthy

```bash
kubectl get nodes                       # NotReady, or SchedulingDisabled?
kubectl describe node <node>            # read Conditions and Taints
kubectl uncordon <node>                 # only if it was closed for maintenance that's finished
```

**This one is easy to misread.** Kubernetes puts a taint on a `NotReady` node, so the event says `untolerated taint(s)`, not "not ready". Don't add a toleration. Fix the node, starting with its kubelet, network and disk space.

### 6. A quota is used up

This looks similar, but nothing is `Pending`. The Pod is never created, so there's no Pod to describe.

```bash
kubectl describe replicaset -n prod -l app=checkout    # look for "exceeded quota"
kubectl describe resourcequota -n prod                 # Used and Hard
kubectl describe limitrange -n prod                    # default and maximum sizes
```

Delete what you don't need, or ask the administrator for a bigger quota.

## Fix it

**Is the request too high?** Check what the app really uses, then set a sensible value:

```bash
kubectl top pods -n prod -l app=checkout
kubectl set resources deployment/checkout -n prod --requests=cpu=400m
```

In our story, 0.4 CPU fits on worker-2.

**Is the request right?** Then the cluster is too small. Add a node, or let a cluster autoscaler do it. That's a tool that adds nodes when Pods can't find a place. In the cloud, you'd increase the node group.

**Is the node reserved?** Ask its owner first. If they agree, add a toleration to the Deployment, under `spec.template.spec`:

```yaml
tolerations:
  - key: dedicated
    operator: Equal
    value: payments
    effect: NoSchedule
```

**Then check it worked:**

```bash
kubectl get pods -n prod -o wide
```

The Pod should be `Running`, with a node name next to it.

## Stop it happening again

- Set requests from real usage, not guesses.
- Add nodes **before** a big sale. A new node can take minutes to start.
- Turn on a cluster autoscaler, and check its maximum size.
- Add an alert for Pods that stay `Pending` for more than a few minutes.
- Give important apps a higher `PriorityClass`. It's like a priority ticket: they get a place first, and may push out less important Pods.

## Things that look similar, but aren't

| What you see | Why it's different |
|---|---|
| `ImagePullBackOff` | The Pod already has a node. The image can't be downloaded |
| Fewer Pods than you asked for, and none are Pending | The Pods were never created, often because of a quota. Run `kubectl describe replicaset` |

## Try it yourself

Use a practice cluster, such as [this home lab](https://github.com/gowshick-subramanian-infra/cka-exam-preparation-notes/tree/main/08-home-lab). This Pod asks for 100 CPU, which no small cluster has. Save it as `too-big.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: too-big
spec:
  containers:
    - name: app
      image: nginx:1.27
      resources:
        requests:
          cpu: "100"
```

```bash
kubectl apply -f too-big.yaml
kubectl get pod too-big            # Pending
kubectl describe pod too-big       # find the reason
```

Now change `"100"` to `100m`, which is a tenth of one CPU, and replace the Pod:

```bash
kubectl replace --force -f too-big.yaml
kubectl get pod too-big            # Running
kubectl delete pod too-big         # clean up
```

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                              POD STUCK IN PENDING
================================================================================

[ 1. FIND THE REASON ]
======================
Purpose: Let the event tell you why no node fits.

  A POD STAYS IN PENDING
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Check the Status                                                          │
│    - kubectl get pods -n prod                                                │
│    - Fewer Pods than you asked for, and none Pending? Check the quota        │
│      instead.                                                                │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Read the Event                                                            │
│    - kubectl describe pod <pod> -n prod                                      │
│    - Look for FailedScheduling at the bottom.                                │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. MATCH THE MESSAGE ]
========================
Purpose: Go from the message to the right fix.

  YOU HAVE THE MESSAGE
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Which Message Is It?                                                      │
│      (CPU)    Insufficient cpu/memory : lower the request, or add a node     │
│      (TAINT)  untolerated taint       : reserved, or the node isn't healthy  │
│      (LABEL)  didn't match selector   : fix the selector or the node's label │
│      (DISK)   unbound PVC             : check the PVC and its StorageClass   │
│      (CLOSED) were unschedulable      : uncordon when maintenance is done    │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Taint? Check the Node First                                               │
│    - kubectl get nodes                                                       │
│    - NotReady: repair the node. Don't add a toleration.                      │
│    - Reserved: ask the owner before you add a toleration.                    │
└──────────────────────────────────────────────────────────────────────────────┘


[ 3. FIX AND CHECK ]
====================
Purpose: Make one node fit, then prove that it worked.

  YOU KNOW THE CAUSE
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Change the Pod or the Nodes                                               │
│    - Request too high: set it from real usage.                               │
│    - Request is right: the cluster is too small. Add a node.                 │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Check the Result                                                          │
│    - kubectl get pods -n prod -o wide                                        │
│    - The Pod is Running, with a node name next to it.                        │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

## Check yourself

<details><summary>1. A node is using 20% of its CPU, but the event says "Insufficient cpu". How?</summary>

The scheduler counts requests, not usage. The Pods on that node have reserved the rest.
</details>

<details><summary>2. Will restarting the Pod help?</summary>

No. The new Pod asks for the same thing, so it waits too. Something about the Pod or the nodes has to change.
</details>

<details><summary>3. The Pod has a toleration for worker-3. Will it always run there?</summary>

No. A toleration allows it, but doesn't force it. To choose a node, use a node selector or affinity.
</details>

## Remember this

`Pending` means "I can't find a place". The event tells you why, so read it before you change anything.

## Read more

- [The same problem on OpenShift](../../openshift/production-issues/pod-stuck-in-pending.md)
- [What happens after kubectl apply?](../concepts/deployment-flow-food-delivery.md)
- [Assign CPU resources to Pods](https://kubernetes.io/docs/tasks/configure-pod-container/assign-cpu-resource/)
- [Taints and tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)
