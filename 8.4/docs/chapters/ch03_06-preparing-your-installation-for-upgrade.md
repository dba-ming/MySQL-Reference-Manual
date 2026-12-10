# 3.6 Preparing Your Installation for Upgrade

> Chapter: Chapter 3 Upgrading MySQL | Source PDF pages: 278–280

System Variable
Old Default
New Default
innodb_io_capacity
200
10000
innodb_io_capacity_max
MIN(2 *
innodb_io_capacity, 2000)
2 * innodb_io_capacity
innodb_log_buffer_size
16777216
67108864
innodb_numa_interleave
OFF
ON
innodb_page_cleaners
4
Value of
innodb_buffer_pool_instances
innodb_parallel_read_threads
4
MIN(number_of_cpus / 8,
4)
innodb_purge_threads
4
If number_of_cpus <= 16: 1;
otherwise: 4
innodb_use_fdatasync
OFF
ON
Group Replication changes
group_replication_consistency
EVENTUAL
BEFORE_ON_PRIMARY_FAILOVER
group_replication_exit_state_action
READ_ONLY
OFFLINE_MODE
Temporary table changes
temptable_max_mmap
1073741824
0
temptable_max_ram
1073741824
3% of total memory within a range
of 1-4 (GB)
temptable_use_mmap
ON
OFF
For more information about options or variables which have been added, see Option and Variable
Changes for MySQL 8.4, in the MySQL Server Version Reference.
Although the new defaults are the best configuration choices for most use cases, there are special cases,
as well as legacy reasons for using existing configuration choices. For example, some people prefer to
upgrade to MySQL 8.4 with as few changes to their applications or operational environment as possible.
We recommend to evaluate all the new defaults and use as many as you can.
The Performance Schema variables_info table shows, for each system variable, the source from
which it was most recently set, as well as its range of values. This provides SQL access to all there is to
know about a system variable and its values.

## 3.6 Preparing Your Installation for Upgrade

Before upgrading to the latest MySQL 8.4 release, ensure the upgrade readiness of your current MySQL
8.0 or MySQL 8.4 server instance by performing the preliminary checks described below. The upgrade
process may fail otherwise.
Tip
Consider using the MySQL Shell upgrade checker utility that enables you to
verify whether MySQL server instances are ready for upgrade. You can select
a target MySQL Server release to which you plan to upgrade, ranging from the
MySQL Server 8.0.11 up to the MySQL Server release number that matches
the current MySQL Shell release number. The upgrade checker utility carries
out the automated checks that are relevant for the specified target release, and
advises you of further relevant checks that you should make manually. The upgrade

checker works for all Bugfix, Innovation, and LTS releases of MySQL. Installation
instructions for MySQL Shell can be found here.
Preliminary checks:
1. The following issues must not be present:
• There must be no tables that use obsolete data types or functions.
• There must be no orphan .frm files.
• Triggers must not have a missing or empty definer or an invalid creation context (indicated by
the character_set_client, collation_connection, Database Collation attributes
displayed by SHOW TRIGGERS or the INFORMATION_SCHEMA TRIGGERS table). Any such triggers
must be dumped and restored to fix the issue.
To check for these issues, execute this command:
mysqlcheck -u root -p --all-databases --check-upgrade
If mysqlcheck reports any errors, correct the issues.
2. There must be no partitioned tables that use a storage engine that does not have native partitioning
support. To identify such tables, execute this query:
SELECT TABLE_SCHEMA, TABLE_NAME
    FROM INFORMATION_SCHEMA.TABLES
    WHERE ENGINE NOT IN ('innodb', 'ndbcluster')
        AND CREATE_OPTIONS LIKE '%partitioned%';
Any table reported by the query must be altered to use InnoDB or be made nonpartitioned. To change
a table storage engine to InnoDB, execute this statement:
ALTER TABLE table_name ENGINE = INNODB;
For information about converting MyISAM tables to InnoDB, see Section 17.6.1.5, “Converting Tables
from MyISAM to InnoDB”.
To make a partitioned table nonpartitioned, execute this statement:
ALTER TABLE table_name REMOVE PARTITIONING;
3. Some keywords may be reserved in MySQL 8.4 that were not reserved previously. See Section 11.3,
“Keywords and Reserved Words”. This can cause words previously used as identifiers to become
illegal. To fix affected statements, use identifier quoting. See Section 11.2, “Schema Object Names”.
4. There must be no tables in the MySQL 8.3 mysql system database that have the same name as a
table used by the MySQL 8.4 data dictionary. To identify tables with those names, execute this query:
SELECT TABLE_SCHEMA, TABLE_NAME
FROM INFORMATION_SCHEMA.TABLES
WHERE
    LOWER(TABLE_SCHEMA) = 'mysql'
    AND
    LOWER(TABLE_NAME) IN
    (
    'catalogs',
    'character_sets',
    'check_constraints',
    'collations',
    'column_statistics',

'column_type_elements',
    'columns',
    'dd_properties',
    'events',
    'foreign_key_column_usage',
    'foreign_keys',
    'index_column_usage',
    'index_partitions',
    'index_stats',
    'indexes',
    'parameter_type_elements',
    'parameters',
    'resource_groups',
    'routines',
    'schemata',
    'st_spatial_reference_systems',
    'table_partition_values',
    'table_partitions',
    'table_stats',
    'tables',
    'tablespace_files',
    'tablespaces',
    'triggers',
    'view_routine_usage',
    'view_table_usage'
    );
Any tables reported by the query must be dropped or renamed (use RENAME TABLE). This may also
entail changes to applications that use the affected tables.
5. There must be no tables that have foreign key constraint names longer than 64 characters. Use this
query to identify tables with constraint names that are too long:
SELECT TABLE_SCHEMA, TABLE_NAME
FROM INFORMATION_SCHEMA.TABLES
WHERE TABLE_NAME IN
  (SELECT LEFT(SUBSTR(ID,INSTR(ID,'/')+1),
               INSTR(SUBSTR(ID,INSTR(ID,'/')+1),'_ibfk_')-1)
   FROM INFORMATION_SCHEMA.INNODB_SYS_FOREIGN
   WHERE LENGTH(SUBSTR(ID,INSTR(ID,'/')+1))>64);
For a table with a constraint name that exceeds 64 characters, drop the constraint and add it back with
constraint name that does not exceed 64 characters (use ALTER TABLE).
6. There must be no obsolete SQL modes defined by sql_mode system variable. Attempting to use an
obsolete SQL mode prevents MySQL 8.4 from starting. Applications that use obsolete SQL modes
should be revised to avoid them. For information about SQL modes removed in MySQL 8.4, see Server
Changes.
7. Only upgrade a MySQL server instance that was properly shut down. If the instance unexpectedly
shutdown, then restart the instance and shut it down with innodb_fast_shutdown=0 before
upgrade.
8. There must be no views with explicitly defined columns names that exceed 64 characters (views with
column names up to 255 characters were permitted in MySQL 5.7). To avoid upgrade errors, such
views should be altered before upgrading. Currently, the only method of identify views with column
names that exceed 64 characters is to inspect the view definition using SHOW CREATE VIEW. You can
also inspect view definitions by querying the Information Schema VIEWS table.
9. There must be no tables or stored procedures with individual ENUM or SET column elements that
exceed 255 characters or 1020 bytes in length. Prior to MySQL 8.4, the maximum combined length of
ENUM or SET column elements was 64K. In MySQL 8.4, the maximum character length of an individual
