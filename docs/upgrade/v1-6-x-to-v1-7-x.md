---
sidebar_position: 120
sidebar_label: Upgrade from v1.6.x to v1.7.x
title: "Upgrade from v1.6.x to v1.7.x"
---

<head>
  <link rel="canonical" href="https://docs.harvesterhci.io/v1.9/upgrade/v1-6-x-to-v1-7-x"/>
</head>

## General Information

An **Upgrade** button appears on the **Dashboard** screen whenever a new Harvester version that you can upgrade to becomes available. For more information, see [Start an upgrade](./automatic.md#start-an-upgrade).

Clusters running v1.6.x can upgrade to v1.7.x directly because Harvester allows a maximum of one minor version upgrade for underlying components. Harvester v1.6.0 and v1.6.1 use the same minor version of RKE2 (v1.33), while Harvester v1.7.0 and v1.7.1 use the next minor version (v1.34). For more information, see [Upgrade paths](./automatic.md#upgrade-paths).

For information about upgrading Harvester in air-gapped environments, see [Prepare an air-gapped upgrade](./automatic.md#prepare-an-air-gapped-upgrade).

:::caution

v1.7.x uses NetworkManager instead of wicked, which was used in earlier versions of Harvester. If you modified the management interface configuration after the initial installation, you must perform additional manual steps to avoid issues during the upgrade. For more information, see [Migration from wicked to NetworkManager](#migration-from-wicked-to-networkmanager).

:::

:::info important

Host IP addresses configured via DHCP may change during upgrades. This prevents the cluster from starting correctly and requires manual recovery steps. For details, see [Host IP address may change during upgrade when using DHCP](#1-host-ip-address-may-change-during-upgrade-when-using-dhcp).

Additionally, [persistent names of certain Intel network interfaces may change](#3-persistent-names-of-certain-network-interfaces-may-change-during-upgrade) during upgrades. This breaks connectivity on the host and requires manual remediation steps.

:::

### Update Harvester UI Extension on Rancher v2.13

You must use a compatible version (v1.7.x) of the Harvester UI Extension to import Harvester v1.7.x clusters on Rancher v2.13.

1. On the Rancher UI, go to **local > Apps > Repositories**.

1. Locate the repository named **harvester**, and then select **⋮ > Refresh**.

1. Go to the **Extensions** screen.

1. Locate the extension named **Harvester**, and then click **Update**.

1. Select a compatible version, and then click **Update**.

1. Allow some time for the extension to be updated and then refresh the screen.

### Migration from wicked to NetworkManager

Harvester v1.7.x transitions from wicked to NetworkManager for network management. Because there is no direct 1:1 mapping between the legacy `ifcfg` files and NetworkManager's connection profiles, an in-place migration of the existing network configuration is not possible.

During upgrades, Harvester generates new NetworkManager connection profiles using the original installation settings stored in `/oem/harvester.config`. The legacy `ifcfg` files in `/oem/90_custom.yaml` remain on the system, but NetworkManager ignores these files and instead stores its configuration under `/etc/NetworkManager`.

| Scenario | Action Required |
| --- | --- |
| You installed v1.1 or later, and never manually modified the management interface or DNS configuration. | None |
| You originally installed v1.1 or earlier. | **Required** (Rename the configuration file and update the `/oem/harvester.config` schema.) |
| You manually modified the management interface configuration by editing the `/oem/90_custom.yaml` file or by adding CloudInit resources to the `ifcfg` files. | **Required** (Custom configuration will be ignored after the upgrade to v1.7.0.) |

If action is required, choose one of the following methods:

- Pre-upgrade (Recommended): Edit the `/oem/harvester.config` file on each node. Configure the relevant network settings, particularly `os.dns_nameservers` and `install.management_interface`. For more information, see [Harvester Configuration](../install/harvester-configuration.md).

  :::note

  If you originally installed v1.1 or earlier, perform the following actions before starting the upgrade:

  - Verify that the `install.management_interface` setting in `/oem/harvester.config` follows the [schema](../install/harvester-configuration.md#installmanagement_interface) required by later Harvester versions.
  - Rename the `/oem/99_custom.yaml` file to `/oem/90_custom.yaml`.

  As a best practice, run the [pre-check script](https://github.com/harvester/upgrade-helpers/tree/main/pre-check) on a Harvester control plane node before starting the upgrade. The script determines if either of the listed steps is necessary.

  Example:

  ```
  Starting network config check...
  Waiting for validator to finish on all nodes...
  Network Config Check FAILED:
  [pod/upgrade-helper-network-check-pxcqt/validator] RESULT: h161-w: Validation completed.
  [pod/upgrade-helper-network-check-s6j8r/validator] ERROR: h161-1: /oem/99_custom.yaml must be renamed to /oem/90_custom.yaml
  [pod/upgrade-helper-network-check-s6j8r/validator] RESULT: h161-1: Validation completed.
  [pod/upgrade-helper-network-check-t757l/validator] ERROR: h161-0: /oem/harvester.config uses old v1.0 schema for management interface config
  [pod/upgrade-helper-network-check-t757l/validator] RESULT: h161-0: Validation completed.
  Network-Config Test: Failed
  ```

  :::

- Post-upgrade: Use the `nmcli` tool to manually re-apply your custom configuration to the new NetworkManager connection profiles.

If you encounter any issues during the upgrade, you can perform the following workarounds:

| Scenario | Workaround | Result |
| --- | --- | --- |
| A node becomes stuck in "Waiting Reboot" state. | Log in via the console and verify the network configuration using the `nmcli` tool. If necessary, manually correct the configuration, then reboot the node. | The upgrade automatically resumes. |
| Errors occur when you manually change the configuration. | If you want to revert to the automatically generated NetworkManager connection profiles, run the command `harvester-installer generate-network-config`. | The NetworkManager connection profiles in `/etc/NetworkManager/system-connections/` are recreated based on the configuration specified in `/oem/harvester.config`. |

---

## Known Issues

### 1. Host IP address may change during upgrade when using DHCP

Harvester v1.7.x uses NetworkManager instead of wicked, which was used in earlier versions of Harvester. These two network stacks have different defaults for generating DHCP client IDs. 

If the host IP addresses are configured using DHCP, a Harvester upgrade and subsequent reboot may cause the DHCP server to assign IP addresses that are different from what hosts previously used. Consequently, the affected hosts are unable to join the cluster on startup because of the IP address change.

This issue typically occurs when the DHCP server allocates IP addresses based solely on the DHCP client ID. You are unlikely to encounter this issue when the DHCP server is configured to allocate fixed IP addresses based on the MAC address (as demonstrated in the [Harvester iPXE Examples](https://github.com/harvester/ipxe-examples)).

The impact of this issue varies by cluster size:

- Single-node clusters: Harvester fails to start after rebooting because the IP address has changed.
- Multi-node clusters: Management nodes become stuck in the "Waiting Reboot" state.

To address the issue, perform the following steps:

:::info important

You must perform the steps for each affected node _after_ the upgrade is completed and the IP address has changed.

:::

1. Log in to the affected node. You can either access the node via SSH at its new IP address or use the console.

1. In the `/var/lib/wicked` directory, check for the lease XML file (named similar to `/var/lib/wicked/lease-mgmt-br-dhcp-ipv4.xml`).

    If you are using a VLAN, the file name includes the VLAN ID (for example, `/var/lib/wicked/lease-mgmt-br.2017-dhcp-ipv4.xml`).
    
1. View the file and identify the DHCP client ID.

    ```
    $ cat /var/lib/wicked/lease-mgmt-br-dhcp-ipv4.xml
    <lease>
      ...
      <ipv4:dhcp>
        <client-id>ff:00:dd:c7:05:00:01:00:01:30:ae:a0:d3:52:54:00:dd:c7:05</client-id>
        ...
      </ipv4:dhcp>
    </lease>
    ```

1. Use the `nmcli` command to set the DHCP client ID for the appropriate NetworkManager connection profile.
    
    The connection profile you need to modify depends on whether your node uses a VLAN.

    - No VLAN: Add the DHCP client ID to the `bridge-mgmt` connection profile.
    - VLAN used: Add the DHCP client ID to the `vlan-mgmt` connection profile.

    For example, in the no VLAN case:

    ```
    $ nmcli con modify bridge-mgmt \
            ipv4.dhcp-client-id \
            ff:00:dd:c7:05:00:01:00:01:30:ae:a0:d3:52:54:00:dd:c7:05
    ```

    Be sure to replace the client ID in the example with the actual client ID from your wicked lease file.

1. Reboot the node.

The DHCP server should return the original IP address and the affected node should be able to join the cluster.

:::note

Propagation of the DHCP client ID from wicked to NetworkManager occurs automatically when upgrading from v1.6.x to v1.7.1 or v1.7.2. This workaround is only required when upgrading to v1.7.0.

:::

Related issues: [#9260](https://github.com/harvester/harvester/issues/9260) and [#3418](https://github.com/harvester/harvester/issues/3418)

### 2. Upgrade Is Stuck in "Upgrading System Service"

The upgrade process may become stuck in the "Upgrading System Service" phase. This issue is likely related to the `apply-manifest` job and to two known issues related to the Fleet upgrade.

You may encounter log messages similar to the following:

```
...
Happy Containering!
Wait for Rancher dependencies helm releases...
wait helm release cattle-fleet-system fleet fleet-108.0.0+up0.14.0 0.14.0 deployed
wait helm release cattle-fleet-system fleet-crd fleet-crd-108.0.0+up0.14.0 0.14.0 deployed
```

Check the Helm history to determine the cause and related workaround.

- Scenario 1: The Fleet upgrade status is `pending-upgrade` even after the upgrade has been completed.

    ```
    $ helm history fleet -n cattle-fleet-system
    REVISION        UPDATED                         STATUS          CHART                   APP VERSION     DESCRIPTION
    6               Tue Nov  4 06:22:34 2025        superseded      fleet-105.0.2+up0.11.2  0.11.2          Upgrade complete
    7               Tue Nov  4 06:22:49 2025        superseded      fleet-105.0.2+up0.11.2  0.11.2          Upgrade complete
    8               Mon Dec  8 07:10:43 2025        superseded      fleet-106.1.1+up0.12.3  0.12.3          Upgrade complete
    9               Mon Dec  8 07:26:49 2025        deployed        fleet-106.1.1+up0.12.3  0.12.3          Upgrade complete
    10              Mon Dec  8 07:27:10 2025        pending-upgrade fleet-106.1.1+up0.12.3  0.12.3          Preparing upgrade
    ```

    To address the issue, perform the following workaround:

    1. Run the command `$ helm rollback fleet -n cattle-fleet-system`.

    1. Wait for the embedded Rancher to reconcile the `ClusterRepo` CRD and trigger the Helm chart upgrade. To accelerate the process, you can restart the embedded Rancher pods.

- Scenario 2: The upgrade is stuck on a release candidate (RC) version. 

    This should not occur unless you are upgrading from an RC version to a stable version, which is not supported. For assistance, create a [GitHub issue](https://github.com/harvester/harvester/issues).

    ```
    # helm history fleet -n cattle-fleet-system
    REVISION        UPDATED                         STATUS          CHART                           APP VERSION     DESCRIPTION
    2               Mon Dec  8 10:43:42 2025        superseded      fleet-108.0.0+up0.14.0-rc.1     0.14.0-rc.1     Upgrade complete
    3               Mon Dec  8 10:49:51 2025        superseded      fleet-108.0.0+up0.14.0-rc.1     0.14.0-rc.1     Upgrade complete
    4               Mon Dec  8 10:50:04 2025        superseded      fleet-108.0.0+up0.14.0-rc.1     0.14.0-rc.1     Upgrade complete
    5               Mon Dec  8 10:56:30 2025        superseded      fleet-108.0.0+up0.14.0-rc.1     0.14.0-rc.1     Upgrade complete
    6               Mon Dec  8 10:56:42 2025        deployed        fleet-108.0.0+up0.14.0-rc.1     0.14.0-rc.1     Upgrade complete
    ```

Related issues: [#9738](https://github.com/harvester/harvester/issues/9738) and [#9680](https://github.com/harvester/harvester/issues/9680)

### 3. Persistent names of certain network interfaces may change during upgrade

Harvester v1.7.x uses newer versions of the Linux kernel's `i40e` and `ice` network drivers, causing a port number to be added to the name of certain Intel network interfaces, such as the X710. For example, an interface named `enp6s0f0` on Harvester v1.6.x is renamed to `enp6s0f0np0` during the upgrade to Harvester v1.7.0. This breaks connectivity on the host because existing network configurations still reference the original name.

To resolve this issue, apply kernel arguments that restore the original names of the affected interfaces.

1. Retrieve the list of non-default kernel arguments (`third_party_kernel_args`) on the node.

   ```
   $ grub2-editenv /oem/grubenv list
   third_party_kernel_args=multipath=off
   ```

1. Add `ifname=nicName:macAddress` for each network interface on the node to restore the original names.

   Ensure that `third_party_kernel_args` is included when you add the `ifname=` arguments.

   Example:

   ```
   $ grub2-editenv /oem/grubenv set \
       third_party_kernel_args="multipath=off ifname=enp6s0f0:d4:c9:ef:ce:30:68 ifname=enp6s0f1:d4:c9:ef:ce:30:69"
   ```

3. Reboot the node.

:::note

This workaround is only necessary when upgrading to v1.7.0, or if using bonded interfaces with v1.7.1. In v1.7.2 and later versions, these `ifname=` arguments are automatically added to prevent network disruptions during driver updates.

| Version | Interface | Workaround |
| --- | --- | --- |
| v1.7.0 | Any | Required |
| v1.7.1 | Standalone | Automated (No action) |
| v1.7.1 | Bonded | Required |
| v1.7.2+ | Any | Automated (No action) |

:::

Related issues: [#9815](https://github.com/harvester/harvester/issues/9815), [#9802](https://github.com/harvester/harvester/issues/9802), and [#10397](https://github.com/harvester/harvester/issues/10397)

### 4. After upgrade the running VMs show message "Restart action is required ..."

After the upgrade, the Harvester UI may show the message `"Restart action is required ..."` for running virtual machines. This occurs because KubeVirt adds the following field to the virtual machine definition during the upgrade.

```yaml
spec:
  template:
    spec:
      domain:
          firmware:
            uuid: <VALUE>
```

Check if the YAML definition of the affected virtual machines includes this field.

Example:

  ```yaml
  metadata:
  ...
    managedFields:
    - apiVersion: kubevirt.io/v1
      fieldsType: FieldsV1
      fieldsV1:
        f:metadata:
          f:annotations:
            f:kubevirt.io/latest-observed-api-version: {}
            f:kubevirt.io/storage-observed-api-version: {}
          f:finalizers:
            v:"kubevirt.io/virtualMachineControllerFinalize"null: {}
        f:spec:
          f:template:
            f:spec:
              f:domain:
                f:firmware:
                  .: {}
                  f:uuid: {}
      manager: virt-controller
      operation: Update
      time: "2025-12-15T09:10:30Z"
  ...
  spec:
    template:
      spec:
        domain:
          firmware:
            uuid: d633a622-2335-5606-93ae-d432b7c7f2d2
  ...
  status:
    conditions:
    - lastProbeTime: "null"
      lastTransitionTime: "2025-12-15T09:10:30Z"
      message: a non-live-updatable field was changed in the template spec
      status: "True"
      type: RestartRequired
   ```

To clear the message, restart the affected virtual machines at your next scheduled maintenance window.

Related issue: [#9751](https://github.com/harvester/harvester/issues/9751)


### 5. Unnecessary live-migrations during the upgrade

Harvester v1.6.x enables [CPU and memory hot-plugging](../vm/cpu-memory-hotplug/) for virtual machines through KubeVirt's `LiveMigrate` workload update strategy. However, when the KubeVirt operator is upgraded, this feature triggers simultaneous live-migration of all running VMs to update their virt-launcher pods immediately. This mass migration can overwhelm cluster resources and cause performance degradation.

To prevent this issue, you can temporarily disable the `LiveMigrate` workload update method before the upgrade and re-enable it after the upgrade completes. VMs will migrate naturally during node upgrades, allowing the virt-launcher image to be updated gradually.

:::note

Starting from v1.8.0, this process is handled automatically. The workaround described below is only necessary when upgrading to a version before v1.8.0.

:::

Please see the instructions on this [page](./v1-5-x-to-v1-6-x.md#10-unnecessary-live-migrations-during-the-upgrade).


### 6. Live Migration Configuration Applied Directly to the `kubevirt` Object

Harvester v1.7.0 introduced the [`kubevirt-migration`](../advanced/settings.md#kubevirt-migration) setting, which allows you to manage cluster-wide live migration settings directly rather than editing the underlying `kubevirt` object.

If you modified the `spec.configuration.migrations` field of the `kubevirt` object before upgrading (for example, to enable `allowAutoConverge`), the upgrade process creates the `kubevirt-migration` setting without a populated value. While the object retains your existing configuration during the upgrade, the setting displays default values, creating a mismatch. Because Harvester applies the entire JSON payload to the object, saving the setting for the first time overwrites all migration fields on the object with the setting's default values. Your previous custom configuration is replaced even if you only intended to change an unrelated field.

To check if your cluster is affected, run the following command before upgrading:

```bash
kubectl get kubevirt kubevirt -n harvester-system -o jsonpath='{.spec.configuration.migrations}' | jq
```

If the command returns `null` or an empty string, your cluster uses the standard KubeVirt defaults and no action is required. If custom fields are returned, create the setting from the existing `kubevirt` object before upgrading using the script in the knowledge base article [Preserving a manually configured KubeVirt live migration configuration](https://harvesterhci.io/kb/preserve_kubevirt_migration_configuration_before_upgrade).

Related issue: [#11517](https://github.com/harvester/harvester/issues/11517)

### 7. LoadBalancer IP addresses may become unreachable after the wicked-to-NetworkManager migration

Harvester v1.7.x uses NetworkManager instead of wicked. Under wicked, the bond post-up script `/etc/wicked/scripts/setup_bond.sh` explicitly pinned the management bridge (`mgmt-br`) MAC address to the bond (`mgmt-bo`) MAC address. After the migration, wicked is inactive and this script no longer runs. The script still ships in `/oem/90_custom.yaml`, but it is never executed.

`mgmt-br` is a standard Linux bridge. A Linux bridge with no explicitly-assigned MAC address adopts the lowest MAC address among its currently-enslaved ports. When VM networks attach guests to `mgmt-br` (bridge-mode `NetworkAttachmentDefinition`s), each VM's `veth` interface is enslaved into the bridge. If such a `veth` has a lower MAC address than the physical uplink, `mgmt-br` adopts it. The bridge MAC address therefore changes whenever the corresponding VM starts, stops, or migrates.

This is harmless on its own, but components that cache the bridge MAC address continue using a stale value. In particular, MetalLB's Layer 2 mode ARP responder caches the announce-interface MAC address when the responder is created. If `mgmt-br`'s MAC address subsequently changes, MetalLB keeps answering ARP requests for every `LoadBalancer` service IP address with the previous MAC address. Once the corresponding `veth` is removed, that MAC address exists on no interface, and all affected `LoadBalancer` IP addresses become unreachable.

The symptoms are easy to misattribute: the backing pods are healthy, MetalLB reports the IP addresses as assigned, and ARP resolution still succeeds — but resolves to a MAC address that black-holes traffic. The outage is triggered by ordinary VM lifecycle events rather than by any configuration change.

This issue affects clusters that use a Layer 2 load balancer (such as MetalLB in L2 mode) together with bridge-mode VM networks on the management bridge.

To address the issue, re-establish MAC address pinning under NetworkManager. The following steps install a NetworkManager dispatcher script that sets the `mgmt-br` MAC address explicitly to the bond MAC address, and persist it with an `/oem` configuration file so that it survives reboots and upgrades.

The script sets the bridge MAC address every time NetworkManager brings up `mgmt-br` or `mgmt-bo`. It has to run for `mgmt-bo` as well: during boot the bond can come up after the bridge, and it only takes its uplink NIC's MAC address at that point, so a pin made when the bridge came up would keep a stale bond MAC address. The script does not run when VM `veth` interfaces are added or removed, because NetworkManager does not manage them, and it does not need to. Once a bridge MAC address is set explicitly, the kernel marks it as user-assigned (`addr_assign_type` `3`) and no longer recalculates it from the ports. Setting the address is idempotent, so the script sets it without checking the current value first.

:::info important

Perform these steps on every node.

:::

1. Create the file `/oem/91-pin-mgmt-br-mac.yaml` with the following content:

    ```yaml
    name: Pin mgmt-br MAC to bond
    stages:
      initramfs:
        - name: pin-mgmt-br-mac
          files:
            - path: /etc/NetworkManager/dispatcher.d/90-pin-mgmt-br-mac
              permissions: 493   # 0755
              owner: 0
              group: 0
              content: |
                #!/bin/sh
                # Pin mgmt-br's MAC address to the mgmt-bo bond MAC address
                # so the bridge MAC does not float to a VM veth.
                # Run for mgmt-bo too: the bond can come up after the bridge
                # and only then take its uplink NIC's MAC address.
                case "$1" in mgmt-br|mgmt-bo) ;; *) exit 0 ;; esac
                [ "$2" = "up" ] || exit 0
                [ -f /sys/class/net/mgmt-br/address ] || exit 0
                if [ -f /sys/class/net/mgmt-bo/address ]; then
                    BOND_MAC=$(cat /sys/class/net/mgmt-bo/address)
                    echo "pinning mgmt-br to mgmt-bo MAC address $BOND_MAC"
                    ip link set dev mgmt-br address "$BOND_MAC"
                else
                    echo "mgmt-bo address not found, can't pin mgmt-br MAC address"
                fi
    ```

1. Apply the configuration without rebooting:

    ```
    $ yip -s initramfs /oem/91-pin-mgmt-br-mac.yaml
    ```

1. Verify that the bridge MAC address is pinned. The `addr_assign_type` value should be `3` (`NET_ADDR_SET`), which indicates that the bridge no longer auto-selects a port MAC address.

    ```
    $ cat /sys/class/net/mgmt-br/addr_assign_type
    3
    ```

:::note

If MetalLB has already latched a stale MAC address, restart the MetalLB speaker pods (for example, `kubectl -n metallb-system rollout restart daemonset/metallb-speaker`) after pinning the bridge MAC address, so that the ARP responders re-read the corrected value.

:::
