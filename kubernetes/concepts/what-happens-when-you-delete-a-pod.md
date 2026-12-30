# What happens when you delete a Pod?

`Kubernetes` · `OpenShift` · `Concept` · `Beginner`

You delete a Pod, and a few seconds later there's a new one. Nobody started it. Kubernetes did, because you had told it how many Pods you want.

This is called **self-healing**. This page shows what happens step by step, why some Pods come back and others don't, and how to remove an app for good. It works the same in Kubernetes and OpenShift.

![Animated: one of three Pods is deleted. It stops getting traffic, the ReplicaSet creates a new Pod at once, a node is chosen, the new Pod starts, becomes Ready and gets traffic](../../images/pod-delete-animated.svg)

*The picture moves by itself. All steps are listed at the bottom. Watch the number of working Pods at the top.*

> The names `web-1` to `web-4` are made up to keep it simple. Real Pods have names like `web-6f94c599b5-kx76c`.

## New to this? Words to know first

If Kubernetes itself is new to you, read [Start here](../../start-here.md) first.

| Word | Meaning |
|---|---|
| **Deployment** | Says what you want: which app, and how many Pods |
| **ReplicaSet** | Counts the Pods, and creates or removes some until the number is right |
| **Replica** | One of several equal Pods |
| **Scheduler** | Chooses a node for each new Pod |
| **Kubelet** | The program on every node that starts and stops containers |
| **Controller** | A program that compares what you want with what exists, and corrects it |

## The main idea: wanted and found

You don't tell Kubernetes "start a Pod". You tell it **"I want 3 Pods"**. A controller then compares two numbers, again and again:

```text
Wanted: 3      Found: 3      →  nothing to do
Wanted: 3      Found: 2      →  create one
Wanted: 3      Found: 4      →  remove one
```

When you delete a Pod, you change only the second number. The first is still 3, so Kubernetes creates a new Pod.

The wanted number is called the **desired state**. Making both numbers equal is called **reconciling**.

## Step by step

| Step | What happens | Who does it |
|---|---|---|
| 1 | You run `kubectl delete pod`. The Pod shows `Terminating` | API server |
| 2 | The Pod gets no new traffic | Service |
| 3 | The ReplicaSet counts one Pod too few, and creates a new one | ReplicaSet |
| 4 | A node is chosen for the new Pod | Scheduler |
| 5 | The image is downloaded if needed, and the container starts | Kubelet |
| 6 | The readiness probe succeeds, and the new Pod gets traffic | Kubelet and Service |

**Steps 2 and 3 happen at the same time.** The ReplicaSet doesn't wait until the old Pod is gone. For a short time you can see four Pods:

```text
NAME                   READY   STATUS        RESTARTS   AGE
web-6f94c599b5-79ksl   1/1     Running       0          19s
web-6f94c599b5-f2k99   1/1     Terminating   0          19s
web-6f94c599b5-kx76c   0/1     Pending       0          4s
web-6f94c599b5-lk9bm   1/1     Running       0          19s
```

### What happens inside the old Pod?

1. The app gets the signal **SIGTERM**: "please stop".
2. It has **30 seconds** to finish its open requests.
3. If it still runs after that, it's stopped by force (**SIGKILL**).

### The new Pod is not the old one

| | Old Pod | New Pod |
|---|---|---|
| **Name and IP address** | `...-f2k99`, `10.244.1.18` | New ones |
| **Node** | worker-3 | Maybe another one |
| **Logs** | Deleted | Starts with an empty log |
| **Files inside the container** | Deleted | Starts fresh from the image |
| **Data on a PersistentVolume** | Kept | Can use it again |
| **Restarts** | | Starts at 0 |

**Deleting isn't restarting.** In a restart, the container starts again in the **same** Pod. Here you get a **new** Pod.

## Which Pods come back?

It depends on who created the Pod:

![Diagram: Deployment, StatefulSet, DaemonSet and Job replace a deleted Pod in different ways. A Pod by itself is not replaced](../../images/pod-delete-controllers.svg)

| Created by | What happens after the delete | When | Used for |
|---|---|---|---|
| **Deployment** | A new Pod with a new name | At once | Web apps, APIs |
| **StatefulSet** | A new Pod with the **same name**, such as `db-0`, and the same storage | When the old Pod is completely gone | Databases |
| **DaemonSet** | A new Pod on the **same node** | When the old Pod is completely gone | Log and monitoring agents |
| **Job** | A new Pod that starts the task again, if it isn't finished | After a short wait | One-time tasks |
| **Nobody**: a Pod by itself | Nothing. It's gone | | Quick tests |

**Why does a StatefulSet wait?** Two Pods with the same name could write to the same data at the same time, and damage it.

To see who created a Pod:

```bash
kubectl describe pod <pod> | grep 'Controlled By'
```

```text
Controlled By:  ReplicaSet/web-6f94c599b5
```

No such line? Then nobody will replace the Pod.

## Basic syntax

### Say how many Pods you want

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
```

This is only the first part of a Deployment. The complete file is in [Try it yourself](#try-it-yourself).

| Line | What it means |
|---|---|
| `kind: Deployment` | Kubernetes looks after these Pods for you |
| `name: web` | The name of the Deployment |
| `replicas: 3` | **The wanted number.** Kubernetes always goes back to it |

### Delete a Pod

```text
kubectl  delete  pod      web-6f94c599b5-f2k99  -n shop
         |       |        |                     |
         action  object   name of the Pod       namespace
                 type
```

### The same in Kubernetes and OpenShift

| I want to | Kubernetes | OpenShift |
|---|---|---|
| See the Deployments | `kubectl get deployments` | `oc get deployments` |
| See the ReplicaSets | `kubectl get replicasets` | `oc get replicasets` |
| See the Pods | `kubectl get pods` | `oc get pods` |
| Watch the Pods change | `kubectl get pods -w` | `oc get pods -w` |
| Delete a Pod | `kubectl delete pod <pod>` | `oc delete pod <pod>` |
| Change the number of Pods | `kubectl scale deployment <name> --replicas=5` | `oc scale deployment <name> --replicas=5` |

## I want it gone. What do I delete?

Deleting Pods doesn't remove an app, because they come back. Delete what's **above** them:

![Diagram: a deleted Pod or ReplicaSet comes back. Scaling to 0 keeps the Pods away. Deleting the Deployment removes everything](../../images/pod-delete-levels.svg)

```bash
kubectl scale deployment <name> --replicas=0     # stop it, but keep the Deployment
kubectl delete deployment <name>                 # remove it with all its Pods
```

**Does the Deployment come back too?** Then something above it manages it, such as a GitOps tool (Argo CD, OpenShift GitOps) or an Operator. Change it there.

## Does it hurt my users?

| Situation | Users see |
|---|---|
| 3 replicas, one deleted | Usually nothing. The other two do the work |
| 1 replica, and it's deleted | A short break, until the new Pod is Ready |
| The app ignores SIGTERM | Some requests may fail |
| No readiness probe | Requests may reach the new Pod too early, and fail |

**So for an important app:** use at least 2 replicas, add a readiness probe, and let the app stop cleanly.

**A PodDisruptionBudget doesn't stop `kubectl delete pod`.** It protects Pods when a node is emptied, not when somebody deletes a Pod directly.

## What self-healing can't do

| Problem | Why it doesn't help |
|---|---|
| A bug or a wrong setting | The new Pod has the same bug. You see [CrashLoopBackOff](../production-issues/crashloopbackoff.md) |
| The image can't be downloaded | The new Pod can't start either. See [ErrImagePull](../production-issues/errimagepull.md) |
| No node has room | The new Pod stays [Pending](../production-issues/pod-stuck-in-pending.md) |
| The storage is broken | The new Pod needs the same storage |
| The data was deleted | Kubernetes doesn't make backups |

**Deleting a Pod can hide a problem.** It may work again for an hour, but the cause is still there, and the logs are gone. [Save the logs](../how-to/read-pod-logs.md) first.

### Better than deleting Pods

To start all Pods of an app again without a break, use:

```bash
kubectl rollout restart deployment/<name>
```

It replaces them a few at a time, and waits until the new ones are Ready.

## Try it yourself

Use a practice cluster, never one at work. In OpenShift, use `oc` in place of `kubectl`.

### 1. Create three Pods

Save this as `web.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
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
          readinessProbe:
            httpGet:
              path: /
              port: 8080
            periodSeconds: 5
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
kubectl create namespace heal-lab
kubectl apply -f web.yaml -n heal-lab
kubectl rollout status deployment/web -n heal-lab
kubectl get deployments,replicasets,pods -n heal-lab
```

You see one Deployment, one ReplicaSet and three Pods.

### 2. Watch in a second terminal

```bash
kubectl get pods -n heal-lab -w
```

### 3. Delete a Pod

In the first terminal, use the name of one of your Pods:

```bash
kubectl delete pod <pod> -n heal-lab
```

In the second terminal, one Pod goes to `Terminating`. A new one goes from `Pending` to `ContainerCreating` and `Running`. The order of the lines can be different each time.

### 4. See who did it

```bash
kubectl describe replicaset -n heal-lab -l app=web | grep SuccessfulCreate
```

```text
Normal  SuccessfulCreate  37s   replicaset-controller  Created pod: web-6f94c599b5-lk9bm
Normal  SuccessfulCreate  37s   replicaset-controller  Created pod: web-6f94c599b5-f2k99
Normal  SuccessfulCreate  37s   replicaset-controller  Created pod: web-6f94c599b5-79ksl
Normal  SuccessfulCreate  22s   replicaset-controller  Created pod: web-6f94c599b5-kx76c
```

The first three are from the start. The last one is the replacement, and the **ReplicaSet** created it.

### 5. Delete a Pod that nobody looks after

```bash
kubectl run alone --image=nginxinc/nginx-unprivileged:1.28 -n heal-lab
kubectl delete pod alone -n heal-lab
kubectl get pods -n heal-lab
```

`alone` doesn't come back. The three `web` Pods are still there.

### 6. Stop the app

```bash
kubectl scale deployment web --replicas=0 -n heal-lab
kubectl get pods -n heal-lab
```

Now the wanted number is 0, so no new Pod is created.

### 7. Clean up

```bash
kubectl delete namespace heal-lab
```

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                    DELETE A POD: FROM DELETE TO REPLACEMENT
================================================================================

[ 1. THE OLD POD STOPS ]
========================
Purpose: No new traffic, then the end.

  YOU DELETE A POD
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Terminating                                                               │
│    - kubectl delete pod <pod>                                                │
│    - The Service sends it no new traffic.                                    │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. The App Stops                                                             │
│    - It has 30 seconds. Then it's stopped by force.                          │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. THE NEW POD STARTS ]
=========================
Purpose: At the same time as section 1.

  WANTED 3, FOUND 2
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. ReplicaSet                                                                │
│    - Creates a new Pod with a new name.                                      │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Scheduler                                                                 │
│    - Chooses a node.                                                         │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Kubelet                                                                   │
│    - Downloads the image if needed, and starts the container.                │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 4. Readiness Probe                                                           │
│    - Succeeds: the Service sends traffic. Wanted 3, found 3.                 │
└──────────────────────────────────────────────────────────────────────────────┘


[ 3. WILL IT COME BACK? ]
=========================
Purpose: It depends on who created it.

  A POD WAS DELETED
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Look at "Controlled By"                                                   │
│      ReplicaSet (Deployment) : new Pod, new name, at once                    │
│      StatefulSet             : same name, after the old one is gone          │
│      DaemonSet               : same node, after the old one is gone          │
│      Job                     : new Pod, if the task isn't finished           │
│      Nothing                 : it's gone                                     │
└──────────────────────────────────────────────────────────────────────────────┘


[ 4. REMOVE THE APP ]
=====================
Purpose: Delete what's above the Pods.

  THE PODS KEEP COMING BACK
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Stop It                                                                   │
│    - kubectl scale deployment <name> --replicas=0                            │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Remove It                                                                 │
│    - kubectl delete deployment <name>                                        │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

## Check yourself

<details><summary>1. You delete all three Pods of a Deployment. Is the app gone?</summary>

No. The Deployment still wants 3 Pods, so three new ones are created. There's a short break until they're Ready. To remove the app, delete the Deployment.
</details>

<details><summary>2. You delete <code>db-0</code> of a StatefulSet. What is the name of the new Pod?</summary>

<code>db-0</code> again. A StatefulSet keeps the names, and waits until the old Pod is gone.
</details>

<details><summary>3. A Pod crashes because of a wrong password. Does deleting it help?</summary>

No. The new Pod gets the same wrong password. Correct the Secret or the setting first.
</details>

## Remember this

- You say **how many**. Kubernetes keeps that number.
- A deleted Pod is **replaced**, not restarted: new name, new IP address, empty log.
- A Pod **by itself** doesn't come back.
- To remove an app, delete the **Deployment**, not the Pods.
- Self-healing replaces Pods. It doesn't fix bugs.

## Read more

- [Self-healing](https://kubernetes.io/docs/concepts/architecture/self-healing/)
- [ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
- [Pod lifecycle](pod-lifecycle.md)
- [Labels and selectors](labels-and-selectors.md)
