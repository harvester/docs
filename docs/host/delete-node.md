---
sidebar_position: 2
sidebar_label: Deleting a Node
title: "Deleting a Node"
keywords:
  - Harvester
  - host
  - node deletion
  - delete a node
  - remove host
description: Safely decommission and delete a node from a Harvester cluster.
---

<head>
  <link rel="canonical" href="https://docs.harvesterhci.io/v1.9/host/delete-node"/>
</head>

## Process Overview

Decommissioning a node is a staged administrative procedure that must be executed in sequential phases:

1. [Check cluster topology, quorum, and external automation](#1-check-if-the-node-can-be-removed-from-the-cluster): Verify node/machine alignment, confirm quorum requirements, pause external Rancher/Terraform provisioning, and disable the VM Auto Balance add-on.
2. [Verify initial volume health](#2-verify-initial-volume-health): Confirm that all storage volumes across the cluster are healthy before starting any workload migration.
3. [Manage non-migratable VMs and bare-metal workloads](#3-manage-non-migratable-virtual-machines-and-bare-metal-workloads): Back up, migrate, or manually stop non-migratable VMs (LVM storage, host devices), and gracefully reschedule any bare-metal container or GPU workloads.
4. [Evict workloads from the target node](#4-evict-workloads-from-the-target-node): Enable Maintenance Mode to live-migrate running virtual machines to surviving nodes.
5. [Verify volume health after workload migration](#5-verify-volume-health-after-workload-migration): Confirm that all storage volumes have stabilized and re-attached healthily following workload live migration.
6. [Evict storage replicas from the target node](#6-evict-storage-replicas-from-the-target-node): With workloads safely moved and volumes healthy, disable Longhorn node scheduling and evict all volume replicas to surviving nodes.
7. [Verify post-maintenance cluster health](#7-verify-post-maintenance-cluster-health): Confirm cluster stability, storage synchronization, and resource headroom at the Stop/Go verification gate.
8. [Transfer etcd leadership and delete RKE2 services](#8-transfer-etcd-leadership-and-delete-rke2-services): For control plane nodes, proactively transferring active etcd leadership is recommended to avoid election timeouts; then run the uninstallation script and shut down the machine.
9. [Remove the node and clean up resources](#9-remove-the-node): Delete the node object from the cluster, clean up lingering custom resources, re-evaluate cluster add-ons, and proceed to [drive sanitization](#post-removal-disk-cleanup).

:::caution Capacity Planning Before Removal

Before removing a node from a Harvester cluster, determine if the remaining nodes have enough computing and storage resources to take on the workload from the node to be removed. Check the following:

- Current resource usage in the cluster (on the **Hosts** screen of the Harvester UI)
- Ability of the remaining nodes to maintain enough replicas for all volumes

If the remaining nodes do not have enough resources, VMs might fail to migrate and volumes might degrade when you remove a node.

:::

## 1. Check if the node can be removed from the cluster

Before initiating any node removal, verify that the cluster state is healthy and that every active Kubernetes `node` object has a matching Cluster API `machine` object (the **NODE NAME** column):

```bash
kubectl get nodes -A
kubectl get machines -A
```

![ready-cluster](/img/v1.10/host/node-removal-ready-cluster.png)

:::important
If a `machine` object exists without a corresponding node, contact Harvester Support before proceeding. **Do not** manually delete `machine` objects, as deleting a `machine` that is still associated with a live node can trigger unintended node deletion.
:::

:::tip Access via Cluster Management VIP
Always connect to the Harvester web UI and API using the **Cluster Management Virtual IP (VIP)** or domain name rather than the physical IP address of the target host. Connecting directly to the target node's physical IP address will terminate your administrative session when RKE2 services are removed in Step 8.
:::

You can safely remove a node depending on the cluster topology, node roles, and availability of remaining nodes:

- **Single-node cluster**:
  You cannot delete the only node in a single-node cluster. Doing so destroys the control plane and the storage layer simultaneously.

- **Two-node cluster (one control plane node and one worker node)**:
  In a two-node cluster, the control plane node cannot be removed. Removing the sole control plane node collapses the Kubernetes API server and breaks cluster quorum. Only the worker node can be decommissioned safely.

- **Three or more control plane nodes with one or more worker nodes**:
  etcd requires a majority of members (`floor(N/2) + 1`) to maintain quorum. When you remove a control plane node, Harvester promotes a worker node to keep three control plane nodes. Harvester allows you to assign a role to each node that joins a cluster. In earlier Harvester versions, worker nodes were randomly selected for promotion. If you prefer to promote specific nodes, see [Role Management](./host.md#role-management) and [Harvester Configuration](../install/harvester-configuration.md#installrole) for more information.

  :::note
  Automatic node promotion occurs only when a control plane node is deleted from the cluster. This does not include situations where a node becomes unavailable due to failed health checks. An unhealthy node retains its role.
  :::

- **Three control plane nodes and no worker nodes**:
  You must add a new node to the cluster before removing a control plane node. This ensures that the cluster retains at least three control plane nodes and that a quorum can be maintained if a node fails.

- **Two control plane nodes and no worker nodes**:
  You must add a healthy replacement control plane node before removing either control plane node. An etcd cluster with two voting members requires both members to maintain quorum (`floor(2/2) + 1 = 2`). If you stop or uninstall one member, etcd immediately loses quorum and the remaining API server cannot process or commit the subsequent node deletion.

- **Clusters with a witness node (two management nodes and one witness node)**:
  Decommissioning either management node or the witness node in this topology is not recommended because the witness node only provides an etcd quorum vote and cannot host workloads or storage replicas. Removing any node from this topology breaks high availability. For more information, see [Witness Node](../advanced/witness.md).

### Check and Disable the Virtual Machine Auto Balance Add-on

If the [Virtual Machine Auto Balance add-on](../advanced/addons/virtual-machine-auto-balance.md) (`descheduler`) is enabled in your cluster, **temporarily disable it before proceeding to workload migration**.

When workloads are relocated off the decommissioning node, resource utilization on the remaining nodes increases. If the auto-balance add-on remains active, the Kubernetes Descheduler may mark surviving nodes as overutilized and trigger continuous, unintended VM live migrations (migration thrashing) while you are attempting to drain the host.

To check and disable the add-on:

- **Via Harvester UI:** Go to **Advanced > Add-ons**, locate **virtual-machine-auto-balance**, and click **⋮ > Disable**.
- **Via `kubectl` CLI:**
  ```bash
  # Check if the add-on is enabled
  kubectl get addon descheduler -n kube-system -o jsonpath='{.spec.enabled}'

  # Disable the add-on
  kubectl patch addon descheduler -n kube-system --type=merge -p '{"spec":{"enabled":false}}'
  ```

### Pause External Automation and Guest Cluster Operations

To ensure a deterministic maintenance window without scheduling interference from external platforms:

- **Pause Rancher Manager and Guest Cluster Operations:**
  If your Harvester cluster is integrated with Rancher or hosts downstream guest Kubernetes clusters via the Harvester node driver:
  - Temporarily pause provisioning new guest clusters.
  - Do not trigger guest cluster upgrades or scale node pools while a Harvester host is being decommissioned.

  Unexpected guest cluster VM creation during a node drain can cause scheduling race conditions or sudden resource saturation on surviving nodes.
- **Pause CI/CD Pipelines and Infrastructure-as-Code:**
  Temporarily pause automated CI/CD pipelines and Terraform deployments ([Terraform Provider Harvester](../terraform/terraform-provider.md)) that create, modify, or scale virtual machines in the cluster.

:::note Coordinate Node Cordoning via Maintenance Mode
Do not manually cordon the node out of band prior to maintenance. Early manual cordoning can prematurely prevent Kubernetes from scheduling temporary helper pods (such as VM backup pods, volume export tasks, or CSI snapshot helpers) required during workload preparation. Instead, rely on Harvester's coordinated [Maintenance Mode](./host.md#node-maintenance) (enabled in Step 4), which automatically cordons the host and initiates live migration at the proper orchestrated stage.
:::

## 2. Verify initial volume health

Before initiating any virtual machine migrations or storage changes, establish a clean storage baseline by verifying that all storage volumes in the cluster are healthy:

- **Longhorn distributed storage (default):**
  1. Access the [embedded Longhorn UI](../troubleshooting/harvester.md#access-embedded-rancher-and-longhorn-dashboards).
  2. Go to the **Volume** screen.
  3. Verify that the state of all volumes is **Healthy**.

  :::warning Storage Baseline Requirement
  If any Longhorn volumes are already in a **Degraded** or **Faulted** state, **do not proceed** with workload migrations or node decommissioning. Resolve the existing storage issues and allow all volume replicas to synchronize before continuing.
  :::

- **LVM local storage (`harvester-csi-driver-lvm`):**
  Verify that external backup targets are reachable and operational before preparing to back up node-local LVM volumes.

- **Third-party CSI storage:**
  Verify that the external storage array reports healthy status and has sufficient capacity to accommodate workload relocation.

## 3. Manage non-migratable virtual machines and bare-metal workloads

Before evicting the host, identify and prepare any workloads that cannot be live-migrated by Harvester's automated Maintenance Mode.

### Non-Migratable Virtual Machines

Check if there are any [non-migratable virtual machines](../vm/live-migration.md#non-migratable-virtual-machines) on the target node. These workloads will block Maintenance Mode if not managed beforehand:

- **LVM local storage:** Virtual machines using node-local LVM volumes cannot live-migrate. Because LVM volumes are physically bound to host storage and do not replicate across nodes, you must create a verified external backup using [VM Backup and Restore](../vm/backup-restore.md) or explicitly restore/copy the workloads into PVCs provisioned on surviving nodes with surviving-host StorageClasses before deleting the original VMs and local PVCs. Simply cloning a VM without modifying its storage configuration preserves its node-specific StorageClass, leaving the cloned volume dependent on the decommissioning host.
- **Physical host devices:** Virtual machines assigned physical host devices—such as PCI passthrough devices (`PCIDevice`), vGPU profiles (`VGPUDevice`), or USB devices (`USBDevice`) bound to the target node—cannot live-migrate and will block Maintenance Mode.
- **Node-specific scheduling:** Virtual machines with explicit `nodeSelector` or node affinity rules targeting the removed host cannot be rescheduled onto other nodes without configuration changes.

:::tip
- Create a backup or snapshot for each non-migratable virtual machine.
- Detach any host devices or reconfigure the virtual machines to allow them to run on other nodes whenever possible.
- Stop any remaining non-migratable virtual machines manually.
:::

### Bare-Metal Container and GPU Workloads

If you deployed container workloads directly on Harvester cluster nodes using the [Rancher Bare-Metal Workloads feature](../rancher/baremetal-workloads.md) or third-party operators (such as the NVIDIA GPU Operator), review the following considerations before draining the host:

- **No live-migration support:** Unlike virtual machines, container pods do not support live migration. When Maintenance Mode drains the node, container pods are terminated and rescheduled onto surviving nodes.
- **Inspect active container workloads:**
  List all non-system container pods running on the target node:
  ```bash
  kubectl get pods -A -o wide --field-selector spec.nodeName=<node_name>
  ```
- **Verify surviving node readiness:**
  If the target host is dedicated to bare-metal workloads (for example, labeled with `harvesterhci.io/gpu-baremetal-workloads: "true"`) or runs pods with specific `nodeSelector` or hardware affinity rules, verify that surviving nodes have matching labels, available resources, and physical hardware (such as physical GPUs) before draining.
- **Graceful workload rescheduling:**
  Manually reschedule, drain, or scale down critical bare-metal container workloads via the Rancher UI or `kubectl` before triggering Maintenance Mode to avoid abrupt service interruptions or stateful workload corruption.

:::warning Operator Reconciliation and Scheduling Deadloops
Third-party bare-metal operators, custom controllers, or DaemonSets may define broad pod tolerations or aggressive reconciliation loops that fight the node eviction process—attempting to redeploy replacement pods onto the draining node or refusing to release finalizers. This can create eviction deadloops that stall node decommissioning indefinitely.

Ensure that all third-party bare-metal workloads and operators are configured or scaled down so they do not battle with the node eviction process. Configuring, troubleshooting, and managing arbitrary third-party bare-metal operators and applications is **out of the scope of this documentation**; consult your third-party operator or application vendor documentation for proper decommissioning procedures.
:::

## 4. Evict workloads from the target node

Before cordoning or draining the node, back up or export any critical diagnostic data, custom host configurations, or persistent host path data if necessary. Once workloads are evicted and the node is uninstalled, local ephemeral data and pod logs will no longer be accessible.

Whenever possible, enable [Maintenance Mode](./host.md#node-maintenance) on the target node directly from the Harvester UI via **⋮ > Enable Maintenance Mode** to automatically live-migrate virtual machines and workloads.

If non-migratable virtual machines prevent the node from entering Maintenance Mode, you can select the **Force** option on the **Enable Maintenance Mode** screen to shut down blocking workloads while preserving configured maintenance strategies. For more information, see [Node Maintenance](./host.md#node-maintenance).

All workloads have been successfully evicted if the node state is **Maintenance**.

![node-maintain-completed](/img/v1.10/host/node-maintain-completed.png)

:::info Two-node cluster considerations
In a two-node cluster (one control plane node and one worker node), the worker node can be placed into Maintenance Mode normally via the UI or `kubectl`. However, the single control plane node cannot be removed or placed into Maintenance Mode, as removing the sole control plane node destroys the API server and breaks the cluster.
:::

:::tip Canceling Maintenance Mode
If you need to cancel the eviction or abort the decommissioning process before running the uninstallation script, wait for the node draining process to reach **Completed** or **Error** (or **Evacuating**) state. Harvester does not permit disabling Maintenance Mode while draining is actively in progress. Once draining has completed or encountered an error, you can disable Maintenance Mode by selecting **⋮ > Disable Maintenance Mode** on the **Hosts** screen.
:::

## 5. Verify volume health after workload migration

During VM live migration, virtual machine volume engines detach from the target host and re-attach onto surviving hosts. Before proceeding to replica eviction, verify that the storage layer has settled:

1. In the [embedded Longhorn UI](../troubleshooting/harvester.md#access-embedded-rancher-and-longhorn-dashboards), return to the **Volume** screen.
2. Confirm that all volumes belonging to running, migrated virtual machines have successfully re-attached on surviving nodes and returned to the **Healthy** state.
   - If any volume temporarily entered a **Degraded** or syncing state during workload migration, wait for its replicas to fully synchronize before proceeding to evict replicas from the target host.
3. For stopped virtual machines (such as non-migratable VMs stopped in Step 3):
   - Confirm that their volume state is **Detached**. Detached Longhorn volumes do not run an active volume engine and normally report **Unknown** robustness; do not expect them to report `Healthy` until attached to an active workload.
   - Full evacuation of their replicas from the target host onto surviving nodes is verified after replica eviction in Step 6.

## 6. Evict storage replicas from the target node

Once virtual machines are no longer running on the target host and volume health has been verified, proceed to evict volume replicas to surviving nodes.

### Longhorn Distributed Storage

Longhorn volumes support online replica eviction to surviving nodes while virtual machines continue running. However, because active VMs continue writing to existing replicas until they are evicted, and replica rebuilds generate storage I/O and network traffic across surviving nodes, operators should account for this overhead during eviction:

1. In the [embedded Longhorn UI](../troubleshooting/harvester.md#access-embedded-rancher-and-longhorn-dashboards), go to the **Node** screen.

2. Select the node that you want to remove, click the icon in the **Operation** column, and then select **Edit node and disks**.

3. Configure the following settings:

    - **Node Scheduling**: Select **Disable**.
    - **Evict Requested**: Select **True**.

4. Click **Save**.

5. Go back to the **Node** screen and verify that the **Replicas** value for the node to be removed is **0**. This confirms that all volume replicas—including those belonging to detached volumes—have been completely evacuated onto surviving nodes.

6. Verify that `allowScheduling` is set to `false` on the Longhorn node object:

   ```bash
   kubectl get nodes.longhorn.io -n longhorn-system <node_name> -o jsonpath='{.spec.allowScheduling}'
   ```

   Confirm that the output returns `false`. Setting scheduling to disabled before host removal is essential to prevent Longhorn admission webhooks from rejecting resource deletion later.

:::important
Eviction cannot be completed if the remaining nodes cannot accept replicas from the node to be removed. In this case, some volumes will remain in the **Degraded** state until you add more nodes to the cluster.
:::

### LVM Local Storage (`harvester-csi-driver-lvm`)

The **harvester-csi-driver-lvm** add-on provisions node-local volumes directly on host volume groups. These volumes **do not have replicas** on other nodes and cannot be evicted by Longhorn:

:::warning Critical Data Protection for Local Storage
Node-local LVM volumes are physically tied to the target host's disks. If you delete the node without migrating or backing up these volumes, **the data on those local volumes will be permanently lost**. Verify that all local LVM PVCs on the target node have a verified external backup (or were copied into PVCs provisioned on surviving nodes with surviving-node StorageClasses) before proceeding.
:::

### Third-Party CSI Storage

For third-party storage drivers (such as external iSCSI, Fibre Channel, or NFS arrays), volume data is managed externally on the storage array. Confirm that volume attachments on the target node have detached cleanly.

## 7. Verify post-maintenance cluster health

Once the target node enters **Maintenance Mode** and storage replicas have been evacuated, do not proceed directly to node uninstallation. Workload migration and replica rebuilding place extra CPU, memory, network, and storage I/O pressure on surviving nodes. Verify that the cluster has stabilized before taking irreversible uninstallation steps.

Perform the following verification checks on an active control plane node:

1. **Node readiness and resource overhead:**
   Verify that all remaining nodes report `Ready` and have sufficient CPU and memory headroom to handle the relocated workloads:
   ```bash
   kubectl get nodes
   kubectl top nodes
   ```

2. **Pod and workload status:**
   Verify that no evicted pods or virtual machine instances are stuck in `Pending`, `CrashLoopBackOff`, or unschedulable states:
   ```bash
   kubectl get pods -A | grep -v -E 'Running|Completed'
   ```

3. **Abnormal cluster events:**
   Check for recent scheduling warnings, resource exhaustion alerts, or failed volume mounts triggered by the eviction:
   ```bash
   kubectl get events -A --field-selector type=Warning --sort-by='.metadata.creationTimestamp'
   ```

4. **Storage health:**
   In the Harvester UI (or embedded Longhorn UI), verify that all storage volume replicas have finished rebuilding across the remaining hosts and that no volumes remain degraded, syncing, or faulted.

5. **Critical system services:**
   Confirm that ingress controllers, CNI networking components, VIP / load balancer services, and stateful workloads have re-established connections and are serving traffic normally.

6. **VM migration stability check:**
   Confirm that all virtual machine migrations have fully completed and no unexpected background migrations are running across surviving nodes:
   ```bash
   kubectl get virtualmachineinstancemigrations.kubevirt.io -A
   ```
   All migration objects should report completed or be cleared before proceeding.

7. **Observation window:**
   Allow an observation window (for example, 15 to 30 minutes) before initiating node uninstallation. Monitor node load averages, storage I/O, and VM responsiveness to confirm cluster stability under sustained load.

:::warning Stop / Go Gate
If the cluster exhibits degraded storage, unhealthy pods, or resource saturation following workload eviction, **stop immediately**. Resolve and recover cluster health before proceeding to uninstall services or delete node objects.
:::

## 8. Transfer etcd leadership and delete RKE2 services

Before uninstalling services from a control plane node, proactively verifying and transferring active etcd leadership is recommended. Then proceed with the RKE2 uninstallation script and system shutdown.

### Control Plane and etcd Leadership Transfer (Control Plane Nodes Only, Recommended)

:::info Recommended Practice

Although etcd automatically handles leader elections and failover in most scenarios, proactively transferring leadership before terminating control plane services is recognized as a recommended engineering practice. A proactive handover avoids transient election timeouts and prevents potential API server latency while surviving members elect a new leader.

:::

If the target node to be removed is a control plane node, verify etcd leadership and perform a manual handover:

1. **Check current etcd leadership:**

   Log in to any active control plane node and query the etcd cluster member status:

   ```bash
   ETCDCTL_API=3 kubectl exec -n kube-system etcd-<active_control_plane_node> -- etcdctl \
       --cacert=/var/lib/rancher/rke2/server/tls/etcd/server-ca.crt \
       --cert=/var/lib/rancher/rke2/server/tls/etcd/server-client.crt \
       --key=/var/lib/rancher/rke2/server/tls/etcd/server-client.key \
       endpoint status --cluster -w table
   ```

   The following example output displays the endpoint status for a three-node control plane cluster:

   ![etcd-endpoint-status](/img/v1.10/host/node-removal-etcd-endpoint-status-1.png)

   In the command output table, locate the target node by its IP address in the **ENDPOINT** column:

   - If **IS LEADER** is `false`, you can proceed directly to uninstallation.
   - If **IS LEADER** is `true`, proceed to transfer leadership to a surviving control plane node.

2. **Transfer etcd leadership:**

   1. From the endpoint status table, select a surviving control plane node that has **IS LEADER** set to `false` and **IS LEARNER** set to `false`. Record its member ID (hexadecimal value in the **ID** column).

   2. Execute the `move-leader` command from the etcd pod of the current leader node to the selected surviving member ID:

      ```bash
      ETCDCTL_API=3 kubectl exec -n kube-system etcd-<target_leader_node> -- etcdctl \
          --cacert=/var/lib/rancher/rke2/server/tls/etcd/server-ca.crt \
          --cert=/var/lib/rancher/rke2/server/tls/etcd/server-client.crt \
          --key=/var/lib/rancher/rke2/server/tls/etcd/server-client.key \
          move-leader <TARGET_SURVIVING_MEMBER_ID>
      ```

   3. Re-run `endpoint status --cluster -w table` to confirm that **IS LEADER** is now `true` on a surviving node.

### Delete RKE2 Services and Shut Down the Node

:::warning Critical Warnings Before Running `/opt/rke2/bin/rke2-uninstall.sh`

- **No confirmation prompt (immediate, irreversible destruction):** The script executes immediately **without asking for confirmation or double-confirmation** (`y/n`). Once invoked, it cannot be canceled, stops cluster services immediately, and permanently destroys local node configurations and cluster data.

- **Target node only:** You must run the uninstall script **only on the target node to be removed**. Running this script on an active control plane node will destroy its local cluster services. Always verify your current hostname (using `hostname`) before running the command.

- **Script self-deletion:** The script removes itself (`/opt/rke2/bin/rke2-uninstall.sh`) upon completion.

:::

1. Log in to the target node using the `root` account.

2. Verify your current hostname:
   ```bash
   hostname
   ```

3. Run the script `/opt/rke2/bin/rke2-uninstall.sh` to remove RKE2 services running on the node.

4. Verify that RKE2 services and virtual interfaces have terminated:

   - **Check process termination:**
     ```bash
     ps aux | grep kubelet
     ```
     Only the `grep` process itself should be listed in the output.

   - **Check network interfaces:**
     ```bash
     ip link
     ```
     Only physical interfaces and management bridges should remain active. Virtual overlay and container interfaces (such as `cali*` or `flannel*`) should no longer be present.

   - **Check Harvester UI status:**
     On the **Hosts** page of the Harvester UI, the host displays a red **Maintenance** status with the warning message `Kubelet stopped posting node status`.

   ![uninstalled-node](/img/v1.10/host/node-removal-normally-uninstalled.png)

5. Shut down the node and **keep it powered off** (or physically disconnect it from the network). Keeping the node powered off prevents it from accidentally booting into leftover local configurations or attempting cluster re-registration before disk sanitization.

## 9. Remove the node

To complete the node removal from the cluster, delete the Kubernetes node object using either the Harvester UI or `kubectl`:

### Option A: Via Harvester UI (Recommended)

1. On the Harvester UI, go to the **Hosts** screen.

2. Locate the node that you want to remove, and then click **⋮ > Delete**.

![delete-node](/img/v1.10/host/delete-node.png)

This deletion process typically completes within one minute. If the UI status does not update automatically, refresh your browser to reload the cluster state. Once completed, the remaining cluster hosts will display a healthy **Ready** state:

![cluster-ready-after-removal](/img/v1.10/host/node-removal-after-ready-again.png)

### Option B: Via `kubectl` CLI

1. List the current nodes:
   ```bash
   kubectl get nodes
   ```

2. Delete the node object:
   ```bash
   kubectl delete node <node_name>
   ```

3. Confirm that the node is no longer listed in the cluster output.

### Post-Removal Resource Cleanup

After deleting the Kubernetes node object, verify and clean up any remaining host-specific custom resources:

1. **Longhorn node and block device resources:**
   - **Longhorn node object (`nodes.longhorn.io`):**
     When the node is being deleted, Harvester disables scheduling on the corresponding Longhorn node. After the Kubernetes node is deleted, Longhorn removes the Longhorn node automatically. If replicas or engines remain on the Longhorn node (for example, because [Step 6](#6-evict-storage-replicas-from-the-target-node) was skipped), Longhorn rejects the removal. In this case, Harvester retries every 5 minutes until Longhorn cleans up the remaining replicas and engines. Once the Longhorn node is removed, you can add a host with the same name to the cluster without manually deleting the Longhorn node.

     Verify whether Longhorn has automatically cleaned up the node resource:
     ```bash
     kubectl get nodes.longhorn.io -n longhorn-system <node_name>
     ```
     If the resource persists, refer to [Longhorn Node Resource Persists After Host Removal](#longhorn-node-resource-persists-after-host-removal).
   - **Orphaned block devices (`blockdevices.harvesterhci.io`):**
     Check for and delete any remaining block device resources associated with the removed host:
     ```bash
     kubectl get blockdevices.harvesterhci.io -n longhorn-system -l kubernetes.io/hostname=<node_name>
     kubectl delete blockdevices.harvesterhci.io -n longhorn-system -l kubernetes.io/hostname=<node_name>
     ```

2. **Cluster network VLAN configurations (`VlanConfig`):**
   Each Network Config under Cluster Networks is backed by a `VlanConfig` resource (`vlanconfigs.network.harvesterhci.io` / `vc`). If a `VlanConfig` specifically selected the decommissioned node (for example, through `spec.nodeSelector` targeting `kubernetes.io/hostname: <node_name>` or a host-specific label for unique NIC slot configurations):
   ```bash
   kubectl get vc
   ```
   If a `VlanConfig` was created exclusively for the removed host, delete it (`kubectl delete vc <name>` or remove the Network Config in the Harvester UI under **Networks > Cluster Networks**). If the `VlanConfig` selects multiple nodes, edit its `spec.nodeSelector` to exclude the removed host.

3. **PCI, vGPU, SRIOV, and USB device resources (`devices.harvesterhci.io`):**
   When a Kubernetes node is deleted, Harvester's device controller automatically triggers removal of host-specific device custom resources. However, verify that no orphaned device objects or claims remain stuck (for example, due to lingering finalizers):
   - **PCI devices and claims:**
     ```bash
     kubectl get pcidevices.devices.harvesterhci.io -l nodename=<node_name>
     kubectl get pcideviceclaims.devices.harvesterhci.io -o jsonpath='{range .items[?(@.spec.nodeName=="<node_name>")]}{.metadata.name}{"\n"}{end}'
     ```
   - **vGPU and SRIOV GPU/network devices:**
     ```bash
     kubectl get vgpudevices.devices.harvesterhci.io -l nodename=<node_name>
     kubectl get sriovgpudevices.devices.harvesterhci.io -l nodename=<node_name>
     kubectl get sriovnetworkdevices.devices.harvesterhci.io -l nodename=<node_name>
     ```
   - **USB devices and claims:**
     ```bash
     kubectl get usbdevices.devices.harvesterhci.io -l nodename=<node_name>
     kubectl get usbdeviceclaims.devices.harvesterhci.io -o jsonpath='{range .items[?(@.status.nodeName=="<node_name>")]}{.metadata.name}{"\n"}{end}'
     ```
   - **Node device record:**
     ```bash
     kubectl get nodes.devices.harvesterhci.io <node_name>
     ```
   If any device resources or claims persist after node deletion, delete them manually (`kubectl delete <resource> <name>`) and ensure lingering finalizers (such as `wrangler.cattle.io/PCIDeviceClaimOnRemove`) are cleared.

4. **Host network configurations (`HostNetworkConfig`):**
   `HostNetworkConfig` (`hnc`) is a cluster-scoped resource. If you configured host networks using `static` mode, static IP assignments are defined per node in `spec.ips` (or `spec.hostMultiFamilyIPs`):
   ```bash
   kubectl get hnc
   ```
   If any `HostNetworkConfig` includes a static IP mapping for the removed node under `spec.ips` or `spec.hostMultiFamilyIPs`, edit the configuration (in the Harvester UI under **Networks > Host Networks** or via `kubectl edit hnc <name>`) and remove the decommissioned node's entry from the map.

5. **Cloud-native node configurations (`CloudInit`):**
   If you created custom OS configurations using the [CloudInit CRD](../advanced/cloudinitcrd.md) that targeted the decommissioned node specifically via `matchSelector` (such as `kubernetes.io/hostname: <node_name>`), check your cluster's `CloudInit` resources:
   ```bash
   kubectl get cloudinit
   ```
   If a `CloudInit` resource was created exclusively for the removed host, delete it (`kubectl delete cloudinit <name>`). If a shared `CloudInit` resource targeted specific host labels, update its `matchSelector` accordingly.

6. **Other node-targeted resources:**
   Check for any other cluster resources that specifically target or reference the decommissioned node, and update them as necessary:
   - **Workload scheduling rules:** Verify whether any virtual machines or workloads define explicit node selectors (`nodeSelector`), node affinity, or anti-affinity rules referencing the removed host name or its unique labels.
   - **Hardware and device passthrough:** Check if any external device configurations or USB passthroughs were assigned to workloads from the removed host.
   - **Storage and network configurations:** Verify if any StorageClasses, custom storage networks, or ClusterNetwork node selectors specifically targeted the removed node.

   Update or remove any obsolete references to ensure workloads continue scheduling seamlessly onto the remaining active nodes.

7. **Re-evaluate and restore Virtual Machine Auto Balance (Optional):**
   If you disabled the [Virtual Machine Auto Balance add-on](../advanced/addons/virtual-machine-auto-balance.md) in Step 1, review sustained CPU and memory utilization on the surviving nodes before re-enabling it. Because the cluster now has one fewer host, baseline utilization on the remaining nodes will be higher. Review and adjust the `thresholds` and `targetThresholds` in the Descheduler policy before re-enabling the add-on (**Advanced > Add-ons > virtual-machine-auto-balance > ⋮ > Enable** or via `kubectl patch addon descheduler -n kube-system --type=merge -p '{"spec":{"enabled":true}}'`).

:::important
The deletion process deletes cluster components and configurations without wiping local disks and bootloader partitions. Refer to [Post-Removal Disk Cleanup](#post-removal-disk-cleanup) for instructions on drive sanitization and node repurposing.
:::

## Known Issues

### Node Stuck in "Draining" State During Removal

#### Symptom

During node deletion, the host status displayed on the UI typically is `Kubelet stopped posting node status`.

If the UI displays `Node is draining due to kubelet/node not ready`, or toggles between `Kubelet stopped posting node status` and `Node is draining due to kubelet/node not ready` for more than 5 minutes without removing the host, you have encountered this issue. In the backend, `fleet-agent` pods are repeatedly scheduled onto the target node, creating a continuous `Terminating` loop that prevents node deletion.

![re-drain-node](/img/v1.10/host/node-removal-node-draining.png)

```text
cattle-fleet-local-system         fleet-agent-6dfc5584bf-4jm7r                            0/1     Terminating   0              46s     <none>            harv42   <none>           <none>
cattle-fleet-local-system         fleet-agent-747c7b5f98-44lq5                            0/1     Pending       0              46s     <none>            harv42   <none>           <none>
cattle-fleet-system               fleet-controller-6c5d89f545-q925w                       3/3     Running       3 (126m ago)   3h10m   10.52.0.8         harv31   <none>           <none>
```

#### Cause

During node deletion, the changing cluster topology prompts `fleet-controller` to roll out new revisions of the `fleet-agent` deployment. Because `fleet-agent` includes broad tolerations (such as `node.kubernetes.io/unreachable:NoSchedule` and `node.kubernetes.io/unschedulable:NoSchedule`), `kube-scheduler` may continue to select the draining node as a valid target and redeploy agent pods onto it.

:::note

This is an intermittent issue caused by a scheduling race condition. It occurs most frequently on clusters with **three or more management nodes** when one of those management nodes is being deleted, as `kube-scheduler` attempts to schedule replacement `fleet-agent` pods onto it.

:::

#### Workaround

The `fleet-agent` deployment template includes a soft node affinity rule, which you can use to break the scheduling loop. By default, Harvester nodes do not carry the `fleet.cattle.io/agent` label.

```yaml
spec:
  affinity:
    nodeAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
      - preference:
          matchExpressions:
          - key: fleet.cattle.io/agent
            operator: In
            values:
            - "true"
        weight: 1
```

Temporarily assigning `fleet.cattle.io/agent=true` to a healthy node (other than the node being deleted) increases its scheduling weight. This forces `kube-scheduler` to steer replacement `fleet-agent` pods away from the draining node.

1. Temporarily pin fleet-agent to a healthy active node:

    ```bash
    kubectl label node <healthy-active-node> fleet.cattle.io/agent=true --overwrite
    ```

2. Monitor the node deletion status on the Harvester UI until the process completes.

3. Remove the temporary label after the node is successfully deleted from the cluster:

    ```bash
    kubectl label node <healthy-active-node> fleet.cattle.io/agent-
    ```

**Related Issue**

[#11349](https://github.com/harvester/harvester/issues/11349)

### Longhorn Node Resource Persists After Host Removal

#### Symptom

After a node is removed from the Harvester cluster, its corresponding Longhorn node resource (`nodes.longhorn.io`) may persist in the `longhorn-system` namespace.

When you attempt to delete the resource manually, the Longhorn admission webhook blocks the deletion:

```text
The request is invalid: : could not delete node <node_name> with node ready condition is False, reason is KubernetesNodeGone, node schedulable true, and 0 replica, 0 engine running on it
```

Attempts to force-delete the object by manually removing its finalizers (`metadata.finalizers`) will also fail because the admission webhook intercepts and rejects the update request.

If you later re-add a host to the cluster using the same node name while this stale resource exists, Longhorn may report that the node's disks are not ready or fail to provision storage pools for the newly added node.

#### Cause

The Longhorn admission webhook prevents node resource deletion while `allowScheduling` is set to `true`, even if the underlying Kubernetes node has been deleted and no replicas or engines are running on it. This occurs if [Step 6 (Evict storage replicas from the target node)](#6-evict-storage-replicas-from-the-target-node) was skipped or if node scheduling was not disabled before uninstallation.

#### Workaround

1. Disable scheduling on the stale Longhorn node resource:

    ```bash
    kubectl patch nodes.longhorn.io <node_name> -n longhorn-system --type=merge -p '{"spec":{"allowScheduling":false}}'
    ```

2. Delete the Longhorn node resource:

    ```bash
    kubectl delete nodes.longhorn.io <node_name> -n longhorn-system
    ```

**Related Issue**

[#12534](https://github.com/harvester/harvester/issues/12534)

## Post-Removal Disk Cleanup

The uninstallation script removes container runtimes and Kubernetes configurations, but it **does not** wipe local storage drives or bootloader partitions.

If the decommissioned node is rebooted without reformatting its drives, it will load leftover installation data locally or attempt re-registration with the cluster.

![node-leftover](/img/v1.10/host/node-removal-leftover.png)

:::warning Drive Sanitization and Safety

- **Keep decommissioned nodes powered off:** Keep the decommissioned host powered off or physically disconnected from the network until drive sanitization or re-imaging is performed.

- **Hand off to IT or storage administration:** Transfer the decommissioned host to your IT infrastructure or system administration team to perform drive sanitization compliant with your organization's data retention and hardware lifecycle policies.

- **Avoid running wiping commands on active OS:** Do not run raw disk-wiping utilities (such as `wipefs` or `dd`) on the active mounted OS root disk while booted into the system, as destroying mounted filesystems will cause immediate kernel panics and data corruption.

- **Re-installing / re-adding to cluster:** To re-add the node to a Harvester cluster, reinstall it from the Harvester ISO. The installer wipes and reformats the OS drive. Automated installations can configure the `install.wipe_all_disks: true` (or `wipeAllDisks`) option to clean target drives automatically.

:::
