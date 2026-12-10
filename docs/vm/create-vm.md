---
id: index
sidebar_position: 2
sidebar_label: Create a Virtual Machine
title: "Create a Virtual Machine"
keywords:
  - Harvester
  - harvester
  - Rancher
  - rancher
  - Virtual Machine
  - virtual machine
  - Create a VM
description: Create one or more virtual machines from the Virtual Machines page.
---

<head>
  <link rel="canonical" href="https://docs.harvesterhci.io/v1.9/vm/index"/>
</head>

## How to Create a VM

<Tabs>
<TabItem value="ui" label="UI" default>

You can create one or more virtual machines from the **Virtual Machines** page.

:::note

Please refer to [this page](./create-windows-vm.md) for creating Windows virtual machines.

:::

1. Choose the option to create either one or multiple VM instances.
1. Select the namespace of your VMs, only the `harvester-public` namespace is visible to all users.
1. The VM Name is a required field.
1. (Optional) VM template is optional, you can choose `iso-image`, `raw-image` or `windows-iso-image` template to speed up your VM instance creation.
1. On the **Basics** tab, configure the following settings:
    - **CPU** and **Memory**: If virtual machines are not expected to fully consume the allocated resources most of the time, you can use the [`overcommit-config`](../advanced/settings.md#overcommit-config) setting to optimize physical resource allocation. As a best practice, the number of virtual CPUs (vCPUs) allocated per virtual machine should not exceed the physical processor threads available on the host.
    - **OS Type** and **CPU Model**: Select the guest operating system type and the CPU model. For more information, see [CPU Model Selection](./select-cpu-model.md).
    - **SSHKey**: Select SSH keys or upload new keys.
    - (Optional) System options: **Enable CPU Pinning**, **Enable USB Tablet**, **Enable TPM** (and **TPM Persistent State**), **Booting in EFI mode** (and **EFI Persistent State**), and **Secure Boot**. For more information, see [CPU Pinning](./cpu-pinning.md) and [TPM Device](#tpm-device).
1. Select a custom VM image on the **Volumes** tab. The default disk will be the root disk. You can add more disks to the VM.
1. To configure networks, go to the **Networks** tab.
    1. The **Management Network** is added by default, you can remove it if the VLAN network is configured.
    1. You can also add additional networks to the VMs using VLAN networks. You may configure the VLAN networks on **Advanced > Networks** first.

    :::note

        If the virtual machine has one interface connected to the `mgmt` network and another connected to a VLAN network, the node may be unable to reach the virtual machine's `mgmt` IP address. This connection issue occurs when the other network's gateway overrides the virtual machine's default route, resulting in routing that prefers the VLAN network for all inbound and outbound traffic, even traffic destined for the `mgmt` network.

    :::

1. (Optional) Set node affinity rules on the **Node Scheduling** tab.
1. (Optional) Set workload affinity rules on the **VM Scheduling** tab.
1. Advanced options such as run strategy and cloud-init data are optional. You may configure these in the **Advanced Options** section when applicable.

![create-vm](/img/v1.2/vm/create-vm.png)
</TabItem>
<TabItem value="api" label="API">

To create virtual machines using the Kubernetes API, create a `VirtualMachine` object.

```yaml
apiVersion: kubevirt.io/v1
kind: VirtualMachine
metadata:
  namespace: default
  annotations:
    harvesterhci.io/volumeClaimTemplates: >-
      [{"metadata":{"name":"<PVC_NAME>","annotations":{"harvesterhci.io/imageId":"<IMAGE_NAMESPACE>/<IMAGE_NAME>"}},"spec":{"accessModes":["ReadWriteMany"],"resources":{"requests":{"storage":"<DISK_SIZE>"}},"volumeMode":"Block","storageClassName":"<STORAGE_CLASS_NAME>"}}]
    network.harvesterhci.io/ips: '[]'
  labels:
    harvesterhci.io/creator: harvester
    harvesterhci.io/os: linux
  name: test-vm

spec:
  runStrategy: RerunOnFailure
  template:
    metadata:
      annotations:
        harvesterhci.io/sshNames: '["<SSH_KEY_NAMESPACE>/<SSH_KEY_NAME>"]'
      labels:
        harvesterhci.io/vmName: test-vm
    spec:
      domain:
        machine:
          type: ''
        cpu:
          cores: 2
          sockets: 1
          threads: 1
        devices:
          inputs:
            - bus: usb
              name: tablet
              type: tablet
          interfaces:
            - model: virtio
              name: default
              bridge: {}
          disks:
            - name: disk-0
              disk:
                bus: virtio
              bootOrder: 1
            - name: cloudinitdisk
              disk:
                bus: virtio
          hostDevices: []
        resources:
          limits:
            memory: 2Gi
            cpu: '2'
        features:
          acpi:
            enabled: true

      evictionStrategy: LiveMigrateIfPossible
      hostname: test-vm

      networks:
        - name: default
          multus:
            networkName: <NETWORK_NAMESPACE>/<NETWORK_NAME>

      volumes:
        - name: disk-0
          persistentVolumeClaim:
            claimName: <PVC_NAME>

        - name: cloudinitdisk
          cloudInitNoCloud:
            secretRef:
              name: <CLOUD_INIT_SECRET_NAME>
            networkDataSecretRef:
              name: <CLOUD_INIT_SECRET_NAME>

      affinity: {}
      terminationGracePeriodSeconds: 120
```

The following list describes the placeholders used in the code sample:

- `<IMAGE_NAMESPACE>/<IMAGE_NAME>`: Namespace and name of the virtual machine image.
- `<DISK_SIZE>`: Size of the disk (for example, `20Gi`).
- `<STORAGE_CLASS_NAME>`: Target StorageClass for the disk. You can retrieve this value from the virtual machine image's `.status.storageClassName` field.
- `<SSH_KEY_NAMESPACE>/<SSH_KEY_NAME>`: Namespace and name of the Harvester SSH key.
- `<NETWORK_NAMESPACE>/<NETWORK_NAME>`: Namespace and name of the Harvester VM network.
- `<PVC_NAME>`: Name of the virtual machine disk's PVC (for example, `test-vm-disk-0-royae`).
- `<CLOUD_INIT_SECRET_NAME>`: Name of the cloud-init secret.

For more information, see the [API reference](https://docs.harvesterhci.io/v1.10/api/create-namespaced-virtual-machine/).

</TabItem>
<TabItem value="terraform" label="Terraform">

To create a virtual machine using the [Harvester Terraform Provider](https://registry.terraform.io/providers/harvester/harvester/latest),
define a `harvester_virtualmachine` resource block:

```hcl

resource "harvester_virtualmachine" "opensuse154" {
  name                 = "opensuse154"
  namespace            = "default"
  restart_after_update = true

  cpu    = 2
  memory = "2Gi"

  run_strategy = "RerunOnFailure"
  hostname     = "opensuse154"
  machine_type = "q35"

  ssh_keys = [
    harvester_ssh_key.mysshkey.id
  ]

  network_interface {
    name           = "nic-1"
    network_name   = harvester_network.cluster-vlan1.id
    wait_for_lease = true
  }

  disk {
    name       = "rootdisk"
    type       = "disk"
    size       = "10Gi"
    bus        = "virtio"
    boot_order = 1

    image       = harvester_image.opensuse154.id
    auto_delete = true
  }

  cloudinit {
    user_data_secret_name    = harvester_cloudinit_secret.cloud-config-opensuse154.name
    network_data_secret_name = harvester_cloudinit_secret.cloud-config-opensuse154.name
  }
}

```
</TabItem>
</Tabs>

## Volumes

You can add volumes on the **Volumes** tab. By default, the first disk is used as the `root disk`. You can change the boot order by dragging and dropping volumes, or using the arrow buttons.

A disk can be made accessible via the following types:

| type   | description                                                                                    |
|:--------|:-----------------------------------------------------------------------------------------------|
| disk   | This type will expose the volume as an ordinary disk to the VM.                           |
| cd-rom | This type will expose the volume as a cd-rom drive to the VM. It is read-only by default. |

A volume's [StorageClass](../advanced/storageclass.md) can be specified when adding a new empty volume; for other volumes (such as VM images), the `StorageClass` is defined during image creation.
If you are using external storage, ensure that the correct **StorageClass** and **Volume Mode** are selected. For example, a volume with the **nfs-csi** StorageClass must use the **Filesystem** volume mode.

:::info important

Starting with Harvester v1.10.0, Harvester validates that any volume created or updated from a virtual machine image is at least as large as the virtual size of the source image. The validating webhook rejects virtual machine disk or volume requests that violate this constraint to prevent guest filesystem corruption.

By default, Harvester sets the volume size to either 10 GiB or the virtual size of the VM image, whichever is greater.

:::

![create-vm](/img/v1.2/vm/create-vm-volumes.png)

### Storage performance options

Starting with Harvester v1.9.1, each disk on the **Volumes** tab has a collapsible **Storage Performance Options** section, where you can select a performance profile or set the cache mode, the I/O mode, and a dedicated I/O thread. Below the disks, the **High Performance (I/O Threads and Multi-Queue)** section sets virtio block multi-queue and the I/O threads policy for the whole virtual machine.

These options are optional and are intended for disks with heavy I/O workloads. For a description of each option, its requirements, and its recommended use, see [VM Storage Performance Options](../advanced/vm-storage-performance.md).

### Adding a container disk

A container disk is an ephemeral storage volume that can be assigned to any number of VMs and provides the ability to store and distribute VM disks in the container image registry. A container disk is:
- An ideal tool if you want to replicate a large number of VM workloads or inject machine drivers that do not require persistent data. Ephemeral volumes are designed for VMs that need more storage but don't care whether that data is stored persistently across VM restarts or only expect some read-only input data to be present in files, like configuration data or secret keys.
- Not a good solution for any workload that requires persistent `root disks` across VM restarts.

A container disk is added when creating a VM by providing a Docker image. When creating a VM, follow these steps:

1. Go to the **Volumes** tab.
1. Select **Add Container**.
  ![add-container-volume](/img/v1.2/vm/add-container-volume-1.png)
1. Enter a **Name** for the container disk.
1. Choose a disk **Type**.
1. Add a **Docker Image**.
    - A disk image, with the format qcow2 or raw, must be placed into the `/disk` directory.
    - Raw and qcow2 formats are supported, but qcow2 is recommended in order to reduce the container image's size. If you use an unsupported image format, the VM will get stuck in a `Running` state.
    - A container disk also allows you to store disk images in the `/disk` directory. An example of creating such a container image can be found [here](https://kubevirt.io/user-guide/virtual_machines/disks_and_volumes/#containerdisk-workflow-example).
1. Choose a **Bus** type.
  ![add-container-volume](/img/v1.2/vm/add-container-volume-2.png)

## Networks

You can choose to add both the `management network` or `VLAN network` to your VM instances via the `Networks` tab, the `management network` is optional if you have the VLAN network configured.

Network interfaces are configured through the `Type` field. They describe the properties of the virtual interfaces seen inside the guest OS:

| type       | description                                      |
|:-----------|:-------------------------------------------------|
| bridge     | Connect using a Linux bridge                     |
| masquerade | Connect using iptables rules to NAT the traffic  |

### Management Network

A management network represents the default VM eth0 interface configured by the cluster network solution that is present in each VM.

By default, VMs are accessible through the management network within the cluster nodes.

### Secondary Network

It is also possible to connect VMs using additional networks with Harvester's built-in [VLAN networks](../networking/harvester-network.md).

In bridge VLAN, virtual machines are connected to the host network through a linux `bridge`. The network IPv4 address is delegated to the virtual machine via DHCPv4. The virtual machine should be configured to use DHCP to acquire IPv4 addresses.

VMs can also boot from a secondary network. For more information, see [Network Boot (PXE)](#network-boot-pxe).

## Node Scheduling

`Node Scheduling` allows you to constrain which nodes your VMs can be scheduled on based on node labels.

![vm-node-scheduling](/img/v1.6/vm/vm-node-scheduling.png)

You can choose to run virtual machines on the following:

- Any available node

- A specific node

  In the following example, the target node has the hostname `harv21`.

  ```
        nodeSelector:
          kubernetes.io/hostname: harv21
  ```

 :::note

 The virtual machine may be [non-migratable](./live-migration.md#non-migratable-virtual-machines) if you limit scheduling to a specific node.

 :::

- Nodes that match scheduling rules

  You gain greater flexibility by scheduling a virtual machine on a group of nodes. In the following example, the virtual machine can be scheduled on nodes with a specific label. The key is `harvesterhci.io/group` and the value can be either `engineering` or `qa`.

  ```
      spec:
        affinity:
          nodeAffinity:
            requiredDuringSchedulingIgnoredDuringExecution:
              nodeSelectorTerms:
                - matchExpressions:
                    - key: harvesterhci.io/group
                      operator: In
                      values:
                        - engineering
                        - qa
  ```

See the [Kubernetes Node Affinity Documentation](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#node-affinity) for more details.

## VM Scheduling

`VM Scheduling` allows you to constrain which nodes your VMs can be scheduled on based on the labels of workloads (VMs and Pods) already running on these nodes, instead of the node labels.

For instance, you can combine `Required` with `Affinity` to instruct the scheduler to place VMs from two services in the same zone, enhancing communication efficiency. Likewise, the use of `Preferred` with `Anti-Affinity` can help distribute VMs of a particular service across multiple zones for increased availability.

See the [Kubernetes Pod Affinity and Anti-Affinity Documentation](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#inter-pod-affinity-and-anti-affinity) for more details.

:::info important

During the upgrade pre-drain phase, Harvester may be unable to live-migrate virtual machines because of unsatisfiable strict anti-affinity rules. For information about how Harvester handles these virtual machines and how to unblock the upgrade, see [Failed Live Migration in the "Pre-drained" State](../upgrade/automatic.md#failed-live-migration-in-the-pre-drained-state).

:::

### Automatically Applied Affinity Rules

Harvester might automatically apply certain affinity rules based on the definition of virtual machine. These rules dictate which nodes are eligible as scheduling/migration targets. If no nodes meet the criteria, the virtual machine fails to be scheduled/migrated.

For more information, see [Unschedulable Virtual Machine](../troubleshooting/vm.md#unschedulable-virtual-machine).

:::info important

The Harvester webhook reverts manual changes to automatically applied rules.

:::

## Annotations

Harvester allows you to attach custom metadata to virtual machines using annotations. These key-value pairs enable extended features or behaviors without requiring changes to the core virtual machine configuration.

You can use the `harvesterhci.io/custom-ip` annotation to set an IP address on the Harvester UI *for display purposes*. This is useful when the virtual machine is unable to report its IP address because of a missing `qemu-guest-agent` or other reasons.

## Advanced Options

### Run Strategy

_Available as of v1.0.2_

Prior to v1.0.2, Harvester used the `Running` (a boolean) field to determine if the VM instance should be running. However, a simple boolean value is not always sufficient to fully describe the user's desired behavior. For example, in some cases the user wants to be able to shut down the instance from inside the virtual machine. If the `running` field is used, the VM will be restarted immediately.

In order to meet the scenario requirements of more users, the `RunStrategy` field is introduced. This is mutually exclusive with `Running` because their conditions overlap somewhat. There are currently four `RunStrategies` defined:

- Always: The VM instance will always exist. If VM instance crashes, a new one will be spawned. This is the same behavior as `Running: true`.

- RerunOnFailure (default): If the previous instance failed in an error state, a VM instance will be respawned. If the guest is successfully stopped (e.g. shut down from inside the guest), it will not be recreated.

- Manual: The presence or absence of a VM instance is controlled only by the `start/stop/restart` VirtualMachine actions.

- Stop: There will be no VM instance. If the guest is already running, it will be stopped. This is the same behavior as `Running: false`.


### Reserved Memory

Each VM is configured with a memory value, this memory is targeted for the VM guest OS to see and use. In Harvester, the VM is carried by a Kubernetes POD. The memory limitation is achieved by Kubernetes [Resource requests and limits of Pod and container](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/#resource-requests-and-limits-of-pod-and-container). Certain amount of memory is required to simulate and manage the `CPU/Memory/Storage/Network/...` for the VM to run. Harvester and KubeVirt summarize such additional memory as the VM `Memory Overhead`. The `Memory Overhead` is computed by a complex formula. However, sometimes the OOM(Out Of Memory) can still happen and the related VM is killed by the Harvester OS, the direct cause is that the whole POD/Container exceeds its memory limits. From practice, the `Memory Overhead` varies on different kinds of VM, different kinds of VM operating system, and also depends on the running workloads on the VM.

Harvester adds a `Reserved Memory` field and a setting `additional-guest-memory-overhead-ratio` for users to adjust the guest OS memory and the `Total Memory Overhead`.

The `Total Memory Overhead` = automatically computed `Memory Overhead` + Harvester `Reserved Memory`.

All the details are described in the setting [additional-guest-memory-overhead-ratio](../advanced/settings.md#additional-guest-memory-overhead-ratio).

:::important

Read the document carefully, understand how it works and set a proper value on this field.

:::


### Cloud Configuration

Harvester supports the ability to assign a startup script to a virtual machine instance which is executed automatically when the VM initializes.

These scripts are commonly used to automate injection of users and SSH keys into VMs in order to provide remote access to the machine. For example, a startup script can be used to inject credentials into a VM that allows an Ansible job running on a remote host to access and provision the VM.


#### Cloud-init
[Cloud-init](https://cloudinit.readthedocs.io/en/latest/) is a widely adopted project and the industry standard multi-distribution method for cross-platform cloud instance initialization. It is supported across all major cloud image provider like SUSE, Redhat, Ubuntu and etc., cloud-init has established itself as the defacto method of providing startup scripts to VMs.

Harvester supports injecting your custom cloud-init startup scripts into a VM instance through the use of an ephemeral disk. VMs with the cloud-init package installed will detect the ephemeral disk and execute custom user-data and network-data scripts at boot.




Example of password configuration for the default user:

```YAML
#cloud-config
password: password
chpasswd: { expire: False }
ssh_pwauth: True
```

Example of network-data configuration using DHCP:

```YAML
network:
  version: 1
  config:
    - type: physical
      name: eth0
      subnets:
        - type: dhcp
    - type: physical
      name: eth1
      subnets:
        - type: dhcp
```

You can also use the `Advanced > Cloud Config Templates` feature to create a pre-defined cloud-init configuration template for the VM.

:::note

The network configuration of a virtual machine running an Ubuntu release later than 16.04 is likely managed by `netplan` by default. Please use the following `network` settings as reference for DHCP configuration to prevent IP address conflicts when restoring a virtual machine from a snapshot or backup.

```YAML
network:
  ethernets:
    enp1s0:
      dhcp4: true
      dhcp6: true
      dhcp-identifier: mac
  version: 2
```

If dhcp-identifier: mac is not specified, the restored virtual machine will receive the same IP address from the DHCP server. This happens because netplan defaults to using the machine ID as the DHCP client identifier. As a result, the restored virtual machine will receive the same IP address from the DHCP server and lead to IP address conflicts.

:::

#### Installing the QEMU guest agent
The QEMU guest agent is a daemon that runs on the virtual machine instance and passes information to the host about the VM, users, file systems, and secondary networks.

`Install guest agent` checkbox is enabled by default when a new VM is created.

![](/img/v1.2/vm/qga.png)

:::note

If your OS is openSUSE and the version is less than 15.3, please replace `qemu-guest-agent.service` with `qemu-ga.service`.

:::

### TPM Device

_Available as of v1.2.0_

[Trusted Platform Module (TPM)](https://en.wikipedia.org/wiki/Trusted_Platform_Module) is a cryptoprocessor that secures hardware using cryptographic keys.

According to [Windows 11 Requirements](https://learn.microsoft.com/en-us/windows/whats-new/windows-11-requirements), the TPM 2.0 device is a hard requirement of Windows 11.

In the Harvester UI, you can add an emulated TPM 2.0 device to a VM by selecting **Enable TPM** on the **Basics** tab.

:::note

Currently, only non-persistent vTPMs are supported, and their state is erased after each VM shutdown. Therefore, [Bitlocker](https://learn.microsoft.com/en-us/windows/security/information-protection/bitlocker/bitlocker-overview) should not be enabled.

:::

## One-time Boot For ISO Installation

When creating a VM to boot from cd-rom, you can use the **bootOrder** option so that the OS can boot from cd-rom during image installation, and boot from the disk when the installation is complete without unmounting the cd-rom.

The following example describes how to install an ISO image using [openSUSE Leap 15.4](https://get.opensuse.org/leap/15.4/):

1. Click **Images** in the left sidebar and download the openSUSE Leap 15.4 ISO image.
2. Click **Virtual Machines** in the left sidebar, then create a VM. You need to fill up those VM basic configurations.
3. Click the **Volumes** tab, In the **Image** field, select the image downloaded in step 1 and ensure **Type** is `cd-rom`
4. Click **Add Volume** and select an existing **StorageClass**.
5. Drag **Volume** to the top of **Image Volume** as follows. In this way, the **bootOrder** of **Volume** will become `1`.

![one-time-boot-create-vm-bootorder](/img/v1.2/vm/one-time-boot-create-vm-bootorder.png)

6. Click **Create**.
7. Open the VM web-vnc you just created and follow the instructions given by the installer.
8. After the installation is complete, reboot the VM  as instructed by the operating system (you can remove the installation media after booting the system).
9. After the VM reboots, it will automatically boot from the disk volume and start the operating system.

## Network Boot (PXE)

_Available as of v1.10.0_

Virtual machines can boot from the network using the Preboot Execution Environment (PXE). This allows you to install operating systems using existing provisioning infrastructure. For example, a PXE/iPXE server, Cobbler, Foreman, or MAAS.

### Prerequisites

- A [VM network](../networking/harvester-network.md) on which a DHCP server provides PXE boot options and a TFTP or HTTP server that hosts the boot files. Harvester does not provide a PXE server.
- Supported BIOS and UEFI firmware. With UEFI, the server must provide a UEFI boot file. For example, `ipxe.efi`. If Secure Boot is enabled, the boot file must be signed.

:::note

Network boot is not available on the management network because its built-in DHCP server does not provide PXE boot options.

:::

### Enable Network Boot

1. Go to **Virtual Machines**, and then click **Create**.
1. On the **Networks** tab, add a network interface or select an existing one, and then select the VM network that the PXE server is connected to.
1. Select **Enable network boot (PXE)**.

    ![vm-network-boot](/img/v1.10/vm/vm-network-boot.png)

1. Under **Network boot order**, select when the virtual machine attempts to boot from the network.

    - **Before volumes**: The virtual machine attempts to boot from the network first. Use this option if the PXE server decides what the virtual machine boots.
    - **After volumes**: The virtual machine attempts to boot from its volumes first. If a blank volume fails to boot, the virtual machine will fall through to network boot. After the operating system is installed on the volume, the virtual machine will boot from the volume without any further configuration changes.

    ![vm-network-boot-order](/img/v1.10/vm/vm-network-boot-order.png)

1. Configure the remaining settings, and then click **Create**.

When network boot is enabled on multiple interfaces, the interfaces are attempted in the order in which they are listed. The **Boot Order** list on the **Basics** tab of the virtual machine details screen displays network interfaces along with volumes.

You can also enable network boot when creating a virtual machine template. Navigate to **Advanced** and then **Templates**. Virtual machines created from the template will inherit the setting.

Harvester applies the setting by assigning a `bootOrder` to the network interface in the virtual machine spec:

```yaml
spec:
  template:
    spec:
      domain:
        devices:
          disks:
          - name: disk-0
            bootOrder: 1
            disk:
              bus: virtio
          interfaces:
          - name: nic-1
            bootOrder: 2
            bridge: {}
            model: virtio
```

:::info important

- Changing the network boot settings of an existing virtual machine requires a restart.
- A virtual machine that is waiting in the PXE firmware or a boot menu does not respond to ACPI shutdown requests. When you stop the virtual machine, Harvester waits until the termination grace period expires (default: 120 seconds) before forcibly stopping it.
- If a virtual machine has multiple network interfaces, the operating system installer might configure an interface other than the one used for network boot. Use the installer's boot parameters to select the correct interface. For example, `BOOTIF=01-${netX/mac:hexhyp}` in iPXE.

:::
