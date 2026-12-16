---
id: index
sidebar_position: 10
sidebar_label: Upgrading Harvester
title: "Upgrading Harvester"
keywords:
  - Harvester
  - harvester
  - Rancher
  - rancher
  - Harvester Upgrade
description: Harvester provides two ways to upgrade. Users can either upgrade using the ISO image or upgrade through the UI.
---

<head>
  <link rel="canonical" href="https://docs.harvesterhci.io/v1.10/upgrade/index"/>
</head>

Harvester is adopting a new lifecycle strategy that simplifies version management and upgrades. This strategy includes the following:

- Four-month minor release cadence (April, August, and December)
- Two-month patch release cadence (best effort)
- Component adoption policy

:::note

Harvester does not support downgrades. This restriction helps prevent unexpected system behavior and issues associated with function incompatibility, deprecation, and removal.

:::

## Upgrade paths

The following table outlines the supported upgrade paths.

| Installed Version | Supported Upgrade Versions |
| --- | --- |
| v1.9.x | [v1.9.y](./v1-9-x-to-v1-9-y.md) (*y* is greater than *x*) |
| v1.8.x | [v1.9.x](./v1-8-x-to-v1-9-x.md) |
| v1.8.x | [v1.8.y](./v1-8-x-to-v1-8-y.md) (*y* is greater than *x*) |
| v1.7.x | [v1.8.x](./v1-7-x-to-v1-8-x.md) |
| v1.7.x | [v1.7.y](./v1-7-x-to-v1-7-y.md) (*y* is greater than *x*) |
| v1.6.x | [v1.7.x](./v1-6-x-to-v1-7-x.md) |
| v1.6.x | [v1.6.y](./v1-6-x-to-v1-6-y.md) (*y* is greater than *x*) |
| v1.5.x | [v1.6.x](./v1-5-x-to-v1-6-x.md) |
| v1.5.0 | [v1.5.1](./v1-5-0-to-v1-5-1.md) |
| v1.4.2/v1.4.3 | [v1.5.0](./v1-4-2-to-v1-5-0.md) and [v1.5.1](./v1-4-2-to-v1-5-1.md) |
| v1.4.1/v1.4.2 | [v1.4.3](./v1-4-1-to-v1-4-3.md) |
| v1.4.1 | [v1.4.2](./v1-4-1-to-v1-4-2.md) |
| v1.4.0 | [v1.4.1](./v1-4-0-to-v1-4-1.md) |
| v1.3.2 | [v1.4.0](./v1-3-2-to-v1-4-0.md) |
| v1.3.1 | [v1.3.2](./v1-3-1-to-v1-3-2.md) |
| v1.2.2/v1.3.0 | [v1.3.1](./v1-2-2-to-v1-3-1.md) |
| v1.2.1 | [v1.2.2](./v1-2-1-to-v1-2-2.md) |
| v1.1.2/v1.1.3/v1.2.0 | [v1.2.1](./v1-2-0-to-v1-2-1.md) |

The latest Harvester versions allow the following:

- Upgrading from one minor version to the next (for example, from v1.5.2 to v1.6.1) without needing to install the patches released in between the two versions. This is possible because Harvester allows a maximum of one minor version upgrade for underlying components.
- Upgrading to a later patch version (for example, from v1.6.0 to v1.6.1), assuming that the same component versions are used across the releases for a given minor version.

The following table outlines the components used in these versions:

| Components | Harvester v1.5.x | Harvester v1.6.x | Harvester v1.7.x | Harvester v1.8.x | Harvester v1.9.x |
| --- | --- | --- | --- | --- | --- |
| KubeVirt | v1.4 | v1.5 | v1.6 | v1.7 | v1.8 |
| Longhorn | v1.8 | v1.9 | v1.10 | v1.11 | v1.12 |
| Rancher | v2.11 | v2.12 | v2.13 | v2.14 | v2.15 |
| RKE2 | v1.32 | v1.33 | v1.34 | v1.35 | v1.36 |
| SUSE Linux Micro | 5.5 | 5.5 | 6.1 | 6.2 | 6.2 |

:::note

Skipping multiple Kubernetes minor versions is not supported upstream and is a key reason behind the limited upgrade paths. For more information, see [Version Skew Policy](https://kubernetes.io/releases/version-skew-policy) in the Kubernetes documentation.

:::

## Rancher upgrade

If you are using Rancher to manage your Harvester cluster, you must [upgrade Rancher](https://ranchermanager.docs.rancher.com/getting-started/installation-and-upgrade/install-upgrade-on-a-kubernetes-cluster/upgrades) *before* upgrading Harvester.

:::info important

The Harvester and Rancher upgrade processes are independent of each other. During a Rancher upgrade, you can still access your Harvester cluster using its virtual IP. Harvester is not automatically upgraded.

:::

When a Rancher version reaches its End of Maintenance (EOM) date, Harvester only provides fixes for critical security-related issues that affect integration functions (Virtualization Management). For more information, see the [Harvester & Rancher Support Matrix](https://www.suse.com/suse-harvester/support-matrix/all-supported-versions/).

## Virtual Machine Management through the Upgrade

### Live-Migratable Virtual Machines

[Live-migratable virtual machines](../vm/live-migration.md#live-migratable-virtual-machines) are automatically migrated to other nodes via [batch migration](../vm/live-migration.md#automatically-triggered-batch-migration) before the current node is upgraded. These virtual machines experience zero downtime during migration.

### Non-Migratable Virtual Machines

When an upgrade is triggered, Harvester performs certain actions depending on the value of the [`upgrade-config`](../advanced/settings.md#upgrade-config) setting's `restoreVM` option.

- `false`: Harvester does not perform the upgrade when [non-migratable virtual machines](../vm/live-migration.md#non-migratable-virtual-machines) are still running. You must manually power off the virtual machines.

- `true`: Harvester automatically powers off non-migratable virtual machines when the node is upgraded and then restores them after the node is rebooted.

:::caution

Non-migratable virtual machines experience downtime during migration.

:::

For more information, see [Phase 4: Upgrade Nodes](./troubleshooting.md#phase-4-upgrade-nodes).

### Planned VM Shutdown vs. Live Migration

[Live-migratable virtual machines](#live-migratable-virtual-machines) are automatically migrated during an upgrade. Live migration is recommended for most workloads because it avoids downtime. However, for sensitive or complex workloads requiring predictability, gracefully shutting down virtual machines before the upgrade is the safest approach.

#### When Live Migration May Not Converge

Live migration copies a virtual machine's memory pages to the target node while the virtual machine continues to run. If a virtual machine writes to memory faster than its pages can be transferred across the network (a high *dirty rate*), the migration cannot converge. Harvester then aborts the migration upon reaching the [completion or progress timeout](../vm/live-migration.md#migration-timeouts).

This issue commonly affects write-heavy workloads (such as active databases) where the memory dirty rate exceeds available bandwidth. If these migrations fail to converge within the maintenance window, the upgrade may stall. For more information, see [Failed Live Migration in the "Pre-drained" State](#failed-live-migration-in-the-pre-drained-state).

#### Comparison

| Aspect | Live Migration | Planned VM Shutdown |
| --- | --- | --- |
| Downtime | None | Brief service interruption |
| Convergence risk for write-heavy VMs | High (risk of failure to converge and abort) | None (no migration involved) |
| Maintenance window predictability | Low (completion time depends on dirty rate and bandwidth) | High (predictable shutdown and restart times) |
| Operational effort | Low (automatic) | High (requires planning and downtime coordination) |
| Resource overhead during upgrade | High (target node required to host the VM during migration) | Low (no concurrent copy of VM state) |

:::tip

Based on these trade-offs, use live migration by default for any virtual machine that can complete migration within the maintenance window.

Gracefully shut down business-critical or write-heavy virtual machines before starting the upgrade when:
- Live migration is unlikely to converge within the maintenance window.
- A predictable, bounded maintenance window is strictly required.

:::

#### Performing a Planned Shutdown

Gracefully shut down selected virtual machines _before_ starting the upgrade. Once the upgrade completes, manually power the virtual machines back on.

:::caution

The following are key post-upgrade restart considerations:

- Avoid powering on a large number of virtual machines simultaneously, which can cause CPU and storage I/O spikes (_a boot storm_) that slow down or destabilize the cluster. Restart virtual machines in batches, prioritizing the most critical workloads first.

- The `restoreVM` option in [`upgrade-config`](../advanced/settings.md#upgrade-config) only applies to [non-migratable virtual machines](../vm/live-migration.md#non-migratable-virtual-machines) that Harvester automatically powers off. Virtual machines that you manually shut down are not automatically powered on after the upgrade.

:::

#### Mitigation Measures for Live Migration

If you prefer to use live migration for write-heavy virtual machines, consider the following mitigation measures:

- Configure a dedicated [VM migration network](../advanced/vm-migration-network.md) to increase migration bandwidth and isolate migration traffic.

- Tune the migration strategy and parameters. You can enable auto-converge or post-copy, adjust the `bandwidthPerMigration` value, or apply migration policies specific to indiviual virtual machines. For more information see, see the knowledge base article [VM Live Migration Policy and Configuration](https://harvesterhci.io/kb/vm_live_migration_policy_and_configuration).

- Perform upgrades during periods of low write activity to minimize memory dirtying.

## Before starting an upgrade

Check out the available [`upgrade-config` setting](../advanced/settings.md#upgrade-config) to tweak the upgrade strategies and behaviors that best suit your cluster environment.

If you use the [Longhorn V2 Data Engine](../advanced/longhorn-v2.md), stop all virtual machines that use V2 volumes before you start the upgrade. Otherwise, the upgrade may stall. For more information, see [Attached Longhorn V2 Volumes Block Upgrades](#attached-longhorn-v2-volumes-block-upgrades).

For write-heavy or business-critical virtual machines that may not converge during live migration, review [Planned VM Shutdown vs. Live Migration](#planned-vm-shutdown-vs-live-migration) to decide the best approach for your workloads.

## Start an upgrade

:::caution

- Before you upgrade your Harvester cluster, we highly recommend:
    - Back up your VMs if needed.
- Do not operate the cluster during an upgrade. For example, creating new VMs, uploading new images, etc.
- Make sure your hardware meets the **preferred** [hardware requirements](../install/requirements.md#hardware-requirements). This is due to there will be intermediate resources consumed by an upgrade.
- Make sure each node has at least 30 GiB of free system partition space (`df -h /usr/local/`). If any node in the cluster has less than 30 GiB of free system partition space, the upgrade will be denied. Check [free system partition space requirement](#free-system-partition-space-requirement) for more information.
- Run the [pre-check script](https://github.com/harvester/upgrade-helpers/tree/main/pre-check) on a Harvester control-plane node. Take action on any failed checks before initiating the upgrade process.

    ```
    # Download the script
    $ curl -o /tmp/check.sh https://raw.githubusercontent.com/harvester/upgrade-helpers/refs/heads/main/pre-check/v1.x/check.sh && chmod +x /tmp/check.sh

    # Run the checks
    $ /tmp/check.sh
    ```

- A number of one-off privileged pods will be created in the `harvester-system` and `cattle-system` namespaces to perform host-level upgrade operations. If [pod security admission](https://kubernetes.io/docs/concepts/security/pod-security-admission/) is enabled, adjust these policies to allow these pods to run.

:::

:::caution

- Make sure all nodes' times are in sync. Using an NTP server to synchronize time is recommended. If an NTP server is not configured during the installation, you can manually add an NTP server **on each node**:

    ```
    $ sudo -i

    # Add time servers
    $ vim /etc/systemd/timesyncd.conf
    [ntp]
    NTP=0.pool.ntp.org

    # Enable and start the systemd-timesyncd
    $ timedatectl set-ntp true

    # Check status
    $ sudo timedatectl status
    ```

:::

:::caution

- NICs that connect to a PCI bridge might be renamed after an upgrade. Please check the [knowledge base article](https://harvesterhci.io/kb/nic-naming-scheme) for further information.

:::

:::note
Starting from v1.7.0, Harvester uses a Deployment-based upgrade repository instead of a VM-based approach for improved performance and reliability. See [harvester#7101](https://github.com/harvester/harvester/issues/7101) for details.
:::

### Upgrade repository storage

If your cluster is already running Harvester v1.10 or later, use **Upgrade Storage Class** to choose where Harvester stores the ISO for this upgrade. For an online upgrade, open **Dashboard** > **Upgrade** and choose the class in the upgrade dialog. For an [air-gapped upgrade](#prepare-an-air-gapped-upgrade), choose the class under **Upload New Image**. This choice does not change the cluster's default StorageClass.

If you submit an Upgrade without specifying a StorageClass or an existing upgrade image, Harvester uses the Kubernetes default StorageClass. If neither is specified and no default StorageClass exists, Harvester rejects the request before the upgrade starts.

The StorageClass must provision a `ReadWriteOnce` (RWO) PVC with `Filesystem` volume mode that remains available while nodes drain. Raw `Block` volumes are not supported for the upgrade repository.

1. Make sure to read the above `caution`.

1. On the Harvester UI **Dashboard** screen, click **Upgrade**.

    The **Upgrade** button appears whenever a new Harvester version that you can upgrade to becomes available.

    If your environment does not have direct internet access, follow the instructions in [Prepare an air-gapped upgrade](#prepare-an-air-gapped-upgrade), which provides an efficient approach to downloading the Harvester ISO.

    ![](/img/v1.2/upgrade/upgrade_button.png)

1. Select a version that you want to upgrade to.

    If you require customizations, see [Customize the Version](#customize-the-version).

    ![](/img/v1.2/upgrade/upgrade_select_version.png)

1. If the **Upgrade Storage Class** field is available, keep the preselected class or choose a different eligible class. The UI preselects the Kubernetes default StorageClass only if it is eligible. If the field is shown but empty, select an eligible class before starting the upgrade. For an online upgrade, the selected class is stored on the Upgrade resource in the `harvesterhci.io/upgrade-storage-class` annotation.

    For example, if `nfs-csi` is the cluster's default StorageClass and is eligible, the dialog preselects it as shown below. To store the ISO on Longhorn instead, select `harvester-longhorn` if it is eligible. The cluster's default StorageClass stays `nfs-csi`.

    ![Online Upgrade Storage Class selector with the default nfs-csi class selected](/img/v1.10/upgrade/online-upgrade-storage-class.png)

1. Click the progress indicator (the **circle** button) to view the status of each related process.

    ![](/img/v1.2/upgrade/upgrade_progress.png)

### Customize the Version

1. Download the version file (`https://releases.rancher.com/harvester/{version}/version.yaml`).

    Example:

    The [Harvester v1.5.0 version file](https://releases.rancher.com/harvester/v1.5.0/version.yaml) is downloaded as `v1.5.0.yaml`.

    ```
    apiVersion: harvesterhci.io/v1beta1
    kind: Version
    metadata:
      name: v1.5.0-customized # Changed, to avoid duplicated with the official version name
      namespace: harvester-system
    spec:
      isoChecksum: 'df28e9bf8dc561c5c26dee535046117906581296d633eb2988e4f68390a281b6856a5a0bd2e4b5b988c695a53d0fc86e4e3965f19957682b74317109b1d2fe32'  # Don't change
      isoURL: https://releases.rancher.com/harvester/v1.5.0/harvester-v1.5.0-amd64.iso # Official ISO path by default
      releaseDate: '20250425'
    ```

1. Run `kubectl create -f v1.5.0.yaml` to create the version.

## Prepare an air-gapped upgrade

:::caution

Make sure to check [Upgrade paths](#upgrade-paths) section first about upgradable versions.

:::

<Tabs>
<TabItem value="ui" label="UI" default>

_Available as of v1.8.0_

Harvester provides a dedicated UI page for importing an upgrade image in air-gapped environments. To access the page, navigate to **Harvester UI** > **Advanced** > **Settings**, find the **server-version** row, click the **⋮** button, and select **Upgrade**.

To start an upgrade, select either **Upload New Image** or **Select Existing Image**:

- **Upload New Image**: Enter a name and, if the **Upgrade Storage Class** field is available, select an eligible class. Then choose a source type:
  - **Upload**: Click **Upload File** to select a local `.iso` file.
  - **Download**: Enter the URL of the ISO file (for example, `http://10.10.0.1/harvester.iso`) for Harvester to download directly.

  ![Air-gapped Upgrade Storage Class selector with eligible choices and disabled internal classes](/img/v1.10/upgrade/air-gapped-upgrade-storage-class.png)

  The selected class is stored on the new `VirtualMachineImage` as `spec.targetStorageClassName`; this air-gapped flow does not add the `harvesterhci.io/upgrade-storage-class` annotation to the Upgrade resource. Click **Upgrade** once the upload or download is complete.

:::note

You can enable upgrade logging by selecting the **Enable Logging** checkbox before clicking **Upgrade**.

:::

- **Select Existing Image**: Select a previously imported Harvester upgrade image from the dropdown list, then click **Upgrade**.

To remove a previously imported Harvester upgrade image, select **Delete Existing Image**, choose the image from the dropdown list, and confirm the deletion.

</TabItem>
<TabItem value="cli" label="CLI">

### Prepare the ISO File

1. Download a Harvester ISO file from the [Releases](https://github.com/harvester/harvester/releases) page.

1. Save the ISO to a local HTTP server. Assume the file is hosted at `http://10.10.0.1/harvester.iso`.

### Prepare the Version

1. Download the version file (`https://releases.rancher.com/harvester/{version}/version.yaml`).

    - Replace `isoURL` value in the `version.yaml` file:

        ```
        apiVersion: harvesterhci.io/v1beta1
        kind: Version
        metadata:
          name: v1.5.0
          namespace: harvester-system
        spec:
          isoChecksum: <SHA-512 checksum of the ISO>
          isoURL: http://10.10.0.1/harvester.iso  # change to local ISO URL
          releaseDate: '20250425'
        ```

    - Assume the file is hosted at `http://10.10.0.1/version.yaml`.

    - If you require customizations, see [Customize the Version](#customize-the-version).

1. Access one of the control plane nodes via SSH and log in using the root account.

1. Create a version object.

    ```
    rancher@node1:~> sudo -i
    rancher@node1:~> kubectl create -f http://10.10.0.1/version.yaml
    ```

### Start the Upgrade

The **Upgrade** button appears on the **Dashboard** screen whenever a new Harvester version that you can upgrade to becomes available. Refresh the screen if the button does not appear.

</TabItem>
</Tabs>

## Manually Start an Upgrade before the Harvester Official Upgrade is Available

The **Upgrade** button does not appear on the UI immediately after a new Harvester version is released. If you want to upgrade your cluster before the option becomes available on the UI, follow the steps in [Prepare an air-gapped upgrade](#prepare-an-air-gapped-upgrade).

:::tip

In production environments, upgrading clusters via the Harvester UI is recommended.

:::

## Customize Node Upgrade

_Available as of v1.7.0_

Harvester upgrades involve several defined phases. A key phase is node upgrades, during which the operating system and the underlying Kubernetes distribution (RKE2) are upgraded on each node sequentially and autonomously.

You have the option to pause automatic upgrades on specific nodes, which is useful when manual maintenance or verification tasks must be performed. Following the completion of these tasks, you must explicitly instruct Harvester to resume the upgrade on the target nodes.

### Pausing Node Upgrades

You can use the `nodeUpgradeOption` option in the [`upgrade-config`](advanced/settings.md#upgrade-config) setting to pause node upgrades.

- Pause for all nodes in the cluster: Change the value of the `mode` field to `manual`.
- Pause for specific nodes: List the node names in the `pauseNodes` field. Nodes not included in the list are automatically upgraded.

:::info important

Harvester applies the `nodeUpgradeOption` configuration during the upgrade initialization phase. Changes made to these fields after initialization are ignored for the current upgrade and only take effect in the next upgrade cycle.

:::

:::tip

You can modify the `Upgrade` custom resource to add or remove any nodes in the annotation, as long as the node has not yet been upgraded. The pause node upgrade function deems the annotation as the source of truth.

:::

The Harvester UI provides visual confirmation of paused node upgrades. In the following example, upgrading of the node `charlie-1-tink-system` is currently paused.

![Node Paused during Node Upgrade](/img/v1.7/upgrade/node-upgrade-paused.png)

You can also use the following `kubectl` command to check for paused node upgrades:

```shell
$ kubectl -n harvester-system get upgrades -l harvesterhci.io/latestUpgrade=true -o yaml
    ...
    annotations:
      harvesterhci.io/node-upgrade-pause-map: '{"charlie-1-tink-system":"pause","charlie-2-tink-system":"pause","charlie-3-tink-system":"pause"}'
    ...
    nodeStatuses:
      charlie-1-tink-system:
        message: Node upgrade paused as requested by the user
        reason: AdministrativelyPaused
        state: Node-upgrade paused
      charlie-2-tink-system:
        state: Images preloaded
      charlie-3-tink-system:
        state: Images preloaded
    ...
```

:::caution

The pre-drain jobs for nodes with paused upgrades have not been created. However, those nodes are still cordoned and you will not be able to run new workloads on them. Only maintenance tasks, such as manually shutting down virtual machines, should be performed on nodes with paused upgrades.

:::

### Resuming a Paused Node Upgrade

You can resume a paused node upgrade by updating the `harvesterhci.io/node-upgrade-pause-map` annotation on the `Upgrade` custom resource.

Example:

```shell
# Find out the latest Upgrade custom resource
$ kubectl -n harvester-system get upgrades -l harvesterhci.io/latestUpgrade=true
NAME                 AGE
hvst-upgrade-6mcwv   4h16m

# Update the annotation to unpause the node
$ kubectl -n harvester-system annotate --overwrite upgrades hvst-upgrade-6mcwv harvesterhci.io/node-upgrade-pause-map='{"charlie-1-tink-system":"unpause","charlie-2-tink-system":"pause","charlie-3-tink-system":"pause"}'
```

Once the target node is annotated in the `Upgrade` custom resource, Harvester resumes the upgrade immediately, with the UI displaying visual progress updates.

![Node Unpaused during Node Upgrade](/img/v1.7/upgrade/node-upgrade-unpaused.png)

You can also use the following `kubectl` command to check the state of the target node:

```shell
$ kubectl -n harvester-system get upgrades -l harvesterhci.io/latestUpgrade=true -o yaml
    ...
    annotations:
      harvesterhci.io/node-upgrade-pause-map: '{"charlie-1-tink-system":"unpause","charlie-2-tink-system":"pause","charlie-3-tink-system":"pause"}'
    ...
    nodeStatuses:
      charlie-1-tink-system:
        state: Pre-draining
      charlie-2-tink-system:
        state: Images preloaded
      charlie-3-tink-system:
        state: Images preloaded
    ...
```

Depending on the number of target nodes, you might need to run the unpause operation multiple times during the overall cluster upgrade process.

## Free system partition space requirement

_Available as of v1.5.0_

Harvester loads images on each node during upgrades. When disk usage exceeds the kubelet's garbage collection threshold, the kubelet deletes unused images to free up space. This may cause issues in airgapped environments because the images are not available on the node.

Harvester includes checks that ensure nodes do not trigger garbage collection after loading new images.

When disk space is insufficient, Harvester blocks the upgrade and returns an error similar to the following:

```
Node "harvester-node-0" will reach 92.84% storage space after loading new images. It's higher than kubelet image garbage collection threshold 85%.
```

If you want to try upgrading even if the free system partition space is insufficient on some nodes, you can update the `harvesterhci.io/skipGarbageCollectionThresholdCheck: true` annotation of the `Upgrade` object.

```yaml
apiVersion: harvesterhci.io/v1beta1
kind: Upgrade
metadata:
  annotations:
    harvesterhci.io/skipGarbageCollectionThresholdCheck: true
  generateName: hvst-upgrade-
  namespace: harvester-system
spec:
  version: "1.6.0"
  logEnabled: true
```

:::caution

Setting a smaller value than the pre-defined value may cause the upgrade to fail and is not recommended in a production environment.

:::

The following sections describe solutions for issues related to this requirement.

### Free System Partition Space Manually

Harvester attempts to remove unnecessary container images after an upgrade is completed. However, this automatic image cleanup may not be performed for various reasons. You can refer to [manual image cleanup](./troubleshooting.md#manual-image-cleanup) to remove unused images. For more information, see issue [#6620](https://github.com/harvester/harvester/issues/6620) and [#8667](https://github.com/harvester/harvester/issues/8667).

### Set Up a Private Container Registry and Skip Image Preloading

The system partition might still lack free space even after you remove images. To address this, set up a private container registry for both current and new images, and configure the setting [`upgrade-config`](advanced/settings.md#upgrade-config) with following value:

```
{"imagePreloadOption":{"strategy":{"type":"skip"}}, "restoreVM": false}
```

Harvester skips the upgrade image preloading process. When the deployments on the nodes are upgraded, the container runtime loads the images stored in the private container registry.

:::caution

Do not rely on the public container registry. Note any potential internet service interruptions and how close you are to reaching your [Docker Hub rate limit](https://www.docker.com/increase-rate-limits/). Failure to download any of the required images may cause the upgrade to fail and may leave the cluster in a middle state.

:::

## Certificate Expiry Check

_Available as of v1.5.0_

Harvester checks the validity period of certificates on each node. This check eliminates the possibility of certificates expiring while the upgrade is in progress. If a certificate will expire within 7 days, an error is returned. This behavior can be overridden by setting the `harvesterhci.io/minCertsExpirationInDay` annotation.

Example:

```yaml
apiVersion: harvesterhci.io/v1beta1
kind: Upgrade
metadata:
  annotations:
    harvesterhci.io/minCertsExpirationInDay: "14"
  generateName: hvst-upgrade-
  namespace: harvester-system
spec:
  version: "1.6.0"
  logEnabled: true
```

When this annotation is added to the `Upgrade` object, Harvester returns an error when it detects a certificate that will expire within 14 days.

For more information, see [auto-rotate-rke2-certs](advanced/settings.md/#auto-rotate-rke2-certs).

## VM Backup Compatibility

In Harvester v1.4.2 and later versions, you may encounter certain limitations when creating and restoring [backups that involve external storage](https://docs.harvesterhci.io/v1.4/advanced/csidriver#vm-backup-compatibility)

## Longhorn Manager Crashes Due to Backing Image Eviction

:::caution

When upgrading to Harvester **v1.4.x**, Longhorn Manager may crash if the `EvictionRequested` flag is set to `true` on any node or disk. This issue is caused by a [race condition](https://longhorn.io/kb/troubleshooting-longhorn-manager-crashes-due-to-backing-image-eviction/) between the deletion of a disk in the backing image spec and the updating of its status.

To prevent the issue from occurring, ensure that the `EvictionRequested` flag is set to `false` before you start the upgrade process.

:::

## Upgrade is Stuck in the "Pre-drained" State

The upgrade process may become stuck in the "Pre-drained" state. Kubernetes is supposed to drain the workload on the node, but some factors may cause the process to stall.

![](/img/v1.2/upgrade/known_issues/3730-stuck.png)

A possible cause is processes related to orphan engines of the Longhorn Instance Manager. To determine if this applies to your situation, perform the following steps:

1. Check the name of the `instance-manager` pod on the stuck node.

    Example:

    The stuck node is `harvester-node-1`, and the name of the Instance Manager pod is `instance-manager-d80e13f520e7b952f4b7593fc1883e2a`.

    ```
    $ kubectl get pods -n longhorn-system --field-selector spec.nodeName=harvester-node-1 | grep instance-manager
    instance-manager-d80e13f520e7b952f4b7593fc1883e2a          1/1     Running   0              3d8h
    ```

1. Check the Longhorn Manager logs for informational messages.

    Example:

    ```
    $ kubectl -n longhorn-system logs daemonsets/longhorn-manager
    ...
    time="2025-01-14T00:00:01Z" level=info msg="Node instance-manager-d80e13f520e7b952f4b7593fc1883e2a is marked unschedulable but removing harvester-node-1 PDB is blocked: some volumes are still attached InstanceEngines count 1 pvc-9ae0e9a5-a630-4f0c-98cc-b14893c74f9e-e-0" func="controller.(*InstanceManagerController).syncInstanceManagerPDB" file="instance_manager_controller.go:823" controller=longhorn-instance-manager node=harvester-node-1
    ```

    The `instance-manager` pod cannot be drained because of the engine `pvc-9ae0e9a5-a630-4f0c-98cc-b14893c74f9e-e-0`.

1. Check if the engine is still running on the stuck node.

    Example:

    ```
    $ kubectl -n longhorn-system get engines.longhorn.io pvc-9ae0e9a5-a630-4f0c-98cc-b14893c74f9e-e-0 -o jsonpath='{"Current state: "}{.status.currentState}{"\nNode ID: "}{.spec.nodeID}{"\n"}'
    Current state: stopped
    Node ID:
    ```

    The issue likely exists if the output shows that the engine is not running or even the engine is not found.

1. Check if all volumes are healthy.

    ```
    kubectl get volumes -n longhorn-system -o yaml | yq '.items[] | select(.status.state == "attached")| .status.robustness'
    ```

    All volumes must be marked `healthy`. If this is not the case, please help to report the issue.

1. Remove the `instance-manager` pod's PodDisruptionBudget (PDB) .

    Example:

    ```
    kubectl delete pdb instance-manager-d80e13f520e7b952f4b7593fc1883e2a -n longhorn-system
    ```

Related issues: [#7366](https://github.com/harvester/harvester/issues/7366), [#6764](https://github.com/longhorn/longhorn/issues/6764), [#8977](https://github.com/harvester/harvester/issues/8977) and [#11605](https://github.com/longhorn/longhorn/issues/11605)

## Failed Live Migration in the "Pre-drained" State

Live migration of virtual machines can fail when the upgrading node is cordoned during the pre-drain state. A common cause is the lack of compatible target nodes due to strict [anti-affinity rules](https://docs.harvesterhci.io/v1.6/vm/index#vm-scheduling).

Harvester's response depends on the version that you are upgrading to, not the version that is currently installed. Starting with v1.8.3, v1.9.1, and v1.10.0, the response depends on the value of the `shutdownVMOnMigrationFailure` option in the [`upgrade-config`](../advanced/settings.md#upgrade-config) setting.

- `false` (default): The virtual machine keeps running, and the upgrade waits while the migration is retried. No timeout applies.

- `true`: Harvester shuts down the virtual machine to unblock the upgrade. The virtual machine remains stopped after the upgrade, even if `restoreVM` is set to `true`, so you must start it manually.

Harvester reads this option once, when node upgrades start, and uses the same value for all nodes. Changes made after that point are ignored for the current upgrade and only take effect in the next upgrade.

### Keeping the Automatic Shutdown Behavior

If you want Harvester to shut down virtual machines with failed live migrations, perform the following steps before starting the upgrade:

1. Run the command `kubectl edit settings.harvesterhci.io upgrade-config`. The Harvester UI does not include this field on versions earlier than v1.10.0.

1. Add `"shutdownVMOnMigrationFailure": true` to the JSON string in the `value` field. If the `value` field is empty, copy the contents of the `default` field first because a non-empty `value` replaces `default` entirely.

    ```
    value: '{"imagePreloadOption":{"strategy":{"type":"sequential"}},"nodeUpgradeOption":{"strategy":{"mode":"auto"}},"restoreVM":false,"shutdownVMOnMigrationFailure":true,"logReadyTimeout":"5"}'
    ```

The value remains in effect for later upgrades until you change it.

### Unblocking a Waiting Upgrade

To identify the affected virtual machines, check the logs of the node's `pre-drain` job. The logs include the name of the virtual machine, the `VirtualMachineInstanceMigration` object, and the failure reason.

```
$ kubectl logs -n harvester-system jobs/hvst-upgrade-9gmg2-pre-drain-node2
...
virtual machine default/vm1 failed to migrate, waiting for the migration to be retried. vmim: default/kubevirt-evacuation-abcde, warnings: FailedMigration, failure reason: <reason>, shutdownVMOnMigrationFailure: false
to continue the upgrade, fix the migration failure or stop the virtual machine manually
```

To unblock the upgrade, perform one of the following actions:

- Fix the cause of the migration failure and wait for the next retry to succeed.

- Stop the virtual machine manually. You must start it again after the upgrade.

Changing `shutdownVMOnMigrationFailure` at this point does not unblock the upgrade.

## Attached Longhorn V2 Volumes Block Upgrades

The Longhorn version bundled with Harvester does not support live upgrades of the V2 Data Engine. Longhorn cannot switch a node to the new V2 `instance-manager` while any V2 volume is attached on that node. The new V2 instance manager remains in the `stopped` state, and the old one keeps running.

Harvester waits for the new instance managers on all nodes to be running during the **Upgrading System Service** phase. If a V2 volume is still attached, the upgrade stalls at that phase, and the logs of the `apply-manifests` pod repeatedly show messages similar to the following:

```
instance-manager (aio)(v2) (image=docker.io/longhornio/longhorn-instance-manager:v1.10.2) state is not running on node harvester-node-0, will retry...
```

To avoid this issue, stop all virtual machines that use V2 volumes before you start the upgrade, and verify that no V2 volume is attached. You can list V2 volumes that are not detached using the following command:

```bash
kubectl get volumes.longhorn.io -n longhorn-system \
  -o custom-columns='NAME:.metadata.name,ENGINE:.spec.dataEngine,STATE:.status.state,NODE:.status.currentNodeID,NAMESPACE:.status.kubernetesStatus.namespace,PVC:.status.kubernetesStatus.pvcName' \
  | awk 'NR==1 || ($2=="v2" && $3!="detached")'
```

The command output should only contain the header line. Otherwise, stop the workloads that use the listed volumes.

If the upgrade has already stalled, stop the virtual machines that use the listed volumes. The upgrade resumes after the volumes are detached. You can start the virtual machines again after the upgrade is completed.

:::note

Live upgrades of V2 volumes are supported starting with Longhorn v1.13.0. For more information, see [Longhorn issue #9104](https://github.com/longhorn/longhorn/issues/9104).

:::

## Recurring Longhorn Snapshots and Backups are Unsupported

[Recurring Longhorn snapshots and backups](https://longhorn.io/docs/1.10.0/snapshots-and-backups/scheduling-backups-and-snapshots) are not integrated into Harvester. If you decide to use this feature, you must disable all **recurring snapshot and backup jobs in Longhorn** before starting the upgrade.

For more information about the incompatibility, see [Scheduling Virtual Machine Backups and Snapshots](../vm/backup-restore.md#scheduling-virtual-machine-backups-and-snapshots).
