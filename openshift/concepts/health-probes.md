# Startup, liveness and readiness probes

`OpenShift 4.x` · `Concept` · `Beginner`

A container can be running while the app inside it is still loading, or frozen. From outside, both look like `Running`.

A **probe** is a small health check that finds this out. The **kubelet**, a program on every node, runs it again and again. OpenShift uses the standard Kubernetes probes, so this page is true for both.

## The three probes

| Probe | The question | When it runs | If it keeps failing |
|---|---|---|---|
| **Startup** | Has the app finished starting? | First, until it succeeds once | The container is **restarted** |
| **Liveness** | Is the app still working? | All the time, after startup | The container is **restarted** |
| **Readiness** | Can it take requests now? | All the time, after startup | The Pod gets **no traffic**. Nothing is restarted |

The most important difference: **liveness restarts, readiness only stops traffic.**

![Animated: seven steps side by side. A payment Pod starts, passes its startup probe, becomes ready and gets traffic, loses traffic when readiness fails, and is restarted when liveness fails](../../images/health-probes-animated.svg)

*All seven steps are in one picture, so you don't have to wait. Compare the three probes, `READY` and `RESTARTS`.*

## New to this? Words to know first

If Kubernetes itself is new to you, read [Start here](../../start-here.md) first.

| Word | Meaning |
|---|---|
| **Route** | The address people outside the cluster use to reach the app |
| **Service** | A fixed name for a group of Pods. It sends traffic only to Ready ones |
| **Endpoint** | A URL the app answers on, such as `/health/live` |
| **Status 200 or 503** | The app's answer: 200 is "OK", 503 is "not available". A probe accepts 200 to 399 |

## The example: a payment service

```text
Customer  →  Route  →  Service  →  payment Pod (one of 3)  →  Core banking system
```

A customer pays in a mobile banking app, and the request reaches one of three payment Pods. Each Pod needs about 90 seconds to start, because it loads its settings and connects to the database.

## In which order do they run?

![Diagram: the startup probe runs first. When it succeeds, liveness and readiness start together. Failed liveness restarts the container, failed readiness only stops traffic](../../images/health-probes-flow.svg)

1. **Only the startup probe runs at first.** The other two wait for it.
2. **When it succeeds, it stops.** It runs again only if the container is restarted.
3. **Liveness and readiness then begin together.** Readiness does **not** wait for liveness. They run side by side until the container stops.

### What each one does for the payment service

**Startup.** The app needs 90 seconds. Without this probe, liveness could restart it after about 30 seconds, before it has ever finished starting.

**Liveness.** The app freezes because of a **deadlock**: two parts of it wait for each other forever. The container is still running, but nothing works. A restart clears it.

**Readiness.** The app is healthy but can't take requests for a moment, for example because all its database connections are in use. The Pod gets no new traffic, the other two Pods do the work, and it comes back by itself.

## Add them to a Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-service
  namespace: banking
spec:
  replicas: 3
  selector:
    matchLabels:
      app: payment-service
  template:
    metadata:
      labels:
        app: payment-service
    spec:
      containers:
        - name: payment-service
          image: registry.example.com/banking/payment-service:1.0   # use your own image
          ports:
            - containerPort: 8080
          startupProbe:
            httpGet:
              path: /health/startup
              port: 8080
            periodSeconds: 10        # check every 10 seconds
            failureThreshold: 18     # 18 x 10 = up to 180 seconds to start
          livenessProbe:
            httpGet:
              path: /health/live
              port: 8080
            periodSeconds: 10
            timeoutSeconds: 3        # wait 3 seconds for an answer
            failureThreshold: 3      # restart after 3 fails in a row
          readinessProbe:
            httpGet:
              path: /health/ready
              port: 8080
            periodSeconds: 5
            timeoutSeconds: 3
            failureThreshold: 3      # no traffic after 3 fails in a row
```

The `/health/...` addresses aren't built in. The developers have to add them to the app, and the names can be different in yours.

**In the web console:** open the Deployment, then choose **Actions > Add Health Checks**.

**With a command:**

```bash
oc set probe deployment/payment-service -n banking \
  --readiness --get-url=http://:8080/health/ready \
  --period-seconds=5 --failure-threshold=3
```

Changing a probe creates new Pods, so treat it like any other release. If your team uses GitOps, change it in Git.

## How long does each one wait?

![Diagram: the startup probe allows 180 seconds for an app that needs 90. Liveness restarts after about 30 seconds of failures, readiness stops traffic after about 15](../../images/health-probes-timing.svg)

| Setting | Meaning | Default |
|---|---|---|
| `periodSeconds` | How often to check | 10 |
| `timeoutSeconds` | How long to wait for an answer | 1 |
| `failureThreshold` | Fails in a row before something happens | 3 |
| `successThreshold` | Successes in a row to count as healthy again | 1 |
| `initialDelaySeconds` | Wait before the first check | 0 |

To choose the startup time, take the slowest start you've seen and add spare time. Here, 90 seconds becomes 180.

The restart itself can take longer. OpenShift first asks the app to stop, and gives it up to 30 seconds by default. A frozen app often uses all of it.

## Find a probe problem

**1. Look at the Pods**

```bash
oc get pods -n banking
```

| What you see | Probably |
|---|---|
| `0/1`, `Running`, 0 restarts | Still starting, or readiness is failing |
| `RESTARTS` keeps growing | Liveness or startup is failing, or the app crashes by itself |

**2. Read the events**

```bash
oc describe pod <pod> -n banking
oc get events -n banking --field-selector reason=Unhealthy
```

The event names the probe that failed, for example:

```text
Warning  Unhealthy  Readiness probe failed: HTTP probe failed with statuscode: 503
```

| The message ends with | It means |
|---|---|
| `statuscode: 503` | The app answered, and said it isn't available |
| `statuscode: 404` | The path is wrong |
| `connection refused` | Nothing is listening on that port: wrong port, or the app is still starting |
| `context deadline exceeded` | The app didn't answer in time |

**3. Read the logs**

```bash
oc logs <pod> -n banking
oc logs <pod> -n banking --previous      # the container before the restart
```

**4. Which Pods get traffic?**

```bash
oc get endpointslice -n banking -l kubernetes.io/service-name=payment-service -o yaml
```

Look for `ready: true` or `ready: false` under each address. If no Pod is ready, customers who use the Route see a **503** page that says "Application is not available".

## Four common mistakes

**1. Checking the database in the liveness probe.** If the database goes down, every Pod is restarted again and again. That doesn't repair the database, and it adds more load when it comes back. Liveness should check only the app itself.

**2. Checking a shared system in the readiness probe without thinking it through.** If the core banking system is down, all three Pods become not ready together, and customers get a plain 503 page. Sometimes it's better to stay ready and show a clear error message. Decide this with the developers.

**3. Raising `failureThreshold` on liveness for a slow start.** Then a frozen app is also noticed late. Use a startup probe instead.

**4. Expecting a probe to protect a payment.** A restart can cut off a payment halfway, and the customer may try again. The app must recognise the same payment by a unique ID, so that it isn't taken twice.

## The same idea at a bank counter

Now that the technical part is clear, here is a simple way to remember it. Think of a counter in a bank branch. The **counter** is the Pod, and the **clerk** is the container.

![Animated: a bank counter opens when the clerk has logged in, closes for a while when the printer has no paper, and gets a new clerk when the clerk stops responding](../../images/health-probes-counter-animated.svg)

| At the bank | Probe | In OpenShift |
|---|---|---|
| Has the clerk finished logging in? | **Startup** | The other checks wait until the app has started |
| Is the counter open? No paper in the printer: closed for a while, same clerk | **Readiness** | No traffic for a while, and no restart |
| Does the clerk respond at all? No: a new clerk takes over | **Liveness** | The container is restarted |

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                     STARTUP, LIVENESS AND READINESS PROBES
================================================================================

[ 1. STARTUP ]
==============
Purpose: Give the app time to start.

  THE CONTAINER STARTS
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Only the Startup Probe Runs                                               │
│    - Asks: has the app finished starting?                                    │
│    - Liveness and readiness wait.                                            │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Result                                                                    │
│      Succeeds once : the startup probe stops. Go to section 2.               │
│      Too many fails: the container is restarted. Start here again.           │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. LIVENESS AND READINESS, SIDE BY SIDE ]
===========================================
Purpose: Keep checking until the container stops.

  THE STARTUP PROBE SUCCEEDED
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Both Run at the Same Time                                                 │
│    - They begin together. Neither one waits for the other.                   │
│    - LIVENESS: is the app still working?                                     │
│        Succeeds     : nothing changes                                        │
│        Fails 3 times: the container is RESTARTED. Go to section 1.           │
│    - READINESS: can it take requests now?                                    │
│        Succeeds     : the Pod is Ready and gets traffic                      │
│        Fails 3 times: NO TRAFFIC. No restart. It keeps checking.             │
└──────────────────────────────────────────────────────────────────────────────┘


[ 3. FIND A PROBE PROBLEM ]
===========================
Purpose: Find out which probe failed, and why.

  A POD ISN'T READY, OR KEEPS RESTARTING
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Look at the Pods                                                          │
│    - oc get pods -n banking                                                  │
│    - 0/1 with 0 restarts: still starting, or readiness is failing.           │
│    - RESTARTS keeps growing: liveness, startup, or the app crashes by        │
│      itself.                                                                 │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Read the Events                                                           │
│    - oc describe pod <pod> -n banking                                        │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Match the Message                                                         │
│      statuscode: 503           : the app says it isn't available             │
│      statuscode: 404           : the path is wrong                           │
│      connection refused        : wrong port, or the app is still starting    │
│      context deadline exceeded : the app didn't answer in time               │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

## Check yourself

<details><summary>1. A Pod shows 0/1 and Running, with 0 restarts, for an hour. Which probe do you check first?</summary>

Readiness. It stops traffic without restarting anything. A failing startup or liveness probe would have caused restarts.
</details>

<details><summary>2. Your app needs 2 minutes to start, and it's restarted every time before it finishes. What do you add?</summary>

A startup probe that allows more than 2 minutes, for example `periodSeconds: 10` and `failureThreshold: 24`, which is 4 minutes.
</details>

<details><summary>3. The startup probe failed too many times. Does the app get more time after the restart?</summary>

No. It gets the same time again. If that isn't enough, it's restarted again and ends up in `CrashLoopBackOff`. Raise `failureThreshold`, or find out why it starts slowly.
</details>

## Remember this

- **Startup:** has it finished starting? The other two wait for it.
- **Liveness:** is it still working? If not, **restart**.
- **Readiness:** can it take requests? If not, **no traffic**.
- Liveness and readiness run side by side. Neither waits for the other.

## Read more

- [CrashLoopBackOff](../../kubernetes/production-issues/crashloopbackoff.md): what happens when the restarts don't help
- [Liveness, readiness and startup probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/) in the Kubernetes documentation
