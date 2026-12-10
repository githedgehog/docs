# Introduction

The Hedgehog Open Network Fabric is an open networking platform that brings the user experience enjoyed by so many in the
public cloud to private environments. It comes without vendor lock-in.

The Fabric is built around the concept of VPCs (Virtual Private Clouds), similar to public cloud offerings. It provides a
multi-tenant API to define the user intent on network isolation and connectivity, which is automatically transformed
into configuration for switches and software appliances.

Under the hood, the Fabric builds a BGP EVPN/VXLAN overlay on a spine-leaf topology, and its Gateway nodes use NVIDIA
ConnectX-7 NICs. See [supported devices](install-upgrade/supported-devices.md) for the full list of switches.

You can read more about its [concepts](concepts/overview.md) and [architecture](architecture/overview.md) in the
documentation.

The Fabric can be deployed on switches running [Broadcom SONiC or NVIDIA Cumulus Linux](reference/profiles.md) and simplifies configuration of [RoCEv2 and lossless Ethernet](user-guide/devices.md#rdma-over-converged-ethernet-roce-version-2).

You can find out how to [download](getting-started/download.md) and try the Fabric on the self-hosted
[fully virtualized lab](vlab/overview.md) or on [hardware](install-upgrade/install.md).

The source of this documentation is available as plain Markdown in the [githedgehog/docs GitHub repository](https://github.com/githedgehog/docs).
