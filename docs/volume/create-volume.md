---
id: index
sidebar_position: 1
sidebar_label: Create a Volume
title: "Create a Volume"
keywords:
- Volume
description: Create a volume from the Volume page.
---

<head>
  <link rel="canonical" href="https://docs.harvesterhci.io/v1.10/volume/index"/>
</head>

## Create an Empty Volume

<Tabs>
<TabItem value="ui" label="UI" default>

### Header Section
1. Set the Volume `Name`.
1. (Optional) Provide a `Description` for the Volume.

### Basics Tab

1. Choose `New` in `Source`.
1. Select an existing `StorageClass`.

   Starting with v1.10.0, the form keeps the current selection if it is still selectable. Otherwise, it selects the Kubernetes default StorageClass, `longhorn`, or the first selectable class, in that order. If none are selectable, create a [StorageClass](../advanced/storageclass.md) before creating the volume.

1. Configure the `Size` of the volume.

![create-empty-volume](/img/v1.2/volume/create-empty-volume.png)

:::caution

- If the replica count of the selected StorageClass is `1` and the volume is attached to a virtual machine, then the virtual machine is considered [non-migratable](../vm/live-migration.md#non-migratable-virtual-machines).

- When a volume is created, it copied the related parameters from the selected `StorageClass` to itself. If you change the parameters of the `StorageClass` later, it does not write back to the volume.

:::

### Oversized Volumes

In Harvester v1.5.0, which uses Longhorn v1.8.1, oversized volumes (for example, 999999 Gi in size) are marked **Not Ready** and cannot be deleted.

To resolve this issue, perform the following steps:

1. Temporarily remove the PVC webhook rule.

   ```bash
   RULE_INDEX=$(kubectl get \
     validatingwebhookconfiguration longhorn-webhook-validator -o json \
     | jq '.webhooks[0].rules | map(.resources[0] == "persistentvolumeclaims") | index(true)')
   
   if [ -n "$RULE_INDEX" -a "$RULE_INDEX" != "null" ]; then
     kubectl patch validatingwebhookconfiguration longhorn-webhook-validator \
       --type='json' \
       -p="[{'op': 'remove', 'path': '/webhooks/0/rules/$RULE_INDEX'}]"
   fi
   ```

1. Wait for the related PVC to be deleted.

1. Restore the PVC webhook rule to re-enable validation.

   ```bash
   kubectl patch validatingwebhookconfiguration longhorn-webhook-validator \
     --type='json' \
     -p='[{"op": "add", "path": "/webhooks/0/rules/-", "value": {"apiGroups":[""],"apiVersions":["v1"],"operations":["UPDATE"],"resources":["persistentvolumeclaims"],"scope":"Namespaced"}}]'
   ```

The issue will be addressed in Longhorn v1.8.2, which will likely be included in Harvester v1.5.1.

Related issues:
- Harvester: [Issue #8096](https://github.com/harvester/harvester/issues/8096)
- Longhorn: [Issue #10741](https://github.com/longhorn/longhorn/issues/10741)

</TabItem>
<TabItem value="api" label="API">

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  annotations:
    volume.beta.kubernetes.io/storage-provisioner: driver.longhorn.io
    volume.kubernetes.io/storage-provisioner: driver.longhorn.io
  name: my-vol
  namespace: default
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 10Gi
  volumeMode: Block
  volumeName: pvc-my-vol
```

:::caution

Do not use the `vmstate-persistence` and `longhorn-static` StorageClasses when creating new volumes. `vmstate-persistence` is used for TPM and UEFI persistence, while `longhorn-static` is used for for management of existing Longhorn volumes.

:::

</TabItem>
<TabItem value="terraform" label="Terraform">

To create an empty volume on Harvester with Terraform using the [Harvester Terraform Provider](https://registry.terraform.io/providers/harvester/harvester/latest), define a `harvester_volume` resource block:

```hcl
resource "harvester_volume" "empty-volume" {
  name      = "empty-volume"
  namespace = "default"

  size = "10Gi"
}
```

</TabItem>
</Tabs>

## Create an Image Volume

<Tabs>
<TabItem value="ui" label="UI">

### Header Section
1. Set the Volume `Name`.
1. (Optional) Provide a `Description` for the Volume.

### Basics Tab

1. Choose `VM Image` in `Source`.
1. Select an existing `Image`.
1. Configure the `Size` of the volume.

:::info important

Starting with Harvester v1.10.0, Harvester validates that any volume created or updated from a virtual machine image is at least as large as the virtual size of the source image. The validating webhook rejects PVC creation or update requests that violate this constraint to prevent guest filesystem corruption.

By default, Harvester will set the volume size to the virtual size of the image.

:::

![create-image-volume](/img/v1.2/volume/create-image-volume.png)

</TabItem>
<TabItem value="api" label="API">

Create a volume, initialized with the contents of the image `image-8rb2z` from the namespace `default`:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  annotations:
    harvesterhci.io/imageId: default/image-8rb2z
    volume.beta.kubernetes.io/storage-provisioner: driver.longhorn.io
    volume.kubernetes.io/storage-provisioner: driver.longhorn.io
  name: foobar
  namespace: default
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 5Gi
  storageClassName: longhorn-image-8rb2z
  volumeMode: Block
  volumeName: pvc-foobar
```

</TabItem>
<TabItem value="terraform" label="Terraform">

To create a volume on Harvester using Terraform and initialize it with the contents of an
image, define a `harvester_volume` resource block and set the `image` property:

```hcl
resource "harvester_volume" "opensuse154-image-disk" {
  name      = "opensuse154-image-disk"
  namespace = "default"

  size  = "10Gi"
  image = harvester_image.opensuse154.id
}
```

</TabItem>
</Tabs>
