# CPU and memory problems: slow apps and OOMKilled

`Kubernetes` · `OpenShift` · `Production issue` · `Beginner`

The app is slow, or its Pods restart again and again. Often the reason is CPU or memory.

The two behave very differently:

- **Too little CPU:** the app gets **slow**, but keeps running.
- **Too little memory:** the container is **killed** and restarted. You see `OOMKilled`.

![Animated: five steps side by side. At the CPU limit the app is throttled and slow. At the memory limit the container is OOMKilled and restarted](../../images/cpu-memory-limit-animated.svg)

*All five steps are visible, so you don't have to wait. Follow the orange frame from left to right, and compare the two rows from step 3 on.*

## New to this? Words to know first

If Kubernetes itself is new to you, read [Start here](../../start-here.md) first.

| Word | Meaning |
|---|---|
| **Request** | CPU and memory that are reserved for a container. The scheduler uses it to choose a node |
| **Limit** | The most CPU or memory a container may use |
| **Throttling** | The container has reached its CPU limit and must wait |
| **OOMKilled** | Out Of Memory: the container was stopped because it used too much memory |
| **Eviction** | The node itself is running out of memory or disk, and removes Pods |
| **Memory leak** | A bug: the app takes more and more memory, and never gives it back |

## Basic syntax

### Requests and limits in YAML

You set them for each container:

```yaml
resources:
  requests:
    cpu: 20m
    memory: 80Mi
  limits:
    cpu: 100m
    memory: 200Mi
```

| Line | What it means |
|---|---|
| `requests:` | What the container needs to work normally |
| `cpu: 20m` | 20 thousandths of a CPU. `1000m` is one whole CPU |
| `memory: 80Mi` | 80 mebibytes, about 84 MB |
| `limits:` | The most it may use |
| `cpu: 100m` | A tenth of one CPU. Above this, it's slowed down |
| `memory: 200Mi` | Above this, it's killed |

![Diagram: the request is reserved for the container and used to choose a node. The limit is the most it may use](../../images/requests-and-limits.svg)

**Good to know**

- These numbers are only an example, for a very small app. Measure your own app.
- A container may use **more than its request** if the node has it free.
- If you set only a limit, Kubernetes uses the same number as the request.
- **`Mi` and `m` aren't the same.** `400m` of memory is less than one byte. Write `400Mi`.
- A request can't be higher than its limit.

### See the usage

```bash
kubectl top pods -n <namespace> --sort-by=cpu
```

```text
NAME                   CPU(cores)   MEMORY(bytes)
web-7f87658f86-9zd9z   98m          120Mi
web-7f87658f86-k2x4p   12m          118Mi
```

| Column | What it tells you |
|---|---|
| `CPU(cores) 98m` | It uses 98m now. With a limit of `100m`, it's almost certainly throttled |
| `MEMORY(bytes) 120Mi` | It uses 120Mi now. Compare it with the memory limit |

`kubectl top` shows only the **last minute or so**. It misses short peaks, and it has no history. For that, you need monitoring, such as Prometheus.

It needs the **metrics-server**. If you see `Metrics API not available`, it isn't installed. In OpenShift, this works from the start.

## What do you see?

![Diagram: a slow app points to CPU throttling, restarts to OOMKilled, Evicted to a full node, and Pending to requests that do not fit](../../images/cpu-memory-signs.svg)

| What you see | Likely reason | Go to |
|---|---|---|
| The app is slow, no restarts | CPU limit reached, or the node is busy | [High CPU](#high-cpu-step-by-step) |
| Pods restart, `OOMKilled` | Memory limit reached | [Memory](#memory-problems-step-by-step) |
| Slow only at peak time | Too few Pods, or limits too low | [High CPU](#high-cpu-step-by-step) |
| Pods are `Evicted` | The node has no memory or disk left | [Check the node](#check-the-node) |
| Pods stay `Pending` | The requests don't fit on any node | [Pod stuck in Pending](pod-stuck-in-pending.md) |

## High CPU, step by step

**1. Find the Pod that uses the most**

```bash
kubectl top pods -n <namespace> --sort-by=cpu
```

Does the Pod have more than one container? Look at each one:

```bash
kubectl top pods -n <namespace> --containers
```

**2. Compare it with the limit**

```bash
kubectl get pod <pod> -n <namespace> -o jsonpath='{.spec.containers[*].resources}{"\n"}'
```

```text
{"limits":{"cpu":"100m","memory":"200Mi"},"requests":{"cpu":"20m","memory":"80Mi"}}
```

| Usage | It means |
|---|---|
| Close to the CPU limit | It's being throttled |
| Far below the limit, but slow | CPU isn't the problem. Check the database, the network and the logs |
| No CPU limit, and very high | The app uses all it can get. Check for an endless loop, or more traffic |

**3. Prove the throttling**

Kubernetes creates **no event** and no status for throttling. If you have Prometheus, or the OpenShift console under **Observe → Metrics**, use this query:

```text
sum by (pod) (rate(container_cpu_cfs_throttled_periods_total{namespace="<namespace>"}[5m]))
  / sum by (pod) (rate(container_cpu_cfs_periods_total{namespace="<namespace>"}[5m]))
```

`0.4` means that it had to wait in 40% of the time periods.

**4. Find the reason, and fix it**

| Reason | Fix |
|---|---|
| The CPU limit is too low | Raise it, using real numbers from monitoring |
| More users than usual | Add Pods, or use an autoscaler (HPA) |
| It started after a release | [Go back to the version before](rolling-update-failure.md), then look for the bug |
| Endless loop or slow code | Fix the code. More CPU only hides it |

## Memory problems, step by step

**1. Was it OOMKilled?**

```bash
kubectl describe pod <pod> -n <namespace>
```

Look for `Last State`:

```text
    State:          Waiting
      Reason:       CrashLoopBackOff
    Last State:     Terminated
      Reason:       OOMKilled
      Exit Code:    137
    Restart Count:  3
```

`State` says what is happening **now**. `Last State` says **why it stopped before**. That's the line you need.

To check all Pods in a namespace at once:

```bash
kubectl get pods -n <namespace> -o custom-columns='POD:.metadata.name,RESTARTS:.status.containerStatuses[*].restartCount,LAST:.status.containerStatuses[*].lastState.terminated.reason'
```

```text
POD                     RESTARTS   LAST
report-6459688c-szrs8   3          OOMKilled
```

**Exit code 137 alone isn't proof.** It means that the container was killed by force. That also happens when it doesn't stop in time. The word `OOMKilled` is the proof.

**2. Read the log from before the restart**

```bash
kubectl logs <pod> -n <namespace> --previous
```

There's often **no error at the end**. The container is stopped at once, so it can't write a last message. Look at what it was doing just before: a big report, an import, a certain request.

**3. Watch how the memory grows**

```bash
kubectl top pod <pod> -n <namespace> --containers
```

Run it a few times, or better, look at a graph:

| The graph | Likely reason | Fix |
|---|---|---|
| Goes up slowly, and never comes down | A memory leak | Fix the app. A higher limit only delays the next crash |
| Jumps up at a certain moment | A big file, report or many requests | Handle the work in smaller parts, or raise the limit |
| Hits the limit right after the start | The limit is too low | Raise the limit |
| Flat, but close to the limit | Not enough room for peaks | Raise the limit a little |

**4. Is it a Java app?**

Java keeps its data in the **heap**, and needs more memory **outside** it. If the heap is as big as the limit, the container is killed. Leave some room:

```yaml
env:
  - name: JAVA_TOOL_OPTIONS
    value: "-XX:MaxRAMPercentage=75"
```

The heap then uses at most 75% of the container's memory limit.

`java.lang.OutOfMemoryError` in the log is a different problem: the heap is full, but the container may still be below its limit.

## Check the node

Sometimes the Pod is fine, and the node is full.

```bash
kubectl top nodes
kubectl describe node <node>
```

In `kubectl describe node`, look at two parts:

**Conditions**

| Condition | Healthy | A problem |
|---|---|---|
| `Ready` | `True` | `False` or `Unknown`: the node doesn't work, or doesn't answer |
| `MemoryPressure` | `False` | `True`: very little memory is left |
| `DiskPressure` | `False` | `True`: very little disk space is left |
| `PIDPressure` | `False` | `True`: too many processes |

Be careful: for `Ready`, **True** is good. For the other three, **False** is good.

**Allocated resources**

```text
  Resource           Requests     Limits
  cpu                3800m (95%)  9 (225%)
  memory             6Gi (80%)    12Gi (160%)
```

- **Requests** near 100%: new Pods don't fit, even if the node isn't busy.
- **Limits** above 100% are allowed. But if all Pods use their limit at once, the node runs out.

To see which Pods run on that node:

```bash
kubectl get pods -A -o wide --field-selector spec.nodeName=<node>
```

### OOMKilled or Evicted?

| | OOMKilled | Evicted |
|---|---|---|
| **What was full** | Usually the container's own limit | The node |
| **What stops** | One container. It's restarted in the same Pod | The whole Pod. A Deployment makes a new one |
| **Where you see it** | `Last State` of the Pod | Status `Evicted`, and the node's events |
| **First fix** | Memory limit or memory leak | Correct the requests, or add nodes |

## Commands in Kubernetes and OpenShift

| I want to | Kubernetes | OpenShift |
|---|---|---|
| Usage of the nodes | `kubectl top nodes` | `oc adm top nodes` |
| Usage of the Pods | `kubectl top pods -n <ns>` | `oc adm top pods -n <ns>` |
| Usage of each container | `kubectl top pods --containers -n <ns>` | `oc adm top pods --containers -n <ns>` |
| Details of a Pod | `kubectl describe pod <pod>` | `oc describe pod <pod>` |
| Log before the restart | `kubectl logs <pod> --previous` | `oc logs <pod> --previous` |
| Total allowed in a namespace | `kubectl get resourcequota -n <ns>` | `oc get resourcequota -n <ns>` |
| Default values in a namespace | `kubectl get limitrange -n <ns>` | `oc get limitrange -n <ns>` |
| Health of the platform | | `oc get co` (cluster operators) |

**Two things that can surprise you**

- **LimitRange** can give a container a default request and limit. If your Pod has a limit that you never wrote, look there.
- **ResourceQuota** sets a maximum for the whole namespace. When it's reached, new Pods aren't created, and the event says `exceeded quota`.

## The production approach

1. **Which app** is affected, and since when? Was there a release?
2. **Usage:** `kubectl top`, then the graphs
3. **Events and Last State:** `kubectl describe pod`
4. **Requests and limits:** do they fit the real usage?
5. **The node:** is it under pressure?
6. **Logs:** what was the app doing?
7. **Fix the cause**, then watch it for a while

## Fix it

Change the Deployment, not the Pod:

```bash
kubectl set resources deployment/<name> -n <namespace> --limits=memory=256Mi
kubectl rollout status deployment/<name> -n <namespace>
```

This replaces the Pods. Make the same change in your YAML file or in Git. Otherwise the next release brings the old value back.

For more users, add Pods automatically:

```bash
kubectl autoscale deployment/<name> -n <namespace> --min=2 --max=6 --cpu=70%
```

The 70% is counted from the CPU **request**, so the containers must have one.

## Stop it happening again

- Set requests from the **normal** usage, and memory limits from the **highest** usage plus some room.
- Always set a memory request and a memory limit.
- Think before you set a CPU limit. Some teams leave it out, so that an app can use free CPU. Others need it, to share a cluster fairly. Follow your team's rule.
- Create an alert for memory above 90% of the limit, for `OOMKilled` and for throttling.
- Test the app with many users before the release.

## Try it yourself

**The problem: a report app restarts again and again**

This small app has a memory leak: it takes about 1 MB more every second. Use a practice cluster, never one at work. In OpenShift, use `oc` in place of `kubectl`.

### 1. Create it

Save this as `report.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: report
spec:
  replicas: 1
  selector:
    matchLabels:
      app: report
  template:
    metadata:
      labels:
        app: report
    spec:
      containers:
        - name: report
          image: busybox:1.37
          command: ["sh", "-c"]
          args:
            - |
              while true; do
                x="$x$(head -c 1000000 /dev/zero | tr '\0' a)"
                sleep 1
              done
          resources:
            requests:
              cpu: 50m
              memory: 32Mi
            limits:
              cpu: 500m
              memory: 64Mi
```

```bash
kubectl create namespace res-lab
kubectl apply -f report.yaml -n res-lab
kubectl get pods -n res-lab -w
```

Wait a minute or two. `RESTARTS` goes up, and `STATUS` changes to `OOMKilled` and later to `CrashLoopBackOff`. Press `Ctrl+C` to stop watching.

### 2. Find the reason

```bash
kubectl describe pod -n res-lab -l app=report | grep -A 3 'Last State'
```

```text
    Last State:     Terminated
      Reason:       OOMKilled
      Exit Code:    137
```

### 3. Try the quick fix

Many people now raise the limit. Try it:

```bash
kubectl set resources deployment/report -n res-lab --limits=memory=128Mi
kubectl get pods -n res-lab -w
```

It runs longer, and then it's `OOMKilled` **again**. While it's running, you can see the memory grow in a second terminal:

```bash
kubectl top pods -n res-lab
```

**What this shows:** the limit wasn't too low. The app never gives memory back, so it fills any limit. The real fix is in the app.

### 4. Fix the app

In `report.yaml`, change the line with `x=` so that it doesn't keep the old data:

```yaml
                x="$(head -c 1000000 /dev/zero | tr '\0' a)"
```

```bash
kubectl apply -f report.yaml -n res-lab
kubectl get pods -n res-lab -w
```

Now it keeps running, even with the small limit of `64Mi`.

### 5. Clean up

```bash
kubectl delete namespace res-lab
```

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                      CPU AND MEMORY: FROM SYMPTOM TO FIX
================================================================================

[ 1. WHAT DO YOU SEE? ]
=======================
Purpose: Choose the right path.

  THE APP HAS A PROBLEM
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Look at the Pods                                                          │
│    - kubectl get pods -n <namespace>                                         │
│      Slow, no restarts     : go to section 2 (CPU)                           │
│      Restarts              : go to section 3 (memory)                        │
│      Evicted or Pending    : go to section 4 (node)                          │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. HIGH CPU ]
===============
Purpose: Too much CPU makes the app slow.

  THE APP IS SLOW
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Find the Busy Pod                                                         │
│    - kubectl top pods -n <namespace> --sort-by=cpu                           │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Compare With the Limit                                                    │
│      Near the limit   : throttled. Check the throttling metric               │
│      Far below it     : CPU isn't the cause. Check database and logs         │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Fix                                                                       │
│      Limit too low    : raise it                                             │
│      More users       : add Pods, or use an autoscaler                       │
│      New release      : go back, then find the bug                           │
└──────────────────────────────────────────────────────────────────────────────┘


[ 3. MEMORY ]
=============
Purpose: Too much memory stops the container.

  PODS RESTART
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Check the Last State                                                      │
│    - kubectl describe pod <pod> -n <namespace>                               │
│      OOMKilled        : memory was the reason                                │
│      Something else   : see the CrashLoopBackOff page                        │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Watch the Memory                                                          │
│      Grows all the time    : memory leak. Fix the app                        │
│      Sudden jump           : big job. Smaller parts, or a higher limit       │
│      Full after the start  : the limit is too low                            │
└──────────────────────────────────────────────────────────────────────────────┘


[ 4. THE NODE ]
===============
Purpose: Is the server itself full?

  EVICTED OR PENDING PODS
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Check the Node                                                            │
│    - kubectl describe node <node>                                            │
│      MemoryPressure True   : the node has too little memory                  │
│      Requests near 100%    : new Pods don't fit                              │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Fix                                                                       │
│    - Correct the requests, move work away, or add a node.                    │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

## Check yourself

<details><summary>1. A container reaches its CPU limit. Is it restarted?</summary>

No. It's slowed down. Only too much memory gets it killed. But a very slow app can fail its liveness probe, and then it is restarted.
</details>

<details><summary>2. A Pod shows <code>CrashLoopBackOff</code>. Where do you see if memory was the reason?</summary>

In <code>kubectl describe pod</code>, under <code>Last State</code>. It says <code>OOMKilled</code>.
</details>

<details><summary>3. You double the memory limit, and the app is OOMKilled again, only later. What does that tell you?</summary>

It's probably a memory leak. A higher limit only delays the crash.
</details>

## Remember this

- **CPU limit: slow. Memory limit: killed.**
- **Request** chooses the node. **Limit** is the maximum.
- `Last State` shows `OOMKilled`. Throttling shows only in the metrics.
- Check the Pod **and** the node.
- Don't just raise the limit. Find the cause first.

## Read more

- [Resource management for Pods and containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [CrashLoopBackOff](crashloopbackoff.md)
- [Pod lifecycle](../concepts/pod-lifecycle.md)
