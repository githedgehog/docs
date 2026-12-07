# Rate limiting and ingress policy (alpha API)

Currently the dataplane has an experimental API which enables hardware offloading
of peering and ACLs. This API is early and will certainly change. It is [documented](https://github.com/githedgehog/dataplane/blob/main/docs/rate-limiting.md)
in dataplane repo to avoid churning official docs. This API is exposing
underlaying functionality from the [NVIDIA ConnectX NICs](../install-upgrade/requirements.md#gateway-node).
