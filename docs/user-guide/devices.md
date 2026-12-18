# Switches and Servers

All devices in a Hedgehog Fabric are divided into two groups: switches and servers, represented by the corresponding
`Switch` and `Server` objects in the API. These objects are needed to define all of the participants of the Fabric and their
roles in the Wiring Diagram, together with `Connection` objects (see [Connections](./connections.md)).

## Switches

Switches are the main building blocks of the Fabric. They are represented by `Switch` objects in the API. These objects
consist of basic metadata like name, description, role, serial, management port mac, as well as port group speeds, port breakouts, ASN,
IP addresses, and more. Additionally, a `Switch` contains a reference to a `SwitchProfile` object that defines the switch
model and capabilities. More details can be found in the [Switch Profiles and Port Naming](./profiles.md) section.

In order for the fabric to manage a switch the profile needs to include either the `serial` or `mac` need to be defined in the YAML doc.

```{.yaml .annotate linenums="1" title="Switch.yaml"}
apiVersion: wiring.githedgehog.com/v1beta1
kind: Switch
metadata:
  name: s5248-01
  namespace: default
spec:
  boot: # at least one of the serial or mac needs to be defined
    serial: XYZPDQ1234
    mac: 00:11:22:33:44:55 # Usually the first management port MAC address
  profile: dell-s5248f-on # Mandatory reference to the SwitchProfile object defining the switch model and capabilities
  asn: 65101 # ASN of the switch. User provided if expanding the fabric.
  description: leaf-1
  ip: 172.30.0.8/21 # Switch IP that will be accessible from the Control Node, if expanding the fabric, IP is user-supplied
  portBreakouts: # Configures port breakouts for the switch, see the SwitchProfile for available options
    E1/55: 4x25G
  portGroupSpeeds: # Configures port group speeds for the switch, see the SwitchProfile for available options
    "1": 10G
    "2": 10G
  portSpeeds: # Configures port speeds for the switch, see the SwitchProfile for available options
    E1/1: 25G
  protocolIP: 172.30.11.100/32 # Used as BGP router ID
  role: server-leaf # Role of the switch, one of: spine, server-leaf, border-leaf, or mixed-leaf
  vlanNamespaces: # Defines which VLANs could be used to attach servers
  - default
  vtepIP: 172.30.12.100/32
  groups: # Defines which groups the switch belongs to, by referring to SwitchGroup objects
  - some-group
  redundancy: # Optional field to define that switch belongs to the redundancy group
    group: eslag-1 # Name of the redundancy group
    type: eslag # Type of the redundancy group, should be eslag
  enableAllPorts: false # Optional field to enable all ports on the switch by default; useful during bring-up, not recommended left on in production
  portAutoNegs: # Used for rj45 copper ports, and 800G ports for link conditioning
    E1/18: true
    E1/19: false
  roce: false # Lossless queues, RoCEv2 and related QoS configurations
  ecmp:
    roceQPN: false # ECMP RoCE QPN hashing
```

If the controller manages more than one fabric, or the switch is connected to more than one set of spines, the
switch also needs `spec.topology.fabric` and `spec.topology.domains`, see
[Multi-Fabric and Multi-Domain Deployments](multi-fabric.md).

### RDMA over Converged Ethernet (RoCE) version 2
RDMA over converged ethernet (RoCE) allows for RDMA communication over conventional
ethernet devices. RoCE isn't available on every switch; check the [switch
catalog](../reference/profiles.md) for `RoCE: true`. Enabling RoCE on a Broadcom SONiC-based switch
requires the switch to reboot in order to configure the hardware and associated
queues. Once a switch is in RoCE mode, its port breakouts [cannot be changed](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux-519/Layer-1-and-Switch-Ports/Quality-of-Service/#configure-qos-and-breakout-ports-simultaneously),
regardless of the NOS.
!!! warning
    Users are advised to set the port breakouts as desired, and confirm
    the link is up before enabling RoCE.

#### RoCE Lossless mode

When enabling RoCE on a switch, the buffers inside the switch are configured to
be lossless, and ingress traffic is classified based on the DSCP value inside
the IP packet header. Lossless mode enables PFC on traffic class 3 and ECN marking on traffic class 6.

=== "Broadcom SONiC"

    |Purpose | DSCP Values | Traffic Class|
    | ---    | ---         | --- |
    |RDMA    |  24, 26 |  3  |
    |Congestion Notification |  48  |  6  |
    | All other traffic |  all others  |  0  |

=== "Cumulus Linux"

    | Purpose | DSCP Values | Traffic Class |
    | ------        | ----------- | ------------- |
    | RDMA                    | 24, 25, 26, 27, 28, 29, 30, 31 | 3 |
    | Congestion Notification | 48, 49, 50, 51, 52, 53, 54, 55 | 6 |
    | All other traffic       | all others | 0 |

See the [Cumulus Linux docs](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux-519/Layer-1-and-Switch-Ports/Quality-of-Service/RDMA-over-Converged-Ethernet-RoCE)
for additional RoCE information.

The counters associated with the traffic classes are viewable using the
`kubectl fabric inspect` command. Users are advised to test traffic and track
the counters to ensure that proper end host configuration is achieved. Often
RDMA enabled software bypasses the host software stack. This bypass means that
configuration with utilities like: `nft`,`iptables`, and `iproute2` will not
affect RDMA traffic leaving the host.

##### Setting DSCP Values

To set the DSCP value of 24 in the `ib_send_bw` utility use `--tclass 96`. A
sample invocation using this flag is:

``` console
ib_send_bw --tclass 96 --ib-dev=mlx5_0 --run_infinitely --report_gbits -x 5 10.30.3.2
```

To set the DSCP value of 24 in `iperf3` use the flag `--dscp 24`, this is a
client side setting. A sample invocation using this flag is:

``` console
iperf3 --dscp 24 -c 127.0.0.1
```

To set the DSCP value of 24 in the
[NCCL](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/env.html) testing:
```console
export NCCL_IB_TC=96
```

The value of 96 is derived from the integer value 24 bit-shifted left by 2
places.

##### DSCP bits and VXLAN

When RoCE traffic is using VXLAN, the inner packet DSCP information is copied
to the outer packet at the time of encapsulation. Likewise the outer DSCP
information is copied to the inner packet when the packet is decapsulated.
This process preserves the traffic classification even through a VXLAN tunnel.

#### What RoCE mode configures

`roce: true` is a single switch-level setting. It applies a fixed set of
lossless Ethernet configuration to the switch as one unit:

- Buffer sizing for the lossless queues
- Priority Flow Control (PFC) on the RDMA traffic class
- Explicit Congestion Notification (ECN) marking
- Queue scheduling between the traffic classes in the table above

Enabling `roce` makes the Fabric agent invoke the switch operating system's
built-in RoCE configuration, which applies these settings. The Fabric API has
no fields for adjusting individual PFC, ECN, buffer or scheduler parameters, so
they can't be changed per fabric or per switch.

!!! warning
    Do not change these settings through the switch CLI. The Fabric agent
    does not track individual parameter values, so manual changes are
    unsupported and are lost when RoCE mode is disabled and enabled again.

RoCE mode is enabled per switch. PFC and ECN only work end to end when every
switch on the traffic path uses the same configuration, so enable `roce` on all
switches that carry RoCE traffic, and configure the end hosts to match the DSCP
values in the table above.

#### RoCE Traffic Spreading

The RoCE protocol contains another input for hashing of traffic to ensure load is
spread across links. On Broadcom SONiC switches that support it, enable `ecmp.roceQPN`, which includes the QPN in the hash calculation.
Check the QPN column in the [switch catalog](../reference/profiles.md).

To spread RoCE traffic, including VXLAN-encapsulated RoCE, Cumulus Linux supports adaptive routing.
Adaptive routing is available on Spectrum-4 and later ASICs, but 800G ports
must be broken out to smaller bandwidths or run at a lower bandwidth. For more details and restrictions see [adaptive routing](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux-519/Layer-3/Routing/Equal-Cost-Multipath-Load-Sharing/#adaptive-routing-1).
Adaptive routing is a feature of the Spectrum-X networking platform which is both
NVIDIA host-side NICs and NVIDIA switches. The Hedgehog fabric can enable
adaptive routing on NVIDIA switches.

## Switch Groups

The `SwitchGroup` is just a marker at that point and doesn't have any configuration options.

```{.yaml .annotate linenums="1" title="SwitchGroup.yaml"}
apiVersion: wiring.githedgehog.com/v1beta1
kind: SwitchGroup
metadata:
  name: border
  namespace: default
spec: {}
```

## Redundancy Groups

Redundancy groups are used to define the redundancy between switches. It's a regular `SwitchGroup` used by multiple
switches. ESLAG (EVPN Multi-Homing) is the recommended approach and supports up to 4 switches. A switch can only
belong to a single redundancy group.

Connections with type `eslag` are used to define the server connections to switches. They are only supported if the
switch belongs to a redundancy group with the corresponding type.

To define an ESLAG redundancy group, create a `SwitchGroup` object and assign it to the switches using the
`redundancy` field.

Example of switch configured for ESLAG:

```{.yaml .annotate linenums="1" title="SwitchGroup-Switch-example.yaml"}
apiVersion: wiring.githedgehog.com/v1beta1
kind: SwitchGroup
metadata:
  name: eslag-1
  namespace: default
spec: {}
---
apiVersion: wiring.githedgehog.com/v1beta1
kind: Switch
metadata:
  name: s5248-03
  namespace: default
spec:
  ...
  redundancy:
    group: eslag-1
    type: eslag
  ...
```

## Servers

Regular workload server:

```{.yaml .annotate linenums="1" title="Server.yaml"}
apiVersion: wiring.githedgehog.com/v1beta1
kind: Server
metadata:
  name: server-1
  namespace: default
spec:
  description: MH s5248-01/E1 s5248-02/E1
```

If a server advertises an LLDP system name that isn't the name of its `Server` object, it can be declared with
the optional `spec.inspect.expectedSysName` field:

```{.yaml .annotate linenums="1" title="Server.yaml"}
apiVersion: wiring.githedgehog.com/v1beta1
kind: Server
metadata:
  name: server-1
  namespace: default
spec:
  inspect:
    expectedSysName: server-1.example.com
```

The field is optional: servers that don't set it are matched by the object name, with some common suffixes and
prefixes ignored. See [LLDP Neighbors](../troubleshooting/lldp.md) for how the matching works.
