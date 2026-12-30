# Start here

Never used Kubernetes? Read this page first. It takes about ten minutes, and the other pages will make sense afterwards.

## What is Kubernetes?

Imagine you run an app on one computer. If that computer stops, your app stops. If too many people visit, it slows down.

Kubernetes runs your app on a **group of computers**. You say "keep three copies running", and it does the rest. If a copy stops, it starts another one.

**OpenShift** is Red Hat's platform built on Kubernetes. It adds things such as a web console, logins, app addresses and stricter security. What you learn about Kubernetes also works there.

## The words you'll see everywhere

| Word | Meaning |
|---|---|
| **Image** | A packaged app, ready to run, such as `nginx:1.27` |
| **Container** | An image that is running |
| **Pod** | The smallest thing Kubernetes runs. It usually holds one container |
| **Node** | A computer in the group |
| **Cluster** | The whole group of nodes |
| **Deployment** | A request to keep a number of Pods running |
| **Service** | One fixed name and address for a group of Pods |
| **Namespace** | A folder that keeps one team's or app's things together |

Looking for another word? See the [Kubernetes words](kubernetes/glossary.md) and the [OpenShift words](openshift/glossary.md).

## How to read YAML

You tell Kubernetes what you want in a text file. The format is called YAML.

```yaml
apiVersion: v1             # which version of the rules to use
kind: Pod                  # what you want
metadata:
  name: hello              # what it's called
spec:                      # the details
  containers:
    - name: web            # a dash starts an item in a list
      image: nginx:1.27
```

Three rules cover most of it:

1. **Spaces matter.** Lines further to the right belong to the line above them.
2. **Use spaces, never the Tab key.**
3. **`#` starts a comment.** Kubernetes ignores the rest of that line.

## CPU and memory numbers

| You see | It means |
|---|---|
| `1` CPU | One full processor core |
| `500m` CPU | Half a core. The `m` means thousandths, so `1000m` is 1 |
| `128Mi` memory | About 128 megabytes |
| `2Gi` memory | About 2 gigabytes |

A **request** is what a Pod reserves. A **limit** is the most it may use.

## Five commands to begin with

`kubectl` is the tool you type commands into.

```bash
kubectl get pods                  # list your Pods
kubectl describe pod <pod>        # details, and what happened to it
kubectl logs <pod>                # what the app printed
kubectl apply -f file.yaml        # create or change what's in the file
kubectl delete -f file.yaml       # remove it
```

Replace anything in `<angle brackets>` with your own value, and leave out the brackets. On OpenShift, you can type `oc` instead of `kubectl`.

## Where can I practise?

Never practise on a cluster that belongs to your company. Use one of these:

| Option | Good to know |
|---|---|
| [Killercoda](https://killercoda.com/playgrounds) | In your browser, nothing to install. Good for a first try |
| [minikube](https://minikube.sigs.k8s.io/docs/start/) or [kind](https://kind.sigs.k8s.io/) | A small cluster on your own computer |
| [Home lab](https://github.com/gowshick-subramanian-infra/cka-exam-preparation-notes/tree/main/08-home-lab) | Three virtual machines. Takes a few hours, and teaches the most |

## Read next

1. [What happens after `kubectl apply`?](kubernetes/concepts/deployment-flow-food-delivery.md)
2. [Pod stuck in Pending](kubernetes/production-issues/pod-stuck-in-pending.md)
