# 25.21 Restrictions on Performance Schema

> Chapter: Chapter 25 MySQL Performance Schema | Source PDF pages: 4385–4386

• Using a WHERE clause with the SHOW statements produces an error.
• These Slave_xxx status variables become unavailable through SHOW STATUS:
Slave_heartbeat_period
Slave_last_heartbeat
Slave_received_heartbeats
Slave_retried_transactions
Slave_running
Applications that use these status variables should be revised to obtain this information using the
replication-related Performance Schema tables. For details, see Effect of show_compatibility_56 on
Slave Status Variables.
• The Performance Schema does not collect statistics for Com_xxx status variables
in the status variable tables. To obtain global and per-session statement execution
counts, use the events_statements_summary_global_by_event_name and
events_statements_summary_by_thread_by_event_name tables, respectively.
Migration and Privileges
Initially, with the introduction of Performance Schema system and status variable tables in MySQL 5.7.6,
access to those tables required the SELECT privilege, just as for other Performance Schema tables.
However, this had the consequence that when show_compatibility_56=OFF, the SHOW VARIABLES
and SHOW STATUS statements also required the SELECT privilege: With compatibility disabled, output for
those statements was taken from the Performance Schema global_variables, session_variables,
global_status, and session_status tables.
As of MySQL 5.7.9, those Performance Schema tables are world readable and accessible without
the SELECT privilege. Consequently, SHOW VARIABLES and SHOW STATUS do not require
privileges on the underlying Performance Schema tables from which their output is produced when
show_compatibility_56=OFF.
Beyond MySQL 5.7
In a MySQL 8.0, the INFORMATION_SCHEMA variable tables and the show_compatibility_56
system variable are removed, and output from the SHOW statements is always based on the underlying
Performance Schema tables.
Applications that have been revised to work in MySQL 5.7 when show_compatibility_56=OFF should
work without further changes, except that it is not possible to test or set show_compatibility_56
because it does not exist.

## 25.21 Restrictions on Performance Schema

The Performance Schema avoids using mutexes to collect or produce data, so there are no guarantees of
consistency and results can sometimes be incorrect. Event values in performance_schema tables are
nondeterministic and nonrepeatable.
If you save event information in another table, you should not assume that the original events are still
available later. For example, if you select events from a performance_schema table into a temporary
table, intending to join that table with the original table later, there might be no matches.
mysqldump and BACKUP DATABASE ignore tables in the performance_schema database.
Tables in the performance_schema database cannot be locked with LOCK TABLES, except the
setup_xxx tables.

Tables in the performance_schema database cannot be indexed.
Results for queries that refer to tables in the performance_schema database are not saved in the query
cache.
Tables in the performance_schema database are not replicated.
The Performance Schema is not available in libmysqld, the embedded server.
The types of timers might vary per platform. The performance_timers table shows which event timers
are available. If the values in this table for a given timer name are NULL, that timer is not supported on your
platform.
Instruments that apply to storage engines might not be implemented for all storage engines.
Instrumentation of each third-party engine is the responsibility of the engine maintainer.
