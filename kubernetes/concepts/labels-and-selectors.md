# Labels and selectors

`Kubernetes` · `Concept` · `Beginner`

A **label** is a small tag on an object, such as `app=web`. A **selector** finds every object that has that tag.

Kubernetes uses this everywhere. A Service finds its Pods by their labels, and so does a Deployment. If a label is wrong, traffic goes to the wrong Pod, or to no Pod at all.

![Animated: six selectors are tried on the same four Pods, and the matching Pods turn green each time](../../images/labels-selectors-animated.svg)

*The picture moves by itself. All steps are listed at the bottom. It tries one selector after another on the same four Pods.*

> The shop in this example is made up, but the problem is a common one.

## New to this? Words to know first

If Kubernetes itself is new to you, read [Start here](../../start-here.md) first.

| Word | Meaning |
|---|---|
| **Label** | A tag on an object. It has a key and a value |
| **Selector** | A search for objects with certain labels |
| **Pod** | One running copy of the app |
| **Deployment** | Keeps the right number of Pods running |
| **Service** | A fixed name for a group of Pods. It sends traffic only to Ready ones |

A label has two parts, and you choose both:

```text
app = web
 |     |
key   value
```

## Why does Kubernetes need labels?

Pods don't live long. When one is replaced, the new Pod gets a **new name** and a **new IP address**:

```text
Yesterday:  web-58d7786f9d-5nkdh   10.244.1.17
Today:      web-58d7786f9d-zf7fq   10.244.1.23
```

So Kubernetes can't use a fixed list of names. The label stays the same, and that's how it finds the new Pod.

## How they work together

![Diagram: a Deployment and a Service both select app=web and tier=frontend. Three web Pods match. The api Pod has tier=backend and does not match](../../images/labels-overview.svg)

1. Three Pods have the labels `app=web` and `tier=frontend`.
2. The **Deployment** uses a selector to count its Pods. It keeps three of them running.
3. The **Service** uses a selector to know where to send the users' traffic.
4. The `api` Pod has `tier=backend`. One label is different, so it isn't selected.

When a Pod is replaced, the new one gets the same labels. The Service starts to use it as soon as it's Ready. You don't have to change anything.

## Basic syntax

You write labels in two places: in a **YAML file**, and in a **kubectl command**. The meaning is the same, but the sign is different:

| Where | Sign | Example |
|---|---|---|
| YAML file | `:` and a space | `app: web` |
| kubectl command | `=` without spaces | `app=web` |

### A label in YAML

```yaml
metadata:
  labels:
    <key>: <value>
```

A complete Pod with two labels:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-1
  labels:
    app: web
    tier: frontend
spec:
  containers:
    - name: web
      image: nginxinc/nginx-unprivileged:1.28
```

| Line | What it means |
|---|---|
| `kind: Pod` | The type of object you create |
| `metadata:` | Information **about** the object: its name and its labels |
| `name: web-1` | The name. Only one Pod in the namespace can have it |
| `labels:` | The list of labels starts here |
| `app: web` | First label: the key is `app`, the value is `web` |
| `tier: frontend` | Second label. Add one line for each label |
| `spec:` | What the object should do: here, which container to run |

**Three things beginners get wrong**

- **Spaces matter.** Each label must be further to the right than `labels:`, normally by two spaces. Never use tabs.
- **Leave a space after the colon.** `app: web` is right, `app:web` is wrong.
- **Put quotes around numbers, and around `true` and `false`.** Write `version: "2"`, because a label value must be text.

### A selector in YAML

```yaml
selector:
  <key>: <value>
```

It looks like a label, but it does the opposite: a label says **"I am web"**, and a selector says **"I'm looking for web"**.

### Labels in a command

```text
kubectl  get    pods    -l        app=web
         |      |       |         |
         action object  "search   the label you
                type    by label" are looking for
```

```text
kubectl  label  pod     web-1     team=payments
         |      |       |         |
         action object  name of   the label you
                type    the Pod   want to add
```

| You type | What happens |
|---|---|
| `team=payments` | Adds the label |
| `team=billing --overwrite` | Changes a label that already exists |
| `team-` | Removes the label. There's a minus at the end, and no value |

## Labels in a Deployment

A Deployment has labels in three places. Beginners often mix them up:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  labels:
    app: web                  # 1. label of the Deployment itself
spec:
  replicas: 3
  selector:
    matchLabels:              # 2. which Pods belong to this Deployment
      app: web
      tier: frontend
  template:
    metadata:
      labels:                 # 3. labels that every new Pod gets
        app: web
        tier: frontend
        env: prod
    spec:
      containers:
        - name: web
          image: nginxinc/nginx-unprivileged:1.28
          ports:
            - containerPort: 8080
```

| Place | Its question | What happens without it |
|---|---|---|
| **1** `metadata.labels` | How do I find this **Deployment**? | Nothing breaks. You just can't search for it |
| **2** `spec.selector` | Which Pods are mine? | The Deployment is rejected |
| **3** `template.metadata.labels` | Which labels does each new Pod get? | The Deployment is rejected |

The `template` is the pattern for the Pods. Kubernetes uses it each time it makes a new one.

**The rules**

- Everything in **2** must also be in **3**. If not, Kubernetes rejects the Deployment.
- **3** may have more labels than **2**, such as `env: prod` here.
- You can't change **2** later. You'd have to delete the Deployment and create it again.

The Service uses the same labels, but without `matchLabels`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:                   # must match the labels in 3
    app: web
    tier: frontend
  ports:
    - port: 80
      targetPort: 8080        # the port the container listens on
```

### All Pods of a Deployment have the same labels

They're all made from the same template. If you need a frontend and a backend, create **two Deployments**, each with its own `tier` label.

Between the Deployment and its Pods there's a ReplicaSet. It adds one more label, `pod-template-hash`, to keep old and new versions apart. Don't change that one.

## How to write a selector

| Selector | Finds objects where |
|---|---|
| `env=prod` | `env` is `prod` |
| `env!=prod` | `env` isn't `prod`, **or there's no `env` label** |
| `env in (prod,staging)` | `env` is one of these values |
| `env notin (dev)` | `env` isn't `dev`, **or there's no `env` label** |
| `tier` | The label `tier` exists, with any value |
| `!tier` | There's no label `tier` |
| `app=web,tier=frontend` | Both are true. A comma means **and** |

There's no "or" between two different labels. For several values of the same label, use `in`.

**Use single quotes** when a selector has a space, brackets or `!`:

```bash
kubectl get pods -l 'env in (prod,staging)'
kubectl get pods -l '!tier'
```

### The same in YAML

Deployments and most newer objects can use `matchExpressions`:

```yaml
selector:
  matchLabels:
    app: web
  matchExpressions:
    - key: env
      operator: In              # In, NotIn, Exists or DoesNotExist
      values: [prod, staging]
    - key: temporary
      operator: DoesNotExist
```

**A Service can't do this.** Its selector only knows "this key has this value".

## Commands you'll use

| I want to | Command |
|---|---|
| See all labels | `kubectl get pods --show-labels` |
| See some labels as columns | `kubectl get pods -L app,tier,env` |
| Find Pods by label | `kubectl get pods -l app=web` |
| Search all namespaces | `kubectl get pods -A -l app=web` |
| Read the last lines of the logs of a group | `kubectl logs -l app=web --prefix` |
| Add a label | `kubectl label pod <pod> team=payments` |
| Change a label | `kubectl label pod <pod> team=billing --overwrite` |
| Remove a label | `kubectl label pod <pod> team-` |
| Label a node | `kubectl label node <node> node-type=gpu` |

**Before you delete by label, look first.** Run `kubectl get` with the same selector, then `kubectl delete`.

A label you add to a Pod by hand is lost when the Pod is replaced. To keep it, add it to the Pod template of the Deployment. That starts a new rollout.

## Who uses labels?

![Diagram: Services, Deployments, NetworkPolicies, PodDisruptionBudgets, scheduling and kubectl all use labels. An HPA points to a Deployment by name](../../images/labels-who-uses-them.svg)

| Object | What it does with labels |
|---|---|
| **Service** | Sends traffic to the matching Pods that are Ready |
| **Deployment, ReplicaSet** | Counts the matching Pods, and adds or removes some |
| **NetworkPolicy** | Applies network rules to the matching Pods |
| **PodDisruptionBudget** | Keeps enough matching Pods up while nodes are emptied |
| **nodeSelector, node affinity** | Chooses nodes by the labels of the **node** |
| **HPA** | Has no selector of its own. It names a Deployment in `scaleTargetRef`, and uses that Deployment's selector to find the Pods |

**Example: only the frontend may talk to the backend**

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-from-frontend
spec:
  podSelector:                # the Pods this rule protects
    matchLabels:
      tier: backend
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:        # the Pods that may connect
            matchLabels:
              tier: frontend
      ports:
        - port: 8080
```

This needs a network plugin that supports NetworkPolicy.

**Example: run a Pod only on GPU nodes**

```yaml
spec:
  nodeSelector:
    node-type: gpu            # a label on the node, not on the Pod
```

## What happens when you change a label?

![Animated: a Pod gets another label, stops getting traffic and is replaced by a new Pod. When the label is changed back, the extra Pod is deleted](../../images/labels-relabel-animated.svg)

1. You change `tier=frontend` to `tier=debug` on one Pod.
2. The Service stops sending traffic to it.
3. The ReplicaSet sees only two matching Pods, and creates a new one.
4. The old Pod **keeps running**. Nothing manages it any more.

**This is useful in production.** You can take one bad Pod out of traffic and still read its logs or open a shell in it, while a new Pod does the work. Delete the old Pod when you're done, because nobody else will.

## Common mistakes

| Mistake | What happens | How to see it |
|---|---|---|
| A typo in the Service selector | The Service has no Pods. Behind an Ingress, users get 503 | `kubectl describe service web`: `Endpoints` is empty |
| The Service selector is too general, such as only `app: web` | Traffic also goes to other Pods with that label | More endpoints than you expect |
| `selector` and template labels are different | The Deployment is rejected | ``error: `selector` does not match template `labels` `` |
| Changing the selector of a Deployment | The change is rejected | `field is immutable` |
| Upper and lower case mixed: `app: Web` | No match. `Web` and `web` are different | `--show-labels` |
| Different names for the same thing: `env=prod`, `env=production` | Some Pods are missing in every search | `kubectl get pods -A -L env` |
| Wrong `targetPort` | The labels are fine, but the connection fails | Compare it with the port the app listens on |

For errors that users see, read [HTTP 503 and 502](../production-issues/http-503-and-502.md).

## Good labels

Agree on a few labels, and use them everywhere:

| Label | Example | Answers |
|---|---|---|
| `app` | `web` | Which app is it? |
| `tier` | `frontend` | Which part of the app? |
| `env` | `prod` | Which environment? |
| `team` | `payments` | Who looks after it? |

Kubernetes also recommends shared names such as `app.kubernetes.io/name`, `app.kubernetes.io/instance` and `app.kubernetes.io/version`. Helm charts often use them.

**The rules**

- A value has at most 63 characters: letters, numbers, `-`, `_` and `.`. It must start and end with a letter or a number.
- No spaces. Put longer text in an **annotation**. That's extra information which selectors can't search.
- **Never put passwords or personal data in a label.** Anyone who can view the object can read it.
- Don't use a label that changes, such as the version, in a Deployment's selector.

## Try it yourself

**The problem: some requests go to the wrong Pod**

A shop has a frontend, `web`, with 3 Pods. The team adds a backend, `api`, with 1 Pod. Both have the label `app=web`, because both belong to the web shop.

After the release, about **1 of 4 page loads fails**. When users reload the page, it often works. All Pods are `Running` and `Ready`.

The story is made up, but you can build the same setup. **Use a practice cluster, never one at work.**

### 1. Create it

Save this as `shop.yaml`:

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
      tier: frontend
  template:
    metadata:
      labels:
        app: web
        tier: frontend
    spec:
      containers:
        - name: web
          image: nginxinc/nginx-unprivileged:1.28
          ports:
            - containerPort: 8080
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 1
  selector:
    matchLabels:
      app: web
      tier: backend
  template:
    metadata:
      labels:
        app: web
        tier: backend
    spec:
      containers:
        - name: api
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
    app: web                  # the hidden problem: too general
  ports:
    - port: 80
      targetPort: 8080
```

```bash
kubectl create namespace label-lab
kubectl apply -f shop.yaml -n label-lab
kubectl rollout status deployment/web -n label-lab
kubectl rollout status deployment/api -n label-lab
```

Both use the same small web server here, so you won't see a real error. You'll see the wrong Pod in the Service, which is the cause.

### 2. Ask the Service what it selects

```bash
kubectl describe service web -n label-lab | grep -E 'Selector|Endpoints'
```

```text
Selector:                 app=web
Endpoints:                10.244.1.16:8080,10.244.1.17:8080,10.244.1.18:8080 + 1 more...
```

The frontend has 3 Pods, but the Service has **4** endpoints: three in the list, and `+ 1 more`.

### 3. Find the extra Pod

Use the selector of the Service in `kubectl get pods`:

```bash
kubectl get pods -n label-lab -l app=web -L app,tier
```

```text
NAME                   READY   STATUS    RESTARTS   AGE   APP   TIER
api-8b776656-n97wq     1/1     Running   0          11s   web   backend
web-58d7786f9d-5nkdh   1/1     Running   0          11s   web   frontend
web-58d7786f9d-b9c2k   1/1     Running   0          11s   web   frontend
web-58d7786f9d-zf7fq   1/1     Running   0          11s   web   frontend
```

The `api` Pod matches too, so it gets about a quarter of the traffic.

### 4. Fix it

Make the selector exact:

```bash
kubectl patch service web -n label-lab -p '{"spec":{"selector":{"app":"web","tier":"frontend"}}}'
kubectl describe service web -n label-lab | grep -E 'Selector|Endpoints'
```

```text
Selector:                 app=web,tier=frontend
Endpoints:                10.244.1.17:8080,10.244.1.18:8080,10.244.1.19:8080
```

Now there are 3 endpoints, and all of them are frontend Pods. Make the same change in `shop.yaml`, or the next `kubectl apply` brings the problem back.

### 5. Try the opposite mistake

Now make a typo in the selector:

```bash
kubectl patch service web -n label-lab -p '{"spec":{"selector":{"tier":"front-end"}}}'
kubectl describe service web -n label-lab | grep -E 'Selector|Endpoints'
```

```text
Selector:                 app=web,tier=front-end
Endpoints:
```

No Pod matches, so the Service is empty. Kubernetes doesn't warn you, because a selector without matches is allowed.

### 6. Clean up

```bash
kubectl delete namespace label-lab
```

### What the team learned

1. A Service selector needs enough labels to find **only** the right Pods
2. After every new Service, check the number of endpoints
3. Every part of an app gets its own `tier` label

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                  LABELS AND SELECTORS: FROM LABEL TO TRAFFIC
================================================================================

[ 1. HOW THEY CONNECT ]
=======================
Purpose: Labels describe a Pod. Selectors find it.

  YOU CREATE A DEPLOYMENT
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Pod Template                                                              │
│    - Every new Pod gets the same labels: app=web, tier=frontend.             │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Deployment Selector                                                       │
│    - "Which Pods are mine?" It must match the Pod template.                  │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Service Selector                                                          │
│    - "Which Pods get traffic?"                                               │
│      Labels match, Pod is Ready : the Pod gets traffic                       │
│      Labels don't match         : no traffic, and no warning                 │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. FIND OBJECTS ]
===================
Purpose: Search with kubectl.

  WHICH PODS DO I NEED?
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. See the Labels                                                            │
│    - kubectl get pods --show-labels                                          │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Search                                                                    │
│      -l app=web                     one label                                │
│      -l app=web,tier=frontend       both labels                              │
│      -l 'env in (prod,staging)'     one of these values                      │
│      -l '!tier'                     the label does not exist                 │
└──────────────────────────────────────────────────────────────────────────────┘


[ 3. THE SERVICE DOESN'T WORK ]
===============================
Purpose: Compare the labels.

  ERRORS, OR THE WRONG PAGE
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Check the Endpoints                                                       │
│    - kubectl describe service web                                            │
│      Empty           : a typo in the selector, or no Pod is Ready            │
│      Too many Pods   : the selector is too general                           │
│      The right Pods  : labels are fine. Check targetPort and the app         │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Search With the Same Selector                                             │
│    - kubectl get pods -l <selector of the Service> --show-labels             │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Fix the Selector                                                          │
│    - Correct it in the YAML file too.                                        │
└──────────────────────────────────────────────────────────────────────────────┘


[ 4. LOOK AT ONE BAD POD ]
==========================
Purpose: Take it out of traffic, but keep it.

  ONE POD BEHAVES STRANGELY
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Change Its Label                                                          │
│    - kubectl label pod <pod> tier=debug --overwrite                          │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. A New Pod Takes Its Place                                                 │
│    - The old one keeps running, without traffic from the Service.            │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Investigate, Then Delete                                                  │
│    - kubectl logs <pod>                                                      │
│    - kubectl delete pod <pod>                                                │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

## Check yourself

<details><summary>1. A Service has the selector <code>app: web</code>. Four Pods have <code>app=web</code>, and one of them is a backend. Where does the traffic go?</summary>

To all four Pods that are Ready, including the backend. The Service doesn't know that you meant only the frontend.
</details>

<details><summary>2. Does <code>env!=prod</code> find a Pod without an <code>env</code> label?</summary>

Yes. To leave those out, use <code>env,env!=prod</code>: the label must exist, and it must not be <code>prod</code>.
</details>

<details><summary>3. You change a label on a running Pod so that its Deployment no longer matches. Is the Pod deleted?</summary>

No. It keeps running on its own, and the ReplicaSet creates a new Pod in its place.
</details>

## Remember this

- **Labels** describe objects. **Selectors** find them.
- Service selector = labels in the **Pod template**, not the labels of the Deployment.
- A comma means **and**.
- Service not working? Check `Endpoints` first.

## Read more

- [Labels and selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)
- [Recommended labels](https://kubernetes.io/docs/concepts/overview/working-with-objects/common-labels/)
- [Rolling update failure](../production-issues/rolling-update-failure.md)
