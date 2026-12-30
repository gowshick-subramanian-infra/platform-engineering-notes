# HTTP 503 and 502: the app is running, but users can't reach it

`Kubernetes` · `Production issue` · `Beginner`

The nodes are healthy. The Pods are `Running`. But users see **503 Service Unavailable**.

It usually means that the request reached your cluster, but there was **no Pod ready to answer it**. This page shows how to find out why, step by step, and what's different about 502 and 504.

![Animated: six steps side by side. In a new app, three Pods are Running but not Ready, so the Service has no ready endpoints and users get 503. The readiness probe uses the wrong port. After the fix, users get 200](../../images/http-503-animated.svg)

*All six steps are in one picture, so you don't have to wait. Watch the `0/1` in each Pod.*

> The shop in this example is made up, but the problem is a common one.

## New to this? Words to know first

If Kubernetes itself is new to you, read [Start here](../../start-here.md) first.

| Word | Meaning |
|---|---|
| **Service** | A fixed name for a group of Pods. It sends traffic only to Ready ones |
| **Selector** | The labels a Service looks for to find its Pods |
| **Endpoint** | The address of one Pod behind a Service |
| **Ingress** | Rules that send outside traffic to a Service. An **ingress controller** carries them out |
| **Readiness probe** | A check that decides if a Pod may get traffic |
| **targetPort** | The port the Service uses to reach the app |

## 503, 502 or 504?

![Diagram: 503 means there is no Pod to send the request to, 502 means the Pod gave no proper answer, 504 means the answer came too late](../../images/http-503-502-504.svg)

| Code | In plain words | Look first at |
|---|---|---|
| **503** Service Unavailable | There's nobody to send the request to | Are the Pods Ready? Does the Service find them? |
| **502** Bad Gateway | A Pod was tried, but gave no proper answer | `targetPort`, app crashes, HTTP or HTTPS |
| **504** Gateway Timeout | A Pod was tried, but took too long | Slow app or database, blocked traffic |

These are the usual meanings. Load balancers don't all choose the same code for the same problem, so use the code as a clue, not as proof.

## The path of a request

```text
Users  →  Load balancer  →  Ingress controller  →  Service  →  Pod
```

The ingress controller uses the Service to find the Pods. Many controllers then send the request **straight to a Pod**.

## Before you start: who sent the 503?

```bash
curl -i https://shop.example.com
```

Look at the `server` header and the text of the page.

- **A plain page from the load balancer or ingress controller:** it found no working Pod. Follow the steps below.
- **Your app's own error page:** the request arrived. The app itself is overloaded, or something it needs is down. Go straight to the logs, step 5.

## Seven steps to the cause

![Diagram: check the Pods first, then the reason, then the Service, then the Ingress. Test the app alone, through the Service, and through everything](../../images/http-503-checks.svg)

### 1. Are the Pods Ready?

```bash
kubectl get pods -n production -l app=web
```

```text
NAME                   READY   STATUS    RESTARTS   AGE
web-5566b57996-2cfg9   0/1     Running   0          10m
```

**`Running` isn't enough. Look at `READY`.**

| What you see | It means |
|---|---|
| `0/1`, 0 restarts | The readiness probe is failing, or the app is still starting |
| `0/1`, restarts growing | The app crashes, or the liveness probe fails. See [CrashLoopBackOff](crashloopbackoff.md) |
| `1/1` | The Pods are fine. Go to step 2 |
| No Pods | The Deployment has 0 replicas, or a quota stops it |

A failing **readiness** probe never restarts a container. So if you see restarts, look for a second problem.

### 2. Is the Service set up correctly?

```bash
kubectl describe service web -n production
kubectl get pods -n production --show-labels
```

```text
Selector:     app=web
Port:         <unset>  80/TCP
TargetPort:   8080/TCP
Endpoints:
```

- **Selector:** is it exactly the same as the Pod labels?
- **TargetPort:** is it the port the app listens on? A wrong one usually gives **502**.

### 3. Does the Service have ready Pods?

Look at the **`Endpoints`** line above. It shows only the Pods that are Ready. **Empty means that nobody can answer.**

To see all of them, ready or not:

```bash
kubectl get endpointslices -n production -l kubernetes.io/service-name=web \
  -o jsonpath='{range .items[*].endpoints[*]}{.addresses[0]}{"  ready="}{.conditions.ready}{"\n"}{end}'
```

| What you see | The cause |
|---|---|
| Nothing | The selector matches no Pod |
| Addresses with `ready=false` | The Pods are found, but aren't Ready. Go to step 4 |
| Addresses with `ready=true` | The Service is fine. Go to step 6 |

**Easy to misread:** `kubectl get endpointslices` without the options above also lists Pods that **aren't** ready. Seeing addresses there doesn't prove that the Service works.

You may know `kubectl get endpoints`. It still works, but has been deprecated since Kubernetes 1.33.

### 4. Why isn't the Pod Ready?

```bash
kubectl describe pod <pod> -n production
```

Read the `Events` at the bottom:

```text
Warning  Unhealthy  Readiness probe failed: Get "http://10.244.1.11:9090/": dial tcp 10.244.1.11:9090: connect: connection refused
```

| The event says | It means |
|---|---|
| `connection refused` | Nothing listens on that port: wrong probe port, or the app is still starting |
| `statuscode: 404` | The probe path is wrong |
| `statuscode: 503` | The app says it isn't ready. Read its log |
| `context deadline exceeded` | The app is too slow to answer |

### 5. What does the app say?

```bash
kubectl logs <pod> -n production --tail=100
kubectl logs <pod> -n production --previous      # only if it has restarted
```

Look for a failed database connection, a missing setting or an error at startup.

### 6. Is the Ingress right?

```bash
kubectl get ingress -n production
kubectl describe ingress <ingress> -n production
```

- Does it name the right Service and the **Service** port, such as 80? Not the container port.
- Do the host and path match the address users open?
- Is `CLASS` filled in, and does that controller exist?

Then read the controller's log. Its namespace and name depend on your cluster:

```bash
kubectl logs -n <controller-namespace> deployment/<controller> --tail=100
```

**Using a cloud load balancer?** Check its own health checks too. They're separate from the Kubernetes probes. On AWS, look at the **target group** of the ALB.

**Using the community Ingress NGINX controller?** It was retired in March 2026 and gets no more security fixes. Plan a move to Gateway API or another controller.

### 7. Is it bigger than one app?

```bash
kubectl get events -n production --sort-by=.lastTimestamp
kubectl get nodes
kubectl get networkpolicy -n production
```

If several apps have the problem, look at the nodes, the ingress controller and the network.

## Test each part by itself

This is the fastest way to find the broken part.

**Only the app,** without Service or Ingress:

```bash
kubectl port-forward pod/<pod> 8080:8080 -n production      # leave it running
curl -i http://localhost:8080                               # in a second terminal
```

**Through the Service,** from inside the cluster:

```bash
kubectl run tmp --rm -it --restart=Never --image=busybox:1.36 -n production -- wget -qO- -T 3 http://web
```

**Through everything,** like a user:

```bash
curl -i https://shop.example.com
```

| App | Service | Everything | The problem is in |
|---|---|---|---|
| Fails | | | The app |
| Works | Fails | | The Service: selector, targetPort, readiness. Or a NetworkPolicy |
| Works | Works | Fails | The Ingress or the load balancer |

Don't use `port-forward service/web` to test the Service. It picks one Pod and connects straight to it, even if that Pod isn't Ready. So it can work while real users still get a 503.

## Fix it

**Probe on the wrong port.** Correct it in the Deployment:

```bash
kubectl patch deployment web -n production --type=json \
  -p='[{"op":"replace","path":"/spec/template/spec/containers/0/readinessProbe/httpGet/port","value":8080}]'
```

**Wrong selector:**

```bash
kubectl set selector service web app=web -n production
```

**Too few Pods for the traffic:**

```bash
kubectl scale deployment web --replicas=5 -n production
```

If your team uses GitOps, make the change in Git instead.

**Check that it really works:**

```bash
kubectl rollout status deployment/web -n production
kubectl describe service web -n production            # Endpoints is filled in
curl -i https://shop.example.com                      # 200
```

**Don't remove the readiness probe to make the error go away.** Then users are sent to Pods that can't answer, and the 503 becomes a 502.

## Stop it happening again

- Run at least two replicas, on different nodes.
- Keep the readiness probe correct. In a rolling update, the old Pods stay until the new ones are Ready, so a broken version normally never reaches users.
- Let the app finish its open requests before it stops. Short 502 errors during a release often come from Pods that stop too early.
- Add an alert for Services without ready Pods, and one for the number of 5xx errors.

## Try it yourself

Use a practice cluster, never one at work. This app has **two faults**. Save it as `web.yaml`:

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
          image: nginxinc/nginx-unprivileged:1.27    # listens on 8080
          ports:
            - containerPort: 8080
          readinessProbe:
            httpGet:
              path: /
              port: 9090
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app: wbe
  ports:
    - port: 80
      targetPort: 8080
```

```bash
kubectl create namespace production
kubectl apply -f web.yaml -n production
kubectl run tmp --rm -it --restart=Never --image=busybox:1.36 -n production -- wget -qO- -T 3 http://web     # fails
```

Find both faults with steps 1 to 4. The last command should then show the nginx welcome page.

<details><summary>Answer</summary>

1. The Service selects `app=wbe`, but the Pods have `app=web`: `kubectl set selector service web app=web -n production`
2. The readiness probe checks 9090, but the app listens on 8080. Use the `kubectl patch` command from "Fix it".
</details>

Clean up:

```bash
kubectl delete namespace production
```

There's no Ingress in this exercise, so you'll see "connection refused" or a timeout instead of a 503. The cause is the same.

## The same idea on a phone call

Now that the technical part is clear, here is a simple way to remember the three codes. You call your bank. An **operator** answers and connects you to an **agent**. The operator is the ingress controller or load balancer, and the agent is your Pod.

![Animated: a phone operator connects a caller to an agent. 503 means no agent is available, 502 means the line is cut, 504 means the agent gives no answer in time](../../images/http-codes-phone-animated.svg)

| On the phone | Code |
|---|---|
| "All our agents are away." | **503:** no Pod is Ready |
| You're connected, but the line is cut | **502:** the Pod gave no proper answer |
| It rings and rings, and the operator gives up | **504:** no answer in time |

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                      HTTP 503 AND 502: FROM ERROR TO FIX
================================================================================

[ 1. READ THE CODE ]
====================
Purpose: Know what the error tells you.

  A USER REPORTS AN ERROR
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Who Sent It?                                                              │
│    - curl -i https://shop.example.com                                        │
│    - Your app's own error page: go to the logs in section 2.                 │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Which Code?                                                               │
│      503 : no Pod to send it to                                              │
│      502 : a Pod was tried, but gave no proper answer                        │
│      504 : a Pod was tried, but took too long                                │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. CHECK FROM THE POD OUTWARDS ]
==================================
Purpose: Stop at the first part that's wrong.

  YOU KNOW THE CODE
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Pods                                                                      │
│    - kubectl get pods -n production -l app=web                               │
│    - Look at READY, not at Running.                                          │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Events and Logs                                                           │
│    - kubectl describe pod <pod> -n production                                │
│    - kubectl logs <pod> -n production --tail=100                             │
│    - Usual reasons: wrong probe port or path, or a missing database.         │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Service                                                                   │
│    - kubectl describe service web -n production                              │
│    - Endpoints is empty: no Pod is Ready, or the selector is wrong.          │
│    - Wrong TargetPort: usually a 502.                                        │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 4. Ingress                                                                   │
│    - kubectl describe ingress <ingress> -n production                        │
│    - Right Service, port, host and path?                                     │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 5. Cluster                                                                   │
│    - kubectl get nodes                                                       │
│    - Several apps have it: check the nodes and the ingress controller.       │
└──────────────────────────────────────────────────────────────────────────────┘


[ 3. FIX AND CHECK ]
====================
Purpose: Repair the cause, then test like a user.

  YOU KNOW THE CAUSE
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Fix                                                                       │
│    - Correct the probe, the selector, the port or the app.                   │
│    - Don't remove the readiness probe.                                       │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Check                                                                     │
│    - The Pods are 1/1, and Endpoints is filled in.                           │
│    - curl -i https://shop.example.com shows 200.                             │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

## Check yourself

<details><summary>1. All Pods are Running, but the Endpoints line of the Service is empty. Name two possible causes.</summary>

The Pods aren't Ready, or the Service selector doesn't match their labels.
</details>

<details><summary>2. The Pods are 1/1, the Service has endpoints, and users get 502. What do you check first?</summary>

The `targetPort`. It must be the port the app listens on. Then check if the app crashes, or expects HTTPS.
</details>

<details><summary>3. A Pod shows 0/1 with 5 restarts. Is the readiness probe to blame for the restarts?</summary>

No. Readiness never restarts anything. Look for a crash, too little memory or a failing liveness probe.
</details>

## Remember this

- **503:** nobody to send it to. **502:** a bad answer. **504:** too late.
- `Running` isn't `Ready`. Only Ready Pods get traffic.
- Start at the Pods and work outwards: **Pod, Service, Ingress**.

## Read more

- [Debug Services](https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/)
- [Startup, liveness and readiness probes](../../openshift/concepts/health-probes.md)
- [Troubleshoot an Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html)
- [Ingress NGINX retirement](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/)
