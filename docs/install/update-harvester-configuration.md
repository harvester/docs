---
sidebar_position: 6
sidebar_label: Update Harvester Configuration
title: "Update Harvester Configuration After Installation"
keywords:
  - Harvester configuration
  - Configuration
description: How to update Harvester configuration after installation
---

<head>
  <link rel="canonical" href="https://docs.harvesterhci.io/v1.9/install/update-harvester-configuration"/>
</head>

Harvester's OS has an immutable design, which means most files in the OS revert to their pre-configured state after a reboot. The Harvester OS loads the pre-configured values of system components from configuration files during the boot time.

To update a configuration, you must first update the runtime value in the system and then update configuration files to ensure that changes persist between reboots.

However, starting with v1.7.0, network configuration changes made using the `nmcli` tool persist automatically because the `/etc/NetworkManager` directory is now included in the list of persistent paths.

:::note

If you upgrade from a version before `v1.1.2`, the `cloud-init` file in examples will be `/oem/99_custom.yaml`. Please substitute the value if needed.

:::

:::info important

After installation, Harvester does not re-read or reconcile changes made to `/oem/harvester.config`.

:::

## Password of user `rancher`

### Runtime change

1. [Log in to a Harvester node](../troubleshooting/os.md#how-to-log-in-to-a-harvester-node) using the `rancher` user account.

1. Reset the password for the `rancher` user account by running the command `passwd`.

### Configuration persistence

Create a `CloudInit` resource to modify the password.

```yaml
apiVersion: node.harvesterhci.io/v1beta1
kind: CloudInit
metadata:
  name: passwd
spec:
  matchSelector: {}
  filename: 99_passwd.yaml
  contents: |
    stages:
      initramfs.after:
        - users:
            rancher:
              passwd: <PLAIN_OR_SHA512HASHED_PASSWORD>
```
For more information about how to configure users, check the [Elemental-toolkit](https://rancher.github.io/elemental-toolkit/docs/reference/cloud_init/#stagesstage_idstep_nameusers) specification.
Alternatively you can use the [cloud-config](https://rancher.github.io/elemental-toolkit/docs/reference/cloud_init/#compatibility-with-cloud-init-format) format.
```yaml
apiVersion: node.harvesterhci.io/v1beta1
kind: CloudInit
metadata:
  name: passwd
spec:
  matchSelector: {}
  filename: 99_passwd.yaml
  contents: |
    #cloud-config
    users:
      - name: rancher
        passwd: <PLAIN_OR_SHA512HASHED_PASSWORD>
```

Using a `CloudInit` resource is preferable to manually editing the `/oem/90_custom.yaml` file.

For information about specifying the `rancher` user account password in an encrypted form, see [CloudInit](../host/host.md#creating-a-cloudinit-resource).

## NTP servers

We introduced a new mechanism for NTP configuration in Harvester v1.2.0.

For more information about NTP settings in Harvester v1.2.0 and later versions, see [NTP servers](../host/host.md#ntp-configuration).

## DNS servers

1. [Log in to a Harvester node](../troubleshooting/os.md#how-to-log-in-to-a-harvester-node) using the root account.
1. Check the management interface configuration, and then run either of the following commands:

    - Not configured to use a VLAN:
      
      ```
      nmcli con modify bridge-mgmt ipv4.dns 8.8.8.8,1.1.1.1 && nmcli device reapply mgmt-br
      ```

    - Configured to use a VLAN:

      You must replace `VLAN_ID` with the actual ID. To view a list of configured connections and devices, run the command `nmcli con`.

    ```
    nmcli con modify vlan-mgmt ipv4.dns 8.8.8.8,1.1.1.1 && nmcli device reapply mgmt-br.VLAN_ID
    ```

1. Verify that the file `/etc/resolv.conf` contains the correct DNS servers by running the `cat` command.


    ```
    cat /etc/resolv.conf
    ```

1. Restart the `rke2-coredns` deployment.

    ```
    kubectl rollout restart deployment/rke2-coredns-rke2-coredns -n kube-system
    ```

1. Verify that the `rke2-coredns` deployment was rolled out successfully.

    ```
    kubectl rollout status deployment/rke2-coredns-rke2-coredns -n kube-system
    ```

## Bonding slaves

You can update the slave interfaces of Harvester's management bonding interface `mgmt-bo`.

1. Log in to a Harvester node and become root. See [how to log into a Harvester node](../troubleshooting/os.md#how-to-log-in-to-a-harvester-node) for more details.
1. Identify the interface names with the following command:

    ```
    $ nmcli device
    DEVICE           TYPE      STATE                   CONNECTION
    mgmt-br          bridge    connected               bridge-mgmt
    ...
    mgmt-bo          bond      connected               bond-mgmt
    ens6             ethernet  connected               bond-slave-ens6
    ens7             ethernet  unmanaged               --
    ...
    ```

1. If the state of the interface is `unmanaged`, let NetworkManager manage it. See [Network interfaces managed by NetworkManager](#network-interfaces-managed-by-networkmanager).

    Example:

    ```
    $ sed -i '/^match-device=/ s/$/,except:interface-name:ens7/' /etc/NetworkManager/conf.d/00-harvester-unmanaged-nics.conf
    $ nmcli device set ens7 managed yes
    ```

1. Use the `nmcli` tool to create a connection for the interface and attach it to the management bond.

    Example:

    ```
    $ nmcli con add type bond-slave ifname ens7 master mgmt-bo
    Connection 'bond-slave-ens7' (5a379328-178a-4167-b065-b5426facd659) successfully added.
    ```

1. You should now be able to see the device is connected:

    ```
    $ nmcli device
    DEVICE           TYPE      STATE                   CONNECTION
    mgmt-br          bridge    connected               bridge-mgmt
    ...
    mgmt-bo          bond      connected               bond-mgmt
    ens6             ethernet  connected               bond-slave-ens6
    ens7             ethernet  connected               bond-slave-ens7
    ```

## Network interfaces managed by NetworkManager

NetworkManager manages only the interfaces of the management network, which you select during installation. All other Ethernet interfaces are `unmanaged` so that cluster networks and Kube-OVN provider networks can use them without interference from NetworkManager.

The file `/etc/NetworkManager/conf.d/00-harvester-unmanaged-nics.conf` sets this up. The Harvester installer creates the file. If a node does not have the file when you upgrade it, the upgrade creates the file and configures it so NetworkManager continues to manage the slaves of `mgmt-bo` and all interfaces that have a connection profile. If the upgrade cannot tell which interfaces the connection profiles use, for example because a profile does not name its interface, the upgrade does not create the file.

Example:

```
[device-harvester-unmanaged-nics]
match-device=type:ethernet,except:interface-name:ens6
managed=0
```

NetworkManager applies this file to an interface when the interface appears at boot. Reloading or restarting NetworkManager does not apply changes to the file.

### Let NetworkManager manage an interface

Do these steps before you add a connection profile for an interface, for example a bond slave. NetworkManager does not activate a connection profile on an unmanaged interface.

1. Add `,except:interface-name:<interface>` to the end of the `match-device` line (replacing `<interface>` with your target interface name, such as `ens7`). This change applies at the next boot.

    Example:

    ```
    $ sed -i '/^match-device=/ s/$/,except:interface-name:ens7/' /etc/NetworkManager/conf.d/00-harvester-unmanaged-nics.conf
    ```

1. Let NetworkManager manage the interface now, without a reboot.

    Example:

    ```
    $ nmcli device set ens7 managed yes
    ```

### Let NetworkManager manage all interfaces

Replace the content of the file with a comment, and then reboot the node.

```
$ echo '# disabled' > /etc/NetworkManager/conf.d/00-harvester-unmanaged-nics.conf
$ reboot
```

Do not delete the file. If the file does not exist, the next upgrade creates it again.
