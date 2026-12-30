# OpenShift security and RHACS

`OpenShift 4.x` · `Design` · `Beginner`

OpenShift has strong security built in. It controls **what is allowed**: who can log in, what a Pod may do, and which Pods may talk to each other.

But it doesn't tell you everything. Does this image contain a known vulnerability? Why did a crypto miner just start inside a payment Pod? **Red Hat Advanced Cluster Security (RHACS)** answers those questions.

| | OpenShift | RHACS |
|---|---|---|
| **Main job** | Limits what is allowed | Finds risks, and shows what is really happening |
| **Examples** | Login, RBAC, SCC, NetworkPolicy | Image scanning, runtime alerts, compliance reports |
| **Do you have it?** | Part of every cluster | Installed separately. Included in OpenShift Platform Plus |

You need both. RHACS doesn't replace the OpenShift controls.

![Animated: seven steps side by side. RHACS fails a build because of a vulnerable image, allows the fixed image at deploy time, then detects an unexpected process in the running Pod, sends an alert and deletes the Pod](../../images/rhacs-image-journey-animated.svg)

*All seven steps are in one picture, so you don't have to wait. The policies in this example are set to enforce. More about that below.*

## New to this? Words to know first

If Kubernetes itself is new to you, read [Start here](../../start-here.md) first.

| Word | Meaning |
|---|---|
| **Vulnerability (CVE)** | A known security hole in software, with a public number such as CVE-2021-44228 |
| **Image** | The packed app that a container is started from |
| **RBAC** | Rules for which user may do what |
| **SCC** | Security Context Constraints: rules for what a Pod may do on the node |
| **NetworkPolicy** | Rules for which Pods may talk to each other |
| **Admission** | The last check before something is created in the cluster |
| **Runtime** | While the container is running |

## Part 1: What OpenShift does by itself

![Diagram: customer traffic goes through the router to the Pods. Administrators and pipelines go through the API server, which checks login, RBAC and SCC. On the nodes, NetworkPolicy, SELinux and seccomp protect the Pods](../../images/openshift-security-layers.svg)

There are two separate ways in:

- **Customers** use the app. Their traffic goes through the router to the Pods. It never touches the API server.
- **Admins and pipelines** change the cluster. Their requests go to the API server.

| Control | What it does | Where it works |
|---|---|---|
| **OAuth login** | Checks who you are, for example against LDAP | Before the API server accepts you |
| **RBAC** | Checks if you may do this | API server |
| **SCC** | Refuses Pods that ask for too much, such as running as root | API server, when a Pod is created |
| **Audit log** | Records who did what | API server |
| **SELinux** | Keeps containers away from each other and from the node | Every node |
| **seccomp** | Blocks system calls that apps rarely need | Every node |
| **NetworkPolicy** | Limits which Pods can connect | The cluster network |

### Look at these controls yourself

```bash
oc auth can-i delete pods -n banking                    # may I do this?
oc adm policy who-can delete pods -n banking            # who may do this?
oc get pod <pod> -n banking -o yaml | grep openshift.io/scc    # which SCC was used?
oc get networkpolicy -n banking                         # any network rules?
```

Most apps should get `restricted-v2`. If you see `privileged` or `anyuid`, ask why.

### Example: only the payment service may reach the database

Without a NetworkPolicy, Pods in the cluster can normally reach each other, even from other projects. This one protects the database:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-payment-to-db
  namespace: banking
spec:
  podSelector:
    matchLabels:
      app: payment-db          # protect these Pods
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: payment-service   # only these may connect
      ports:
        - protocol: TCP
          port: 5432
```

This works for a database that runs as a Pod. If yours is outside the cluster, such as Amazon RDS, protect it with its own firewall rules.

## Part 2: What RHACS adds

![Diagram: Central, Scanner V4 and Central DB are installed once. Every protected cluster has a Sensor, an admission controller, and a Collector on each node](../../images/rhacs-components.svg)

| Part | Its job |
|---|---|
| **Central** | The portal you open in the browser. It keeps the policies and collects results from all clusters |
| **Scanner V4** | Finds known vulnerabilities in images. It can also run in the protected clusters |
| **Sensor** | Watches one cluster and reports to Central |
| **Admission controller** | Checks new workloads, and can refuse them |
| **Collector** | Runs on every node. Sees which programs start in containers, and their network connections |

### The five things it gives you

| Feature | In plain words |
|---|---|
| **Image scanning** | Lists the vulnerabilities in each image, and which ones have a fix |
| **Policies** | Rules such as "no fixable critical vulnerabilities". Many come ready-made |
| **Runtime detection** | Alerts when something unusual happens in a running container |
| **Network graph** | Draws which Pods talk to each other, and suggests NetworkPolicies |
| **Compliance** | Checks the cluster against standards such as CIS, NIST and PCI DSS |

## Part 3: The three stages

RHACS can check the same rule at three moments:

| Stage | When | What it can do if you enforce the policy |
|---|---|---|
| **Build** | In the pipeline | `roxctl` returns an error, so the pipeline fails |
| **Deploy** | When someone creates or changes a workload | The admission controller refuses it |
| **Runtime** | While the Pod is running | Deletes the Pod. Its Deployment then starts a new one |

**Finding a problem in the build is the cheapest.** Nothing is running yet, and no customer notices.

### In the pipeline

```bash
export ROX_ENDPOINT=<central-address>:443
export ROX_API_TOKEN=<token>            # keep it in the pipeline's secret store, never in Git

roxctl image scan  --image=registry.example.com/banking/payment:1.0    # list the vulnerabilities
roxctl image check --image=registry.example.com/banking/payment:1.0    # check against the policies
```

`scan` shows a list. `check` compares the image with your policies, and is the one that can stop a pipeline.

## Inform or enforce: the most important setting

Each policy has a **response method**:

| Setting | What happens |
|---|---|
| **Inform** | You get a violation in the list. **Nothing is blocked** |
| **Inform and enforce** | You get the violation, and RHACS also acts |

So installing RHACS isn't enough to block a vulnerable image. Somebody has to switch on enforcement for that policy, and for the cluster's admission controller.

**A safe way to start:**

1. Leave the policies on **Inform** for a few weeks.
2. Fix what they find, and tune the rules that raise false alarms.
3. Enforce in the **build** stage first.
4. Then enforce at **deploy**, one policy at a time. Tell the teams before you do.
5. Enforce at **runtime** last. Deleting a payment Pod can interrupt a customer.

## The banking example

A bank runs its payment service on OpenShift.

1. **Build.** RHACS finds a fixable critical vulnerability in `payment:1.0`, and the pipeline fails.
2. **Fix.** The team updates the package and builds `payment:1.1`. It passes.
3. **Deploy.** The API server checks RBAC and SCC. The RHACS admission controller checks its policies. The Pod starts.
4. **Run.** Weeks later, a crypto miner starts inside the Pod. Collector sees the new process, and RHACS sends an alert.
5. **Act.** The policy is set to enforce, so the Pod is deleted, and the Deployment starts a new one.

**The work isn't finished at step 5.** The new Pod uses the same image, so the attacker may come back the same way. Find out how they got in, change any passwords the Pod could read, and fix the hole.

Because the Pod is gone, its logs may be gone too. Send logs to a central place before you need them.

## Four common misunderstandings

**1. "RHACS blocks everything bad."** Only for policies you enforce. The admission controller can also be skipped: by default, if it doesn't answer in time, the request is let through.

**2. "RHACS enforces the network rules."** It suggests NetworkPolicies from the traffic it has seen. You review and apply them, and the cluster network enforces them. Test them first, because a payment that runs once a month may not be in that traffic.

**3. "The compliance report is green, so we are compliant."** The report checks technical settings. Standards such as PCI DSS also cover people, processes and documents.

**4. "The image was clean last month."** New vulnerabilities are published every day. An image that passed can fail today without any change, so keep scanning what is running.

## Is RHACS working?

RHACS usually runs in the `stackrox` namespace:

```bash
oc get pods -n stackrox
oc get daemonset collector -n stackrox       # READY should match DESIRED
```

| What you see | What it means |
|---|---|
| `sensor` isn't running | Central gets no news from this cluster |
| `collector` is missing on a node | No runtime detection on that node |
| `admission-control` isn't running | Workloads aren't checked at deploy time |

In the portal, **Platform Configuration > Clusters** shows the health of every cluster.

## The same idea in a bank branch

Now that the technical part is clear, here is a simple way to remember it. In a bank branch, **locks and badges** decide who may enter which room. **Guards and cameras** check what people bring in, and see what they do inside.

![Animated: in a bank branch, badges open only some doors, a guard checks bags, cameras watch the rooms, and a guard steps in at the vault](../../images/rhacs-bank-branch-animated.svg)

| In the branch | In the cluster |
|---|---|
| Badges and locked doors | **OpenShift:** RBAC, SCC, NetworkPolicy |
| Bag check at the entrance | **RHACS:** image scanning and admission |
| Cameras in the rooms | **RHACS:** Collector and runtime detection |
| Only writing a report, or stepping in | **Inform**, or **Inform and enforce** |

Locks without cameras: you don't notice when a badge is stolen. Cameras without locks: you watch the theft happen.

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
              OPENSHIFT + RHACS SECURITY FLOW: BUILD, DEPLOY, RUN
================================================================================

Example: a bank releases a new version of its payment service.
RHACS = Red Hat Advanced Cluster Security

[ 1. BUILD ]
============
Purpose: Find a vulnerable image before it reaches the cluster.

  DEVELOPER PUSHES CODE
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Build the Image                                                           │
│    - The CI pipeline builds payment:1.0 and pushes it to the registry.       │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Scan the Image                                                            │
│    - roxctl asks RHACS Central to check the image.                           │
│    - Scanner V4 compares its packages with known vulnerabilities (CVEs).     │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Compare with the Build Policies                                           │
│    - Example policy: no fixable critical vulnerabilities.                    │
│    - Possible results:                                                       │
│      (OK)   Pass    : No policy is broken. Exit code 0.                      │
│      (!)    Inform  : A policy is broken, but it only reports.               │
│      (X)    Enforce : A policy is broken. Exit code is not 0.                │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 4. Continue or Stop                                                          │
│    - If it passes: the pipeline goes on to deploy.                           │
│    - If it fails: the pipeline stops. The team updates the package and       │
│      builds payment:1.1.                                                     │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. DEPLOY ]
=============
Purpose: Check the request, and refuse a workload that isn't allowed.

  PIPELINE OR ADMIN SENDS THE DEPLOYMENT
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. API Server: Who Are You, and Are You Allowed?                             │
│    - Authentication: checks the login token.                                 │
│    - Authorization: RBAC checks if this user may create a Deployment here.   │
│    - The audit log records the request.                                      │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. RHACS Admission Controller                                                │
│    - Checks the Deployment against the deploy policies.                      │
│    - If a policy is set to enforce: the request is refused.                  │
│    - If a policy is set to inform: the request goes on, with a violation.    │
│    - By default, if this check doesn't answer in time, the request goes on.  │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. SCC Check                                                                 │
│    - OpenShift creates the Pods of the Deployment.                           │
│    - SCC refuses a Pod that asks for too much, such as running as root.      │
│    - The Deployment then exists, but its Pods are missing. Read the events.  │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 4. Pod Starts on a Worker Node                                               │
│    - The scheduler chooses a node, and the node pulls the image.             │
│    - SELinux keeps the container apart from the node and other containers.   │
│    - seccomp blocks risky system calls.                                      │
│    - NetworkPolicy limits which Pods may connect.                            │
└──────────────────────────────────────────────────────────────────────────────┘


[ 3. RUNTIME ]
==============
Purpose: Notice something unusual in a running container, and react.

  PAYMENT POD IS RUNNING
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Collector Watches the Node                                                │
│    - One Collector runs on every node.                                       │
│    - It sees which programs start, and which connections are made.           │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Sensor Checks the Runtime Policies                                        │
│    - Collector sends the events to Sensor, one per cluster.                  │
│    - Example: a crypto miner starts inside the payment Pod.                  │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Alert                                                                     │
│    - Sensor reports the violation to Central.                                │
│    - Central shows it in the portal, and can send it to email or a SIEM.     │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 4. React                                                                     │
│    - Inform : only the alert. The Pod keeps running.                         │
│    - Enforce: the Pod is deleted. Its Deployment starts a new one.           │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 5. Investigate and Fix                                                       │
│    - The new Pod uses the same image, so the hole is still there.            │
│    - Find out how the attacker came in, fix it, and build a new image.       │
│    - Change every password the Pod could read.                               │
│    - Go back to stage 1, BUILD.                                              │
└──────────────────────────────────────────────────────────────────────────────┘


================================================================================
                             OTHER USEFUL COMMANDS
================================================================================

[ oc auth can-i delete pods -n banking ]
----------------------------------------
Where it works: RBAC
* Answers yes or no: may I do this?
* Doesn't change anything.

[ oc get pod <pod> -n banking -o yaml | grep openshift.io/scc ]
---------------------------------------------------------------
Where it works: SCC
* Shows which SCC the Pod was given. Most apps should have restricted-v2.

[ oc get events -n banking ]
----------------------------
Where it works: Deploy stage
* Shows why a Pod wasn't created, for example because the SCC refused it.

[ oc get networkpolicy -n banking ]
-----------------------------------
Where it works: Cluster network
* Lists the rules. An empty list means Pods can normally reach each other.

[ roxctl image scan --image=<image> ]
-------------------------------------
Where it works: Build stage
* Lists the vulnerabilities in the image.

[ roxctl image check --image=<image> ]
--------------------------------------
Where it works: Build stage
* Compares the image with your policies. This one can stop a pipeline.

[ oc get pods -n stackrox ]
---------------------------
Where it works: RHACS itself
* Shows if Sensor, Collector and the admission controller are running.

================================================================================
```

## Check yourself

<details><summary>1. RHACS reports a critical vulnerability, but the Pod still starts. Why?</summary>

The policy is probably set to Inform, so it reports and doesn't block. Another possible reason: enforcement is off for the cluster's admission controller.
</details>

<details><summary>2. A Pod isn't allowed to run as root. Is that OpenShift or RHACS?</summary>

OpenShift. The SCC refuses it when the Pod is created, even if RHACS isn't installed.
</details>

<details><summary>3. RHACS deleted a Pod because of a crypto miner. A new Pod is running and healthy. Are you done?</summary>

No. The new Pod has the same image and the same hole. Find out how the attacker got in, fix it, and change the passwords the Pod could read.
</details>

## Remember this

- **OpenShift limits** what is allowed. **RHACS shows** what is risky, and what is really happening.
- Check in three stages: **build, deploy, runtime**. The earlier, the cheaper.
- **Inform** only reports. **Enforce** acts.
- Security isn't finished after installation. Somebody has to read the alerts and fix things.

## Read more

Checked against the RHACS 4.11 documentation. Menus and defaults can change between versions.

- [RHACS architecture](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.11/html/architecture/acs-architecture)
- [Using policies to provide security](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.11/html/operating/using-policies-to-provide-security)
- [Managing compliance](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.11/html/operating/managing-compliance)
