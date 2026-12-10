# 28.6 INFORMATION_SCHEMA Connection Control Tables

> Chapter: Chapter 28 INFORMATION_SCHEMA Tables | Source PDF pages: 5419–5419

For descriptions of the columns in the INFORMATION_SCHEMA TP_THREAD_GROUP_STATE
table, see Section 29.12.16.1, “The tp_thread_group_state Table”. The Performance Schema
tp_thread_group_state table has equivalent columns.

### 28.5.3 The INFORMATION_SCHEMA TP_THREAD_GROUP_STATS Table

Note
As of MySQL 8.0.14, the thread pool INFORMATION_SCHEMA tables are also
available as Performance Schema tables. (See Section 29.12.16, “Performance
Schema Thread Pool Tables”.) The INFORMATION_SCHEMA tables are deprecated;
expect them to be removed in a future version of MySQL. Applications should
transition away from the old tables to the new tables. For example, if an application
uses this query:
SELECT * FROM INFORMATION_SCHEMA.TP_THREAD_GROUP_STATS;
The application should use this query instead:
SELECT * FROM performance_schema.tp_thread_group_stats;
The TP_THREAD_GROUP_STATS table reports statistics per thread group. There is one row per group.
For descriptions of the columns in the INFORMATION_SCHEMA TP_THREAD_GROUP_STATS
table, see Section 29.12.16.2, “The tp_thread_group_stats Table”. The Performance Schema
tp_thread_group_stats table has equivalent columns.

### 28.5.4 The INFORMATION_SCHEMA TP_THREAD_STATE Table

Note
As of MySQL 8.0.14, the thread pool INFORMATION_SCHEMA tables are also
available as Performance Schema tables. (See Section 29.12.16, “Performance
Schema Thread Pool Tables”.) The INFORMATION_SCHEMA tables are deprecated;
expect them to be removed in a future version of MySQL. Applications should
transition away from the old tables to the new tables. For example, if an application
uses this query:
SELECT * FROM INFORMATION_SCHEMA.TP_THREAD_STATE;
The application should use this query instead:
SELECT * FROM performance_schema.tp_thread_state;
The TP_THREAD_STATE table has one row per thread created by the thread pool to handle connections.
For descriptions of the columns in the INFORMATION_SCHEMA TP_THREAD_STATE table, see
Section 29.12.16.3, “The tp_thread_state Table”. The Performance Schema tp_thread_state table has
equivalent columns.

## 28.6 INFORMATION_SCHEMA Connection Control Tables

The following sections describe the INFORMATION_SCHEMA tables associated with the
connection_control plugin.

### 28.6.1 INFORMATION_SCHEMA Connection Control Table Reference
