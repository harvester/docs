---
id: host-management
sidebar_position: 1
sidebar_label: Host Management
title: "Host Management"
---

<head>
  <link rel="canonical" href="https://docs.harvesterhci.io/v1.9/host"/>
</head>

Users can view and manage Harvester nodes from the host page. The first node always defaults to be a management node of the cluster. When there are three or more nodes, the two other nodes that first joined are automatically promoted to management nodes to form a HA cluster.

:::note

Because Harvester is built on top of Kubernetes and uses etcd as its database, the maximum node fault toleration is one when there are three management nodes.

:::

![host.png](/img/v1.2/host/host.png)

:::info

Harvester reserves CPU resources for system-level operations on each node. For more information, see [Calculation of Shared CPU Pool](../vm/cpu-pinning.md#calculation-of-shared-cpu-pool). This is why the total cores shown on the CPU column is slightly less than the real CPU cores on each node.

:::
## Host IP Inconsistency Message on Dual-Stack Clusters

On a [dual-stack cluster](../networking/dual-stack.md) (experimental), the host list may display the following message for every node:

```
Host IP is inconsistent, current IP: <IPv4 address>,<IPv6 address>, initial IP: <IPv4 address>
```

This is a false positive and a known issue in v1.10 caused by a Harvester UI limitation. The UI compares the current and initial host IPs as plain strings rather than parsing IP addresses. On a dual-stack cluster, the current host IP includes both an IPv4 and an IPv6 address while the initial host IP has only the IPv4 address, causing a string mismatch even when the IPv4 address of the node has not changed.

If the IPv4 address in the message is the same as the initial IP, you can ignore the message. The issue is tracked in [harvester/harvester#10770](https://github.com/harvester/harvester/issues/10770).

## Node Maintenance

Admin users can enable Maintenance Mode (select **⋮ > Enable Maintenance Mode**) to automatically evict all virtual machines from a node. This mode leverages [batch migration](../vm/live-migration.md#automatically-triggered-batch-migration) to move the [live-migratable virtual machines](../vm/live-migration.md#live-migratable-virtual-machines) to other nodes, which is useful when you need to reboot, upgrade firmware, or replace hardware components. At least two active nodes are required to use this feature.

[Non-migratable virtual machines](../vm/live-migration.md#non-migratable-virtual-machines) can prevent the node from activating Maintenance Mode. When this occurs, you must identify and manually shut down those virtual machines. For more information, see [Live Migration](../vm/live-migration.md).

If you want to force individual VMs to shut down instead of migrating to other nodes, add the label `harvesterhci.io/maintain-mode-strategy` and one of the following values to those VMs:

- `Migrate`: Live-migrates the VM to another node in the cluster. This is the default behavior if the label `harvesterhci.io/maintain-mode-strategy` is not set.
- `ShutdownAndRestartAfterEnable`: Restarts the VM after the node switches to maintenance mode. The VM is scheduled on a different node.
- `ShutdownAndRestartAfterDisable`: Shuts down the VM when maintenance mode is enabled, and restarts the VM when maintenance mode is disabled. The VM stays on the same node.
- `Shutdown`: Shuts down the VM when maintenance mode is enabled. The VM remains powered off instead of restarting.

You can select the **Force** option on the **Enable Maintenance Mode** screen to forcibly shut down non-migratable virtual machines that would otherwise block Maintenance Mode. Harvester preserves configured maintenance strategies. Virtual machines labeled with `ShutdownAndRestartAfterEnable` or `ShutdownAndRestartAfterDisable` still restart at the designated stage.

If you want to execute a special command before shutting down a VM, consider using the [container lifecycle hook](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/#container-hooks) `PreStop`.

![node-maintenance.png](/img/v1.2/host/node-maintenance.png)

## Cordoning a Node

Cordoned nodes are marked as unschedulable. Cordoning is useful when you want to prevent new workloads from being scheduled on a node. You can uncordon a node to make it schedulable again.

![cordon-node.png](/img/v1.2/host/cordon-nodes.png)

:::note

- Cordoned worker nodes are never considered for promotion to management nodes.
- You must uncordon all nodes before upgrading Harvester to a newer version.

:::

## Deleting a Node

:::caution

Before removing a node from a Harvester cluster, determine if the remaining nodes have enough computing and storage resources to take on the workload from the node to be removed. Check the following:

- Current resource usage in the cluster (on the **Hosts** screen of the Harvester UI)
- Ability of the remaining nodes to maintain enough replicas for all volumes

If the remaining nodes do not have enough resources, VMs might fail to migrate and volumes might degrade when you remove a node.

:::

### 1. Check if the node can be removed from the cluster.

You can safely remove a control plane node depending on the quantity and availability of other nodes in the cluster.

- The cluster has three control plane nodes and one or more worker nodes.

  When you remove a control plane node, a worker node will be promoted to control plane node. Harvester v1.3.0 allows you to assign a role to each node that joins a cluster. In earlier Harvester versions, worker nodes were randomly selected for promotion. If you prefer to promote specific nodes, please see [Role Management](./host.md#role-management) and [Harvester Configuration](../install/harvester-configuration.md#installrole) for more information.

  :::note
  Automatic node promotion occurs only when a control plane node is deleted from the cluster. This does not include situations wherein a node becomes unavailable due to failed health checks. The unhealthy node retains its role.
  :::

- The cluster has three control plane nodes and no worker nodes.

  You must add a new node to the cluster before removing a control plane node. This ensures that the cluster always has three control plane nodes and that a quorum can be formed even if one control plane node fails.

- The cluster has only two control plane nodes and no worker nodes.

  Removing a control plane node in this situation is not recommended because etcd data is not replicated in a single-node cluster. Failure of a single node can cause etcd to lose its quorum and shut the cluster down.


### 2. Check the status of volumes.

1. Access the [embedded Longhorn UI](../troubleshooting/harvester.md#access-embedded-rancher-and-longhorn-dashboards).

1. Go to the **Volume** screen.

1. Verify that the state of all volumes is **Healthy**.

### 3. Evict replicas from the node to be removed.

1. Access the [embedded Longhorn UI](../troubleshooting/harvester.md#access-embedded-rancher-and-longhorn-dashboards).

1. Go to the **Node** screen.
1. Select the node that you want to remove, click the icon in the **Operation** column, and then select **Edit node and disks**.

1. Configure the following settings:

    - **Node Scheduling**: Select **Disable**.
    - **Evict Requested**" Select **True**.

1. Click **Save**.

1. Go back to the **Node** screen and verify that **Replicas** value for the node to be removed is **0**.


:::info important
Eviction cannot be completed if the remaining nodes cannot accept replicas from the node to be removed. In this case, some volumes will remain in the **Degraded** state until you add more nodes to the cluster.
:::

### 4. Manage non-migratable Virtual Machines.

Check if there are any [non-migratable virtual machine](../vm/live-migration.md#non-migratable-virtual-machines).

:::tip
- Create a backup or snapshot for each non-migratable virtual machine.
- Change the virtual machines to let them run on other nodes as more as possible.
- Stop the remaining non-migratable virtual machines manually.
:::

### 5. Evict workloads from the node to be removed.

If your cluster is running Harvester v1.1.2 or later, you can enable [Maintenance Mode](./host.md#node-maintenance) on the node to automatically live-migrate VMs and workloads. You can also [manually live-migrate](/vm/live-migration.md#starting-a-migration) VMs to other nodes.

All workloads have been successfully evicted if the node state is **Maintenance**.

![node-maintain-completed.png](/img/v1.3/host/node-maintain-completed.png)

:::info important
If a cluster has only two control plane nodes, Harvester does not allow you to enable Maintenance Mode on any node. You can manually drain the node to be removed using the following command:

```
kubectl drain <node_name> --force --ignore-daemonsets --delete-local-data --pod-selector='app!=csi-attacher,app!=csi-provisioner'
```

Again, removing a control plane node in this situation is **not recommended** because etcd data is not replicated. Failure of a single node can cause etcd to lose its quorum and shut the cluster down.
:::

### 6. Delete RKE2 services and shut down the node.

:::warning

**Critical Warnings Before Running the Uninstall Script `/opt/rke2/bin/rke2-uninstall.sh`**

- You must run the script **only on the target node**. Always verify your current hostname (using `hostname`) before running the command.

- The script runs immediately **without asking for confirmation** (`y/n`). Once invoked, it stops services and permanently destroys node configurations and local data.

:::

1. Log in to the node using the root account.

1. Run the script `/opt/rke2/bin/rke2-uninstall.sh` to delete RKE2 services running on the node.

1. Shut down the node.

### 7. Remove the node.

1. On the Harvester UI, go to the **Hosts** screen.

1. Locate the node that you want to remove, and then click **⋮ > Delete**.

![delete.png](/img/v1.2/host/delete-node.png)

This deletion process typically completes within one minute. If the UI status does not update automatically, refresh your browser to reload the cluster state.

:::important

The process deletes cluster components and configurations without wiping local disks and bootloader partitions.

Transfer the decommissioned host to your IT infrastructure or system administration team for drive sanitization procedures compliant with your organization's data retention and hardware lifecycle policies.

:::

### Known Issue: Node Stuck in "Draining" State During Removal

**Symptom**

During node deletion, the host status displayed on the UI typically is `Kubelet stopped posting node status`.

![uninstalled-node.png](/img/v1.9/host/node-removal-normally-uninstalled.png)

If the UI displays `Node is draining due to kubelet/node not ready`, or toggles between `Kubelet stopped posting node status` and `Node is draining due to kubelet/node not ready` for more than 5 minutes without removing the host, you have encountered this issue. In the backend, `fleet-agent` pods are repeatedly scheduled onto the target node, creating a continuous `Terminating` loop that prevents node deletion.

![re-drain-node.png](/img/v1.9/host/node-removal-node-draining.png)

```sh
$ kubectl get pods -A -owide | grep fleet
cattle-fleet-local-system         fleet-agent-6dfc5584bf-4jm7r                            0/1     Terminating   0              46s     <none>            harv42   <none>           <none>
cattle-fleet-local-system         fleet-agent-747c7b5f98-44lq5                            0/1     Pending       0              46s     <none>            harv42   <none>           <none>
cattle-fleet-system               fleet-controller-6c5d89f545-q925w                       3/3     Running       3 (126m ago)   3h10m   10.52.0.8         harv31   <none>           <none>
```

**Cause**

During node deletion, the changing cluster topology prompts `fleet-controller` to roll out new revisions of the `fleet-agent` deployment. Because `fleet-agent` includes broad tolerations (such as `node.kubernetes.io/unreachable:NoSchedule` and `node.kubernetes.io/unschedulable:NoSchedule`), `kube-scheduler` may continue to select the draining node as a valid target and redeploy agent pods onto it.

:::note

This is an intermittent issue caused by a scheduling race condition. It occurs most frequently on clusters with **three or more management nodes** when one of those management nodes is being deleted, as `kube-scheduler` attempts to schedule replacement `fleet-agent` pods onto it.

:::

**Workaround**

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

    ```sh
    kubectl label node <healthy-active-node> fleet.cattle.io/agent=true --overwrite
    ```

1. Monitor the node deletion status on the Harvester UI until the process completes.

1. Remove the temporary label after the node is successfully deleted from the cluster.

    ```sh
    kubectl label node <healthy-active-node> fleet.cattle.io/agent-
    ```

**Related Issue**

[#11349](https://github.com/harvester/harvester/issues/11349)

## Role Management

Hardware issues may force you to replace the management node. In earlier Harvester versions, accurately promoting a specific worker node to a management node was not easy. Harvester v1.3.0 improves the process by introducing the following roles:

- **Management**: Allows a node to be prioritized when Harvester promotes nodes to management nodes.
- **Witness**: Restricts a node to being a witness node (only functions as an etcd node) in a specific cluster.
- **Worker**: Restricts a node to being a worker node (never promoted to management node) in a specific cluster.

:::caution
Harvester currently allows only one witness node in the cluster.
:::

For more information about assigning roles to nodes, see [ISO Installation](../install/iso-install.md).

## Multi-disk Management

### Add Additional Disks

Users can view and add multiple disks as additional data volumes from the edit host page.

1. Go to the **Hosts** page.
2. On the node you want to modify, click **⋮ > Edit Config**.

![Edit Config](/img/v1.4/host/multidisk-mgmt-01.png)

3. Select the **Storage** tab and click **Add Disk**.

![Add Disks](/img/v1.4/host/multidisk-mgmt-02.png)

4. Select a provisioner for the disk.

  - **LonghornV1 (CSI)**: This is the default provisioner.

    ![Provisioner LonghornV1](/img/v1.4/host/multidisk-mgmt-03.png)

    You must set **Force Formatted** to **Yes** if the block device has never been force-formatted.

    ![Force Format](/img/v1.4/host/multidisk-mgmt-08.png)

  - **LonghornV2 (CSI)**: Select this provisioner if you want to use the [Longhorn V2 Data Engine](../advanced/longhorn-v2.md).

    ![Provisioner LonghornV2](/img/v1.4/host/multidisk-mgmt-04.png)

  - **LVM**: Select this provisioner if you want to use [local storage](../advanced/addons/lvm-local-storage.md) to create persistent volumes for your workloads.

    ![Provisioner LVM](/img/v1.4/host/multidisk-mgmt-05.png)

5. Click **Save**.

6. On the host details screen, verify that the disks were added and the correct provisioner was set.

You can also add [storage tags](#storage-tags) if you want Longhorn volume data to be stored on specific nodes or disks. Storage tags can only be used with the **LonghornV1 (CSI)** and **LonghornV2 (CSI)** provisioners.

![disk tag 01](/img/v1.4/host/multidisk-mgmt-06.png)

![disk tag 02](/img/v1.4/host/multidisk-mgmt-07.png)


:::note

If you are testing Harvester in a QEMU environment, you'll need to use QEMU v6.0 or later. Previous versions of QEMU will always generate the same WWN for NVMe disks emulation. This will cause Harvester to not add the additional disks. However, you can still add a virtual disk with the SCSI controller. The WWN information could be added manually along with the disk attach operation. For more details, please refer to the [script](https://github.com/harvester/vagrant-rancherd/blob/2782981b6017754d016f5b72d630dff4895f7ad6/scripts/attach-disk.sh#L75).

:::

### Storage Tags

The storage tag feature enables only certain nodes or disks to be used for storing Longhorn volume data. For example, performance-sensitive data can use only the high-performance disks which can be tagged as `fast`, `ssd` or `nvme`, or only the high-performance nodes tagged as `baremetal`.

This feature supports both disks and nodes.

#### Setup

The tags can be set up through the Harvester UI on the host page:

1. Click `Hosts` -> `Edit Config` -> `Storage`
1. Click `Add Host/Disk Tags` to start typing and hit enter to add new tags.
1. Click `Save` to update tags.
1. On the [StorageClasses](../advanced/storageclass.md) page, create a new storage class and select those defined tags on the `Node Selector` and `Disk Selector` fields.

All the existing scheduled volumes on the node or disk won’t be affected by the new tags.

:::note

When multiple tags are specified for a volume, the disk and the nodes (that the disk belongs to) must have all the specified tags to become usable.

:::

### Remove disks

Before removing a disk, you must first evict Longhorn replicas on the disk.

:::note

The replica data would be rebuilt to another disk automatically to keep the high availability.

:::

:::note

If the disk contains the last healthy replica of a volume or backing image, disk removal will be rejected. If a single replica of those objects was configured, move the replica to another disk or remove the objects altogether to acknowledge that you don't need them. If there was a fault in the replication, fix the faulty replicas on the other disks before proceeding with the deletion of the current one. For a Longhorn v2 volume that has never been attached, if its last replica is deleted, Longhorn incorrectly triggers a rebuild on another disk. This rebuilt replica is then marked as healthy, causing the disk to become undeletable even though it contains no valid data tracked in [Issue #12189](https://github.com/longhorn/longhorn/issues/12189). To delete the disk, remove the volume first.

:::

#### Identify the disk to remove (Harvester dashboard)
1. Go to the **Hosts** page.
2. On the node containing the disk, select the node name and go to the **Storage** tab.
3. Find the disk you want to remove. Let's assume we want to remove `/dev/sdb`, and the disk's mount point is `/var/lib/harvester/extra-disks/1b805b97eb5aa724e6be30cbdb373d04`.

![Find disk to remove](/img/v1.2/host/remove-disks-harvester-find-disk.png)

#### Evict replicas (Longhorn dashboard)
1. Please follow [this session](../troubleshooting/harvester.md#access-embedded-rancher-and-longhorn-dashboards) to enable the embedded Longhorn dashboard.
2. Visit the Longhorn dashboard and go to the **Node** page.
3. Expand the node containing the disk. Confirm the mount point `/var/lib/harvester/extra-disks/1b805b97eb5aa724e6be30cbdb373d04` is in the disks list.

![Check the removing disk](/img/v1.2/host/remove-disks-longhorn-nodes.png)

4. Select **Edit node and disks**.

![Edit node and disks](/img/v1.2/host/remove-disks-longhorn-nodes-edit.png)

5. Scroll to the disk you want to remove.
- Set `Scheduling` to `Disable`.
- Set `Eviction Requested` to `True`.
- Select **Save**. Do not select the delete icon.

![Evict disk](/img/v1.2/host/remove-disks-longhorn-nodes-evict-disk.png)

6. The disk will be disabled. Please wait until the disk replica count becomes `0` to proceed with removing the disk.

![Wait replicas](/img/v1.2/host/remove-disks-longhorn-wait-replicas.png)

#### Remove the disk (Harvester dashboard)
1. Go to the **Hosts** page.
2. On the node containing the disk, select **⋮ > Edit Config**.
3. Go to the **Storage** tab and select **x**  to remove the disk.

![Remove disk](/img/v1.2/host/remove-disks-harvester-remove.png)

4. Select **Save** to remove the disk.


## Topology spread constraints

_Available as of v1.1.0_

[Node labels](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/#node-labels) are used to identify the topology domains that each node is in. You can configure labels such as [`topology.kubernetes.io/zone`](https://kubernetes.io/docs/reference/labels-annotations-taints/#topologykubernetesiozone) on the Harvester UI.

1. Go to the **Hosts** screen.
1. Locate the target node in the list, and then select **⋮ > Edit Config**.
1. On the **Labels** tab, click **Add Label** and then specify the label `topology.kubernetes.io/zone` and a value.
1. Click **Save**.

The label is automatically synchronized with the corresponding Longhorn node.


## Hugepages

_Available as of v1.7.0_

Hugepages are a memory management feature of the Linux kernel, which allows it to allocate memory in chunks significantly larger than the default of 4 kilobytes. By using a larger page size, the kernel potentially spends less CPU time doing memory allocation than it would otherwise. This in turn can increase overall system performance.

There are two types of hugepages:

- Persistent or static: Pre-allocated based on relevant kernel boot parameters or Harvester settings
- Anonymous or transparent: Allocated and deallocated automatically by the kernel

You can view information about the current hugepages allocation for each node.

1. On the Harvester UI, go to the **Hosts** screen.
1. Click the target node, then select the **Hugepages** tab.

The information on the **Hugepages** tab is divided into three sections:

- **Meminfo**: Shows the total amount of memory in use for anonymous (transparent) hugepages, the default hugepage size, and details about persistent (static) hugepages.

    The **Anonymous Hugepages (bytes)** field typically shows a large value, reflecting RAM automatically utilized by the kernel for transparent hugepages.

    Conversely, the **Total Hugepages** field, which represents statically allocated hugepages, typically remains at `0`. You will only see a non-zero value here if the user has specifically allocated static hugepages, or if the Longhorn V2 Data Engine is enabled.

- **Transparent Hugepages**: Shows the current transparent hugepage settings.

    The following list outlines the options and default values for each setting:

    - Enabled: `Always`, `Madvise`, `Never` (Default value: `Always`)
    - Shared Memory Enabled: `Always`, `Within Size`, `Advise`, `Never`, `Deny`, `Force` (Default value: `Never`)
    - Defragmentation: `Always`, `Defer`, `Defer+Madvise`, `Madvise`, `Never` (Default value: `Madvise`)
    
    You can modify these settings for each node by selecting **⋮ > Edit Config** and then clicking the **Hugepages** tab.

    For more information about the options, see [Transparent Hugepage Support](https://docs.kernel.org/admin-guide/mm/transhuge.html) in the Linux kernel documentation.

- **Static Hugepages**: Shows the current requested number of 2MiB persistent hugepages.

    You can modify this setting for each node by selecting **⋮ > Edit Config** and then clicking the **Hugepages** tab.
    
    For more information see [HugeTLB Pages](https://docs.kernel.org/admin-guide/mm/hugetlbpage.html) in the Linux kernel documentation.

### Allocating and Deallocating Static Hugepages

_Available as of v1.10.0_

Prior to v1.10.0, Harvester would automatically allocate 1024 × 2 MiB hugepages if the Longhorn V2 Data Engine was enabled, and would deallocate those hugepages if the Longhorn V2 Data Engine was disabled.

Starting with v1.10.0, you can configure the number of 2MiB hugepages allocated on each node for Longhorn and other workloads. When the Longhorn V2 Data Engine is enabled and uses hugepages, Harvester rejects allocations below the number required by Longhorn (1024 by default). To allocate or deallocate hugepages:

1. Go to the **Hosts** screen.
1. Locate the target node in the list, and then select **⋮ > Edit Config**.
1. On the **Hugepages** tab, enter the required number of 2MiB hugepages in the **Number of 2Mi Persistent Hugepages** field under **Static Hugepages**.
1. Click **Save**.

:::caution

Don't set the static hugpage allocation so high that the system will be starved of memory for regular 4K pages, or it may become unresponsive.

:::

When a new static hugepage allocation is set, Harvester will first save the requested allocation to ensure it's applied at the next system boot. Harvester will then attempt to adjust the current runtime static hugepage allocation. If a particularly large allocation was requested, or if system memory is too fragemented, this allocation may not succeed immediately. In this case, allocation will automatically be re-attempted at 30 second intervals. If the runtime allocation never succeeds due to memory fragmention the system will need to be rebooted for the allocation to be applied.

To check the current static hugepage allocation:

1. On the Harvester UI, go to the **Hosts** screen.
1. Click the target node, then select the **Hugepages** tab.
1. Compare **Total Hugepages** in the **Meminfo** section to the requested allocation in the **Static Hugepages** section.

Once the target hugepage allocation is reached, RKE2 will automatically be restarted on the affected node. This ensures the allocation is reflected in the Kubernetes `Node` object, for example an allocation of 1024 × 2 MiB hugepages results in the following:

```
# kubectl get nodes -A -o yaml
apiVersion: v1
items:
- apiVersion: v1
  kind: Node
  metadata:
    ...
    name: node1
  spec:
    ...
  status:
    capacity:
      ...
      hugepages-2Mi: "2Gi"
      ...
```

:::info important

On control plane nodes, the restart of RKE2 may briefly result in the Kubernetes API server becoming unavailable. This means that (for example) calls to validating webhooks at that time may fail with a connection refused error, and active log tailing with `kubectl logs -f` will terminate. The RKE2 restart will _not_ however affect running virtual machine workloads.

:::

If the the Longhorn V2 Data Engine is enabled, Harvester will automatically increase the static hugepage allocation if necessary on each node to the amount required by Longhorn (1024 by default). If you enable the Longhorn V2 Data Engine and also require static hugepages for other workloads, be sure to set the allocation so that it's sufficient for both Longhorn _and_ your other workloads.

If the longhorn V2 Data Engine is disabled, Harvester will _not_ automatically decrease any current static hugepage allocation.

## Ksmtuned Mode

_Available as of v1.1.0_

Ksmtuned is a KSM automation tool deployed as a DaemonSet to run Ksmtuned on each node. It will start or stop the KSM by watching the available memory percentage ratio (**i.e. Threshold Coefficient**). By default, you need to manually enable Ksmtuned on each node UI. You will be able to see the KSM statistics from the node UI after 1-2 minutes.(check [KSM](https://www.kernel.org/doc/html/latest/admin-guide/mm/ksm.html#ksm-daemon-sysfs-interface) for more details).

### Quick Run

1. Go to the **Hosts** page.
2. On the node you want to modify, click **⋮ > Edit Config**.
3. Select the **Ksmtuned** tab and select **Run** in **Run Strategy**.
4. (Optional) You can modify **Threshold Coefficient** as needed.

![Edit Ksmtuned](/img/v1.2/host/edit-ksmtuned.png)

5. Click **Save** to update.
6. Wait for about 1-2 minutes and you can check its **Statistics** by clicking **Your Node > Ksmtuned tab**.

![View Ksmtuned Statistics](/img/v1.2/host/view-ksmtuned-statistics.png)

### Parameters

**Run Strategy:**

- **Stop:** Stop Ksmtuned and KSM. VMs can still use shared memory pages.
- **Run:** Run Ksmtuned.
- **Prune:** Stop Ksmtuned and prune KSM memory pages.

**Threshold Coefficient**: configures the available memory percentage ratio. If the available memory is less than the threshold, KSM will be started; otherwise, KSM will be stopped.

**Merge Across Nodes:** specifies if pages from different NUMA nodes can be merged.

**Mode:**

- **Standard:** The default mode. The control node ksmd uses about 20% of a single CPU. It uses the following parameters:

```yaml
Boost: 0
Decay: 0
Maximum Pages: 100
Minimum Pages: 100
Sleep Time: 20
```

- **High-performance:** Node ksmd uses 20% to 100% of a single CPU and has higher scanning and merging efficiency. It uses the following parameters:

```yaml
Boost: 200
Decay: 50
Maximum Pages: 10000
Minimum Pages: 100
Sleep Time: 20
```

- **Customized:** You can customize the configuration to reach the performance that you want.

Ksmtuned uses the following parameters to control KSM efficiency:


| Parameters      | Description                                                                                                                               |
|:----------------|:------------------------------------------------------------------------------------------------------------------------------------------|
| Boost           | The number of scanned pages is incremented each time if the available memory is less than the **Threshold Coefficient**.                  |
| Decay           | The number of scanned pages is decremented each time if the available memory is greater than the **Threshold Coefficient**.               |
| Maximum Pages   | Maximum number of pages per scan.                                                                                                         |
| Minimum Pages   | The minimum number of pages per scan, also the configuration for the first run.                                                           |
| Sleep Time (ms) | The interval between two scans, which is calculated with the formula (**Sleep Time** \* 16 \* 1024\* 1024 / Total Memory). Minimum: 10ms. |

**For example, assume you have a 512GiB memory node that uses the following parameters:**

```yaml
Boost: 300
Decay: 100
Maximum Pages: 5000
Minimum Pages: 1000
Sleep Time: 50
```

When Ksmtuned starts, initialize `pages_to_scan` in KSM to 1000 (**Minimum Pages**) and set `sleep_millisecs` to 10 (50 \* 16 \* 1024 \* 1024 / 536870912 KiB < 10).

KSM starts when the available memory falls below the **Threshold Coefficient**. If it detects that it is running, `pages_to_scan` increments by 300 (**Boost**) every minute until it reaches 5000 (**Maximum Pages**).

KSM will stop when the available memory is above the **Threshold Coefficient**. If it detects that it is stopped, `pages_to_scan` decrements by 100 (**Decay**) every minute until it reaches 1000 (**Minimum Pages**).

## NTP Configuration

Time synchronization is an important aspect of distributed cluster architecture. Because of this, Harvester now provides a simpler way for configuring NTP settings.

In previous Harvester versions, NTP settings were mainly configurable [during the installation process](https://docs.harvesterhci.io/v1.2/install/harvester-configuration#osntp_servers). To modify the settings, you needed to manually update the configuration file on each node.

Beginning with version v1.2.0, Harvester is supporting NTP configuration on the Harvester UI Settings screen (**Advanced** > **Settings**). You can configure NTP settings for the entire Harvester cluster at any time, and the settings are applied to all nodes in the cluster.

![](/img/v1.3/host/harvester-ntp-settings.png)

You can set up multiple NTP servers at once.

![](/img/v1.3/host/harvester-ntp-settings-multiple.png)

You can check the settings in the `node.harvesterhci.io/ntp-service` annotation in Kubernetes nodes:
- `ntpSyncStatus`: Status of the connection to NTP servers (possible values: `disabled`, `synced` and `unsynced`)
- `currentNtpServers`: List of existing NTP servers

```
$ kubectl get nodes harvester-node-0 -o yaml |yq -e '.metadata.annotations.["node.harvesterhci.io/ntp-service"]'
{"ntpSyncStatus":"synced","currentNtpServers":"0.suse.pool.ntp.org 1.suse.pool.ntp.org"}
```

> **Note:**
>
> 1. Do not modify the NTP configuration file on each node. Harvester will automatically sync the settings that you configured on the Harvester UI to the nodes.
> 1. If you upgraded Harvester from an earlier version, the **ntp-servers** list on the Settings screen will be empty (see screenshot). You must manually configure the NTP settings because Harvester is unaware of the previous settings and is unable to detect conflicts.

![](/img/v1.3/host/harvester-ntp-settings-empty.png)

## Cloud-Native Node Configuration

You may need to customize one or more nodes after installing Harvester. This process usually entails updating the [runtime configuration](/v1.3/install/update-harvester-configuration/) and modifying files in the `/oem` directory of each node to make changes persist after rebooting.

In Harvester v1.3.0, these customizations can be described in a Kubernetes manifest and then applied to the underlying cluster using kubectl or other GitOps-centric tools such as [Fleet](https://fleet.rancher.io/).

:::danger
Misconfigurations might compromise the ability of a Harvester node to boot up, or even damage the overall stability of the cluster. You can prevent such issues by reading the Elemental toolkit documentation to learn how to [correctly customize Elemental](https://rancher.github.io/elemental-toolkit/docs/customizing/).
:::

### Creating a CloudInit Resource

Harvester node customization is bounded only by your creativity and by what the Elemental toolkit markup can syntactically express. The documentation, therefore, cannot provide an exhaustive list of possible customizations and use cases.

**Example: You want to add an SSH authorized key for the default `rancher` user on all nodes.**

Start by creating a Kubernetes manifest for a CloudInit resource.

```
file: ssh_access.yaml
```

```yaml
apiVersion: node.harvesterhci.io/v1beta1
kind: CloudInit
metadata:
  name: ssh-access
spec:
  matchSelector: {}
  filename: 99_ssh.yaml
  contents: |
    stages:
      network:
        - authorized_keys:
            rancher:
              - ssh-ed25519 AAAA...
```

This manifest describes an Elemental cloud-init document that will be applied to *all nodes* (because the empty `matchSelector: {}` field matches everything). The YAML document in the `.spec.contents` field will be rendered to `/oem/99_ssh.yaml` (because of the `.spec.filename` field.)

Apply this example using the command `kubectl apply -f ssh_access.yaml`.

:::tip
Reboot the relevant Harvester nodes so that the Elemental toolkit executor can apply the new configuration at boot.
:::

#### CloudInit Resource Spec

| Field | Required | Description |
| - | - | - |
| matchSelector | Yes | Setting that allows you to specify the nodes that will receive the configuration changes. |
| filename | Yes | Name of the file that appears in `/oem`. |
| contents | Yes | Elemental toolkit cloud-init-style file that will be rendered to a file in `/oem`. |
| paused | No | When set to `true`, the file will not be updated on nodes as it changes. |

The `matchSelector` field can be used to target specific nodes or groups of nodes based on their labels.

Example:
```yaml
matchSelector:
  kubernetes.io/hostname: "harvester-node-1"
```

:::note
All label key-value pairs listed in the `matchSelector` field must match the labels of the intended nodes.

In the following example, `matchSelector` will match `harvester-node-1` only if that node also has the `example.com/role` label with the value `role-a`.

```yaml
matchSelector:
  kubernetes.io/hostname: "harvester-node-1"
  example.com/role: "role-a"
```
:::

### Updating a CloudInit Resource

You can use the command `kubectl edit` to update a CloudInit resource. However, there is a caveat if the `matchSelector` field is updated to exclude one or more nodes from the customization. See the note in the [Deleting a CloudInit Resource](#deleting-a-cloudinit-resource) section regarding rolling back customizations.

```console
# kubectl edit cloudinit CLOUDINIT_NAME
```

### Deleting a CloudInit Resource

You can use the command `kubectl delete` to remove a CloudInit resource from the Harvester cluster.

```console
# kubectl delete cloudinit CLOUDINIT_NAME
```

:::note
Harvester is unable to "roll back" previously described customizations because the CloudInit resource can describe anything that can be expressed as an Elemental toolkit customization, including arbitrary shell commands.

In the [Creating a CloudInit Resource](#creating-a-cloudinit-resource) example, the YAML file contains the `authorized_keys` stanza. This is an append-only action in the Elemental toolkit. When the resource is changed or deleted, the `authorized_keys` file in Rancher will still contain the old public key.

**You are responsible for amending or creating a CloudInit resource that rolls the changes back (if necessary) before you reboot the node.**
:::

### Troubleshooting CloudInit Rollouts

If an Elemental toolkit cloud-init document does not appear in `/oem` or does not contain the expected contents, the status block of the CloudInit resource might contain useful hints.

```console
# kubectl get cloudinit CLOUDINIT_NAME -o yaml
```

```yaml
status:
  rollouts:
    harvester-dngmf:
      conditions:
      - lastTransitionTime: "2024-02-28T22:31:23Z"
        message: ""
        reason: CloudInitApplicable
        status: "True"
        type: Applicable
      - lastTransitionTime: "2024-02-28T22:31:23Z"
        message: Local file checksum is the same as the CloudInit checksum
        reason: CloudInitChecksumMatch
        status: "False"
        type: OutOfSync
      - lastTransitionTime: "2024-02-28T22:31:23Z"
        message: 99_ssh.yaml is present under /oem
        reason: CloudInitPresentOnDisk
        status: "True"
        type: Present
```

The `harvester-node-manager` pod(s) in the `harvester-system` namespace may also contain some hints as to why it is not rendering a file to a node.
This pod is part of a daemonset, so it may be worth checking the pod that is running on the node of interest.

## Remote Console

You can configure the URL of the console for remote server management. This console is particularly useful in environments where physical access is limited.

1. On the Harvester UI, go to **Hosts**.

1. Locate the target host, and then select **⋮ > Edit Config**.

  ![](/img/remote_console_config.png)

1. Specify the **Console URL**, and then click **Save**.

  Example (with HPE iLO):

  ![](/img/remote_console_url.png)

1. Click **Console** to access the remote server.

  ![](/img/remote_console_button.png)

## Rotate Expired Certificates

If the RKE2 certificates have expired, you cannot use the `auto-rotate-rke2-certificates` setting to rotate them. The setting only works when the cluster (`cluster.provisioning`) is marked `Ready`.

```
> kubectl get cluster.provisioning -n fleet-local local -o yaml | yq -e '.status.conditions[] | select(.type=="Ready")'
lastUpdateTime: "2025-10-22T06:41:33Z"
status: "True"
type: Ready
```

If the `status` field's value is `False`, you must manually rotate the certificates by following these steps on each node:

1. Log in to the node using the root account.

1. Stop the RKE2 service.

    - Management nodes
      ```
      systemctl stop rke2-server
      ```
    - Worker nodes
      ```
      systemctl stop rke2-agent
      ```

1. Rotate the RKE2 certificates.

    ```
    /opt/rke2/bin/rke2 certificate rotate
    ```

1. Start the RKE2 service.

    - Management nodes
      ```
      systemctl start rke2-server
      ```
    - Worker nodes
      ```
      systemctl start rke2-agent
      ```

1. Restart the `rancher-system-agent` service.
    ```
    systemctl restart rancher-system-agent
    ```

## Update /etc/hosts Configuration

Harvester writes `127.0.0.1 localhost {hostname}` into the `/etc/hosts` file by default. Because the specific hostname is mapped directly to the loopback address, commands such as `hostname -f` may return unexpected results.

To resolve this, you can use a CloudInit resource to automatically configure the `/etc/hosts` file with the correct host mapping. You can customize the following template to meet your specific requirements.

```yaml
apiVersion: node.harvesterhci.io/v1beta1
kind: CloudInit
metadata:
  name: fix-hostname-hosts
spec:
  matchSelector: {}
  paused: false
  filename: 99_fix_hostname.yaml
  contents: |
    stages:
      network.after:
        - name: fix-hostname-hosts
          commands:
            - |
              FQDN=$(cat /etc/hostname | tr -d '[:space:]')
              SHORT=$(echo "${FQDN}" | cut -d. -f1)
              NODE_IP=$(ip addr show mgmt-br 2>/dev/null | awk '/inet /{print $2}' | cut -d/ -f1 | head -1)
              [ -z "$NODE_IP" ] && exit 0
              sed -i 's/^127\.0\.0\.1.*/127.0.0.1 localhost/' /etc/hosts
              awk -v fqdn="$FQDN" -v short="$SHORT" '{for(i=2;i<=NF;i++) if($i==fqdn || $i==short) next}1' /etc/hosts > /tmp/hosts.tmp && mv /tmp/hosts.tmp /etc/hosts
              echo "${NODE_IP} ${FQDN} ${SHORT}" >> /etc/hosts
```

The following template performs these actions:

1. Retrieves the fully qualified domain name (FQDN) and extracts the short hostname
1. Retrieves the node's IP address
1. Replaces the default `127.0.0.1 localhost {hostname}` entry with `127.0.0.1 localhost`
1. Adds a new entry in the format: `{node IP} {FQDN} {short hostname}`

The template uses the `network.after` stage, which applies changes after the network initializes. A reboot is normally required to ensure these changes are safely applied to all active system processes. However, if immediate node downtime is not possible, or if you can tolerate a brief delay, you can choose an alternative deployment method.

| Deployment option | CloudInit Stage | Operational Impact | Required Action | Behavior |
| --- | --- | --- | --- | --- |
| Standard boot | `network.after` | Reboot required. | Ensure the resource's filename will not override other configurations in this stage. | CloudInit files are executed in alphabetical order. |
| Live deployment | `network.after` | No immediate reboot required. | Apply the resource and then manually run the script commands on the node. | The configuration is immediately applied to the live runtime and persists across future reboots. |
| Periodic reconciliation | `reconcile` | No reboot or manual action required. | None | The script automatically runs 5 minutes after boot and repeats every 60 minutes. |