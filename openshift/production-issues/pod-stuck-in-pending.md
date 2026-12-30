# Pod stuck in Pending on OpenShift

`OpenShift 4.x` · `Production issue` · `Some experience needed`

OpenShift uses the Kubernetes scheduler, so the reasons are the same: no node fits the Pod. What's different is where you look and how you add capacity. This page covers those parts.

New to the topic? Begin with [Start here](../../start-here.md) and [the Kubernetes page](../../kubernetes/production-issues/pod-stuck-in-pending.md), which explains the words and the train story in the picture.

![A new Pod that needs 2 CPU is refused by three nodes: one is full, one doesn't have enough room, and one has room but is reserved. Below, a table matches event messages to their meaning and fix](../../images/pod-stuck-in-pending.png)

## New words for OpenShift

| Word | Meaning |
|---|---|
| **Project** | A namespace with some extras |
| **MachineSet** | A group of identical worker machines. Change its number to add or remove nodes |
| **Infra node** | A node kept for OpenShift's own services, such as routers and monitoring |
| **Machine config pool** | A group of nodes updated together, such as `worker` |

## Find the reason

```bash
oc get pods -n prod
oc describe pod <pod> -n prod          # read the events at the bottom
```

In the web console, open **Workloads > Pods**, choose the Pod and look at the **Events** tab.

Then check the nodes:

```bash
oc get nodes                           # look for SchedulingDisabled or NotReady
oc describe node <node>                # Taints, and Allocated resources
```

## Reasons you'll meet more often on OpenShift

### 1. The cluster is being updated

During an upgrade, nodes are closed and restarted one at a time, so there's less room for a while.

![Before the upgrade 8 Pods fit on 3 workers. During it one worker restarts and 2 Pods are Pending. With a fourth worker all Pods fit](../../images/openshift-upgrade-pending.png)

```bash
oc get machineconfigpool               # UPDATING is True
oc get nodes                           # one shows SchedulingDisabled
```

**Fix:** usually wait. If Pods go Pending in every upgrade, the cluster has no spare room, so add a worker.

### 2. The free nodes are infra nodes

Infra nodes often have a taint, so ordinary apps stay away. They show up as "untolerated taint" in the event.

```bash
oc get nodes -l node-role.kubernetes.io/infra
```

**Fix:** leave them alone. Add a worker instead of putting apps there.

### 3. The project has its own node selector

An administrator can make every Pod in a project run only on certain nodes. The selector isn't in your YAML, which makes it confusing.

```bash
oc get namespace prod -o jsonpath='{.metadata.annotations.openshift\.io/node-selector}'
oc get nodes --show-labels
```

**Fix:** label a node to match, or ask the administrator to change the selector.

### 4. The disk isn't ready

```bash
oc get pvc -n prod
oc get storageclass
```

**Fix:** use a StorageClass that exists. "Waiting for first consumer" is normal and clears once the Pod finds a node.

## Add a worker

This needs cluster administrator rights, and a cluster where OpenShift creates its own machines, such as on AWS.

```bash
oc get machinesets -n openshift-machine-api
oc scale machineset <machineset> --replicas=<number> -n openshift-machine-api
oc get machines -n openshift-machine-api -w
```

The new node needs a few minutes. The waiting Pod then starts by itself.

**The machine is running, but no node appears?** A new node has to prove who it is before it can join, and an administrator may need to approve it. Run `oc get csr` and look for `Pending`. Approve only requests from nodes you recognise.

**On ROSA,** change the machine pool with the `rosa` tool or in the web console, not with a MachineSet.

### Let OpenShift do it for you

Two objects work together, and you need both:

- **ClusterAutoscaler:** turns on automatic scaling, and sets the limits for the whole cluster
- **MachineAutoscaler:** sets the smallest and largest size for one MachineSet

```bash
oc get clusterautoscaler
oc get machineautoscaler -n openshift-machine-api
```

If Pods are Pending and no node is added, check whether the maximum has been reached.

## Fewer Pods than you asked for, and none are Pending?

That's a different problem. The Pods were never created. On OpenShift, the usual reasons are a quota or a security rule:

```bash
oc describe replicaset -n prod -l app=checkout
```

| The event says | It means |
|---|---|
| `exceeded quota` | The project has used up its allowance |
| `unable to validate against any security context constraint` | The Pod asks for more rights than it has |

## Stop it happening again

- Keep enough spare room for one worker to be down. Upgrades need it.
- Scale up before a busy day, not during it.
- Set requests from real usage: `oc adm top pods -n prod`
- Check autoscaler limits before big events.
- Watch for alerts about Pods that aren't ready, under **Observe > Alerting**.

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                       POD STUCK IN PENDING ON OPENSHIFT
================================================================================

[ 1. FIND THE REASON ]
======================
Purpose: Look at the Pod first, then at the nodes.

  A POD STAYS IN PENDING
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Read the Event                                                            │
│    - oc describe pod <pod> -n prod                                           │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Look at the Nodes                                                         │
│    - oc get nodes                                                            │
│    - Look for SchedulingDisabled or NotReady.                                │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. CHECK THE OPENSHIFT REASONS ]
==================================
Purpose: Rule out the causes that are special to OpenShift.

  THE NODES ARE LISTED
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Is the Cluster Being Updated?                                             │
│    - oc get machineconfigpool                                                │
│    - UPDATING is True: usually wait. One worker at a time is closed.         │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Are the Free Nodes Infra Nodes?                                           │
│    - Leave them alone. Add a worker instead.                                 │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Does the Project Have a Node Selector?                                    │
│    - It isn't in your YAML. Look at the namespace annotations.               │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 4. Is the Disk Ready?                                                        │
│    - oc get pvc -n prod                                                      │
└──────────────────────────────────────────────────────────────────────────────┘


[ 3. ADD A WORKER ]
===================
Purpose: Make room when the cluster is really full.

  EVERY WORKER IS FULL
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Scale the MachineSet (Admin)                                              │
│    - oc scale machineset <name> --replicas=<n> -n openshift-machine-api      │
│    - On ROSA, change the machine pool instead.                               │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Wait for the Node                                                         │
│    - oc get machines -n openshift-machine-api -w                             │
│    - Machine is running but there's no node? Check: oc get csr               │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. The Pod Starts by Itself                                                  │
│    - oc get pods -n prod -o wide                                             │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

## Check yourself

<details><summary>1. Pods go Pending every time the cluster is upgraded. What's the lasting fix?</summary>

Add capacity. The cluster should still fit everything when one worker is down.
</details>

<details><summary>2. Your YAML has no node selector, but the event says the node selector doesn't match. Where do you look?</summary>

At the project. It may have a node selector annotation set by an administrator.
</details>

## Read more

- [The Kubernetes page, with exercises](../../kubernetes/production-issues/pod-stuck-in-pending.md)
- [openshift-command-handbook: nodes and machines](https://github.com/gowshick-subramanian-infra/openshift-command-handbook/blob/main/09-nodes-machines.md)
- [OpenShift documentation](https://docs.redhat.com/en/documentation/openshift_container_platform/)
