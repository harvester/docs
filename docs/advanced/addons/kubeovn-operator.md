---
sidebar_position: 9
sidebar_label: Kube-OVN Operator
title: "Kube-OVN Operator (Experimental)"
---

<head>
  <link rel="canonical" href="https://docs.harvesterhci.io/v1.9/advanced/addons/kubeovn-operator"/>
</head>

_Available as of v1.6.0_

:::note

**kubeovn-operator** is currently classified as *experimental*. While the add-on is undergoing further integration, many Kube-OVN networking features have reached general availability (GA) in Harvester v1.9.0. For more information, see [Feature Maturity](#feature-maturity) and [Feature Labels](../../getting-started/document-conventions.md#feature-labels).

:::

[`kubeovn-operator`](https://github.com/harvester/kubeovn-operator) is used to manage the lifecycle of [Kube-OVN](https://github.com/kubeovn/kube-ovn) as a secondary CNI on underlying Harvester clusters.

## Feature Maturity

The following table lists the maturity of Kube-OVN features in Harvester v1.9.

| Category | Feature | Status |
| --- | --- | --- |
| Core networking | Overlay VM networks | GA |
| Core networking | Overlay subnets | GA |
| Core networking | VPC | GA |
| Core networking | VPC peering | GA |
| Core networking | DHCP | GA |
| Core networking | Static IP assignment | GA |
| Core networking | VM-to-VM L2 and L3 connectivity | GA |
| Core networking | Pure underlay networking (non-VXLAN) | GA |
| Core networking | Non-management cluster network as underlay | GA |
| External connectivity | Default VPC | GA |
| External connectivity | Custom VPC NAT gateway (EIP, SNAT, DNAT) | GA |
| External connectivity | External access from overlay VMs | GA |
| External connectivity | Inbound access to overlay VMs | GA |
| VM integration | VM creation on overlay networks | GA |
| VM integration | VM creation on underlay networks | GA |
| VM integration | Live migration | GA |
| Security and isolation | Private subnets | GA |
| Security and isolation | Tenant isolation | GA |
| Security and isolation | Network policies | GA |
| Security and isolation | Subnet ACLs | GA |
| Security and isolation | Underlay ACLs | GA |
| Security and isolation | Micro-segmentation | GA |
| Rancher integration | Guest clusters on underlay networks (default VPC) | Experimental |
| Rancher integration | Guest clusters on overlay networks (custom VPC) | Experimental |

Guest clusters deployed on Kube-OVN networks are validated only for basic workloads. Because load balancers and ReadWriteMany (RWX) storage networks are not yet validated, these guest clusters do not maintain feature parity with guest clusters on standard VLAN networks.

## Enabling `kubeovn-operator`

You must enable `kubeovn-operator` to deploy Kube-OVN to a Harvester cluster for advanced SDN capabilities such as virtual private cloud (VPC) and subnets for virtual machine workloads.

1. On the Harvester UI, go to **Advanced** > **Add-ons**.

1. Select **kubeovn-operator (Experimental)**, and then select **⋮** > **Enable**.

The add-on deploys `kubeovn-operator` and creates the default `Configuration` object named `configuration.kubeovn.io`, which uses sane Harvester-specific defaults for configuring the Kube-OVN CNI.

The following is an example of a `Configuration` object:

```
apiVersion: kubeovn.io/v1
kind: Configuration
metadata:
  name: kubeovn
  namespace: kube-system
spec:
  cniConf:
    cniBinDir: /opt/cni/bin
    cniConfFile: /kube-ovn/01-kube-ovn.conflist
    cniConfigDir: /etc/cni/net.d
    cniConfigPriority: "90"
    localBinDir: /usr/local/bin
  components:
    OVSDBConTimeout: 10
    OVSDBInactivityTimeout: 10
    checkGateway: true
    enableANP: false
    enableBindLocalIP: true
    enableExternalVPC: true
    enableIC: false
    enableKeepVMIP: true
    enableLB: true
    enableLBSVC: false
    enableLiveMigrationOptimize: true
    enableNATGateway:  true
    enableNP: true
    enableOVNIPSec: false
    enableTProxy: false
    hardwareOffload: false
    logicalGateway: false
    lsCtSkipOstLportIPS: true
    lsDnatModDlDst: true
    secureServing: false
    setVLANTxOff:  false
    u2oInterconnection:  false
  debug:
    mirrorInterface: mirror0
  dpdkCPU:  "0"
  dpdkMEMORY: "0"
  dpdkVersion: "19.11"
  dualStack:
    joinCIDR: fd00:100:64::/112
    pingerExternalAddress: 2606:4700:4700::1111
    pingerExternalDomain: google.com.
    podCIDR: fd00:10:16::/112
    podGateway: fd00:10:16::1
    serviceCIDR: fd00:10:96::/112
  global:
    images:
      kubeovn:
        dpdkRepository: kube-ovn-dpdk
        repository: kube-ovn
        supportArm: true
        thirdParty:  true
        vpcRepository: vpc-nat-gateway
    registry:
      address: docker.io/kubeovn
  hugePages: "0"
  hugepageSizeType:  hugepages-2Mi
  imagePullPolicy: IfNotPresent
  ipv4:
    joinCIDR: 100.64.0.0/16
    pingerExternalAddress: 1.1.1.1
    pingerExternalDomain: google.com.
    podCIDR: 10.54.0.0/16
    podGateway: 10.54.0.1
    serviceCIDR: 10.55.0.1
  ipv6:
    joinCIDR: fd00:100:64::/112
    pingerExternalAddress: 2606:4700:4700::1111
    pingerExternalDomain: google.com.
    podCIDR: fd00:10:16::/112
    podGateway: fd00:10:16::1
    serviceCIDR: fd00:10:96::/112
  kubeOvnCNI:
    requests:
      cpu: "100m"
      memory: "100Mi"
    limits:
      cpu: "1"
      memory:  "1Gi"
  kubeOvnController:
    requests:
      cpu: "200m"
      memory: "200Mi"
    limits:
      cpu: "1"
      memory: "1Gi"
  kubeOvnMonitor:
    requests:
      cpu: "200m"
      memory: "200Mi"
    limits:
      cpu: "200m"
      memory: "200Mi"
  kubeOvnPinger:
    requests:
      cpu: "100m"
      memory: "100Mi"
    limits:
      cpu: "200m"
      memory: "400Mi"
  kubeletConfig:
    kubeletDir: /var/lib/kubelet
  logConfig:
    logDir: /var/log
  masterNodesLabel: node-role.kubernetes.io/control-plane=true
  networking:
    defaultSubnet: ovn-default
    defaultVPC: ovn-cluster
    enableECMP: false
    enableEIPSNAT: true
    enableMetrics:  true
    enableSSL: false
    netStack: ipv4
    networkType: geneve
    nodeSubnet: join
    ovnLeaderProbeInterval: 5
    ovnNorthdNThreads: 1
    ovnNorthdProbeInterval: 5000
    ovnRemoteOpenflowInterval: 10
    ovnRemoteProbeInterval: 10000
    podNicType: veth-pair
    probeInterval:  180000
    tunnelType: vxlan
    nodeLocalDNSIPS: ""
    vlan:
      providerName: provider
      vlanId: 1
      vlanName: ovn-vlan
  openVSwitchDir: /var/lib/rancher/origin/openvswitch
  ovnCentral:
    requests:
      cpu: 300m
      memory: 200Mi
    limits:
      cpu: 3
      memory: 4Gi
  ovnDir: /etc/origin/ovn
  ovsOVN:
    limits:
      cpu:  2
      memory: 1000Mi
    requests:
      cpu: 200m
      memory: 200Mi
  performance:
    gcInterval: 360
    inspectInterval: 20
    ovsVSCtlConcurrency: 100
```

:::info important

Ensure that the Kube-OVN IPv4 pod and service CIDR blocks do not overlap with the Harvester pod and service CIDR blocks.

:::

:::caution

This `Configuration` object has been validated against Harvester installations. You can fine-tune the object by editing the `kubeovn-operator` add-on YAML, but exercise caution when making changes to the `configurationSpec` field.

:::

## Enabling Dual-Stack Networking

_Available as of v1.10.0_

:::note

Dual-stack IPv4-first networking is an *experimental* feature. For information about feature maturity, see [Feature Labels](../../getting-started/document-conventions.md#feature-labels).

:::

By default, `kubeovn-operator` runs Kube-OVN in IPv4-only mode (`netStack: ipv4`), even on a dual-stack cluster. On a [dual-stack cluster](../../networking/dual-stack.md), you can configure the add-on so that VM networks can assign both IPv4 and IPv6 addresses to VM network interfaces.

1. Edit the `kubeovn-operator` add-on (`addons.harvesterhci.io`, namespace `kube-system`), and set the following Helm values in `spec.valuesContent`:

    ```yaml
    configurationSpec:
      networking:
        netStack: dual_stack
      dualStack:
        joinCIDR: 100.64.0.0/16,fd00:100:64::/112
        pingerExternalAddress: 1.1.1.1,2606:4700:4700::1111
        pingerExternalDomain: google.com.
        podCIDR: 10.54.0.0/16,fd00:10:16::/112
        podGateway: 10.54.0.1,fd00:10:16::1
        serviceCIDR: 10.55.0.0/16,fd00:10:96::/112
    ```

    The supported values for `netStack` are `ipv4` (default), `ipv6`, and `dual_stack`. Each `dualStack` field must contain an IPv4 value followed by an IPv6 value, separated by a comma. The values in the example are the defaults. The `configurationSpec.ipv6` fields are used only when `netStack` is `ipv6`.

1. Create a VM network, and then create a subnet with the `Dual` protocol and a comma-separated `cidrBlock` that contains an IPv4 CIDR followed by an IPv6 CIDR (for example, `10.0.0.0/16,fd00::/112`). VMs attached to the network receive both IPv4 and IPv6 addresses from the Kube-OVN IPAM.

:::note

- The add-on cannot be disabled while VMs with IPv4 or IPv6 addresses are attached to the overlay network.
- The Kube-OVN Services, including `kube-ovn-webhook`, use `ipFamilyPolicy: PreferDualStack` when the cluster is installed in dual-stack mode.

:::

## Disabling kubeovn-operator
:::info important

Ensure that no virtual machines are using VM Networks backed by Kube-OVN SDN components.

Disabling the kubeovn-operator is a disruptive process
:::

You can disable `kubeovn-operator` using the following commands:

```
kubectl delete configuration kubeovn -n kube-system --wait=false

kubectl delete configmap kubeovn-configuration-bootstrap -n kube-system --wait=false --ignore-not-found

kubectl delete validatingwebhookconfiguration  kube-ovn-webhook --ignore-not-found

kubectl delete ips --all 

kubectl delete subnets join ovn-default --ignore-not-found

kubectl delete vpc ovn-cluster --ignore-not-found

# Remove annotations/labels in namespaces and nodes
kubectl annotate node --all ovn.kubernetes.io/cidr-
kubectl annotate node --all ovn.kubernetes.io/gateway-
kubectl annotate node --all ovn.kubernetes.io/ip_address-
kubectl annotate node --all ovn.kubernetes.io/logical_switch-
kubectl annotate node --all ovn.kubernetes.io/mac_address-
kubectl annotate node --all ovn.kubernetes.io/port_name-
kubectl annotate node --all ovn.kubernetes.io/allocated-
kubectl annotate node --all ovn.kubernetes.io/chassis- 
kubectl label node --all kube-ovn/role-

kubectl annotate ns --all ovn.kubernetes.io/cidr-
kubectl annotate ns --all ovn.kubernetes.io/exclude_ips-
kubectl annotate ns --all ovn.kubernetes.io/gateway-
kubectl annotate ns --all ovn.kubernetes.io/logical_switch-
kubectl annotate ns --all ovn.kubernetes.io/private-
kubectl annotate ns --all ovn.kubernetes.io/allow-
kubectl annotate ns --all ovn.kubernetes.io/allocated-

# Remove annotations in all pods of all namespaces
for ns in $(kubectl get ns -o name | awk -F/ '{print $2}'); do
  echo "annotating pods in namespace $ns"
  kubectl annotate pod --all -n $ns ovn.kubernetes.io/cidr-
  kubectl annotate pod --all -n $ns ovn.kubernetes.io/gateway-
  kubectl annotate pod --all -n $ns ovn.kubernetes.io/ip_address-
  kubectl annotate pod --all -n $ns ovn.kubernetes.io/logical_switch-
  kubectl annotate pod --all -n $ns ovn.kubernetes.io/mac_address-
  kubectl annotate pod --all -n $ns ovn.kubernetes.io/port_name-
  kubectl annotate pod --all -n $ns ovn.kubernetes.io/allocated-
  kubectl annotate pod --all -n $ns ovn.kubernetes.io/routed-
  kubectl annotate pod --all -n $ns ovn.kubernetes.io/vlan_id-
  kubectl annotate pod --all -n $ns ovn.kubernetes.io/network_type-
  kubectl annotate pod --all -n $ns ovn.kubernetes.io/provider_network-
done
```

You must reboot each node to complete the uninstallation process.

Once the nodes are rebooted, you can disable the `kubeovn-operator` add-on from the Harvester UI.
