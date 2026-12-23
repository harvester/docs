---
id: index
sidebar_position: 1
sidebar_label: Installation
title: "Installation"
---

<head>
  <link rel="canonical" href="https://docs.harvesterhci.io/v1.10/troubleshooting/index"/>
</head>

The following sections contain tips to troubleshoot or get assistance with failed installations.

## Logging into the Harvester Installer (a live OS)

Users can press the key combination `CTRL + ALT + F2` to switch to another TTY and log in with the following credentials:

- User: `rancher`
- Password: `rancher`

## Meeting hardware requirements

- Check that your hardware meets the [minimum requirements](../install/requirements.md#hardware-requirements) to complete installation.

## Expected state when skipping the Longhorn default disk

On a node installed with `install.skipLonghornDefaultDisk: true`, the following state is expected and does not indicate an installation failure:

- No partition is labeled `HARV_LH_DEFAULT`.
- `/var/lib/harvester/defaultdisk` does not exist.
- The node does not have the `node.longhorn.io/create-default-disk=true` default-disk creation label.

Use the following commands to inspect the disk layout and StorageClasses:

```shell
lsblk -o NAME,LABEL,SIZE
kubectl get storageclass
kubectl get storageclass vmstate-persistence
```

The `kubectl get storageclass` output identifies the Kubernetes default StorageClass. If no default StorageClass exists, configure one before enabling [Monitoring](../monitoring/harvester-monitoring.md#prerequisite-kubernetes-default-storageclass) or [K3K](../advanced/addons/rancher-k3k.md#prerequisite-kubernetes-default-storageclass). To [start an upgrade](../upgrade/automatic.md#upgrade-repository-storage) without a default StorageClass, select an eligible StorageClass or use an existing upgrade image. If `vmstate-persistence` is missing, configure it before enabling persistent EFI or vTPM state.

Do not repartition the installation disk to recover the skipped space. To add Longhorn capacity, follow [Multi-disk Management](../host/host.md#multi-disk-management). Adding a disk does not automatically recreate `harvester-longhorn` or `vmstate-persistence`; configure the required StorageClasses explicitly.

## Stuck in `Loading images. This may take a few minutes...`

Because the system doesn't have a default route, your installer may become "stuck" in this state. You can check your route status by executing the following command:

```shell
$ ip route
default via 10.10.0.10 dev mgmt-br proto dhcp        <-- Does a default route exist?
10.10.0.0/24 dev mgmt-br proto kernel scope link src 10.10.0.15
```

Check that your DHCP server offers a default route option. Attaching content from `/run/cos/target/rke2.log` is helpful too.

For more information, see [DHCP Server Configuration](../install/pxe-boot-install.md#dhcp-server-configuration).

## Modifying cluster token on agent nodes

When an agent node fails to join the cluster, it can be related to the cluster token not being identical to the server node token.
In order to confirm the issue, connect to your agent node (i.e. with [SSH](./os.md#how-to-log-in-to-a-harvester-node) and check the `rancherd` service log with the following command:

```shell
$ sudo journalctl -b -u rancherd
```

If the cluster token setup in the agent node is not matching the server node token, you will find several entries of the following message:

```shell
msg="Bootstrapping Rancher (v2.7.5/v1.25.9+rke2r1)"
msg="failed to bootstrap system, will retry: generating plan: response 502: 502  Bad Gateway getting cacerts: <html>\r\n<head><title>502 Bad Gateway</title></head>\r\n<body>\r\n<center><h1>502 Bad Gateway</h1></center>\r\n<hr>\r\n</body>\r\n</html>\r\n"
```

Note that the Rancher version and IP address depend on your environment and might differ from the message above.

To fix the issue, you need to update the token value in the `rancherd` configuration file `/etc/rancher/rancherd/config.yaml`.

For example, if the cluster token setup in the server node is `ThisIsTheCorrectOne`, you will update the token value as follow:

```yaml
token: 'ThisIsTheCorrectOne'
```

To ensure the change is persistent across reboots, update the `token` value of the OS configuration file `/oem/90_custom.yaml`:

```yaml
name: Harvester Configuration
stages:
  ...
  initramfs:
  - commands:
    - ...
    files:
    - path: /etc/rancher/rancherd/config.yaml
      permissions: 384
      owner: 0
      group: 0
      content: |
        server: https://$cluster-vip:443
        role: agent
        token: "ThisIsTheCorrectOne"
        kubernetesVersion: v1.25.9+rke2r1
        rancherVersion: v2.7.5
        rancherInstallerImage: rancher/system-agent-installer-rancher:v2.7.5
        labels:
         - harvesterhci.io/managed=true
        extraConfig:
          disable:
          - rke2-snapshot-controller
          - rke2-snapshot-controller-crd
          - rke2-snapshot-validation-webhook
      encoding: ""
      ownerstring: ""
```

:::note

To see what is the current cluster token value, log in your server node (i.e. with SSH)
and look in the file `/etc/rancher/rancherd/config.yaml`. For example,
you can run the following command to only display the token's value:

```bash
$ sudo yq eval .token /etc/rancher/rancherd/config.yaml
```

:::

## Check the status of Harvester cluster

Harvester exposes a `readyz` endpoint that can be used to assess the health and readiness status of the control plane.

To probe the endpoint, you will need the:

* cluster token configured in step 10 of the [installation steps](../install/iso-install.md#installation-steps)
* cluster real VIP following the steps described [here](../install/management-address.md#how-to-get-the-vip-mac-address) (use the value of `kube-vip.io/requestedIP` in the link)

Then you can use a client network tool like `curl` to query the endpoint, replacing the `$TOKEN` and `$VIP` variables accordingly:

```shell
$ curl -H "Authorization: Bearer $TOKEN" https://$VIP/v1/harvester/readyz
```

:::note

You must replace `$VIP` with the [real VIP](../install/management-address.md#how-to-get-the-vip-mac-address), which is the value of `kube-vip.io/requestedIP` in the link.

For cluster using self-signed TLS certificate, run `curl` with the `-k` flag.

:::

The endpoint should eventually return response:

```json
{"ready":true,"timestamp":"2026-02-12T11:17:40Z"}
```

## Collecting troubleshooting information

Please include the following information in a bug report when reporting a failed installation:

- A failed installation screenshot.
- System information and logs.
    - Available as of v1.0.2

    Please follow the guide in [Logging into the Harvester Installer (a live OS)](#logging-into-the-harvester-installer-a-live-os) to log in. And run the command to generate a tarball that contains troubleshooting information:

    ```
    supportconfig -k -c
    ```

    The command output messages contain the generated tarball path. For example the path is `/var/loq/scc_aaa_220520_1021 804d65d-c9ba-4c54-b12d-859631f892c5.txz` in the following example:

    ![](/img/v1.2/troubleshooting/installation-support-config-example.png)

    :::note

    A failure PXE Boot installation automatically generates a tarball if the [`install.debug`](../install/harvester-configuration.md#installdebug) field is set to `true` in the Harvester configuration file.

    :::

## Check Charts Status

Harvester uses the following chart CRDs:

- `HelmChart`: Maintains RKE2 charts.

    - `rke2-runtimeclasses`
    - `rke2-multus`
    - `rke2-metrics-server`
    - `rke2-traefik`
    - `rke2-coredns`
    - `rke2-cannal`

- `ManagedChart`: Manages Rancher and Harvester charts.

    - `rancher-monitoring-crd`
    - `rancher-logging-crd`
    - `kubeovn-operator-crd`
    - `harvester-crd`
    - `harvester`

You can use the `helm list -A` command to retrieve a list of installed charts.

Example of output:

```shell
NAME                                       	NAMESPACE                	REVISION	UPDATED                                	STATUS  	CHART                                                                                   	APP VERSION
fleet                                      	cattle-fleet-system      	7       	2026-08-19 04:27:43.255592759 +0000 UTC	deployed	fleet-110.0.0+up0.16.0                                                                  	0.16.0
fleet-agent-local                          	cattle-fleet-local-system	1       	2026-08-19 03:55:07.87234703 +0000 UTC 	deployed	fleet-agent-local-v0.0.0+s-8485a5dc16708bb7c6c863f3d8b5710a8fba51dfddb8712ac22b4c69b6fca
fleet-crd                                  	cattle-fleet-system      	1       	2026-08-19 03:54:40.436201083 +0000 UTC	deployed	fleet-crd-110.0.0+up0.16.0                                                              	0.16.0
harvester                                  	harvester-system         	1       	2026-08-19 03:56:15.415558184 +0000 UTC	deployed	harvester-0.0.0-master-5f26ee4b-dirty                                                   	master-5f26ee4b-dirty
harvester-crd                              	harvester-system         	1       	2026-08-19 03:55:55.981360295 +0000 UTC	deployed	harvester-crd-0.0.0-master-5f26ee4b-dirty                                               	master-5f26ee4b-dirty
kubeovn-operator-crd                       	kube-system              	1       	2026-08-19 03:55:53.905562097 +0000 UTC	deployed	kubeovn-operator-crd-1.16.2-dev.0                                                       	v1.16.2-dev.0
mcc-local-managed-system-upgrade-controller	cattle-system            	2       	2026-08-19 03:56:25.679669008 +0000 UTC	deployed	system-upgrade-controller-110.0.0                                                       	v0.20.1
rancher                                    	cattle-system            	1       	2026-08-19 03:52:32.850730397 +0000 UTC	deployed	rancher-2.15.0                                                                          	9994cd9-dirty
rancher-logging-crd                        	cattle-logging-system    	1       	2026-08-19 03:56:02.878958079 +0000 UTC	deployed	rancher-logging-crd-109.0.0+up4.10.0-rancher.23
rancher-monitoring-crd                     	cattle-monitoring-system 	1       	2026-08-19 03:55:54.297017024 +0000 UTC	deployed	rancher-monitoring-crd-109.0.3+up80.9.1-rancher.14
rancher-turtles                            	cattle-turtles-system    	2       	2026-08-19 03:57:06.91719977 +0000 UTC 	deployed	rancher-turtles-110.0.0+up0.27.0                                                        	0.27.0
rancher-webhook                            	cattle-system            	2       	2026-08-19 03:56:34.680194227 +0000 UTC	deployed	rancher-webhook-110.0.0+up0.11.0                                                        	0.11.0
rke2-canal                                 	kube-system              	1       	2026-08-19 03:52:38.934327727 +0000 UTC	deployed	rke2-canal-v3.32.1-build2026072200                                                      	v3.32.1
rke2-coredns                               	kube-system              	1       	2026-08-19 03:52:39.185411951 +0000 UTC	deployed	rke2-coredns-1.46.201                                                                   	1.13.1
rke2-metrics-server                        	kube-system              	1       	2026-08-19 03:53:06.805134402 +0000 UTC	deployed	rke2-metrics-server-3.13.105                                                            	0.8.1
rke2-multus                                	kube-system              	1       	2026-08-19 03:53:04.854508241 +0000 UTC	deployed	rke2-multus-v4.3.008                                                                    	4.3.0
rke2-runtimeclasses                        	kube-system              	1       	2026-08-19 03:53:07.436814679 +0000 UTC	deployed	rke2-runtimeclasses-0.1.000                                                             	0.1.0
rke2-traefik                               	kube-system              	2       	2026-08-19 03:55:56.389203275 +0000 UTC	deployed	rke2-traefik-40.1.009                                                                   	v3.7.1
rke2-traefik-crd                           	kube-system              	1       	2026-08-19 03:53:06.682741753 +0000 UTC	deployed	rke2-traefik-crd-40.1.009                                                               	v3.7.1                                                          	0.1.0
```

### HelmChart CRD

`HelmChart` items are installed by jobs. You can determine the name and status of each job by running the following command on the Harvester node:

```shell
$ kubectl get helmcharts -A -o jsonpath='{range .items[*]}{"Namespace: "}{.metadata.namespace}{"\nName: "}{.metadata.name}{"\nStatus:\n"}{range .status.conditions[*]}{"  - Type: "}{.type}{"\n    Status: "}{.status}{"\n    Reason: "}{.reason}{"\n    Message: "}{.message}{"\n"}{end}{"JobName: "}{.status.jobName}{"\n\n"}{end}'
```

Example of output:

```shell
Namespace: kube-system
Name: rke2-canal
Status:
  - Type: JobCreated
    Status: True
    Reason: Job created
    Message: Applying HelmChart using Job kube-system/helm-install-rke2-canal
  - Type: Failed
    Status: False
    Reason:
    Message:
JobName: helm-install-rke2-canal

Namespace: kube-system
Name: rke2-coredns
Status:
  - Type: JobCreated
    Status: True
    Reason: Job created
    Message: Applying HelmChart using Job kube-system/helm-install-rke2-coredns
  - Type: Failed
    Status: False
    Reason:
    Message:
JobName: helm-install-rke2-coredns

Namespace: kube-system
Name: rke2-metrics-server
Status:
  - Type: JobCreated
    Status: True
    Reason: Job created
    Message: Applying HelmChart using Job kube-system/helm-install-rke2-metrics-server
  - Type: Failed
    Status: False
    Reason:
    Message:
JobName: helm-install-rke2-metrics-server

Namespace: kube-system
Name: rke2-multus
Status:
  - Type: JobCreated
    Status: True
    Reason: Job created
    Message: Applying HelmChart using Job kube-system/helm-install-rke2-multus
  - Type: Failed
    Status: False
    Reason:
    Message:
JobName: helm-install-rke2-multus

Namespace: kube-system
Name: rke2-runtimeclasses
Status:
  - Type: JobCreated
    Status: True
    Reason: Job created
    Message: Applying HelmChart using Job kube-system/helm-install-rke2-runtimeclasses
  - Type: Failed
    Status: False
    Reason:
    Message:
JobName: helm-install-rke2-runtimeclasses

Namespace: kube-system
Name: rke2-traefik
Status:
  - Type: JobCreated
    Status: True
    Reason: Job created
    Message: Applying HelmChart using Job kube-system/helm-install-rke2-traefik
  - Type: Failed
    Status: False
    Reason:
    Message:
JobName: helm-install-rke2-traefik

Namespace: kube-system
Name: rke2-traefik-crd
Status:
  - Type: JobCreated
    Status: True
    Reason: Job created
    Message: Applying HelmChart using Job kube-system/helm-install-rke2-traefik-crd
  - Type: Failed
    Status: False
    Reason:
    Message:
JobName: helm-install-rke2-traefik-crd
```

You can use the information in the following ways:

- Determine the cause of a failed job: Check the `Reason` and `Message` values of the `Failed` condition.
- Rerun a job: Remove the `Status` field for that specific job from the `HelmChart` CRD. The controller deploys a new job.

### ManagedChart CRD

Rancher uses [Fleet](https://fleet.rancher.io/) to install charts on target clusters. Harvester has only one target cluster (`fleet-local/local`).

Fleet deploys an agent on each target cluster via `helm install`, so you can find the `fleet-agent-local` chart using the `helm list -A` command. The `cluster.fleet.cattle.io` CRD contains the agent's status.

```yaml
apiVersion: fleet.cattle.io/v1alpha1
kind: Cluster
metadata:
  name: local
  namespace: fleet-local
spec:
  agentAffinity:
    nodeAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
      - preference:
          matchExpressions:
          - key: fleet.cattle.io/agent
            operator: In
            values:
            - "true"
        weight: 1
  agentNamespace: cattle-fleet-local-system
  clientID: xd8cgpm2gq5w25qf46r8ml6qxvhsg858g64s5k7wj5h947vs5sxbwd
  kubeConfigSecret: local-kubeconfig
  kubeConfigSecretNamespace: fleet-local
  redeployAgentGeneration: 1
status:
  agent:
    lastSeen: "2025-09-01T07:09:28Z"
    namespace: cattle-fleet-local-system
  agentAffinityHash: f50425c0999a8e18c2d104cdb8cb063762763f232f538b5a7c8bdb61
  agentDeployedGeneration: 1
  agentMigrated: true
  agentNamespaceMigrated: true
  agentTLSMode: system-store
  apiServerCAHash: 158866807fdf372a1f1946bb72d0fbcdd66e0e63c4799f9d4df0e18b
  apiServerURL: https://10.53.0.1:443
  cattleNamespaceMigrated: true
  conditions:
  - lastUpdateTime: "2025-08-28T04:43:02Z"
    status: "True"
    type: Processed
  - lastUpdateTime: "2025-08-28T10:08:31Z"
    status: "True"
    type: Imported
  - lastUpdateTime: "2025-08-28T10:08:30Z"
    status: "True"
    type: Reconciled
  - lastUpdateTime: "2025-08-28T10:09:30Z"
    status: "True"
    type: Ready
```

Rancher converts the `ManagedChart` CRD into a `Bundle` resource with an `mcc-` prefix. The Fleet agent watches for `Bundle` resources and deploys them to the target cluster. The `BundleDeployment` resource contains the deployment status.

The Fleet controller does not push data to the agent. Instead, the agent polls `Bundle` resource data from the cluster on which the Fleet controller is installed. In Harvester, the Fleet controller and agent are on the same cluster, so network issues are not a concern.

```shell
$ kubectl get bundledeployments -A -o jsonpath='{range .items[*]}{"Namespace: "}{.metadata.namespace}{"\nName: "}{.metadata.name}{"\nStatus:\n"}{range .status.conditions[*]}{"  - Type: "}{.type}{"\n    Status: "}{.status}{"\n    Reason: "}{.reason}{"\n    Message: "}{.message}{"\n"}{end}{"\n"}{end}'

Namespace: cluster-fleet-local-local-1a3d67d0a899
Name: fleet-agent-local
Status:
  - Type: Installed
    Status: True
    Reason:
    Message:
  - Type: Deployed
    Status: True
    Reason:
    Message:
  - Type: Ready
    Status: True
    Reason:
    Message:
  - Type: Monitored
    Status: True
    Reason:
    Message:

Namespace: cluster-fleet-local-local-1a3d67d0a899
Name: mcc-harvester
Status:
  - Type: Installed
    Status: True
    Reason:
    Message:
  - Type: Deployed
    Status: True
    Reason:
    Message:
  - Type: Ready
    Status: True
    Reason:
    Message:
  - Type: Monitored
    Status: True
    Reason:
    Message:

Namespace: cluster-fleet-local-local-1a3d67d0a899
Name: mcc-harvester-crd
Status:
  - Type: Installed
    Status: True
    Reason:
    Message:
  - Type: Deployed
    Status: True
    Reason:
    Message:
  - Type: Ready
    Status: True
    Reason:
    Message:
  - Type: Monitored
    Status: True
    Reason:
    Message:

Namespace: cluster-fleet-local-local-1a3d67d0a899
Name: mcc-kubeovn-operator-crd
Status:
  - Type: Installed
    Status: True
    Reason:
    Message:
  - Type: Deployed
    Status: True
    Reason:
    Message:
  - Type: Ready
    Status: True
    Reason:
    Message:
  - Type: Monitored
    Status: True
    Reason:
    Message:

Namespace: cluster-fleet-local-local-1a3d67d0a899
Name: mcc-rancher-logging-crd
Status:
  - Type: Installed
    Status: True
    Reason:
    Message:
  - Type: Deployed
    Status: True
    Reason:
    Message:
  - Type: Ready
    Status: True
    Reason:
    Message:
  - Type: Monitored
    Status: True
    Reason:
    Message:

Namespace: cluster-fleet-local-local-1a3d67d0a899
Name: mcc-rancher-monitoring-crd
Status:
  - Type: Installed
    Status: True
    Reason:
    Message:
  - Type: Deployed
    Status: True
    Reason:
    Message:
  - Type: Ready
    Status: True
    Reason:
    Message:
  - Type: Monitored
    Status: True
    Reason:
    Message:
```

If you change the `harvester-system/harvester` deployment image, the Fleet agent detects the change and updates the corresponding status in the `BundleDeployment` resource.

Example:

```yaml
status:
  appliedDeploymentID: s-89f9ce3f33c069befb4ebdceaa103af7b71db0e70a39760cb6653366964e5:1cd9188211e318033f89b77acf7b996
e5bb3d9a25319528c47dc052528056f78
  conditions:
  - lastUpdateTime: "2025-08-28T04:44:18Z"
    status: "True"
    type: Installed
  - lastUpdateTime: "2025-08-28T04:44:18Z"
    status: "True"
    type: Deployed
  - lastUpdateTime: "2025-09-01T07:40:28Z"
    message: deployment.apps harvester-system/harvester modified {"spec":{"template":{"spec":{"containers":[{"env":[{"
name":"HARVESTER_SERVER_HTTPS_PORT","value":"8443"},{"name":"HARVESTER_DEBUG","value":"false"},{"name":"HARVESTER_SERV
ER_HTTP_PORT","value":"0"},{"name":"HCI_MODE","value":"true"},{"name":"RANCHER_EMBEDDED","value":"true"},{"name":"HARV
ESTER_SUPPORT_BUNDLE_IMAGE_DEFAULT_VALUE","value":"{\"repository\":\"rancher/support-bundle-kit\",\"tag\":\"master-hea
d\",\"imagePullPolicy\":\"IfNotPresent\"}"},{"name":"NAMESPACE","valueFrom":{"fieldRef":{"apiVersion":"v1","fieldPath"
:"metadata.namespace"}}}],"image":"frankyang/harvester:fix-renovate-head","imagePullPolicy":"IfNotPresent","name":"api
server","ports":[{"containerPort":8443,"name":"https","protocol":"TCP"},{"containerPort":6060,"name":"profile","protoc
ol":"TCP"}],"resources":{"requests":{"cpu":"250m","memory":"256Mi"}},"securityContext":{"appArmorProfile":{"type":"Unc
onfined"},"capabilities":{"add":["SYS_ADMIN"]}},"terminationMessagePath":"/dev/termination-log","terminationMessagePol
icy":"File"}]}}}}
```

## Harvester Console shows "Setting up Harvester" after day 0 Installation

### Issue Description

After a successful installation, the Harvester console persistently shows `Setting up Harvester`. While most UI and CLI operations remain unaffected, attempts to [start an upgrade](../upgrade/automatic.md#start-an-upgrade) are blocked.

![](/img/v1.6/troubleshooting/setting-up-harvester-after-day-0.png)

The following information is displayed after you run the command `kubectl get managedchart -n fleet-local harvester -oyaml`:

```yaml
...
status:
  conditions:
  - lastUpdateTime: "2025-10-22T08:01:18Z"
    message: 'NotReady(1) [Cluster fleet-local/local]; daemonset.apps harvester-system/harvester-network-controller
      modified {"spec":{"template":{"spec":{"containers":[{"args":["agent"],"command":["harvester-network-controller"],
      "env":[{"name":"NODENAME","valueFrom":{"fieldRef":{"apiVersion":"v1","fieldPath":"spec.nodeName"}}},
      {"name":"NAMESPACE","valueFrom":{"fieldRef":{"apiVersion":"v1","fieldPath":"metadata.namespace"}}}],
      "image":"rancher/harvester-network-controller:master-head","imagePullPolicy":"IfNotPresent","name":"harvester-network",
      "resources":{"limits":{"cpu":"100m","memory":"128Mi"},"requests":{"cpu":"10m","memory":"64Mi"}},
      "securityContext":{"privileged":true},"terminationMessagePath":"/dev/termination-log","terminationMessagePolicy":"File",
      "volumeMounts":[{"mountPath":"/dev","name":"dev"},{"mountPath":"/lib/modules","name":"modules"}]}]}}}};'
    status: "False"
    type: Ready
```

### Root Cause

The Harvester console runs the following command to determine if the status of the `harvester` ManagedChart (in the `fleet-local` namespace) is `Ready`.

```
cmd := exec.Command("/bin/sh", "-c", kubectl -n fleet-local get ManagedChart harvester -o jsonpath='{.status.conditions}' | 
jq 'map(select(.type == "Ready" and .status == "True")) | length')
```

The `ManagedChart` CRD is used by [Fleet](https://fleet.rancher.io/) to manage resources via GitOps. If any of those resources are directly modified, `ManagedChart` records and flags the deviations. In the above example, the error occurred because a custom image tag was directly applied to the `harvester-system/harvester-network-controller` DaemonSet.

To retrieve the full list of `ManagedChart` resources, run the command `kubectl get bundle -n fleet-local mcc-harvester -oyaml`.

```yaml
apiVersion: fleet.cattle.io/v1alpha1
kind: Bundle
metadata:
  name: mcc-harvester
  namespace: fleet-local
spec:
  resources:
  - content: H4s...===
    encoding: base64+gz
    charts/harvester-network-controller/templates/daemonset.yaml
  - content: ...
```

### Workaround

You can perform either of the following actions:

- Revert the direct changes made to the affected resources.

- Update the `ManagedChart` CRD with the desired custom configuration using `kubectl edit managedchart -n fleet-local harvester`.

### Related Issue

[#8655](https://github.com/harvester/harvester/issues/8655)
