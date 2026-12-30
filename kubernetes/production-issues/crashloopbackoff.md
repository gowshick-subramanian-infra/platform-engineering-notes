# CrashLoopBackOff: the wrong PIN, again and again

`Kubernetes` · `Production issue` · `Beginner`

You open your bank app and type your PIN. It's wrong. The app says "try again in 10 seconds". You type the same PIN again. It's still wrong, and now the wait is longer.

Trying again won't help. You have to type the **correct** PIN.

`CrashLoopBackOff` is the same. Your app starts with something wrong, so it stops. Kubernetes starts it again, it stops again, and the wait gets longer each time.

![Animated: eight steps side by side. Someone types the wrong PIN in a bank app again and again, and has to wait longer each time. After reading the message and typing the correct PIN, it works](../../images/crashloopbackoff-animated.svg)

*All eight steps are in one picture, so you don't have to wait. The blue lines say what happens in Kubernetes.*

| In the bank app | In Kubernetes |
|---|---|
| You type the PIN | The container starts |
| "Wrong PIN" | The container crashes |
| "Try again in 10 seconds" | Back-off: Kubernetes waits before the next try |
| Reading the message | `kubectl logs --previous` |
| Typing the correct PIN | Fixing the setting |

> The bank in this story is made up, but the problem is a common one.

## New to this? Six words first

If Kubernetes itself is new to you, read [Start here](../../start-here.md) first.

| Word | Meaning |
|---|---|
| **Container** | Your app, packed and running |
| **Crash** | The app stops when it shouldn't |
| **Restart** | Kubernetes starts the container again |
| **Back-off** | Waiting a while before the next try |
| **ConfigMap** | Settings kept outside the app, such as a database name |
| **Secret** | The same idea, for passwords and keys |

So the name reads like a sentence: it **crashes**, in a **loop**, and Kubernetes **backs off**.

## What happened

Now the same problem in a real app. A customer tries to send money, and it fails. This is the path the request takes:

```text
Customer  →  Banking app  →  API gateway  →  Payment service  →  Database
                                                   ✗
                                          CrashLoopBackOff
```

A new version of the payment service went out a few minutes ago. Its settings have one small mistake, like one wrong number in a PIN. The database name is typed wrongly: `paymnt-db` instead of `payment-db`. The app can't find its database, so it stops. Kubernetes starts it again, and it stops again.

## How long does Kubernetes wait?

The first restart is straight away. After that, the wait doubles: 10 seconds, 20, 40, 80, 160, and then **5 minutes** every time. If the container runs for 10 minutes without a crash, the count starts from the beginning.

This matters when you fix something. The Pod may sit there for up to 5 minutes before the next try, even though the problem is gone.

## Find the reason

**1. Find the Pod**

```bash
kubectl get pods -n banking
```

Look for `CrashLoopBackOff`, and a `RESTARTS` number that keeps growing.

**2. How did it stop?**

```bash
kubectl describe pod <pod> -n banking
```

Find `Last State`. The `Reason` and `Exit Code` are your first clues. Then read the `Events` at the bottom.

**3. What did it say before it stopped?**

```bash
kubectl logs <pod> -n banking --previous
```

This is the most useful command. Without `--previous`, you see the newest container, which may not have printed anything yet. In our story, it shows:

```text
Starting payment service
ERROR: cannot find database host: paymnt-db
```

**4. Check the settings**

```bash
kubectl get configmap payment-config -n banking -o yaml
kubectl describe secret <secret> -n banking        # names and sizes, not the values
```

`kubectl get configmap` without `-o yaml` only shows that it exists. You need to see what's **inside** it.

## Match the clue to the cause

![The waiting time grows from 10 seconds to 5 minutes. Below, six clues from the exit code, events and logs are matched to their meaning and what to do](../../images/crashloopbackoff-causes.png)

The same information as text, so you can copy it:

| The clue | It means | What to do |
|---|---|---|
| Exit code `1`, and an error in the log | The app has a problem: a bug, a wrong setting or a wrong password | Read the error and fix that |
| `connection refused` or `timeout` in the log | Something the app needs isn't answering | Check the database or service it calls |
| `OOMKilled`, exit code `137` | It used more memory than its limit | Raise the limit, or fix the memory leak |
| Event says `Liveness probe failed` | Kubernetes stopped it because a health check failed | Correct the probe, or add a startup probe for slow apps |
| Exit code `126` or `127` | The command can't run, or doesn't exist | Check `command`, `args` and the image |
| `Completed`, exit code `0` | The app finished its work and ended normally | Use a Job, or keep the app running in the foreground |

## Fix it

**Is it urgent?** Get customers working first. If the new version caused it, go back:

```bash
kubectl rollout undo deployment/payment-service -n banking
```

**Be careful:** this brings back the old Deployment, but **not** an old ConfigMap or Secret. If the mistake is in the ConfigMap, like here, going back doesn't help. If your team uses GitOps, undo the change in Git instead.

**Then fix the cause.** Correct the name in the ConfigMap:

```bash
kubectl edit configmap payment-config -n banking      # change paymnt-db to payment-db
```

Restart, because settings used as environment variables are only read when a container starts:

```bash
kubectl rollout restart deployment/payment-service -n banking
```

**Check that it really works:**

```bash
kubectl rollout status deployment/payment-service -n banking
kubectl get pods -n banking -w                        # Ctrl+C to stop watching
kubectl logs deployment/payment-service -n banking
```

`Running` isn't enough. Wait a few minutes, check that `RESTARTS` stays at 0, and try a test payment.

## Don't just delete the Pod

A new Pod gets the same wrong setting, so it crashes too. You also lose the log of the crashed container, which was your best clue. Read first, then act.

## Looks similar, but isn't

| Status | What's different |
|---|---|
| `Pending` | It never started. No node has room. See [Pod stuck in Pending](pod-stuck-in-pending.md) |
| `ImagePullBackOff` | It never started. The image can't be downloaded |
| `CreateContainerConfigError` | It never started. A ConfigMap or Secret **doesn't exist** |
| `CrashLoopBackOff` | It started, and then stopped, again and again |

**People often mix up the last two.** If a Secret is *missing*, Kubernetes can't start the container at all. If the Secret is there but its value is *wrong*, the app starts and then crashes.

**Readiness or liveness?** A failing **readiness** probe only stops traffic to the Pod. It doesn't restart anything. A failing **liveness** probe does.

## Stop it happening again

- **Add a readiness probe.** Then a broken new version never gets traffic, and the update stops while the old Pods keep working.
- Test settings in a test environment before production.
- Make the app print a clear error before it stops. "cannot find database host: paymnt-db" saves hours.
- Set memory limits from real usage.
- Add an alert for Pods that keep restarting.

## Try it yourself

Use a practice cluster, never one at work. Save this as `payment.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: payment-config
data:
  DB_HOST: paymnt-db          # the mistake: a letter is missing
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-service
spec:
  replicas: 1
  selector:
    matchLabels:
      app: payment-service
  template:
    metadata:
      labels:
        app: payment-service
    spec:
      containers:
        - name: payment
          image: busybox:1.36
          envFrom:
            - configMapRef:
                name: payment-config
          command:
            - sh
            - -c
            - |
              echo "Starting payment service"
              if [ "$DB_HOST" != "payment-db" ]; then
                echo "ERROR: cannot find database host: $DB_HOST"
                exit 1
              fi
              echo "Connected to $DB_HOST"
              sleep 86400
```

It isn't a real payment service. It only checks the name, so you can practise safely.

```bash
kubectl create namespace banking
kubectl apply -f payment.yaml -n banking
kubectl get pods -n banking -w              # watch the restarts, Ctrl+C to stop
```

Now find the reason and fix it with the commands above. When you're done:

```bash
kubectl delete namespace banking
```

## Preparing for the CKA?

- Practise until `get`, `describe` and `logs --previous` are automatic.
- Always check the namespace first. Add `-n` to every command.
- If a Pod has more than one container, choose one with `-c <container>`.
- Know the four statuses in the table above, and what's different about each.

More practice: [CKA notes](https://github.com/gowshick-subramanian-infra/cka-exam-preparation-notes)

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                                CRASHLOOPBACKOFF
================================================================================

[ 1. WHAT KUBERNETES DOES ]
===========================
Purpose: Restart a container that stops, and wait longer each time.

  THE CONTAINER STARTS
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. The Container Stops                                                       │
│    - Something is wrong: a setting, a password, a bug, too little memory.    │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Kubernetes Restarts It                                                    │
│    - The first restart is straight away.                                     │
│    - Then it waits 10s, 20s, 40s, 80s, 160s, and then 5 minutes each time.   │
│    - After 10 minutes without a crash, the count starts again.               │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. FIND THE REASON ]
======================
Purpose: Read what the app said before it stopped.

  YOU SEE CRASHLOOPBACKOFF
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. How Did It Stop?                                                          │
│    - kubectl describe pod <pod> -n banking                                   │
│    - Read Last State: the Reason and the Exit Code.                          │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. What Did It Say?                                                          │
│    - kubectl logs <pod> -n banking --previous                                │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Match the Clue                                                            │
│      Exit code 1        : read the error in the log                          │
│      OOMKilled, 137     : raise the memory limit, or fix the leak            │
│      Exit code 126, 127 : wrong command, or it isn't in the image            │
│      Liveness failed    : correct the probe, or add a startup probe          │
│      Completed, 0       : the app finished. Use a Job                        │
└──────────────────────────────────────────────────────────────────────────────┘


[ 3. FIX IT ]
=============
Purpose: Help customers first, then repair the cause.

  YOU KNOW THE CAUSE
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Urgent, and the New Version Caused It?                                    │
│    - kubectl rollout undo deployment/payment-service -n banking              │
│    - This doesn't bring back an old ConfigMap or Secret.                     │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Correct the Cause                                                         │
│    - Change the wrong setting, then restart the Deployment.                  │
│    - kubectl rollout restart deployment/payment-service -n banking           │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Check for a Few Minutes                                                   │
│    - RESTARTS stays at 0, and a test payment works.                          │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

## Check yourself

<details><summary>1. You fixed the ConfigMap, but the Pod still crashes. What did you forget?</summary>

To restart the Deployment. Environment variables are read only when a container starts.
</details>

<details><summary>2. The log is empty. What do you try?</summary>

`kubectl logs <pod> --previous`. The message is in the container that crashed, not the new one.
</details>

<details><summary>3. The Secret doesn't exist. Will you see CrashLoopBackOff?</summary>

No. You'll see `CreateContainerConfigError`, because the container never starts.
</details>

## Remember this

`CrashLoopBackOff` isn't the problem. It's Kubernetes telling you "I keep trying, and it keeps stopping". The reason is in the last log, so read that before you restart anything.

## Read more

- [Pod lifecycle and restarts](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [Debug running Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/)
- [Configure probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
