---
sidebar_position: 110
sidebar_label: Upgrade from v1.7.x to v1.8.x
title: "Upgrade from v1.7.x to v1.8.x"
---

<head>
  <link rel="canonical" href="https://docs.harvesterhci.io/v1.9/upgrade/v1-7-x-to-v1-8-x"/>
</head>

## General Information

An **Upgrade** button appears on the **Dashboard** screen whenever a new Harvester version that you can upgrade to becomes available. For more information, see [Start an upgrade](./automatic.md#start-an-upgrade).

Clusters running v1.7.x can upgrade to v1.8.x directly because Harvester allows a maximum of one minor version upgrade for underlying components. Harvester v1.7.0 and v1.7.1 use the same minor version of RKE2 (v1.34), while Harvester v1.8.0 uses the next minor version (v1.35). For more information, see [Upgrade paths](./automatic.md#upgrade-paths).

For information about upgrading Harvester in air-gapped environments, see [Prepare an air-gapped upgrade](./automatic.md#prepare-an-air-gapped-upgrade).

:::caution

Support for legacy BIOS booting is removed in v1.8.0. Existing Harvester clusters that use this boot mode will continue to function, but upgrading to later versions may require re-installation in UEFI mode. To avoid issues and disruptions, use UEFI in new installations.

:::

### Update Harvester UI Extension on Rancher v2.14

You must use a compatible version (v1.8.x) of the Harvester UI Extension to import Harvester v1.8.x clusters on Rancher v2.14.

1. On the Rancher UI, go to **local > Apps > Repositories**.

1. Locate the repository named **harvester**, and then select **⋮ > Refresh**.

1. Go to the **Extensions** screen.

1. Locate the extension named **Harvester**, and then click **Update**.

1. Select a compatible version, and then click **Update**.

1. Allow some time for the extension to be updated and then refresh the screen.

### Failed Live Migrations Block Upgrades by Default

When you upgrade to v1.8.3 or later, Harvester does not shut down a virtual machine if its live migration fails during the pre-drain phase of a node upgrade. The virtual machine keeps running, and the upgrade waits while the migration is retried.

:::caution

The upgrade remains blocked until the live migration succeeds or the virtual machine is stopped. No timeout applies. For more information, see [Unblocking a Waiting Upgrade](./automatic.md#unblocking-a-waiting-upgrade).

:::

To have Harvester shut down these virtual machines instead, set the `shutdownVMOnMigrationFailure` field of the [`upgrade-config`](../advanced/settings.md#upgrade-config) setting to `true` before starting the upgrade. The virtual machines remain stopped after the upgrade, and you must start them manually. For more information, see [Keeping the Automatic Shutdown Behavior](./automatic.md#keeping-the-automatic-shutdown-behavior).

---

## Known Issues

### 1. Virtual Machines Fail to Migrate with "KubeVirt Not Ready" Error

After upgrading from v1.7.x to v1.8.x, virtual machines may fail to migrate with the error message **"KubeVirt is not ready"**. This issue is caused by a race condition in which a `virt-handler` pod is created with missing annotations that are required by KubeVirt to determine whether the pod is up-to-date.

![](/img/v1.8/upgrade/kubevirt-not-ready.png)

The KubeVirt operator continuously waits for the outdated `virt-handler` pod to terminate, preventing the KubeVirt custom resource from reaching the "Available" state. This blocks virtual machine operations including live migration.

:::note

This issue has been observed in three-node clusters with one witness node, but may occur in other configurations as well.

:::

#### Identifying the Issue

1. Check the KubeVirt custom resource status:

   ```bash
   kubectl get kubevirt/kubevirt -n harvester-system -o yaml | yq '.status.conditions'
   ```

   If the issue is present, you will see the `Available` condition set to `False` with the reason `DeploymentInProgress`:

   ```yaml
   - lastProbeTime: "2026-04-18T17:42:39Z"
     lastTransitionTime: "2026-04-18T17:42:39Z"
     message: Deploying version 1.7.0-150700.3.16.2 with registry registry.suse.com/suse/sles/15.7
     reason: DeploymentInProgress
     status: "False"
     type: Available
   ```

1. Check the `virt-operator` logs:

   ```bash
   kubectl logs deployment/virt-operator -n harvester-system --tail 10 | grep waiting
   ```

   You should see messages indicating that the DaemonSet is waiting for outdated pods to terminate:

   ```
   {"component":"virt-operator","level":"info","msg":"DaemonSet virt-handler waiting for out of date pods to terminate.","pos":"readycheck.go:63","timestamp":"2026-04-20T02:19:14.503468Z"}
   ```

1. Identify the problematic `virt-handler` pod by checking which pod is missing the required KubeVirt annotations:

   ```bash
   kubectl get pods -n harvester-system -l kubevirt.io=virt-handler -o json | \
     jq -r '.items[] | "\(.metadata.name):\n" + ((.metadata.annotations // {}) | to_entries | map(select(.key | startswith("kubevirt.io/install-strategy-"))) | map("  \(.key): \(.value)") | join("\n")) + "\n"'
   ```

   The output will show each pod with its KubeVirt install-strategy annotations. The problematic pod will have no annotations listed:

   ```
   virt-handler-64r9v:
     kubevirt.io/install-strategy-identifier: 9890638436fb4150e2046eff9f500bc4f18812f8
     kubevirt.io/install-strategy-registry: registry.suse.com/suse/sles/15.7
     kubevirt.io/install-strategy-version: 1.7.0-150700.3.16.2

   virt-handler-wzmdv:

   ```

   The pod with no annotations (in this example, `virt-handler-wzmdv`) is the problematic one that needs to be deleted.

#### Workaround

Delete the problematic `virt-handler` pod. Kubernetes will automatically recreate it with the correct annotations.

1. Identify the name of the problematic pod (for example, `virt-handler-wzmdv`).

1. Delete the problematic pod:

   ```bash
   kubectl delete pod virt-handler-wzmdv -n harvester-system
   ```

1. Wait for the pod to be recreated and verify that the KubeVirt custom resource is now available:

   ```bash
   kubectl get kubevirt/kubevirt -n harvester-system -o yaml | yq '.status.conditions[] | select(.type == "Available")'
   ```

   The `Available` condition should now be set to `True`:

   ```yaml
   - lastProbeTime: "2026-04-18T17:45:00Z"
     lastTransitionTime: "2026-04-18T17:45:00Z"
     message: All components ready
     reason: AllComponentsReady
     status: "True"
     type: Available
   ```

1. Verify that virtual machine operations are now working correctly.

Related issue: [#10447](https://github.com/harvester/harvester/issues/10447)

---

### 2. Upgrade Stuck in Post-draining When Storage Network is Configured with RWX Volumes

When upgrading to v1.8.x with the storage network enabled for RWX volumes (the Longhorn setting [Storage Network For RWX Volume Enabled](https://longhorn.io/docs/1.10.2/references/settings/#storage-network-for-rwx-volume-enabled) is set to `true`), the upgrade may become stuck with one node remaining in the **Post-draining** state.

:::note

This issue does not affect clusters that have storage network configured but have **not** enabled the Longhorn "Storage Network for RWX Volume Enabled" feature.

:::

#### Indicators

- The post-drain job repeatedly shows the following message:
  ```
  Upgrade repo deployment is not ready yet, waiting...
  ```

- The pod in the `upgrade-repo` deployment fails to mount its RWX PVC, showing an error message similar to the following:
  ```
  Warning  FailedMount  76s (x55 over 97m)  kubelet  MountVolume.MountDevice failed for volume "pvc-ea2fbba7-7e5b-4446-a008-b2277892e8c8" : rpc error: code = Internal desc = mount failed: exit status 32
  Mounting command: /usr/local/sbin/nsmounter
  Mounting arguments: mount -t nfs -o vers=4.1,noresvport,timeo=600,retrans=5,softerr None:/pvc-ea2fbba7-7e5b-4446-a008-b2277892e8c8 /var/lib/kubelet/plugins/kubernetes.io/csi/driver.longhorn.io/cf026ab85828c03bfd7fca2bf32f1d9d37752c2d19fd441ec617799827a1612e/globalmount
  Output: mount.nfs: Failed to resolve server None: Name or service not known
  ```

#### Root Cause

During the upgrade, a race condition occurs between Harvester's storage network initialization and Longhorn's one-time migration process. Harvester incorrectly clears the Longhorn setting [`endpoint-network-for-rwx-volume`](https://longhorn.io/docs/1.11.1/references/settings/#endpoint-network-for-rwx-volume) before Longhorn completes its migration. This causes existing RWX share-manager services to use an invalid NFS endpoint (`nfs://None/pvc-xxx`), which cannot be resolved.

#### Workaround

If your upgrade is stuck due to this issue, follow these steps to recover:

1. Restore the storage network setting in Longhorn by patching the `endpoint-network-for-rwx-volume` setting with your storage network NAD name:

   ```bash
   kubectl -n longhorn-system patch setting endpoint-network-for-rwx-volume \
     --type=merge -p '{"value":"<storage-network-nad-name>"}'
   ```

   Replace `<storage-network-nad-name>` with your actual storage network NAD name (for example, `storagenetwork-2g426`).

1. Find the upgrade-repo volume name:

   ```bash
   kubectl get pvc $(kubectl get deployment -l harvesterhci.io/upgradeComponent=repo -n harvester-system -o jsonpath='{.items[0].spec.template.spec.volumes[0].persistentVolumeClaim.claimName}') -n harvester-system -o jsonpath='{.spec.volumeName}'
   ```

   This will output the volume name in the format `pvc-<id>` (for example, `pvc-ea2fbba7-7e5b-4446-a008-b2277892e8c8`).

1. Restart the upgrade-repo share-manager pod using the volume name from the previous step:

   ```bash
   kubectl -n longhorn-system delete pod share-manager-pvc-ea2fbba7-7e5b-4446-a008-b2277892e8c8
   ```

   Replace `pvc-ea2fbba7-7e5b-4446-a008-b2277892e8c8` with your actual volume name.

1. Remove the initialized annotation from the `rwx-network` setting:
   ```bash
   kubectl annotate settings.harvesterhci.io rwx-network rwx-network.settings.harvesterhci.io/initialized-
   ```
   Removing the annotation ensures that Harvester syncs the correct Longhorn value and prevents it from being overwritten by an empty value during future reconciliations.

1. Monitor the upgrade process and verify that it is completed successfully.

Related issue: [#10532](https://github.com/harvester/harvester/issues/10532)

---

### 3. Upgrade Stalls During Image Preloading Due to System-Upgrade-Controller Failing to Retry a Plan

During Phase 2 (Preload Container Images) of the upgrade, Harvester creates a system-upgrade-controller (SUC) plan for each node to preload the container images required for the new release. If SUC fails to reschedule a plan job after a transient failure, the affected node's plan remains stuck in the `applying` state, stalling the upgrade indefinitely.

This is an intermittent issue: once a plan job fails and is deleted (by the default job TTL of 900 seconds), SUC may stop rescheduling it for the affected node.

:::note

Although the prepare stage is the most common upgrade stage where this issue manifests, the same SUC behavior can also affect other stages that rely on SUC plans.

:::

#### Symptoms

- The upgrade has shown no progress for an extended period (typically more than 30 minutes) while in the image preloading phase.
- No job has been created for the affected node's prepare plan in the `cattle-system` namespace:

  ```bash
  kubectl get jobs -n cattle-system | grep prepare
  ```

- One or more SUC prepare plans are stuck in the `applying` state:

  ```bash
  kubectl get plans.upgrade.cattle.io -n cattle-system | grep prepare
  ```

  Check the status of the stuck plan (replace `<plan-name>` with the actual plan name from the previous command):

  ```bash
  kubectl get plans.upgrade.cattle.io <plan-name> -n cattle-system -o yaml | yq .status
  ```

  If the issue is present, the affected node appears under `applying`, and the `Complete` condition is `False`:

  ```yaml
  applying:
  - <node-name>
  conditions:
  - lastUpdateTime: "..."
    reason: SyncJob
    status: "False"
    type: Complete
  ```

#### Workaround

Restart the `system-upgrade-controller` deployment to force SUC to reconcile all plans and reschedule any stuck jobs:

```bash
kubectl rollout restart deployment/system-upgrade-controller -n cattle-system
```

After the restart, SUC reschedules the plan job for the affected node. The upgrade should resume automatically within a few minutes.

Related issue: [#9880](https://github.com/harvester/harvester/issues/9880)

### 4. Grafana Dashboard Fails to Display Migration Memory Transfer Rate

After upgrading to v1.8.x, the **Migration Memory Transfer Rate** panel on the Grafana dashboard for virtual machine migration does not display any data because of an outdated metric expression in the dashboard's `ConfigMap`.

![before-patch.png](/img/v1.8/migration-metric/before-patch-memory-transfer-rate-metric.png)

#### Workaround

Run the following commands to patch the dashboard's `ConfigMap`:

```bash
inner_json=$(
  kubectl get -n cattle-dashboards configmap harvester-vm-migration-details-dashboard -o json |
    jq -r '.data."harvester_vm_migration_details.json" | fromjson |
      .panels |= map(
        if .title == "Migration Memory Transfer Rate" then
          .targets[0].expr = "kubevirt_vmi_migration_memory_transfer_rate_bytes{namespace=\"$namespace\", name=\"$vm\"}"
        else . end
      ) | tojson'
)

kubectl patch -n cattle-dashboards configmap harvester-vm-migration-details-dashboard \
  --type merge -p "{\"data\":{\"harvester_vm_migration_details.json\": $(jq -n --arg v "$inner_json" '$v')}}"
```

After patching, the **Migration Memory Transfer Rate** panel displays data during the next live migration.

![after-patch.png](/img/v1.8/migration-metric/after-patch-memory-transfer-rate-metric.png)

Related issue: [#11390](https://github.com/harvester/harvester/issues/11390)

### 5. Upgrade Stuck in Crash Loop After CDI Importer Pod Is OOM-Killed

During Phase 1 (Provision an Upgrade Repository Virtual Machine), the Containerized Data Importer (CDI) downloads the target ISO file and converts it to a raw disk image using `qemu-img convert -t writeback`, which buffers converted data in memory. On slow destination storage, this buffer can grow until it exceeds the CDI importer pod's memory limit, causing the pod to be OOM-killed.

This issue stems from the CDI configuration running on the **source** cluster rather than the target release. Clusters running v1.7.0 or v1.7.1 use the default importer pod memory limit of `600M`, which is prone to this failure. The limit was raised to `2G` in v1.7.2, but slow destination storage and large ISO images can still drive memory consumption past this threshold.

After the importer pod is OOM-killed, its `/data` PVC is not cleaned up automatically (unlike the `/scratch` PVC). The partially converted disk image remains on the volume, causing subsequent retries to miscalculate available storage space and fail immediately, leaving the pod crash-looping indefinitely.

#### Symptoms

- The `importer-prime-*` pod in the `harvester-system` namespace is in a `CrashLoopBackOff` state.

- Node kernel logs indicate an `oom-kill` event for the `virt-cdi-import` and `qemu-img` processes, typically occurring during the initial crash:
  ```
  Memory cgroup out of memory: Killed process ... (virt-cdi-import) ...
  Memory cgroup out of memory: Killed process ... (qemu-img) ...
  ```
- Subsequent restarts do not trigger an OOM-kill. Instead, the pod fails with an error message similar to the following:
  ```
  Unable to convert source data to target format: virtual image size <X> is larger than the reported available storage <Y>. A larger PVC is required
  ```

#### Workaround

1. [Stop the ongoing upgrade](./troubleshooting.md#stop-the-ongoing-upgrade).

   This action deletes the `Upgrade` CR along with its associated DataVolume and PVCs, clearing the stale `/data` content.

1. Edit the `harvester` ManagedChart resource.

   ```bash
   kubectl edit managedchart.management.cattle.io harvester -n fleet-local
   ```

1. Increase the CDI importer pod's memory limit beyond the default value.

   Under `spec.values`, configure a higher value for the `cdi.spec.config.podResourceRequirements.limits.memory` field based on available node memory. Slow storage backends and large images may require a higher allocation.

   If the `cdi` key (or any part of its nested path) does not exist under `spec.values`, add the missing structure.

   ```yaml
   spec:
     values:
       cdi:
         spec:
           config:
             podResourceRequirements:
               limits:
                 memory: 4G
   ```

   :::caution

   Only modify the `cdi.spec.config.podResourceRequirements.limits.memory` field. Do not modify or delete any other existing fields in the `harvester` ManagedChart resource.

   The YAML snippet is an excerpt, not a full resource manifest.

   :::


1. Verify that the CDI CR reflects the change:

   ```bash
   kubectl get cdi cdi -o jsonpath='{.spec.config.podResourceRequirements.limits.memory}{"\n"}'
   ```

1. Restart the upgrade.

1. After the upgrade completes successfully, remove the `podResourceRequirements` override you added to the `harvester` ManagedChart resource in step 3.

    The version you upgraded to already includes the memory-limit fix, so the override is no longer needed.

Related issues: [#11143](https://github.com/harvester/harvester/issues/11143) and [#10056](https://github.com/harvester/harvester/issues/10056)

---

### 6. Guest Cluster Volumes Fail to Detach Because the CSI Driver Uses the Legacy Hotplug Mode

After Harvester is upgraded to v1.8.x, volumes may fail to detach from the nodes of guest Kubernetes clusters. This issue occurs when Harvester CSI driver v0.2.8 starts while Harvester is still running v1.7.x, and then keeps running in the guest cluster throughout the upgrade.

The CSI driver checks the Harvester version only once, at startup, to determine how to attach and detach volumes. A driver that starts against v1.7.x selects the legacy hotplug mode and continues to use it after the upgrade. However, Harvester v1.8.x uses declarative volume hotplug, and KubeVirt rejects the legacy `removevolume` requests that the driver sends to the VirtualMachineInstance (VMI).

#### Symptoms

- Volume detach operations fail, and the old `VolumeAttachment` objects in the guest cluster remain attached. This can prevent the volume from being attached to another worker VM, or block deletion of the PersistentVolume (PV).

- The `harvester-csi-driver` DaemonSet logs in the guest cluster contain an error message similar to the following:

  ```
  VMI <namespace>/<vm-name> is owned by a VM
  ```

#### Workaround

After the Harvester upgrade is completed, restart the Harvester CSI driver DaemonSet in each affected guest cluster.

:::info important

Run these commands against the **guest Kubernetes cluster**, not the Harvester cluster.

You must restart the DaemonSet. Restarting only the CSI controller Deployment does not refresh the driver process, which runs in the DaemonSet pods.

:::

1. Restart the DaemonSet and wait for the rollout to finish.

   ```bash
   kubectl -n kube-system rollout restart daemonset/harvester-csi-driver
   kubectl -n kube-system rollout status daemonset/harvester-csi-driver
   ```

1. Verify that the new driver pods use declarative hotplug.

   ```bash
   kubectl -n kube-system logs -l component=csi-driver -c harvester-csi-driver --tail=-1 --prefix | grep useDeclarativeHotplug
   ```

   The startup log of each pod must contain `useDeclarativeHotplug: true`. Example:

   ```
   Harvester server version: v1.8.2, useDeclarativeHotplug: true
   ```

Related issue: [#11814](https://github.com/harvester/harvester/issues/11814)
