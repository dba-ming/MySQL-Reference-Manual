# 35.3 OpenTelemetry Trace

> Chapter: Chapter 35 Telemetry | Source PDF pages: 5432–5443

## 35.3 OpenTelemetry Trace

Tracing telemetry enables you to visualize the flow of any processing action as it is processed through your
server. The data for each action, a span, includes possible error information and timing data. Traces are
generated for COM_QUERY commands executed, including non-query commands such as COM_PING, or
COM_STMT_CLOSE. Query statement traces also have an associated SQL text attribute.
Telemetry tracing is implemented in:
• MySQL Enterprise Edition Telemetry Component
• MySQL Enterprise Edition Client
• MySQL Connectors

### 35.3.1 Configuring Trace Telemetry

This section describes the configuration for server and client.
• Server Configuration
• Client Configuration
• Client Configuration Example
Server Configuration
The following are the server trace telemetry configuration variables:
• telemetry.trace_enabled
System Variable
telemetry.trace_enabled
Scope
Global
Dynamic
Yes
SET_VAR Hint Applies
No
Type
Boolean
Default Value
ON
Controls whether telemetry traces are collected or not .
• telemetry.query_text_enabled
System Variable
telemetry.query_text_enabled
Scope
Global
Dynamic
Yes
SET_VAR Hint Applies
No
Type
Boolean
Default Value
ON
Controls whether the SQL query text is included in the trace
• telemetry.otel_log_level

System Variable
telemetry.otel_log_level
Scope
Global
Dynamic
Yes
SET_VAR Hint Applies
No
Type
Enumeration
Default Value
ERROR
Valid Values
SILENT
INFO
ERROR
WARNING
DEBUG
Controls which OpenTelemetry logs are printed in the server logs
• telemetry.otel_resource_attributes
System Variable
telemetry.otel_resource_attributes
Scope
Global
Dynamic
No
SET_VAR Hint Applies
No
Type
String
Default Value
empty
See corresponding OpenTelemetry variable OTEL_RESOURCE_ATTRIBUTES.
• telemetry.otel_exporter_otlp_traces_protocol
System Variable
telemetry.otel_exporter_otlp_traces_protocol
Scope
Global
Dynamic
No
SET_VAR Hint Applies
No
Type
Enumeration
Default Value
http/protobuf
Valid Values
http/protobuf
http/json
OTLP transport protocol
• telemetry.otel_exporter_otlp_traces_endpoint
System Variable
telemetry.otel_exporter_otlp_traces_endpoint
S
G

Dynamic
No
SET_VAR Hint Applies
No
Type
String
Default Value
http://localhost:4318/v1/traces
Target URL to which the exporter sends traces
• telemetry.otel_exporter_otlp_traces_certificates
System Variable
telemetry.otel_exporter_otlp_traces_certificates
Scope
Global
Dynamic
No
SET_VAR Hint Applies
No
Type
String
Default Value
The trusted certificate to use when verifying a server's TLS credentials.
• telemetry.otel_exporter_otlp_traces_client_key
System Variable
telemetry.otel_exporter_otlp_traces_client_key
Scope
Global
Dynamic
No
SET_VAR Hint Applies
No
Type
String
Default Value
Client's private key in PEM format.
• telemetry.otel_exporter_otlp_traces_client_certificates
System Variable
telemetry.otel_exporter_otlp_traces_client_certi
Scope
Global
Dynamic
No
SET_VAR Hint Applies
No
Type
String
Default Value
Client certificate/chain trust for clients private key in PEM format.
• telemetry.otel_exporter_otlp_traces_headers
System Variable
telemetry.otel_exporter_otlp_traces_headers
Scope
Global

Type
String
Default Value
empty
See corresponding OpenTelemetry variable OTEL_EXPORTER_TRACES_HEADERS.
• telemetry.otel_exporter_otlp_traces_compression
System Variable
telemetry.otel_exporter_otlp_traces_compressi
Scope
Global
Dynamic
No
SET_VAR Hint Applies
No
Type
String
Default Value
none (no compression)
Valid Values
none (no compression)
gzip
Compression used by exporter
• telemetry.otel_exporter_otlp_traces_timeout
System Variable
telemetry.otel_exporter_otlp_traces_timeout
Scope
Global
Dynamic
No
SET_VAR Hint Applies
No
Type
Integer
Default Value
10000
Unit
milliseconds
Time in milliseconds the OLTP exporter waits for each batch export.
• telemetry.otel_bsp_schedule_delay
System Variable
telemetry.otel_bsp_schedule_delay
Scope
Global
Dynamic
No
SET_VAR Hint Applies
No
Type
Integer
Default Value
5000
Unit
milliseconds
Delay interval between two consecutive exports in milliseconds
• telemetry.otel_bsp_max_queue_size
System Variable
telemetry.otel_bsp_max_queue_size
Scope
Global

Dynamic
No
SET_VAR Hint Applies
No
Type
Integer
Default Value
2048
Maximum queue size
• telemetry.otel_bsp_max_export_batch_size
System Variable
telemetry.otel_bsp_max_export_batch_size
Scope
Global
Dynamic
No
SET_VAR Hint Applies
No
Type
Integer
Default Value
512
Maximum batch size
• telemetry.otel_exporter_otlp_traces_min_tls
System Variable
telemetry.otel_exporter_otlp_traces_min_tls
Scope
Global
Dynamic
No
SET_VAR Hint Applies
No
Type
Enumeration
Default Value
[none]
Valid Values
[none]
1.2
1.3
• telemetry.otel_exporter_otlp_traces_max_tls
System Variable
telemetry.otel_exporter_otlp_traces_max_tls
Scope
Global
Dynamic
No
SET_VAR Hint Applies
No
Type
Enumeration
Default Value
[none]
Valid Values
[none]
1.2
1 3

• telemetry.otel_exporter_otlp_traces_cipher
System Variable
telemetry.otel_exporter_otlp_traces_cipher
Scope
Global
Dynamic
No
SET_VAR Hint Applies
No
Type
String
Default Value
[none]
Current list of TLS 1.2 ciphers to use for traces. The current default is:
ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:
ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:
ECDHE-RSA-CHACHA20-POLY1305:ECDHE-ECDSA-AES256-CCM:ECDHE-ECDSA-AES128-CCM:
DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES256-CCM:
DHE-RSA-AES128-CCM:DHE-RSA-CHACHA20-POLY1305
• telemetry.otel_exporter_otlp_traces_cipher_suite
System Variable
telemetry.otel_exporter_otlp_traces_cipher_su
Scope
Global
Dynamic
No
SET_VAR Hint Applies
No
Type
String
Default Value
[none]
Current list of TLS 1.3 ciphers to use for traces. The current default is:
 TLS_AES_128_GCM_SHA256:TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256:TLS_AES_128_CCM_SHA256
Client Configuration
The MySQL client reads telemetry configuration from the [telemetry_client] section of the
configuration file. See Installing Client Plugin for information on the telemetry_client option. The
following configuration options are available:
Table 35.2 mysql client Telemetry Option Summary
Option Name
Description
--telemetry_client
Enables the telemetry client.
--otel_bsp_max_export_batch_size
See variable
OTEL_BSP_MAX_EXPORT_BATCH_SIZE.
--otel_bsp_max_queue_size
See variable OTEL_BSP_MAX_QUEUE_SIZE.
--otel_bsp_schedule_delay
See variable OTEL_BSP_SCHEDULE_DELAY.
--otel_exporter_otlp_traces_certificates
Not in use at this time. Reserved for future
development.
--otel_exporter_otlp_traces_client_certificates
Not in use at this time. Reserved for future
development.
--otel_exporter_otlp_traces_client_key
Not in use at this time. Reserved for future
development.

Option Name
Description
--otel_exporter_otlp_traces_compression
Compression type
--otel_exporter_otlp_traces_endpoint
The trace export endpoint
--otel_exporter_otlp_traces_headers
Key-value pairs to be used as headers associated
with HTTP requests
--otel_exporter_otlp_traces_protocol
The OTLP transport protocol
--otel_exporter_otlp_traces_timeout
Time OLTP exporter waits for each batch export
--otel-help
When enabled, prints help about telemetry_client
options.
--otel_log_level
Controls which opentelemetry logs are printed in the
server logs
--otel_resource_attributes
See corresponding OpenTelemetry variable
OTEL_RESOURCE_ATTRIBUTES.
--otel-trace
This system variable controls whether telemetry
traces are collected or not.
• trace
Command-Line Format
--otel-trace
Type
Boolean
Default Value
ON
Controls whether telemetry traces are collected or not .
• help
Command-Line Format
--otel-help
Type
Boolean
Default Value
OFF
When enabled, prints help about telemetry_client options .
• otel_log_level
Command-Line Format
--otel_log_level
Type
Enumeration
Default Value
ERROR
Valid Values
ERROR
SILENT
WARNING
INFO
DEBUG

• otel_resource_attributes
Command-Line Format
--otel_resource_attributes
Type
String
Default Value
See corresponding OpenTelemetry variable OTEL_RESOURCE_ATTRIBUTES.
• otel_exporter_otlp_traces_protocol
Command-Line Format
--otel_exporter_otlp_traces_protocol
Type
Enumeration
Default Value
http/protobuf
Valid Values
http/protobuf
http/json
OTLP transport protocol
• otel_exporter_otlp_traces_endpoint
Command-Line Format
--otel_exporter_otlp_traces_endpoint
Type
String
Default Value
http://localhost:4318/v1/traces
Target URL to which the exporter sends traces
• otel_exporter_otlp_traces_certificates
Command-Line Format
--
otel_exporter_otlp_traces_certificates
Type
String
Default Value
The trusted certificate to use when verifying a server's TLS credentials.
• otel_exporter_otlp_traces_client_key
Command-Line Format
--
otel_exporter_otlp_traces_client_key
Type
String
Default Value
Client's private key in PEM format.
• otel_exporter_otlp_traces_client_certificates

Default Value
Client certificate/chain trust for clients private key in PEM format.
• otel_exporter_otlp_traces_headers
Command-Line Format
--otel_exporter_otlp_traces_headers
Type
String
Default Value
See corresponding OpenTelemetry variable OTEL_EXPORTER_TRACES_HEADERS.
• otel_exporter_otlp_traces_compression
Command-Line Format
--
otel_exporter_otlp_traces_compression
Type
String
Default Value
none
Valid Values
none
gzip
Compression used by exporter
• otel_exporter_otlp_traces_timeout
Command-Line Format
--otel_exporter_otlp_traces_timeout
Type
Integer
Default Value
10000
Time OLTP exporter waits for each batch export
• otel_bsp_schedule_delay
Command-Line Format
--otel_bsp_schedule_delay
Type
Integer
Default Value
5000
Delay interval between two consecutive exports in milliseconds
• otel_bsp_max_queue_size
Command-Line Format
--otel_bsp_max_queue_size
Type
Integer
Default Value
2048
Maximum queue size
• otel_bsp_max_export_batch_size
Command-Line Format
--otel_bsp_max_export_batch_size

Type
Integer
Default Value
512
Maximum batch size
Client Configuration Example
The following is an example of a my.cnf configuration file containing the Client Telemetry plugin
configuration:
[mysql]
telemetry-client = ON
[telemetry_client]
help = ON
trace = OFF
otel-resource-attributes = "RK1=RV1, RK2=RV2, RK3=RV3"
otel-log-level = "error"
otel-exporter-otlp-traces-headers = "K1=V1, K2=V2"
otel-exporter-otlp-traces-protocol = "http/json"

If telemetry-client = ON is set in the configuration file, you do not need to specify --telemetry-
client when starting the client.

### 35.3.2 Trace Format

A span represents an operation within a trace. For more information, see OpenTelemetry Span. The
following span types are emitted by the telemetry component:
• Control Span
• Session Span
• Statement Span
Control Span
Issued when the telemetry configuration changes, notifying downstream system of which signal collection
has been enabled or disabled.
This span type has the following attributes:
• Name: Control
• trace_enabled: Boolean.
• metrics_enabled: Boolean.
• logs_enabled: Boolean
• details:
Session Span
Issued when a client session ends, recording data relevant to that session from initial connection to close
of session.
This span type has the following attributes:

• Name: Session
• mysql.processlist_id
• mysql.thread_id
• mysql.user
• mysql.host
• mysql.group
This span also contains dynamic attributes generated with the format mysql.session_attr.xxx, where
xxx is the session connect attribute name. See session_connect_attrs.
For example, after the following session disconnects:
mysql> select * from session_connect_attrs;
+----------------+-----------------+------------+------------------+
| PROCESSLIST_ID | ATTR_NAME       | ATTR_VALUE | ORDINAL_POSITION |
+----------------+-----------------+------------+------------------+
|             10 | _pid            | 14488      |                0 |
|             10 | _platform       | x86_64     |                1 |
|             10 | _os             | Linux      |                2 |
|             10 | _client_name    | libmysql   |                3 |
|             10 | os_user         | malff      |                4 |
|             10 | _client_version | 8.4.0-tr   |                5 |
|             10 | program_name    | mysql      |                6 |
+----------------+-----------------+------------+------------------+
7 rows in set (0.00 sec)

The session span emitted is:
Span #
    Trace ID       : 4137db42febad2d00a4123286076ba18
    Parent ID      :
    ID             : b7ff26660b9fcb35
    Name           : session
    Kind           : Internal
    Start time     : 2023-01-11 10:58:24.79557649 +0000 UTC
    End time       : 2023-01-11 11:00:50.46695685 +0000 UTC
    Status code    : Unset
    Status message :
Attributes:
     -> mysql.processlist_id: Int(10)
     -> mysql.thread_id: Int(50)
     -> mysql.user: Str(root)
     -> mysql.host: Str(localhost)
     -> mysql.group: Str(USR_default)
     -> mysql.session_attr._pid: Str(14488)
     -> mysql.session_attr._platform: Str(x86_64)
     -> mysql.session_attr._os: Str(Linux)
     -> mysql.session_attr._client_name: Str(libmysql)
     -> mysql.session_attr.os_user: Str(malff)
     -> mysql.session_attr._client_version: Str(8.4.0-tr)
     -> mysql.session_attr.program_name: Str(mysql)

Statement Span
Issued when a statement execution ends in the server, recording all relevant statement information from
the start of the execution to its completion.

This span type has the following attributes:
• Name: stmt
• mysql.event_name
• mysql.lock_time
• mysql.sql_text
• mysql.digest_text
• mysql.current_schema
• mysql.object_type
• mysql.object_schema
• mysql.object_name
• mysql.sql_errno
• mysql.sqlstate
• mysql.message_text
• mysql.error_count
• mysql.warning_count
• mysql.rows_affected
• mysql.rows_sent
• mysql.rows_examined
• mysql.created_tmp_disk_tables
• mysql.created_tmp_tables
• mysql.select_full_join
• mysql.select_full_range_join
• mysql.select_range
• mysql.select_range_check
• mysql.select_scan
• mysql.sort_merge_passes
• mysql.sort_range
• mysql.sort_rows
• mysql.sort_scan
• mysql.no_index_used
• mysql.no_good_index_used
