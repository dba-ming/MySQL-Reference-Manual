# 25.20 Migrating to Performance Schema System and Status Variable Tables

> Chapter: Chapter 25 MySQL Performance Schema | Source PDF pages: 4383–4384

mysql> SELECT EVENT_ID, TRUNCATE(TIMER_WAIT/1000000000000,6) as Duration, SQL_TEXT
       FROM performance_schema.events_statements_history_long WHERE SQL_TEXT like '%10001%';
+----------+----------+--------------------------------------------------------+
| event_id | duration | sql_text                                               |
+----------+----------+--------------------------------------------------------+
|       31 | 0.028310 | SELECT * FROM employees.employees WHERE emp_no = 10001 |
+----------+----------+--------------------------------------------------------+
6. Query the events_stages_history_long table to retrieve the statement's stage events. Stages
are linked to statements using event nesting. Each stage event record has a NESTING_EVENT_ID
column that contains the EVENT_ID of the parent statement.
mysql> SELECT event_name AS Stage, TRUNCATE(TIMER_WAIT/1000000000000,6) AS Duration
       FROM performance_schema.events_stages_history_long WHERE NESTING_EVENT_ID=31;
+--------------------------------+----------+
| Stage                          | Duration |
+--------------------------------+----------+
| stage/sql/starting             | 0.000080 |
| stage/sql/checking permissions | 0.000005 |
| stage/sql/Opening tables       | 0.027759 |
| stage/sql/init                 | 0.000052 |
| stage/sql/System lock          | 0.000009 |
| stage/sql/optimizing           | 0.000006 |
| stage/sql/statistics           | 0.000082 |
| stage/sql/preparing            | 0.000008 |
| stage/sql/executing            | 0.000000 |
| stage/sql/Sending data         | 0.000017 |
| stage/sql/end                  | 0.000001 |
| stage/sql/query end            | 0.000004 |
| stage/sql/closing tables       | 0.000006 |
| stage/sql/freeing items        | 0.000272 |
| stage/sql/cleaning up          | 0.000001 |
+--------------------------------+----------+
25.20 Migrating to Performance Schema System and Status Variable
Tables
The INFORMATION_SCHEMA has tables that contain system and status variable information (see
Section 24.3.11, “The INFORMATION_SCHEMA GLOBAL_VARIABLES and SESSION_VARIABLES
Tables”, and Section 24.3.10, “The INFORMATION_SCHEMA GLOBAL_STATUS and
SESSION_STATUS Tables”). The Performance Schema also contains system and status variable
tables (see Section 25.12.13, “Performance Schema System Variable Tables”, and Section 25.12.14,
“Performance Schema Status Variable Tables”). The Performance Schema tables are intended to replace
the INFORMATION_SCHEMA tables, which are deprecated as of MySQL 5.7.6 and are removed in MySQL
8.0.
This section describes the intended migration path away from the INFORMATION_SCHEMA system and
status variable tables to the corresponding Performance Schema tables. Application developers should
use this information as guidance regarding the changes required to access system and status variables
in MySQL 5.7.6 and up as the INFORMATION_SCHEMA tables become deprecated and eventually are
removed.
MySQL 5.6
In MySQL 5.6, system and status variable information is available from these SHOW statements:
SHOW VARIABLES
SHOW STATUS
And from these INFORMATION_SCHEMA tables:

INFORMATION_SCHEMA.GLOBAL_VARIABLES
INFORMATION_SCHEMA.SESSION_VARIABLES
INFORMATION_SCHEMA.GLOBAL_STATUS
INFORMATION_SCHEMA.SESSION_STATUS
MySQL 5.7
As of MySQL 5.7.6, the Performance Schema includes these tables as new sources of system and status
variable information:
performance_schema.global_variables
performance_schema.session_variables
performance_schema.variables_by_thread
performance_schema.global_status
performance_schema.session_status
performance_schema.status_by_thread
performance_schema.status_by_account
performance_schema.status_by_host
performance_schema.status_by_user
MySQL 5.7.6 also adds a show_compatibility_56 system variable to control how the server makes
system and status variable information available.
When show_compatibility_56 is ON, compatibility with MySQL 5.6 is enabled. The older system and
status variable sources (SHOW statements, INFORMATION_SCHEMA tables) are available with semantics
identical to MySQL 5.6. Applications should run as is, with no code changes, and should see the same
variable names and values as in MySQL 5.6. Warnings occur under these circumstances:
• A deprecation warning is raised when selecting from the INFORMATION_SCHEMA tables.
• In MySQL 5.7.6 and 5.7.7, a deprecation warning is raised when using a WHERE clause with the SHOW
statements. This behavior does not occur as of MySQL 5.7.8.
When show_compatibility_56 is OFF, compatibility with MySQL 5.6 is disabled and several changes
result. Applications must be revised as follows to run properly:
• Selecting from the INFORMATION_SCHEMA tables produces an error. Applications that access the
INFORMATION_SCHEMA tables should be revised to use the corresponding Performance Schema tables
instead.
Before MySQL 5.7.9, selecting from the INFORMATION_SCHEMA tables produces an empty
result set plus a deprecation warning. This was not sufficient notice to signal the need to migrate
to the corresponding Performance Schema system and status variable tables for the case that
show_compatibility_56=OFF. Producing an error in MySQL 5.7.9 and higher makes it more evident
that an application is operating under conditions that require modification, as well as where the problem
lies.
In MySQL 5.7.6 and 5.7.7, the Performance Schema session_variables and session_status
tables do not fully reflect all variable values in effect for the current session; they include no rows for
global variables that have no session counterpart. This is corrected in MySQL 5.7.8.
• Output for the SHOW statements is produced using the underlying Performance Schema tables.
Applications written to use these statements can still use them, but it is best to use MySQL 5.7.8 or
higher. In MySQL 5.7.6 and 5.7.7, the results may differ:
• SHOW [SESSION] VARIABLES output does not include global variables that have no session
counterpart.
