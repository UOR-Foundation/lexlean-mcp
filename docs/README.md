# Documentation and source ownership register

Source ownership is not a maintainer appointment. [MAINTAINERS.md](../MAINTAINERS.md) records the observed authority boundary.

| Area | Authoritative source or boundary | Qualification route |
| --- | --- | --- |
| Formal product, architecture and claims | [src](../src), [model](../model), [language](../language), [lexlean.lock](../lexlean.lock) | [MODEL-CHECK.md](../MODEL-CHECK.md), generated [CONFORMANCE.md](../CONFORMANCE.md), native verification |
| Features, tool and effect contracts | [features](../features), [TOOLS.md](../TOOLS.md), [EFFECTS.md](../EFFECTS.md) | Registered scenarios and typed negative tests |
| Generated exports and native host | [crates](../crates), [ENGINE-HOST.md](../ENGINE-HOST.md), [xtask](../xtask) | Export parity and locked workspace acceptance |
| Gateway and external protocol boundary | [gateway](../gateway), [GATEWAY.md](../GATEWAY.md), [GATEWAY-CONFORMANCE.md](../GATEWAY-CONFORMANCE.md) | Pinned MCP suite, explicit waiting failures and gateway build evidence |
| Threats, verification and operational quality | [SECURITY.md](../SECURITY.md), [QUALITY.md](../QUALITY.md), [VERIFIER.md](../VERIFIER.md), [SIGNING.md](../SIGNING.md), [OBSERVABILITY.md](../OBSERVABILITY.md), [STORE.md](../STORE.md) | Registered measurements and stated limitations |
| Deployment and release | [deploy](../deploy), [DEPLOYMENT.md](../DEPLOYMENT.md), [IMAGES.md](../IMAGES.md), [.github/workflows](../.github/workflows) | Separate qualified publication and deployment authority |
| SDK, acceptance and governance | [prismpm.lock](../prismpm.lock), [Justfile](../Justfile), [CI.md](../CI.md), [GOVERNANCE.md](../GOVERNANCE.md), [VERIFICATION.md](../VERIFICATION.md) | Locked native acceptance, actual provider checks and authenticated decisions |

Update affected entries when source boundaries change. Do not independently edit generated evidence. This initial register does not establish exhaustive architecture coverage or effective enforcement.
