---
sidebar_position: 13
sidebar_label: Dual-Stack (IPv4-First)
title: "Dual-Stack IPv4-First Networking (Experimental)"
keywords:
- Harvester
- networking
- IPv6
- dual-stack
- IPv4-first
---

<head>
  <link rel="canonical" href="https://docs.harvesterhci.io/v1.10/networking/dual-stack"/>
</head>

_Available as of v1.10.0_

:::note

Dual-stack IPv4-first networking is an *experimental* feature. For information about feature maturity, see [Feature Labels](../getting-started/document-conventions.md#feature-labels).

Do not use dual-stack networking in production environments without thorough evaluation in your target environment. IPv4-only clusters are not affected and remain fully supported.

:::

Harvester v1.10.0 introduces experimental support for **dual-stack IPv4-first** networking. In this mode, a cluster supports both IPv4 and IPv6 addresses at the same time, and IPv4 remains the primary (default) address family. IPv6 is the secondary family and is used only where a component is explicitly configured and verified to use it.

IPv4-first dual-stack is the first step in a staged rollout of IPv6 support. The following modes are **not** supported:

- IPv6-first dual-stack (`IPv6,IPv4`)
- IPv6-only single-stack

## Overview

Dual-stack is opt-in and additive. A cluster is a dual-stack cluster only when you select dual-stack networking during installation. All other clusters, including clusters upgraded from earlier versions, continue to run in IPv4-only mode, and their behavior does not change.

When you enable dual-stack networking:

- RKE2 is configured with IPv4 as the primary address family for pods, services, and cluster DNS.
- IPv6 is enabled at the kernel level and on the management interface of the node.
- Harvester Services (such as `harvester`, `harvester-webhook`, `virt-api`, and `cdi-api`) and the Services of the built-in add-ons use `ipFamilyPolicy: PreferDualStack`, so that they receive both an IPv4 and an IPv6 cluster IP.
- Network-related settings and resources accept an optional IPv6 configuration alongside the existing IPv4 configuration.

Each surface that accepts IPv6 input is listed in the following table.

| Area | What you can configure | Details |
| --- | --- | --- |
| Installation | Dual-stack CIDRs for pods and services, dual-stack cluster DNS, and IPv4,IPv6 network type on each node | [Install a Dual-Stack Cluster](#install-a-dual-stack-cluster) |
| Storage, VM migration, and RWX networks | `rangeV6`, `rangeV6Start`, and `rangeV6End` in the `storage-network`, `vm-migration-network`, and `rwx-network` settings | [Dual-Stack Storage, VM Migration, and RWX Networks](#dual-stack-storage-vm-migration-and-rwx-networks) |
| Host networks (`HostNetworkConfig`) | `ipFamily` (`ipv4`, `ipv6`, `dual-ipv4-ipv6`), `hostMultiFamilyIPs` (IPv4 and IPv6 CIDRs) for static or DHCP VLAN sub-interfaces, and dual-stack underlay selection | [HostNetwork Configuration and Underlay Selection](./hostnetworkconfig.md) |
| NTP servers | IPv6 addresses in the `ntp-servers` setting | [`ntp-servers`](../advanced/settings.md#ntp-servers) |
| VM networks (bridge binding) | IPv6 addresses in the guest from an external DHCPv6 server, or static IPv6 addresses through cloud-init network data | [VM Networks](#vm-networks) |
| Kube-OVN overlay networks | IPv6 overlay subnets for VMs, and IPv4 or IPv6 underlay connectivity | [Kube-OVN Overlay Networks](#kube-ovn-overlay-networks) |

## Install a Dual-Stack Cluster

You must select dual-stack networking when you install each node. The IP family of a cluster is determined at installation time (it is baked into the RKE2 configuration, etcd peer URLs, and the virtual IP configuration), so you cannot convert an existing IPv4-only cluster to dual-stack.

### Prerequisites

- The management network must provide IPv6 connectivity to every node through router advertisements (SLAAC) or DHCPv6, in addition to IPv4. The installer checks for a non-link-local IPv6 address on the management interface (waiting for up to 15 seconds) and does not continue if one is not found.
- The installer prompts you to choose the network type when you create a cluster and when you join a node to a cluster. Choose the same network type for all nodes.
- The pod CIDR, service CIDR, and cluster DNS IPs must use the IPv4-first order. For example, `10.52.0.0/16,fd52::/56`.

### Installer Console

On the management network configuration screen, select **IPv4,IPv6 (dual-stack, IPv4-first)** for the **Network type** field. The installer displays a warning that dual-stack networking is experimental. Press **Enter** again to confirm.

When you choose dual-stack, the installer pre-fills the cluster network fields with the following values:

| Field | IPv4-only default | Dual-stack default |
| --- | --- | --- |
| Pod CIDR | `10.52.0.0/16` | `10.52.0.0/16,fd52::/56` |
| Service CIDR | `10.53.0.0/16` | `10.53.0.0/16,fd53::/112` |
| Cluster DNS IP | `10.53.0.10` | `10.53.0.10,fd53::a` |

The installer validates the following:

- In dual-stack mode, the pod CIDR, service CIDR, and cluster DNS fields must each contain an IPv4 value followed by an IPv6 value, separated by a comma. IPv6-first or IPv6-only values are rejected.
- In IPv4-only mode, only a single IPv4 value is accepted.
- The pod CIDR and the service CIDR must not overlap.
- Each cluster DNS IP must be within the service CIDR of the same address family.

For more information about the console, see [ISO Installation](../install/iso-install.md).

### Configuration File

For automatic installations, set [`install.ip_families`](../install/harvester-configuration.md#installip_families) and the dual-stack CIDR values in the Harvester configuration file:

```yaml
install:
  ip_families:
    - IPv4
    - IPv6
  cluster_pod_cidr: 10.52.0.0/16,fd52::/56
  cluster_service_cidr: 10.53.0.0/16,fd53::/112
  cluster_dns: 10.53.0.10,fd53::a
```

### Management Interface Addressing

In dual-stack mode, the installer configures the management interface with `[ipv6] method=auto`, so the IPv6 address is always assigned dynamically using SLAAC or DHCPv6, even when the IPv4 method is **static**. You can still configure the IPv4 address statically. Static IPv6 configuration of the management interface is not supported.

## Dual-Stack Storage, VM Migration, and RWX Networks

_Available as of v1.10.0_

The [`storage-network`](../advanced/settings.md#storage-network), [`vm-migration-network`](../advanced/settings.md#vm-migration-network), and [`rwx-network`](../advanced/settings.md#rwx-network) settings share the same network configuration. On a dual-stack cluster, you can add an IPv6 range to any of them in addition to the IPv4 range. Harvester then creates the Multus `NetworkAttachmentDefinition` with both ranges in the Whereabouts `ipRanges` list, and Whereabouts allocates addresses from both ranges.

### Fields

The following optional fields are available in the setting value. For `rwx-network`, add them to the `network` object (dedicated mode).

| Field | Description |
| --- | --- |
| `rangeV6` | IPv6 CIDR of the network, such as `fd00::/120`. The value must be a subnet CIDR, not a host address. |
| `rangeV6Start` | First address of the contiguous window within `rangeV6` that can be allocated. Required when `rangeV6` is set. |
| `rangeV6End` | Last address of the window. Required when `rangeV6` is set. It must not be before `rangeV6Start`. |

### Rules

- `range` (IPv4) is required when `rangeV6` is set. IPv6-only configurations are rejected.
- `rangeV6` is accepted only on dual-stack clusters. The webhook identifies a dual-stack cluster by checking that a Ready node has an IPv6 internal IP address. On IPv4-only clusters, the webhook rejects the setting.
- `rangeV6Start` and `rangeV6End` must be within `rangeV6`. The `exclude` field applies to the IPv4 range only.
- The IPv4 range must meet the same requirements as on an IPv4-only cluster (see the prerequisites of the [storage network](../advanced/storagenetwork.md#prerequisites), [VM migration network](../advanced/vm-migration-network.md#prerequisites), and [RWX network](../advanced/rwxnetwork.md#prerequisites)). The webhook checks the minimum number of required IP addresses against the combined count of the usable IPv4 addresses and the addresses in the IPv6 window.
- The overlap check between the three networks also compares the IPv6 windows. Windows that overlap are rejected.
- Whereabouts names the IP pool objects for IPv6 ranges by replacing the `:` characters of the network address with `-`, followed by `-` and the prefix length (for example, `fd00::/120` results in the pool `fd00---120`). This follows the [Whereabouts normalization](https://github.com/k8snetworkplumbingwg/whereabouts/blob/master/pkg/storage/kubernetes/ipam.go#L124-L134).
- Configuring an IPv6 range for the storage network does not make Longhorn dual-stack. See [Components That Remain Single-Stack](#components-that-remain-single-stack).

### Examples

Storage network:

```yaml
apiVersion: harvesterhci.io/v1beta1
kind: Setting
metadata:
  name: storage-network
value: '{"vlan":100,"clusterNetwork":"mgmt","range":"192.168.100.0/24","rangeV6":"fd00::/120","rangeV6Start":"fd00::10","rangeV6End":"fd00::50"}'
```

VM migration network:

```yaml
apiVersion: harvesterhci.io/v1beta1
kind: Setting
metadata:
  name: vm-migration-network
value: '{"vlan":101,"clusterNetwork":"mgmt","range":"192.168.101.0/24","rangeV6":"fd01::/120","rangeV6Start":"fd01::10","rangeV6End":"fd01::50"}'
```

RWX network (dedicated mode):

```yaml
apiVersion: harvesterhci.io/v1beta1
kind: Setting
metadata:
  name: rwx-network
value: '{"share-storage-network":false,"network":{"vlan":102,"clusterNetwork":"mgmt","range":"192.168.102.0/24","rangeV6":"fd02::/120","rangeV6Start":"fd02::10","rangeV6End":"fd02::50"}}'
```

### Verify the Configuration

Check that the `NetworkAttachmentDefinition` contains both ranges, and that Whereabouts created an IP pool for each range. The NAD name prefix is `storagenetwork` for the storage network.

```bash
kubectl -n harvester-system get network-attachment-definitions -o name | grep storagenetwork
kubectl -n harvester-system get network-attachment-definitions <nad-name> -o jsonpath='{.spec.config}{"\n"}'
kubectl -n kube-system get ippools.whereabouts.cni.cncf.io
```

Example output (shortened):

```
{"type":"bridge","bridge":"mgmt-br","vlan":100,"ipam":{"type":"whereabouts","ipRanges":[{"range":"192.168.100.0/24"},{"range":"fd00::/120","range_start":"fd00::10","range_end":"fd00::50"}]}}

NAME               AGE
192.168.100.0-24   26m
fd00---120         26m
```

## Verify a Dual-Stack Cluster

Check that each node has both an IPv4 and an IPv6 internal IP:

```bash
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}: {.status.addresses}{"\n"}{end}'
```

Check the IP family policy of the Services:

```bash
kubectl get svc -A -o custom-columns="NAME:.metadata.name,FAMILY-POLICY:.spec.ipFamilyPolicy,FAMILIES:.spec.ipFamilies"
```

Harvester-owned Services show `PreferDualStack` and `[IPv4 IPv6]`. On an IPv4-only cluster, the same Services show `SingleStack` and `[IPv4]`.

## Configure IPv6 on a VM That Uses the Management Network

On a dual-stack cluster, a VM that is attached to the management network (`masquerade` binding) is assigned both an IPv4 and an IPv6 pod IP, and `status.interfaces` of the VirtualMachineInstance lists both addresses. In the guest, however, the two families behave differently:

- **IPv4**: The virtual DHCP server of KubeVirt provides the address and the default gateway, so networking works without extra configuration.
- **IPv6**: The address and the default route are not configured automatically in the guest. Without them, the guest cannot reach addresses outside the masquerade subnet or reply to inbound IPv6 traffic.

This is a [known KubeVirt limitation](https://kubevirt.io/user-guide/network/interfaces_and_networks/#masquerade-ipv4-and-ipv6-dual-stack-support) that affects every network that assigns IPv6 addresses to VMs through the masquerade binding (see [kubevirt/kubevirt#19193](https://github.com/kubevirt/kubevirt/issues/19193)). Harvester does not change this behavior.

To work around the limitation, inject a static IPv6 address and a default route into the guest through cloud-init when you create the VM. You do not need to log in to the VM and configure the interface manually.

The following [cloud configuration](../advanced/cloudinitcrd.md) was tested with an Ubuntu guest that uses Netplan. The interface name (`enp1s0`) depends on the guest operating system and the VM hardware, so adjust it to match your VM. The address `fd10:0:2::2/120` and the gateway `fd10:0:2::1` belong to the default IPv6 subnet of the KubeVirt masquerade binding.

```yaml
#cloud-config
write_files:
  - path: /etc/netplan/99-dualstack.yaml
    permissions: '0600'
    content: |
      network:
        version: 2
        ethernets:
          enp1s0:
            dhcp4: true
            addresses:
              - fd10:0:2::2/120
            routes:
              - to: default
                via: fd10:0:2::1
                metric: 50
                on-link: true

runcmd:
  - netplan apply
```

After the VM starts, check that the VirtualMachineInstance reports both addresses:

```bash
kubectl get vmi <vm-name> -n <namespace> -o jsonpath='{.status.interfaces[0].ipAddresses}'
```

Example output:

```
["10.52.0.99","fd52::63"]
```

:::note

For guest operating systems that do not use Netplan, configure the same address and default route with the network configuration tool of the guest. Because the behavior depends on the guest OS, Harvester does not enforce or validate the IPv6 configuration inside the guest.

:::

## IPv6 on VM Networks and Kube-OVN Overlay Networks

### VM Networks

VMs that are attached to VM networks (bridge binding) work as expected on a dual-stack cluster, and the guest operating system receives both an IPv4 and an IPv6 address. Harvester does not assign or manage IPv6 addresses on these networks, so the IPv6 address must come from one of the following sources:

- **DHCP mode**: An external DHCPv6 server on the VM network.
- **Static mode**: A static IPv6 address that you provide through the cloud-init network data of the VM.

### Kube-OVN Overlay Networks

VMs that are attached to [Kube-OVN](../advanced/addons/kubeovn-operator.md) overlay networks can use IPv6 subnets.

- **IPv6 overlay subnets**: VM connectivity on IPv6 overlay subnets does not depend on dual-stack support of the cluster. To allow VMs to obtain an IPv6 address, set `enableIPv6RA: true` on the IPv6 subnet.
- **IPv6 underlay**: Dual-stack support enables IPv6 underlay connectivity for Kube-OVN networks. For information about selecting a dual-stack underlay, see [HostNetwork Configuration and Underlay Selection](./hostnetworkconfig.md).
- **Underlay transit**: VM workloads on both IPv4 and IPv6 overlay subnets can transit over either an IPv4 or an IPv6 underlay.

:::note

Basic VM connectivity on IPv6 overlay subnets is supported. Advanced Kube-OVN features that use IPv6 (for example, VPC NAT gateways, VPC egress gateways, EIPs, VPC peering, and BGP) are still experimental.

:::

## Upgrades

- Clusters that were installed in IPv4-only mode remain IPv4-only after the upgrade. Dual-stack is not enabled automatically.
- Harvester v1.9.x installers enabled IPv6 at the kernel level on all hosts in preparation for dual-stack support. When you upgrade from v1.9.x to v1.10, the upgrade reads `install.ipfamilies` from the node's `harvester.config`. If IPv6 is not listed (or the setting is absent, as on every cluster installed before dual-stack was selectable), the upgrade writes an override that keeps the IPv6 kernel settings disabled, so IPv6 stays enabled only on nodes that were installed in dual-stack mode. If `harvester.config` cannot be read, the existing IPv6 settings are left unchanged.
- Existing settings and resources are unchanged. The IPv6 fields (such as `rangeV6` and `ipFamily`) are optional, and are accepted only on dual-stack clusters.
- In-place migration of an IPv4-only cluster to dual-stack is not supported.

  :::warning

  Do not change the IP family configuration of an existing cluster (for example, the `ipFamily` of existing resources, the IP families, or the cluster CIDRs), because this can break the system. To run a dual-stack cluster, you must configure dual-stack mode during the initial installation and ensure that all nodes share the same configuration.

  :::

## Limitations

The following limitations apply to dual-stack networking in Harvester v1.10.0.

### Components That Remain Single-Stack

- **Kubernetes `kubernetes` Service**: This Service is always single-stack. Kubernetes does not support dual-stack for this Service.
- **Rancher Manager Services**: The Services that belong to the Rancher management plane (`rancher`, `rancher-internal`, `rancher-webhook`, `capi-webhook-service`, `gitjob`, `monitoring-fleet-controller`, `monitoring-gitjob`, and `imperative-api-extension`) are `SingleStack` with the IPv4 family, so Rancher works in single-stack mode on a dual-stack cluster. The Rancher chart does not expose an `ipFamily` configuration as of Harvester v1.10 (see [harvester/harvester#11614](https://github.com/harvester/harvester/issues/11614)).
- **Longhorn**: Longhorn works in single-stack mode with the primary (IPv4) family. The Longhorn Services (`longhorn-backend`, `longhorn-frontend`, `longhorn-admission-webhook`, and `longhorn-recovery-backend`) are `SingleStack`. Configuring an IPv6 range on the storage network does not change this. For more information, see [harvester/harvester#11628](https://github.com/harvester/harvester/issues/11628).
- **Guest clusters that need the network filesystem**: Because of the Longhorn limitation, guest Kubernetes clusters that need the network filesystem (RWX volumes through `networkfs-manager`) are not supported on dual-stack clusters. See [harvester/harvester#11473](https://github.com/harvester/harvester/issues/11473).

### Features Without Dual-Stack Support

The following features do not support dual-stack in v1.10. Use them in IPv4-only mode.

| Feature | Status | Tracking |
| --- | --- | --- |
| Load balancers | Planned for v1.11 | [harvester/harvester#10767](https://github.com/harvester/harvester/issues/10767) |
| Harvester UI (IPv6 display and input) | Planned for v1.11 (partial UI support is not available in v1.10). Use `kubectl` or YAML to configure IPv6 fields. | [harvester/harvester#10770](https://github.com/harvester/harvester/issues/10770) |
| RWX network filesystem for guest clusters (`networkfs-manager`) | Blocked by the RWX resiliency work and by Longhorn dual-stack support | [harvester/harvester#11473](https://github.com/harvester/harvester/issues/11473) |
| Managed DHCP (`harvester-vm-dhcp-controller`) | Planned for a future release | [harvester/harvester#10768](https://github.com/harvester/harvester/issues/10768) |
| Rancher node driver (guest cluster provisioning) | Planned for a future release | [harvester/harvester#10758](https://github.com/harvester/harvester/issues/10758) |
| Dual-stack Rancher Manager Services | Blocked by upstream Rancher; planned once available | [harvester/harvester#11614](https://github.com/harvester/harvester/issues/11614) |
| Dual-stack Longhorn Services | Blocked by upstream Longhorn | [harvester/harvester#11628](https://github.com/harvester/harvester/issues/11628) |
| Dual-stack Fleet Services | Blocked by upstream Fleet | [harvester/harvester#12030](https://github.com/harvester/harvester/issues/12030) |
| Experimental add-ons | Planned for a future release | [harvester/harvester#12043](https://github.com/harvester/harvester/issues/12043) |

IPv6-first and IPv6-only modes are also not supported. The IP family order is always IPv4-first.

### Other Limitations

- **Dynamic IPv6 addressing only**: Static IPv6 configuration is not supported for the management interface of a node. In dual-stack mode, the IPv6 address is always assigned dynamically using SLAAC or DHCPv6, even when the IPv4 method is **static**. Only the IPv4 address can be configured statically. For more information, see [Management Interface Addressing](#management-interface-addressing).
- **Host IP inconsistency message**: The host list displays the message "Host IP is inconsistent" for every node on a dual-stack cluster, even though the IPv4 address of the node has not changed. This is a known UI limitation in v1.10. For more information, see [Host IP Inconsistency Message on Dual-Stack Clusters](../host/host.md#host-ip-inconsistency-message-on-dual-stack-clusters).
- **Masquerade binding on the management network**: The KubeVirt masquerade binding supports dual-stack, but unlike IPv4, the IPv6 address and default route are not configured automatically in the guest. You must configure them through cloud-init. For more information, see [Configure IPv6 on a VM That Uses the Management Network](#configure-ipv6-on-a-vm-that-uses-the-management-network).
- **IPv6 on VM networks (bridge binding)**: Harvester does not assign or manage IPv6 addresses on VM networks. The IPv6 address must come from an external DHCPv6 server or from static cloud-init network data. For more information, see [VM Networks](#vm-networks).
- **Advanced Kube-OVN features over IPv6**: Advanced Kube-OVN features that use IPv6 are experimental. For more information, see [Kube-OVN Overlay Networks](#kube-ovn-overlay-networks).
- **Guest OS configuration**: Harvester does not configure IPv6 inside the guest operating system. Ensure that the guest is configured to request or accept IPv6 addresses.
