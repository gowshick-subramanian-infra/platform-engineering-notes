# Kubernetes and OpenShift words, explained simply

`Kubernetes` · `OpenShift` · `Glossary` · `Beginner`

Kubernetes has a lot of special words. This page explains them in one or two simple sentences each.

**How to use it:** learn the 20 words in the picture first. Then use the rest like a dictionary. Press `Ctrl+F` (or `Cmd+F` on a Mac) and type the word you're looking for.

![Animated: a cluster with 20 numbered parts. Control plane with API server, etcd, scheduler and controller manager. Nodes with kubelet, container runtime, kube-proxy, Pods and containers. Around them Deployment, Service, Ingress or Route, ConfigMap and Secret, storage, CoreDNS, the registry and kubectl or oc. Traffic moves from the users to the Pods, and a broken Pod is replaced](images/glossary-map-animated.svg)

*The picture moves by itself. All 20 words are listed at the bottom. Green dots are users' requests, blue dots are images on their way to a node. Watch `web-3`: it breaks, and is replaced.*

⭐ marks a very important word. Learn these before the others.

**Jump to:** [The 20 most important](#the-20-most-important-words) · [Cluster](#the-cluster-and-its-parts) · [Running apps](#running-apps) · [Settings and storage](#settings-and-storage) · [Network](#network) · [CPU, memory and nodes](#cpu-memory-and-choosing-a-node) · [Health and status](#health-and-status) · [Security](#security-and-access) · [Releases and tools](#releases-and-tools) · [Monitoring](#monitoring-and-logs) · [OpenShift only](#only-in-openshift) · [Easy to mix up](#easy-to-mix-up) · [Short names](#short-names)

## The 20 most important words

The same words as a fixed picture, to save or print:

![Drawing: 20 cards, each with a picture, a Kubernetes word and its meaning, coloured by where it belongs: control plane, node, your app, cluster and network, or outside the cluster](images/glossary-cards.svg)

And with an example for each. The numbers are the same in all three places.

| # | Word | In simple words | Example |
|---|---|---|---|
| 1 | ⭐ **Cluster** | A group of computers that work together as one | A bank has one cluster for tests and one for production |
| 2 | ⭐ **Control plane** | The brain of the cluster. Numbers 3 to 6 are its parts | Usually three nodes, so one may fail |
| 3 | ⭐ **API server** | The front door. Every command and every part of the cluster talks to it | `kubectl get pods` asks the API server |
| 4 | ⭐ **etcd** | The memory. A small database where everything is saved. **No backup of etcd means no way back** if it's lost | Your Deployments, Secrets and settings |
| 5 | ⭐ **Scheduler** | Chooses a node for each new Pod | "`worker-2` has enough free memory" |
| 6 | ⭐ **Controller manager** | Compares what you want with what exists, and corrects it | You want 3 Pods, but there are 2: it adds one |
| 7 | ⭐ **Node** | One computer in the cluster. It can be a real server or a virtual machine | `worker-1` |
| 8 | ⭐ **Kubelet** | A program on every node. It starts the Pods and watches them | It runs the health checks |
| 9 | ⭐ **Container runtime** | The software that really starts the containers | containerd, or CRI-O in OpenShift |
| 10 | ⭐ **kube-proxy** | Helps traffic for a Service find the right Pod. Some clusters use something else | OpenShift uses OVN-Kubernetes for this |
| 11 | ⭐ **Pod** | The smallest thing Kubernetes runs. Your app is inside | One copy of a web shop |
| 12 | ⭐ **Container** | The running app, with everything it needs. It's started from an **image** | `nginx`, a payment API |
| 13 | ⭐ **Deployment** | You say how many Pods you want. It keeps that number | "Keep 3 copies running" |
| 14 | ⭐ **Service** | One fixed address for all Pods of an app. Pods come and go, the address stays | `http://payment` |
| 15 | ⭐ **Ingress** or **Route** | Lets users in from outside the cluster. A Route is OpenShift's own version | `https://shop.example.com` |
| 16 | ⭐ **ConfigMap** and **Secret** | Settings (ConfigMap) and passwords (Secret) for an app, kept outside the image | A database address and its password |
| 17 | ⭐ **Storage: PV** and **PVC** | Keeps data when a Pod is gone. PV is the storage, PVC is the request for it | "I need 10 GB for my database" |
| 18 | ⭐ **CoreDNS** | The phone book inside the cluster. It turns a name into an address | `payment` → `10.96.14.7` |
| 19 | ⭐ **Registry** | The place where images are kept | Docker Hub, Quay. OpenShift also has one inside the cluster |
| 20 | ⭐ **kubectl** or **oc** | The tool you type commands into. `oc` is for OpenShift | `kubectl get pods` |

**How they work together, in one example**

1. You type `kubectl apply`. The **API server** receives it, and **etcd** saves it.
2. The **controller manager** sees that Pods are missing, and creates them.
3. The **scheduler** chooses a **node** for each Pod.
4. The **kubelet** on that node tells the **container runtime** to download the image from the **registry** and start the **container**.
5. Users come in through the **Ingress** or **Route**. The **Service** sends them to a **Pod** that is ready.

## The cluster and its parts

| Word | In simple words |
|---|---|
| ⭐ **Kubernetes** | Software that runs apps on many computers, and keeps them running. Short: **K8s** (8 letters between K and s) |
| ⭐ **OpenShift** | Red Hat's platform. It's Kubernetes, plus a web console, stricter security and many tools |
| ⭐ **Worker node** | A node where your apps run |
| **Control plane node** | A node where the brain of the cluster runs. Older texts say "master" |
| ⭐ **API server** | The front door. Every command and every part of the cluster talks to it |
| ⭐ **etcd** | The memory of the cluster. A small database where everything is saved |
| ⭐ **Scheduler** | Chooses a node for each new Pod |
| **Controller** | A program that compares what you want with what exists, and corrects it |
| ⭐ **Controller manager** | Runs many of these controllers in one place |
| ⭐ **Kubelet** | A program on every node. It starts the containers and watches them |
| ⭐ **kube-proxy** | A program on the nodes that sends Service traffic to the right Pods. Some clusters use something else |
| ⭐ **Container runtime** | The software that really starts containers, such as containerd or CRI-O |
| ⭐ **Namespace** | A separate area in the cluster, for one team or app. OpenShift calls it a **project** |
| **Object** or **resource** | Anything you create in Kubernetes: a Pod, a Service, a Secret |
| ⭐ **YAML** | The text format in which you write what you want. See [How to read YAML](start-here.md#how-to-read-yaml) |
| **Manifest** | A YAML file that describes one or more objects |
| **Desired state** | What you want, such as "3 Pods". Kubernetes works until it's true |
| **Self-healing** | Kubernetes replaces broken Pods by itself. See [What happens when you delete a Pod?](kubernetes/concepts/what-happens-when-you-delete-a-pod.md) |
| **Context** | Which cluster and user your `kubectl` is using now. **Check it before you delete something** |
| **kubeconfig** | The file with the addresses and logins of your clusters. Keep it private |

## Running apps

| Word | In simple words |
|---|---|
| ⭐ **Image** | The packed app. A container is started from it |
| ⭐ **Registry** | The place where images are kept, such as Docker Hub or Quay |
| **Tag** | The version of an image, such as `:1.28` |
| ⭐ **ReplicaSet** | Counts the Pods and keeps the number right. A Deployment creates it for you |
| ⭐ **Replica** | One of several equal Pods |
| ⭐ **StatefulSet** | Like a Deployment, but each Pod keeps its own name and storage. For databases |
| ⭐ **DaemonSet** | Runs one Pod on every node, or on chosen nodes. For log and monitoring agents |
| ⭐ **Job** | Runs a task once, until it's done |
| **CronJob** | Runs a Job at certain times, such as every night at 2:00 |
| **Init container** | Runs first and prepares something. The app starts after it |
| **Sidecar** | A helper container next to the app, in the same Pod |
| **Static Pod** | A Pod that the kubelet starts from a file on the node. The control plane often runs this way |
| ⭐ **Label** | A tag on an object, such as `app=web` |
| ⭐ **Selector** | Finds objects by their labels. See [Labels and selectors](kubernetes/concepts/labels-and-selectors.md) |
| **Annotation** | Extra information on an object. Selectors can't search it |

## Settings and storage

| Word | In simple words |
|---|---|
| **Environment variable** | A setting that the app reads when it starts, such as `DB_HOST=orders-db` |
| ⭐ **ConfigMap** | Settings that aren't secret |
| ⭐ **Secret** | Passwords, keys and certificates. **Base64 isn't encryption**: anyone who may read the Secret can read the password |
| **Volume** | A folder for a Pod. Some keep the data, some don't |
| **emptyDir** | An empty folder for a Pod. **It's deleted together with the Pod** |
| ⭐ **PersistentVolume (PV)** | A piece of real storage in the cluster. The data stays when the Pod is gone |
| ⭐ **PersistentVolumeClaim (PVC)** | A request for storage: "I need 10 GB" |
| **StorageClass** | The type of storage, such as fast or cheap. It can create PVs by itself |
| **CSI driver** | Connects Kubernetes to a storage system |
| **Access mode** | Who may use the volume: one node (`ReadWriteOnce`) or many (`ReadWriteMany`) |

## Network

| Word | In simple words |
|---|---|
| ⭐ **Service** | One fixed address for a group of Pods |
| ⭐ **ClusterIP** | A Service that works only inside the cluster. This is the default |
| **NodePort** | A Service that you reach through a port on every node |
| **LoadBalancer** | A Service with its own outside address, usually from a cloud |
| **Endpoint** | The address of one Pod behind a Service |
| ⭐ **Ingress** | Rules for traffic from outside: "this address goes to that Service". It still works, but gets no new features |
| **Ingress controller** | The program that carries out these rules. The well-known **Ingress NGINX** was retired in March 2026, so choose another one |
| **Gateway API** | The newer way to let traffic in. Recommended for new setups |
| **CNI plugin** | The software that builds the Pod network, such as Calico or Cilium. OpenShift uses OVN-Kubernetes |
| ⭐ **DNS** and **CoreDNS** | DNS turns a name into an address. Inside the cluster, **CoreDNS** does it, so apps can use `http://payment` |
| ⭐ **NetworkPolicy** | A firewall for Pods: who may talk to whom |
| **Port** and **targetPort** | `port` is where the Service listens. `targetPort` is where the app listens |
| **TLS** | Encryption for traffic. It's what makes `https` |
| **Service mesh** | Extra software that controls and encrypts traffic between apps, such as Istio |

## CPU, memory and choosing a node

| Word | In simple words |
|---|---|
| ⭐ **Request** | CPU and memory reserved for a container. The scheduler uses it to choose a node |
| ⭐ **Limit** | The most a container may use. Too much CPU: slow. Too much memory: stopped |
| **Millicore (`m`)** | A thousandth of a CPU. `500m` is half a CPU |
| **Mi**, **Gi** | Units for memory. `512Mi` is about half a gigabyte |
| **QoS class** | How safe a Pod is when its node runs out of memory. `BestEffort` goes first, `Guaranteed` last |
| ⭐ **ResourceQuota** | The most a whole namespace may use |
| **LimitRange** | Default and maximum values for each container in a namespace |
| **nodeSelector** | "Run only on nodes with this label" |
| **Affinity** | Finer rules: which nodes a Pod likes, and which Pods should be together or apart |
| ⭐ **Taint** | A mark on a node: "stay away, unless you're allowed" |
| ⭐ **Toleration** | The permission on a Pod to ignore a taint |
| **HPA** | Adds or removes Pods when the load changes (Horizontal Pod Autoscaler) |
| **Cluster autoscaler** | Adds or removes nodes |
| **Cordon** | Close a node for new Pods. The running ones stay |
| ⭐ **Drain** | Move all Pods away from a node, for example before an update |
| **PodDisruptionBudget (PDB)** | "Keep at least 2 Pods running" while nodes are drained |

## Health and status

| Word | In simple words |
|---|---|
| ⭐ **Readiness probe** | "May this Pod get traffic?" If it fails: no traffic |
| ⭐ **Liveness probe** | "Is the app still working?" If it fails: restart |
| **Startup probe** | "Has the app finished starting?" For slow apps. See [Probes](openshift/concepts/health-probes.md) |
| ⭐ **Event** | A short message from the cluster about what happened, such as "no node has enough memory" |
| ⭐ **Log** | What the app writes while it runs. See [Read Pod logs](kubernetes/how-to/read-pod-logs.md) |
| **Phase** | How far a Pod is in its life: Pending, Running, Succeeded or Failed. See [Pod lifecycle](kubernetes/concepts/pod-lifecycle.md) |

**Words in the `STATUS` column**

| You see | In simple words | Help |
|---|---|---|
| ⭐ `Running` | The container runs. Check `READY` too | |
| ⭐ `Pending` | It can't start yet. Often there's no node with enough room | [Pod stuck in Pending](kubernetes/production-issues/pod-stuck-in-pending.md) |
| `ContainerCreating` | The node downloads the image and prepares the container | |
| ⭐ `ImagePullBackOff` | The image can't be downloaded | [ErrImagePull](kubernetes/production-issues/errimagepull.md) |
| ⭐ `CrashLoopBackOff` | The app starts and stops, again and again | [CrashLoopBackOff](kubernetes/production-issues/crashloopbackoff.md) |
| ⭐ `OOMKilled` | It used too much memory, and was stopped | [CPU and memory problems](kubernetes/production-issues/high-cpu-and-memory.md) |
| `Evicted` | The node was too full, and removed the Pod | [CPU and memory problems](kubernetes/production-issues/high-cpu-and-memory.md) |
| `Completed` | The task is done. Normal for a Job | |
| `Terminating` | The Pod is being deleted | [Pod lifecycle](kubernetes/concepts/pod-lifecycle.md) |

## Security and access

| Word | In simple words |
|---|---|
| **Authentication** | "Who are you?" |
| **Authorization** | "What may you do?" |
| ⭐ **RBAC** | The rules for who may do what (role-based access control) |
| **Role** and **ClusterRole** | A list of permissions: for one namespace, or for the whole cluster |
| **RoleBinding** and **ClusterRoleBinding** | Gives these permissions to a user, a group or an app |
| ⭐ **ServiceAccount** | An identity for an app, not for a person |
| **Security context** | Security settings of a Pod, such as "don't run as root" |
| ⭐ **root** | The user who may do everything on a machine. Containers shouldn't use it |
| **Pod Security Admission** | Refuses Pods that aren't safe enough |
| **Admission controller** | Checks or changes every new object before it's saved |
| **Certificate** | A file that proves who a server is. **It has an end date**, so watch it |

## Releases and tools

| Word | In simple words |
|---|---|
| ⭐ **Rollout** | Changing from one version of an app to the next |
| ⭐ **Rolling update** | Replaces the Pods a few at a time, so users notice nothing. See [Rolling update failure](kubernetes/production-issues/rolling-update-failure.md) |
| ⭐ **Rollback** | Going back to the version before |
| **Blue-green** | Run the old and new version side by side, then switch |
| **Canary** | Give the new version to a few users first |
| ⭐ **Helm** | Installs apps from ready-made packages |
| **Chart** | A Helm package |
| **Kustomize** | Changes YAML for test and production without copying it. Built into `kubectl` |
| ⭐ **CI/CD** | Automatic building, testing and releasing of an app |
| ⭐ **GitOps** | Git holds the wanted state, and a tool copies it to the cluster. Examples: Argo CD, Flux |
| ⭐ **Operator** | A program that looks after a complicated app for you, such as a database |
| **CRD** | Adds a new type of object to Kubernetes (CustomResourceDefinition). Operators use it |
| **CR** | One object of such a new type (custom resource) |

## Monitoring and logs

| Word | In simple words |
|---|---|
| **Metric** | A number over time, such as CPU use |
| ⭐ **Prometheus** | Collects metrics |
| **Grafana** | Draws graphs from them |
| **Alertmanager** | Sends a message when something is wrong |
| **metrics-server** | Gives the numbers for `kubectl top` and for autoscaling |
| **Loki**, **Elasticsearch** | Keep logs from many Pods in one place, so you can search them |

## Only in OpenShift

| Word | In simple words | In plain Kubernetes |
|---|---|---|
| ⭐ **oc** | The command tool. It can do everything `kubectl` can, and more | `kubectl` |
| ⭐ **Project** | A namespace with a few extras | Namespace |
| ⭐ **Route** | Gives an app an address for users | Ingress or Gateway API |
| **Router** | Receives the traffic for the Routes. It uses HAProxy | Ingress controller |
| ⭐ **SCC** | Decides what a Pod may do, such as running as root (Security Context Constraints) | Pod Security Admission |
| ⭐ **Web console** | The website where you manage the cluster | You add one |
| ⭐ **ClusterOperator** | Looks after one part of the platform. Check them with `oc get co` | |
| **ClusterVersion** | The version of the cluster, and the state of an update | |
| ⭐ **Software Catalog** | The page in the console where you install Operators. Before 4.20 it was called **OperatorHub** | |
| **OLM** | Installs and updates Operators (Operator Lifecycle Manager) | You can add it |
| **RHCOS** | Red Hat CoreOS, the operating system of the nodes. The cluster updates it | Any Linux |
| **CRI-O** | The container runtime | Often containerd |
| **MachineConfig** | A change to the operating system of the nodes. **It usually restarts them** | |
| **MachineConfigPool (MCP)** | A group of nodes that get the same MachineConfigs. Check with `oc get mcp` | |
| **MachineSet** | Keeps the right number of nodes, like a ReplicaSet for machines | |
| **Infra node** | A node for platform parts, such as the router and monitoring | |
| **ImageStream** | Follows the versions of an image | |
| **BuildConfig** | Builds an image inside the cluster | A CI tool |
| **S2I** | Builds an image from source code, without a Dockerfile (Source-to-Image) | |
| **DeploymentConfig** | The old way to run apps. **Deprecated since 4.14.** Use a Deployment | Deployment |
| **OpenShift GitOps** | Argo CD, supported by Red Hat | Argo CD |
| **OpenShift Pipelines** | Tekton, supported by Red Hat | Tekton |
| **must-gather** | Collects data about the cluster for Red Hat support | |
| **ROSA**, **ARO** | OpenShift as a managed service: on AWS (ROSA) and on Azure (ARO) | EKS, AKS |
| **OpenShift Local** | A small OpenShift for your own computer | minikube, kind |

More: [OpenShift vs Kubernetes](openshift/concepts/openshift-vs-kubernetes.md)

## Easy to mix up

| These two | The difference |
|---|---|
| **Image** and **container** | The image is the packed app. The container is the app running |
| **Pod** and **container** | A Pod is the box. One or more containers are inside |
| **Pod** and **node** | A node is a computer. Pods run on it |
| **Deployment** and **ReplicaSet** | You create the Deployment. It creates the ReplicaSet, which counts the Pods |
| **Deployment** and **StatefulSet** | Equal Pods for web apps. Pods with fixed names and storage for databases |
| **Service** and **Ingress** | A Service connects Pods inside. Ingress lets users in from outside |
| **ConfigMap** and **Secret** | Normal settings. Passwords and keys |
| **PV** and **PVC** | PV is the storage. PVC is the request for it |
| **Request** and **limit** | What's reserved. The most it may use |
| **Liveness** and **readiness** | Fails: restart. Fails: no traffic |
| **Label** and **annotation** | You can search by labels. You can't search by annotations |
| **Taint** and **toleration** | A taint is on the node. A toleration is on the Pod |
| **Role** and **RoleBinding** | The list of permissions. Who gets them |
| **Restart** and **new Pod** | A restart keeps the Pod. A new Pod has a new IP address and an empty log |
| **Kubernetes** and **Docker** | Docker builds and runs containers on one computer. Kubernetes runs them on many |

## Short names

You can type the short name instead of the long one: `kubectl get po` is the same as `kubectl get pods`.

| Short | Long | Short | Long |
|---|---|---|---|
| `po` | pods | `pv` | persistentvolumes |
| `deploy` | deployments | `pvc` | persistentvolumeclaims |
| `rs` | replicasets | `sc` | storageclasses |
| `sts` | statefulsets | `ing` | ingresses |
| `ds` | daemonsets | `netpol` | networkpolicies |
| `cj` | cronjobs | `sa` | serviceaccounts |
| `svc` | services | `hpa` | horizontalpodautoscalers |
| `cm` | configmaps | `pdb` | poddisruptionbudgets |
| `ns` | namespaces | `quota` | resourcequotas |
| `no` | nodes | `ev` | events |

In OpenShift there are also `co` (clusteroperators), `mcp` (machineconfigpools), `bc` (buildconfigs) and `is` (imagestreams).

Secrets, Jobs and Roles have no short name.

## Look it up in the cluster

Kubernetes can explain its own words:

```bash
kubectl explain pod                    # what is a Pod?
kubectl explain pod.spec.containers    # what can I write there?
kubectl api-resources                  # all types of objects, with their short names
```

In OpenShift, use `oc` in place of `kubectl`.

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                           HOW THE WORDS FIT TOGETHER
================================================================================

[ 1. YOU START AN APP ]
=======================
Purpose: From your command to a running app.

  YOU TYPE A COMMAND
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. kubectl or oc                                                             │
│    - Sends your YAML to the API server.                                      │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Control Plane                                                             │
│    - API server receives it, etcd saves it, scheduler finds a node.          │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Deployment > ReplicaSet > Pods                                            │
│    - Keeps the right number of Pods.                                         │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 4. Node                                                                      │
│    - The kubelet downloads the image and starts the container.               │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. USERS REACH THE APP ]
==========================
Purpose: From the browser to the container.

  A USER OPENS THE WEBSITE
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Ingress or Route                                                          │
│    - Lets the user in.                                                       │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Service                                                                   │
│    - Sends the request to a Pod that is Ready.                               │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Pod                                                                       │
│    - The container answers.                                                  │
└──────────────────────────────────────────────────────────────────────────────┘


[ 3. WHAT THE APP NEEDS ]
=========================
Purpose: Three things around the Pod.

  THE POD STARTS
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Settings                                                                  │
│      ConfigMap : normal settings                                             │
│      Secret    : passwords and keys                                          │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Storage                                                                   │
│      PVC : the request      PV : the storage                                 │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. CPU and Memory                                                            │
│      Request : reserved     Limit : the most it may use                      │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

## Check yourself

<details><summary>1. Your app needs a database password. Where do you put it?</summary>

In a Secret. A ConfigMap is only for settings that aren't secret.
</details>

<details><summary>2. Users open <code>https://shop.example.com</code>. What are the stations on the way to your app?</summary>

Ingress or Route, then the Service, then a Pod, and in it the container.
</details>

<details><summary>3. You want three copies of a web app. Do you create three Pods?</summary>

No. You create one Deployment with <code>replicas: 3</code>. It creates the Pods, and replaces them if one is lost.
</details>

## Read next

1. [Start here](start-here.md): YAML, the first commands, and where to practise
2. [What happens after `kubectl apply`?](kubernetes/concepts/deployment-flow-food-delivery.md)
3. [Pod lifecycle](kubernetes/concepts/pod-lifecycle.md)
