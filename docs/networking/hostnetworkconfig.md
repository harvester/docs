---
sidebar_position: 10
sidebar_label: HostNetwork Configuration and Underlay Selection
title: "HostNetwork Configuration and Underlay Selection"
keywords:
- Harvester
- networking
- KubeOVN
- hostnetworkconfig
- vlan sub-interface
- underlay
- dual-stack
- ipv6
---

<head>
  <link rel="canonical" href="https://docs.harvesterhci.io/v1.10/networking/hostnetworkconfig.md"/>
</head>

## Host Network Configuration

### Harvester VLAN & Layer 3 Extension

Harvester supports VLAN sub-interfaces on cluster networks, enabling static or DHCP IP assignments directly to cluster nodes across **IPv4**, **IPv6**, and **dual-stack (`dual-ipv4-ipv6`)** address families. This unlocks dedicated Layer 3 paths to external infrastructure, facilitating:

- **Optimized Storage**: High-speed, low-latency access to external storage arrays (such as iSCSI and NFS) over dedicated IPv4 or IPv6 subnets.
- **Traffic Segregation**: Hardware-level isolation for sensitive application or tenant data across dedicated VLANs and address families.
- **Network Fabric Integration**: Direct peering with existing physical routers and switches using IPv4, IPv6, or dual-stack addressing.

### KubeOVN Underlay Support

You can designate a VLAN sub-interface managed by a `HostNetworkConfig` as the underlay for KubeOVN. Offloading VM inter-node overlay traffic to a dedicated underlay network eliminates contention with the management plane, improving network throughput and cluster isolation.

When a dual-stack `HostNetworkConfig` is designated as the underlay, KubeOVN attaches to the sub-interface and uses the node's assigned IPv4 address by default for inter-node VXLAN overlay tunnels. For more details on Kube-OVN networking and dual-stack status, see [Kube-OVN Operator](../advanced/addons/kubeovn-operator.md) and [Dual-Stack Networking](./dual-stack.md).

### Overview

**HostNetworkConfig: Beyond Default Management Networking**

While Harvester can configure a management VLAN during installation if a VLAN ID (VID) is provided, production environments often demand more granular control over the network stack. Relying solely on the management interface can create bottlenecks and security risks.

The `HostNetworkConfig` resource addresses these limitations by managing VLAN sub-interfaces and IP assignments across cluster nodes.

**Why override the defaults?**

- **L3 Routed Storage**: High-performance storage networks often require dedicated routed subnets with static or DHCP addressing, separate from the management plane.
- **Physical Traffic Isolation**: Operators can offload VM and application traffic to secondary physical uplinks and gateways, ensuring management access remains responsive during high load.
- **External Service Integration**: Edge and cloud deployments may require non-management NICs to hold IPv4 or IPv6 addresses for peering with BGP, OSPF, or other external routing services.
- **KubeOVN Underlay Optimization**: By default, KubeOVN uses the management interface for VM overlay traffic. `HostNetworkConfig` allows you to designate a dedicated VLAN as the underlay, eliminating traffic contention and enhancing isolation.
- **Dual-Stack & IPv6 Readiness**: Starting with Harvester v1.10, `HostNetworkConfig` supports IPv4, IPv6, and dual-stack (`dual-ipv4-ipv6`) configurations, serving as the foundation for multi-family underlay networks. Dual-stack networking is an experimental feature in Harvester v1.10; for details on cluster-wide configuration, see [Dual-Stack Networking](./dual-stack.md).

### Prerequisites
Before creating a `HostNetworkConfig`, ensure the following:

- **Target Cluster Network**: The target cluster network (for example, `cn-1` or `mgmt`) is created and in `Ready` state.
- **VlanConfig / NetworkConfig**: A `VlanConfig` exists for the cluster network and covers the intended nodes.
- **Static Mode Preparation**: For static mode, valid CIDR addresses must be prepared for each target node. All static IP addresses configured for a given IP family within a single `HostNetworkConfig` must belong to the same subnet.
- **Underlay Selection**: For underlay selection, the `HostNetworkConfig` must span all nodes in the cluster.
- **Cluster IP Family Policy Alignment**: The Harvester cluster's underlying IP family installation policy determines which IP families can be configured:
    - **Dual-Stack Clusters (`PreferDualStack`)**: Clusters installed with dual-stack support can configure `HostNetworkConfig` resources in IPv4 (`ipv4`), IPv6 (`ipv6`), and dual-stack (`dual-ipv4-ipv6`) modes. For installation steps, see [Install a Dual-Stack Cluster](./dual-stack.md#install-a-dual-stack-cluster).
    - **Single-Stack Clusters (`SingleStack`)**: Clusters installed or upgraded in default single-stack IPv4 mode can only create IPv4 `HostNetworkConfig` resources (`ipv4` or omitted). The admission webhook rejects IPv6 or dual-stack configurations because the host operating system is configured without IPv6 support.

### Configuring Host Networks

You can configure host networks through either the Harvester Web UI or using Kubernetes manifests (`kubectl`).

#### Configuring via the Harvester UI

:::note

The Harvester Web UI currently configures `HostNetworkConfig` resources using the default IPv4 family. To configure IPv6-only or dual-stack (`dual-ipv4-ipv6`) host networks, or to use multi-family static IP mappings, create and apply the `HostNetworkConfig` resource using `kubectl` and YAML manifests as described in [Configuring via Kubernetes Manifests](#configuring-via-kubernetes-manifests). Web UI support for dual-stack `HostNetworkConfig` is tracked in [harvester/harvester#12342](https://github.com/harvester/harvester/issues/12342).

:::

##### Host Network Configuration without Node Selectors

1. On the Harvester UI, go to **Networks > Host Networks**.
1. Click **Create**.

    ![](/img/hnc-1.png)

1. Specify a unique name for the host network.
1. On the **Mode** tab, configure the following settings:
    - **Mode**: Specify how IP addresses are assigned to the host network interface.
      - **DHCP**: Automatically assigns IP addresses from a DHCP server.
      - **Static**: Requires you to manually specify the IP address, subnet mask, and gateway.
    - **Cluster Network**: Select the cluster network to associate with this host network.
    - **VLAN ID**: Specify the VLAN ID for tagged traffic.
1. Click **Create**.

##### Host Network Configuration with Node Selectors

1. On the Harvester UI, go to **Networks > Host Networks**.
1. Click **Create**.

    ![](/img/hnc-2.png)

1. Specify a unique name for the host network.
1. On the **Mode** tab, configure the following settings:
    - **Mode**: Specify how IP addresses are assigned to the host network interface.
      - **DHCP**: Automatically assigns IP addresses from a DHCP server.
      - **Static**: Requires you to manually specify the IP address, subnet mask, and gateway.
    - **Cluster Network**: Select the cluster network to associate with this host network.
    - **VLAN ID**: Specify the VLAN ID for tagged traffic.
1. On the **Node Selector** tab, define rules that match specific labels applied to nodes.
    
    Harvester applies the host network configuration only to nodes targeted by the defined node selector rules.

    ![](/img/hnc-2.png)

1. Click **Create**.

#### Configuring via Kubernetes Manifests

You can create and manage `HostNetworkConfig` resources directly using `kubectl apply -f <hostnetworkconfig>.yaml`.

##### API Specification Fields (`spec`)

| Field | Type | Description |
| :--- | :--- | :--- |
| `clusterNetwork` | string (Required) | Name of the cluster network (for example, `mgmt` or `cn-1`). **Immutable after creation.** |
| `vlanID` | integer (Required) | VLAN ID (1–4094) for tagged traffic. **Immutable after creation.** |
| `mode` | string (Required) | IP assignment mode: `dhcp` or `static`. |
| `ipFamily` | string (Optional) | IP family mode: `ipv4` (default), `ipv6`, or `dual-ipv4-ipv6`. **Immutable after creation.** |
| `underlay` | boolean (Optional) | Whether to designate this host network as the KubeOVN underlay. Defaults to `false`. |
| `nodeSelector` | object (Optional) | Standard Kubernetes `matchLabels` selector. If omitted, applies to all cluster nodes covered by the cluster network. |
| `hostMultiFamilyIPs` | map (Optional) | Structured per-node static IP configuration supporting single or multi-family addressing. Used when `mode: static`. |
| `ips` | map (Optional) | Legacy IPv4-only static IP mapping (`<node-name>: <ipv4-cidr>`). Used when `mode: static` and supported only when `ipFamily: ipv4`. Mutually exclusive with `hostMultiFamilyIPs`. |

##### Manifest Examples

###### 1. Dual-Stack DHCP Mode (`dual-ipv4-ipv6`)

Creates a VLAN sub-interface on the `mgmt` cluster network with VLAN ID `100` and requests both IPv4 and IPv6 addresses via DHCP on all nodes:

```yaml
apiVersion: network.harvesterhci.io/v1beta1
kind: HostNetworkConfig
metadata:
  name: hnc-dhcp-dual
spec:
  clusterNetwork: mgmt
  vlanID: 100
  mode: dhcp
  ipFamily: dual-ipv4-ipv6
  underlay: false
```

###### 2. Dual-Stack Static Mode (`dual-ipv4-ipv6`)

Assigns static IPv4 and IPv6 addresses to each node using the `hostMultiFamilyIPs` mapping:

```yaml
apiVersion: network.harvesterhci.io/v1beta1
kind: HostNetworkConfig
metadata:
  name: hnc-static-dual
spec:
  clusterNetwork: mgmt
  vlanID: 100
  mode: static
  ipFamily: dual-ipv4-ipv6
  underlay: false
  hostMultiFamilyIPs:
    harv-node-1:
      ipv4: 192.168.100.15/24
      ipv6: 2001:db8:cbfe::15/64
    harv-node-2:
      ipv4: 192.168.100.16/24
      ipv6: 2001:db8:cbfe::16/64
```

:::note

In dual-stack static mode:
- Both `ipv4` and `ipv6` fields are required for every target node.
- All nodes must share the same IPv4 subnet and the same IPv6 subnet prefix.
- IP addresses must be unique across all nodes in the `HostNetworkConfig`.

:::

###### 3. IPv6-Only Mode (`ipv6`)

Unlike the primary Kubernetes node network interface (which operates in dual-stack mode across a dual-stack cluster), `HostNetworkConfig` is a multi-instance CRD designed to manage secondary Layer 3 VLAN sub-interfaces. Because `dual-ipv4-ipv6` mode requires paired IPv4 and IPv6 addresses for every node, deploying multiple `HostNetworkConfig` instances across various VLANs or cluster networks can quickly deplete limited IPv4 address pools.

Supporting `ipv6`-only mode (`ipFamily: ipv6`) gives operators significantly greater architectural flexibility: secondary sub-interfaces can be provisioned exclusively with IPv6 addresses (via DHCPv6 or static assignment) without consuming scarce IPv4 address space, provided the underlying host OS supports IPv6.

:::note

Configuring an `ipv6` `HostNetworkConfig` requires the Harvester cluster and underlying host OS to be installed in dual-stack mode (`PreferDualStack`) so that the host OS network stack supports IPv6. For more information, see [Dual-Stack Networking](./dual-stack.md).

:::

- **IPv6 DHCP Mode**:
  ```yaml
  apiVersion: network.harvesterhci.io/v1beta1
  kind: HostNetworkConfig
  metadata:
    name: hnc-dhcp-ipv6
  spec:
    clusterNetwork: mgmt
    vlanID: 100
    mode: dhcp
    ipFamily: ipv6
  ```

- **IPv6 Static Mode**:
  ```yaml
  apiVersion: network.harvesterhci.io/v1beta1
  kind: HostNetworkConfig
  metadata:
    name: hnc-static-ipv6
  spec:
    clusterNetwork: mgmt
    vlanID: 100
    mode: static
    ipFamily: ipv6
    hostMultiFamilyIPs:
      harv-node-1:
        ipv6: 2001:db8:cbfe::15/64
      harv-node-2:
        ipv6: 2001:db8:cbfe::16/64
  ```

###### 4. IPv4-Only Modes (`ipv4`)

- **IPv4 DHCP Mode**:
  ```yaml
  apiVersion: network.harvesterhci.io/v1beta1
  kind: HostNetworkConfig
  metadata:
    name: hnc-dhcp-ipv4
  spec:
    clusterNetwork: cn-1
    vlanID: 2012
    mode: dhcp
    ipFamily: ipv4
  ```

- **IPv4 Static Mode (Structured)**:
  ```yaml
  apiVersion: network.harvesterhci.io/v1beta1
  kind: HostNetworkConfig
  metadata:
    name: hnc-static-ipv4
  spec:
    clusterNetwork: cn-1
    vlanID: 2012
    mode: static
    ipFamily: ipv4
    hostMultiFamilyIPs:
      harv-node-1:
        ipv4: 192.168.100.15/24
      harv-node-2:
        ipv4: 192.168.100.16/24
  ```

###### 5. Node Selector — Targeted Nodes Only

Applies the configuration only to nodes labeled `network-role=storage`:

```yaml
apiVersion: network.harvesterhci.io/v1beta1
kind: HostNetworkConfig
metadata:
  name: hnc-storage-targeted
spec:
  nodeSelector:
    matchLabels:
      network-role: storage
  clusterNetwork: cn-1
  vlanID: 2014
  mode: dhcp
  ipFamily: ipv4
```

Label the desired nodes before or after creating the resource:

```bash
kubectl label node <node-name> network-role=storage
```

When the label is removed from a node (`kubectl label node <node-name> network-role-`), the VLAN sub-interface and bridge VLAN entry are automatically deleted from that node.

### Configuring the Underlay of Harvester Overlay Networking

By default, KubeOVN uses the management interface (`mgmt-br.<vlan>`) as the underlay tunnel interface for inter-node VM traffic. You can designate any `HostNetworkConfig` with a configured VLAN interface as the underlay instead.

#### Why Change the Underlay?

- Separates VM inter-node (VXLAN) traffic from management traffic, reducing contention.
- Allows use of a dedicated physical NIC and VLAN for VM traffic.
- Enforces network best practices in environments where the management plane must be isolated from the data plane.

#### How to Set the Underlay
In the Harvester UI, select the **Underlay** option when creating or editing a host network, or set `underlay: true` in the YAML specification:

![Harvester UI showing the Underlay checkbox enabled in the HostNetworkConfig form](/img/hnc-3.png)

When underlay is enabled:

1. The `hostnetworkconfig` agent updates the `ovn.kubernetes.io/tunnel_interface` annotation on each node to point to the new sub-interface (for example, `cn-1-br.2012` or `mgmt-br.100`).
2. KubeOVN automatically updates the remote VXLAN tunnel endpoints in the OVS bridges on each node to use the new interface's IP addresses.

:::note

When a **dual-stack `HostNetworkConfig` (`dual-ipv4-ipv6`)** is designated as the underlay, KubeOVN uses the node's **IPv4 address** by default for inter-node VXLAN tunnel endpoints.

:::

Example output from a cluster node verifying the OVS tunnel configuration on a dual-stack underlay:

```bash
kubectl exec -it ovs-ovn-f4ldh -n kube-system -- /bin/bash

nobody@harv31:/kube-ovn$ ovs-vsctl show
c8531371-1c77-4389-bbc1-23e962574bf9
    Bridge br-int
        fail_mode: secure
        datapath_type: system
        Port ovn-297aa5-0
            Interface ovn-297aa5-0
                type: vxlan
                options: {csum="true", key=flow, local_ip="192.168.100.50", remote_ip="192.168.100.51"}
        Port ovn0
            Interface ovn0
                type: internal
        Port mirror0
            Interface mirror0
                type: internal
        Port br-int
            Interface br-int
                type: internal
    ovs_version: "3.5.5"
```

#### Reverting to the Default Underlay

Clear the **Underlay** option in the UI or set `underlay: false` in the YAML specification. The agent restores the `ovn.kubernetes.io/tunnel_interface` annotation to the default management interface, and KubeOVN reconfigures the tunnel endpoints accordingly.

### Behavior Reference

#### Atomic Dual-Stack DHCP Assignment

In `dual-ipv4-ipv6` DHCP mode, IP configuration is atomic: both IPv4 (via DHCPv4) and IPv6 (via DHCPv6) leases must be acquired successfully. If either lease acquisition fails (for example, if the DHCPv6 server is unreachable or exhausts its pool), the entire network configuration rolls back and fails. The controller prevents inconsistent "half-configured" states where only one address family is active.

#### DHCP Lease Lifecycle & DUID Management

- **IPv4 DHCP**: Harvester makes a best-effort release of the DHCP lease when the `HostNetworkConfig` resource is deleted.
- **IPv6 DHCP**: The agent provisions a DHCPv6 client that maintains a stable DHCP Unique Identifier (DUID) across the lifecycle of the `HostNetworkConfig`, ensuring consistent lease renewals.

#### Static IP Subnet & Uniqueness Validation

- All node IPs configured within the same `HostNetworkConfig` must belong to the same subnet per address family.
- Static IP addresses must be unique across all nodes within the same resource.
- Under `dual-ipv4-ipv6` static mode, every targeted node must define both an `ipv4` and an `ipv6` address; partial assignment per node is rejected by the admission webhook.

#### Stale IP Cleanup & Trailing Retries

When transitioning or updating IP configurations on an interface, the network controller applies the new target addresses first. If cleaning up legacy or stale addresses encounters transient errors, the resource is marked as `Ready` while the controller continues background cleanup retries until the stale addresses are removed.

#### Adding a New Node to the Cluster

- **DHCP mode**: When a new node joins the cluster, the VLAN sub-interface and DHCP lease are automatically provisioned on that node.
- **Static mode**: The new node is not configured automatically. Add an entry for the new node in the `hostMultiFamilyIPs` (or legacy `ips`) map and reapply the configuration.

#### Reboots
All VLAN sub-interfaces and IP address assignments are automatically restored after a node reboots. DHCP renewal routines resume automatically; static addresses are reapplied as configured.

#### Changing IP Mode and Updating Static IPs

Switching between `dhcp` and `static` (or updating static IP assignments) causes the existing IP addresses on the sub-interface to be replaced with the new addresses.

:::warning

- **In-Place Mode Changes**: Although switching between `dhcp` and `static` is permitted by the API, modifying the `mode` field directly in-place is strongly discouraged (and this mode swap may be denied in a future release). We strongly recommend **deleting and recreating** the `HostNetworkConfig` resource instead. This gives the network controller sufficient time to release existing DHCP leases, clean up old interface configurations, and initialize the new addressing setup cleanly.
- **Avoid Rapid Static IP Changes**: When a `HostNetworkConfig` is in `static` mode, avoid changing node IP addresses in rapid succession. The backend network controller takes time to apply changes, adjust kernel routing, and clean up previous IP addresses on the host. Ensure the previous configuration has fully reconciled before applying further changes.

:::

#### Deleting a `HostNetworkConfig`

Removing the resource triggers the following actions on all affected nodes:
1. The VLAN ID is removed from the bridge and uplink ports.
2. The VLAN sub-interface is deleted.
3. In DHCP mode, active leases are released.

#### Deleting or Updating a VlanConfig

If the underlying `VlanConfig` for a cluster network is deleted or its node selector changes, all associated `HostNetworkConfig` VLAN interfaces are removed from nodes that no longer have an uplink configured.

### Verifying the Configuration

After applying a `HostNetworkConfig`, verify the interface and assigned IP addresses on a node:

```bash
# Check IP address assignment on the VLAN sub-interface
ip addr show mgmt-br.100

# Expected output (Dual-Stack DHCP example):
# 12: mgmt-br.100@mgmt-br: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default
#     link/ether 52:54:00:1a:2b:3c brd ff:ff:ff:ff:ff:ff
#     inet 192.168.100.50/24 brd 192.168.100.255 scope global mgmt-br.100
#        valid_lft forever preferred_lft forever
#     inet6 2001:db8:cbfe::46/128 scope global
#        valid_lft 300sec preferred_lft 300sec
#     inet6 fe80::5054:ff:fe1a:2b3c/64 scope link
#        valid_lft forever preferred_lft forever

# Check bridge VLAN membership
bridge vlan show

# Expected output includes:
# mgmt-bo    1 PVID Egress Untagged
#            100
# mgmt-br    1 PVID Egress Untagged
#            100
```

Check per-node status directly on the Kubernetes resource:

```bash
kubectl get hostnetworkconfig hnc-dhcp-dual -o yaml
```

The `status.nodeStatus` field reports per-node readiness, active IP family, IP assignment mode, and active network addresses:

```yaml
apiVersion: network.harvesterhci.io/v1beta1
kind: HostNetworkConfig
metadata:
  name: hnc-dhcp-dual
spec:
  clusterNetwork: mgmt
  ipFamily: dual-ipv4-ipv6
  mode: dhcp
  vlanID: 100
status:
  nodeStatus:
    harv-node-1:
      conditions:
      - message: ""
        status: "True"
        type: ready
      ipFamily: dual-ipv4-ipv6
      mode: dhcp
      network:
        gatewayIPv4: 192.168.100.1
        ipv4: 192.168.100.50/24
        ipv6: 2001:db8:cbfe::46/128
    harv-node-2:
      conditions:
      - message: ""
        status: "True"
        type: ready
      ipFamily: dual-ipv4-ipv6
      mode: dhcp
      network:
        gatewayIPv4: 192.168.100.1
        ipv4: 192.168.100.51/24
        ipv6: 2001:db8:cbfe::4e/128
```

:::caution

If a node has multiple host interfaces, do not attach them to the same VLAN or subnet. This restriction applies to interfaces configured manually on the host and those configured through `HostNetwork` configurations.

**DHCP Response Misrouting**

VLAN interfaces used in a cluster network are derived from the same underlying bridge and consequently share the same MAC address. This shared MAC address can cause DHCP response misrouting.

When multiple host interfaces from the same cluster network reside on the same VLAN, DHCP responses may be incorrectly associated with an existing interface instead of a newly created one. For example, if `mgmt-br` is connected to the native VLAN and has an active IP address, a DHCP client running on `mgmt-br.1` may fail to acquire a lease. This failure occurs because the DHCP `OFFER` packets are delivered to `mgmt-br` instead of `mgmt-br.1`.

**Ambiguous Routing Behavior**

Additionally, configuring multiple interfaces in the same VLAN and subnet results in ambiguous routing. The Linux kernel typically installs a single connected route for a given subnet. If multiple interfaces are attached to the same VLAN and subnet, the kernel may associate the subnet route with only one of those interfaces, causing traffic to be forwarded through an unintended physical path.

Example: Host networks on cluster networks `cn1` and `cn2` are both attached to VLAN `2017` and assigned the same subnet (`192.168.0.0/24`). Because both interfaces are in the same subnet, the Linux kernel will install the connected route for `192.168.0.0/24` via only one of those interfaces (typically the one configured last). Traffic destined for that subnet may be routed through the wrong interface, leading to unexpected issues.

:::

### Limitations

- **VLAN ID Range**: Only tagged VLANs with a VLAN ID of 1–4094 are supported.
- **Cluster IP Family Alignment**: `HostNetworkConfig` supports `ipv4`, `ipv6`, and `dual-ipv4-ipv6`. However, configuring `ipv6` or `dual-ipv4-ipv6` requires the Harvester cluster to be installed with dual-stack support (`PreferDualStack`). On clusters installed or upgraded in single-stack IPv4 mode, only `ipv4` configurations are allowed. Dual-stack networking is an experimental feature; for cluster-wide requirements and limitations, see [Dual-Stack Networking](./dual-stack.md).
- **Immutable Fields**: The `vlanID`, `clusterNetwork`, and `ipFamily` fields are immutable once created. To alter any of these settings, delete the resource and create a new one.
- **Static IP Overlap Across Resources**: Static IP uniqueness is enforced across nodes within the *same* `HostNetworkConfig`, but the admission webhook does not check for IP subnet overlaps across *different* `HostNetworkConfig` resources. Operators must ensure non-overlapping address allocations across resources.
- **Web UI Scope**: Web UI support currently defaults to IPv4 configurations. IPv6 and dual-stack configurations must be created and managed via `kubectl` and YAML manifests. Full Web UI support for dual-stack `HostNetworkConfig` is tracked in [harvester/harvester#12342](https://github.com/harvester/harvester/issues/12342).
- **IPAM Integration**: IP allocation must be performed via DHCP or manually specified static addresses. Integration with external IPAM systems is not supported.
- **Single Underlay per Cluster**: Only one `HostNetworkConfig` can be designated as the underlay at a time. The webhook rejects any attempt to set a second resource as `underlay: true`.
- **Underlay Node Coverage**: A `HostNetworkConfig` used as the underlay must span all nodes in the cluster. The webhook rejects underlay configurations where the cluster network or `VlanConfig` does not cover all nodes.
- **KubeOVN Tunnel Protocol on Dual-Stack Underlay**: When a dual-stack `HostNetworkConfig` is used as the underlay, KubeOVN uses the node's IPv4 address by default for inter-node VXLAN overlay tunnels.
- **Supported Bridge for Underlay**: Underlay selection is supported only for the default KubeOVN bridge (`br-int`). Custom OVS bridge setups are not supported.
- **Protection for In-Use Underlays**: The webhook rejects updates or deletions of a `HostNetworkConfig` in use as an underlay while VMs are running on overlay networks.
- **Protection for In-Use VlanConfigs**: Modifying or deleting the `VlanConfig` associated with an active underlay is rejected while VM instances (VMIs) are present.
- **DHCP Renewal Failures**: If a DHCP lease renewal fails after an initial successful acquisition, the network controller logs the error but does not re-update the `HostNetworkConfig` status to put the affected node into an unready state (`ready: false`). In this failure scenario, the originally assigned IPv4 address is not flushed from the sub-interface and remains active. For IPv6, address retention depends on the address lifetime (valid/preferred lifetime TTL); the Linux kernel may eventually outdate and expire the address once its lifetime lapses.
- **IPv6 Duplicate Address Detection (DAD)**: When an IPv6 address (static or dynamic) is applied to an interface, the Linux kernel performs Duplicate Address Detection (DAD) in the background. The network controller does not currently monitor or synchronize this DAD check result into the resource status. This handling will be enhanced in a future release.
- **No On-Link Route for DHCPv6 (Harvester v1.10.0)**: In Harvester v1.10.0, an IPv6 or dual-stack `HostNetworkConfig` in `dhcp` mode does not install the on-link IPv6 prefix route (for example, `2001:db8:cbfe::/64`) on the VLAN sub-interface. DHCPv6 leases an address without a prefix length, so the address is applied as `/128`, which creates no connected route. The prefix route normally comes from the Router Advertisement (RA) of the network, but the kernel ignores RAs on this interface because IPv6 forwarding is enabled on the host. As a result, nodes cannot reach each other's `HostNetworkConfig` IPv6 addresses through the VLAN sub-interface, and the traffic follows the management default route instead (for example, `ping -6 -I mgmt-br.100 <peer-address>` returns `Network is unreachable`). Static IPv6 mode and IPv4-only configurations are not affected. The issue is tracked in [harvester/harvester#12732](https://github.com/harvester/harvester/issues/12732) and is fixed in Harvester v1.10.1 ([harvester/network-controller-harvester#496](https://github.com/harvester/network-controller-harvester/pull/496)). Until then, use one of these workarounds:
    - Use `static` mode with a `/64` prefix, so that the kernel creates the on-link route itself.
    - Add the on-link route manually on each node, for example `ip -6 route add 2001:db8:cbfe::/64 dev mgmt-br.100`. This route is not persistent and is lost when the node reboots or the `HostNetworkConfig` is recreated.
- **In-Place Mode Changes Discouraged**: Although switching the `mode` field between `static` and `dhcp` on an existing `HostNetworkConfig` is technically allowed, changing it directly in-place is strongly discouraged (and this mode swap may be denied by the admission webhook in a future release). The recommended practice is to delete and recreate the `HostNetworkConfig` resource, giving the controller sufficient time to release DHCP leases, clean up old interface resources, and provision the new addressing setup cleanly.
- **Avoid Rapid Static IP Changes**: When operating in `static` mode, avoid changing node IP addresses in rapid succession. The backend network controller takes time to apply configuration changes, adjust routing, and remove stale addresses on the host. Always allow the controller sufficient time to reconcile changes before applying subsequent modifications.
