# ErrImagePull and ImagePullBackOff: the image can't be downloaded

`Kubernetes` · `Production issue` · `Beginner`

Before a container can start, its image must be on the node. If the node can't download it, the Pod shows **`ErrImagePull`**. After that you'll usually see **`ImagePullBackOff`**.

It's the same problem in two moments:

| Status | Meaning |
|---|---|
| `ErrImagePull` | The download has just failed |
| `ImagePullBackOff` | Kubernetes is waiting before it tries again |

![Animated: six steps side by side. A node asks the registry for tag 1.2.0, but only v1.2.0 exists. The Pod shows ErrImagePull, then ImagePullBackOff. After the tag is corrected, the image is downloaded and the Pod runs](../../images/image-pull-animated.svg)

*All six steps are in one picture, so you don't have to wait. Compare the tag on the node with the tags in the registry.*

> The shop in this example is made up, but the problem is a common one.

## New to this? Words to know first

If Kubernetes itself is new to you, read [Start here](../../start-here.md) first.

| Word | Meaning |
|---|---|
| **Image** | The packed app that a container is started from |
| **Registry** | The place where images are kept, such as Docker Hub, Quay or Amazon ECR |
| **Tag** | The version at the end of the name, such as `v1.2.0` |
| **Pull** | Download an image from a registry |
| **Pull secret** | The login for a private registry, saved as a Kubernetes Secret |

An image name has three parts:

```text
registry.example.com / shop/web : v1.2.0
      registry           name      tag
```

No registry in the name? Kubernetes uses Docker Hub. No tag? It uses `latest`.

## Who downloads the image?

**The node does, not the Pod.** The kubelet on the node asks the container runtime to download it. This matters when you test.

![Diagram: the Pod names the image, the node downloads it from the registry. A test on a laptop uses a different login and network from the node](../../images/image-pull-who.svg)

After a failed try, the node waits 10 seconds, then 20, 40, 80 and 160, and then up to **5 minutes** each time. It never stops trying. So after a fix outside the cluster, it can take a few minutes before the Pod starts.

## Find the reason

**1. Find the Pod**

```bash
kubectl get pods -n production
```

```text
NAME                  READY   STATUS             RESTARTS   AGE
web-7c9d8f6b5-x2k4p   0/1     ImagePullBackOff   0          2m
```

`RESTARTS` is 0, because the container has never started. For the same reason, `kubectl logs` can't help you here.

**2. Read the event. This is the important step.**

```bash
kubectl describe pod <pod> -n production
```

At the bottom, find the line that starts with `Failed to pull image`, and read the **end** of it:

```text
Warning  Failed  Failed to pull image "registry.example.com/shop/web:1.2.0": ... registry.example.com/shop/web:1.2.0: not found
Warning  Failed  Error: ErrImagePull
Normal   BackOff Back-off pulling image "registry.example.com/shop/web:1.2.0"
Warning  Failed  Error: ImagePullBackOff
```

The `Back-off` lines only say that Kubernetes is waiting. They don't tell you why.

**3. Check which image was really requested**

```bash
kubectl get deployment web -n production -o jsonpath='{.spec.template.spec.containers[*].image}{"\n"}'
```

## Match the message to the fix

![Diagram: error messages about the name, the login or the network, each with what to do](../../images/image-pull-messages.svg)

The same information as text, so you can copy it:

| The message ends with | It means | What to do |
|---|---|---|
| `not found` or `manifest unknown` | This name or tag doesn't exist | Correct it, or push the image |
| `no match for platform` | The image isn't built for the node's CPU type | Build it for that type, such as amd64 or arm64 |
| `pull access denied`, `401 Unauthorized` | No login, or a wrong or expired one | Check the pull secret |
| `403 Forbidden` | The login works, but has no right to this image | Ask for pull rights |
| `no such host` | The node can't find the registry's address | Check the registry name, then DNS on the node |
| `i/o timeout` | The node can't reach the registry | Check the firewall, proxy and routes |
| `x509: certificate signed by unknown authority` | The node doesn't trust the registry's certificate | Add the CA certificate to the nodes |
| `429 Too Many Requests` | A download limit is reached | Log in, use a mirror, or wait |

**Be careful with "pull access denied".** For a private image, some registries give the same answer whether the image is missing or you aren't allowed to see it. Check the name as well as the login.

## The commands for each reason

### 1. The name or tag is wrong

Look for small differences: `1.2.0` and `v1.2.0`, or `shop/web` and `shop-web`. Then check that the tag exists, in the registry's web page or with:

```bash
docker pull registry.example.com/shop/web:v1.2.0
```

This proves that the image exists. It **doesn't** prove that the node can download it, because it uses your own login and network.

**Fix it in the Deployment:**

```bash
kubectl set image deployment/web web=registry.example.com/shop/web:v1.2.0 -n production
```

The first `web=` is the container name.

### 2. The login is missing or wrong

Three things must all be right:

```bash
kubectl get secret -n production                       # 1. is it in the SAME namespace as the Pod?
kubectl get secret regcred -n production -o jsonpath='{.type}{"\n"}'    # 2. kubernetes.io/dockerconfigjson
kubectl get pod <pod> -n production -o jsonpath='{.spec.imagePullSecrets}{"\n"}'    # 3. does the Pod use it?
```

A Secret that exists but isn't used by the Pod changes nothing. This is the most common mistake.

**Create the Secret:**

```bash
read -rs TOKEN          # paste the token and press Enter. It isn't shown or saved in the history
kubectl create secret docker-registry regcred -n production \
  --docker-server=registry.example.com \
  --docker-username=<user> \
  --docker-password="$TOKEN"
```

Use a token that can only pull, not your own password. For Docker Hub, the server is `https://index.docker.io/v1/`.

**Use it in the Deployment,** under `spec.template.spec`:

```yaml
imagePullSecrets:
  - name: regcred
```

**Or give it to every new Pod of a service account:**

```bash
kubectl patch serviceaccount default -n production -p '{"imagePullSecrets":[{"name":"regcred"}]}'
kubectl rollout restart deployment/web -n production
```

The restart is needed because only **new** Pods get it.

**On Amazon ECR,** a login token is valid for only 12 hours, so a pull secret made from one stops working the same day. On EKS, give the node's IAM role permission to pull instead.

### 3. The node can't reach the registry

Test **from the node**, not from a Pod. Pods use a different DNS server.

```bash
kubectl get pod <pod> -n production -o wide        # which node?
```

Then on that node:

```bash
nslookup registry.example.com
curl -sI https://registry.example.com/v2/          # 200 or 401 means that you reached it
sudo crictl pull registry.example.com/shop/web:v1.2.0
```

`crictl pull` doesn't use the Pod's pull secret. So for a private image, "denied" here is normal, and tells you that the network is fine.

**Only one node has the problem?** Look at that node: its DNS, proxy, certificates and disk space.

## Check that it really works

```bash
kubectl rollout status deployment/web -n production
kubectl get pods -n production
```

If your team uses GitOps, make the change in Git instead. Otherwise the tool may put the wrong image back.

## Are customers affected?

Often not. In a normal rolling update, the old Pods keep working until the new ones are Ready. So take your time, or go back to the last good version:

```bash
kubectl rollout undo deployment/web -n production
```

It's more urgent when a node fails or the app scales up. Then new Pods can't start on nodes that don't have the image yet.

## Looks similar, but isn't

| Status | What's different |
|---|---|
| `InvalidImageName` | The name is written wrongly, for example with `https://` or capital letters. Nothing was downloaded |
| `ErrImageNeverPull` | `imagePullPolicy` is `Never`, and the image isn't on the node |
| `CreateContainerConfigError` | The image is there. A ConfigMap or Secret for the app is missing |
| `CrashLoopBackOff` | The image was downloaded, and the app starts and stops. See [CrashLoopBackOff](crashloopbackoff.md) |

## Stop it happening again

- Let the pipeline push the image first, and deploy only if the push worked.
- Use exact version tags, or digests. Avoid `latest`, because you can't see which version is running.
- Watch when registry tokens expire, and replace them before that.
- Use your own registry or a mirror for public images, so download limits don't stop you.
- Add an alert for Pods that stay in `ImagePullBackOff`.

## Try it yourself

Use a practice cluster, never one at work. Save this as `web.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 1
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
          image: nginx:v1.27          # the mistake: nginx tags have no "v"
```

```bash
kubectl create namespace pull-test
kubectl apply -f web.yaml -n pull-test
kubectl get pods -n pull-test -w                       # ErrImagePull, then ImagePullBackOff. Ctrl+C to stop
kubectl describe pod -n pull-test -l app=web           # find "not found"
```

<details><summary>Answer</summary>

```bash
kubectl set image deployment/web web=nginx:1.27 -n pull-test
kubectl rollout status deployment/web -n pull-test
```
</details>

Clean up:

```bash
kubectl delete namespace pull-test
```

## The same idea with a parcel

Now that the technical part is clear, here is a simple way to remember it. A **courier** picks up a parcel for you from a **warehouse**. The courier is the node, the warehouse is the registry, and the parcel is the image.

![Animated: a courier fails to get a parcel because the number is wrong, because he has no ID card, or because the road is closed. When all three are right, he brings the parcel](../../images/image-pull-parcel-animated.svg)

| The courier | In Kubernetes |
|---|---|
| The parcel number doesn't exist | Wrong image name or tag |
| He has no ID card for a private warehouse | No pull secret, or the wrong one |
| The road is closed | Network or DNS problem |
| He tries again later, and waits longer each time | `ImagePullBackOff` |

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                       ERRIMAGEPULL AND IMAGEPULLBACKOFF
================================================================================

[ 1. WHAT KUBERNETES DOES ]
===========================
Purpose: Bring the image to the node.

  THE POD HAS A NODE
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. The Node Asks the Registry                                                │
│    - The kubelet asks the container runtime to download the image.           │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Result                                                                    │
│      It works : the container starts. Status: Running                        │
│      It fails : Status: ErrImagePull                                         │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Wait and Try Again                                                        │
│    - Status: ImagePullBackOff                                                │
│    - Waits 10s, 20s, 40s, 80s, 160s, and then up to 5 minutes each time.     │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. FIND THE REASON ]
======================
Purpose: Read the end of the error message.

  YOU SEE ERRIMAGEPULL
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Read the Event                                                            │
│    - kubectl describe pod <pod> -n production                                │
│    - Find the line: Failed to pull image                                     │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Match the Message                                                         │
│      not found, manifest unknown : NAME.    Wrong name or tag                │
│      no match for platform       : NAME.    Wrong CPU type                   │
│      denied, 401, 403            : LOGIN.   Pull secret or rights            │
│      no such host, i/o timeout   : NETWORK. DNS, firewall or proxy           │
│      x509 certificate            : NETWORK. Node doesn't trust the CA        │
│      429 Too Many Requests       : LIMIT.   Log in, or use a mirror          │
└──────────────────────────────────────────────────────────────────────────────┘


[ 3. FIX AND CHECK ]
====================
Purpose: Repair the one thing that the message names.

  YOU KNOW THE REASON
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Name                                                                      │
│    - kubectl set image deployment/web web=<correct-image> -n production      │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Login                                                                     │
│    - The Secret is in the same namespace as the Pod.                         │
│    - The Pod uses it: imagePullSecrets.                                      │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Network                                                                   │
│    - Test on the node, not in a Pod: nslookup, curl, crictl pull.            │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 4. Check                                                                     │
│    - kubectl rollout status deployment/web -n production                     │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

## Check yourself

<details><summary>1. `docker pull` works on your laptop, but the Pod shows ImagePullBackOff. Why can that happen?</summary>

Your laptop uses your own login and network. The node has a different network, and uses the Pod's pull secret.
</details>

<details><summary>2. You created the pull secret, but the Pod still can't download the image. Name two things to check.</summary>

Is the Secret in the same namespace as the Pod? Is it listed under `imagePullSecrets` in the Pod, or in its service account?
</details>

<details><summary>3. Why does `kubectl logs` show nothing useful?</summary>

The container has never started, so the app hasn't written anything. The reason is in the events.
</details>

## Remember this

- `ErrImagePull` is the failure. `ImagePullBackOff` is the waiting.
- Three questions: **right name? valid login? open network?**
- The **node** downloads the image, so test from the node.
- The end of the `Failed to pull image` line tells you the reason.

## Read more

- [Images](https://kubernetes.io/docs/concepts/containers/images/)
- [Pull an image from a private registry](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/)
- [Amazon ECR registry authentication](https://docs.aws.amazon.com/AmazonECR/latest/userguide/registry_auth.html)
