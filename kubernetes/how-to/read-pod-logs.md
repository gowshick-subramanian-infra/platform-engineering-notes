# How to read Pod logs with kubectl and oc

`Kubernetes` · `OpenShift` · `How-to` · `Beginner`

A **log** is what your app writes while it runs: "started", "order saved", "cannot connect to database". When something breaks, the reason is often written there.

This page shows how to read logs, how to find the right lines, and what to do when there's no log. The commands are the same in Kubernetes and OpenShift: use `kubectl` or `oc`.

![Animated: an app writes log lines, the node saves them, and kubectl logs shows them. After a crash the error is only in the previous log. When the Pod is deleted, the logs are gone](../../images/pod-logs-animated.svg)

*The picture moves by itself. All steps are listed at the bottom. Watch the two log files on the node when the app crashes.*

> The orders app in this example is made up, but the problem is a common one.

## New to this? Words to know first

If Kubernetes itself is new to you, read [Start here](../../start-here.md) first.

| Word | Meaning |
|---|---|
| **Log** | The lines an app writes while it runs |
| **Container** | The running app. A Pod can have more than one |
| **Restart** | The container stopped, and was started again in the same Pod |
| **Previous log** | The log of the container from before the last restart |
| **Label** | A tag on a Pod, such as `app=orders`. It finds all Pods of an app |
| **Namespace** | A separate area in the cluster. OpenShift calls it a **project** |

## Where do logs come from?

1. The app writes to its normal output, called **stdout** and **stderr**.
2. The node saves these lines in a file.
3. `kubectl logs` reads that file.

**An app that writes only to its own file, such as `/var/log/app.log`, shows nothing here.** Change the app so that it writes to its normal output.

## Basic syntax

```text
kubectl  logs    orders-1    -c app       -n shop      --tail=100
         |       |           |            |            |
         action  name of     which        which        option: only the
                 the Pod     container    namespace    last 100 lines
```

| Part | Do you need it? |
|---|---|
| Name of the Pod | Yes. Find it with `kubectl get pods -n <namespace>` |
| `-c <container>` | Only if the Pod has more than one container |
| `-n <namespace>` | Only if it isn't your current namespace |
| Options | When you want fewer lines, live lines or older lines |

In OpenShift, write `oc` in place of `kubectl`. Everything after it stays the same:

```bash
oc logs orders-1 -c app -n shop --tail=100
```

### How to read a log line

```text
2026-12-30T10:00:21Z  ERROR  cannot connect to database orders-db:5432
|                     |      |
time, in UTC          level  what happened
```

| Level | Meaning |
|---|---|
| `DEBUG` | Very detailed, for developers |
| `INFO` | Normal work |
| `WARN` | Something is unusual, but the app goes on |
| `ERROR` | Something failed. **Start here** |
| `FATAL` | The app can't go on, and stops |

Every app has its own format, so yours may look different. Look for the **first** error. The ones after it are often only a result of it.

## Which option do I need?

![Diagram: six situations and the option for each: -f, --previous, --tail, --since, -c and --timestamps](../../images/pod-logs-options.svg)

You can combine most of them, for example `--tail=50 --timestamps -f`.

## The commands, one by one

### 1. The log of one Pod

```bash
kubectl logs <pod>
kubectl logs <pod> -n <namespace>
kubectl logs <pod> --tail=100           # only the last 100 lines
kubectl logs <pod> --timestamps         # a time before each line
kubectl logs <pod> -f                   # live. Stop with Ctrl+C
```

`-f` means "follow". `Ctrl+C` stops only your view, not the app.

### 2. A Pod with more than one container

```bash
kubectl logs <pod> -c <container>
kubectl logs <pod> -c <container> -f
kubectl logs <pod> --all-containers --prefix
```

`--prefix` writes the name of the Pod and the container before each line, so you know who wrote it.

Without `-c`, kubectl takes one container, and tells you which:

```text
Defaulted container "app" out of: app, helper
```

**Read this line.** It lists all the containers, and you may be looking at the wrong one.

### 3. The log from before a crash

```bash
kubectl logs <pod> --previous
kubectl logs <pod> -c <container> --previous
```

Use this when `RESTARTS` is higher than 0. The current log starts again after each restart, so the error is in the **previous** one.

- It shows only the **last** restart, not the ones before it.
- If the container has never restarted, you get an error. That's normal.

### 4. Only a certain time

```bash
kubectl logs <pod> --since=10m          # the last 10 minutes
kubectl logs <pod> --since=1h           # the last hour
kubectl logs <pod> --since-time="2026-12-29T08:00:00Z"
```

**`Z` means UTC, not your local time.** 08:00 UTC is 13:30 in India. You can write your local time too:

```bash
kubectl logs <pod> --since-time="2026-12-29T13:30:00+05:30"
```

Use `--since` or `--since-time`, never both together.

### 5. All Pods with the same label

```bash
kubectl logs -l app=orders --prefix
kubectl logs -l app=orders --prefix --tail=100
kubectl logs -l app=orders --prefix --all-containers
```

**With `-l` you get only the last 10 lines of each Pod.** For more, add `--tail=100`, or `--tail=-1` for all lines.

With `-l` and `-f` together, kubectl follows at most 5 logs. For more, add `--max-log-requests=20`.

### 6. The Pods of a Deployment

```bash
kubectl logs deployment/<name>                 # ONE of its Pods
kubectl logs deployment/<name> --all-pods      # all of its Pods
```

The first command reads **only one Pod**, and says so:

```text
Found 2 pods, using pod/orders-54d8cbc8b7-sj2k2
```

If the error is in the other Pod, you won't see it.

![Diagram: logs of a Deployment reads one Pod, a label reads the last 10 lines of every Pod, and --all-pods reads all lines of every Pod](../../images/pod-logs-which-pods.svg)

`--all-pods` needs a recent version. If your `kubectl` or `oc` doesn't know it, use `-l` with `--tail=-1`.

### 7. Save a log to a file

```bash
kubectl logs <pod> > pod-logs.txt
kubectl logs <pod> --previous > previous-logs.txt
```

`>` writes the output to a file and replaces an old file with the same name.

**In an incident, save the logs before you delete or restart a Pod.** Afterwards they're gone. Logs can contain personal data or passwords, so check the file before you share it.

### 8. Find one word

```bash
kubectl logs <pod> | grep -i error
kubectl logs <pod> | grep -i -A 5 error        # and the 5 lines after it
```

`-i` finds `error`, `Error` and `ERROR`.

## kubectl and oc side by side

| I want to | Kubernetes | OpenShift |
|---|---|---|
| Read a log | `kubectl logs <pod>` | `oc logs <pod>` |
| Watch it live | `kubectl logs <pod> -f` | `oc logs <pod> -f` |
| Read the log before a crash | `kubectl logs <pod> --previous` | `oc logs <pod> --previous` |
| Read the last 100 lines | `kubectl logs <pod> --tail=100` | `oc logs <pod> --tail=100` |
| Read the last 10 minutes | `kubectl logs <pod> --since=10m` | `oc logs <pod> --since=10m` |
| Choose a container | `kubectl logs <pod> -c <container>` | `oc logs <pod> -c <container>` |
| Read all containers | `kubectl logs <pod> --all-containers` | `oc logs <pod> --all-containers` |
| Read all Pods of an app | `kubectl logs -l app=orders` | `oc logs -l app=orders` |
| Read one Pod of a Deployment | `kubectl logs deployment/<name>` | `oc logs deployment/<name>` |

**Only in OpenShift**

| I want to | Command |
|---|---|
| Read the log of the latest build | `oc logs -f bc/<buildconfig>` |
| Read the log of a certain build | `oc logs build/<build>` |
| Read the kubelet log of a node (administrators) | `oc adm node-logs <node> -u kubelet` |

You can also open the log in the web console: open the Pod, then the **Logs** tab.

## There's no log. What now?

| What you see | Why | Do this |
|---|---|---|
| The Pod is `Pending` or `ContainerCreating` | The container hasn't started, so it has written nothing | `kubectl describe pod <pod>`, and read the events |
| `ImagePullBackOff` | The image couldn't be downloaded | See [ErrImagePull](../production-issues/errimagepull.md) |
| The log is empty | The app writes to a file, or has nothing to say yet | Check the settings of the app |
| `previous terminated container ... not found` | The container hasn't restarted | Read the current log, without `--previous` |
| `pods "..." not found` | Wrong name or namespace, or the Pod was deleted | `kubectl get pods -A`, and look for the name |
| `Forbidden` | You may not read logs in this namespace | Ask for access to `pods/log` |
| The log ends without an error | The container was stopped from outside, for example `OOMKilled` | See [CPU and memory problems](../production-issues/high-cpu-and-memory.md) |

**Remember:** no container yet? Read the **events**. Has it started? Read the **logs**.

## Logs don't stay forever

| What happens | What you lose |
|---|---|
| The container restarts | The log moves to `--previous`. The one before it is lost |
| The Pod is deleted or evicted | All its logs |
| The app writes a lot | By default, the node starts a new file after **10 MiB**. `kubectl logs` reads only the newest file |

So in production, logs are also sent to a central place, where you can search them later. Common choices are **Loki** and **Elasticsearch**. In OpenShift, the **OpenShift Logging** Operator can do this with Loki. It isn't installed by default.

## Common mistakes

| Mistake | Better |
|---|---|
| Reading the current log after a crash | Add `--previous` |
| Thinking that `deployment/<name>` shows all Pods | Use `--all-pods` or `-l` |
| Missing lines with `-l` | Add `--tail=100`, because the default is 10 |
| Reading the wrong container | Look at the `Defaulted container` line, and use `-c` |
| Mixing up UTC and local time | `Z` is UTC |
| Deleting the Pod first, and looking for the log later | Save the log first |

## Try it yourself

**The problem: the orders app restarts again and again**

It saves 20 orders, then it can't reach its database and stops. Each Pod also has a small `helper` container. Use a practice cluster, never one at work. In OpenShift, use `oc` in place of `kubectl`.

### 1. Create it

Save this as `orders.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders
spec:
  replicas: 2
  selector:
    matchLabels:
      app: orders
  template:
    metadata:
      labels:
        app: orders
    spec:
      containers:
        - name: app
          image: busybox:1.37
          command: ["sh", "-c"]
          args:
            - |
              echo "INFO  orders app started"
              i=1
              while [ $i -le 20 ]; do
                echo "INFO  order $i saved"
                i=$((i+1))
                sleep 1
              done
              echo "ERROR cannot connect to database orders-db:5432"
              exit 1
        - name: helper
          image: busybox:1.37
          command: ["sh", "-c"]
          args:
            - |
              while true; do
                echo "INFO  helper: metrics sent"
                sleep 5
              done
```

```bash
kubectl create namespace log-lab
kubectl apply -f orders.yaml -n log-lab
kubectl get pods -n log-lab
```

Copy the name of one Pod, and use it in place of `<pod>` below.

### 2. Read the log

Do this in the first 20 seconds, or right after a restart:

```bash
kubectl logs <pod> -n log-lab --tail=3
```

```text
Defaulted container "app" out of: app, helper
INFO  order 11 saved
INFO  order 12 saved
INFO  order 13 saved
```

Everything looks fine. There's no error, and you see that there's a second container.

### 3. See that it restarts

Wait a minute, then look again:

```bash
kubectl get pods -n log-lab
```

`RESTARTS` is higher than 0. So the app crashed, and the current log began again.

### 4. Read the log from before the crash

```bash
kubectl logs <pod> -n log-lab -c app --previous --tail=3
```

```text
INFO  order 19 saved
INFO  order 20 saved
ERROR cannot connect to database orders-db:5432
```

**There's the reason.** The app can't reach the database `orders-db` on port 5432.

### 5. Is it only this Pod?

```bash
kubectl logs -l app=orders -n log-lab -c app --prefix --previous --tail=1
```

```text
[pod/orders-54d8cbc8b7-sj2k2/app] ERROR cannot connect to database orders-db:5432
[pod/orders-54d8cbc8b7-x5r5v/app] ERROR cannot connect to database orders-db:5432
```

Both Pods have the same error, so the problem is the database or the network, not one Pod. If you get an error here, one of the Pods hasn't restarted yet. Wait a little and try again.

### 6. Save it for the team

```bash
kubectl logs <pod> -n log-lab -c app --previous > orders-crash.txt
```

### 7. Clean up

```bash
kubectl delete namespace log-lab
```

In real life, you'd now check the database, its Service and its address. For the restarts themselves, see [CrashLoopBackOff](../production-issues/crashloopbackoff.md).

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                      POD LOGS: FROM PROBLEM TO ERROR LINE
================================================================================

[ 1. IS THERE A LOG? ]
======================
Purpose: Look at the Pod first.

  THE APP HAS A PROBLEM
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Check the Pod                                                             │
│    - kubectl get pods -n <namespace>                                         │
│      Pending, ContainerCreating : no log yet. Read the events                │
│      Running, RESTARTS 0        : read the current log                       │
│      RESTARTS above 0           : read the previous log                      │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. READ THE RIGHT LOG ]
=========================
Purpose: Choose the command.

  THE CONTAINER HAS STARTED
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Current Log                                                               │
│    - kubectl logs <pod> --tail=100                                           │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Log From Before the Crash                                                 │
│    - kubectl logs <pod> --previous                                           │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. More Than One Container                                                   │
│    - kubectl logs <pod> -c <container>                                       │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 4. All Pods of the App                                                       │
│    - kubectl logs -l app=<name> --prefix --tail=100                          │
└──────────────────────────────────────────────────────────────────────────────┘


[ 3. FIND THE LINE ]
====================
Purpose: Make the log shorter.

  TOO MANY LINES
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. By Time                                                                   │
│    - kubectl logs <pod> --since=10m --timestamps                             │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. By Word                                                                   │
│    - kubectl logs <pod> | grep -i error                                      │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Read the First Error                                                      │
│    - Later errors are often only a result of it.                             │
└──────────────────────────────────────────────────────────────────────────────┘


[ 4. KEEP IT ]
==============
Purpose: Logs disappear with the Pod.

  YOU FOUND THE ERROR
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Save It                                                                   │
│    - kubectl logs <pod> --previous > previous-logs.txt                       │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Then Fix the Cause                                                        │
│    - Restart or delete the Pod only after you've saved the log.              │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

## Check yourself

<details><summary>1. A Pod shows <code>RESTARTS 4</code>, and its log looks normal. What do you do?</summary>

Read the log from before the restart: <code>kubectl logs &lt;pod&gt; --previous</code>.
</details>

<details><summary>2. A Deployment has 5 Pods. How many of them does <code>kubectl logs deployment/orders</code> read?</summary>

One. Use <code>--all-pods</code>, or a label with <code>-l</code>.
</details>

<details><summary>3. A Pod is <code>Pending</code>. Why is there no log?</summary>

The container hasn't started, so the app has written nothing. Read the events with <code>kubectl describe pod</code>.
</details>

## Remember this

- Crashed? **`--previous`**
- Live? **`-f`**
- Too much? **`--tail`** or **`--since`**
- `deployment/<name>` reads **one** Pod. `-l` reads all, but only **10 lines** each.
- Save the logs **before** you delete the Pod.

## Read more

- [Logging in Kubernetes](https://kubernetes.io/docs/concepts/cluster-administration/logging/)
- [kubectl logs](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/)
- [Pod lifecycle](../concepts/pod-lifecycle.md)
