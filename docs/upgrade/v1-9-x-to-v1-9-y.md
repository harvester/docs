---
sidebar_position: 97
sidebar_label: Upgrade from v1.9.x to v1.9.y
title: "Upgrade from v1.9.x to v1.9.y"
---

<head>
  <link rel="canonical" href="https://docs.harvesterhci.io/v1.9/upgrade/v1-9-x-to-v1-9-y"/>
</head>

## General Information

An **Upgrade** button appears on the **Dashboard** screen whenever a new Harvester version that you can upgrade to becomes available. For more information, see [Start an upgrade](./automatic.md#start-an-upgrade).

For information about upgrading Harvester in air-gapped environments, see [Prepare an air-gapped upgrade](./automatic.md#prepare-an-air-gapped-upgrade).

### Failed Live Migrations Block Upgrades by Default

When you upgrade to v1.9.1 or later, Harvester does not shut down a virtual machine if its live migration fails during the pre-drain phase of a node upgrade. The virtual machine keeps running, and the upgrade waits while the migration is retried.

:::caution

The upgrade remains blocked until the live migration succeeds or the virtual machine is stopped. No timeout applies. For more information, see [Unblocking a Waiting Upgrade](./automatic.md#unblocking-a-waiting-upgrade).

:::

To have Harvester shut down these virtual machines instead, set the `shutdownVMOnMigrationFailure` field of the [`upgrade-config`](../advanced/settings.md#upgrade-config) setting to `true` before starting the upgrade. The virtual machines remain stopped after the upgrade, and you must start them manually. For more information, see [Keeping the Automatic Shutdown Behavior](./automatic.md#keeping-the-automatic-shutdown-behavior).

---

## Known Issues

### 1. Live Migration Fails for Virtual Machines With the VMDP Container Disk

Virtual machines created from the built-in Windows templates have a `virtio-container-disk` volume that uses the `registry.suse.com/suse/vmdp/vmdp` image. If the image on the node was loaded from the Harvester ISO instead of being pulled from the registry, live migration of the running virtual machine fails. During an upgrade, the node remains in the `Pre-draining` state.

Images loaded from the ISO have no registry digest. KubeVirt builds the image reference of the migration target pod from the image ID that the source pod reports, and that reference cannot be pulled.

#### Symptoms

The migration target `virt-launcher` pod remains in the `Init` state with `ImagePullBackOff`, and its events contain a message similar to the following:

```
Back-off pulling image "registry.suse.com/suse/vmdp/vmdp@sha256:33f67db8...": ErrImagePull: ... unexpected media type application/octet-stream for sha256:33f67db8...: not found
```

#### Workaround

Before starting the upgrade, shut down the affected virtual machines. After the upgrade completes, manually start them.

Alternatively, remove the `virtio-container-disk` CD-ROM volume from each affected virtual machine before starting the upgrade. If the virtual machine is running, the volume stays attached until the virtual machine is restarted, so you must also restart it before starting the upgrade.

To have Harvester shut down these virtual machines automatically when their live migration fails, set `shutdownVMOnMigrationFailure` to `true` before starting the upgrade. For more information, see [Failed Live Migrations Block Upgrades by Default](#failed-live-migrations-block-upgrades-by-default).

If the upgrade is already waiting, stop the virtual machine. For more information, see [Unblocking a Waiting Upgrade](./automatic.md#unblocking-a-waiting-upgrade).

#### References

- [GitHub Issue #12760](https://github.com/harvester/harvester/issues/12760)
