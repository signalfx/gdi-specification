# Changelog

## [Unreleased]

### Configuration

#### Breaking changes

- Require instrumentation libraries with CPU profiling capabilities to define,
  document, and enforce a runtime-specific minimum AlwaysOn CPU profiling
  sampling interval across all configuration sources.
  [#430](https://github.com/signalfx/gdi-specification/pull/430)

#### Enhancements

- Add initial configuration for OpAMP clients.
  [#375](https://github.com/signalfx/gdi-specification/pull/375)
- Require referencing GitHub Actions by commit hash.
  [#385](https://github.com/signalfx/gdi-specification/pull/385)
- Update `OTEL_EXPERIMENTAL_CONFIG_FILE` to `OTEL_CONFIG_FILE`.
  [#390](https://github.com/signalfx/gdi-specification/pull/390)
- Add new document describing Combined Agent behavior.
  [#408](https://github.com/signalfx/gdi-specification/pull/408)
- Define optional thread lock reporting settings for Always On CPU and snapshot
  profilers.
- Add `SPLUNK_OPAMP_REMOTE_CONFIG_UPDATE_THROTTLING_INTERVAL` and the OpAMP YAML
  setting `features.remote_config.update_throttling_interval`.
  [#441](https://github.com/signalfx/gdi-specification/pull/441)

#### Bugfixes

### Versioning

#### Enhancements

- Allow stable components to tighten runtime or dependency version requirements
  for security fixes. Clarify compatibility and release note requirements for
  such fixes.
  [#431](https://github.com/signalfx/gdi-specification/pull/431)

### Repository

#### Breaking changes

#### Enhancements

- Remove the requirement to update dependent examples in the archived Splunk
  OpenTelemetry example repository to use the latest release.
  [#438](https://github.com/signalfx/gdi-specification/pull/438)
- Require all releases to include a software bill of materials (SBOM) in SPDX
  format. [#439](https://github.com/signalfx/gdi-specification/pull/439)

#### Bugfixes

### Behaviors

#### Breaking changes

#### Enhancements

- Describe thread lock information and independent lock reporting controls for
  Always On CPU and snapshot profilers.

#### Bugfixes

### Semantic Conventions

#### Breaking changes

#### Enhancements

- Define eBPF profile mapping and unsupported measurements.

#### Bugfixes

### OpAMP Data Model

#### Enhancements

- Make reporting `OTEL_EXPERIMENTAL_CONFIG_FILE` in effective configuration
  optional for agents that support the variable.
- Describe reporting thread lock information in effective configuration for
  multithreaded runtimes.
- Define how remote configuration controls thread lock reporting for
  multithreaded runtimes.
- Clarify that OpAMP remote configuration updates carry a complete file and
  replace the previous remote configuration.
  [#435](https://github.com/signalfx/gdi-specification/pull/435)
- Define optional throttling for OpAMP remote configuration updates.
  [#441](https://github.com/signalfx/gdi-specification/pull/441)

#### Bugfixes

- Fixed inconsistency between configuration options and reported effective
  configuration.
  Effective config now reports `SPLUNK_SNAPSHOT_SAMPLING_INTERVAL` instead of
  `SPLUNK_SNAPSHOT_PROFILER_SAMPLING_INTERVAL`.
  [#424](https://github.com/signalfx/gdi-specification/pull/424)

## [1.10.0] - 2026-10-23

### Configuration

#### Breaking changes

- Align attribute, span event, and span link count limits with the OpenTelemetry
  default of `128` instead of using unlimited or higher defaults, mitigating
  potential denial of service through unbounded telemetry collections. Users
  that need higher limits can explicitly configure the affected
  `OTEL_*_COUNT_LIMIT` variables. Values approximating the previous defaults
  increase memory usage and exposure to resource exhaustion.
  [#414](https://github.com/signalfx/gdi-specification/pull/414)

#### Enhancements

- Add initial configuration for OpAMP clients.
  [#375](https://github.com/signalfx/gdi-specification/pull/375)
- Require referencing GitHub Actions by commit hash.
  [#385](https://github.com/signalfx/gdi-specification/pull/385)
- Update `OTEL_EXPERIMENTAL_CONFIG_FILE` to `OTEL_CONFIG_FILE`.
  [#390](https://github.com/signalfx/gdi-specification/pull/390)

### Versioning

#### Enhancements

- Allow narrowly scoped security-related changes to stable behavior,
  configuration defaults, and supported values without a `MAJOR` version
  increment, with release notes documenting the security rationale, user impact,
  and migration options.
  [#416](https://github.com/signalfx/gdi-specification/pull/416)

### OpAMP Data Model

#### Enhancements

- Align OpAMP data model guidance with upstream `opamp-spec`.
- Add initial data model for agent identify with OpAMP.
  [#379](https://github.com/signalfx/gdi-specification/pull/379)
- Add support for remote config.
  [#396](https://github.com/signalfx/gdi-specification/pull/396),
  [#402](https://github.com/signalfx/gdi-specification/pull/402),
  [#406](https://github.com/signalfx/gdi-specification/pull/406),
  [#412](https://github.com/signalfx/gdi-specification/pull/412)
- Add support for callgraph selection probability
  in the effective configuration.
  [#409](https://github.com/signalfx/gdi-specification/pull/409)
  [#411](https://github.com/signalfx/gdi-specification/pull/411)

## [1.9.0] - 2026-04-07

### Configuration

#### Enhancements

- Change ingestion URL templates by replacing `signalfx.com`
  endpoints with `observability.splunkcloud.com`.
  [#378](https://github.com/signalfx/gdi-specification/pull/378)

### Behaviors

#### Breaking changes

- Changed selection algorithm for snapshot profiling.
  [#381](https://github.com/signalfx/gdi-specification/pull/381)

## [1.8.0] - 2025-12-17

### Configuration

#### Breaking changes

- Remove definitions for Real User Monitoring.
  [#344](https://github.com/signalfx/gdi-specification/pull/344)

#### Enhancements

- Add experimental configuration definition for snapshot profiling.
  [#353](https://github.com/signalfx/gdi-specification/pull/353),
  [#358](https://github.com/signalfx/gdi-specification/pull/358),
  [#368](https://github.com/signalfx/gdi-specification/pull/368)
- Add experimental definition for Splunk specific fields for file
  based configuration.
  [#355](https://github.com/signalfx/gdi-specification/pull/355)

### Repository

#### Enhancements

- Define where to store deployment repositories.
  [#345](https://github.com/signalfx/gdi-specification/pull/345)

#### Bugfixes

- Fix link to Splunk documentation in `CONTRIBUTING.md` template.
  [#346](https://github.com/signalfx/gdi-specification/pull/346)
- Fix information how to contribute to documentation in
  `CONTRIBUTING.md` template.
  [#347](https://github.com/signalfx/gdi-specification/pull/347)

### Behaviors

#### Enhancements

- Add experimental definitions for context propagation between
  Splunk and AppD agents.
  [#335](https://github.com/signalfx/gdi-specification/pull/335),
  [#338](https://github.com/signalfx/gdi-specification/pull/338)
- Describe Trace Snapshot Profiling.
  [#362](https://github.com/signalfx/gdi-specification/pull/362)

### Semantic Conventions

#### Enhancements

- Define the `profiling.instrumentation.source` attribute with valid values
  of `continuous` and `snapshot`.
  [#362](https://github.com/signalfx/gdi-specification/pull/362)

## [1.7.0] - 2025-01-07

### Configuration

#### Enhancements

- `SPLUNK_PROFILER_CALL_STACK_INTERVAL` defaults to `1000` for single-threaded runtimes.
  [#325](https://github.com/signalfx/gdi-specification/pull/325)

### Repository

#### Enhancements

- Clarify the default sampling algorithm.
  [#284](https://github.com/signalfx/gdi-specification/pull/284)
- Require a CLA Assistant GitHub workflow.
  [#269](https://github.com/signalfx/gdi-specification/pull/269)
- Update the CLA notice in `CONTRIBUTING.md` template.
  [#269](https://github.com/signalfx/gdi-specification/pull/269)
  [#274](https://github.com/signalfx/gdi-specification/pull/274)
- Add Renovate as an acceptable alternative to Dependabot.
  [#271](https://github.com/signalfx/gdi-specification/pull/271)
- Add disk buffering configuration options for RUM mobile instrumentation
  libraries.
  [#275](https://github.com/signalfx/gdi-specification/pull/275)
- Update telemetry resource attributes
  [#277](https://github.com/signalfx/gdi-specification/pull/277):
  - Deprecate `splunk.distro.version`,
  - Change `telemetry.auto.version` to `telemetry.distro.version`,
  - Add `telemetry.distro.name` resource attribute.
- Relax name restrictions to include Cisco/AppDynamics.
  [#308](https://github.com/signalfx/gdi-specification/pull/308)

### Semantic Conventions

#### Enhancements

- Deprecate `text` format for `profiling.data.format`.
  [#285](https://github.com/signalfx/gdi-specification/pull/285)

## [1.6.0] - 2023-09-14

### Configuration

#### Enhancements

- Update the log message when `service.name` resource attribute is not set.

### Repository

#### Enhancements

- Update `CONTRIBUTING.md` template to require signing commits.
- Suggest changelog sub-sections and labels.
- Require releases to contain a link to the upstream release notes.
- Add repository permission exception for bot accounts.
- Remove `signalfx/gdi-specification-*` teams from permissions.
- Add admins team.

## [1.5.0] - 2023-03-30

### Configuration

#### Bugfixes

- Remove `SPLUNK_METRICS_ENDPOINT` from Instrumentation Libraries
  (it was never really stable).

#### Enhancements

- Add `SPLUNK_PROFILER_MEMORY_ENABLED`.
- Deprecate `jaeger-thrift-splunk` option for `OTEL_TRACES_EXPORTER`.
- Remove the policy regarding Zipkin exporter.
- OTLP exporter can use either `grpc` or `http/protobuf`
  as the default transport protocol.

### Repository

#### Enhancements

- Add tag protection rule requirement.
- Add Dependabot security configuration requirements.
- Grant Admin role for maintainers team.
- Allow using the documentation public repository
  and reference it in the `CONTRIBUTING.md` template.
- Require documenting all configuration parameters
  that are relevant to Splunk Observability Cloud.
- Require documenting all configuration parameters
  whose default or accepted values deviate from upstream.

### Semantic Conventions

#### Breaking Changes

- Remove `telemetry.sdk.language` attribute from `ResourceLogs.resource`.

#### Bugfixes

- Remove redunant and conflicting statement about file and line for `ResourceLogs`.

#### Enhancements

- Recommened adding `container.id`, `host.id`, `process.pid` attributes
  to `ResourceLogs.resource`.
- Recommend setting process resource attributes.
- Recommend collecting runtime environment metrics.
- Add a required `profiling.data.total.frame.count` attribute
  to `LogRecord` for `pprof-gzip-base64`.
- Relax the meaning of `allocation` in `LogRecord` for `pprof-gzip-base64`.

## [1.4.0] - 2022-08-16

### Configuration

- The RUM configuration is now stable.

### Semantic Conventions

#### Breaking Changes

- Remove `namespace` field from profiling stack-trace lines and incorporate it
  to the function field.
- Remove line and column ranges in profiling stack-trace lines.

#### Bugfixes

- Clarify that there are two metadata lines (thread metadata and thread state),
  both of which can be left empty, containing only the newline.

#### Enhancements

- Add a required `telemetry.sdk.language` attribute to `ResourceLogs.resource`.
- Allow `:` characters in file names.
- Clarify `source.event.period` unit is milliseconds.

## [1.3.0] - 2022-05-19

### General

- Add support information into versioning specification.
- Add behaviors specification.
- Refactor profiling into existing specification structure.

#### Bug fixes

- Replaced the example for Java system properties in `specification/configuration.md`.
- Increase profiling rate from 1s to 10s.

### Configuration

#### Breaking Changes

- Change the Kubernetes package management solutions configuration option
  default for `splunkPlatform.metricsEnabled` to be `false`.

#### Enhancements

- Add `SPLUNK_REALM` to required environment variables that need to be
  supported by instrumentation libraries.
- Add `SPLUNK_PROFILER*` environment variables
  (`SPLUNK_PROFILER_CALL_STACK_INTERVAL`, `SPLUNK_PROFILER_ENABLED`,
  `SPLUNK_PROFILER_LOGS_ENDPOINT`) to the required configuration for
  instrumentation libraries.
- Add `OTEL_TRACES_EXPORTER` to required environment variables that need to be
  supported by serverless instrumentation libraries.

### Semantic Conventions

#### Breaking Changes

- Use `os.name` instead of `os.type` for mobile RUM libraries.

#### Bugfixes

- Correct stability guarantee of the RUM section as experimental.

#### Enhancements

- Add experimental profiling semantic conventions.

## [1.2.0] - 2021-11-15

### General

#### Bug fixes

- Properly use the terms "component" and "GDI repository".

### Configuration

#### Enhancements

- Add experimental specification for the configuration for Kubernetes package
  management solutions.

#### Bug fixes

- Properly specify configuration statuses for RUM and serverless. These
  sections of the configuration specification are not stable and are correctly
  identified as such now.
- Clarify requirement for RUM `beaconEndpoint` configuration value to be HTTPS
  only on systems that allow such enforcement.

### Versioning

#### Enhancements

- Add information about packaging project versioning. This allows packaging
  projects to be released as stable without the need for the project they
  package to be stable.

## [1.1.0] - 2021-10-26

### Repository

- Update template CODEOWNERS file to include the Splunk documentation team.
- Add repository LICENSE template.
- Clarify maintainer and approver teams can be shared across repositories.

### Configuration

- Add support for the `OTEL_SERVICE_NAME` environment variable.
- Remove suggestion for end users of instrumentation libraries to provide
  configuration.
- Add RUM libraries configuration specification.
- Set the default value for `OTEL_ATTRIBUTE_VALUE_LENGTH_LIMIT` to `12000`,
  instead of the default OpenTelemetry of unlimited.
- Require repositories to link to official Splunk docs in `README.md`.
- Add Serverless libraries configuration specification.

### Profiling

- Initial, experimental, specification for profiling libraries added.

## [1.0.0] - 2021-06-01

### General

- First stable release of the GDI specification. This release includes stable
  requirements and recommendations for GDI repository composition and
  versioning and Splunk distributions of OpenTelemetry configuration.

## [1.0.0-rc.3] - 2021-05-25

### General

- Update stability guarantee for all specification documents.

---

## [1.0.0-rc.2] - 2021-05-19

### General

- How experimental components are added and maintained in a project is now
  specified.
- Recommendations and requirements for distribution semantic conventions have
  been added.

### Repository

#### Enhancements

- Guidance for repository permissions have been clarified. No individual is
  allowed to be granted permissions and all approvers now are assigned write
  permission to the repository.
- Relaxed requirement to include a `RELEASING.md` file. Projects with private
  build processes should not publish this information.

### Versioning

#### Enhancements

- Clarified that the versioning policy applies to components of repositories.

---

## [1.0.0-rc.1] - 2021-05-06

### General

- Initial README, configuration, repository, and versioning specification
- Initial contributing and changelog files
- Initial CODEOWNERS

### Notes

- Primary focus is on Instrumentation Libraries for initial 1.0 release
- Initial Collector specification defined

[Unreleased]: https://github.com/signalfx/gdi-specification/compare/v1.10.0...HEAD
[1.10.0]: https://github.com/signalfx/gdi-specification/releases/tag/v1.10.0
[1.9.0]: https://github.com/signalfx/gdi-specification/releases/tag/v1.9.0
[1.8.0]: https://github.com/signalfx/gdi-specification/releases/tag/v1.8.0
[1.7.0]: https://github.com/signalfx/gdi-specification/releases/tag/v1.7.0
[1.6.0]: https://github.com/signalfx/gdi-specification/releases/tag/v1.6.0
[1.5.0]: https://github.com/signalfx/gdi-specification/releases/tag/v1.5.0
[1.4.0]: https://github.com/signalfx/gdi-specification/releases/tag/v1.4.0
[1.3.0]: https://github.com/signalfx/gdi-specification/releases/tag/v1.3.0
[1.2.0]: https://github.com/signalfx/gdi-specification/releases/tag/v1.2.0
[1.1.0]: https://github.com/signalfx/gdi-specification/releases/tag/v1.1.0
[1.0.0]: https://github.com/signalfx/gdi-specification/releases/tag/v1.0.0
[1.0.0-rc.3]: https://github.com/signalfx/gdi-specification/releases/tag/v1.0.0-rc.3
[1.0.0-rc.2]: https://github.com/signalfx/gdi-specification/releases/tag/v1.0.0-rc.2
[1.0.0-rc.1]: https://github.com/signalfx/gdi-specification/releases/tag/v1.0.0-rc.1
