# Rate limiting and ingress policy (experimental)

Currently the dataplane has an experimental set of annotations which enables hardware offloading
of Gateway ingress and rate limiting of peering. This API is early and will certainly change. It is [documented](https://github.com/githedgehog/dataplane/blob/main/docs/rate-limiting.md)
in dataplane repo to avoid churning official docs. This API is exposing
underlying functionality from the [NVIDIA ConnectX NICs](../install-upgrade/requirements.md#gateway-node).
