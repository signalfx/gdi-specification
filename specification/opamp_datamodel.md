# OpAMP Data Model

**Status**: [Experimental](../README.md#versioning-and-status-of-the-specification)

This document describes data model fields used by *language agents*
when configured to communicate with an OpAMP server.

Guidance for OpenTelemetry language agents is defined upstream in
[OpenTelemetry Guidelines](https://github.com/open-telemetry/opamp-spec/blob/main/opentelemetry-guidelines.md)
in the [opamp-spec](https://github.com/open-telemetry/opamp-spec).
GDI language agents that use OpAMP SHOULD follow that upstream guidance.

## Identifying Attributes

The `AgentDescription` message includes a set of
[identifying attributes](https://github.com/open-telemetry/opamp-spec/blob/main/specification.md#agentdescriptionidentifying_attributes).
GDI language agents SHOULD follow the upstream guidance for which
OpenTelemetry `Resource` attributes belong in this field.

## Non-Identifying Attributes

The `AgentDescription` message includes a set of
[non-identifying attributes](https://github.com/open-telemetry/opamp-spec/blob/main/specification.md#agentdescriptionnon_identifying_attributes).
GDI language agents SHOULD follow the upstream guidance for which
OpenTelemetry `Resource` attributes belong in this field.

## Effective Configuration

### Agent configuration context

The
[OpAMP specification](https://opentelemetry.io/docs/specs/opamp/#effectiveconfig-message)
includes a mechanism for agents to report their effective configuration
to the server.
We interpret "effective configuration" to mean the current, active
configuration being used by the agent, regardless of how that
configuration was obtained, injected, defaulted, or otherwise evaluated.

Because configuration can come in many forms, this creates several challenges.
Configuration can be provided as environment variables,
[declarative config](https://opentelemetry.io/docs/languages/sdk-configuration/declarative-configuration/)
files (yaml), java system properties, and eventually remote
configuration. That's at least 4 ways of controlling agent behavior, but
some agents will have even more.

Below are two separate and distinct wire format specifications for representing
agent "effective configuration" in OpAmp payloads. We have made this
distinction because the two approaches are not fully interoperable. Put
another way, there is no complete way to smoothly translate environment
configs into yaml, nor is there a way to represent all declarative config
yaml as environment variables. For reference, see
[this comment](https://github.com/open-telemetry/opentelemetry-specification/issues/3967#issuecomment-2813435817)
in
[this issue](https://github.com/open-telemetry/opentelemetry-specification/issues/3967).

Additionally, the [OpAmp spec says](https://opentelemetry.io/docs/specs/opamp/#configuration):

> The configuration of the Agent is a collection of named configuration files

This is somewhat confusing because it suggests the existence of an
actual physical file that exists on disk, which isn't always the case.
We interpret this use of the word "file" here to refer to a block of
content, and not to a physical file stored on disk.

In the spec below, for simplicity, we treat java system properties as
environment variables (they are indeed
[interchangeable](https://opentelemetry.io/docs/zero-code/java/agent/configuration/#configuring-with-environment-variables)).

### Effective Environment Config

When an agent has been started *without* declarative configuration, it
is assumed that its configuration is derived from environment variables
and default values. This section only applies to agents that were
started *without* declarative configuration.

When reporting `EffectiveConfig`, the following SHOULD be followed:

* The `ConfigMap` MUST contain an `AgentConfigFile` under the name
  `environment`.
* The `AgentConfigFile` under `environment` MUST have a
  `content_type` of
  `text/plain; format=properties; vendor=splunk; v=1.0.0`. This content type
  tells the remote side how to interpret the content within the
  `AgentConfigFile` `body`. The v field
  allows us to revise this format in a backwards compatible way in the future.
* The `AgentConfigFile` body MUST conform to the body format below:

Agents MAY choose to map environment configuration into the declarative
format described below.

#### Body Format

The body MUST be a list of text lines, separated by newlines. Each line MUST
be in the form `<key>=<value>\n` where the `<key>` is the name of the
configuration item and `<value>` is the value of that same
configuration item. The `<key>` MUST be
in [`SCREAMING_SNAKE_CASE`](https://en.wikipedia.org/wiki/Snake_case)
form and MUST NOT contain whitespace.

Here is a description of this format in Backus-Naur Form:

```bnf
<environment-file> ::= <entry-list>
<entry-list>       ::= <entry> | <entry><newline><entry-list>
<entry>            ::= <key><eq><value>
<key>              ::= <key-char> | <key-char><key>
<key-char>         ::= <UPPERCASE-CHARACTER> | "_"
<value>            ::= <value-char> | <value-char><value>
<value-char>       ::= <character> - <newline>
<newline>          ::= "\n"
<eq>               ::= "="
```

Note: `<value-char>` is any character that's not a newline.

The order of these lines is not important. Each `<key>` MUST only
appear in the body once.

#### Required fields

The following configuration items MUST be reported in the body:

* `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT`
* `OTEL_EXPORTER_OTLP_METRICS_ENDPOINT`
* `OTEL_EXPORTER_OTLP_LOGS_ENDPOINT`
* `SPLUNK_PROFILER_ENABLED`
* `SPLUNK_PROFILER_MEMORY_ENABLED`
* `SPLUNK_SNAPSHOT_PROFILER_ENABLED`
* `SPLUNK_SNAPSHOT_SAMPLING_INTERVAL`
* `SPLUNK_SNAPSHOT_SELECTION_PROBABILITY`
* `SPLUNK_PROFILER_CALL_STACK_INTERVAL`
* `OTEL_CONFIG_FILE`

If any of these configuration items is not specified via environment
variables, then a default value MUST be provided. The value provided
MUST be semantically equivalent to the currently used value, regardless
of what was actually supplied in the environment. String values that
do not have a default SHOULD provide `null`.

For example, even if the environment contains `SPLUNK_PROFILER_ENABLED=true`,
but the agent could not enable the profiler due to runtime platform limitations,
then the value reported in effective config MUST be
`SPLUNK_PROFILER_ENABLED=false`.

Multivalued environment variables are intentionally omitted from this format.

#### Optional fields

Agents that support the deprecated `OTEL_EXPERIMENTAL_CONFIG_FILE` environment
variable MAY report its value in the body.

Agents for multithreaded runtimes SHOULD report the following items:

* `SPLUNK_PROFILER_LOCKS_ENABLED`
* `SPLUNK_SNAPSHOT_PROFILER_LOCKS_ENABLED`

#### Example

* name: `environment`
* content_type: `text/plain; format=properties; vendor=splunk; v=1.0.0`

```properties
OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://localhost:4318/v1/traces
OTEL_EXPORTER_OTLP_METRICS_ENDPOINT=http://localhost:4318/v1/metrics
OTEL_EXPORTER_OTLP_LOGS_ENDPOINT=http://localhost:4318/v1/logs
SPLUNK_PROFILER_ENABLED=true
SPLUNK_PROFILER_LOCKS_ENABLED=true
SPLUNK_PROFILER_MEMORY_ENABLED=false
SPLUNK_PROFILER_CALL_STACK_INTERVAL=1001
SPLUNK_SNAPSHOT_PROFILER_ENABLED=false
SPLUNK_SNAPSHOT_PROFILER_LOCKS_ENABLED=false
SPLUNK_SNAPSHOT_SAMPLING_INTERVAL=0
SPLUNK_SNAPSHOT_SELECTION_PROBABILITY=0.2
OTEL_CONFIG_FILE=null
```

### Effective Declarative Config

When an agent has been started *with* a declarative configuration yaml
file, its "effective configuration" will be reported differently. This
section only applies to agents that were started *with* declarative
configuration.

When running with declarative configuration, the "effective
configuration" body will follow a similar structure, but will be a
subset of what the actual file supports.

When reporting `EffectiveConfig`, the following MUST be followed:

* The `ConfigMap` MUST contain an `AgentConfigFile` under the name that
  exactly matches the filename provided in the `OTEL_CONFIG_FILE`
  environment variable. This MUST include any relative or absolute path
  information originally included in the value. If an agent is using a
  defaulted (not user-provided) config filename, this default filename
  value MUST still be provided.
* This `AgentConfigFile` MUST have a `content_type` of
  `application/yaml; vendor=splunk; v=1.0.0`. This content type tells the
  remote side how to interpret the content within the `AgentConfigFile`
  `body`. The v field
  allows us to revise this format in a backwards compatible way in the future.
* The `AgentConfigFile` body MUST conform to the body format below:

#### Body Format

The body yaml format MUST follow the structure of the
[OpenTelemetry Declarative Configuration](https://opentelemetry.io/docs/languages/sdk-configuration/declarative-configuration/)
specification, but will be a more minimal, filtered representation that
contains only the configuration items that we have deemed important
enough to report in "effective config".

Some of these effective configuration values have a defined location in
the yaml structure, while some are Splunk specific.

#### Required fields

The following uses "dot path" shorthand for the equivalent yaml fields.
The following configuration items SHOULD be reported in the body:

* `tracer_provider.exporter.otlp_http.endpoint`
* `meter_provider.readers[<n>].periodic.exporter.otlp_http.endpoint`
* `logger_provider.exporter.otlp_http.endpoint`
* `distribution.splunk.profiling.always_on.cpu_profiler.sampling_interval`
* `distribution.splunk.profiling.always_on.memory_profiler`
* `distribution.splunk.profiling.callgraphs.sampling_interval`
* `distribution.splunk.profiling.callgraphs.selection_probability`
* `otel.config.file`

Unlike the environment variable effective config, the existence of some values
in the structure will imply that some features are enabled. For example, if
the cpu profiler sampling interval is configured, this implies that
profiling is enabled. Similarly, if this value is not present, it
implies that the cpu profiler is not enabled.

Because this is "effective config", default values MUST be provided even
when they are absent in the physical yaml file on disk, unless providing a
value were to change the semantics of absence.

The OTel declarative configuration specification allows environment
variables to be used inside strings via templates. When this is used, the
final template evaluated value MUST be provided, and not the environment
variable's name.

Unlike the environment variable effective config, when multiple exporters
are configured for a given signal, the agent SHOULD provide all the
actively used endpoints.

Implementations MAY choose to include disabled/inactive features in the yaml
document with commented out lines.

#### Optional fields

Agents that support the deprecated `OTEL_EXPERIMENTAL_CONFIG_FILE` environment
variable MAY report its value as `otel.experimental.config.file` in the body.

Agents for multithreaded runtimes SHOULD report the following items:

* `distribution.splunk.profiling.always_on.cpu_profiler.report_locks`
* `distribution.splunk.profiling.callgraphs.report_locks`

These properties MUST be booleans. A value of `true` indicates that the
corresponding profiler gathers thread lock information used to diagnose thread
contention. A value of `false` indicates that it does not gather this
information.

#### Example

```yaml
otel_config_file: /usr/otel/agent.yaml
tracer_provider:
  processors:
    - batch:
        exporter:
          otlp_http:
            endpoint: http://localhost:4318/v1/traces
meter_provider:
  readers:
    - periodic:
        exporter:
          otlp_grpc:
            endpoint: http://localhost:4318/v1/metrics
logger_provider:
  processors:
    - simple:
        exporter:
          otlp_http:
            endpoint: http://localhost:4318/v1/logs
distribution:
  splunk:
    profiling:
      always_on:
        cpu_profiler:
          sampling_interval: 1001
          report_locks: true
        memory_profiler:
#      callgraphs:
#        sampling_interval: 10
#        selection_probability: 0.1
#        report_locks: false
```

Note: The absence of `callgraphs` node indicates that the feature is not active.

Note: The true configuration file may be significantly larger or more
complicated than what is actually provided via effective configuration.

## Remote Configuration

**Status**: [Experimental](../README.md#versioning-and-status-of-the-specification)

Some agents will be able to accept remote configuration in order to modify
their behavior at runtime. This is an opt-in feature.

Agents that can accept remote configuration to dynamically modify runtime
behavior, MUST accept payloads from the
[`AgentRemoteConfig.AgentConfigMap`](https://opentelemetry.io/docs/specs/opamp/#agentremoteconfig-message)
with the key `splunk.remote.config`.

The OpAMP control plane MUST send the complete remote configuration file with
each `splunk.remote.config` update. Agents MUST treat each accepted update as a
complete replacement for the previous remote configuration. Omitted fields
follow the rules in [Data Format](#data-format).

Agents SHOULD attempt to parse the payload of `splunk.remote.config` when the
content-type is `application/yaml`.

Agents MAY accept payloads from other `AgentRemoteConfig.AgentConfigMap` keys
not defined in this specification.

Remote configuration takes precedence over startup configuration for the
profiling settings represented by this remote configuration schema. Startup
configuration determines the initial profiling state until the agent accepts a
remote configuration. After that, the accepted remote configuration is the
authoritative source for whether profilers are running and for the profiler
settings it contains.

### Failure Behavior

If an agent cannot parse, validate, or apply a received `splunk.remote.config`
payload, it MUST reject the entire payload and SHOULD continue using the
configuration that was effective immediately before the failed update. The
failed payload SHOULD NOT be partially applied.

If the agent previously accepted remote configurations during the current
process lifetime, the most recently accepted configuration remains
authoritative. Otherwise, the startup configuration remains authoritative.
The absence of a remote configuration update MUST NOT change the effective
configuration.

The agent MUST report an unsuccessful update through
[`AgentToServer.remote_config_status`](https://opentelemetry.io/docs/specs/opamp/#agenttoserverremote_config_status)
with the status `FAILED`. Subsequent effective configuration reports MUST
reflect the configuration actually in use after the failed update. If the
previous configuration was fully retained, the reports MUST reflect that
configuration.

### Data Format

When agents receive a remote configuration with the key `splunk.remote.config` and
content type `application/yaml`, they SHOULD expect the following format:

```yaml
distribution:
  splunk:
    profiling:
      always_on:
        cpu_profiler:
          sampling_interval: 1001
          report_locks: true
        memory_profiler:
      callgraphs:
        sampling_interval: 10
        selection_probability: 0.01
        report_locks: false
```

Agents SHOULD be relaxed in parsing and SHOULD ignore all other values.

* When `cpu_profiler` is present, it indicates that the CPU profiler SHOULD be
  started if it is not currently running.
* When `cpu_profiler` is omitted, it indicates that the CPU profiler SHOULD be
  stopped if it is currently running.
* When `cpu_profiler.sampling_interval` is present, it specifies the CPU
  profiler's sampling interval in milliseconds.
* When `cpu_profiler.sampling_interval` is omitted but `cpu_profiler` is
  present, it indicates that the CPU profiler is enabled with the default
  sampling interval.
* When `cpu_profiler.report_locks` is `true`,
  it indicates that the CPU profiler SHOULD gather thread lock information.
* When `cpu_profiler.report_locks` is `false` or omitted but `cpu_profiler` is
  present, it indicates that the CPU profiler MUST NOT gather thread lock
  information.
* When `memory_profiler` is present, it indicates that the memory profiler
  SHOULD be started if it is not currently running.
* When `memory_profiler` is omitted, it indicates that the memory profiler
  SHOULD be stopped if it is currently running.
* When `callgraphs` is present, it indicates that the snapshot profiler SHOULD
  be started if it is not currently running.
* When `callgraphs` is omitted, it indicates that the snapshot profiler SHOULD
  be stopped if it is currently running.
* When `callgraphs.sampling_interval` is present, it specifies the snapshot
  profiler's call stack sampling interval in milliseconds.
* When `callgraphs.sampling_interval` is omitted but `callgraphs` is present,
  it indicates that the snapshot profiler is enabled with the default sampling
  interval.
* When `callgraphs.selection_probability` is present, it indicates the
  probability of selecting a trace for snapshot profiling and MUST be greater
  than `0` and less than or equal to `1`.
* When `callgraphs.selection_probability` is omitted but `callgraphs` is
  present, it indicates that the snapshot profiler is enabled with the default
  selection probability.
* When `callgraphs.report_locks` is `true`,
  it indicates that the snapshot profiler SHOULD gather lock information.
* When `callgraphs.report_locks` is `false` or omitted but `callgraphs` is
  present, it indicates that the snapshot profiler MUST NOT gather lock
  information.

Agents SHOULD detect when remote configuration differs from current effective
configuration and SHOULD alter its internal state to match remote config. In
other words, remote config can cause the agent to start or stop the profiler or
modify profiler settings.

When an agent is able to change state based on remote configuration values,
subsequent effective configuration reports (as requested by the server)
MUST reflect these changes.

Agents MUST NOT perform any local persistence of remote configuration values.

## Remote Control

**Status**: [Experimental](../README.md#versioning-and-status-of-the-specification)

Some use cases require an OpAMP server to send an instruction, or command, to a
running agent. The standard `ServerToAgentCommand` message currently supports
only agent restarts. Agents MAY support additional commands using the
experimental transport described in this section.

See [OpAMP configuration](configuration.md#experimental-remote-control) for
the environment-variable, Java system property, and declarative YAML options.

### Command Transport

Commands MUST be carried in an OpAMP
[`CustomMessage`](https://opentelemetry.io/docs/specs/opamp/#custom-messages)
with the fields set as follows:

| Field        | Value                                      |
|--------------|--------------------------------------------|
| `capability` | `com.splunk.opamp.experimental_command/v1` |
| `type`       | `command`                                  |
| `data`       | UTF-8 encoded command body.                |

Agents and servers that support this transport SHOULD advertise
`com.splunk.opamp.experimental_command/v1` in
`CustomCapabilities.capabilities`. A server SHOULD send commands using
`CustomMessage` when the agent advertises this capability.

For example, the `data` field for a command that requests three thread dumps is
the byte representation of the following text:

```text
thread.dump
01JZQ3E4YJYX8N2YQF5Z7K4M6P
3
1000
```

#### Command Body

Command bodies consist of UTF-8 encoded, newline-separated, positional fields.
The first line is the command name. The meaning and type of subsequent lines
are defined by the command. Leading and trailing whitespace on each line is
ignored.

### `thread.dump` Command

The `thread.dump` command, requests one or more thread dumps of the agent
process. Its body has the following format:

```text
thread.dump
<job_id>
<count>
<interval_millis>
```

| Line | Name            | Type                           | Default | Maximum            | Description                                 |
|------|-----------------|--------------------------------|---------|--------------------|---------------------------------------------|
| 1    | command         | string                         | none    | none               | MUST be the literal `thread.dump`.          |
| 2    | job_id          | string                         | none    | none               | Opaque identifier for the dump request.     |
| 3    | count           | positive 32-bit signed integer | 1       | 100                | Number of thread dumps to collect.          |
| 4    | interval_millis | positive 32-bit signed integer | 1000    | 300000 (5 minutes) | Delay in milliseconds between thread dumps. |

The `job_id` line is REQUIRED and MUST NOT be empty. The `count` and
`interval_millis` lines MAY be omitted. To specify `interval_millis`, `count`
MUST also be present. `interval_millis` has no effect when `count` is `1`.

For example, the following command requests three thread dumps approximately
one second apart:

```text
thread.dump
01JZQ3E4YJYX8N2YQF5Z7K4M6P
3
1000
```

The first thread dump is collected immediately. When `count` is greater than
one, the agent waits `interval_millis` after completing one thread dump before
starting the next. The agent MUST use the command's `job_id` for every thread
dump in the sequence. An agent SHOULD support only one active `thread.dump`
command at a time; if a sequence is already active, it SHOULD reject a
subsequent command without collecting another thread dump.

Each thread dump MUST include the stack trace, locked monitors, and locked
ownable synchronizers for every thread returned by the runtime. Each thread
dump is exported as one profiling `LogRecord` containing a pprof `Profile`, as
defined in [PPROF Profile.proto Data Format](semantic_conventions.md#pprof-profileproto-data-format).
The profile contains one `Sample` per thread.

#### Profiling `LogRecord`

The `LogRecord` uses the standard profiling envelope with the following
attributes:

| Attribute                          | Value                                            |
|------------------------------------|--------------------------------------------------|
| `com.splunk.sourcetype`            | `otel.profiling`                                 |
| `profiling.data.type`              | `cpu`                                            |
| `profiling.data.format`            | `pprof-gzip-base64`                              |
| `profiling.instrumentation.source` | `threaddump`                                     |
| `profiling.data.total.frame.count` | Total frame count across all thread samples.     |

The `LogRecord` body MUST contain the gzip-compressed, base64-encoded pprof
protobuf. A command that requests multiple thread dumps produces one
`LogRecord` for each thread dump.

#### Thread Sample Translation

Stack frames are added to the pprof sample from the top of the thread stack to
the bottom. A frame's pprof function name is the fully-qualified Java class name
and method name joined with a period. The source filename is `unknown` when it
is unavailable, and negative or unavailable line numbers are represented as
`0`.

Every thread sample has the following labels:

| Label               | pprof type | Value                                                                    |
|---------------------|------------|--------------------------------------------------------------------------|
| `thread.id`         | `int64`    | Runtime thread identifier.                                               |
| `thread.name`       | `string`   | Runtime thread name.                                                     |
| `thread.state`      | `string`   | Java `Thread.State` name.                                                |
| `source.event.name` | `string`   | `jdk.ThreadDump`.                                                        |
| `source.event.time` | `int64`    | Unix time in milliseconds at which translation of the thread dump began. |
| `profiling.job.id`  | `string`   | The `job_id` supplied in the command body.                               |

The same `source.event.time` value MUST be used for every thread in a single
thread dump. The same `profiling.job.id` value MUST be used for every thread and
every thread dump produced by one command.

The following labels are added when the corresponding lock information is
available:

| Label               | pprof type | Cardinality  | Value                                                                                          |
|---------------------|------------|--------------|------------------------------------------------------------------------------------------------|
| `lock.waiting_on`   | `string`   | zero or one  | Object on which the thread is blocked, in `<class>@<identity_hash>` form.                      |
| `lock.owner_thread` | `string`   | zero or one  | Name of the thread that owns `lock.waiting_on`.                                                |
| `lock.held.<n>`     | `string`   | zero or more | One indexed label per held monitor or ownable synchronizer, in `<class>@<identity_hash>` form. |

The `<n>` suffix in `lock.held.<n>` MUST be a contiguous, zero-based integer.
Locked monitors MUST be listed first in the order returned by the runtime,
followed by locked ownable synchronizers in the order returned by the runtime.

#### Differences from Regular Profiling Data

Although thread dumps use the profiling transport and are identified as `cpu`
data, they are runtime thread dumps rather than statistical CPU-profile
samples. In particular:

* A thread dump includes every thread returned by the runtime. It does not
  apply the continuous profiler's thread filtering.
* Stack traces are not limited by the configured profiling stack depth, and
  samples do not carry `thread.stack.truncated`.
* Samples are not associated with a span and therefore do not include
  `trace_id` or `span_id`.
* Samples include waiting, owning, and held-lock information that regular
  profiling samples do not include.
* The profiling envelope reports `profiling.instrumentation.source` as
  `threaddump`, allowing the backend to preserve and query individual thread
  samples separately from regular profiling data.
