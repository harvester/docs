---
sidebar_position: 5
sidebar_label: Harvester Configuration
title: "Harvester Configuration"
keywords:
  - Harvester
  - harvester
  - Rancher
  - rancher
  - Harvester Configuration
description: Harvester configuration file can be provided during manual or automatic installation to configure various settings.
---

<head>
  <link rel="canonical" href="https://docs.harvesterhci.io/v1.10/install/harvester-configuration"/>
</head>

## Configuration Example

Harvester configuration file can be provided during manual or automatic installation to configure various settings. The following is a configuration example:

```yaml
scheme_version: 1
server_url: "" # omitted or empty in CREATE mode; set to https://cluster-VIP:443 in JOIN mode
token: TOKEN_VALUE
os:
  ssh_authorized_keys:
    - ssh-rsa AAAAB3NzaC1yc2EAAAADAQAB...
    - github:username
  write_files:
  - encoding: ""
    content: test content
    owner: root
    path: /etc/test.txt
    permissions: '0755'
  hostname: myhost
  modules:
    - kvm
    - nvme
  sysctls:
    kernel.printk: "4 4 1 7"
    kernel.kptr_restrict: "1"
  dns_nameservers:
    - 8.8.8.8
    - 1.1.1.1
  ntp_servers:
    - 0.suse.pool.ntp.org
    - 1.suse.pool.ntp.org
  password: rancher
  environment:
    http_proxy: http://myserver
    https_proxy: http://myserver
  labels:
    topology.kubernetes.io/zone: zone1
    foo: bar
    mylabel: myvalue
  externalStorageConfig:
    enabled: true
    multiPathConfig:
      blacklist:
      - vendor: "!QEMU"
        product: "!QEMU HARDDISK"
      blacklistWwids:
      - ".*"
      blacklistExceptions:
      - vendor: "DELL"
        product: "POWERVAULT"
      blacklistExceptionWwids:
      - "^0QEMU_QEMU_HARDDISK_disk[0-9]+"
  additionalKernelArguments: "multipath=on"
install:
  mode: create
  management_interface:
    interfaces:
    - name: ens5
      hwAddr: "B8:CA:3A:6A:64:7C"
    method: dhcp
  force_efi: true
  device: /dev/sda
  data_disk: /dev/sdb
  silent: true
  iso_url: http://myserver/test.iso
  poweroff: true
  no_format: true
  debug: true
  tty: ttyS0
  vip: 10.10.0.19
  vip_hw_addr: 52:54:00:ec:0e:0b
  vip_mode: dhcp
  cluster_pod_cidr: 10.52.0.0/16
  cluster_service_cidr: 10.53.0.0/16
  cluster_dns: 10.53.0.10
  addons:
    harvester_vm_import_controller:
      enabled: false
      values_content: ""
    harvester_pcidevices_controller:
      enabled: false
      values_content: ""
    rancher_monitoring:
      enabled: true
      values_content: ""
    rancher_logging:
      enabled: false
      values_content: ""
    harvester_seeder:
      enabled: false
      values_content: ""
system_settings:
  auto-disk-provision-paths: ""
```

## Configuration Reference

Below is a reference of all configuration keys.

:::caution
**Security Risks**: The configuration file contains credentials which should be kept secret. Please do not make the configuration file publicly accessible.
:::

:::note
**Configuration Priority**: When you provide a remote Harvester Configuration file during the install of Harvester, the Harvester Configuration file will not overwrite the values for the inputs you had previously filled out and selected.  Priority is given to the values that you input during the guided install.
For instance, if you have in your Harvester Configuration file specified `os.hostname` and during install you fill in the field of `hostname` when prompted, the value that you filled in will take priority over your Harvester Configuration's `os.hostname`.
:::

### `scheme_version`

#### Definition

The version of scheme reserved for future configuration migration.

This configuration is mandatory for migrating the configuration to a new scheme version. It tells Harvester the previous version and the need to migrate.

:::note
This field didn't take any effect in the current Harvester version.
:::

:::caution
Make sure that your custom configuration always has the correct scheme version.
:::

### `server_url`

#### Definition

URL that nodes use when joining an existing Harvester cluster.

The configuration depends on the installation task that you are performing.

- Creating a new cluster (`CREATE` mode): This setting must be omitted or contain an empty value (`""`). Specifying any other value results in installation failure.
- Adding a node to an existing cluster (`JOIN` mode): This configuration is mandatory. The default format is `https://cluster-VIP:443`.

:::info important

To ensure high availability (HA), you must specify either the Harvester cluster [VIP](#installvip) or a domain name.

:::

#### Examples

- Creating a new cluster (`CREATE` mode)

  ```yaml
  server_url: '' # You can also remove this line.
  install:
    mode: create
  ```

- Adding a node to an existing cluster (`JOIN` mode)

  ```yaml
  server_url: https://cluster-VIP:443
  install:
   mode: join
  ```

### `token`

#### Definition

The cluster secret or node token. If the value matches the format of a node token it will
automatically be assumed to be a node token. Otherwise it is treated as a cluster secret.

In order for a new node to join the Harvester cluster, the token should match what the server has.

#### Example

```yaml
token: myclustersecret
```

Or a node token

```yaml
token: "K1074ec55daebdf54ef48294b0ddf0ce1c3cb64ee7e3d0b9ec79fbc7baf1f7ddac6::node:77689533d0140c7019416603a05275d4"
```

---
<p>&nbsp;</p>

### `os.ssh_authorized_keys`

#### Definition

A list of SSH authorized keys that should be added to the default user, `rancher`. SSH keys can be obtained from GitHub user accounts by using the format
`github:${USERNAME}`. This is done by downloading the keys from `https://github.com/${USERNAME}.keys`.

#### Example

```yaml
os:
  ssh_authorized_keys:
    - "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQC2TBZGjE+J8ag11dzkFT58J3XPONrDVmalCNrKxsfADfyy0eqdZrG8hcAxAR/5zuj90Gin2uBR4Sw6Cn4VHsPZcFpXyQCjK1QDADj+WcuhpXOIOY3AB0LZBly9NI0ll+8lo3QtEaoyRLtrMBhQ6Mooy2M3MTG4JNwU9o3yInuqZWf9PvtW6KxMl+ygg1xZkljhemGZ9k0wSrjqif+8usNbzVlCOVQmZwZA+BZxbdcLNwkg7zWJSXzDIXyqM6iWPGXQDEbWLq3+HR1qKucTCSxjbqoe0FD5xcW7NHIME5XKX84yH92n6yn+rxSsyUfhJWYqJd+i0fKf5UbN6qLrtd/D"
    - "github:ibuildthecloud"
```

### `os.write_files`

A list of files to write to disk on boot. The `encoding` field specifies the content's encoding. Valid `encoding` values are:

- `""`: content data are written in plain text. In this case, the `encoding` field can be also omitted.
- `b64`, `base64`: content data are base64-encoded.
- `gz`, `gzip`: content data are gzip-compressed.
- `gz+base64`, `gzip+base64`, `gz+b64`, `gzip+b64`: content data are gzip-compressed first and then base64-encoded.

Example

```yaml
os:
  write_files:
  - encoding: b64
    content: CiMgVGhpcyBmaWxlIGNvbnRyb2xzIHRoZSBzdGF0ZSBvZiBTRUxpbnV4...
    owner: root:root
    path: /etc/connman/main.conf
    permissions: '0644'
  - content: |
      # My new /etc/sysconfig/samba file

      SMDBOPTIONS="-D"
    path: /etc/sysconfig/samba
  - content: !!binary |
      f0VMRgIBAQAAAAAAAAAAAAIAPgABAAAAwARAAAAAAABAAAAAAAAAAJAVAAAAAA
      AEAAHgAdAAYAAAAFAAAAQAAAAAAAAABAAEAAAAAAAEAAQAAAAAAAwAEAAAAAAA
      AAAAAAAAAwAAAAQAAAAAAgAAAAAAAAACQAAAAAAAAAJAAAAAAAAcAAAAAAAAAB
      ...
    path: /bin/arch
    permissions: '0555'
  - content: |
      15 * * * * root ship_logs
    path: /etc/crontab
```

### `os.persistent_state_paths`

#### Definition

The `os.persistent_state_paths` option allows you to configure custom paths where modifications made to files will persist across reboots. Any changes to files in these paths will not be lost after a reboot.

#### Example

Refer to the following example config for installing `rook-ceph` in Harvester:

```yaml
os:
  persistent_state_paths:
    - /var/lib/rook
    - /var/lib/ceph
  modules:
    - rbd
    - nbd
```

### `os.after_install_chroot_commands`

#### Definition

You can add additional software packages with `after_install_chroot_commands`. The `after-install-chroot` stage allows you to execute commands not restricted by file system write issues, ensuring the persistence of user-defined commands even after a system reboot. For further details see [Installing Packages During Installation and Upgrades](../advanced/installing-additional-software.md#installing-packages-during-installation-and-upgrades).

#### Example

Refer to the following example config for installing an RPM package in Harvester:

```yaml
os:
  after_install_chroot_commands:
    - rpm -ivh <the url of rpm package>

```

DNS resolution is unavailable in the `after-install-chroot stage`, and the `nameserver` might not be available. If you need to access a domain name to install a package using an URL, create a temporary `/etc/resolv.conf` file first. For example:

```yaml
os:
  after_install_chroot_commands:
    - "echo 'nameserver 8.8.8.8' | sudo tee /etc/resolv.conf"
    - "mkdir /usr/local/bin"
    - "curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 && chmod 700 get_helm.sh && ./get_helm.sh"
    - "rm -f /etc/resolv.conf"
```


:::note

Upgrading Harvester causes the changes to the OS in the `after-install-chroot` stage to be lost. You must also configure the `after-upgrade-chroot` stage to make your changes persistent across an upgrade. Refer to [Installing Packages During Installation and Upgrades](../advanced/installing-additional-software.md#installing-packages-during-installation-and-upgrades) before upgrading Harvester.

:::

### `os.hostname`

#### Definition

Set the system hostname. The installer will generate a random hostname if the user doesn't provide a value.

#### Example

```yaml
os:
  hostname: myhostname
```

### `os.modules`

#### Definition

A list of kernel modules to be loaded on start.

#### Example

```yaml
os:
  modules:
    - kvm
    - nvme
```

### `os.sysctls`

#### Definition

Kernel sysctl to set up on start. These are the typical configurations found in `/etc/sysctl.conf`.
Values must be specified as strings.

#### Example

```yaml
os:
  sysctls:
    kernel.printk: 4 4 1 7 # the YAML parser will read as a string
    kernel.kptr_restrict: "1" # force the YAML parser to read as a string
```

### `os.dns_nameservers`

#### Definition

**Fallback** DNS name servers to use if DNS is not configured by DHCP or in the OS.

#### Example

```yaml
os:
  dns_nameservers:
    - 8.8.8.8
    - 1.1.1.1
```

### `os.ntp_servers`

#### Definition

**Fallback** ntp servers to use if NTP is not configured elsewhere in the OS. Highly recommend to configure `os.ntp_servers` to avoid time synchronization issue between machines.

#### Example

```yaml
os:
  ntp_servers:
    - 0.suse.pool.ntp.org
    - 1.suse.pool.ntp.org
```

### `os.password`

#### Definition

The password for the default user, `rancher`. By default, there is no password for the `rancher` user.
If you set a password at runtime it will be reset on the next boot. The
value of the password can be clear text or an encrypted form. The easiest way to get this encrypted
form is to change your password on a Linux system and copy the value of the second field from
`/etc/shadow`. You can also encrypt a password using OpenSSL. For the encryption algorithms
supported by Harvester, please refer to the table below.

| Algorithm | Command | Support |
|:---:|:---:|:---:|
| SHA-512 | `openssl passwd -6` | Yes |
| SHA-256 | `openssl passwd -5` | Yes |
| MD5 | `openssl passwd -1` | Yes |
| MD5, Apache variant | `openssl passwd -apr1` | Yes |
| AIX-MD5 | `openssl passwd -aixmd5` | No |

#### Example

Encrypted:
```yaml
os:
  password: "$6$kZYUnRaTxNdg4W8H$WSEJydGWsNpaRbbbRdTDLJ2hDLbkizxSFGW2RtexlqG6njEATaGQG9ssztjaKDCsaNUPBZ1E1YdsvSLMAi/IO/"
```

Or clear text:

```yaml
os:
  password: supersecure
```

### `os.environment`

#### Definition

Environment variables to be set on K3s and other processes like the boot process.
Primary use of this field is to set the HTTP proxy.

#### Example

```yaml
os:
  environment:
    http_proxy: http://myserver
    https_proxy: http://myserver
```

:::note

This example sets the HTTP(S) proxy for **foundational OS components**.
To set up an HTTP(S) proxy for Harvester components such as fetching external images and backup to S3 services,
see [Settings/http-proxy](../advanced/settings.md#http-proxy).

:::

### `os.labels`

#### Definition

Specifies the labels to add to this node. If you use the `topology.kubernetes.io/zone` label to spread management nodes across zones, the witness node must also be assigned a zone label. For details, see [Witness Nodes and Topology Zones](../advanced/witness.md#witness-nodes-and-topology-zones).

#### Example

```yaml
os:
  labels:
    topology.kubernetes.io/zone: zone1
    foo: bar
    mylabel: myvalue
```

### `os.externalStorageConfig`

#### Definition

Setting that enables support for external storage devices (for example, storage area network (SAN) devices) that use multipath I/O (MPIO). In the multipath configuration (`multiPathConfig`), you can add devices to the blacklist and whitelist based on specific criteria: vendor, product names, or World Wide Identifiers (WWIDs).

When the setting is enabled, Harvester generates the `/etc/multipath.conf` file with the specified configuration, which the multipath daemon uses to manage storage devices.

#### Example

```yaml
os:
  externalStorageConfig:
    enabled: true
    multiPathConfig:
      blacklist:
      - vendor: "!QEMU"
        product: "!QEMU HARDDISK"
      blacklistWwids:
      - ".*"
      blacklistExceptions:
      - vendor: "DELL"
        product: "POWERVAULT"
      blacklistExceptionWwids:
      - "^0QEMU_QEMU_HARDDISK_disk[0-9]+"
```

This configuration generates the following `/etc/multipath.conf` file:

```conf
blacklist {
    device {
        vendor "!QEMU"
        product "!QEMU HARDDISK"
    }
    wwid ".*"
}

blacklist_exceptions {
    device {
        vendor "DELL"
        product "POWERVAULT"
    }
    wwid "^0QEMU_QEMU_HARDDISK_disk[0-9]+"
}
```

### `os.additionalKernelArguments`

#### Definition

Additional kernel parameters to be passed to the Linux kernel at boot time. These arguments are appended to the default kernel command line and can be used to enable specific kernel features, configure hardware settings, or modify kernel behavior. Common use cases include enabling multipath support, configuring hardware-specific settings, or debugging options.

#### Example

```yaml
os: 
  additionalKernelArguments: "multipath=on"
```

### `os.sshd`

#### Definition

Settings used to configure the OpenSSH Daemon (sshd). You can enable SFTP file transfer using the `sftp` setting. Post-installation SSH password authentication can be disabled using the `disable_password_auth` setting.

#### Example

```yaml
os:
  sshd:
    sftp: true  #  The SFTP subsystem is enabled.
    disable_password_auth: true  #  SSH password authentication is disabled.
```

:::note

If `disable_password_auth` is set to `true` and no [`os.ssh_authorized_keys`](#osssh_authorized_keys) are configured, all SSH access to the node will be disabled. In this case, console access is the only way to reach the node.

:::

---
<p>&nbsp;</p>

### `install.addons`

**Versions**: v1.2.0 and later

**Definition**: Setting that defines the default addon status. Harvester addons are disabled by default.

**Supported values**:
- `vm-import-controller` (chartName: harvester-vm-import-controller)
- `pcidevices-controller` (chartName: harvester-pcidevices-controller)
- `rancher-monitoring`
- `rancher-logging`
- `harvester-seeder`

**Example**:

```yaml
install:
  addons:
    rancher_monitoring:
      enabled: true
    rancher_logging:
      enabled: false
```

### `install.automatic`

**Definition**: Setting that forces the installer to skip the interactive steps in the installation process.

When enabled, the configuration is either retrieved from the value of `harvester.install.config_url` or defined individually using kernel parameters.

### `install.cluster_dns`

**Definition**: IP of the Harvester DNS service.

Use this setting to override the default DNS service IP (`10.53.0.10`).

:::info important

This IP must be within the range defined by the `cluster_service_cidr` setting.

:::

For [dual-stack IPv4-first](../networking/dual-stack.md) installations (experimental), specify an IPv4 address followed by an IPv6 address, separated by a comma. Each address must be within the service CIDR of the same address family. The default value is `10.53.0.10,fd53::a`.

**Example**:

```yaml
install:
  cluster_dns: 172.16.0.10
```

**Example (dual-stack)**:

```yaml
install:
  ip_families:
    - IPv4
    - IPv6
  cluster_dns: 10.53.0.10,fd53::a
```

### `install.cluster_pod_cidr`

**Definition**: CIDR block allocated for Harvester pods.

Use this setting to override the default pod CIDR (`10.52.0.0/16`).

For [dual-stack IPv4-first](../networking/dual-stack.md) installations (experimental), specify an IPv4 CIDR followed by an IPv6 CIDR, separated by a comma. The IPv6-first order is not supported. The default value is `10.52.0.0/16,fd52::/56`.

**Example**:

```yaml
install:
  cluster_pod_cidr: 172.16.0.0/16
```

**Example (dual-stack)**:

```yaml
install:
  ip_families:
    - IPv4
    - IPv6
  cluster_pod_cidr: 10.52.0.0/16,fd52::/56
```

### `install.cluster_service_cidr`

**Definition**: CIDR block allocated for Harvester services.

Use this setting to override the default service CIDR (`10.53.0.0/16`).

:::info important

If you change this CIDR, you must ensure that the cluster DNS IP (`install.cluster_dns`) is within this range.

:::

For [dual-stack IPv4-first](../networking/dual-stack.md) installations (experimental), specify an IPv4 CIDR followed by an IPv6 CIDR, separated by a comma. The IPv6-first order is not supported. The default value is `10.53.0.0/16,fd53::/112`.

**Example**:

```yaml
install:
  cluster_service_cidr: 172.22.0.0/16
```

**Example (dual-stack)**:

```yaml
install:
  ip_families:
    - IPv4
    - IPv6
  cluster_service_cidr: 10.53.0.0/16,fd53::/112
```

### `install.cordoned`

**Versions**: v1.9.0 and later

**Definition**: Setting that initializes the node in a [cordoned](../host/host.md#cordoning-a-node) state when joining an existing cluster.

This setting is useful when post-installation node configuration is required before scheduling workloads. Once the node is ready to host virtual machines, you can uncordon it using the Harvester UI or by running `kubectl uncordon <node-name>`.

You cannot use this setting when initializing the first node in the cluster or when configuring witness nodes.

**Default value**: `false`

**Example**:

```yaml
install:
  cordoned: true
```

:::note

Cordoned worker nodes are never considered for promotion to management nodes. When initially deploying a Harvester cluster, if the second and third nodes join with `install.cordoned = true`, they are not automatically promoted until you uncordon them.

:::

### `install.data_disk`

**Versions**: v1.0.1 and later

**Definition**: Default device for storing VM data.

When installing via PXE, use `/dev/disk/by-id/$id` or `/dev/disk/by-path/$path` to specify the storage device if the server contains multiple physical volumes.

**Default value**: Storage device configured in the setting `install.device`

**Example**:

```yaml
install:
  data_disk: /dev/sdb
```

### `install.skipLonghornDefaultDisk`

**Versions**: v1.10.0 and later

**Definition**: Fresh-install-only setting that skips automatic creation of the Longhorn default disk.

**Default value**: `false`

**Supported values**: `true` or `false`

When set to `true`, Harvester does not create or mount `HARV_LH_DEFAULT`. The remaining capacity on the installation disk is assigned to `COS_PERSISTENT`. Longhorn workloads and CRDs remain installed, but Harvester does not create `harvester-longhorn` or `vmstate-persistence`. The `data_disk` setting must be omitted; Harvester must not use or format that disk.

This setting does not repartition existing nodes, change existing Longhorn disks, or convert an existing cluster. Configure a Longhorn or external CSI StorageClass after installation before using storage-dependent features. For more information, see [Third-Party Storage Support](../advanced/csidriver.md).

**Example**:

```yaml
install:
  skipLonghornDefaultDisk: true
```

### `install.debug`

**Definition**: Setting that enables additional logging and debugging during installation.

### `install.device`

**Definition**: Device on which the Harvester OS is installed.

When installing via PXE, use `/dev/disk/by-id/$id` or `/dev/disk/by-path/$path` to specify the storage device if the server contains multiple physical volumes.

### `install.force_efi`

**Definition**: Setting that forces EFI installation even when EFI is not detected.

**Default value**: `false`

### `install.harvester.longhorn.default_settings.guaranteedInstanceManagerCPU`

**Versions**: v1.4.0 and later

**Definition**: Percentage of the total allocatable CPU on each node to be reserved for each Longhorn Instance Manager pod.

Using the default value is recommended for high system availability. When deploying single-node Harvester clusters, you can specify a value less than 12.

For more information about how to set the correct value, see [Guaranteed Instance Manager CPU](https://longhorn.io/docs/1.6.0/references/settings/#guaranteed-instance-manager-cpu) in the Longhorn documentation.

**Default value**: 12

**Supported values**: 0 to 12. All other values are considered 12.

**Example**:

```
  harvester:
    longhorn:
      default_settings:
        guaranteedInstanceManagerCPU: 6
```

### `install.harvester.longhorn.default_settings.storageReservedPercentageForDefaultDisk`

**Versions**: v1.7.0 and later

**Definition**: Percentage of disk space that will not be allocated to the default disk on each new Longhorn node.

Harvester creates a dedicated partition on the boot disk for the Longhorn default disk, so you do not need to reserve any space for it on the root disk.

**Default value**: 0

**Supported values**: 0 to 30. All other values are considered 30.

**Example**:

```
  harvester:
    longhorn:
      default_settings:
        storageReservedPercentageForDefaultDisk: 15
```

### `install.harvester.storage_class.replica_count`

**Versions**: v1.1.2 and later

**Definition**: Replica count of the default Harvester StorageClass `harvester-longhorn`.

Using the default value is recommended for high storage availability. When deploying single-node Harvester clusters, you must set the value to 1.

For more information, see [Default Replica Count](https://longhorn.io/docs/1.6.0/references/settings/#default-replica-count) in the Longhorn documentation.

**Default value**: 3

**Supported values**: 1 to 3. All other values are considered 3.

**Example**:

```yaml
install:
  harvester:
    storage_class:
      replica_count: 1
```

### `install.ip_families`

**Versions**: v1.10.0 and later

**Definition**: IP address families used by the node. Use this setting to install a [dual-stack IPv4-first](../networking/dual-stack.md) node.

:::note

Dual-stack IPv4-first networking is an *experimental* feature. For information about feature maturity, see [Feature Labels](../getting-started/document-conventions.md#feature-labels).

:::

**Default value**: `[IPv4]` (IPv4-only). If the setting is omitted or empty, the installer treats the installation as IPv4-only.

**Supported values**:

- `[IPv4]`: IPv4-only (single-stack)
- `[IPv4, IPv6]`: Dual-stack with IPv4 as the primary family

IPv6-first (`[IPv6, IPv4]`) and IPv6-only (`[IPv6]`) are not supported.

When you set `[IPv4, IPv6]`:

- IPv6 is enabled at the kernel level and on the management interface. The IPv6 address of the management interface is always assigned dynamically using SLAAC or DHCPv6, even when `install.management_interface.method` is `static`.
- [`install.cluster_pod_cidr`](#installcluster_pod_cidr), [`install.cluster_service_cidr`](#installcluster_service_cidr), and [`install.cluster_dns`](#installcluster_dns) must each specify an IPv4 value followed by an IPv6 value if you override the defaults.
- The Harvester Services use `ipFamilyPolicy: PreferDualStack`.

You must use the same setting for all nodes in the cluster.

**Example**:

```yaml
install:
  ip_families:
    - IPv4
    - IPv6
```

### `install.iso_url`

**Definition**: URL of ISO image to be downloaded and used to install Harvester when booting from the kernel or vmlinuz.

### `install.management_interface`

**Definition**: Network interfaces for the host machine.

Harvester uses the [systemd net naming scheme](https://www.freedesktop.org/software/systemd/man/systemd.net-naming-scheme.html). Ensure that the interface name is present on the target machine before installation.

**Fields**:
- `method`: Method used to assign an IP to the network. Supported values:
  - `dhcp`: Harvester requests an IP from the DHCP server.
  - `static`: IP and gateway addresses are manually assigned.
- `ip`: Static IP assigned to the network. This field is required when the value of `method` is `static`.
- `subnet_mask`: Subnet mask of the network. This field is required when the value of `method` is `static`.
- `gateway`: Gateway address assigned to the network. This field is required when the value of `method` is `static`.
- `interfaces`: Array of network interfaces. The installer combines the specified interfaces (slaves) into a single logical bonded interface.
  - `interfaces.name`: Name of a slave interface.
  - `interfaces.hwAddr`: Hardware MAC address of a slave interface. This field is optional.
- `bond_options`: Options for [bonded interfaces](https://www.kernel.org/doc/Documentation/networking/bonding.txt). When unspecified, the following options are used:
  - `mode`: Bond mode. The default value is `active-backup`.
  - `miimon`: MII link monitoring frequency in milliseconds. The default value is `100`.
- `mtu`: Maximum transmission unit (MTU) for the interface. The default value is `1500`.
- `vlan_id`: VLAN ID for the interface. The default value is `0`, which means that the interface is in untagged mode.

For more information, see [Change the MTU Value of `mgmt` After Installation](../networking/clusternetwork.md#change-the-mtu-value-of-mgmt-after-installation).

**Example**:

```yaml
install:
  mode: create
  management_interface:
    interfaces:
    - name: ens5
      hwAddr: "B8:CA:3A:6A:64:7D"  # Optional
    method: dhcp
    bond_options:
      mode: balance-tlb
      miimon: 100
    mtu: 1492
    vlan_id: 101
```
:::note

Physical switches connected to `bonded NIC` must be configured strictly as trunk ports. These ports must accept tagged traffic and send traffic tagged with the VLAN ID used by the VM network.

:::

### `install.mode`

**Definition**: Mode of installing Harvester.

**Supported values**:
- `create`: Create a new Harvester installation.
- `join`: Join an existing Harvester installation. You must specify the `server_url`.

**Example**:

```yaml
install:
  mode: create
```

### `install.no_format`

Definition: Setting that prevents partitioning and formatting of the installation disk.

### `install.persistent_partition_size`

**Definition**: Size of the partition COS_PERSISTENT in Gi or Mi.

This partition stores data such as system packages and container images. The minimum value is 150 Gi.

**Default value**: 150 Gi

**Example**:

```yaml
install:
  persistent_partition_size: 150Gi
```

### `install.poweroff`

**Definition**: Setting that shuts down (instead of rebooting) the server after installation.

### `install.rawdiskimagepath`

**Definition**: Setting that forces the installer to only install the Harvester hypervisor (without any configuration). You must enable `harvester.install.automatic` to use this setting.

### `install.role`

**Definition**: Role assigned to a node at the time of installation. When unspecified, Harvester assigns the `default` role.

- `default`: Allows a node to function as a management node or a worker node.
- `management`: Allows a node to be prioritized when Harvester promotes nodes to management nodes.
- `worker`: Restricts a node to being a worker node (never promoted to management node) in a specific cluster.
- `witness`: Restricts a node to acting as a witness node (functioning only as an etcd node) in a specific cluster. If you use zone labels in the cluster, the witness node must be assigned its own zone label. For more information, see [Witness Nodes and Topology Zones](../advanced/witness.md#witness-nodes-and-topology-zones).

### `install.silent`

> Definition: Reserved

### `install.skipchecks`

**Definition**: Setting that allows installation to proceed even if minimum requirements for production use are not met

The installer automatically checks if the hardware meets the [minimum requirements](./requirements/#hardware-requirements) for production use. When performing automated installation via [PXE Boot](./pxe-boot-install), if any of the checks fail, installation is stopped, and warnings are printed to the system console and saved to `/var/log/console.log` in the installation environment.

To override this behavior, set `install.skipchecks=true`. When set to `true`, warning messages are still saved to `/var/log/console.log`, but the installation proceeds even if hardware requirements for production use are not met.

**Default value**: `false`

**Example**:

```yaml
install:
  skipchecks: true
```

### `install.tty`

**Definition**: TTY device used for the console.

**Example**:

```yaml
install:
  tty: ttyS0,115200n8
```

### `install.vip`

**Definition**: VIP of the Harvester management endpoint.

After installation, you can access the Harvester UI at `https://<VIP>`.

### `install.vip_mode`

**Definition**: Mode of assigning the VIP.

**Supported values**:
- `dhcp`: Harvester sends DHCP requests to get the VIP. You must specify the hardware address using the `install.vip_hw_addr` field.
- `static`: Harvester uses a static VIP.

**Example**:

```yaml
install:
  vip: 192.168.0.100
  vip_mode: static
```

### `install.vip_hw_addr`

**Definition**: Hardware address corresponding to the VIP.

You must configure an on-premises DHCP server to offer the configured VIP. This field is required when the value of `install.vip_mode` is `dhcp`. For more information, see [Management Address](./management-address.md).

**Example**:

```yaml
install:
  vip: 10.10.0.19
  vip_mode: dhcp
  vip_hw_addr: 52:54:00:ec:0e:0b
```

### `install.webhooks`

**Definition**: Webhooks that allow you to receive notifications for certain installer-related events.

The installer sends HTTP requests to the specified URL. Multiple requests can be sent for a single event but if one request fails, the remaining requests are not sent.

**Fields**:

- `event`: Event type that triggers an HTTP action on the webhook.
  - `STARTED`: The installation has started.
  - `SUCCEEDED`: The installation was completed without errors.
  - `FAILED`: The installation was unsuccessful.
- `method`: HTTP method
- `url`: URL to which HTTP requests are sent
- `insecure`: When set to `true`, Harvester does not verify the server's certificate. The default value is `false`.
- `basicAuth`: When set to `true`, Harvester uses the "Basic" HTTP authentication scheme.
- `headers`: When set to `true`, custom headers are included in the HTTP requests. Headers such as `Content-Length` are automatically included.
- `payload`*: When set to `true`, payload data is sent with the HTTP requests. You may need to set the correct Content-Type header in the `headers` field to ensure that the server accepts the request.

**Example**:

```yaml
install:
  webhooks:
    - event: SUCCEEDED
      method: GET
      url: http://10.100.0.100/cblr/svc/op/nopxe/system/{{.Hostname}}
    - event: STARTED
      method: GET
      url: https://10.100.0.100/started/{{.Hostname}}
      insecure: true
      basicAuth:
        user: admin
        password: p@assword
    - event: FAILED
      method: POST
      url: http://10.100.0.100/record
      headers:
        Content-Type:
           - 'application/json; charset=utf-8'
      payload: |
        {
          "host": "{{.Hostname}}",
          "device": "hd"
        }
```

### `install.wipedisks`

(Removed in 1.5.0. See [`install.wipe_all_disks`](#installwipe_all_disks) and [`install.wipe_disks_list`](#installwipe_disks_list))

**Definition**: Setting that clears all disk partitions on the host using the `sgdisk` command.

### `install.wipe_all_disks`

Definition: Setting that clears all disk partitions with the `COS_OEM` labels on the host using the `sgdisk` command.

Example:

```yaml
install:
  wipe_all_disks: true
```

### `install.wipe_disks_list`

Definition: Setting that clears a list of disk partitions with the `COS_OEM` labels on the host using the `sgdisk` command.

Example:

```yaml
install:
  wipe_disks_list:
    - /dev/sda
    - /dev/sdb
```

### `install.with-net-images`

**Definition**: Setting that determines if images are pulled from the internet after installation.

The value of this field is typically derived from the kernel parameter `harvester.install.with_net_images`. When the value is `true`, Harvester does not preload images packaged in the installation medium, and instead pulls images from the internet when necessary.

---
<p>&nbsp;</p>

### `system_settings`

#### Definition

You can overwrite the default Harvester system settings by configuring `system_settings`.
See the [Settings](../advanced/settings.md) page for additional information and the list of all the options.

:::note

Overwriting system settings only works when Harvester is installed in "create" mode.
If you install Harvester in "join" mode, this setting is ignored.
Installing in "join" mode will adopt the system settings from the existing Harvester system.

:::

#### Example

The example below overwrites `containerd-registry`, `http-proxy` and `ui-source` settings. The values must be a `string`.

```yaml
system_settings:
  containerd-registry: '{"Mirrors": {"docker.io": {"Endpoints": ["https://myregistry.local:5000"]}}, "Configs": {"myregistry.local:5000": {"Auth": {"Username": "testuser", "Password": "testpassword"}, "TLS": {"InsecureSkipVerify": false}}}}'
  http-proxy: '{"httpProxy": "http://my.proxy", "httpsProxy": "https://my.proxy", "noProxy": "some.internal.svc"}'
  ui-source: auto
```

---
<p>&nbsp;</p>

### `sans` (Subject Alternative Names)

#### Definition

Additional hostnames and IP addresses (IPv4 or IPv6) that are to be associated with the public key in a server's TLS certificate.

#### Example

`example.com` is added as a Subject Alternative Name.

```yaml
sans:
  - example.com
```

To validate this, you can print the certificate information and search for `example.com` in the `X509v3 Subject Alternative Name` field.

```
> openssl x509 -in /var/lib/rancher/rke2/server/tls/serving-kube-apiserver.crt -text -noout
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number: 927360019122894648 (0xcdea50626b83738)
        Signature Algorithm: ecdsa-with-SHA256
        Issuer: CN = rke2-server-ca@1740650146
        Validity
            Not Before: Feb 27 09:55:46 2025 GMT
            Not After : Feb 27 09:55:46 2026 GMT
        Subject: CN = kube-apiserver
        Subject Public Key Info:
            Public Key Algorithm: id-ecPublicKey
                Public-Key: (256 bit)
                pub:
                    04:23:6a:e5:22:52:d0:82:3b:48:64:e4:1c:72:11:
                    c9:b4:96:b5:ae:de:82:a3:e3:a5:fe:e5:b3:21:04:
                    43:32:f6:f2:7e:54:73:99:e9:65:80:07:82:54:fb:
                    33:45:b7:e1:4a:1e:30:4f:be:7f:b8:60:cc:86:54:
                    f6:39:0c:7d:94
                ASN1 OID: prime256v1
                NIST CURVE: P-256
        X509v3 extensions:
            X509v3 Key Usage: critical
                Digital Signature, Key Encipherment
            X509v3 Extended Key Usage:
                TLS Web Server Authentication
            X509v3 Authority Key Identifier:
                keyid:02:33:86:86:97:C3:32:3C:16:E0:C6:66:19:59:0B:93:C9:A0:5B:B5

            X509v3 Subject Alternative Name:
                DNS:kubernetes, DNS:kubernetes.default, DNS:kubernetes.default.svc, DNS:kubernetes.default.svc.cluster.local, DNS:example.com, DNS:localhost, DNS:harvester-node-0, IP Address:192.168.3.131, IP Address:127.0.0.1, IP Address:0:0:0:0:0:0:0:1, IP Address:192.168.3.30, IP Address:10.53.0.1
    Signature Algorithm: ecdsa-with-SHA256
         30:46:02:21:00:af:b7:81:97:f4:d1:fe:bb:62:a1:46:48:30:
         ab:e8:02:ae:32:44:d8:cb:96:87:e5:85:33:ce:7c:83:cb:c7:
         48:02:21:00:ac:93:b4:62:f6:65:0a:42:8b:9c:69:51:54:47:
         6a:1d:12:96:4a:bd:e9:5e:4e:eb:a4:55:a2:39:bd:b3:48:80
```
