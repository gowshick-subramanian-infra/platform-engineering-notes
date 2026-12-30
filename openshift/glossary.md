# OpenShift words, explained simply

`OpenShift` · `Glossary` · `Beginner`

**Red Hat OpenShift is an enterprise platform for running applications, built on Kubernetes.** Banks, hospitals, telecom companies and governments use it to run important apps in their own data centres, in the cloud, or in both.

Kubernetes gives you the engine. OpenShift adds what a company needs around it, tested together and supported by Red Hat:

- **Security from the start:** apps don't run as root by default, and every user has to log in
- **One place to manage everything:** a web console for developers and administrators
- **Controlled updates:** the platform and the operating system of the nodes are updated together
- **Tools for daily work:** monitoring, routing and an image registry are part of the platform, and more can be added with Operators

These additions bring their own words, such as Route, Operator and SCC. This page explains them in simple sentences.

**New to Kubernetes?** Read the [Kubernetes words](../kubernetes/glossary.md) first. Pod, node, Service and Deployment mean the same in OpenShift, so they aren't repeated here.

![Animated: an OpenShift cluster with 20 numbered parts: oc, web console, OAuth login, ClusterVersion, ClusterOperator, OLM, Software Catalog, MachineConfig, MachineConfigPool, MachineSet, RHCOS, CRI-O, infra node, router, Route, project, SCC, Operator, BuildConfig and built-in registry. Users reach the Pods through the router, and a Pod that wants root is refused](../images/openshift-words-map-animated.svg)

*The picture moves by itself. All 20 words are listed at the bottom. Green dots are users' requests, and blue dots are images. Watch `web-2`: a Pod that wants root is refused.*

⭐ marks a very important word. Learn these before the others.

**Jump to:** [The 20 most important](#the-20-most-important-words) · [Kubernetes and OpenShift](#kubernetes-word-openshift-word) · [Apps and access](#apps-and-access) · [Platform and updates](#the-platform-and-its-updates) · [Nodes](#nodes) · [Operators](#operators) · [Images and builds](#images-and-builds) · [Security](#security) · [Monitoring and support](#monitoring-logs-and-support) · [Products](#product-names) · [Easy to mix up](#easy-to-mix-up) · [Short names](#short-names)

## The 20 most important words

![Drawing: 20 cards, each with a picture, an OpenShift word, its meaning, and what it is in plain Kubernetes](../images/openshift-words-cards.svg)

The numbers in the table are the same as in the pictures.

| # | Word | In simple words | Example |
|---|---|---|---|
| 1 | ⭐ **oc** | The command tool. It can do what `kubectl` can, and more | `oc get pods` |
| 2 | ⭐ **Web console** | The website where you see and manage the cluster | Find its address with `oc whoami --show-console` |
| 3 | **OAuth login** | Checks who you are, for example with your company account | You log in with your company name and password |
| 4 | ⭐ **ClusterVersion** | The version of the cluster, and the state of an update | `oc get clusterversion` |
| 5 | ⭐ **ClusterOperator** | Looks after one part of the platform, such as the console or the network | `oc get co` shows if one has a problem |
| 6 | **OLM** | Installs Operators and keeps them up to date (Operator Lifecycle Manager) | It updates your database Operator |
| 7 | ⭐ **Software Catalog** | The page where you choose Operators. Before 4.20 it was called **OperatorHub** | You install OpenShift GitOps from it |
| 8 | ⭐ **MachineConfig** | A change to the operating system of the nodes. **It usually restarts them** | Add a time server on all nodes |
| 9 | ⭐ **MachineConfigPool (MCP)** | A group of nodes that get the same MachineConfigs | `master` and `worker` |
| 10 | **MachineSet** | Keeps the right number of nodes, like a ReplicaSet for machines | "Keep 3 workers in this zone" |
| 11 | ⭐ **RHCOS** | Red Hat CoreOS, the operating system of the nodes. The cluster updates it, not you | You don't install packages on it by hand |
| 12 | **CRI-O** | The software that starts the containers | Like containerd in other clusters |
| 13 | **Infra node** | A worker node only for platform parts, such as the router and monitoring | Your apps stay on the other workers |
| 14 | ⭐ **Router** | Receives all traffic for the Routes, and sends it to the right app. It uses HAProxy | Also called **ingress controller** |
| 15 | ⭐ **Route** | Gives an app an address for users | `https://shop.apps.example.com` |
| 16 | ⭐ **Project** | A namespace with a few extras. One team or app works in it | `oc new-project shop` |
| 17 | ⭐ **SCC** | Decides what a Pod may do. By default, it may **not** run as root (Security Context Constraints) | An image that needs root doesn't work at once |
| 18 | ⭐ **Operator** | A program that looks after an app for you: install, update, repair | A PostgreSQL Operator |
| 19 | **BuildConfig** | Builds an image inside the cluster | From your Git repository |
| 20 | **Built-in registry** | Keeps images inside the cluster | Your BuildConfig saves its image there |

**In the picture, the SCC is on the node, to keep it simple.** In reality, it's checked earlier, when the Pod is created. A Pod that breaks the rules never reaches a node.

**How they work together, in one example**

1. You log in through **OAuth**, with **oc** or in the **web console**.
2. You create a **project** called `shop`.
3. A **BuildConfig** builds your image and saves it in the **built-in registry**.
4. You create a Deployment. The **SCC** checks its Pods, and **CRI-O** starts them on a **RHCOS** node.
5. You create a **Route**. Now users reach your app through the **router**.
6. Later, an administrator starts an update. The **ClusterOperators** update the platform, and the nodes restart one after another, **MachineConfigPool** by MachineConfigPool.

## Kubernetes word, OpenShift word

| In plain Kubernetes | In OpenShift | The difference |
|---|---|---|
| `kubectl` | `oc` | `oc` has extra commands, such as `oc login` and `oc new-project` |
| Namespace | Project | A project is a namespace. OpenShift adds a request step and default rules |
| Ingress | Route | You can use both. OpenShift turns an Ingress into a Route |
| Ingress controller you install | Router | Installed from the start |
| Pod Security Admission | SCC | OpenShift uses both. The SCC is usually the one that stops your Pod |
| Dashboard you install | Web console | Installed from the start |
| Prometheus you install | Monitoring | Installed from the start |
| Any Linux on the nodes | RHCOS | The cluster manages and updates it |
| Update by your own steps | ClusterVersion | One command or one click starts the update |

More: [OpenShift vs Kubernetes](concepts/openshift-vs-kubernetes.md)

## Apps and access

| Word | In simple words |
|---|---|
| ⭐ **Route** | The address of an app for users |
| **Edge**, **re-encrypt**, **passthrough** | Where the encryption of a Route ends: at the router, at the router and again at the app, or only at the app |
| **Apps domain** | The common ending of all app addresses, such as `*.apps.example.com` |
| **OVN-Kubernetes** | Builds the Pod network in OpenShift |
| **DeploymentConfig** | The old way to run apps. **Deprecated since 4.14.** Use a Deployment |
| **Template** | A file with several objects and places to fill in. Helm is used more today |

## The platform and its updates

| Word | In simple words |
|---|---|
| ⭐ **ClusterOperator (CO)** | Looks after one part of the platform. There are about 30 |
| **Available**, **Progressing**, **Degraded** | The state of a ClusterOperator: it works, it's changing, or it has a problem |
| **CVO** | Carries out the update of the platform (Cluster Version Operator) |
| ⭐ **Channel** | Which updates you're offered, such as `stable-4.22` or `fast-4.22` |
| **EUS** | A version with longer support (Extended Update Support) |
| **Pull secret** | Your key to download images from Red Hat. **Keep it private** |
| **kubeadmin** | The first administrator after the installation. Replace it with real users |
| **Disconnected cluster** | A cluster without internet. It gets its images from your own registry |

Before you update: [OpenShift 4 vs 5](concepts/openshift-4-vs-5.md)

## Nodes

| Word | In simple words |
|---|---|
| ⭐ **MCO** | Carries out MachineConfigs on the nodes (Machine Config Operator) |
| **UPDATED**, **UPDATING**, **DEGRADED** | The state of a MachineConfigPool in `oc get mcp` |
| **Machine** | One node, seen as something the cluster can create and delete |
| **MachineHealthCheck** | Replaces a machine that stays broken |
| **ClusterAutoscaler** | Adds and removes nodes when needed |
| ⭐ **oc debug node** | Opens a shell on a node, without SSH |

## Operators

| Word | In simple words |
|---|---|
| ⭐ **Operator** | A program that looks after an app |
| **Subscription** | "I want this Operator, and these updates" |
| **CSV** | The installed version of an Operator (ClusterServiceVersion). Look here if an installation is stuck |
| **InstallPlan** | The list of what will be installed. Sometimes you have to approve it |
| **OperatorGroup** | In which projects an Operator may work |
| **CatalogSource** | Where the list of Operators comes from |

## Images and builds

| Word | In simple words |
|---|---|
| **ImageStream** | Follows the versions of an image, so an app can notice a new one |
| **S2I** | Builds an image from your source code, without a Dockerfile (Source-to-Image) |
| **Quay** | Red Hat's registry, as a website (`quay.io`) and as a product |
| **UBI** | Free base images from Red Hat (Universal Base Image) |
| **IDMS** | "Take this image from our own registry instead" (ImageDigestMirrorSet) |

## Security

| Word | In simple words |
|---|---|
| ⭐ **restricted-v2** | The default SCC. No root, few rights |
| **anyuid** | An SCC that allows any user, also root. Give it only when there's no other way |
| **privileged** | An SCC that allows almost everything. **Dangerous** |
| ⭐ **Random user ID** | OpenShift starts containers with a high user number, such as `1000680000`. So an image must not expect a fixed user |
| **Identity provider** | Where the users come from, such as Active Directory or GitHub |
| **cluster-admin** | The role that may do everything |

More: [OpenShift security and RHACS](design/openshift-and-rhacs-security.md)

## Monitoring, logs and support

| Word | In simple words |
|---|---|
| ⭐ **Cluster monitoring** | Prometheus and Alertmanager, installed from the start. Look under **Observe** in the console |
| **User workload monitoring** | The same for your own apps. An administrator switches it on |
| **OpenShift Logging** | Collects logs in one place. You install it as an Operator |
| ⭐ **must-gather** | Collects data about the cluster for Red Hat support: `oc adm must-gather` |

## Product names

| Name | In simple words |
|---|---|
| ⭐ **OCP** | OpenShift Container Platform: the OpenShift you install and run yourself |
| ⭐ **ROSA** | OpenShift as a service on AWS |
| **ARO** | OpenShift as a service on Azure |
| **OKD** | The free community version, without Red Hat support |
| **OpenShift Local** | A small OpenShift for your own computer. Good for practice |
| **Hosted control planes** | The control planes of many clusters run as Pods in another cluster |
| ⭐ **OpenShift GitOps** | Argo CD, supported by Red Hat |
| **OpenShift Pipelines** | Tekton, supported by Red Hat, for CI/CD |
| **OpenShift Virtualization** | Runs virtual machines next to your containers |
| **OpenShift Data Foundation (ODF)** | Storage inside the cluster, based on Ceph |
| **RHACM** | Manages many clusters from one place (Advanced Cluster Management) |
| **RHACS** | Finds security problems in images and running Pods (Advanced Cluster Security) |

## Easy to mix up

| These two | The difference |
|---|---|
| **Route** and **router** | The Route is the rule: "this address goes to this app". The router is the program that does it |
| **Route** and **Service** | A Service works inside the cluster. A Route lets users in |
| **Project** and **namespace** | Almost the same. Use `oc new-project` for a new one |
| **ClusterOperator** and **Operator** | Part of the platform. An extra that you add |
| **MachineConfig** and **MachineSet** | Changes the system on the nodes. Changes the number of nodes |
| **SCC** and **RBAC** | What a **Pod** may do. What a **person or an app** may do in the cluster |
| **OCP** and **ROSA** | You run it yourself. Red Hat and AWS run it for you |
| **RHACM** and **RHACS** | Manages many clusters. Looks after security |

## Short names

| Short | Long |
|---|---|
| `co` | clusteroperators |
| `mcp` | machineconfigpools |
| `mc` | machineconfigs |
| `bc` | buildconfigs |
| `is` | imagestreams |
| `csv` | clusterserviceversions |
| `sub` | subscriptions |

All the [Kubernetes short names](../kubernetes/glossary.md#short-names) work too.

## Look at them in your cluster

```bash
oc whoami --show-console      # address of the web console
oc get clusterversion         # version and update
oc get co                     # is every part of the platform healthy?
oc get mcp                    # are the nodes up to date?
oc get routes -A              # all app addresses
oc explain route.spec         # what can I write in a Route?
```

These commands only read. They change nothing. For some of them you need administrator rights.

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                     OPENSHIFT: HOW THE WORDS FIT TOGETHER
================================================================================

[ 1. YOU START AN APP ]
=======================
Purpose: From the login to a running Pod.

  YOU LOG IN
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. oc or Web Console                                                         │
│    - OAuth checks who you are.                                               │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Project                                                                   │
│    - oc new-project shop                                                     │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Image                                                                     │
│    - A BuildConfig builds it. The built-in registry keeps it.                │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 4. SCC                                                                       │
│      Allowed : CRI-O starts the Pod on a RHCOS node                          │
│      Refused : the Pod isn't created. Read the events                        │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. USERS REACH THE APP ]
==========================
Purpose: From the browser to the Pod.

  A USER OPENS THE ADDRESS
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Router                                                                    │
│    - Receives the request.                                                   │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Route                                                                     │
│    - "This address goes to that Service."                                    │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Service and Pod                                                           │
│    - The app answers.                                                        │
└──────────────────────────────────────────────────────────────────────────────┘


[ 3. THE PLATFORM STAYS HEALTHY ]
=================================
Purpose: Three checks.

  AN ADMINISTRATOR LOOKS
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Version                                                                   │
│    - oc get clusterversion                                                   │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Platform Parts                                                            │
│    - oc get co                                                               │
│      Degraded True : this part has a problem                                 │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Nodes                                                                     │
│    - oc get mcp                                                              │
│      UPDATING True : the nodes are changing now. Wait                        │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

## Check yourself

<details><summary>1. Your image works in Docker, but in OpenShift it says <code>Permission denied</code>. Which word explains it?</summary>

SCC. By default, the container runs with a random user, not as root. The best fix is to change the image.
</details>

<details><summary>2. You want users to open your app in a browser. What do you create?</summary>

A Service, and a Route that points to it.
</details>

<details><summary>3. After an update, the web console doesn't work. What do you check first?</summary>

<code>oc get co</code>. It shows if the ClusterOperator <code>console</code> is <code>Degraded</code>.
</details>

## Read next

1. [OpenShift vs Kubernetes](concepts/openshift-vs-kubernetes.md)
2. [Startup, liveness and readiness probes](concepts/health-probes.md)
3. [Kubernetes words](../kubernetes/glossary.md)
