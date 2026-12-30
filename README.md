# Platform engineering notes

Kubernetes and OpenShift explained in plain words, with pictures and hands-on examples.

Each page covers one topic. It starts with a picture, explains the words you need, and ends with something to try.

**New to Kubernetes? [Start here](start-here.md).** It explains the basic words, how to read YAML, and where to practise.

## Kubernetes

| Topic | Type | Level | What you'll learn |
|---|---|---|---|
| [What happens after `kubectl apply`?](kubernetes/concepts/deployment-flow-food-delivery.md) | Concept | Beginner | How a Deployment becomes running Pods, told as a food delivery order |
| [Pod stuck in Pending](kubernetes/production-issues/pod-stuck-in-pending.md) | Production issue | Beginner | Why a Pod can't find a node, told as a search for train seats |

## OpenShift

| Topic | Type | Level | What you'll learn |
|---|---|---|---|
| [Pod stuck in Pending](openshift/production-issues/pod-stuck-in-pending.md) | Production issue | Some experience | Upgrades, infra nodes, project selectors, and adding workers |

## How the pages are sorted

Kubernetes and OpenShift have separate folders. Inside each one:

| Folder | What's in it |
|---|---|
| `concepts` | How something works |
| `design` | How the parts fit together |
| `how-to` | Steps to do a task |
| `production-issues` | Something broke: symptom, cause, fix and prevention |

If a topic covers both, there's a page in each folder.

## Related

- [kubernetes-command-handbook](https://github.com/gowshick-subramanian-infra/kubernetes-command-handbook): everyday `kubectl` commands
- [openshift-command-handbook](https://github.com/gowshick-subramanian-infra/openshift-command-handbook): everyday `oc` commands
- [cka-exam-preparation-notes](https://github.com/gowshick-subramanian-infra/cka-exam-preparation-notes): CKA notes and a home lab guide

Found a mistake? Open an issue. These are personal notes, not official documentation.
