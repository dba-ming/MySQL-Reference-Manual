# 28.5 INFORMATION_SCHEMA Thread Pool Tables

> Chapter: Chapter 28 INFORMATION_SCHEMA Tables | Source PDF pages: 5417–5418

always number 0. As the third column in the table, the ordinal position of the virtual generated column is
2. Ordinal positions are counted from 0.
• BASE_POS
The ordinal position of the columns upon which a virtual generated column is based.
Example
mysql> CREATE TABLE `t1` (
         `a` int(11) DEFAULT NULL,
         `b` int(11) DEFAULT NULL,
         `c` int(11) GENERATED ALWAYS AS (a+b) VIRTUAL,
         `h` varchar(10) DEFAULT NULL
       ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
mysql> SELECT * FROM INFORMATION_SCHEMA.INNODB_VIRTUAL
       WHERE TABLE_ID IN
         (SELECT TABLE_ID FROM INFORMATION_SCHEMA.INNODB_TABLES
          WHERE NAME LIKE "test/t1");
+----------+-------+----------+
| TABLE_ID | POS   | BASE_POS |
+----------+-------+----------+
|       98 | 65538 |        0 |
|       98 | 65538 |        1 |
+----------+-------+----------+
Notes
• If a constant value is assigned to a virtual generated column, as in the following table, an entry for the
column does not appear in the INNODB_VIRTUAL table. For an entry to appear, a virtual generated
column must have a base column.
CREATE TABLE `t1` (
  `a` int(11) DEFAULT NULL,
  `b` int(11) DEFAULT NULL,
  `c` int(11) GENERATED ALWAYS AS (5) VIRTUAL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
However, metadata for such a column does appear in the INNODB_COLUMNS table.
• You must have the PROCESS privilege to query this table.
• Use the INFORMATION_SCHEMA COLUMNS table or the SHOW COLUMNS statement to view additional
information about the columns of this table, including data types and default values.

## 28.5 INFORMATION_SCHEMA Thread Pool Tables

Note
As of MySQL 8.0.14, the INFORMATION_SCHEMA thread pool tables are also
available as Performance Schema tables. (See Section 29.12.16, “Performance
Schema Thread Pool Tables”.) The INFORMATION_SCHEMA tables are deprecated;
expect them be removed in a future version of MySQL. Applications should
transition away from the old tables to the new tables. For example, if an application
uses this query:
SELECT * FROM INFORMATION_SCHEMA.TP_THREAD_STATE;
The application should use this query instead:

SELECT * FROM performance_schema.tp_thread_state;
The following sections describe the INFORMATION_SCHEMA tables associated with the thread pool
plugin (see Section 7.6.3, “MySQL Enterprise Thread Pool”). They provide information about thread pool
operation:
• TP_THREAD_GROUP_STATE: Information about thread pool thread group states
• TP_THREAD_GROUP_STATS: Thread group statistics
• TP_THREAD_STATE: Information about thread pool thread states
Rows in these tables represent snapshots in time. In the case of TP_THREAD_STATE, all rows for a thread
group comprise a snapshot in time. Thus, the MySQL server holds the mutex of the thread group while
producing the snapshot. But it does not hold mutexes on all thread groups at the same time, to prevent a
statement against TP_THREAD_STATE from blocking the entire MySQL server.
The INFORMATION_SCHEMA thread pool tables are implemented by individual plugins and the decision
whether to load one can be made independently of the others (see Section 7.6.3.2, “Thread Pool
Installation”). However, the content of all the tables depends on the thread pool plugin being enabled. If a
table plugin is enabled but the thread pool plugin is not, the table becomes visible and can be accessed but
is empty.

### 28.5.1 INFORMATION_SCHEMA Thread Pool Table Reference

The following table summarizes INFORMATION_SCHEMA thread pool tables. For greater detail, see the
individual table descriptions.
Table 28.7 INFORMATION_SCHEMA Thread Pool Tables
Table Name
Description
TP_THREAD_GROUP_STATE
Thread pool thread group states
TP_THREAD_GROUP_STATS
Thread pool thread group statistics
TP_THREAD_STATE
Thread pool thread information

### 28.5.2 The INFORMATION_SCHEMA TP_THREAD_GROUP_STATE Table

Note
As of MySQL 8.0.14, the thread pool INFORMATION_SCHEMA tables are also
available as Performance Schema tables. (See Section 29.12.16, “Performance
Schema Thread Pool Tables”.) The INFORMATION_SCHEMA tables are deprecated;
expect them to be removed in a future version of MySQL. Applications should
transition away from the old tables to the new tables. For example, if an application
uses this query:
SELECT * FROM INFORMATION_SCHEMA.TP_THREAD_GROUP_STATE;
The application should use this query instead:
SELECT * FROM performance_schema.tp_thread_group_state;
The TP_THREAD_GROUP_STATE table has one row per thread group in the thread pool. Each row provides
information about the current state of a group.
