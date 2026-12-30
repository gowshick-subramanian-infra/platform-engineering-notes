# Rolling update failure: a new version takes the app down

`Kubernetes` · `Production issue` · `Beginner`

A new version is released with a rolling update. A few minutes later, users get **HTTP 503**.

A rolling update should prevent exactly this. This page explains how it works, why it can still fail, how to get back quickly, and how to stop it happening again.

![Animated: six steps side by side. A broken version is released with two settings. With maxUnavailable 0 the old Pods stay and users see no error. With 100 percent all old Pods are deleted and users get 503 until the rollback](../../images/rollout-failure-animated.svg)

*All six steps are in one picture, so you don't have to wait. Compare the two rows: it's the same broken version.*

> The payment service in this example is made up, but the problem is a common one.

## New to this? Words to know first

If Kubernetes itself is new to you, read [Start here](../../start-here.md) first.

| Word | Meaning |
|---|---|
| **Deployment** | What you want: which version, and how many Pods |
| **ReplicaSet** | Keeps the right number of Pods of **one** version. Each version has its own |
| **Rolling update** | Replaces the Pods a few at a time |
| **Rollback** | Going back to the version before |
| **Readiness probe** | A check that decides if a Pod may get traffic |
| **maxSurge** | How many **extra** Pods may exist during the update |
| **maxUnavailable** | How many Pods may be **missing** during the update |

![Diagram: a Deployment owns one ReplicaSet per version. Each ReplicaSet owns its Pods. The Service sends traffic to Ready Pods of both versions](../../images/rollout-parts.svg)

During an update, the Pods of both versions run side by side. The Service sends traffic to every Pod that's Ready, whatever its version.

## How a rolling update should work

![Animated: with maxSurge 1 and maxUnavailable 0, one new Pod starts, becomes Ready, and only then an old Pod is removed, until all three Pods run version 2](../../images/rollout-good-animated.svg)

*Follow the red Pod until it turns green.*

1. Kubernetes starts one new Pod.
2. It waits until the **readiness probe** succeeds.
3. Only then it removes one old Pod.
4. It repeats this until all Pods run the new version.

## Basic syntax

### The settings in YAML

They're in the Deployment, under `strategy`:

```yaml
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
```

| Line | What it means |
|---|---|
| `replicas: 3` | You want three Pods |
| `strategy:` | How to replace old Pods with new ones |
| `type: RollingUpdate` | A few at a time. This is the default. The other type is `Recreate` |
| `maxSurge: 1` | One extra Pod is allowed, so at most 4 during the update |
| `maxUnavailable: 0` | No Pod may be missing, so at least 3 always work |

Both settings accept a number, such as `1`, or a percentage of the replicas, such as `25%`.

### The rollout commands

```text
kubectl  rollout  status      deployment/payment  -n production
         |        |           |                   |
         group    what to do  type/name           namespace
```

| Command | What it does |
|---|---|
| `kubectl set image deployment/payment payment=<new-image>` | Releases a new image. The first `payment` is the Deployment, the second is the container |
| `kubectl rollout status deployment/payment` | Shows the progress, and waits until it's done |
| `kubectl rollout history deployment/payment` | Lists the versions you can go back to |
| `kubectl rollout undo deployment/payment` | Goes back to the version before |
| `kubectl rollout pause deployment/payment` | Stops the update for now |
| `kubectl rollout resume deployment/payment` | Continues it |

**What starts a rollout?** Any change to the Pod template, such as a new image, a new variable or a new label. Changing only `replicas` doesn't start one.

### maxSurge and maxUnavailable in numbers

The default for both is **25%**. Kubernetes rounds `maxSurge` up and `maxUnavailable` down.

| Replicas | Settings | Most Pods at once | Fewest working Pods |
|---|---|---|---|
| 3 | Default, 25% and 25% | 4 | 3 |
| 4 | Default, 25% and 25% | 5 | 3 |
| 3 | `maxSurge: 1`, `maxUnavailable: 0` | 4 | 3 |
| 3 | `maxSurge: 1`, `maxUnavailable: 100%` | 4 | **0** |

They can't both be 0, because then nothing could be replaced.

## So how can it fail?

**With the default settings and a good readiness probe, a broken version doesn't take the app down.** The first new Pod never becomes Ready, so the update stops there, and the old Pods stay.

If users do see errors, one of these protections was missing:

| What was wrong | What happens | Users see |
|---|---|---|
| `maxUnavailable` is too high, such as `100%` | Old Pods are deleted before the new ones are Ready | 503 |
| **No readiness probe** | Kubernetes counts a new Pod as Ready as soon as it runs, and removes the old ones | 502 or 503 |
| The probe checks too little, for example only that the port is open | A broken app looks healthy | Errors from the app |
| The strategy is `Recreate` | All old Pods stop first | 503 until the new ones are Ready |
| Too few Pods for the traffic | The Pods that are left are overloaded | Slow pages, 503 |
| The new version changed the database | The old Pods stop working too | Errors from both versions |
| Pods stop too quickly | Open requests are cut off | Short 502 errors |

**Kubernetes doesn't go back by itself.** When an update is stuck, it only reports it. You, or a tool, must start the rollback.

## How to troubleshoot

### 1. Are users affected right now?

```bash
kubectl get deployment payment -n production
```

| `READY` | It means | Do this |
|---|---|---|
| `0/3`, or fewer than you need | Users are affected | **Go back first** (step 5), then look for the cause |
| `3/3`, but `UP-TO-DATE` is 1 | The update is stuck, and the old Pods still work | You have time. Go on with step 2 |

### 2. What is the rollout doing?

```bash
kubectl rollout status deployment/payment -n production --timeout=30s
kubectl get replicaset -n production -l app=payment
```

```text
NAME                 DESIRED   CURRENT   READY
payment-754dcdf646   0         0         0        <- old version, all gone
payment-76f855867    3         3         0        <- new version, none Ready
```

This is the picture of the incident: the old ReplicaSet is at 0, and the new one has no Ready Pod.

### 3. Why aren't the new Pods Ready?

```bash
kubectl get pods -n production -l app=payment
kubectl describe pod <new-pod> -n production       # read the events at the bottom
kubectl logs <new-pod> -n production
```

| What you see | Go to |
|---|---|
| `Readiness probe failed` | Check the path and port of the probe, then the log |
| `CrashLoopBackOff` | [CrashLoopBackOff](crashloopbackoff.md) |
| `ImagePullBackOff` | [ErrImagePull](errimagepull.md) |
| `Pending` | [Pod stuck in Pending](pod-stuck-in-pending.md) |

### 4. Does the Service have Pods?

```bash
kubectl describe service payment -n production | grep Endpoints
```

An empty line means that no Pod is Ready. That's why users get 503. See [HTTP 503 and 502](http-503-and-502.md).

### 5. Go back

```bash
kubectl rollout history deployment/payment -n production
kubectl rollout undo deployment/payment -n production
kubectl rollout status deployment/payment -n production
```

To choose a certain version, add `--to-revision=<number>`.

**A rollback doesn't bring back everything.** It restores the Pod part of the Deployment only. ConfigMaps, Secrets, database changes and the update settings stay as they are.

**With GitOps, go back in Git.** Otherwise the tool releases the broken version again. If you use `kubectl apply`, also correct your YAML file.

## How to prevent it

This Deployment has all the protections:

```yaml
spec:
  replicas: 3
  minReadySeconds: 10              # stay Ready for 10 seconds before it counts
  progressDeadlineSeconds: 300     # report a stuck update after 5 minutes
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1                  # one extra Pod
      maxUnavailable: 0            # never fewer than 3
  template:
    spec:
      containers:
        - name: payment
          startupProbe:            # time to start: 30 x 5 = 150 seconds
            httpGet:
              path: /health
              port: 8080
            periodSeconds: 5
            failureThreshold: 30
          readinessProbe:          # may it get traffic?
            httpGet:
              path: /health
              port: 8080
            periodSeconds: 5
          lifecycle:
            preStop:
              sleep:
                seconds: 10        # finish open requests before stopping
```

This shows only the parts that matter here. `preStop.sleep` is on by default since Kubernetes 1.30.

**Also:**

- [ ] The readiness probe checks that the app can really do its work
- [ ] The pipeline runs `kubectl rollout status` and stops if it fails
- [ ] There's room in the cluster for the extra Pod
- [ ] Database changes work with the old **and** the new version
- [ ] There's an alert for stuck rollouts and for 5xx errors
- [ ] The team has practised a rollback

**A PodDisruptionBudget doesn't help here.** It protects Pods when a node is emptied, not during a rolling update.

## Four ways to release

![Diagram: Recreate, rolling update, blue-green and canary compared by how they replace Pods, whether there is a break, and what they are good for](../../images/deployment-strategies.svg)

| Strategy | How it works | Break | Extra Pods | Built in? |
|---|---|---|---|---|
| **Recreate** | Stops all old Pods, then starts the new ones | Yes | None | Yes |
| **Rolling update** | Replaces the Pods a few at a time | None, if set well | A few | Yes, the default |
| **Blue-green** | Runs both versions, then switches the Service | Almost none | Double | No, you do the switch |
| **Canary** | Sends a small part of the traffic to the new version first | None | A few | No, use a traffic tool |

**A 5% canary needs more than Pods.** A Service shares traffic roughly equally between Pods. With 3 old Pods and 1 new one, the new version gets about 25%, not 5%. For exact numbers, use the Gateway API, a service mesh, or a tool such as Argo Rollouts or Flagger.

## Check yourself

<details><summary>1. A Deployment has 3 replicas and default settings. The new version never becomes Ready. How many old Pods are left?</summary>

All three. 25% of 3 is 0.75, and Kubernetes rounds `maxUnavailable` down to 0.
</details>

<details><summary>2. The app has no readiness probe, and the new version starts but doesn't answer. What happens?</summary>

Kubernetes counts the new Pods as Ready and removes all the old ones. The rollout is reported as successful, and users get errors.
</details>

<details><summary>3. You ran <code>rollout undo</code>, but the app still fails. Name one possible cause.</summary>

Something that a rollback doesn't restore: a changed ConfigMap or Secret, or a database change.
</details>

## Remember this

- The **readiness probe** tells Kubernetes if a new Pod is good. Without it, a rolling update is blind.
- **maxUnavailable** decides how many Pods a bad version can take away.
- Users affected? **Go back first.** Look for the cause afterwards.
- A successful rollout doesn't always mean a healthy app.

## Read more

- [Update a Deployment without downtime](https://kubernetes.io/docs/tasks/run-application/update-deployment-rolling/)
- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Startup, liveness and readiness probes](../../openshift/concepts/health-probes.md)

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                    ROLLING UPDATE: FROM RELEASE TO RECOVERY
================================================================================

[ 1. HOW IT SHOULD WORK ]
=========================
Purpose: Replace the Pods without a break.

  YOU RELEASE VERSION 2
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. A New Pod Starts                                                          │
│    - maxSurge says how many extra Pods may exist.                            │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Readiness Probe                                                           │
│      Succeeds : one old Pod is removed. Repeat for the next Pod.             │
│      Fails    : the update stops here. The old Pods stay.                    │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. All Pods Are New                                                          │
│    - The old ReplicaSet stays at 0, ready for a rollback.                    │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. USERS SEE ERRORS ]
=======================
Purpose: Find out how bad it is.

  HTTP 503 AFTER A RELEASE
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Check the Deployment                                                      │
│    - kubectl get deployment payment -n production                            │
│      READY is 0 or too low : go to section 3 at once                         │
│      READY is fine         : the update is only stuck. Find the cause        │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Check the ReplicaSets                                                     │
│    - kubectl get replicaset -n production -l app=payment                     │
│    - Old at 0, and new with no Ready Pod: this is the incident.              │
└──────────────────────────────────────────────────────────────────────────────┘


[ 3. GO BACK ]
==============
Purpose: Help the users first.

  THE APP IS DOWN
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Roll Back                                                                 │
│    - kubectl rollout undo deployment/payment -n production                   │
│    - With GitOps, go back in Git.                                            │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Check                                                                     │
│    - kubectl rollout status deployment/payment -n production                 │
│    - Still broken? Look at ConfigMaps, Secrets and the database.             │
└──────────────────────────────────────────────────────────────────────────────┘


[ 4. FIND THE CAUSE, AND PREVENT IT ]
=====================================
Purpose: Make the next release safe.

  USERS ARE FINE AGAIN
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Why Weren't the New Pods Ready?                                           │
│    - kubectl describe pod <new-pod> -n production                            │
│    - kubectl logs <new-pod> -n production                                    │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Why Were the Old Pods Removed?                                            │
│      maxUnavailable too high : set it to 0                                   │
│      No readiness probe      : add one                                       │
│      Strategy is Recreate    : use RollingUpdate                             │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Release Again                                                             │
│    - The pipeline runs kubectl rollout status, and stops if it fails.        │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

## Real-time example: a payment service goes down on a Friday evening

### What happened

| Time | Event |
|---|---|
| 18:00 | Version 2 of the payment service is released |
| 18:01 | All old Pods are gone. No new Pod is Ready. Customers get 503 |
| 18:03 | The alert for 5xx errors reaches the on-call engineer |
| 18:05 | `kubectl get replicaset` shows: old version 0, new version 3, none Ready |
| 18:06 | `kubectl rollout undo` |
| 18:07 | Version 1 is back. Payments work again |
| 18:30 | Cause found: a readiness probe with a wrong path, and `maxUnavailable: 100%` |

Somebody had set `maxUnavailable: 100%` months ago to make releases faster. Nobody noticed, until a broken version came. The company and the times are made up, but you can cause the same incident yourself.

**Use a practice cluster, never one at work.**

### 1. Start version 1

Save this as `payment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment
spec:
  replicas: 3
  progressDeadlineSeconds: 60
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 100%          # the hidden problem
  selector:
    matchLabels:
      app: payment
  template:
    metadata:
      labels:
        app: payment
    spec:
      containers:
        - name: payment
          image: nginxinc/nginx-unprivileged:1.27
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
  name: payment
spec:
  selector:
    app: payment
  ports:
    - port: 80
      targetPort: 8080
```

```bash
kubectl create namespace bank-lab
kubectl apply -f payment.yaml -n bank-lab
kubectl rollout status deployment/payment -n bank-lab
```

### 2. Release the broken version 2

It has a newer image, and a readiness probe with a path that doesn't exist:

```bash
kubectl patch deployment payment -n bank-lab -p '{"spec":{"template":{"spec":{"containers":[
  {"name":"payment","image":"nginxinc/nginx-unprivileged:1.28","readinessProbe":{"httpGet":{"path":"/health"}}}]}}}}'
```

### 3. Look at the damage

```bash
kubectl get deployment payment -n bank-lab
kubectl get replicaset -n bank-lab
kubectl describe service payment -n bank-lab | grep Endpoints
```

```text
NAME      READY   UP-TO-DATE   AVAILABLE
payment   0/3     3            0

NAME                 DESIRED   CURRENT   READY
payment-754dcdf646   0         0         0
payment-76f855867    3         3         0

Endpoints:
```

No Pod is Ready, and the Service is empty. Behind an Ingress, your users would see 503 now.

### 4. Find the cause

```bash
kubectl describe pod -n bank-lab -l app=payment | grep -i readiness
kubectl rollout status deployment/payment -n bank-lab
```

The event says `Readiness probe failed: HTTP probe failed with statuscode: 404`. The path `/health` doesn't exist in this app.

After a minute, the second command ends with:

```text
error: deployment "payment" exceeded its progress deadline
```

### 5. Go back

```bash
kubectl rollout undo deployment/payment -n bank-lab
kubectl rollout status deployment/payment -n bank-lab
kubectl get deployment payment -n bank-lab            # 3/3 again
```

### 6. Correct the setting, and try the same broken version again

`rollout undo` didn't change `maxUnavailable`, so the next bad version would do the same damage. Correct it:

```bash
kubectl patch deployment payment -n bank-lab \
  -p '{"spec":{"strategy":{"rollingUpdate":{"maxSurge":1,"maxUnavailable":0}}}}'
```

Now run the `patch` command from step 2 again, and look:

```bash
kubectl get deployment payment -n bank-lab
kubectl get replicaset -n bank-lab
```

```text
NAME      READY   UP-TO-DATE   AVAILABLE
payment   3/3     1            3

NAME                 DESIRED   CURRENT   READY
payment-754dcdf646   3         3         3
payment-76f855867    1         1         0
```

**The same broken version, and no customer notices.** All three old Pods still work. Only one new Pod is waiting.

### 7. Clean up

```bash
kubectl delete namespace bank-lab
```

### What the team changed afterwards

1. `maxUnavailable: 0` in every production Deployment
2. The pipeline checks `kubectl rollout status`, and goes back if it fails
3. Developers and platform team agree on the health path before a release
4. Every Deployment is checked for a readiness probe
