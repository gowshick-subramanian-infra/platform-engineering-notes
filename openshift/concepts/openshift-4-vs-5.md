# OpenShift 5: what's new, and how it differs from OpenShift 4

`OpenShift 5.0` · `Concept` · `Beginner`

Red Hat announced OpenShift 5 on 9 November 2026. It brings AI help for operations, longer support, a newer node system and stronger security. You can update to it from OpenShift 4.22 in place.

## OpenShift 4 vs 5

![Table: OpenShift 4.22 and 5.0 compared by Kubernetes version, node system, support, container runtime, major release plan, AI help and post-quantum TLS](../../images/openshift-4-vs-5.svg)

| | OpenShift 4 (4.22) | OpenShift 5 (5.0) |
|---|---|---|
| **Kubernetes** | 1.35 | 1.36 |
| **Node system for new clusters** | RHCOS 9 | RHCOS 10.2 |
| **RHCOS 9** | Supported | Deprecated, removal planned in 5.3 |
| **runC runtime** | Deprecated | Still deprecated. Nodes that use it can't move to RHCOS 10.2 |
| **Standard support** | 18 months | 24 months: 12 full, then 12 maintenance |
| **Longer support** | EUS, for even releases such as 4.20 and 4.22 | ELC, for 5.2, 5.5 and 5.8: up to 5 years, as an add-on |
| **Major releases** | No fixed plan | About every 3 years |
| **AI help** | OpenShift Lightspeed answers questions | Lightspeed can also investigate alerts and suggest fixes |
| **Helm command line** | v3 | v4. Version 3 is deprecated and leaves in 5.1 |
| **Post-quantum TLS** | Introduced | On by default |

## What's new in 5.0

| Area | What you get |
|---|---|
| **AI operations** | Investigates alerts, checks if you're ready to update, and makes Perses dashboards from a chat |
| **AI agents** | An MCP server and an MCP gateway, so AI tools can work with the cluster |
| **Upgrades** | An update planner that shows if your installed operators fit the new version |
| **Security** | Confidential containers, central TLS settings, more network isolation |
| **Virtualization** | Better balancing of VMs, use of swap memory, automatic setup |

**Not everything is ready for production.** These are **Technology Preview** in 5.0:

- AI troubleshooting that runs by itself (autonomous mode)
- The AI update agent
- Agent Sandbox, for running untrusted AI agents
- Incremental VM backup with Changed Block Tracking

**A person stays in control.** The AI features suggest a change, and you approve it before anything happens.

## How to upgrade

![Animated: a healthy 4.22 cluster is updated to 5.0 in place, the nodes stay on RHCOS 9, runC is replaced by crun, and later the nodes move to RHCOS 10.2](../../images/openshift-5-upgrade-animated.svg)

There are **two separate steps**:

1. **Update the cluster** from 4.22 to 5.0. It works like a minor update.
2. **Move the nodes** from RHCOS 9 to RHCOS 10.2, later. **You can't go back to RHCOS 9 afterwards.**

If you do the second step, you must move **all** nodes. The release notes say that a cluster with a mix of RHCOS 9 and 10.2 isn't supported.

## Check your 4.22 cluster (admin)

```bash
oc get clusterversion                    # be on a late 4.22 release first
oc get clusteroperators                  # all available, none degraded
oc get machineconfigpool                 # all updated
oc get nodes -o wide                     # node system and container runtime version
oc get containerruntimeconfig -o yaml | grep defaultRuntime     # runc here? change it to crun
oc get csv -A                            # installed operators: do they support 5.0?
oc adm upgrade                           # which versions are offered?
```

No output from the `defaultRuntime` line usually means that you use the default, `crun`.

**Also check:**

- You have a fresh etcd backup
- The servers are supported by RHEL 10. Older processors may not be
- Your pipelines work with Helm v4
- You've read the release notes

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                             OPENSHIFT 4.22 TO 5.0
================================================================================

[ 1. UPDATE THE CLUSTER ]
=========================
Purpose: Go from 4.22 to 5.0 in place.

  A HEALTHY 4.22 CLUSTER
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Prepare                                                                   │
│    - Go to a late 4.22 release, and back up etcd.                            │
│    - Check that every installed operator supports 5.0.                       │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Update                                                                    │
│    - oc adm upgrade                                                          │
│    - oc adm upgrade --to=<version>                                           │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Check                                                                     │
│    - oc get clusterversion                                                   │
│    - The nodes still run RHCOS 9. This is normal.                            │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. MOVE THE NODES ]
=====================
Purpose: Go from RHCOS 9 to RHCOS 10.2.

  THE CLUSTER RUNS 5.0
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Is runC Still in Use?                                                     │
│      Yes : change to crun first                                              │
│      No  : go on                                                             │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Is the Hardware Supported by RHEL 10?                                     │
│      Yes : go on                                                             │
│      No  : replace the servers first                                         │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Move All Nodes to RHCOS 10.2                                              │
│    - A mix of RHCOS 9 and 10.2 isn't supported.                              │
│    - There's no way back to RHCOS 9.                                         │
│    - Do it before 5.3, which removes RHCOS 9.                                │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

## Should you update now?

| Your situation | A sensible choice |
|---|---|
| Test or lab cluster | Try 5.0 now |
| Production on 4.22 | No hurry. 4.22 has standard support until 31 December 2027 |
| You want to stay on one release for years | Wait for **5.2**, the first ELC release |
| Older than 4.22 | Update to 4.22 first |

## Sources

- [What's new in Red Hat OpenShift 5](https://www.redhat.com/en/blog/announcing-red-hat-openshift-5), Red Hat blog
- [OpenShift 5.0 documentation and release notes](https://docs.redhat.com/en/documentation/openshift_container_platform/5.0/)

Checked on 30 December 2026. These are personal notes, not official Red Hat documentation.
