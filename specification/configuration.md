# Configuration

**Status**: [Mixed](../README.md#versioning-and-status-of-the-specification)

One or more configuration variables may be needed to properly configure GDI
repositories. Components that can be configured with environment variables MUST
support configuration of these variables using environment variables. Any
component that cannot be configured with environment variables MUST support
configuration of these variables using an alternate method. Any component MAY
support configuration of these variables by additional methods.

GDI repositories MUST adopt stable and SHOULD adopt experimental configuration
variables in the [OpenTelemetry
Specification](https://github.com/open-telemetry/opentelemetry-specification)
before proposing variables to the GDI specification. If a new configuration
variable is needed by a GDI repository it MUST be brought to the GDI
specification as a GitHub issue. The GDI specification maintainers SHOULD
consider introducing needed configuration variables to the OpenTelemetry
repository before approving Splunk-specific configuration variables.

If a GDI repository requires an immediate configuration variable that is not
available in the OpenTelemetry specification and not available in the GDI
specification, the repository MAY introduce a repository-specific configuration
variable until the GDI specification maintainers make a decision. Any
repository-specific configuration variable defined SHOULD be prefixed with
`SPLUNK_` and MUST NOT be marked as stable unless added to the GDI
specification. Upon resolution by the GDI specification, the GDI repository MUST
change the repository-specific configuration variable by the repository's next minor
release. This change MAY result in a breaking change so caution should be
exhibited when considering repository-specific configuration variables.

Splunk-specific configuration variables defined in the GDI specification MUST
be prefixed with `SPLUNK_`. Furthermore, configuration specific to Splunk
Observability Cloud MUST be prefixed with `SPLUNK_OBSERVABILITY_` and to Splunk
Enterprise or Splunk Cloud MUST be prefixed with `SPLUNK_PLATFORM_`. If a
Splunk-specific configuration variable is declared as stable in the GDI
specification and later the OpenTelemetry specification declares a similar
variable as stable, the GDI specification MUST adopt the OpenTelemetry
configuration variable and SHOULD mark the GDI specification configuration
variable as deprecated by the next minor release. In addition to defining
Splunk-specification configuration variables, the GDI specification MAY require
specific OpenTelemetry configuration variables be supported. If it does, the
GDI specification MAY require certain values be supported including a specific
default value.

Whenever a configuration variable changes its name, a stable GDI repository
(version >= 1.0) MUST support both old and new names until the next major
release is done. The old configuration variable MUST NOT be removed in a minor
release. GDI repositories that are not yet stable (version < 1.0) SHOULD follow
this rule, but they are not required to. When it is detected that a user uses
the old configuration variable a warning SHOULD be logged: the warning SHOULD
state that the old variable is deprecated, the new one should be used instead,
and that the old one will be removed in the next major release (not stable GDI
repositories MAY remove deprecated features in any future release).

Installation and configuration MUST optimize for customer experience and
time-to-value. Installation and configuration MAY provide a mechanism for
advanced or custom settings. As an example, the default installation for
instrumentation libraries should provide everything needed to configure W3C and
B3 as well as OTLP and Jaeger Thrift even though the default configuration is
set to W3C and OTLP. Installing all of these dependencies by default may result
in a large package, but makes it easy for users to switch settings via
configuration. An advanced installation process can be provided where the user
chooses what to install limiting the configuration options.

## Data Collector

**Status**: [Experimental](../README.md#versioning-and-status-of-the-specification)

It MUST be possible to configure a Data Collector instance using the following
environment variables:

|   Name (default value)   |                      Description                       |
|:------------------------:|:------------------------------------------------------:|
| `SPLUNK_ACCESS_TOKEN` () |    Access token added to exported data. \[1\]\[2\]     |
|    `SPLUNK_CONFIG` ()    |            Configuration file to use. \[1\]            |
|    `SPLUNK_REALM` ()     | Realm configured for the exporter endpoint. \[1\]\[2\] |

- \[1\]: Either `SPLUNK_ACCESS_TOKEN` and `SPLUNK_REALM` MUST be defined or
  `SPLUNK_CONFIG` MUST be defined. If `SPLUNK_ACCESS_TOKEN` and `SPLUNK_REALM`
  are defined, `SPLUNK_CONFIG` MAY be defined. If `SPLUNK_CONFIG` is
  defined, either, neither, or both of `SPLUNK_ACCESS_TOKEN` and
  `SPLUNK_REALM` MAY be defined.
- \[2\]: If the Data Collector is configured to export data to a Splunk back-end
  these options MUST be defined with valid values (this is the default behavior
  for the Data Collector). If the Data Collector is configured as an agent and
  the agent is configured to send to a Data Collector running as a gateway then
  these options are not required but MAY be defined if the gateway is configured
  to forward access tokens using the
  [`headers_setter` extension](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/extension/headerssetterextension).
  If `SPLUNK_CONFIG` is defined then these options are not required but MAY be
  defined.

### Kubernetes Package Management Solutions

**Status**: [Experimental](../README.md#versioning-and-status-of-the-specification)

While Kubernetes supports container technology that can be configured using
environment variables, package management solutions such as Helm charts and
Operators require YAML-based configuration. As a result, Kubernetes package
management solutions MUST support the YAML configuration options specified
below.

> Any option description listed as REQUIRED means a value for the option MUST
> be specified.

- `clusterName` ()             : [REQUIRED] Name of the cluster.
- `cloudProvider` ()           : Where Kubernetes is deployed.
- `distribution` ()            : Which distribution of Kubernetes is deployed.
- `environment` ()             : Name of the environment; if not defined then skipped.
- `agent`                      : Deployed as a DaemonSet.
  - `enabled` (`true`)         : Whether agent is deployed.
  - `config` ()                : Updates configuration. Non-list options merged,
                                 list options override.
- `gateway`                    : Deployed as a clustered Service and receives
                                 data from agent.
  - `enabled` (`false`)        : Whether gateway is deployed.
  - `config` ()                : Updates configuration. Non-list options merged,
                                 list options override.
- `clusterReceiver`            : Deployed as a single replica deployment and
                                 collects Kubernetes API cluster and event telemetry.
  - `enabled` (`true`)         : Whether k8sClusteReceiver is deployed. Ignored
                                 if `metricsEnabled` is `false`.
  - `config` ()                : Updates configuration. Non-list options merged,
                                 list options override.

In addition, at least one of the below configuration groups,
`splunkObservability` or `splunkPlatform`, MUST be specified.

> Any option description listed as REQUIRED means a value for the option MUST
> be specified in that section. Both `accessToken` and `token` values are
> stored as Kubernetes secrets. The secret key names are specified after this
> section. If Kubernetes secret keys are specified they will override the
> values specified below. In short, `accessToken` and `token` are required only
> if not specified in Kubernetes secrets.

- `splunkObservability`
  - `accessToken` ()           : [REQUIRED] Access token added to exported data.
  - `realm` ()                 : [REQUIRED] Realm configured for the exporter endpoint.
  - `logsEnabled` (`false`)    : Whether logs are collected and sent.
  - `metricsEnabled` (`true`)  : Whether metrics are collected, received, and sent.
  - `tracesEnabled` (`true`)   : Whether traces are received and sent.
- `splunkPlatform`
  - `token` ()                 : [REQUIRED] Token added to exported data.
  - `endpoint` ()              : [REQUIRED] Where to send exported data.
  - `logsEnabled` (`true`)     : Whether logs are collected and sent.
  - `metricsEnabled` (`false`) : Whether metrics are collected, received, and sent.

Finally, the below Kubernetes secret configuration options MUST be
supported:

- Splunk Observability
  - `splunk_observability_access_token`
- Splunk Platform
  - `splunk_platform_hec_token`
  - `splunk_platform_hec_client_cert`
  - `splunk_platform_hec_client_key`
  - `splunk_platform_hec_ca_file`

## Instrumentation Libraries

**Status**: [Stable](../README.md#versioning-and-status-of-the-specification)

For all use-cases that support environment variables (e.g. applications and
serverless), it MUST be possible to configure an Instrumentation Library
instance using the following environment variables:

| Name                                   | Default | Description                                                                                               |
|----------------------------------------|---------|-----------------------------------------------------------------------------------------------------------|
| `SPLUNK_ACCESS_TOKEN`                  |         | Access token added to exported data. [1]                                                                  |
| `SPLUNK_PROFILER_CALL_STACK_INTERVAL`  | [7]     | Interval at which call stacks are sampled (in ms) [5] [9]                                                 |
| `SPLUNK_PROFILER_ENABLED`              | false   | Whether CPU profiling is enabled. [2] [5]                                                                 |
| `SPLUNK_PROFILER_LOCKS_ENABLED`        | false   | Whether CPU profiling includes [thread lock information](behaviors.md#thread-lock-reporting). [2] [5] [8] |
| `SPLUNK_PROFILER_LOGS_ENDPOINT`        | *       | Where profiling data is sent. Defaults to the value in `OTEL_EXPORTER_OTLP_ENDPOINT` [5]                  |
| `SPLUNK_PROFILER_MEMORY_ENABLED`       | false   | Whether memory profiling is enabled. [2] [6]                                                              |
| `SPLUNK_REALM`                         | `none`  | Which realm to send exported data. [3]                                                                    |
| `SPLUNK_TRACE_RESPONSE_HEADER_ENABLED` | true    | Whether `Server-Timing` header is added to HTTP responses. [4]                                            |

- [1]: Not user required if another system performs the authentication. For
  example, instrumentation libraries SHOULD send data to a locally running
  agent. The agent MAY define the access token that is used. If the
  instrumentation library is configured to send data directly to a Splunk
  back-end then this variable MUST be defined. Even when sending to an agent,
  instrumentation libraries MAY define this option if the agent is configured
  to forward access tokens using the
  [`headers_setter` extension](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/extension/headerssetterextension).
  This environment variable MUST work for `otlp` and `jaeger-thrift-splunk`
  exporters.
- [2]: The instrumentation library uses this setting as the initial profiling
  state. When OpAMP remote configuration is enabled and accepted, remote
  configuration takes precedence over this setting for the current process.
  An instrumentation library whose profiling capability is deactivated MUST NOT
  introduce additional profiling-based overhead. It also MUST NOT emit
  profiling-based data.
- [3]: By default, instrumentation libraries are configured to send to a local
  collector (see `OTEL_TRACES_EXPORTER` below). If `SPLUNK_REALM` is set to
  anything besides `none` then the `OTEL_EXPORTER_*_ENDPOINT` is set to an
  [endpoint](https://dev.splunk.com/observability/docs/realms_in_endpoints/)
  based on the defined realm. If both `SPLUNK_REALM` and
  `OTEL_EXPORTER_*_ENDPOINT` are set then `OTEL_EXPORTER_*_ENDPOINT` takes
  precedence.
- [4]: If stitching of RUM spans and APM spans is desired then this parameter
  MUST be set to `true`.
- [5]: Applies only to instrumentation libraries with CPU profiling capabilities.
- [6]: Applies only to instrumentation libraries with memory profiling capabilities.
- [7]: `10000` for multi-threaded runtimes, `1000` for single-threaded runtimes.
- [8]: This setting has no effect when the CPU profiler is disabled and does
  not enable the CPU profiler by itself. The setting is required only for
  instrumentation libraries that support thread lock reporting on
  multithreaded runtimes.
- [9]: Instrumentation libraries with CPU profiling capabilities MUST each define
  and document a runtime-specific minimum AlwaysOn CPU profiling sampling
  interval. The effective interval after any runtime-specific adjustments MUST
  be at least the minimum defined for that runtime, for all configuration
  sources. At startup, values below this minimum MUST be ignored and the default
  interval specified in [7] used instead. A warning SHOULD be logged.

In addition to Splunk-specific environment variables, the following
[OpenTelemetry environment
variables](https://github.com/open-telemetry/opentelemetry-specification/blob/f228a83e652e5cd3ba96b9f780b704ee7a7daa4c/specification/sdk-environment-variables.md)
are required.

- `OTEL_SERVICE_NAME`
  - Users MUST define a name for the service they are instrumenting. The
    service name can either be defined using the `OTEL_SERVICE_NAME` or
    `OTEL_RESOURCE_ATTRIBUTES` environment variable, or directly in their code.
    If the user fails to define a service name the distribution MUST log a
    warning. The warning message MUST clearly describe how to set the service
    name or link to relevant documentation. E.g.

    ```txt
    The service.name resource attribute is not set. Your service is unnamed and will be difficult to identify.
    Set your service name using the OTEL_SERVICE_NAME or OTEL_RESOURCE_ATTRIBUTES environment variable.
    E.g. `OTEL_SERVICE_NAME="<YOUR_SERVICE_NAME_HERE>"`
    ```

- `OTEL_PROPAGATORS`
  - Distribution MUST default to `"tracecontext,baggage"`
  - Distribution MUST support and document how to switch to `b3multi`
- Span Collection Limits
  - Distribution MUST use the OpenTelemetry default of `128` for the following
    count limits:
    - `OTEL_ATTRIBUTE_COUNT_LIMIT`
    - `OTEL_SPAN_ATTRIBUTE_COUNT_LIMIT`
    - `OTEL_SPAN_EVENT_COUNT_LIMIT`
    - `OTEL_SPAN_LINK_COUNT_LIMIT`
    - `OTEL_EVENT_ATTRIBUTE_COUNT_LIMIT`
    - `OTEL_LINK_ATTRIBUTE_COUNT_LIMIT`
  - Distribution MUST default to `12000` for `OTEL_ATTRIBUTE_VALUE_LENGTH_LIMIT`
    (not OpenTelemetry default)
- `OTEL_TRACES_EXPORTER`
  - Non-RUM distribution MUST default to `otlp` using `grpc` or `http/protobuf`
    transport protocol.
  - Non-RUM distribution MAY offer `jaeger-thrift-splunk` that defaults to `http://127.0.0.1:9080/v1/trace`.
    **NOTE: `jaeger-thrift-splunk` is deprecated.**
    If the user selects `jaeger-thrift-splunk`, distributions MUST log
    a deprecation warning and suggest an alternate method. For example:

    ```txt
    jaeger-thrift-splunk trace exporter is deprecated and may be removed in a future major release. Use the default
    OTLP exporter instead, or set the SPLUNK_REALM and SPLUNK_ACCESS_TOKEN environment variables to send
    telemetry directly to Splunk Observability Cloud.
    ```

- `OTEL_TRACES_SAMPLER`
  - Distribution MUST default to `always_on`
    (not OpenTelemetry default)

In addition to environment variables, other ways of defining configuration exist:

### File based configuration

**Status**: [Experimental](../README.md#versioning-and-status-of-the-specification)

OpenTelemetry's [declarative configuration](https://github.com/open-telemetry/opentelemetry-specification/blob/main/specification/configuration/README.md#declarative-configuration)
SHOULD be supported via [`OTEL_CONFIG_FILE`](https://github.com/open-telemetry/opentelemetry-specification/blob/main/specification/configuration/sdk-environment-variables.md#declarative-configuration)
environment variable. For backwards compatibility, agents MAY fall back to the deprecated
`OTEL_EXPERIMENTAL_CONFIG_FILE` variable.

In addition, Splunk specific configuration MUST have their own root-level
configuration block named `splunk`.

The following is a configuration blueprint covering the common values:

```yaml
distribution:
  splunk:
    profiling:
      exporter:
        otlp_log_http:
          endpoint: ""                # SPLUNK_PROFILER_LOGS_ENDPOINT
      # always_on, cpu_profiler, memory_profiler, callgraphs may contain language specific key value pairs.
      always_on:
        cpu_profiler:                 # SPLUNK_PROFILER_ENABLED
          sampling_interval: 10000    # SPLUNK_PROFILER_CALL_STACK_INTERVAL
          report_locks: true          # SPLUNK_PROFILER_LOCKS_ENABLED
        memory_profiler:              # SPLUNK_PROFILER_MEMORY_ENABLED
      callgraphs:                     # SPLUNK_SNAPSHOT_PROFILER_ENABLED
        sampling_interval: 10         # SPLUNK_SNAPSHOT_SAMPLING_INTERVAL
        selection_probability: 0.01   # SPLUNK_SNAPSHOT_SELECTION_PROBABILITY
        report_locks: false           # SPLUNK_SNAPSHOT_PROFILER_LOCKS_ENABLED
tracer_provider:
  processors:
    - batch:
        exporter:
          otlp_http:
            endpoint: ""
            headers:
              - name: "X-SF-TOKEN"
              - value: ${SPLUNK_ACCESS_TOKEN}
meter_provider:
  readers:
    - periodic:
        exporter:
          otlp_http:
            endpoint: ""
            headers:
              - name: "X-SF-TOKEN"
              - value: ${SPLUNK_ACCESS_TOKEN}
logger_provider:
  processors:
    - batch:
        exporter:
            otlp_http:
              endpoint: ""
```

Language distributions MAY specify additional configuration values in locations
where it makes the most sense convention and usability wise.

Both `distribution.splunk.profiling.always_on.cpu_profiler.report_locks` and
`distribution.splunk.profiling.callgraphs.report_locks` are boolean properties
with a default value of `false`. When set to `true`, lock reporting SHOULD be
enabled when the corresponding profiler is running. When set to `false` or
omitted, lock reporting MUST be disabled. The property does not enable the
profiler by itself.

#### [Java SystemProperties](https://docs.oracle.com/javase/tutorial/essential/environment/sysprop.html)

These properties MUST match the environment variables converted to lower
case and replacing underscores with hyphens or periods. For example:
system property `splunk.trace-response-header.enabled` is equivalent to environment
variable `SPLUNK_TRACE_RESPONSE_HEADER_ENABLED`.

### Snapshot Profiler

**Status**: [Experimental](../README.md#versioning-and-status-of-the-specification)

This feature MAY also be referred to as "Call Graph" or "Call Stack Sampling".
For agents that include a snapshot profiler feature, the following environment
variables MUST be supported.

| Name                                     | Default | Description                                                                                            |
|------------------------------------------|---------|--------------------------------------------------------------------------------------------------------|
| `SPLUNK_SNAPSHOT_PROFILER_ENABLED`       | false   | Set to `true` to enable the snapshot profiler.                                                         |
| `SPLUNK_SNAPSHOT_PROFILER_LOCKS_ENABLED` | false   | Whether snapshot profiling includes [thread lock information](behaviors.md#thread-lock-reporting). [2] |
| `SPLUNK_SNAPSHOT_SAMPLING_INTERVAL`      | [1]     | The time period between call stack samples. See note [1].                                              |
| `SPLUNK_SNAPSHOT_SELECTION_PROBABILITY`  | 0.01    | The probability of a trace being sampled. MUST be 0 < n <= 1                                           |

- [1]: The default sampling interval is runtime-specific. Known values are:
  - .NET: 40ms
  - Java: 10ms
  - Node.js: 1ms

- [2]: The thread lock reporting setting is required only for agents that
  support lock reporting on multithreaded runtimes. This setting has no effect
  when the snapshot profiler is disabled and does not enable the snapshot
  profiler by itself. It sets the initial lock reporting state; accepted
  OpAMP remote configuration takes precedence for the current process.

### OpAMP

**Status**: [Experimental](../README.md#versioning-and-status-of-the-specification)

Agents MAY include the ability to connect to an OpAMP server. This feature
MUST be opt-in and not enabled by default.

#### OpAMP environment

When using environment-variable based agent configuration, the following
MUST be provided when opting in to OpAMP:

| Name                    | Default | Description                                              |
|-------------------------|---------|----------------------------------------------------------|
| `SPLUNK_OPAMP_ENABLED`  | false   | Set to `true` to opt into connecting to an OpAMP server. |
| `SPLUNK_OPAMP_ENDPOINT` | (none)  | The URL endpoint of the OpAMP server to use.             |

The following optional configuration options MAY be provided:

| Name                                       | Default | Description                                                   |
|--------------------------------------------|---------|---------------------------------------------------------------|
| `SPLUNK_OPAMP_POLLING_INTERVAL`            | 30000   | Number of milliseconds between agent-to-server polls.         |
| `SPLUNK_OPAMP_REMOTE_CONFIG`               | false   | Set to `true` to enable remote configuration features.        |
| `SPLUNK_OPAMP_EXPERIMENTAL_REMOTE_CONTROL` | false   | Set to `true` to accept experimental remote-control commands. |

The Java system property equivalent of
`SPLUNK_OPAMP_EXPERIMENTAL_REMOTE_CONTROL` is
`splunk.opamp.experimental.remote.control`.

#### OpAMP declarative yaml

If a declarative yaml file is used to configure the agent, the OpAMP config
looks like this:

```yaml
distribution:
  splunk:
    opamp/development:
      endpoint: http://some.opamp-host.com:3420/v1/opamp
      polling_interval: 30000
      features:
        remote_config:
        experimental_control:
```

_Note: When the opamp endpoint node is present in the yaml, it implies that
the feature should be enabled._

#### Experimental remote control

Experimental remote control is opt-in and MUST NOT be enabled by default. It
can be enabled with the `SPLUNK_OPAMP_EXPERIMENTAL_REMOTE_CONTROL` environment
variable, the `splunk.opamp.experimental.remote.control` Java system property,
or the `experimental_control` declarative configuration feature shown above.

OpAMP must be enabled in the agent for this feature to work. The feature is
independent of the call graph profiler (also known as the snapshot profiler)
and does not require `SPLUNK_SNAPSHOT_PROFILER_ENABLED` to be set.

See the [OpAMP remote-control data model](opamp_datamodel.md#remote-control) for
the command transport and behavior.

### Serverless

**Status**: [Experimental](../README.md#versioning-and-status-of-the-specification)

By default, serverless instrumentation libraries MUST send data directly
to Splunk Observability Cloud (direct ingest). Therefore, the following applies
to exporter configuration:

- `OTEL_TRACES_EXPORTER`
  - MUST default to `otlp` over HTTP, as currently supported by the ingest
  - MAY offer `jaeger-thrift-splunk`

Apart from standard set of configuration properties for instrumentation
libraries based on OpenTelemetry, serverless MUST honour the following:

| Name (default value) | Description                          |
|----------------------|--------------------------------------|
| `SPLUNK_REALM` ()    | Splunk Observability Cloud realm [1] |

- [1] Either `SPLUNK_REALM` or relevant traces exporter endpoint property and
  `SPLUNK_METRICS_ENDPOINT` MUST be set.

    If `SPLUNK_REALM` is set, `SPLUNK_ACCESS_TOKEN` MUST be set as well.

    With `SPLUNK_REALM` set, both traces and metrics exporter endpoints will
    have following values:
  - traces (in case of `otlp`): `https://ingest.${SPLUNK_REALM}.observability.splunkcloud.com/v2/trace/otlp`
  - traces (all other cases):`https://ingest.${SPLUNK_REALM}.observability.splunkcloud.com/v2/trace`
  - metrics: `https://ingest.${SPLUNK_REALM}.observability.splunkcloud.com`

    If relevant traces exporter endpoint property (eg
    `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` for `otlp`) or
    `SPLUNK_METRICS_ENDPOINT` is set, it takes precedence over the
    `SPLUNK_REALM` setting.

As there is no deployment phase in case of Serverless functions, if a required
configuration property is missing, the serverless instrumentation library MUST
log an error but MUST still execute.
