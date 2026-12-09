# Changelog

## [0.2.0](https://github.com/numspot/cluster-api-provider-composite/compare/v0.1.0...v0.2.0) (2026-12-09)

### Features

- Add a Docker-provider quickstart with an isolated kind management cluster, a
  kubeadm control plane and a native Docker worker. Endpoint handoff remains
  explicit test-fixture wiring, not automatic native-to-Composite discovery.
- Document the standalone Cluster API architecture with editable diagrams and an
  SVG preview.

### Bug fixes

- Reconcile provider attachments independently so a local pin, profile, source or
  native-operation failure does not block valid new attachments or sibling recovery.
  Global identity, canonical-name, zone and binding-record checks still fail closed.
- Compare provider-local pins by decoded identity rather than JSON formatting while
  rejecting malformed, duplicate, unknown or conflicting fields. Preserve durable
  bindings, safe retirement and bounded provider/source mismatch diagnostics.

### Security and contribution checks

- Upgrade OpenTelemetry to 1.47.0 and refresh its required transitive dependencies
  to fix [GO-2026-6974](https://pkg.go.dev/vuln/GO-2026-6974).
- Harden source-publication hygiene, remove private/development-only material and
  enforce author-matching DCO sign-offs on contribution commits.

### Compatibility and limitations

- Provider release series `0.2` retains the Cluster API `v1beta2` contract and the
  existing Composite `v1beta2` APIs; the `0.1` series declaration remains available.
- Remove the Managed Service Controller integration and its examples. Configure
  standalone CAPI resources and namespaced CompositeProvider attachments instead.
- Existing ownership, source UID/generation pins and retired-name reservations are
  unchanged. Automatic rebinding and annotation-editing recovery are unsupported.
- This remains a pre-1.0 provider. Validate native worker, control-plane, network and
  storage compatibility against the intended provider stack before upgrading.

## [0.1.0](https://github.com/numspot/cluster-api-provider-composite/releases/tag/v0.1.0) (2026-10-27)

### Features

- Coordinate native infrastructure clusters and kubeadm bootstrap templates through
  the Cluster API `v1beta2` contract, without introducing a worker controller or
  cloud SDK translation layer.
- Provide reusable `CompositeProviderTemplate` profiles, namespaced
  `CompositeProvider` attachments, exact JSON override policies, immutable source
  identity pins, and ownership-safe reconciliation and teardown.
- Support empty compositions, canonical and additional regional infrastructure,
  credential-name injection, and read-only native worker-pool observations.

### Distribution

- Release matching Linux amd64/arm64 operator images, Linux/macOS amd64/arm64
  binaries and checksums, a Helm chart, and clusterctl installation assets.
- Gate publication on source/API/generated checks, race/envtest tests, packaging
  verification and security scans; promote the exact tested image archives and
  share one digest-pinned chart between GitHub and OCI publication.
- Stage the complete GitHub asset inventory in a reviewed draft before final
  protected publication verifies release and tag immutability.
- Provide custom clusterctl registration and concrete installation defaults, with
  real provider-generation and isolated API installation/inventory regressions.

### Compatibility and limitations

- All four Composite CRDs serve/store
  `infrastructure.cluster.x-k8s.io/v1beta2`; provider release series `0.1` declares
  the Cluster API `v1beta2` contract.
- This is an initial pre-1.0 release, not a guarantee of API stability or production
  support. Native worker, control-plane, network and storage compatibility must be
  verified for the intended provider stack.
- Historical cluster provider-binding formats and transparent source/profile
  rebinding are unsupported. Composite does not provision or manage native workers.
