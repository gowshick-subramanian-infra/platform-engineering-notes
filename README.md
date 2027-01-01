# Platform engineering notes

Kubernetes, OpenShift and the basics behind them, explained in plain words with pictures and hands-on examples.

## Why these notes exist

These are topics I came across while working, troubleshooting production issues, or trying to understand something better. I've written them up here for my own reference, and for anyone who runs into the same questions.

The examples are simplified, and the companies, names and numbers in them are made up.

## How to use them

Each page covers one topic. It starts with a picture, explains the words you need, and ends with something to try. Near the end you'll find the whole flow as plain text, ready to copy.

**New to Kubernetes? [Start here](start-here.md).** It explains the basic words, how to read YAML, and where to practise.

**Don't know a word? Look it up:** [Kubernetes words](kubernetes/glossary.md) or [OpenShift words](openshift/glossary.md). Both explain the important words in simple sentences, and mark the ones to learn first.

## Kubernetes

| Topic | Type | Level | What you'll learn |
|---|---|---|---|
| [Kubernetes words](kubernetes/glossary.md) | Glossary | Beginner | The important words in simple sentences, with a moving map and picture cards |
| [Kubernetes architecture](kubernetes/concepts/kubernetes-architecture.md) | Concept | Beginner | The control plane and the worker nodes: their components, what each one does, and how they work together |
| [OpenShift vs Kubernetes](openshift/concepts/openshift-vs-kubernetes.md) | Concept | Beginner | What OpenShift adds to Kubernetes, side by side |
| [What happens after `kubectl apply`?](kubernetes/concepts/deployment-flow-food-delivery.md) | Concept | Beginner | How a Deployment becomes running Pods, told as a food delivery order |
| [Pod lifecycle](kubernetes/concepts/pod-lifecycle.md) | Concept | Beginner | What happens to a Pod from Pending to deleted, and what each STATUS word means |
| [What happens when you delete a Pod?](kubernetes/concepts/what-happens-when-you-delete-a-pod.md) | Concept | Beginner | Why a deleted Pod comes back, which ones don't, and how to remove an app for good |
| [Labels and selectors](kubernetes/concepts/labels-and-selectors.md) | Concept | Beginner | How Services and Deployments find their Pods, and what goes wrong when a label doesn't match |
| [Read Pod logs](kubernetes/how-to/read-pod-logs.md) | How-to | Beginner | Which log command to use, why a log is missing, and how to find the error after a crash |
| [Pod stuck in Pending](kubernetes/production-issues/pod-stuck-in-pending.md) | Production issue | Beginner | Why a Pod can't find a node, told as a search for train seats |
| [CrashLoopBackOff](kubernetes/production-issues/crashloopbackoff.md) | Production issue | Beginner | Why a container keeps restarting, told as typing the wrong PIN again and again |
| [ErrImagePull and ImagePullBackOff](kubernetes/production-issues/errimagepull.md) | Production issue | Beginner | Why a node can't download an image: wrong name, missing login or no network |
| [HTTP 503 and 502](kubernetes/production-issues/http-503-and-502.md) | Production issue | Beginner | Why users get an error while the Pods are Running, and how to find the broken part |
| [Rolling update failure](kubernetes/production-issues/rolling-update-failure.md) | Production issue | Beginner | How a release can take an app down, how to go back, and four ways to release safely |
| [CPU and memory problems](kubernetes/production-issues/high-cpu-and-memory.md) | Production issue | Beginner | Why an app is slow or OOMKilled, how to find the cause, and how to set requests and limits |

## OpenShift

| Topic | Type | Level | What you'll learn |
|---|---|---|---|
| [OpenShift words](openshift/glossary.md) | Glossary | Beginner | Route, Operator, SCC and more: what OpenShift adds, and what it's called in Kubernetes |
| [Startup, liveness and readiness probes](openshift/concepts/health-probes.md) | Concept | Beginner | How OpenShift checks an app's health, and when it restarts it or only stops traffic |
| [Pod lifecycle](kubernetes/concepts/pod-lifecycle.md) | Concept | Beginner | What happens to a Pod from Pending to deleted, and what each STATUS word means |
| [What happens when you delete a Pod?](kubernetes/concepts/what-happens-when-you-delete-a-pod.md) | Concept | Beginner | Why a deleted Pod comes back, which ones don't, and how to remove an app for good |
| [OpenShift vs Kubernetes](openshift/concepts/openshift-vs-kubernetes.md) | Concept | Beginner | What OpenShift adds to Kubernetes, side by side |
| [OpenShift 4 vs 5](openshift/concepts/openshift-4-vs-5.md) | Concept | Beginner | What's new in OpenShift 5, how it differs from 4, and how to update |
| [OpenShift security and RHACS](openshift/design/openshift-and-rhacs-security.md) | Design | Beginner | What OpenShift protects by itself, and what RHACS adds from build to running |
| [Read Pod logs](kubernetes/how-to/read-pod-logs.md) | How-to | Beginner | Which log command to use, why a log is missing, and how to find the error after a crash |
| [Pod stuck in Pending](openshift/production-issues/pod-stuck-in-pending.md) | Production issue | Some experience | Upgrades, infra nodes, project selectors, and adding workers |
| [CPU and memory problems](kubernetes/production-issues/high-cpu-and-memory.md) | Production issue | Beginner | Why an app is slow or OOMKilled, how to find the cause, and how to set requests and limits |

## Infrastructure basics

| Topic | Type | Level | What you'll learn |
|---|---|---|---|
| [Types of servers](infrastructure-basics/types-of-servers.md) | Concept | Beginner | What DNS, load balancers, databases and other servers do when you send money |
| [Three-tier architecture](infrastructure-basics/three-tier-architecture.md) | Design | Beginner | Web, application and database tiers, on-premises, in AWS and in a hybrid setup |
| [Types of virtualization](infrastructure-basics/types-of-virtualization.md) | Concept | Beginner | Seven types compared: where they are used, examples, and VMs or containers |
| [Computing architectures for AI and GPU](infrastructure-basics/cpu-and-gpu-architectures.md) | Concept | Beginner | x86, Arm and NVIDIA GPUs at a glance, with a small LLM example |

## How the pages are sorted

Kubernetes and OpenShift have separate folders, and `infrastructure-basics` holds topics that aren't about either. Inside the Kubernetes and OpenShift folders:

| Folder | What's in it |
|---|---|
| `concepts` | How something works |
| `design` | How the parts fit together |
| `how-to` | Steps to do a task |
| `production-issues` | Something broke: symptom, cause, fix and prevention |

If a topic covers both Kubernetes and OpenShift, there's a page in each folder. A comparison of the two is one page, listed under both.

## Related

- [kubernetes-command-handbook](https://github.com/gowshick-subramanian-infra/kubernetes-command-handbook): everyday `kubectl` commands
- [openshift-command-handbook](https://github.com/gowshick-subramanian-infra/openshift-command-handbook): everyday `oc` commands
- [cka-exam-preparation-notes](https://github.com/gowshick-subramanian-infra/cka-exam-preparation-notes): CKA notes and a home lab guide

Found a mistake? Open an issue. These are personal notes, not official documentation.
