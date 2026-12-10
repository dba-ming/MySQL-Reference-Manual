# 29.13 Performance Schema Option and Variable Reference

> Chapter: Chapter 29 MySQL Performance Schema | Source PDF pages: 5286–5289

The function name as referred to in SQL statements. The value is NULL if the function was registered by
a CREATE FUNCTION statement and is in the process of unloading.
• UDF_RETURN_TYPE
The function return value type. The value is one of int, decimal, real, char, or row.
• UDF_TYPE
The function type. The value is one of function (scalar) or aggregate.
• UDF_LIBRARY
The name of the library file containing the executable function code. The file is located in the directory
named by the plugin_dir system variable. The value is NULL if the function was registered by a
component or plugin rather than by a CREATE FUNCTION statement.
• UDF_USAGE_COUNT
The current function usage count. This is used to tell whether statements currently are accessing the
function.
The user_defined_functions table has these indexes:
• Primary key on (UDF_NAME)
TRUNCATE TABLE is not permitted for the user_defined_functions table.
The mysql.func system table also lists installed loadable functions, but only those installed using
CREATE FUNCTION. The user_defined_functions table lists loadable functions installed using
CREATE FUNCTION as well as loadable functions installed automatically by components or plugins. This
difference makes user_defined_functions preferable to mysql.func for checking which loadable
functions are installed.

## 29.13 Performance Schema Option and Variable Reference

Table 29.16 Performance Schema Variable Reference
Name
Cmd-Line
Option File
System Var
Status Var
Var Scope
Dynamic
performance_schema
Yes
Yes
Yes
Global
No
Performance_schema_accounts_lost
Yes
Global
No
performance_schema_accounts_size
Yes
Yes
Yes
Global
No
Performance_schema_cond_classes_lost
Yes
Global
No
Performance_schema_cond_instances_lost
Yes
Global
No
performance-
schema-
consumer-
events-
stages-
current
Yes
Yes
performance-
schema-
consumer-
Yes
Yes

Name
Cmd-Line
Option File
System Var
Status Var
Var Scope
Dynamic
events-
stages-history
performance-
schema-
consumer-
events-
stages-
history-long
Yes
Yes
performance-
schema-
consumer-
events-
statements-
cpu
Yes
Yes
performance-
schema-
consumer-
events-
statements-
current
Yes
Yes
performance-
schema-
consumer-
events-
statements-
history
Yes
Yes
performance-
schema-
consumer-
events-
statements-
history-long
Yes
Yes
performance-
schema-
consumer-
events-
transactions-
current
Yes
Yes
performance-
schema-
consumer-
events-
transactions-
history
Yes
Yes
performance-
schema-
consumer-
events-
Yes
Yes

Name
Cmd-Line
Option File
System Var
Status Var
Var Scope
Dynamic
transactions-
history-long
performance-
schema-
consumer-
events-waits-
current
Yes
Yes
performance-
schema-
consumer-
events-waits-
history
Yes
Yes
performance-
schema-
consumer-
events-waits-
history-long
Yes
Yes
performance-
schema-
consumer-
global-
instrumentation
Yes
Yes
performance-
schema-
consumer-
statements-
digest
Yes
Yes
performance-
schema-
consumer-
thread-
instrumentation
Yes
Yes
Performance_schema_digest_lost
Yes
Global
No
performance_schema_digests_size
Yes
Yes
Yes
Global
No
performance_schema_events_stages_history_long_size
Yes
Yes
Yes
Global
No
performance_schema_events_stages_history_size
Yes
Yes
Yes
Global
No
performance_schema_events_statements_history_long_size
Yes
Yes
Yes
Global
No
performance_schema_events_statements_history_size
Yes
Yes
Yes
Global
No
performance_schema_events_transactions_history_long_size
Yes
Yes
Yes
Global
No
performance_schema_events_transactions_history_size
Yes
Yes
Yes
Global
No
performance_schema_events_waits_history_long_size
Yes
Yes
Yes
Global
No
performance_schema_events_waits_history_size
Yes
Yes
Yes
Global
No
Performance_schema_file_classes_lost
Yes
Global
No
Performance_schema_file_handles_lost
Yes
Global
No
Performance_schema_file_instances_lost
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
Performance_schema_hosts_lost
Yes
Global
No
performance_schema_hosts_size
Yes
Yes
Yes
Global
No
performance-
schema-
instrument
Yes
Yes
Performance_schema_locker_lost
Yes
Global
No
performance-
schema-
logger
Yes
Yes
performance_schema_max_cond_classes
Yes
Yes
Yes
Global
No
performance_schema_max_cond_instances
Yes
Yes
Yes
Global
No
performance_schema_max_digest_length
Yes
Yes
Yes
Global
No
performance_schema_max_file_classes
Yes
Yes
Yes
Global
No
performance_schema_max_file_handles
Yes
Yes
Yes
Global
No
performance_schema_max_file_instances
Yes
Yes
Yes
Global
No
performance_schema_max_logger_classes
Yes
Yes
Global
No
performance_schema_max_memory_classes
Yes
Yes
Yes
Global
No
performance_schema_max_metadata_locks
Yes
Yes
Yes
Global
No
performance_schema_max_meter_classes
Yes
Yes
Yes
Global
No
performance_schema_max_metric_classes
Yes
Yes
Yes
Global
No
performance_schema_max_mutex_classes
Yes
Yes
Yes
Global
No
performance_schema_max_mutex_instances
Yes
Yes
Yes
Global
No
performance_schema_max_prepared_statements_instances
Yes
Yes
Yes
Global
No
performance_schema_max_program_instances
Yes
Yes
Yes
Global
No
performance_schema_max_rwlock_classes
Yes
Yes
Yes
Global
No
performance_schema_max_rwlock_instances
Yes
Yes
Yes
Global
No
performance_schema_max_socket_classes
Yes
Yes
Yes
Global
No
performance_schema_max_socket_instances
Yes
Yes
Yes
Global
No
performance_schema_max_stage_classes
Yes
Yes
Yes
Global
No
performance_schema_max_statement_classes
Yes
Yes
Yes
Global
No
performance_schema_max_statement_stack
Yes
Yes
Yes
Global
No
performance_schema_max_table_handles
Yes
Yes
Yes
Global
No
performance_schema_max_table_instances
Yes
Yes
Yes
Global
No
performance_schema_max_thread_classes
Yes
Yes
Yes
Global
No
performance_schema_max_thread_instances
Yes
Yes
Yes
Global
No
Performance_schema_memory_classes_lost
Yes
Global
No
Performance_schema_metadata_lock_lost
Yes
Global
No
Performance_schema_meter_lost
Yes
Global
No
Performance_schema_metric_lost
Yes
Global
No
