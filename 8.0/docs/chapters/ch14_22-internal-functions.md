# 14.22 Internal Functions

> Chapter: Chapter 14 Functions and Operators | Source PDF pages: 2794–2795

|                            52 |
+-------------------------------+
PS_CURRENT_THREAD_ID() was added in MySQL 8.0.16. It may be used as a shortcut for invoking the
sys schema ps_thread_id() function with an argument of NULL or CONNECTION_ID().
• PS_THREAD_ID(connection_id)
Given a connection ID, returns a BIGINT UNSIGNED value representing the Performance Schema
thread ID assigned to the connection ID, or NULL if no thread ID exists for the connection ID. The latter
can occur for threads that are not instrumented, or if connection_id is NULL.
The connection ID argument is a value of the type given in the PROCESSLIST_ID column of the
Performance Schema threads table or the Id column of SHOW PROCESSLIST output.
The thread ID return value is a value of the type given in the THREAD_ID column of Performance
Schema tables.
Performance Schema configuration affects PS_THREAD_ID() operation as follows. (These remarks also
apply to PS_CURRENT_THREAD_ID().)
• Disabling the thread_instrumentation consumer disables statistics from being collected and
aggregated at the thread level, but has no effect on PS_THREAD_ID().
• If performance_schema_max_thread_instances is not 0, the Performance Schema allocates
memory for thread statistics and assigns an internal ID to each thread for which instance memory is
available. If there are threads for which instance memory is not available, PS_THREAD_ID() returns
NULL; in this case, Performance_schema_thread_instances_lost is nonzero.
• If performance_schema_max_thread_instances is 0, the Performance Schema allocates no
thread memory and PS_THREAD_ID() returns NULL.
• If the Performance Schema itself is disabled, PS_THREAD_ID() produces an error.
mysql> SELECT PS_THREAD_ID(6);
+-----------------+
| PS_THREAD_ID(6) |
+-----------------+
|              45 |
+-----------------+
PS_THREAD_ID() was added in MySQL 8.0.16. It may be used instead of the sys schema
ps_thread_id() function, keeping in mind this difference:
• With an argument of NULL, sys.ps_thread_id() returns the thread ID for the current connection,
whereas PS_THREAD_ID() returns NULL. To obtain the current connection thread ID, use
PS_CURRENT_THREAD_ID() instead.

## 14.22 Internal Functions

Table 14.32 Internal Functions
Name
Description
CAN_ACCESS_COLUMN()
Internal use only
CAN_ACCESS_DATABASE()
Internal use only
CAN_ACCESS_TABLE()
Internal use only

Name
Description
CAN_ACCESS_USER()
Internal use only
CAN_ACCESS_VIEW()
Internal use only
GET_DD_COLUMN_PRIVILEGES()
Internal use only
GET_DD_CREATE_OPTIONS()
Internal use only
GET_DD_INDEX_SUB_PART_LENGTH()
Internal use only
INTERNAL_AUTO_INCREMENT()
Internal use only
INTERNAL_AVG_ROW_LENGTH()
Internal use only
INTERNAL_CHECK_TIME()
Internal use only
INTERNAL_CHECKSUM()
Internal use only
INTERNAL_DATA_FREE()
Internal use only
INTERNAL_DATA_LENGTH()
Internal use only
INTERNAL_DD_CHAR_LENGTH()
Internal use only
INTERNAL_GET_COMMENT_OR_ERROR()
Internal use only
INTERNAL_GET_ENABLED_ROLE_JSON()
Internal use only
INTERNAL_GET_HOSTNAME()
Internal use only
INTERNAL_GET_USERNAME()
Internal use only
INTERNAL_GET_VIEW_WARNING_OR_ERROR()
Internal use only
INTERNAL_INDEX_COLUMN_CARDINALITY()
Internal use only
INTERNAL_INDEX_LENGTH()
Internal use only
INTERNAL_IS_ENABLED_ROLE()
Internal use only
INTERNAL_IS_MANDATORY_ROLE()
Internal use only
INTERNAL_KEYS_DISABLED()
Internal use only
INTERNAL_MAX_DATA_LENGTH()
Internal use only
INTERNAL_TABLE_ROWS()
Internal use only
INTERNAL_UPDATE_TIME()
Internal use only
The functions listed in this section are intended only for internal use by the server. Attempts by users to
invoke them result in an error.
• CAN_ACCESS_COLUMN(ARGS)
• CAN_ACCESS_DATABASE(ARGS)
• CAN_ACCESS_TABLE(ARGS)
• CAN_ACCESS_USER(ARGS)
• CAN_ACCESS_VIEW(ARGS)
• GET_DD_COLUMN_PRIVILEGES(ARGS)
• GET_DD_CREATE_OPTIONS(ARGS)
• GET_DD_INDEX_SUB_PART_LENGTH(ARGS)
• INTERNAL_AUTO_INCREMENT(ARGS)
