---
sidebar_position: 5
sidebar_label: Harvester CSI Driver
title: "Harvester CSI Driver"
keywords:
  - Harvester
  - harvester
  - Rancher Integration
---

<head>
  <link rel="canonical" href="https://docs.harvesterhci.io/v1.9/rancher/csi-driver"/>
</head>

The Harvester Container Storage Interface (CSI) Driver provides a standard CSI interface used by guest Kubernetes clusters in Harvester. It connects to the host cluster and hot-plugs host volumes to the virtual machines (VMs) to provide native storage performance.

:::info important

The Harvester CSI Driver lifecycle is managed independently of the underlying Harvester cluster. Before installing or upgrading the driver on a guest cluster, review the **Harvester CCM & CSI Drivers** section of the [Support Matrix](https://www.suse.com/suse-harvester/support-matrix/all-supported-versions/harvester-v1-8-x/) to confirm that your target driver and Harvester cluster versions are compatible.

:::

The Harvester CSI driver supports the following features:

| Harvester CSI Driver Version | Harvester Version | Storage Tiering | RWX Volumes | Online Resizing | Third-Party Storage (RWO) | Volume Snapshots | Volume Backups |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0.1.15 | All versions | &#10004; | &#10006; | &#10006; | &#10006; | &#10006; | &#10006; |
| 0.1.20 | v1.4 and later | &#10004; | &#10004; | &#10006; | &#10006; | &#10006; | &#10006; |
| 0.1.24 | v1.6 and later | &#10004; | &#10004; | &#10004; | &#10004; | &#10006; | &#10006;
| 0.1.25 | v1.7 and later | &#10004; | &#10004; | &#10004; | &#10004; | &#10004; | &#10006; |
| 0.1.28 | v1.8 and later | &#10004; | &#10004; | &#10004; | &#10004; | &#10004; | &#10004; |

**Volume limits and guest node capacity**

For **ReadWriteOnce (RWO)** volumes, the Harvester CSI Driver hotplugs underlying persistent volumes directly to virtual machines acting as guest nodes.

KubeVirt enforces a hard limit of 256 volumes per virtual machine instance, including non-CSI disks such as the root disk and cloud-init disk. Consequently, a single guest node can realistically host a maximum of 256 CSI volumes.

If too many PVC-dependent workloads are scheduled on the same guest node, volume attachment will fail with the error `VM Schema Invalid: Max Disk Limit (256) Exceeded on Guest Cluster`.

To prevent this issue, distribute PVC-dependent workloads across multiple guest nodes or add guest worker nodes.

:::caution

A [known issue](https://github.com/harvester/harvester/issues/6849) in v0.1.20 of the Harvester CSI driver causes volumes to get stuck when the host cluster is running a Harvester version that was released before v1.4.0.

This issue was fixed in v0.1.21. If your system is affected, you can follow the suggested [workaround](https://github.com/harvester/harvester/issues/6849#issuecomment-2462545795).

| Harvester CSI Driver Version | Harvester Version  | Affected |
| ---------------------------- | ------------------ | -------- |
| v0.1.21 and later            | All versions       | No       |
| v0.1.20                      | v1.4.0 and later   | No       |
| v0.1.20                      | v1.3.2 and earlier | Yes      |
| v0.1.18 and earlier          | All versions       | No       |

:::

## Deploying

### Prerequisites

- The Kubernetes cluster is built on top of Harvester virtual machines.
- The Harvester virtual machines that run as guest Kubernetes nodes are in the same namespace.
- Starting with v0.1.25, if you install the CSI driver without enabling the Harvester cloud provider, ensure that [Volume Snapshots](./csi-driver.md#volume-snapshots) are properly installed; otherwise, the chart installation will fail.

:::note

Currently, the Harvester CSI driver only supports single-node read-write(RWO) volumes. Please follow the [issue #1992](https://github.com/harvester/harvester/issues/1992) for future multi-node `read-only`(ROX) and `read-write`(RWX) support.

:::

### Deploying with Harvester RKE2 node driver

When spinning up a Kubernetes cluster using Rancher RKE2 node driver, the Harvester CSI driver will be deployed automatically when Harvester cloud provider is selected.

![select-harvester-cloud-provider](/img/v1.2/rancher/rke2-cloud-provider.png)

### Install CSI driver manually in the RKE2 cluster

If you prefer to install the Harvester CSI driver without enabling the Harvester cloud provider, you can refer to the following steps:

#### Prerequisites of manual install

Ensure that you have the following prerequisites in place:
- You have `kubectl` and `jq` installed on your system.
- You have the `kubeconfig` file for your bare-metal Harvester cluster. You can find the `kubeconfig` file from one of the Harvester management nodes in the `/etc/rancher/rke2/rke2.yaml` path.
    ```shell
    export KUBECONFIG=/path/to/your/harvester-kubeconfig
    ```

Perform the following steps to deploy the Harvester CSI driver manually:
#### Deploy Harvester CSI driver

:::note

The legacy Bash script method (`generate_addon_csi.sh`) is deprecated starting in Harvester v1.10 and Harvester CSI Driver v0.1.32. Use the [Harvester API](https://docs.harvesterhci.io/v1.10/rancher/cloud-provider/#generate-the-cloud-config-for-harvester-cloud-provider) instead to ensure long-term compatibility.

Before using the generated cloud-init user data, ensure the `permissions` field is set to `0600` for each `cloud-config` file.

:::

1. Generate the `cloud-config` file using the [`generate_addon_csi.sh`](https://raw.githubusercontent.com/harvester/harvester-csi-driver/113ba905aa34330511e566bf6fb344f08d31ac76/deploy/generate_addon_csi.sh) script from the [harvester/harvester-csi-driver](https://github.com/harvester/harvester-csi-driver) repository.

   `<serviceaccount name>` usually corresponds to your guest cluster name, and `<namespace>` should match the machine pool's namespace.

   ```shell
   ./generate_addon_csi.sh <serviceaccount name> <namespace> RKE2
   ```
    ![](/img/v1.1/rancher/creating_guest_cluster.png)

    The generated output will be similar to the following one:
    ```shell
    ########## cloud-config ############
    apiVersion: v1
    clusters:
    - cluster: <token>
        server: https://<YOUR HOST HARVESTER VIP>:6443
      name: default
    contexts:
    - context:
        cluster: default
        namespace: default
        user: rke2-guest-01-default-default
      name: rke2-guest-01-default-default
    current-context: rke2-guest-01-default-default
    kind: Config
    preferences: {}
    users:
    - name: rke2-guest-01-default-default
      user:
        token: <token>

    ########## cloud-init user data ############
    write_files:
      - encoding: b64
        content: YXBpVmVyc2lvbjogdjEKY2x1c3RlcnM6Ci0gY2x1c3RlcjoKICAgIGNlcnRpZmljYXRlLWF1dGhvcml0eS1kYXRhOiBMUzB0TFMxQ1JVZEpUaUJEUlZKVVNVWkpRMEZVUlMwdExTMHRDazFKU1VKbFZFTkRRVklyWjBGM1NVSkJaMGxDUVVSQlMwSm5aM0ZvYTJwUFVGRlJSRUZxUVd0TlUwbDNTVUZaUkZaUlVVUkVRbXg1WVRKVmVVeFlUbXdLWTI1YWJHTnBNV3BaVlVGNFRtcG5NVTE2VlhoT1JGRjNUVUkwV0VSVVNYcE5SRlY1VDFSQk5VMVVRVEJOUm05WVJGUk5lazFFVlhsT2FrRTFUVlJCTUFwTlJtOTNTa1JGYVUxRFFVZEJNVlZGUVhkM1dtTnRkR3hOYVRGNldsaEtNbHBZU1hSWk1rWkJUVlJaTkU1VVRURk5WRkV3VFVSQ1drMUNUVWRDZVhGSENsTk5ORGxCWjBWSFEwTnhSMU5OTkRsQmQwVklRVEJKUVVKSmQzRmFZMDVTVjBWU2FsQlVkalJsTUhFMk0ySmxTSEZEZDFWelducGtRa3BsU0VWbFpHTUtOVEJaUTNKTFNISklhbWdyTDJab2VXUklNME5ZVURNeFZXMWxTM1ZaVDBsVGRIVnZVbGx4YVdJMGFFZE5aekpxVVdwQ1FVMUJORWRCTVZWa1JIZEZRZ292ZDFGRlFYZEpRM0JFUVZCQ1owNVdTRkpOUWtGbU9FVkNWRUZFUVZGSUwwMUNNRWRCTVZWa1JHZFJWMEpDVWpaRGEzbEJOSEZqYldKSlVESlFWVW81Q2xacWJWVTNVV2R2WjJwQlMwSm5aM0ZvYTJwUFVGRlJSRUZuVGtsQlJFSkdRV2xCZUZKNU4xUTNRMVpEYVZWTVdFMDRZazVaVWtWek1HSnBZbWxVSzJzS1kwRnhlVmt5Tm5CaGMwcHpMM2RKYUVGTVNsQnFVVzVxZEcwMVptNTZWR3AxUVVsblRuTkdibFozWkZRMldXWXpieTg0ZFRsS05tMWhSR2RXQ2kwdExTMHRSVTVFSUVORlVsUkpSa2xEUVZSRkxTMHRMUzBLCiAgICBzZXJ2ZXI6IGh0dHBzOi8vMTkyLjE2OC4wLjEzMTo2NDQzCiAgbmFtZTogZGVmYXVsdApjb250ZXh0czoKLSBjb250ZXh0OgogICAgY2x1c3RlcjogZGVmYXVsdAogICAgbmFtZXNwYWNlOiBkZWZhdWx0CiAgICB1c2VyOiBya2UyLWd1ZXN0LTAxLWRlZmF1bHQtZGVmYXVsdAogIG5hbWU6IHJrZTItZ3Vlc3QtMDEtZGVmYXVsdC1kZWZhdWx0CmN1cnJlbnQtY29udGV4dDogcmtlMi1ndWVzdC0wMS1kZWZhdWx0LWRlZmF1bHQKa2luZDogQ29uZmlnCnByZWZlcmVuY2VzOiB7fQp1c2VyczoKLSBuYW1lOiBya2UyLWd1ZXN0LTAxLWRlZmF1bHQtZGVmYXVsdAogIHVzZXI6CiAgICB0b2tlbjogZXlKaGJHY2lPaUpTVXpJMU5pSXNJbXRwWkNJNklreGhUazQxUTBsMWFsTnRORE5TVFZKS00waE9UbGszTkV0amNVeEtjM1JSV1RoYVpUbGZVazA0YW1zaWZRLmV5SnBjM01pT2lKcmRXSmxjbTVsZEdWekwzTmxjblpwWTJWaFkyTnZkVzUwSWl3aWEzVmlaWEp1WlhSbGN5NXBieTl6WlhKMmFXTmxZV05qYjNWdWRDOXVZVzFsYzNCaFkyVWlPaUprWldaaGRXeDBJaXdpYTNWaVpYSnVaWFJsY3k1cGJ5OXpaWEoyYVdObFlXTmpiM1Z1ZEM5elpXTnlaWFF1Ym1GdFpTSTZJbkpyWlRJdFozVmxjM1F0TURFdGRHOXJaVzRpTENKcmRXSmxjbTVsZEdWekxtbHZMM05sY25acFkyVmhZMk52ZFc1MEwzTmxjblpwWTJVdFlXTmpiM1Z1ZEM1dVlXMWxJam9pY210bE1pMW5kV1Z6ZEMwd01TSXNJbXQxWW1WeWJtVjBaWE11YVc4dmMyVnlkbWxqWldGalkyOTFiblF2YzJWeWRtbGpaUzFoWTJOdmRXNTBMblZwWkNJNkltTXlZak5sTldGaExUWTBNMlF0TkRkbU1pMDROemt3TFRjeU5qWXpNbVl4Wm1aaU5pSXNJbk4xWWlJNkluTjVjM1JsYlRwelpYSjJhV05sWVdOamIzVnVkRHBrWldaaGRXeDBPbkpyWlRJdFozVmxjM1F0TURFaWZRLmFRZmU1d19ERFRsSWJMYnUzWUVFY3hmR29INGY1VnhVdmpaajJDaWlhcXB6VWI0dUYwLUR0cnRsa3JUM19ZemdXbENRVVVUNzNja1BuQmdTZ2FWNDhhdmlfSjJvdUFVZC04djN5d3M0eXpjLVFsTVV0MV9ScGJkUURzXzd6SDVYeUVIREJ1dVNkaTVrRWMweHk0X0tDQ2IwRHQ0OGFoSVhnNlMwRDdJUzFfVkR3MmdEa24wcDVXUnFFd0xmSjdEbHJDOFEzRkNUdGhpUkVHZkUzcmJGYUdOMjdfamR2cUo4WXlJQVd4RHAtVHVNT1pKZUNObXRtUzVvQXpIN3hOZlhRTlZ2ZU05X29tX3FaVnhuTzFEanllbWdvNG9OSEpzekp1VWliRGxxTVZiMS1oQUxYSjZXR1Z2RURxSTlna1JlSWtkX3JqS2tyY3lYaGhaN3lTZ3o3QQo=
        owner: root:root
        path: /var/lib/rancher/rke2/etc/config-files/cloud-provider-config
        permissions: '0600'
    ```

1. Copy and paste the `cloud-init user data` content to **Machine Pools** > **Show Advanced** > **User Data**.
   ![](/img/v1.2/rancher/cloud-config-userdata.png)

   The `cloud-provider-config` file will be created after you apply the cloud-init user data above. You can find it on the guest Kubernetes nodes at the path `/var/lib/rancher/rke2/etc/config-files/cloud-provider-config`.

1. Configure the **Cloud Provider** either to **Default - RKE2 Embedded** or **External**.

    ![](/img/v1.2/rancher/non-harvester-cloud-provider.png)

1. Select **Create** to create your RKE2 cluster.
1. Once the RKE2 cluster is ready, install the **Harvester CSI Driver** chart from the Rancher marketplace. You do not need to change the **cloud-config** path  by default.

    ![](/img/v1.2/rancher/install_csi_rancher_marketplace.png)

    ![](/img/v1.2/rancher/donot_change_cloud_config_path.png)

:::note

If you prefer not to install the Harvester CSI driver using Rancher
(**Apps** > **Charts**), you can use [Helm](https://helm.sh) instead.
The Harvester CSI driver is [packaged as a Helm chart](
https://github.com/harvester/charts/tree/master/charts/harvester-csi-driver).
For more information, see https://charts.harvesterhci.io.

:::

By following the above steps, you should be able to see those CSI driver pods are up and running on the `kube-system` namespace, and you can verify it by provisioning a new PVC using the default StorageClass `harvester` on your RKE2 cluster.

### Deploying with Harvester K3s node driver

You can follow the [Deploy Harvester CSI Driver](./csi-driver.md#deploy-harvester-csi-driver) steps described in the RKE2 section.

The only difference is in generating the `cloud-init` config where you need to specify the provider type as `k3s`:

```shell
./generate_addon_csi.sh <serviceaccount name> <namespace> k3s
```

## Customize the Default StorageClass

The Harvester CSI driver provides the interface for defining the default StorageClass. If the default StorageClass in unspecified, the Harvester CSI driver uses the default StorageClass of the host Harvester cluster.

You can use the parameter `host-storage-class` to customize the default StorageClass.

1. Create a StorageClass for the host Harvester cluster.

    Example:
    ![](/img/v1.3/rancher/create-new-sc.png)

1. Deploy the CSI driver with the parameter `host-storage-class`.

    Example:
    ![](/img/v1.3/rancher/deploy-csi-driver-with-host-storage-class.png)

1. Verify that the Harvester CSI driver is ready.

    1. On the **PersistentVolumeClaims** screen, create a PVC. Select **Use a Storage Class to provision a new Persistent Volume** and specify the StorageClass you created.

        Example:
        ![](/img/v1.3/rancher/create-volume-with-harvester-csi-driver.png)

    2. Once the PVC is created, note the name of the provisioned volume and verify that the status is **Bound**.

        Example:
        ![](/img/v1.3/rancher/check-volume-and-pvc-name.png)

    3. On the **Volumes** screen, verify that the volume was provisioned using the StorageClass that you created.

        Example:
        ![](/img/v1.3/rancher/check-pvc-name-on-host-harvester-volume-page.png)

## Passthrough Custom StorageClass

Beginning with Harvester CSI driver v0.1.15, it's possible to create a PersistentVolumeClaim (PVC) using a different Harvester StorageClass on the guest Kubernetes Cluster.

:::note

A compatible Harvester CSI driver is built-in out of the box in each supported RKE2 version.

:::

### Prerequisites

Add the following prerequisites to your Harvester cluster to ensure the Harvester CSI driver displays error messages correctly. Proper RBAC settings are essential for error message visibility, especially when creating a PVC with a non-existent StorageClass, as shown in the image below:

![](/img/v1.2/rancher/error_event_csi_driver.png)

Follow these steps to set up **RBAC** for error message visibility:

1. Create a new `clusterrole` named `harvesterhci.io:csi-driver` using the following manifest.

    ```
    apiVersion: rbac.authorization.k8s.io/v1
    kind: ClusterRole
    metadata:
      labels:
        app.kubernetes.io/component: apiserver
        app.kubernetes.io/name: harvester
        app.kubernetes.io/part-of: harvester
      name: harvesterhci.io:csi-driver
    rules:
    - apiGroups:
      - storage.k8s.io
      resources:
      - storageclasses
      verbs:
      - get
      - list
      - watch
    ```

1. Create a new `clusterrolebinding` associated with the `clusterrole` above with the relevant `serviceaccount` using the following manifest.

    ```
    apiVersion: rbac.authorization.k8s.io/v1
    kind: ClusterRoleBinding
    metadata:
      name: <namespace>-<serviceaccount name>
    roleRef:
      apiGroup: rbac.authorization.k8s.io
      kind: ClusterRole
      name: harvesterhci.io:csi-driver
    subjects:
    - kind: ServiceAccount
      name: <serviceaccount name>
      namespace: <namespace>
    ```

    Make sure the `serviceaccount name` and `namespace` match your cloud provider settings. Perform the following steps to retrieve these details.

    1. Find the `rolebinding` associated with your cloud provider:

        ```
        $ kubectl get rolebinding -A |grep harvesterhci.io:cloudprovider
        default                                 default-rke2-guest-01                                ClusterRole/harvesterhci.io:cloudprovider             7d1h
        ```

    1. Extract the `subjects` information from this `rolebinding`:

        ```
        $ kubectl get rolebinding default-rke2-guest-01 -n default -o yaml |yq -e '.subjects'
        ```

    1. Identify the `ServiceAccount` information:

        ```
        - kind: ServiceAccount
          name: rke2-guest-01
          namespace: default
        ```

### Deploying
Now you can create a new StorageClass that you intend to use in your guest Kubernetes cluster.

1. For administrators, you can create a desired [StorageClass](../advanced/storageclass.md) (e.g., named **replica-2**) in your bare-metal Harvester cluster.

    ![](/img/v1.2/rancher/sc-replica-2.png)

1. Then, on the guest Kubernetes cluster, create a new StorageClass associated with the StorageClass named **replica-2** from the Harvester Cluster:

    ![](/img/v1.2/rancher/downstream-cluster-sc-creation.png)

    :::note

    - When choosing a **Provisioner**, select **Harvester (CSI)**. The **Host StorageClass** parameter should match the StorageClass name created on the Harvester Cluster.
    - For guest Kubernetes owners, you may request that the Harvester cluster administrator create a new StorageClass.
    - If you leave the `Host StorageClass` field empty, the default StorageClass of the Harvester cluster will be used.

    :::

1. You can now create a PVC based on this new **StorageClass**, which utilizes the **Host StorageClass** to provision volumes on the bare-metal Harvester cluster.

## RWX Volumes Support

### Prerequisites

- Harvester v1.4 or later is installed on the host cluster.

- The [`rwx-network`](../advanced/rwxnetwork.md) setting is configured on the Harvester cluster.

  To prevent IP conflicts with guest cluster virtual machines, use the **exclude** field to reserve their IP addresses:

  - If `share-storage-network` is `true`: configure the **exclude** field in the [storage network](../advanced/storagenetwork.md) setting.
  - If using a dedicated RWX network, `share-storage-network: false` with a `network` specified: configure the **exclude** field in the `rwx-network` setting.

- You have created an RWX StorageClass on the host Harvester cluster.

  On the **Storage Class: Create** screen, click **Edit as YAML** and specify the following:
  ```
  kind: StorageClass
  apiVersion: storage.k8s.io/v1
  metadata:
    name: longhorn-rwx
  provisioner: driver.longhorn.io
  allowVolumeExpansion: true
  reclaimPolicy: Delete
  volumeBindingMode: Immediate
  migratable: false # Must be empty or set to `false` when using standard RWX filesystem volumes
  parameters:
    numberOfReplicas: "3"
    staleReplicaTimeout: "2880"
    fromBackup: ""
    fsType: "ext4"
    nfsOptions: "vers=4.2,noresvport,softerr,timeo=600,retrans=5"
  ```

  :::info important

  To use standard RWX filesystem volumes, the `migratable` parameter must be empty or explicitly set to `false`.

  :::

  ![](/img/v1.4/rancher/create-rwx-sc-host-cluster-01.png)

  ![](/img/v1.4/rancher/create-rwx-sc-host-cluster-02.png)

  ![](/img/v1.4/rancher/create-rwx-sc-host-cluster-03.png)

- The role-based access control (RBAC) settings are up-to-date.

  [RBAC authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) uses a specific Kubernetes API group to drive authorization decisions regarding access to computer or network resources.

  The Harvester CSI driver requires the new RBAC settings to support RWX volumes. To check the RBAC settings, run the command `kubectl get clusterrole harvesterhci.io:csi-driver -o yaml`.

    ```
    # kubectl get clusterrole harvesterhci.io:csi-driver -o yaml
    apiVersion: rbac.authorization.k8s.io/v1
    kind: ClusterRole
    metadata:
    ...
      name: harvesterhci.io:csi-driver
    ...
    rules:
    - apiGroups:
      - storage.k8s.io
      resources:
      - storageclasses
      verbs:
      - get
      - list
      - watch
    - apiGroups:
      - harvesterhci.io
      resources:
      - networkfilesystems
      - networkfilesystems/status
      verbs:
      - '*'
    - apiGroups:
      - longhorn.io
      resources:
      - volumes
      - volumes/status
      verbs:
      - get
      - list
    ```

- The networkfs-manager pods are running.

  To check the status of the networkfs-manager pods, run the command `kubectl get pods -n harvester-system | grep networkfs-manager`.

  Example:

  ```
  # kubectl get pods -n harvester-system | grep networkfs-manager
  harvester-networkfs-manager-2pxhm                       1/1     Running     4 (34m ago)    3h41m
  harvester-networkfs-manager-8tst2                       1/1     Running     4 (37m ago)    3h41m
  harvester-networkfs-manager-xvkgp                       1/1     Running     4 (37m ago)    3h41m
  ```

- The VM must have two interfaces. The first one is the default network interface for cluster/external networking. The second one must be in a network which can connect to the storage/rwx network.

  The NAD **default/vlan101** is used for the storage/rwx network.

  ![](/img/v1.5/rancher/create-guest-cluster-with-two-nics.png)

- The Harvester CSI driver version is v0.1.20 or later.

  ![](/img/v1.4/rancher/harvester-csi-driver-version.png)

- The NFS client is installed on each node in the guest cluster.

  Run any of the following commands to install the NFS client.

  - Debian and Ubuntu: `apt-get install -y nfs-common`
  
  - CentOS and RHEL: `yum install -y nfs-utils`

  - SUSE and OpenSUSE: `zypper install -y nfs-client`

- An IP is manually assigned to the storage/rwx network interface.

  You can assign any of the reserved IPs using the following commands:
  
  ```
  $ ip link set <storage/rwx network nic> up
  $ ip a add <reserved IP> dev <storage/rwx network nic>
  ```

  :::info important

  An IP that is assigned using the given commands does not persist after a reboot. To make the IP persistent, you must add it to the network configuration file of your guest operating system.

  :::

### Usage

1. Create a new StorageClass on the guest cluster.

  On the **StorageClass: Create** screen, add a **Host Storage Class** parameter and specify the RWX StorageClass that you created on the host Harvester cluster.  
  
  ![](/img/v1.4/rancher/new-sc-associated-with-rwx.png)

1. Create an RWX PersistentVolumeClaim (PVC).

  On the **PersistentVolumeClaim: Create** screen, configure the following settings:
  
  - **Volume Claim** tab: Specify the new StorageClass.
  - **Customize** tab: Select **Many Nodes Read-Write**.

  ![](/img/v1.4/rancher/create-rwx-pvc-01.png)

  ![](/img/v1.4/rancher/create-rwx-pvc-02.png)

1. Verify that the RWX PVC was created successfully.

  ![](/img/v1.4/rancher/check-rwx-pvc.png)

1. Create two pods.

  On the **Pod: Create** screen, specify the RWX PVC.

  ![](/img/v1.4/rancher/create-pod-with-rwx-pvc-01.png)

  ![](/img/v1.4/rancher/create-pod-with-rwx-pvc-02.png)

  ![](/img/v1.4/rancher/create-pod-with-rwx-pvc-03.png)

:::note

You can follow the same steps to create an RWX PVC on the guest cluster and then use it on pods that require RWX volumes.

:::

## Online Volume Resizing

If the underlying storage provider supports [online volume expansion](../volume/edit-volume.md#online-volume-expansion), you can expand a ReadWriteOnce (RWO) volume in the guest cluster even while it is attached to a running workload.

### Prerequisites

- Harvester v1.6 or later
- Harvester CSI Driver v0.1.24 or later

## Volume Snapshots

Starting with **v0.1.25**, the Harvester CSI Driver supports [volume snapshots](https://kubernetes.io/docs/concepts/storage/volume-snapshots/), providing point-in-time snapshot and restoration capabilities for workloads running on guest Kubernetes clusters.

### Prerequisites

- Harvester v1.7 or later
- Harvester CSI Driver v0.1.25 or later
- The CSI snapshot controller and the required manifests are properly deployed on the guest cluster. (These components are deployed by default on RKE2.)

### Enabling Volume Snapshots on Guest Clusters

The volume snapshot feature depends on the snapshot controller and its associated CRDs. Both the controller and the CRDs operate independently of any specific CSI driver. 

Kubernetes distributions such as RKE2 typically bundle and automatically deploy these components. If your distribution does not, you must manually install them on each guest cluster.

1. Download the required components from the [`kubernetes-csi/external-snapshotter`](https://github.com/kubernetes-csi/external-snapshotter) repository.

    For example, to use v8.5.0, you must download the files from the following directories:

    - Snapshot CRDs: `client/config/crd`
    - Snapshot controller: `deploy/kubernetes/snapshot-controller`

    :::info important

    You must use matching versions for the CRDs and the controller to guarantee API compatibility.

    :::

1. In the snapshot controller YAML files, update the namespace with a value that matches your environment.

    For example, on a standard Kubernetes cluster, change the namespace from `default` to `kube-system`. Ensure that you change both the workload namespace and the target namespace in the `ClusterRoleBinding` configurations.

1. Install the snapshot CRDs.

    ```bash
    kubectl create -k client/config/crd
    ```

1. Install the snapshot controller.

    ```bash
    kubectl create -k deploy/kubernetes/snapshot-controller
    ```

1. Verify that the snapshot CRDs are available on the cluster.

    ```bash
    kubectl get crd | grep snapshot.storage.k8s.io
    ```

1. Apply a VolumeSnapshotClass manifest.

    Example:

    ```yaml
    apiVersion: snapshot.storage.k8s.io/v1
    deletionPolicy: Delete
    driver: driver.harvesterhci.io
    kind: VolumeSnapshotClass
    metadata:
      name: harvester-snap
    ```

## Volume Backups

Starting with **v0.1.28**, the Harvester CSI Driver supports remote volume backup and restore for guest Kubernetes clusters. This feature allows you to create a backup of a PVC to the Harvester backup target, and then restore it in the same guest cluster or a different guest cluster that uses the same Harvester cluster.

### Prerequisites

- Harvester v1.8 or later
- Harvester CSI Driver v0.1.28 or later
- The CSI snapshot controller and the required manifests are properly deployed on the guest cluster.
- A backup target is configured and ready on the Harvester cluster.
- The CSI snapshot controller and the required CRDs are deployed on the guest cluster.

On RKE2, use the following commands to verify the status of the CSI snapshot controller and the required CRDs:

```sh
$ kubectl  -n kube-system get po -lapp.kubernetes.io/name=rke2-snapshot-controller    
NAME                                       READY   STATUS    RESTARTS      AGE
rke2-snapshot-controller-858d65d54-nvlfq   1/1     Running   0             5d17h

$ kubectl get crd --show-labels | grep -i volumesnapshot                         
volumesnapshotclasses.snapshot.storage.k8s.io                     2026-04-16T23:26:24Z   app.kubernetes.io/managed-by=Helm
volumesnapshotcontents.snapshot.storage.k8s.io                    2026-04-16T23:26:24Z   app.kubernetes.io/managed-by=Helm
volumesnapshots.snapshot.storage.k8s.io                           2026-04-16T23:26:24Z   app.kubernetes.io/managed-by=Helm
```


### Create a Volume Backup

1. Create a `VolumeSnapshotClass` for backups on the guest cluster.

   ```yaml
   apiVersion: snapshot.storage.k8s.io/v1
   deletionPolicy: Delete
   driver: driver.harvesterhci.io
   kind: VolumeSnapshotClass
   metadata:
     name: harvester-backup
   parameters:
     type: backup
   ```

1. Create a `VolumeSnapshot` for the source PVC.

   ```yaml
   apiVersion: snapshot.storage.k8s.io/v1
   kind: VolumeSnapshot
   metadata:
     name: snapshot-fs-vol
     namespace: default
   spec:
     volumeSnapshotClassName: harvester-backup
     source:
       persistentVolumeClaimName: fs-vol
   ```

1. Wait until the `VolumeSnapshot` becomes ready to use.

   ```shell
   kubectl get volumesnapshot snapshot-fs-vol -n default
   ```

   When the backup is ready, Harvester creates the corresponding `VolumeRemoteBackup` resource that is used for restore operations.
   This resource is created on the **Harvester cluster** (not on the guest cluster).

   On the Harvester cluster, list the generated `VolumeRemoteBackup` resources:

   ```shell
   kubectl get volumeremotebackups -A
   ```

### Restore a Backup in the Same Guest Cluster

Create a new PVC and set its `spec.dataSource` to the backup `VolumeSnapshot`.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: restore-fs-vol
  namespace: default
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 2Gi
  storageClassName: harvester
  dataSource:
    apiGroup: snapshot.storage.k8s.io
    kind: VolumeSnapshot
    name: snapshot-fs-vol
  volumeMode: Filesystem
```

Once the PVC is bound, you can mount it to a pod and verify that the restored data is available.

### Restore a Backup in Another Guest Cluster

If you want to restore the backup to a different guest cluster that uses the same Harvester cluster, perform the following steps:

1. On the source guest cluster, create the backup as described in [Create a Volume Backup](./csi-driver.md#create-a-volume-backup).

1. On the target guest cluster, create a `VolumeSnapshotContent` that points to the Harvester backup handle in the format `backup:<VolumeRemoteBackup namespace>/<VolumeRemoteBackup name>`.

   ```yaml
   apiVersion: snapshot.storage.k8s.io/v1
   kind: VolumeSnapshotContent
   metadata:
     name: backup-fs-vol-vsc
   spec:
     deletionPolicy: Delete
     driver: driver.harvesterhci.io
     source:
       snapshotHandle: backup:<VolumeRemoteBackup namespace>/<VolumeRemoteBackup name>
     volumeSnapshotClassName: harvester-backup
     volumeSnapshotRef:
       name: backup-fs-vol
       namespace: default
   ```

1. Create a `VolumeSnapshot` from the `VolumeSnapshotContent`.

   ```yaml
   apiVersion: snapshot.storage.k8s.io/v1
   kind: VolumeSnapshot
   metadata:
     name: backup-fs-vol
     namespace: default
   spec:
     volumeSnapshotClassName: harvester-backup
     source:
       volumeSnapshotContentName: backup-fs-vol-vsc
   ```

1. Create a restore PVC from the `VolumeSnapshot`.

   ```yaml
   apiVersion: v1
   kind: PersistentVolumeClaim
   metadata:
     name: restore-fs-vol
     namespace: default
   spec:
     accessModes:
       - ReadWriteOnce
     resources:
       requests:
         storage: 2Gi
     storageClassName: harvester
     dataSource:
       apiGroup: snapshot.storage.k8s.io
       kind: VolumeSnapshot
       name: backup-fs-vol
     volumeMode: Filesystem
   ```

Once the PVC is bound, you can attach it to a workload on the target guest cluster and verify that the backup data was restored successfully.

## Upgrade the CSI Driver

:::note

The Harvester CSI Driver supports volume snapshots starting with version **v0.1.25**. Using this feature may require additional steps depending on your Kubernetes distribution.

- RKE2 (recommended): The CSI snapshot controller is deployed by default.
- Other Kubernetes distributions: You must install the CSI snapshot controller on the guest cluster before upgrading the Harvester CSI Driver to **v0.1.25**. For installation instructions, refer to your distribution's documentation (example: [Longhorn](https://longhorn.io/docs/1.10.1/snapshots-and-backups/csi-snapshot-support/enable-csi-snapshot-support/)).

:::

### Upgrade RKE2

To upgrade the CSI driver, use the Rancher UI to upgrade RKE2. Ensure the new RKE2 version supports/bundled with the updated CSI driver version.

1. Go to **☰** > **Cluster Management**.

1. Find the guest cluster that you want to upgrade and select **⋮** > **Edit Config**.

1. Select **Kubernetes Version**.

1. Click **Save**.

### Upgrade K3s

You can upgrade K3s using the Rancher UI.

1. Go to **☰** > **K3s Cluster** > **Apps** > **Installed Apps**.

1. Find the CSI driver chart and select **⋮** > **Edit/Upgrade**.

1. Select **Version**.

1. Select **Next** > **Update**.

## Appendix - RBAC Changes for Harvester CSI Driver

As the Harvester CSI driver gained more capabilities, additional RBAC permissions may be required. If you lack the necessary permissions, some features or enhancements may not work as expected. Check our RBAC configuration on the Github Page [here](https://github.com/harvester/harvester/blob/v1.8/deploy/charts/harvester/templates/rbac.yaml).
