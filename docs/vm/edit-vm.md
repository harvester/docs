---
sidebar_position: 4
sidebar_label: Edit a Virtual Machine
title: "Edit a Virtual Machine"
keywords:
  - Harvester
  - harvester
  - Rancher
  - rancher
  - Virtual Machine
  - virtual machine
  - Edit a VM
description: Edit Virtual Machines from the Harvester VM page.
---

<head>
  <link rel="canonical" href="https://docs.harvesterhci.io/v1.9/vm/edit-vm"/>
</head>

## How to Edit a VM

After creating a virtual machine, you can edit your virtual machine by clicking the `⋮` button and selecting the `Edit Config` button.

:::note

In addition to editing the description, a restart of the virtual machine is required for configuration changes to take effect.

:::

### Basics

On the basics tab, you can config your requested CPU and memory, a VM restart is required for this configuration to take effect.

SSH Keys are injected into the cloud-init script when the virtual machine is first powered on. In order for the modified ssh key to take effect after the virtual machine is startup, the cloud-init script needs to be [reinstalled](../faq.md#how-to-install-the-qemu-guest-agent-of-a-running-vm) from your guest OS.

![edit-vm](/img/v1.2/vm/edit-vm-basics.png)

### Networks

You can add additional VLAN networks to your VM instances after booting, the `management network` is optional if you have the VLAN network configured.

Additional NICs are not enabled by default unless you configure them manually in the guest OS, e.g. using [wicked for your OpenSUSE Server](https://doc.opensuse.org/documentation/leap/reference/html/book-reference/cha-network.html#sec-network-manconf) or [netplan for your Ubuntu Server](https://ubuntu.com/server/docs/network-configuration).

If the virtual machine has one interface connected to the `mgmt` network and another connected to a different network (such as a VLAN), the node may be unable to reach the virtual machine's `mgmt` IP address. This connection issue occurs when the other network's gateway overrides the virtual machine's default route, resulting in routing that prefers the VLAN network for all inbound and outbound traffic, even traffic destined for the `mgmt` network.

![edit-vm](/img/v1.2/vm/edit-vm-networks.png)

For more details about the network implementation, please refer to the [Networking](../networking/harvester-network.md) page.

### Change the Network of a Running Virtual Machine

_Available as of v1.10.0_

You can move an existing network interface of a running virtual machine (VM) to a different VM Network without restarting the virtual machine. For example, you can move a workload from VLAN 100 to VLAN 200, or from one overlay network to another. Harvester applies the change by live-migrating the VM. The target `virt-launcher` pod attaches to the new network, and the guest OS continues running.

To change the network using the web UI:

1. On the **Virtual Machines** screen, locate the running virtual machine and select **⋮ > Edit Config**.
2. Go to the **Networks** tab and select a different **Network** for the interface.
    
    An informational message indicates when the change can be applied using live migration.
3. Click **Save**.

   The restart confirmation dialog is bypassed. The virtual machine transitions to the **Migrating** state temporarily, and then returns to the **Running** state on the new network.

The change is applied without a restart only when all of the following conditions are met:

- The virtual machine is [live-migratable](./live-migration.md#live-migratable-virtual-machines).
- The source and destination networks are of the same type: both are VLAN or untagged (bridge) networks, or both are [overlay networks](../networking/harvester-network.md#overlay-network-experimental). When an interface moves to another overlay network, Kube-OVN assigns it an IP address from the subnet of the new network.
- Only the network binding of existing interfaces is modified. The interface name, model, type, and MAC address remain unchanged, and no other VM configuration settings are modified.

In all other cases, Harvester prompts you to restart the virtual machine, and the change takes effect after the restart. The following changes always require a restart:

- Moving an interface between a VLAN network and an [overlay network](../networking/harvester-network.md#overlay-network-experimental) in either direction. The interface type changes between `bridge` and `managedtap`, which cannot be altered while the virtual machine is running.
- Changing the `mgmt` (management) network.
- Modifying SR-IOV or PCI passthrough interfaces.

:::note

- The guest operating system does not receive notification that the underlying network changed. The MAC address and the interface name inside the guest remain unchanged. If the new network uses a different subnet, request a new DHCP lease or reconfigure the static IP address inside the guest after migration. Renewing the existing lease is not enough, because the renewal is sent to the DHCP server of the previous network. For example, bring the interface down and up, or run `networkctl reconfigure <interface>` on guests that use systemd-networkd.
- The target node must be attached to the cluster network that hosts the new VM Network. If no eligible node can host the virtual machine on the new network, the migration does not start.
- If the virtual machine cannot be live-migrated, Harvester saves the configuration change and applies it the next time the virtual machine restarts.

:::

You can also update the network using `kubectl` by modifying `spec.template.spec.networks[].multus.networkName`:

```bash
kubectl -n default patch vm my-vm --type=json \
  -p '[{"op": "replace", "path": "/spec/template/spec/networks/0/multus/networkName", "value": "default/vlan200"}]'
```

KubeVirt adds the `MigrationRequired` condition to the `VirtualMachineInstance` (VMI) and automatically creates a `VirtualMachineInstanceMigration` resource named `kubevirt-workload-update-<suffix>`. If the virtual machine receives the `RestartRequired` condition instead, the update cannot be performed dynamically and requires a restart.

### Remove a Network Interface from a Running Virtual Machine

_Available as of v1.11.0_

You can remove a network interface from a running virtual machine (VM) without restarting it. Harvester hot-unplugs the interface by live-migrating the VM. The interface disappears from the guest operating system, and KubeVirt removes it from the VM configuration after the migration is completed.

To remove a network interface using the web UI:

1. On the **Virtual Machines** screen, locate the running virtual machine and select **⋮ > Edit Config**.
2. Go to the **Networks** tab and click the **x** icon of the interface that you want to remove.

    An informational message lists the interfaces that are removed using live migration.
3. Click **Save**.

   The restart confirmation dialog is bypassed. The virtual machine transitions to the **Migrating** state temporarily, and then returns to the **Running** state without the interface.

The interface is removed without a restart only when all of the following conditions are met:

- The virtual machine is [live-migratable](./live-migration.md#live-migratable-virtual-machines), and another node that matches its [node scheduling](#change-the-node-scheduling-of-a-running-virtual-machine) rules can host it.
- The interface uses the `bridge` type (VLAN or untagged networks) and the `virtio` model.
- The virtual machine keeps at least one network interface.
- No other configuration change in the same edit requires a restart. Changing the network of another interface as described in [Change the Network of a Running Virtual Machine](#change-the-network-of-a-running-virtual-machine) is allowed.

In all other cases, Harvester removes the interface from the configuration and prompts you to restart the virtual machine.

:::note

- Interfaces of [overlay networks](../networking/harvester-network.md#overlay-network-experimental), SR-IOV interfaces, and interfaces that use a model other than `virtio` cannot be hot-unplugged.
- The **Remove Network Interface** action on the virtual machine details screen uses the same mechanism.

:::

### Change the Node Scheduling of a Running Virtual Machine

_Available as of v1.11.0_

You can change the node scheduling rules of a running virtual machine without restarting it. For example, you can pin a virtual machine to a specific node. Harvester applies the following changes to the running virtual machine:

- Node selector, including the node that you select with **Run virtual machine on specific node**.
- Node affinity and virtual machine (pod) affinity rules.
- Tolerations.

If the node that the virtual machine runs on no longer matches the node selector or the required node affinity rules, Harvester live-migrates the virtual machine to a node that matches them. The Kubernetes scheduler selects the target node. Preferred node affinity rules and virtual machine affinity rules do not trigger a migration. They are considered the next time the virtual machine is migrated or restarted.

To change the node scheduling using the web UI:

1. On the **Virtual Machines** screen, locate the running virtual machine and select **⋮ > Edit Config**.
2. Go to the **Node Scheduling** or **Virtual Machine Scheduling** tab and change the rules.

    If the node that the virtual machine runs on does not match the new rules, an informational message indicates that the virtual machine will be live-migrated to a matching node.
3. Click **Save**.

   The restart confirmation dialog is bypassed. If a migration is required, the virtual machine transitions to the **Migrating** state temporarily, and then returns to the **Running** state on a matching node.

The change is applied without a restart when no other configuration change in the same edit requires a restart, and one of the following conditions is met:

- The node that the virtual machine runs on still matches the new rules.
- The virtual machine is [live-migratable](./live-migration.md#live-migratable-virtual-machines), and another node that matches the new rules can host it. Nodes that are cordoned or in maintenance mode cannot host it.

In all other cases, Harvester prompts you to restart the virtual machine.

:::note

- A virtual machine that is pinned to a specific node cannot be live-migrated after the move to that node, for example, when the node enters maintenance mode.
- If no node matches the new rules, Harvester records a warning event on the virtual machine and does not start a migration. The virtual machine keeps running on its current node.
- After a failed migration, Harvester waits before it tries again.

:::

You can also update the node scheduling using `kubectl`, for example:

```bash
kubectl -n default patch vm my-vm --type=merge \
  -p '{"spec":{"template":{"spec":{"nodeSelector":{"kubernetes.io/hostname":"node-2"}}}}}'
```

KubeVirt applies the new rules to the `VirtualMachineInstance` (VMI) without adding the `RestartRequired` condition, and Harvester creates a `VirtualMachineInstanceMigration` resource when the virtual machine must move to another node.

### Volumes

You can add additional volumes to the VM after booting. You can also expand the size of the volume after shutting down the VM, click the VM and go to the `Volumes` tab, edit the size of the expanded volume. After restarting the VM and waiting for the resize to complete, your disk will automatically finish expanding.

:::note

If you are using external storage, ensure that the storage provider supports volume expansion before you resize volumes.

:::

![edit-vm](/img/v1.2/vm/edit-vm-volumes.png)

### Access Credentials

Access Credentials allow you to inject basic auth or ssh keys dynamically at run time when your guest OS has QEMU guest agent installed.

For more information, see [Dynamic SSH Key Injection via Qemu guest agent](./access-to-the-vm.md#dynamic-ssh-key-injection-via-qemu-guest-agent).

## Applying Changes

After modifying the configuration, you must save your changes. Harvester provides two options for applying them:

- `Save and Restart`: Applies the changes and restarts the virtual machine immediately.
- `Save`: Saves the new configuration without restarting. The changes will remain pending and will not take effect until the VM is manually restarted.

The restart dialog is not displayed when all changes can be applied to the running virtual machine. For more information, see the following sections:

- [Change the Network of a Running Virtual Machine](#change-the-network-of-a-running-virtual-machine)
- [Remove a Network Interface from a Running Virtual Machine](#remove-a-network-interface-from-a-running-virtual-machine)
- [Change the Node Scheduling of a Running Virtual Machine](#change-the-node-scheduling-of-a-running-virtual-machine)

![edit-vm-save-popup](/img/v1.8/vm/edit-vm-save-popup.png)

### Pending Changes Notification

If you choose to delay the restart, a warning notification will appear on the Virtual Machines listing page to remind you which VMs have pending configuration changes.

![edit-vm-list-restart-warning](/img/v1.8/vm/edit-vm-list-restart-warning.png)
