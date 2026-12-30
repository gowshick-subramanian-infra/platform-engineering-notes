# OpenShift vs Kubernetes: what's the difference?

`OpenShift` · `Kubernetes` · `Concept` · `Beginner`

**OpenShift is Kubernetes,** with extra tools, stricter security and Red Hat support around it. What you know about Pods, Deployments and Services works on both.

## Comparison

![Table: Kubernetes and OpenShift compared by platform, installation, web console, security, networking, CI/CD, monitoring, registry, node system and support](../../images/openshift-vs-kubernetes.svg)

| | Kubernetes | Red Hat OpenShift |
|---|---|---|
| **Platform** | Open source, from the CNCF | Enterprise platform built on Kubernetes |
| **Installation** | kubeadm, or managed: EKS, AKS, GKE | Assisted Installer, IPI, UPI, agent-based. Managed: ROSA, ARO |
| **Web console** | Optional, such as Headlamp | Built in |
| **Security** | RBAC and Pod Security, which you configure | Stricter from the start, with SCC |
| **Networking** | You choose: Calico, Cilium, Flannel | OVN-Kubernetes by default |
| **Access from outside** | Gateway API or Ingress, with a controller you add | Routes, with a router included |
| **CI/CD** | You add tools: Jenkins, Argo CD | Add-ons: OpenShift Pipelines (Tekton) and GitOps (Argo CD) |
| **Monitoring** | You add Prometheus and Grafana | Prometheus and Alertmanager built in, with dashboards in the console |
| **Image registry** | You add one: Harbor, or a cloud registry | Internal registry included. Quay is a separate product |
| **Node system** | Any supported Linux | RHCOS, updated together with the cluster |
| **Support** | Community, or your vendor | Red Hat subscription |

Managed services such as EKS also include some of these parts, so the Kubernetes column is about a cluster that you build yourself.

## What do you get, and what do you add?

![Animated: on Kubernetes you add network, console, monitoring, registry, outside access and CI/CD one by one. On OpenShift most of these come with the cluster, and CI/CD is an add-on](../../images/openshift-vs-kubernetes-animated.svg)

## Good to know

- **Grafana isn't part of OpenShift's monitoring any more.** It was removed in 4.11.
- **The Kubernetes Dashboard is retired.** It was archived in January 2026. Headlamp is the suggested replacement.
- **The internal registry may be off.** On bare metal and some other platforms, you must give it storage and switch it on.
- **CI/CD isn't there on the first day.** An administrator installs the Pipelines and GitOps operators.

## The same job on both

| Job | Kubernetes | OpenShift |
|---|---|---|
| Deploy a file | `kubectl apply -f app.yaml` | `oc apply -f app.yaml` |
| Make a workspace | `kubectl create namespace dev` | `oc new-project dev` |
| Open an app to users | Create an Ingress or HTTPRoute | `oc create route edge web --service=web` |
| Log in | A kubeconfig file | `oc login <api-url>` |
| Look inside a node | `kubectl debug node/<node> -it --image=busybox:1.36` | `oc debug node/<node>` |

`kubectl` also works on OpenShift. `oc` adds the OpenShift commands.

## The difference beginners notice first

The normal `nginx` image runs on most Kubernetes clusters. On OpenShift it usually crashes with **"Permission denied"**, because containers there don't run as root by default.

```bash
oc create deployment web --image=nginx:1.27                            # crashes
oc create deployment web2 --image=nginxinc/nginx-unprivileged:1.27     # works
```

**Fix the image, not the security.** Use an image that runs without root.

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                     FROM AN EMPTY CLUSTER TO A RUNNING APP
================================================================================

[ 1. KUBERNETES: YOU BUILD THE PLATFORM ]
=========================================
Purpose: Add the parts one by one.

  KUBEADM CLUSTER IS INSTALLED
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Network                                                                   │
│    - Install a CNI plugin. Without it, the nodes stay NotReady.              │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Access From Outside                                                       │
│    - Install a Gateway or Ingress controller.                                │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Monitoring, Console and Registry                                          │
│    - Choose, install and update each one yourself.                           │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 4. Deploy the App                                                            │
│    - kubectl apply -f app.yaml                                               │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. OPENSHIFT: THE PLATFORM IS READY ]
=======================================
Purpose: Check the parts, then deploy.

  OPENSHIFT CLUSTER IS INSTALLED
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Check the Cluster                                                         │
│    - oc get clusteroperators                                                 │
│    - Network, router, console and monitoring are already there.              │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Add What You Need                                                         │
│    - Registry storage, if your platform needs it.                            │
│    - Operators for Pipelines and GitOps.                                     │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Deploy the App                                                            │
│    - oc apply -f app.yaml                                                    │
│    - The image must run without root.                                        │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

## Which one should you choose?

| Your situation | Often a good fit |
|---|---|
| You want full freedom and have a strong platform team | Kubernetes |
| You want a small or low-cost cluster | Kubernetes, or a managed service |
| You need one supported platform in the cloud and your own data centre | OpenShift |
| You want security, monitoring and updates ready from the start | OpenShift |

## Key takeaway

OpenShift is based on Kubernetes, and adds enterprise tools, integrations, secure defaults and easier operations. You pay for a subscription, and save your team the work of putting the parts together.
