# 35.1 Installing OpenTelemetry Support

> Chapter: Chapter 35 Telemetry | Source PDF pages: 5429–5429

Chapter 35 Telemetry
Table of Contents
35.1 Installing OpenTelemetry Support .......................................................................................... 5397
35.2 Telemetry Variables .............................................................................................................. 5398
35.3 OpenTelemetry Trace ............................................................................................................ 5400
35.3.1 Configuring Trace Telemetry ....................................................................................... 5400
35.3.2 Trace Format ............................................................................................................. 5409
35.4 OpenTelemetry Metrics ......................................................................................................... 5412
35.4.1 Configuring Metrics Telemetry ..................................................................................... 5412
35.4.2 Server Meters ............................................................................................................ 5417
35.4.3 Server Metrics ............................................................................................................ 5417
35.5 OpenTelemetry Logging ........................................................................................................ 5432
35.5.1 Configuring Log Telemetry .......................................................................................... 5432
The OpenTelemetry (OTel) project is an open-source, vendor-neutral observability framework, providing
a common observability standard. It enables users to instrument their applications in order to export
observability data: traces, metrics and logs, enabling increased granularity of debugging and testing.
Note
OpenTelemetry support is a component included in MySQL Enterprise Edition,
a commercial product. To learn more about commercial products, see https://
www.mysql.com/products/.
This chapter assumes familiarity with the OpenTelemetry Documentation.

## 35.1 Installing OpenTelemetry Support

This section describes the installation of the server and client OpenTelemetry support.
• Installing Server Component
• Installing Client Plugin
Installing Server Component
To install the server component, run the following command:
install component 'file://component_telemetry';

To confirm the component is present in your server, run the following query:
mysql> select * from mysql.component;
+--------------+--------------------+------------------------------------+
| component_id | component_group_id | component_urn                      |
+--------------+--------------------+------------------------------------+
|            1 |                  1 | file://component_validate_password |
|            2 |                  2 | file://component_telemetry         |
+--------------+--------------------+------------------------------------+

If component_telemetry is present in the component_urn column, the component is installed.
The component installation also adds telemetry-specific system variables.
