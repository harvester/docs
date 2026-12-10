---
id: index
sidebar_position: 2
sidebar_label: ISO Installation
title: "ISO Installation"
keywords:
  - Harvester
  - harvester
  - Rancher
  - rancher
  - ISO Installation
description: To get the Harvester ISO, download it from the Github releases. During the installation you can either choose to form a new cluster, or join the node to an existing cluster.
---

<head>
  <link rel="canonical" href="https://docs.harvesterhci.io/v1.10/install/index"/>
</head>

Harvester ships as a bootable appliance image, you can install it directly on a bare metal server with the ISO image. To get the ISO image, download **💿 harvester-v1.x.x-amd64.iso** from the [Harvester releases](https://github.com/harvester/harvester/releases) page.

:::info important
Support for legacy BIOS booting was deprecated in v1.7.0 and will be removed in a later release. Existing Harvester clusters that use this boot mode will continue to function, but upgrading to later versions may require re-installation in UEFI mode. Starting with Harvester v1.8.0, the installer ISO will not boot on legacy BIOS systems in order to ensure that UEFI is used for all new deployments.
:::

During the installation, you can either choose to **create a new Harvester cluster** or **join the node to an existing Harvester cluster**.

The following [video](https://youtu.be/X0VIGZ_lExQ) shows a quick overview of an ISO installation.

<div class="text-center">
<iframe width="800" height="400" src="https://www.youtube.com/embed/X0VIGZ_lExQ" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

## Installation Steps

1. Mount the Harvester ISO file and boot the server by selecting the `Harvester Installer` option.

   ![iso-install.png](/img/v1.2/install/iso-install.png)

   The installer automatically checks the hardware and displays warning messages if the minimum requirements are not met. The **Hardware Checks** screen is not displayed if all checks are passed.

   ![hardware-checks.png](/img/v1.3/install/hardware-checks.png)

1. Use the arrow keys to choose an installation mode. By default, the first node will be the management node of the cluster.

	![choose-installation-mode.png](/img/v1.2/install/choose-installation-mode.png)

	- `Create a new Harvester cluster`: creates an entirely new Harvester cluster.

	- `Join an existing Harvester cluster`: joins an existing Harvester cluster. You need the VIP and cluster token of the cluster you want to join.

	- `Install Harvester binaries only`: If you choose this option, additional setup is required after the first bootup.

	When there are three nodes, the two additional nodes are automatically promoted to management nodes to form a High Availability (HA) cluster. To spread management nodes across zones, apply the `topology.kubernetes.io/zone` label to the nodes (for example, using [os.labels](./harvester-configuration.md#oslabels) in the [Harvester configuration](./harvester-configuration.md)). In this scenario, at least three distinct zones are required, and the witness node must be assigned to its own zone. For more information, see [Witness Nodes and Topology Zones](../advanced/witness.md#witness-nodes-and-topology-zones).

1. Choose a role for the node. You are required to perform this step if you selected the installation mode `Join an existing Harvester cluster`.

	![choose-node-role.png](/img/v1.3/install/select-role.png)

	- `Default Role`: Allows a node to function as a management node or a worker node. This role does not have any specific privileges or restrictions.
	- `Management Role`: Allows a node to be prioritized when Harvester promotes nodes to management nodes.
	- `Witness Role`: Restricts a node to acting as a witness node (functioning only as an etcd node) in a specific cluster. If you use zone labels, the witness node must be assigned its own zone label; otherwise, promotion will not start for the second management node or the witness node. For more information, see [Witness Nodes and Topology Zones](../advanced/witness.md#witness-nodes-and-topology-zones).
	- `Worker Role`: Restricts a node to being a worker node (never promoted to management node) in a specific cluster.

1. Configure and confirm a `Password` to access the node. The default SSH user is `rancher`.

	![config-password.png](/img/v1.2/install/config-password.png)

1. Choose the installation disk and configure the Longhorn default disk.

   ![Installation disk selection with Create default disk selected and the Data disk field visible](/img/v1.10/install/create-longhorn-default-disk.png)

   - **Installation disk**: The disk on which to install Harvester.
   - **Longhorn default disk**: Select **Create default disk** (the default) to preserve the existing installation profile, or **Skip default disk** to configure storage after installation.
   - **Data disk**: The disk on which to store VM data when you create a Longhorn default disk. Choosing a separate disk is recommended. This field is hidden for witness nodes and when you select **Skip default disk**.
   - **Persistent size**: When you use the same disk for the OS and VM data, this field sets the size of the partition for system packages and container images. The default and minimum are 150 GiB. You can specify a size such as `200Gi` or `153600Mi`.

   ### Longhorn default disk

   :::important

   For a fresh single-disk installation:

   - **Skip default disk**: **180 GiB** minimum.
   - **Create default disk** (default): **250 GiB** minimum.

   :::

   Skipping the Longhorn default disk is a fresh-install-only option. It does not remove Longhorn workloads or CRDs. Configure suitable storage before enabling features that require it. For more information, see [Third-Party Storage Support](../advanced/csidriver.md).

   | Installation profile | Disk layout |
   | --- | --- |
   | **Create default disk** (default) | Harvester creates `HARV_LH_DEFAULT` on the installation disk, or formats the selected **Data disk**, for Longhorn storage. A single-disk installation requires at least 250 GiB. |
   | **Skip default disk** | Harvester does not create or mount `HARV_LH_DEFAULT`, and does not use or format a **Data disk**. The remaining capacity on the installation disk is assigned to `COS_PERSISTENT`, which has a 150 GiB minimum. This profile requires at least 180 GiB. |

   ![Installation disk selection with Skip default disk selected and the Data disk field hidden](/img/v1.10/install/skip-longhorn-default-disk.png)

1. Configure the `HostName` of the node.

   ![config-hostname.png](/img/v1.2/install/config-hostname.png)

1. Configure network interface(s) for the management network. By default, Harvester creates a [bonded NIC](./requirements.md#hardware-requirements) named `mgmt-bo` for the [built-in management cluster network](../networking/clusternetwork.md#built-in-cluster-network), and the IP address can be configured via DHCP or statically assigned.

   ![config-network.png](/img/v1.2/install/config-network.png)

	:::note

	Physical switches connected to `bonded NIC` must be configured strictly as trunk ports. These ports must accept tagged traffic and send traffic tagged with the VLAN ID used by the VM network.

	It is not possible to change the node IP throughout the lifecycle of a Harvester cluster. If using DHCP, you must ensure the DHCP server always offers the same IP for the same node. If the node IP is changed, the related node cannot join the cluster and might even break the cluster.

	In addition, you are required to add the *routers* option (`option routers`) when configuring the DHCP server. This option is used to add the default route on the Harvester host. Without the default route, the node will fail to start.
	For example:
	```
	Linux~ # ip route
	default via 192.168.122.1 dev mgmt-br proto dhcp
	```
	For more information, see [DHCP Server Configuration](./pxe-boot-install.md#dhcp-server-configuration).

	The default MTU value of the bonded NIC is `1500`. If you require a different MTU value, configure the [`install.management_interface`](./harvester-configuration.md#installmanagement_interface) setting in a Harvester configuration file per following step.
	:::

	:::note

	**Dual-stack (experimental)**: Use the **Network type** field to choose between **IPv4 only** (default) and **IPv4,IPv6 (dual-stack, IPv4-first)**. The network must provide IPv6 addresses through SLAAC or DHCPv6. The IPv6 address of the management interface is always assigned dynamically, even when you use a static IPv4 address. When you choose dual-stack, the installer displays a warning; press **Enter** again to confirm. You must choose the same network type on all nodes in the cluster. On the final confirmation screen, a dual-stack installation lists `ip_families` with the values `IPv4` and `IPv6`, together with the dual-stack `cluster_dns`, `cluster_pod_cidr`, and `cluster_service_cidr` values. For more information, see [Dual-Stack IPv4-First Networking](../networking/dual-stack.md).

	:::

	![Network type field with the IPv4,IPv6 (dual-stack, IPv4-first) option selected](/img/v1.10/install/dual-stack-network-type.png)

	![Experimental warning that is displayed when dual-stack networking is selected](/img/v1.10/install/dual-stack-experimental-warning.png)

1. (Optional) Configure the CIDRs for the cluster pods and services.

    If you want to use the default values, leave the fields blank.

    ![config-cluster-cidrs.png](/img/v1.5/install/config-cluster-cidrs.png)

    :::info important

    The CIDR values must not overlap and must be within the private IP address range of 10.0.0.0/8, 172.16.0.0/12, or 192.168.0.0/16.

    The DNS service IP must be within the range defined by the **Service CIDR** field.

    :::

    Example of a valid CIDR configuration:

    - **Pod CIDR**: 172.16.0.0/16
    - **Service CIDR**: 172.22.0.0/16
    - **Cluster DNS IP**: 172.22.0.10

    If you selected the dual-stack network type, the fields are pre-filled with IPv4,IPv6 values (`10.52.0.0/16,fd52::/56`, `10.53.0.0/16,fd53::/112`, and `10.53.0.10,fd53::a`). Enter an IPv4 value followed by an IPv6 value, separated by a comma. IPv6-first values are rejected.

    ![Cluster network fields pre-filled with dual-stack values](/img/v1.10/install/dual-stack-cluster-network.png)

1. (Optional) Configure the `DNS Servers`. Use commas as a delimiter to add more DNS servers. Leave it blank to use the default DNS server.

	![config-dns-server.png](/img/v1.2/install/config-dns-server.png)

1. Configure the virtual IP (VIP) by selecting a `VIP Mode`. This VIP is used to access the cluster or for other nodes to join the cluster.

	:::note
	For DHCP setup with static MAC-to-IP address mappings configured, enter the MAC address in the provided field to fetch the unique persistent virtual IP (VIP). Otherwise, leave it blank.
	:::

	![config-virtual-ip.png](/img/v1.5/install/config-virtual-ip.png)

1. Configure the `Cluster token`. This token is used for adding other nodes to the cluster.

	![config-cluster-token.png](/img/v1.2/install/config-cluster-token.png)

1. Configure `NTP servers` to make sure all nodes' times are synchronized. This defaults to `0.suse.pool.ntp.org`. Use commas as a delimiter to add more NTP servers.

	![config-ntp-server.png](/img/v1.2/install/config-ntp-server.png)

	:::note
	Using multiple NTP servers provides redundancy, better accuracy, fault tolerance, and improved performance. It ensures that time synchronization continues even if one server fails or gives incorrect data, and it helps distribute the load across different servers.
	:::

1. (Optional) If you need to use an HTTP proxy to access the outside world, enter the `Proxy address`. Otherwise, leave this blank.

	![config-proxy.png](/img/v1.2/install/config-proxy.png)

1. (Optional) You can choose to import SSH keys by providing `HTTP URL`. For example, your GitHub public keys `https://github.com/<username>.keys` can be used. Once the key is configured, you have an option to configure whether password auth SSH access is enabled or not.

	![import-ssh-keys.png](/img/v1.8/install/import-ssh-keys.png)
	![enable-pass-access.png](/img/v1.8/install/enable-pass-access.png)

1. (Optional) If you need to customize the host with a [Harvester configuration](./harvester-configuration.md) file, enter the `HTTP URL` here.

	![remote-config.png](/img/v1.2/install/remote-config.png)

1. Review and confirm your installation options. After confirming the installation options, Harvester will be installed to your host. The installation may take a few minutes to be complete.

	![confirm-install.png](/img/v1.2/install/confirm-install.png)

1. Once the installation is complete, your node restarts. After the restart, the Harvester console displays the management URL and status. The default URL of the web interface is `https://your-virtual-ip`. You can use `F12` to switch from the Harvester console to the Shell and type `exit` to go back to the Harvester console.

	:::note
	Choosing `Install Harvester binaries only` on the first page requires additional setup after the first bootup.
	:::

   ![iso-installed.png](/img/v1.2/install/iso-installed.png)

1. You will be prompted to set the password for the default `admin` user when logging in for the first time.

   ![first-login.png](/img/v1.2/install/first-time-login.png)

<!-- :::note
In some cases, if you are using an older VGA connector, you may encounter an `panic: invalid dimensions` error with ISO installation. See issue [#2937](https://github.com/harvester/harvester/issues/2937#issuecomment-1278545927) for a workaround.
::: -->

## Known Issue

### Installer may crash when using an older graphics card/monitor

In some cases, if you are using an older graphics card/monitor, you may encounter a `panic: invalid dimensions` error during ISO installation.

![invalid-dimensions.png](/img/v1.2/install/invalid-dimensions.png)

We are working on this known issue and planning a fix for a future release. You can try to use another GRUB entry to force it to use the resolution of `1024x768` when booting up.

![force-resolution.png](/img/v1.2/install/force-resolution.png)

If you are using a version earlier than v1.1.1, please try the following workaround:

1. Boot up with the ISO, and press `E` to edit the first menu entry:

   ![grub-menu.png](/img/v1.2/install/grub-menu.png)

1. Append `vga=792` to the line started with `$linux`:

   ![edit-menu-entry.png](/img/v1.2/install/edit-menu-entry.png)

1. Press `Ctrl+X` or `F10` to boot up.
