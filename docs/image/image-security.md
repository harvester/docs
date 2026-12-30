---
id: image-security
sidebar_position: 2
sidebar_label: Image Security
title: "Image Security"
keywords:
  - Harvester
  - harvester
  - Rancher
  - rancher
  - Image Security
---

<head>
  <link rel="canonical" href="https://docs.harvesterhci.io/v1.9/image/image-security"/>
</head>

_Available as of v1.4.0_

Harvester allows you to encrypt and decrypt virtual machine images. The encryption mechanism utilizes the Linux kernel module dm_crypt and the command-line utility cryptsetup.

:::note

This feature supports images stored in Longhorn only. The Longhorn V1 Data Engine is supported as of v1.4.0, and the Longhorn V2 Data Engine as of v1.10.0. You cannot encrypt and decrypt images that are stored in other storage solutions, such as LVM or third-party storage. For the supported combinations, see [Supported StorageClasses](#supported-storageclasses).

:::

## Prerequisites

Prepare the following resources:

- Source virtual machine image: You can [upload or create an image](./upload-image) using any of the supported methods.

  :::caution

  Do not upload an encrypted image.

  :::

- Secret: A Kubernetes secret is used as the passphrase of dm_crypt. You must specify the value of the `CRYPTO_KEY_VALUE` field. All other fields are fixed.

  ![](/img/v1.4/image/create-encryption-used-secret.png)

  Example of a secret:

  ```yaml
  apiVersion: v1
  kind: Secret
  metadata:
    name: encryption
    namespace: default
  data:
    CRYPTO_KEY_CIPHER: aes-xts-plain64
    CRYPTO_KEY_HASH: sha256
    CRYPTO_KEY_PROVIDER: secret
    CRYPTO_KEY_SIZE: 256
    CRYPTO_KEY_VALUE: "Your encryption passphrase"
    CRYPTO_PBKDF: argon2i
  ```

  :::info important

  The example contains the default YAML code for Kubernetes secrets. Aside from this, you can use [encryption options for LUKS mode](https://wiki.archlinux.org/title/Dm-crypt/Device_encryption#Encryption_options_for_LUKS_mode), which is a cryptsetup operating mode. Harvester v1.4.1 and later versions support these options, but you must verify that these are supported by your nodes.

  | Option            | Possible Values                                                                      |
  | ----------------- | ------------------------------------------------------------------------------------ |
  | CRYPTO_KEY_CIPHER | aes-xts-plain, aes-xts-plain64, aes-cbc-plain, aes-cbc-plain64, aes-cbc-essiv:sha256 |
  | CRYPTO_KEY_HASH   | sha256, sha384, sha512                                                               |
  | CRYPTO_KEY_SIZE   | 256, 384, 512                                                                        |
  | CRYPTO_PBKDF      | argon2i, argon2id, pbkdf2                                                            |

  You can create a secret in the system namespace using kubectl or the Harvester UI (**Edit as YAML** feature). Resources in the system namespace are not displayed on the Harvester UI **Secrets** screen.
  :::

- StorageClass: Images are encrypted using Longhorn, so required fields must be passed to the Longhorn CSI Driver. You can specify the encryption secret when creating a StorageClass. For more information, see [Image StorageClass](./upload-image#image-storageclass). 

  ![](/img/v1.4/image/create-storage-class.png)

  Example of a StorageClass:

  ```yaml
  allowVolumeExpansion: true
  apiVersion: storage.k8s.io/v1
  kind: StorageClass
  metadata:
    name: encryption
  parameters:
    csi.storage.k8s.io/node-publish-secret-name: encryption
    csi.storage.k8s.io/node-publish-secret-namespace: default
    csi.storage.k8s.io/node-stage-secret-name: encryption
    csi.storage.k8s.io/node-stage-secret-namespace: default
    csi.storage.k8s.io/provisioner-secret-name: encryption
    csi.storage.k8s.io/provisioner-secret-namespace: default
    encrypted: "true"
    migratable: "true"
    numberOfReplicas: "3"
    staleReplicaTimeout: "2880"
  provisioner: driver.longhorn.io
  reclaimPolicy: Delete
  volumeBindingMode: Immediate
  ```

  To store the image in a Longhorn V2 Data Engine volume, also add `dataEngine: "v2"` to `parameters`.

  :::info important

  You can create a secret in the system namespace using the Harvester UI (**Edit as YAML** feature) and kubectl. Resources in the system namespace are not displayed on the Harvester UI **Secrets** screen.

  :::

## Supported StorageClasses

Harvester creates the encrypted or decrypted image by copying the source image to the target StorageClass. The source and target must be compatible.

| Source image               | Target image            | Result    |
| -------------------------- | ----------------------- | --------- |
| Longhorn V1 Data Engine    | Longhorn V1 Data Engine | Supported |
| Longhorn V2 Data Engine    | Longhorn V2 Data Engine | Supported |
| Longhorn V1 Data Engine    | Longhorn V2 Data Engine | Rejected  |
| Longhorn V2 Data Engine    | Longhorn V1 Data Engine | Rejected  |
| LVM or third-party storage | Any                     | Rejected  |

Harvester also checks the following:

- To encrypt an image, the target StorageClass must have `encrypted: "true"`. You cannot encrypt an image that is already encrypted.
- To decrypt an image, the target StorageClass must not be encrypted. You cannot decrypt an image that is not encrypted.
- The target StorageClass must not be tied to a specific backing image (`backingImage` parameter).
- You must have permission to read the source image, including when it is in another namespace.

## Encrypt a Virtual Machine Image

1. On the Harvester UI, go to **Images**.

1. Click **Create**.

1. Specify a namespace and a name.

1. On the **Basics** tab, select **Encrypt** and then select a source image.

  ![](/img/v1.4/image/create-encrypted-image.png)

1. On the **Storage** tab, select a StorageClass that includes encryption-related fields. 

  Harvester passes the required fields to Longhorn.

  ![](/img/v1.4/image/select-encryption-storage-class.png)

1. Click **Create**.

## Decrypt a Virtual Machine Image

1. On the Harvester UI, go to **Images**.

1. Click **Create**.

1. Specify a namespace and a name.

1. On the **Basics** tab, select **Decrypt** and then select a source image.

  ![](/img/v1.4/image/create-decrypted-image.png)

1. On the **Storage** tab, select a StorageClass that is not encrypted, such as **harvester-longhorn (Default)**.

  For an image that uses the Longhorn V2 Data Engine, select an unencrypted StorageClass that also uses the Longhorn V2 Data Engine.

  ![](/img/v1.4/image/select-normal-storage-class.png)

1. Click **Create**.

## Use an Image with Encrypted Volumes

You must select the image that you want to use when creating a virtual machine.

![](/img/v1.4/image/create.png)

The **Virtual Machines** screen displays the following icons and messages when volumes used by virtual machines are encrypted.

![](/img/v1.4/image/case1.png)

![](/img/v1.4/image/case2.png)

To determine which volumes are encrypted, check the **Volumes** tab on the **Virtual Machine** details screen.

![](/img/v1.4/image/volume-detail.png)

## Advanced Usage with Rancher Integration

The secret is an unencrypted Base64-encoded string. To keep the secret safe, you can use projects and namespaces to isolate permissions. For more information, see [Multi-Tenancy](../rancher/virtualization-management#multi-tenancy).

## Limitations

You cannot perform the following actions:

- Export a new image from an encrypted image
- Download an encrypted image
- Upload an encrypted image
- Change the source image or the operation (encrypt or decrypt) of an encrypted or decrypted image after it is created