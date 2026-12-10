# 35.2 Telemetry Variables

> Chapter: Chapter 35 Telemetry | Source PDF pages: 5430–5431

mysql> show variables like "%telemetry%";
+----------------------------------------------------------+----------------------------------+
| Variable_name                                            | Value                            |
+----------------------------------------------------------+----------------------------------+
| telemetry.metrics_enabled                                | ON                               |
| telemetry.metrics_reader_frequency_1                     | 10                               |
| telemetry.metrics_reader_frequency_2                     | 60                               |
| telemetry.metrics_reader_frequency_3                     | 0                                |
| telemetry.otel_bsp_max_export_batch_size                 | 512                              |
| telemetry.otel_bsp_max_queue_size                        | 2048                             |
| telemetry.otel_bsp_schedule_delay                        | 5000                             |
| telemetry.otel_exporter_otlp_metrics_certificates        |                                  |
| telemetry.otel_exporter_otlp_metrics_cipher              |                                  |
| telemetry.otel_exporter_otlp_metrics_cipher_suite        |                                  |
| telemetry.otel_exporter_otlp_metrics_client_certificates |                                  |
| telemetry.otel_exporter_otlp_metrics_client_key          |                                  |
| telemetry.otel_exporter_otlp_metrics_compression         | none                             |
| telemetry.otel_exporter_otlp_metrics_endpoint            | http://localhost:4318/v1/metrics |
| telemetry.otel_exporter_otlp_metrics_headers             |                                  |
| telemetry.otel_exporter_otlp_metrics_max_tls             |                                  |
| telemetry.otel_exporter_otlp_metrics_min_tls             |                                  |
| telemetry.otel_exporter_otlp_metrics_protocol            | http/protobuf                    |
| telemetry.otel_exporter_otlp_metrics_timeout             | 10000                            |
| telemetry.otel_exporter_otlp_traces_certificates         |                                  |
| telemetry.otel_exporter_otlp_traces_cipher               |                                  |
| telemetry.otel_exporter_otlp_traces_cipher_suite         |                                  |
| telemetry.otel_exporter_otlp_traces_client_certificates  |                                  |
| telemetry.otel_exporter_otlp_traces_client_key           |                                  |
| telemetry.otel_exporter_otlp_traces_compression          | none                             |
| telemetry.otel_exporter_otlp_traces_endpoint             | http://localhost:4318/v1/traces  |
| telemetry.otel_exporter_otlp_traces_headers              |                                  |
| telemetry.otel_exporter_otlp_traces_max_tls              |                                  |
| telemetry.otel_exporter_otlp_traces_min_tls              |                                  |
| telemetry.otel_exporter_otlp_traces_protocol             | http/protobuf                    |
| telemetry.otel_exporter_otlp_traces_timeout              | 10000                            |
| telemetry.otel_log_level                                 | info                             |
| telemetry.otel_resource_attributes                       |                                  |
| telemetry.query_text_enabled                             | ON                               |
| telemetry.trace_enabled                                  | ON                               |
+----------------------------------------------------------+----------------------------------+

See Server Configuration.
Installing Client Plugin
The Telemetry plugin for the MySQL client can be enabled with a command line switch, --
telemetry_client or from a configuration option, telemetry-client=ON |OFF, defined in the
[mysql] section of the configuration file.

## 35.2 Telemetry Variables

The following table lists the Telemetry variables.
Table 35.1 Telemetry Variable Summary
Name
Cmd-Line
Option File
System Var
Status Var
Var Scope
Dynamic
Performance_schema_logger_lost
Yes
Global
No
Telemetry_logs_supported
Yes
Global
No
Telemetry_metrics_supported
Yes
Global
No
Telemetry_traces_supported
Yes
Global
No

Name
Cmd-Line
Option File
System Var
Status Var
Var Scope
Dynamic
telemetry.live_sessions
Yes
Global
No
telemetry.metrics_enabled
Yes
Global
No
telemetry.metrics_reader_frequency_1
Yes
Global
No
telemetry.metrics_reader_frequency_2
Yes
Global
No
telemetry.metrics_reader_frequency_3
Yes
Global
No
telemetry.otel_bsp_max_export_batch_size
Yes
Global
No
telemetry.otel_bsp_max_queue_size
Yes
Global
No
telemetry.otel_bsp_schedule_delay
Yes
Global
No
telemetry.otel_exporter_otlp_metrics_certificates
Yes
Global
No
telemetry.otel_exporter_otlp_metrics_cipher
Yes
Global
No
telemetry.otel_exporter_otlp_metrics_cipher_suite
Yes
Global
No
telemetry.otel_exporter_otlp_metrics_client_certificates
Yes
Global
No
telemetry.otel_exporter_otlp_metrics_client_key
Yes
Global
No
telemetry.otel_exporter_otlp_metrics_compression
Yes
Global
No
telemetry.otel_exporter_otlp_metrics_endpointYes
Global
No
telemetry.otel_exporter_otlp_metrics_headersYes
Global
No
telemetry.otel_exporter_otlp_metrics_max_tlsYes
Global
No
telemetry.otel_exporter_otlp_metrics_min_tls Yes
Global
No
telemetry.otel_exporter_otlp_metrics_protocolYes
Global
No
telemetry.otel_exporter_otlp_metrics_timeout Yes
Global
No
telemetry.otel_exporter_otlp_traces_certificatesYes
Global
No
telemetry.otel_exporter_otlp_traces_cipher
Yes
Global
No
telemetry.otel_exporter_otlp_traces_cipher_suite
Yes
Global
No
telemetry.otel_exporter_otlp_traces_client_certificates
Yes
Global
No
telemetry.otel_exporter_otlp_traces_client_keyYes
Global
No
telemetry.otel_exporter_otlp_traces_compression
Yes
Global
No
telemetry.otel_exporter_otlp_traces_endpoint Yes
Global
No
telemetry.otel_exporter_otlp_traces_headers Yes
Global
No
telemetry.otel_exporter_otlp_traces_max_tls Yes
Global
No
telemetry.otel_exporter_otlp_traces_min_tls
Yes
Global
No
telemetry.otel_exporter_otlp_traces_protocol Yes
Global
No
telemetry.otel_exporter_otlp_traces_timeout
Yes
Global
No
telemetry.otel_log_level
Yes
Global
Yes
telemetry.otel_resource_attributes
Yes
Global
No
telemetry.query_text_enabled
Yes
Global
Yes
telemetry.trace_enabled
Yes
Global
Yes
