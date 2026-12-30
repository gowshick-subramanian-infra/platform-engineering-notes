# What happens after `kubectl apply`? A food delivery story

`Kubernetes` · `Concept` · `Beginner`

Have you ever ordered food from an app? You tap a button, and the food comes to your door. You don't see the kitchen or the rider, but they do all the work.

Kubernetes is similar. You type one command, `kubectl apply`, and your app starts running. This page shows who does the work in between.

![Animated: a map with numbers. An order for three Pods goes from you to the API server and etcd, the controller manager creates the Pods, the scheduler picks nodes and the kubelets start them. Then one Pod is deleted and replaced](../../images/deployment-flow-animated.svg)

*All eight steps are in one picture, so you don't have to wait. Find the numbers 1 to 5 on the map, and read the lines below.*

## New to Kubernetes? Six words first

| Word | Meaning |
|---|---|
| **Container** | An app packed with everything it needs to run |
| **Pod** | The smallest thing Kubernetes runs. It usually holds one container |
| **Node** | A computer in the cluster that runs Pods |
| **Cluster** | A group of nodes managed together |
| **Control plane** | The part that makes the decisions |
| **Deployment** | Your request: "keep this many copies of this app running" |

## The order

This is what you hand over. Save it as `nginx.yaml`. New to this format? See [how to read YAML](../../start-here.md#how-to-read-yaml).

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  labels:
    app: nginx
spec:
  replicas: 3              # how many copies: "3 burgers"
  selector:
    matchLabels:
      app: nginx
  template:                # what each copy looks like
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
```

Then you place the order:

```bash
kubectl apply -f nginx.yaml
```

## The five steps

### 1. You place the order → API server

**Food:** you order three burgers in the app.

**Kubernetes:** `kubectl` sends your file to the **API server**, the front door of the cluster. It checks who you are, whether you're allowed to do this, and whether the file is valid. A mistake in the file is caught here.

### 2. The order is saved → etcd

**Food:** the order is saved, so nobody has to remember it.

**Kubernetes:** the API server saves your request in **etcd**, the cluster's database. Nothing is running yet. Kubernetes has only written down what you want.

### 3. The kitchen makes it → controller manager

**Food:** the kitchen sees an order for three burgers and makes three.

**Kubernetes:** the **controller manager** compares what you want (3) with what exists (0), and creates three Pods. For now they're only records with no node, so their status is `Pending`.

### 4. A rider is chosen → scheduler

**Food:** the app picks a rider who is free and nearby.

**Kubernetes:** the **scheduler** finds a suitable node for each Pod. It checks things like free CPU and memory, then writes down its choice. It doesn't start anything itself.

### 5. The food arrives → kubelet

**Food:** the rider brings the food to your door.

**Kubernetes:** every node has a helper called the **kubelet**. It sees that a Pod has been given to its node, and asks the **container runtime** to download the image and start the container. The Pod is now `Running`.

## The most important idea

**Everything goes through the API server.** Here is the same flow as a still picture. Look at where the arrows point:

![Five steps from a food order matched to Kubernetes, and a diagram where kubectl, the controller manager, the scheduler and the kubelets all contact the API server, which saves state in etcd](../../images/deployment-flow-food-delivery.png)

The controller manager doesn't send work to the scheduler, and the scheduler doesn't call the nodes. Each one watches the API server and does its own job when it sees something new. If one part stops for a minute, it catches up when it comes back.

## Where the story stops matching

- **The order is never finished.** After your food arrives, the restaurant is done. Kubernetes keeps checking. If a Pod is deleted or crashes, it's replaced or restarted, because you asked for three.
- **There's one extra step in the kitchen.** A Deployment creates a **ReplicaSet**, and the ReplicaSet creates the Pods. When you update the app, the old ReplicaSet is kept, which is how you can go back to the previous version.

## Try it yourself

You need a practice cluster, such as [this home lab](https://github.com/gowshick-subramanian-infra/cka-exam-preparation-notes/tree/main/08-home-lab).

**1. See what was created**

```bash
kubectl get deployment,replicaset,pods -l app=nginx -o wide
```

Look for one Deployment, one ReplicaSet and three Pods. The `NODE` column shows what the scheduler chose.

**2. See the steps in the events**

```bash
kubectl describe pod <pod>
```

Read the `Events` at the bottom. `Scheduled` is step 4. `Pulled`, `Created` and `Started` are step 5.

**3. Delete a Pod and watch it come back**

```bash
kubectl delete pod <pod>
kubectl get pods -l app=nginx
```

There are still three, and one has a new name.

**4. Clean up**

```bash
kubectl delete -f nginx.yaml
```

## Something stuck? Find the step

| What you see | Stuck at | Usual reason |
|---|---|---|
| `kubectl` gives an error | Step 1 | A mistake in the file, no permission, or the API server is down |
| No Pods at all | Step 3 | A quota is used up, or the controller manager is down |
| Pods stay `Pending` | Step 4 | No node has enough room, or the scheduler is down |
| `ImagePullBackOff` | Step 5 | The image name is wrong, or it needs a login |
| `CrashLoopBackOff` | After step 5 | The app starts and then stops. Check `kubectl logs <pod> --previous` |

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                        WHAT HAPPENS AFTER KUBECTL APPLY
================================================================================

[ 1. SAVE THE REQUEST ]
=======================
Purpose: Check what you asked for, and write it down.

  YOU RUN: kubectl apply -f nginx.yaml
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. API Server Checks the Request                                             │
│    - Who are you? Are you allowed? Is the file valid?                        │
│    - If not: you see an error, and nothing is saved.                         │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. etcd Saves It                                                             │
│    - The API server writes the Deployment to etcd, the cluster's database.   │
│    - Nothing is running yet.                                                 │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. CREATE AND PLACE THE PODS ]
================================
Purpose: Turn the request into Pods, and find a node for each one.

  THE DEPLOYMENT IS SAVED
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Controller Manager Creates the Pods                                       │
│    - Wanted: 3. Existing: 0. So it creates a ReplicaSet, which creates 3     │
│      Pods.                                                                   │
│    - The Pods have no node yet. Status: Pending.                             │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Scheduler Chooses a Node                                                  │
│    - Looks for a node with enough free CPU and memory.                       │
│    - Writes down its choice. It doesn't start anything.                      │
└──────────────────────────────────────────────────────────────────────────────┘


[ 3. START THE CONTAINERS ]
===========================
Purpose: Run the app on the chosen node.

  A POD HAS A NODE
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Kubelet Starts the Pod                                                    │
│    - The kubelet on that node sees the new Pod.                              │
│    - The container runtime downloads the image and starts the container.     │
│    - Status: Running.                                                        │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Kubernetes Keeps Checking                                                 │
│    - A Pod is deleted? The controller manager creates a new one.             │
│    - A container crashes? The kubelet restarts it.                           │
└──────────────────────────────────────────────────────────────────────────────┘


================================================================================
                                USEFUL COMMANDS
================================================================================

[ kubectl get deployment,replicaset,pods -l app=nginx -o wide ]
---------------------------------------------------------------
* Shows what was created, and on which node.

[ kubectl describe pod <pod> ]
------------------------------
* Shows each step in the events.

================================================================================
```

## Check yourself

<details><summary>1. Which part starts the container: the scheduler or the kubelet?</summary>

The kubelet, by asking the container runtime. The scheduler only chooses the node.
</details>

<details><summary>2. You delete one of three Pods. Who notices?</summary>

The controller manager. It sees two Pods where you asked for three, and creates one more.
</details>

<details><summary>3. Which part reads and writes etcd?</summary>

Only the API server. Everything else asks the API server.
</details>

## Remember this

You don't tell Kubernetes *how* to run your app. You say *what you want*, and it keeps working until that's true.

## Read more

- [Kubernetes components](https://kubernetes.io/docs/concepts/overview/components/)
- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [kubernetes-command-handbook](https://github.com/gowshick-subramanian-infra/kubernetes-command-handbook): everyday commands by topic
