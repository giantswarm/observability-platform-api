# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.7.0] - 2026-12-30

### Changed

- Update architect to v10.18.0 (giantswarm/observability-platform-api#155)
- Allow an empty `auth.jwt.providers` when `basicAuth.agentCredential` gives every enabled backend a Basic Auth route, so an install that only serves agents needs no OIDC issuer. Otherwise the render still fails, now naming each backend left without routes.
- Fail the render when `basicAuth.hostname` equals the `hostname` of a backend with a Basic Auth route.

### Added

- Add the `make test-tempo` end-to-end test for Tempo, with the `make dex-token` and `make update-tempo-protoset` helpers.
- Add optional AgentCredential Basic Auth for the Mimir, Loki and Tempo write paths (`basicAuth.agentCredential`), off by default.

### Fixed

- Stop forwarding Basic Auth passwords to Mimir and Loki: the Basic Auth read routes now remove the `Authorization` header after checking it, as the new write routes do.

## [0.6.0] - 2026-10-15

### Changed

- Change the missing `X-Scope-OrgID` response body from `Bad Request` to `Missing X-Scope-OrgID header` in the Loki, Mimir, Tempo and Basic Auth `headers-check` filters. The status stays `401`.
- Fail the render when `loki.enabled`, `mimir.enabled` or `tempo.enabled` is true and `auth.jwt.providers` is empty.

### Removed

- Remove the Loki OTLP gRPC route and `loki.write.grpc`. Loki serves OTLP over HTTP only.

### Fixed

- The `helm.sh/chart` label is valid for long chart versions: the 63-character cut trims the whole trailing run of `-`, `.` and `_`.

## [0.5.0] - 2026-08-31

### Added

- Add `loki.write.requestMirror`, an optional `RequestMirror` filter on the Loki write route. Disabled by default.
- Add opt-in Basic Auth read routes for Mimir and Loki on a dedicated hostname (`basicAuth.*`, disabled by default).

## [0.4.0] - 2026-03-24

### Added

- Added new gRPC routes for Loki and Tempo write

### Changed

- Rename `mimir.writeRewritePaths` → `mimir.write.stripPrefixPaths` to clarify that the `/prometheus` prefix is stripped before forwarding; add equivalent `stripPrefixPaths: []` defaults to loki and tempo write config.
- Expose Tempo gRPC backend config in values (`tempo.read.grpc.backendService`, `tempo.read.grpc.backendPort`) instead of hardcoding in the template.
- Expose Loki and Mimir backend config in values (`loki.read.backendService`, `loki.read.backendPort`, `loki.write.backendService`, `loki.write.backendPort`, `mimir.read.backendService`, `mimir.read.backendPort`, `mimir.write.backendService`, `mimir.write.backendPort`) instead of hardcoding in the template.
- Restructure Helm templates into per-service subdirectories (`templates/loki/`, `templates/mimir/`, `templates/tempo/`).
- Share `HTTPRouteFilter` resources within each service: a single `headers-check` filter and (for Mimir/Tempo) a single `rewrite` filter are now referenced by all routes in that service namespace.

## [0.3.0] - 2026-03-11

### Added

- Add OTLP ingestion paths to Mimir and Loki HTTPRoutes

## [0.2.0] - 2026-03-04

### Added

- Add Gateway API `HTTPRoute` resources for Loki, Mimir, and Tempo (read and write), replacing the previous NGINX ingress setup.
- Add native JWT authentication via Envoy Gateway `SecurityPolicy.jwt`, supporting multiple OIDC providers (e.g. Dex, Azure AD). Configurable via `auth.jwt.providers`.
- Add `/loki/api/v1/rules` to the Loki read routes.
- Add `GRPCRoute` for Tempo gRPC traffic (port 9095), routing all `tempopb.*` services to `tempo-query-frontend` with JWT enforcement via `SecurityPolicy`.

### Changed

- Replace NGINX ingress-based auth (`nginx.ingress.kubernetes.io/auth-url`) with Envoy Gateway `SecurityPolicy` JWT validation — no external auth service (oauth2-proxy or Dex extAuth) required.
- Change missing `X-Scope-OrgID` response code from `400` to `401` across all routes.
- When `auth.jwt.providers` is empty and a service is enabled, routes are silently not rendered (no chart error). Previously the chart would fail with an error.
- Fix Tempo gRPC route service regex from `tempopb` to `tempopb\.[^/]+` to correctly match package-qualified service names (e.g. `tempopb.StreamingQuerier`).

### Removed

- Remove dependency on oauth2-proxy for write route authentication.
- Remove Envoy Gateway `Backend` CRD and `extAuth` configuration in favour of inline JWT validation.

## [0.1.2] - 2026-02-12

### Changed

- Change team annotation in `Chart.yaml` to OpenContainers format (`io.giantswarm.application.team`).

## [0.1.1] - 2026-01-30

### Changed

- Build with up-to-date pipelines.
- Enable TLS secret configuration for the ingresses. The default now changes to having a single shared secret per host in one namespace to avoid Let's Encrypt rate limiting
- Add Gateway API and Envoy Gateway resources.

## [0.1.0] - 2025-01-29

### Added

- add ingress template
- skaffolding of the application template

[Unreleased]: https://github.com/giantswarm/observability-platform-api/compare/v0.7.0...HEAD
[0.7.0]: https://github.com/giantswarm/observability-platform-api/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/giantswarm/observability-platform-api/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/giantswarm/observability-platform-api/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/giantswarm/observability-platform-api/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/giantswarm/observability-platform-api/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/giantswarm/observability-platform-api/compare/v0.1.2...v0.2.0
[0.1.2]: https://github.com/giantswarm/observability-platform-api/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/giantswarm/observability-platform-api/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/giantswarm/observability-platform-api/releases/tag/v0.1.0
