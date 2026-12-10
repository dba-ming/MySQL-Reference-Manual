# 21.3 INFORMATION_SCHEMA General Tables

> Chapter: Chapter 21 INFORMATION_SCHEMA Tables | Source PDF pages: 3296–3333

Table Name
Description
Introduced
SCHEMA_PRIVILEGES
Privileges defined on schemas
SCHEMATA
Schema information
SESSION_STATUS
Status variables for current
session
SESSION_VARIABLES
System variables for current
session
STATISTICS
Table index statistics
TABLE_CONSTRAINTS
Which tables have constraints
TABLE_PRIVILEGES
Privileges defined on tables
TABLES
Table information
TABLESPACES
Tablespace information
TP_THREAD_GROUP_STATE
Thread pool thread group states
TP_THREAD_GROUP_STATS
Thread pool thread group
statistics
TP_THREAD_STATE
Thread pool thread information
TRIGGERS
Trigger information
USER_PRIVILEGES
Privileges defined globally per
user
VIEWS
View information

## 21.3 INFORMATION_SCHEMA General Tables

The following sections describe what may be denoted as the “general” set of INFORMATION_SCHEMA
tables. These are the tables not associated with particular storage engines, components, or plugins.

### 21.3.1 INFORMATION_SCHEMA General Table Reference

The following table summarizes INFORMATION_SCHEMA general tables. For greater detail, see the
individual table descriptions.
Table 21.2 INFORMATION_SCHEMA General Tables
Table Name
Description
CHARACTER_SETS
Available character sets
COLLATION_CHARACTER_SET_APPLICABILITY
Character set applicable to each collation
COLLATIONS
Collations for each character set
COLUMN_PRIVILEGES
Privileges defined on columns
COLUMNS
Columns in each table
ENGINES
Storage engine properties
EVENTS
Event Manager events
FILES
Files that store tablespace data
GLOBAL_STATUS
Global status variables

Table Name
Description
GLOBAL_VARIABLES
Global system variables
KEY_COLUMN_USAGE
Which key columns have constraints
ndb_transid_mysql_connection_map
NDB transaction information
OPTIMIZER_TRACE
Information produced by optimizer trace activity
PARAMETERS
Stored routine parameters and stored function
return values
PARTITIONS
Table partition information
PLUGINS
Plugin information
PROCESSLIST
Information about currently executing threads
PROFILING
Statement profiling information
REFERENTIAL_CONSTRAINTS
Foreign key information
ROUTINES
Stored routine information
SCHEMA_PRIVILEGES
Privileges defined on schemas
SCHEMATA
Schema information
SESSION_STATUS
Status variables for current session
SESSION_VARIABLES
System variables for current session
STATISTICS
Table index statistics
TABLE_CONSTRAINTS
Which tables have constraints
TABLE_PRIVILEGES
Privileges defined on tables
TABLES
Table information
TABLESPACES
Tablespace information
TRIGGERS
Trigger information
USER_PRIVILEGES
Privileges defined globally per user
VIEWS
View information

### 21.3.2 The INFORMATION_SCHEMA CHARACTER_SETS Table

The CHARACTER_SETS table provides information about available character sets.
The CHARACTER_SETS table has these columns:
• CHARACTER_SET_NAME
The character set name.
• DEFAULT_COLLATE_NAME
The default collation for the character set.
• DESCRIPTION
A description of the character set.
• MAXLEN
The maximum number of bytes required to store one character.

Notes
Character set information is also available from the SHOW CHARACTER SET statement. See
Section 13.7.5.4, “SHOW CHARACTER SET Statement”. The following statements are equivalent:
SELECT * FROM INFORMATION_SCHEMA.CHARACTER_SETS
  [WHERE CHARACTER_SET_NAME LIKE 'wild']
SHOW CHARACTER SET
  [LIKE 'wild']

### 21.3.3 The INFORMATION_SCHEMA COLLATIONS Table

The COLLATIONS table provides information about collations for each character set.
The COLLATIONS table has these columns:
• COLLATION_NAME
The collation name.
• CHARACTER_SET_NAME
The name of the character set with which the collation is associated.
• ID
The collation ID.
• IS_DEFAULT
Whether the collation is the default for its character set.
• IS_COMPILED
Whether the character set is compiled into the server.
• SORTLEN
This is related to the amount of memory required to sort strings expressed in the character set.
Notes
Collation information is also available from the SHOW COLLATION statement. See Section 13.7.5.5,
“SHOW COLLATION Statement”. The following statements are equivalent:
SELECT COLLATION_NAME FROM INFORMATION_SCHEMA.COLLATIONS
  [WHERE COLLATION_NAME LIKE 'wild']
SHOW COLLATION
  [LIKE 'wild']
21.3.4 The INFORMATION_SCHEMA
COLLATION_CHARACTER_SET_APPLICABILITY Table
The COLLATION_CHARACTER_SET_APPLICABILITY table indicates what character set is applicable for
what collation.
The COLLATION_CHARACTER_SET_APPLICABILITY table has these columns:

• COLLATION_NAME
The collation name.
• CHARACTER_SET_NAME
The name of the character set with which the collation is associated.
Notes
The COLLATION_CHARACTER_SET_APPLICABILITY columns are equivalent to the first two columns
displayed by the SHOW COLLATION statement.

### 21.3.5 The INFORMATION_SCHEMA COLUMNS Table

The COLUMNS table provides information about columns in tables.
The COLUMNS table has these columns:
• TABLE_CATALOG
The name of the catalog to which the table containing the column belongs. This value is always def.
• TABLE_SCHEMA
The name of the schema (database) to which the table containing the column belongs.
• TABLE_NAME
The name of the table containing the column.
• COLUMN_NAME
The name of the column.
• ORDINAL_POSITION
The position of the column within the table. ORDINAL_POSITION is necessary because you might want
to say ORDER BY ORDINAL_POSITION. Unlike SHOW COLUMNS, SELECT from the COLUMNS table does
not have automatic ordering.
• COLUMN_DEFAULT
The default value for the column. This is NULL if the column has an explicit default of NULL, or if the
column definition includes no DEFAULT clause.
• IS_NULLABLE
The column nullability. The value is YES if NULL values can be stored in the column, NO if not.
• DATA_TYPE
The column data type.
The DATA_TYPE value is the type name only with no other information. The COLUMN_TYPE value
contains the type name and possibly other information such as the precision or length.
• CHARACTER_MAXIMUM_LENGTH

For string columns, the maximum length in characters.
• CHARACTER_OCTET_LENGTH
For string columns, the maximum length in bytes.
• NUMERIC_PRECISION
For numeric columns, the numeric precision.
• NUMERIC_SCALE
For numeric columns, the numeric scale.
• DATETIME_PRECISION
For temporal columns, the fractional seconds precision.
• CHARACTER_SET_NAME
For character string columns, the character set name.
• COLLATION_NAME
For character string columns, the collation name.
• COLUMN_TYPE
The column data type.
The DATA_TYPE value is the type name only with no other information. The COLUMN_TYPE value
contains the type name and possibly other information such as the precision or length.
• COLUMN_KEY
Whether the column is indexed:
• If COLUMN_KEY is empty, the column either is not indexed or is indexed only as a secondary column in
a multiple-column, nonunique index.
• If COLUMN_KEY is PRI, the column is a PRIMARY KEY or is one of the columns in a multiple-column
PRIMARY KEY.
• If COLUMN_KEY is UNI, the column is the first column of a UNIQUE index. (A UNIQUE index permits
multiple NULL values, but you can tell whether the column permits NULL by checking the Null
column.)
• If COLUMN_KEY is MUL, the column is the first column of a nonunique index in which multiple
occurrences of a given value are permitted within the column.
If more than one of the COLUMN_KEY values applies to a given column of a table, COLUMN_KEY displays
the one with the highest priority, in the order PRI, UNI, MUL.
A UNIQUE index may be displayed as PRI if it cannot contain NULL values and there is no PRIMARY
KEY in the table. A UNIQUE index may display as MUL if several columns form a composite UNIQUE
index; although the combination of the columns is unique, each column can still hold multiple
occurrences of a given value.

• EXTRA
Any additional information that is available about a given column. The value is nonempty in
these cases: auto_increment for columns that have the AUTO_INCREMENT attribute; on
update CURRENT_TIMESTAMP for TIMESTAMP or DATETIME columns that have the ON UPDATE
CURRENT_TIMESTAMP attribute.
• PRIVILEGES
The privileges you have for the column.
• COLUMN_COMMENT
Any comment included in the column definition.
Notes
• In SHOW COLUMNS, the Type display includes values from several different COLUMNS columns.
• CHARACTER_OCTET_LENGTH should be the same as CHARACTER_MAXIMUM_LENGTH, except for
multibyte character sets.
• CHARACTER_SET_NAME can be derived from COLLATION_NAME. For example, if you say SHOW FULL
COLUMNS FROM t, and you see in the COLLATION_NAME column a value of latin1_swedish_ci, the
character set is what is before the first underscore: latin1.
Column information is also available from the SHOW COLUMNS statement. See Section 13.7.5.6, “SHOW
COLUMNS Statement”. The following statements are nearly equivalent:
SELECT COLUMN_NAME, DATA_TYPE, IS_NULLABLE, COLUMN_DEFAULT
  FROM INFORMATION_SCHEMA.COLUMNS
  WHERE table_name = 'tbl_name'
  [AND table_schema = 'db_name']
  [AND column_name LIKE 'wild']
SHOW COLUMNS
  FROM tbl_name
  [FROM db_name]
  [LIKE 'wild']

### 21.3.6 The INFORMATION_SCHEMA COLUMN_PRIVILEGES Table

The COLUMN_PRIVILEGES table provides information about column privileges. It takes its values from the
mysql.columns_priv system table.
The COLUMN_PRIVILEGES table has these columns:
• GRANTEE
The name of the account to which the privilege is granted, in 'user_name'@'host_name' format.
• TABLE_CATALOG
The name of the catalog to which the table containing the column belongs. This value is always def.
• TABLE_SCHEMA
The name of the schema (database) to which the table containing the column belongs.
• TABLE_NAME

The name of the table containing the column.
• COLUMN_NAME
The name of the column.
• PRIVILEGE_TYPE
The privilege granted. The value can be any privilege that can be granted at the column level; see
Section 13.7.1.4, “GRANT Statement”. Each row lists a single privilege, so there is one row per column
privilege held by the grantee.
In the output from SHOW FULL COLUMNS, the privileges are all in one column and in lowercase, for
example, select,insert,update,references. In COLUMN_PRIVILEGES, there is one privilege per
row, in uppercase.
• IS_GRANTABLE
YES if the user has the GRANT OPTION privilege, NO otherwise. The output does not list GRANT OPTION
as a separate row with PRIVILEGE_TYPE='GRANT OPTION'.
Notes
• COLUMN_PRIVILEGES is a nonstandard INFORMATION_SCHEMA table.
The following statements are not equivalent:
SELECT ... FROM INFORMATION_SCHEMA.COLUMN_PRIVILEGES
SHOW GRANTS ...

### 21.3.7 The INFORMATION_SCHEMA ENGINES Table

The ENGINES table provides information about storage engines. This is particularly useful for checking
whether a storage engine is supported, or to see what the default engine is.
The ENGINES table has these columns:
• ENGINE
The name of the storage engine.
• SUPPORT
The server's level of support for the storage engine, as shown in the following table.
Value
Meaning
YES
The engine is supported and is active
DEFAULT
Like YES, plus this is the default engine
NO
The engine is not supported
DISABLED
The engine is supported but has been disabled
A value of NO means that the server was compiled without support for the engine, so it cannot be
enabled at runtime.

A value of DISABLED occurs either because the server was started with an option that disables the
engine, or because not all options required to enable it were given. In the latter case, the error log should
contain a reason indicating why the option is disabled. See Section 5.4.2, “The Error Log”.
You might also see DISABLED for a storage engine if the server was compiled to support it, but was
started with a --skip-engine_name option. For the NDB storage engine, DISABLED means the server
was compiled with support for NDB Cluster, but was not started with the --ndbcluster option.
All MySQL servers support MyISAM tables. It is not possible to disable MyISAM.
• COMMENT
A brief description of the storage engine.
• TRANSACTIONS
Whether the storage engine supports transactions.
• XA
Whether the storage engine supports XA transactions.
• SAVEPOINTS
Whether the storage engine supports savepoints.
Notes
• ENGINES is a nonstandard INFORMATION_SCHEMA table.
Storage engine information is also available from the SHOW ENGINES statement. See Section 13.7.5.17,
“SHOW ENGINES Statement”. The following statements are equivalent:
SELECT * FROM INFORMATION_SCHEMA.ENGINES
SHOW ENGINES

### 21.3.8 The INFORMATION_SCHEMA EVENTS Table

The EVENTS table provides information about Event Manager events, which are discussed in Section 20.4,
“Using the Event Scheduler”.
The EVENTS table has these columns:
• EVENT_CATALOG
The name of the catalog to which the event belongs. This value is always def.
• EVENT_SCHEMA
The name of the schema (database) to which the event belongs.
• EVENT_NAME
The name of the event.
• DEFINER

The account named in the DEFINER clause (often the user who created the event), in
'user_name'@'host_name' format.
• TIME_ZONE
The event time zone, which is the time zone used for scheduling the event and that is in effect within the
event as it executes. The default value is SYSTEM.
• EVENT_BODY
The language used for the statements in the event's DO clause. The value is always SQL.
• EVENT_DEFINITION
The text of the SQL statement making up the event's DO clause; in other words, the statement executed
by this event.
• EVENT_TYPE
The event repetition type, either ONE TIME (transient) or RECURRING (repeating).
• EXECUTE_AT
For a one-time event, this is the DATETIME value specified in the AT clause of the CREATE EVENT
statement used to create the event, or of the last ALTER EVENT statement that modified the event. The
value shown in this column reflects the addition or subtraction of any INTERVAL value included in the
event's AT clause. For example, if an event is created using ON SCHEDULE AT CURRENT_TIMESTAMP
+ '1:6' DAY_HOUR, and the event was created at 2018-02-09 14:05:30, the value shown in this
column would be '2018-02-10 20:05:30'. If the event's timing is determined by an EVERY clause
instead of an AT clause (that is, if the event is recurring), the value of this column is NULL.
• INTERVAL_VALUE
For a recurring event, the number of intervals to wait between event executions. For a transient event,
the value is always NULL.
• INTERVAL_FIELD
The time units used for the interval which a recurring event waits before repeating. For a transient event,
the value is always NULL.
• SQL_MODE
The SQL mode in effect when the event was created or altered, and under which the event executes.
For the permitted values, see Section 5.1.10, “Server SQL Modes”.
• STARTS
The start date and time for a recurring event. This is displayed as a DATETIME value, and is NULL if
no start date and time are defined for the event. For a transient event, this column is always NULL. For
a recurring event whose definition includes a STARTS clause, this column contains the corresponding
DATETIME value. As with the EXECUTE_AT column, this value resolves any expressions used. If there is
no STARTS clause affecting the timing of the event, this column is NULL

• ENDS
For a recurring event whose definition includes a ENDS clause, this column contains the corresponding
DATETIME value. As with the EXECUTE_AT column, this value resolves any expressions used. If there is
no ENDS clause affecting the timing of the event, this column is NULL.
• STATUS
The event status. One of ENABLED, DISABLED, or SLAVESIDE_DISABLED. SLAVESIDE_DISABLED
indicates that the creation of the event occurred on another MySQL server acting as a replication source
and replicated to the current MySQL server which is acting as a replica, but the event is not presently
being executed on the replica. For more information, see Section 17.4.1.16, “Replication of Invoked
Features”. information.
• ON_COMPLETION
One of the two values PRESERVE or NOT PRESERVE.
• CREATED
The date and time when the event was created. This is a TIMESTAMP value.
• LAST_ALTERED
The date and time when the event was last modified. This is a TIMESTAMP value. If the event has not
been modified since its creation, this value is the same as the CREATED value.
• LAST_EXECUTED
The date and time when the event last executed. This is a DATETIME value. If the event has never
executed, this column is NULL.
LAST_EXECUTED indicates when the event started. As a result, the ENDS column is never less than
LAST_EXECUTED.
• EVENT_COMMENT
The text of the comment, if the event has one. If not, this value is empty.
• ORIGINATOR
The server ID of the MySQL server on which the event was created; used in replication. This value may
be updated by ALTER EVENT to the server ID of the server on which that statement occurs, if executed
on a replication source. The default value is 0.
• CHARACTER_SET_CLIENT
The session value of the character_set_client system variable when the event was created.
• COLLATION_CONNECTION
The session value of the collation_connection system variable when the event was created.
• DATABASE_COLLATION
The collation of the database with which the event is associated.

Notes
• EVENTS is a nonstandard INFORMATION_SCHEMA table.
• Times in the EVENTS table are displayed using the event time zone, the current session time zone, or
UTC, as described in Section 20.4.4, “Event Metadata”.
• For more information about SLAVESIDE_DISABLED and the ORIGINATOR column, see
Section 17.4.1.16, “Replication of Invoked Features”.
Example
Suppose that the user 'jon'@'ghidora' creates an event named e_daily, and then modifies it a few
minutes later using an ALTER EVENT statement, as shown here:
DELIMITER |
CREATE EVENT e_daily
    ON SCHEDULE
      EVERY 1 DAY
    COMMENT 'Saves total number of sessions then clears the table each day'
    DO
      BEGIN
        INSERT INTO site_activity.totals (time, total)
          SELECT CURRENT_TIMESTAMP, COUNT(*)
            FROM site_activity.sessions;
        DELETE FROM site_activity.sessions;
      END |
DELIMITER ;
ALTER EVENT e_daily
    ENABLE;
(Note that comments can span multiple lines.)
This user can then run the following SELECT statement, and obtain the output shown:
mysql> SELECT * FROM INFORMATION_SCHEMA.EVENTS
       WHERE EVENT_NAME = 'e_daily'
       AND EVENT_SCHEMA = 'myschema'\G
*************************** 1. row ***************************
       EVENT_CATALOG: def
        EVENT_SCHEMA: myschema
          EVENT_NAME: e_daily
             DEFINER: jon@ghidora
           TIME_ZONE: SYSTEM
          EVENT_BODY: SQL
    EVENT_DEFINITION: BEGIN
        INSERT INTO site_activity.totals (time, total)
          SELECT CURRENT_TIMESTAMP, COUNT(*)
            FROM site_activity.sessions;
        DELETE FROM site_activity.sessions;
      END
          EVENT_TYPE: RECURRING
          EXECUTE_AT: NULL
      INTERVAL_VALUE: 1
      INTERVAL_FIELD: DAY
            SQL_MODE: NO_ENGINE_SUBSTITUTION
              STARTS: 2018-08-08 11:06:34
                ENDS: NULL
              STATUS: ENABLED
       ON_COMPLETION: NOT PRESERVE
             CREATED: 2018-08-08 11:06:34

LAST_ALTERED: 2018-08-08 11:06:34
       LAST_EXECUTED: 2018-08-08 16:06:34
       EVENT_COMMENT: Saves total number of sessions then clears the
                      table each day
          ORIGINATOR: 1
CHARACTER_SET_CLIENT: utf8
COLLATION_CONNECTION: utf8_general_ci
  DATABASE_COLLATION: latin1_swedish_ci
Event information is also available from the SHOW EVENTS statement. See Section 13.7.5.19, “SHOW
EVENTS Statement”. The following statements are equivalent:
SELECT
    EVENT_SCHEMA, EVENT_NAME, DEFINER, TIME_ZONE, EVENT_TYPE, EXECUTE_AT,
    INTERVAL_VALUE, INTERVAL_FIELD, STARTS, ENDS, STATUS, ORIGINATOR,
    CHARACTER_SET_CLIENT, COLLATION_CONNECTION, DATABASE_COLLATION
  FROM INFORMATION_SCHEMA.EVENTS
  WHERE table_schema = 'db_name'
  [AND column_name LIKE 'wild']
SHOW EVENTS
  [FROM db_name]
  [LIKE 'wild']
21.3.9 The INFORMATION_SCHEMA GLOBAL_STATUS and
SESSION_STATUS Tables
The GLOBAL_STATUS and SESSION_STATUS tables provide information about server status variables.
Their contents correspond to the information produced by the SHOW GLOBAL STATUS and SHOW
SESSION STATUS statements (see Section 13.7.5.36, “SHOW STATUS Statement”).
Notes
• The VARIABLE_VALUE column for each of these tables is defined as VARCHAR(1024).
21.3.10 The INFORMATION_SCHEMA GLOBAL_VARIABLES and
SESSION_VARIABLES Tables
The GLOBAL_VARIABLES and SESSION_VARIABLES tables provide information about server status
variables. Their contents correspond to the information produced by the SHOW GLOBAL VARIABLES and
SHOW SESSION VARIABLES statements (see Section 13.7.5.40, “SHOW VARIABLES Statement”).
Notes
• The VARIABLE_VALUE column for each of these tables is defined as VARCHAR(1024). For variables
with very long values that are not completely displayed, use SELECT as a workaround. For example:
SELECT @@GLOBAL.innodb_data_file_path;

### 21.3.11 The INFORMATION_SCHEMA KEY_COLUMN_USAGE Table

The KEY_COLUMN_USAGE table describes which key columns have constraints.
The KEY_COLUMN_USAGE table has these columns:
• CONSTRAINT_CATALOG
The name of the catalog to which the constraint belongs. This value is always def.

• CONSTRAINT_SCHEMA
The name of the schema (database) to which the constraint belongs.
• CONSTRAINT_NAME
The name of the constraint.
• TABLE_CATALOG
The name of the catalog to which the table belongs. This value is always def.
• TABLE_SCHEMA
The name of the schema (database) to which the table belongs.
• TABLE_NAME
The name of the table that has the constraint.
• COLUMN_NAME
The name of the column that has the constraint.
If the constraint is a foreign key, then this is the column of the foreign key, not the column that the foreign
key references.
• ORDINAL_POSITION
The column's position within the constraint, not the column's position within the table. Column positions
are numbered beginning with 1.
• POSITION_IN_UNIQUE_CONSTRAINT
NULL for unique and primary-key constraints. For foreign-key constraints, this column is the ordinal
position in key of the table that is being referenced.
• REFERENCED_TABLE_SCHEMA
The name of the schema (database) referenced by the constraint.
• REFERENCED_TABLE_NAME
The name of the table referenced by the constraint.
• REFERENCED_COLUMN_NAME
The name of the column referenced by the constraint.
Suppose that there are two tables name t1 and t3 that have the following definitions:
CREATE TABLE t1
(
    s1 INT,
    s2 INT,
    s3 INT,
    PRIMARY KEY(s3)
) ENGINE=InnoDB;
CREATE TABLE t3
(

s1 INT,
    s2 INT,
    s3 INT,
    KEY(s1),
    CONSTRAINT CO FOREIGN KEY (s2) REFERENCES t1(s3)
) ENGINE=InnoDB;
For those two tables, the KEY_COLUMN_USAGE table has two rows:
• One row with CONSTRAINT_NAME = 'PRIMARY', TABLE_NAME = 't1', COLUMN_NAME = 's3',
ORDINAL_POSITION = 1, POSITION_IN_UNIQUE_CONSTRAINT = NULL.
• One row with CONSTRAINT_NAME = 'CO', TABLE_NAME = 't3', COLUMN_NAME = 's2',
ORDINAL_POSITION = 1, POSITION_IN_UNIQUE_CONSTRAINT = 1.

### 21.3.12 The INFORMATION_SCHEMA OPTIMIZER_TRACE Table

The OPTIMIZER_TRACE table provides information produced by the optimizer tracing capability for traced
statements. To enable tracking, use the optimizer_trace system variable. For details, see MySQL
Internals: Tracing the Optimizer.
The OPTIMIZER_TRACE table has these columns:
• QUERY
The text of the traced statement.
• TRACE
The trace, in JSON format.
• MISSING_BYTES_BEYOND_MAX_MEM_SIZE
Each remembered trace is a string that is extended as optimization progresses and appends data to it.
The optimizer_trace_max_mem_size variable sets a limit on the total amount of memory used by
all currently remembered traces. If this limit is reached, the current trace is not extended (and thus is
incomplete), and the MISSING_BYTES_BEYOND_MAX_MEM_SIZE column shows the number of bytes
missing from the trace.
• INSUFFICIENT_PRIVILEGES
If a traced query uses views or stored routines that have SQL SECURITY with a value of DEFINER, it
may be that a user other than the definer is denied from seeing the trace of the query. In that case, the
trace is shown as empty and INSUFFICIENT_PRIVILEGES has a value of 1. Otherwise, the value is 0.

### 21.3.13 The INFORMATION_SCHEMA PARAMETERS Table

The PARAMETERS table provides information about parameters for stored routines (stored procedures and
stored functions), and about return values for stored functions. The PARAMETERS table does not include
built-in (native) functions or loadable functions. Parameter information is similar to the contents of the
param_list column in the mysql.proc table.
The PARAMETERS table has these columns:
• SPECIFIC_CATALOG
The name of the catalog to which the routine containing the parameter belongs. This value is always
def.

• SPECIFIC_SCHEMA
The name of the schema (database) to which the routine containing the parameter belongs.
• SPECIFIC_NAME
The name of the routine containing the parameter.
• ORDINAL_POSITION
For successive parameters of a stored procedure or function, the ORDINAL_POSITION values are 1,
2, 3, and so forth. For a stored function, there is also a row that applies to the function return value (as
described by the RETURNS clause). The return value is not a true parameter, so the row that describes it
has these unique characteristics:
• The ORDINAL_POSITION value is 0.
• The PARAMETER_NAME and PARAMETER_MODE values are NULL because the return value has no
name and the mode does not apply.
• PARAMETER_MODE
The mode of the parameter. This value is one of IN, OUT, or INOUT. For a stored function return value,
this value is NULL.
• PARAMETER_NAME
The name of the parameter. For a stored function return value, this value is NULL.
• DATA_TYPE
The parameter data type.
The DATA_TYPE value is the type name only with no other information. The DTD_IDENTIFIER value
contains the type name and possibly other information such as the precision or length.
• CHARACTER_MAXIMUM_LENGTH
For string parameters, the maximum length in characters.
• CHARACTER_OCTET_LENGTH
For string parameters, the maximum length in bytes.
• NUMERIC_PRECISION
For numeric parameters, the numeric precision.
• NUMERIC_SCALE
For numeric parameters, the numeric scale.
• DATETIME_PRECISION
For temporal parameters, the fractional seconds precision.
• CHARACTER_SET_NAME
For character string parameters, the character set name.

• COLLATION_NAME
For character string parameters, the collation name.
• DTD_IDENTIFIER
The parameter data type.
The DATA_TYPE value is the type name only with no other information. The DTD_IDENTIFIER value
contains the type name and possibly other information such as the precision or length.
• ROUTINE_TYPE
PROCEDURE for stored procedures, FUNCTION for stored functions.

### 21.3.14 The INFORMATION_SCHEMA PARTITIONS Table

The PARTITIONS table provides information about table partitions. Each row in this table corresponds to
an individual partition or subpartition of a partitioned table. For more information about partitioning tables,
see Chapter 19, Partitioning.
The PARTITIONS table has these columns:
• TABLE_CATALOG
The name of the catalog to which the table belongs. This value is always def.
• TABLE_SCHEMA
The name of the database to which the table belongs.
• TABLE_NAME
The name of the table containing the partition.
• PARTITION_NAME
The name of the partition.
• SUBPARTITION_NAME
If the PARTITIONS table row represents a subpartition, the name of subpartition; otherwise NULL.
• PARTITION_ORDINAL_POSITION
All partitions are indexed in the same order as they are defined, with 1 being the number assigned to the
first partition. The indexing can change as partitions are added, dropped, and reorganized; the number
shown is this column reflects the current order, taking into account any indexing changes.
• SUBPARTITION_ORDINAL_POSITION
Subpartitions within a given partition are also indexed and reindexed in the same manner as partitions
are indexed within a table.
• PARTITION_METHOD
One of the values RANGE, LIST, HASH, LINEAR HASH, KEY, or LINEAR KEY; that is, one of the
available partitioning types as discussed in Section 19.2, “Partitioning Types”.

• SUBPARTITION_METHOD
One of the values HASH, LINEAR HASH, KEY, or LINEAR KEY; that is, one of the available
subpartitioning types as discussed in Section 19.2.6, “Subpartitioning”.
• PARTITION_EXPRESSION
The expression for the partitioning function used in the CREATE TABLE or ALTER TABLE statement that
created the table's current partitioning scheme.
For example, consider a partitioned table created in the test database using this statement:
CREATE TABLE tp (
    c1 INT,
    c2 INT,
    c3 VARCHAR(25)
)
PARTITION BY HASH(c1 + c2)
PARTITIONS 4;
The PARTITION_EXPRESSION column in a PARTITIONS table row for a partition from this table
displays c1 + c2, as shown here:
mysql> SELECT DISTINCT PARTITION_EXPRESSION
       FROM INFORMATION_SCHEMA.PARTITIONS
       WHERE TABLE_NAME='tp' AND TABLE_SCHEMA='test';
+----------------------+
| PARTITION_EXPRESSION |
+----------------------+
| c1 + c2              |
+----------------------+
For an NDB table that is not explicitly partitioned, this column is empty. For tables using other storage
engines and which are not partitioned, this column is NULL.
• SUBPARTITION_EXPRESSION
This works in the same fashion for the subpartitioning expression that defines the subpartitioning for
a table as PARTITION_EXPRESSION does for the partitioning expression used to define a table's
partitioning.
If the table has no subpartitions, this column is NULL.
• PARTITION_DESCRIPTION
This column is used for RANGE and LIST partitions. For a RANGE partition, it contains the value set in
the partition's VALUES LESS THAN clause, which can be either an integer or MAXVALUE. For a LIST
partition, this column contains the values defined in the partition's VALUES IN clause, which is a list of
comma-separated integer values.
For partitions whose PARTITION_METHOD is other than RANGE or LIST, this column is always NULL.
• TABLE_ROWS
The number of table rows in the partition.
For partitioned InnoDB tables, the row count given in the TABLE_ROWS column is only an estimated
value used in SQL optimization, and may not always be exact.
For NDB tables, you can also obtain this information using the ndb_desc utility.

• AVG_ROW_LENGTH
The average length of the rows stored in this partition or subpartition, in bytes. This is the same as
DATA_LENGTH divided by TABLE_ROWS.
For NDB tables, you can also obtain this information using the ndb_desc utility.
• DATA_LENGTH
The total length of all rows stored in this partition or subpartition, in bytes; that is, the total number of
bytes stored in the partition or subpartition.
For NDB tables, you can also obtain this information using the ndb_desc utility.
• MAX_DATA_LENGTH
The maximum number of bytes that can be stored in this partition or subpartition.
For NDB tables, you can also obtain this information using the ndb_desc utility.
• INDEX_LENGTH
The length of the index file for this partition or subpartition, in bytes.
For partitions of NDB tables, whether the tables use implicit or explicit partitioning, the INDEX_LENGTH
column value is always 0. However, you can obtain equivalent information using the ndb_desc utility.
• DATA_FREE
The number of bytes allocated to the partition or subpartition but not used.
For NDB tables, you can also obtain this information using the ndb_desc utility.
• CREATE_TIME
The time that the partition or subpartition was created.
Prior to MySQL 5.6.25, for partitioned InnoDB tables, this column was always NULL. The correct
creation time is shown in MySQL 5.6.25 and later. (Bug #17299181, Bug #69990)
• UPDATE_TIME
The time that the partition or subpartition was last modified.
For partitioned InnoDB tables, the value is always NULL.
• CHECK_TIME
The last time that the table to which this partition or subpartition belongs was checked.
For partitioned InnoDB tables, this column is always NULL.
• CHECKSUM
The checksum value, if any; otherwise NULL.
• PARTITION_COMMENT
The text of the comment, if the partition has one. If not, this value is empty.

The maximum length for a partition comment is defined as 1024 characters, and the display width of the
PARTITION_COMMENT column is also 1024, characters to match this limit.
• NODEGROUP
This is the nodegroup to which the partition belongs. For NDB Cluster tables, this is always default.
For partitioned tables using storage engines other than NDB, the value is also default. Otherwise, this
column is empty.
• TABLESPACE_NAME
The name of the tablespace to which the partition belongs. The value is always DEFAULT, unless the
table uses the NDB storage engine (see the Notes at the end of this section).
Notes
• PARTITIONS is a nonstandard INFORMATION_SCHEMA table.
• A table using any storage engine other than NDB and which is not partitioned has one row in
the PARTITIONS table. However, the values of the PARTITION_NAME, SUBPARTITION_NAME,
PARTITION_ORDINAL_POSITION, SUBPARTITION_ORDINAL_POSITION, PARTITION_METHOD,
SUBPARTITION_METHOD, PARTITION_EXPRESSION, SUBPARTITION_EXPRESSION, and
PARTITION_DESCRIPTION columns are all NULL. Also, the PARTITION_COMMENT column in this case
is blank.
• An NDB table which is not explicitly partitioned has one row in the PARTITIONS table for each data node
in the NDB cluster. For each such row:
• The SUBPARTITION_NAME, SUBPARTITION_ORDINAL_POSITION, SUBPARTITION_METHOD,'
SUBPARTITION_EXPRESSION, CREATE_TIME, UPDATE_TIME, CHECK_TIME, CHECKSUM, and
TABLESPACE_NAME columns are all NULL.
• The PARTITION_METHOD is always KEY.
• The NODEGROUP column is default.
• The PARTITION_EXPRESSION and PARTITION_COMMENT columns are empty.

### 21.3.15 The INFORMATION_SCHEMA PLUGINS Table

The PLUGINS table provides information about server plugins.
The PLUGINS table has these columns:
• PLUGIN_NAME
The name used to refer to the plugin in statements such as INSTALL PLUGIN and UNINSTALL
PLUGIN.
• PLUGIN_VERSION
The version from the plugin's general type descriptor.
• PLUGIN_STATUS
The plugin status, one of ACTIVE, INACTIVE, DISABLED, or DELETED.
• PLUGIN_TYPE

The type of plugin, such as STORAGE ENGINE, INFORMATION_SCHEMA, or AUTHENTICATION.
• PLUGIN_TYPE_VERSION
The version from the plugin's type-specific descriptor.
• PLUGIN_LIBRARY
The name of the plugin shared library file. This is the name used to refer to the plugin file in statements
such as INSTALL PLUGIN and UNINSTALL PLUGIN. This file is located in the directory named by
the plugin_dir system variable. If the library name is NULL, the plugin is compiled in and cannot be
uninstalled with UNINSTALL PLUGIN.
• PLUGIN_LIBRARY_VERSION
The plugin API interface version.
• PLUGIN_AUTHOR
The plugin author.
• PLUGIN_DESCRIPTION
A short description of the plugin.
• PLUGIN_LICENSE
How the plugin is licensed (for example, GPL).
• LOAD_OPTION
How the plugin was loaded. The value is OFF, ON, FORCE, or FORCE_PLUS_PERMANENT. See
Section 5.5.1, “Installing and Uninstalling Plugins”.
Notes
• PLUGINS is a nonstandard INFORMATION_SCHEMA table.
• For plugins installed with INSTALL PLUGIN, the PLUGIN_NAME and PLUGIN_LIBRARY values are also
registered in the mysql.plugin table.
• For information about plugin data structures that form the basis of the information in the PLUGINS table,
see The MySQL Plugin API.
Plugin information is also available from the SHOW PLUGINS statement. See Section 13.7.5.26, “SHOW
PLUGINS Statement”. These statements are equivalent:
SELECT
  PLUGIN_NAME, PLUGIN_STATUS, PLUGIN_TYPE,
  PLUGIN_LIBRARY, PLUGIN_LICENSE
FROM INFORMATION_SCHEMA.PLUGINS;
SHOW PLUGINS;

### 21.3.16 The INFORMATION_SCHEMA PROCESSLIST Table

The MySQL process list indicates the operations currently being performed by the set of threads executing
within the server. The PROCESSLIST table is one source of process information. For a comparison of this
table with other sources, see Sources of Process Information.

The PROCESSLIST table has these columns:
• ID
The connection identifier. This is the same value displayed in the Id column of the SHOW PROCESSLIST
statement, displayed in the PROCESSLIST_ID column of the Performance Schema threads table, and
returned by the CONNECTION_ID() function within the thread.
• USER
The MySQL user who issued the statement. A value of system user refers to a nonclient thread
spawned by the server to handle tasks internally, for example, a delayed-row handler thread or an I/O
or SQL thread used on replica hosts. For system user, there is no host specified in the Host column.
unauthenticated user refers to a thread that has become associated with a client connection but for
which authentication of the client user has not yet occurred. event_scheduler refers to the thread that
monitors scheduled events (see Section 20.4, “Using the Event Scheduler”).
• HOST
The host name of the client issuing the statement (except for system user, for which there is no host).
The host name for TCP/IP connections is reported in host_name:client_port format to make it
easier to determine which client is doing what.
• DB
The default database for the thread, or NULL if none has been selected.
• COMMAND
The type of command the thread is executing on behalf of the client, or Sleep if the session is idle. For
descriptions of thread commands, see Section 8.14, “Examining Server Thread (Process) Information”.
The value of this column corresponds to the COM_xxx commands of the client/server protocol and
Com_xxx status variables. See Section 5.1.9, “Server Status Variables”.
• TIME
The time in seconds that the thread has been in its current state. For a replica SQL thread, the value
is the number of seconds between the timestamp of the last replicated event and the real time of the
replica host. See Section 17.2.1, “Replication Threads”.
• STATE
An action, event, or state that indicates what the thread is doing. For descriptions of STATE values, see
Section 8.14, “Examining Server Thread (Process) Information”.
Most states correspond to very quick operations. If a thread stays in a given state for many seconds,
there might be a problem that needs to be investigated.
• INFO
The statement the thread is executing, or NULL if it is executing no statement. The statement might be
the one sent to the server, or an innermost statement if the statement executes other statements. For
example, if a CALL statement executes a stored procedure that is executing a SELECT statement, the
INFO value shows the SELECT statement.
Notes
• PROCESSLIST is a nonstandard INFORMATION_SCHEMA table.

• Like the output from the SHOW PROCESSLIST statement, the PROCESSLIST table provides information
about all threads, even those belonging to other users, if you have the PROCESS privilege. Otherwise
(without the PROCESS privilege), nonanonymous users have access to information about their own
threads but not threads for other users, and anonymous users have no access to thread information.
• If an SQL statement refers to the PROCESSLIST table, MySQL populates the entire table once, when
statement execution begins, so there is read consistency during the statement. There is no read
consistency for a multi-statement transaction.
The following statements are equivalent:
SELECT * FROM INFORMATION_SCHEMA.PROCESSLIST
SHOW FULL PROCESSLIST

### 21.3.17 The INFORMATION_SCHEMA PROFILING Table

The PROFILING table provides statement profiling information. Its contents correspond to the information
produced by the SHOW PROFILE and SHOW PROFILES statements (see Section 13.7.5.31, “SHOW
PROFILE Statement”). The table is empty unless the profiling session variable is set to 1.
The PROFILING table has these columns:
• QUERY_ID
A numeric statement identifier.
• SEQ
A sequence number indicating the display order for rows with the same QUERY_ID value.
• STATE
The profiling state to which the row measurements apply.
• DURATION
How long statement execution remained in the given state, in seconds.
• CPU_USER, CPU_SYSTEM
User and system CPU use, in seconds.
• CONTEXT_VOLUNTARY, CONTEXT_INVOLUNTARY
How many voluntary and involuntary context switches occurred.
• BLOCK_OPS_IN, BLOCK_OPS_OUT
The number of block input and output operations.
• MESSAGES_SENT, MESSAGES_RECEIVED
The number of communication messages sent and received.
• PAGE_FAULTS_MAJOR, PAGE_FAULTS_MINOR
The number of major and minor page faults.
• SWAPS

How many swaps occurred.
• SOURCE_FUNCTION, SOURCE_FILE, and SOURCE_LINE
Information indicating where in the source code the profiled state executes.
Notes
• PROFILING is a nonstandard INFORMATION_SCHEMA table.
Profiling information is also available from the SHOW PROFILE and SHOW PROFILES statements. See
Section 13.7.5.31, “SHOW PROFILE Statement”. For example, the following queries are equivalent:
SHOW PROFILE FOR QUERY 2;
SELECT STATE, FORMAT(DURATION, 6) AS DURATION
FROM INFORMATION_SCHEMA.PROFILING
WHERE QUERY_ID = 2 ORDER BY SEQ;

### 21.3.18 The INFORMATION_SCHEMA REFERENTIAL_CONSTRAINTS Table

The REFERENTIAL_CONSTRAINTS table provides information about foreign keys.
The REFERENTIAL_CONSTRAINTS table has these columns:
• CONSTRAINT_CATALOG
The name of the catalog to which the constraint belongs. This value is always def.
• CONSTRAINT_SCHEMA
The name of the schema (database) to which the constraint belongs.
• CONSTRAINT_NAME
The name of the constraint.
• UNIQUE_CONSTRAINT_CATALOG
The name of the catalog containing the unique constraint that the constraint references. This value is
always def.
• UNIQUE_CONSTRAINT_SCHEMA
The name of the schema (database) containing the unique constraint that the constraint references.
• UNIQUE_CONSTRAINT_NAME
The name of the unique constraint that the constraint references.
• MATCH_OPTION
The value of the constraint MATCH attribute. The only valid value at this time is NONE.
• UPDATE_RULE
The value of the constraint ON UPDATE attribute. The possible values are CASCADE, SET NULL, SET
DEFAULT, RESTRICT, NO ACTION.
• DELETE_RULE

The value of the constraint ON DELETE attribute. The possible values are CASCADE, SET NULL, SET
DEFAULT, RESTRICT, NO ACTION.
• TABLE_NAME
The name of the table. This value is the same as in the TABLE_CONSTRAINTS table.
• REFERENCED_TABLE_NAME
The name of the table referenced by the constraint.

### 21.3.19 The INFORMATION_SCHEMA ROUTINES Table

The ROUTINES table provides information about stored routines (stored procedures and stored functions).
The ROUTINES table does not include built-in (native) functions or loadable functions.
The column named “mysql.proc Name” indicates the mysql.proc table column that corresponds to the
INFORMATION_SCHEMA ROUTINES table column, if any.
The ROUTINES table has these columns:
• SPECIFIC_NAME
The name of the routine.
• ROUTINE_CATALOG
The name of the catalog to which the routine belongs. This value is always def.
• ROUTINE_SCHEMA
The name of the schema (database) to which the routine belongs.
• ROUTINE_NAME
The name of the routine.
• ROUTINE_TYPE
PROCEDURE for stored procedures, FUNCTION for stored functions.
• DATA_TYPE
If the routine is a stored function, the return value data type. If the routine is a stored procedure, this
value is empty.
The DATA_TYPE value is the type name only with no other information. The DTD_IDENTIFIER value
contains the type name and possibly other information such as the precision or length.
• CHARACTER_MAXIMUM_LENGTH
For stored function string return values, the maximum length in characters. If the routine is a stored
procedure, this value is NULL.
• CHARACTER_OCTET_LENGTH
For stored function string return values, the maximum length in bytes. If the routine is a stored
procedure, this value is NULL.

• NUMERIC_PRECISION
For stored function numeric return values, the numeric precision. If the routine is a stored procedure, this
value is NULL.
• NUMERIC_SCALE
For stored function numeric return values, the numeric scale. If the routine is a stored procedure, this
value is NULL.
• DATETIME_PRECISION
For stored function temporal return values, the fractional seconds precision. If the routine is a stored
procedure, this value is NULL.
• CHARACTER_SET_NAME
For stored function character string return values, the character set name. If the routine is a stored
procedure, this value is NULL.
• COLLATION_NAME
For stored function character string return values, the collation name. If the routine is a stored procedure,
this value is NULL.
• DTD_IDENTIFIER
If the routine is a stored function, the return value data type. If the routine is a stored procedure, this
value is empty.
The DATA_TYPE value is the type name only with no other information. The DTD_IDENTIFIER value
contains the type name and possibly other information such as the precision or length.
• ROUTINE_BODY
The language used for the routine definition. This value is always SQL.
• ROUTINE_DEFINITION
The text of the SQL statement executed by the routine.
• EXTERNAL_NAME
This value is always NULL.
• EXTERNAL_LANGUAGE
The language of the stored routine. MySQL calculates EXTERNAL_LANGUAGE thus:
• If mysql.proc.language='SQL', EXTERNAL_LANGUAGE is NULL
• Otherwise, EXTERNAL_LANGUAGE is what is in mysql.proc.language. However, we do not have
external languages yet, so it is always NULL.
• PARAMETER_STYLE
This value is always SQL.
• IS_DETERMINISTIC

YES or NO, depending on whether the routine is defined with the DETERMINISTIC characteristic.
• SQL_DATA_ACCESS
The data access characteristic for the routine. The value is one of CONTAINS SQL, NO SQL, READS
SQL DATA, or MODIFIES SQL DATA.
• SQL_PATH
This value is always NULL.
• SECURITY_TYPE
The routine SQL SECURITY characteristic. The value is one of DEFINER or INVOKER.
• CREATED
The date and time when the routine was created. This is a TIMESTAMP value.
• LAST_ALTERED
The date and time when the routine was last modified. This is a TIMESTAMP value. If the routine has not
been modified since its creation, this value is the same as the CREATED value.
• SQL_MODE
The SQL mode in effect when the routine was created or altered, and under which the routine executes.
For the permitted values, see Section 5.1.10, “Server SQL Modes”.
• ROUTINE_COMMENT
The text of the comment, if the routine has one. If not, this value is empty.
• DEFINER
The account named in the DEFINER clause (often the user who created the routine), in
'user_name'@'host_name' format.
• CHARACTER_SET_CLIENT
The session value of the character_set_client system variable when the routine was created.
• COLLATION_CONNECTION
The session value of the collation_connection system variable when the routine was created.
• DATABASE_COLLATION
The collation of the database with which the routine is associated.
Notes
• To see information about a routine, you must be the user named in the routine DEFINER clause or have
SELECT access to the mysql.proc table. If you do not have privileges for the routine itself, the value
displayed for the ROUTINE_DEFINITION column is NULL.
• Information about stored function return values is also available in the PARAMETERS table. The return
value row for a stored function can be identified as the row that has an ORDINAL_POSITION value of 0.

### 21.3.20 The INFORMATION_SCHEMA SCHEMATA Table

A schema is a database, so the SCHEMATA table provides information about databases.
The SCHEMATA table has these columns:
• CATALOG_NAME
The name of the catalog to which the schema belongs. This value is always def.
• SCHEMA_NAME
The name of the schema.
• DEFAULT_CHARACTER_SET_NAME
The schema default character set.
• DEFAULT_COLLATION_NAME
The schema default collation.
• SQL_PATH
This value is always NULL.
Schema names are also available from the SHOW DATABASES statement. See Section 13.7.5.15, “SHOW
DATABASES Statement”. The following statements are equivalent:
SELECT SCHEMA_NAME AS `Database`
  FROM INFORMATION_SCHEMA.SCHEMATA
  [WHERE SCHEMA_NAME LIKE 'wild']
SHOW DATABASES
  [LIKE 'wild']
You see only those databases for which you have some kind of privilege, unless you have the global SHOW
DATABASES privilege.
Caution
Because a global privilege is considered a privilege for all databases, any global
privilege enables a user to see all database names with SHOW DATABASES or by
examining the INFORMATION_SCHEMA SCHEMATA table.

### 21.3.21 The INFORMATION_SCHEMA SCHEMA_PRIVILEGES Table

The SCHEMA_PRIVILEGES table provides information about schema (database) privileges. It takes its
values from the mysql.db system table.
The SCHEMA_PRIVILEGES table has these columns:
• GRANTEE
The name of the account to which the privilege is granted, in 'user_name'@'host_name' format.
• TABLE_CATALOG
The name of the catalog to which the schema belongs. This value is always def.
• TABLE_SCHEMA

The name of the schema.
• PRIVILEGE_TYPE
The privilege granted. The value can be any privilege that can be granted at the schema level; see
Section 13.7.1.4, “GRANT Statement”. Each row lists a single privilege, so there is one row per schema
privilege held by the grantee.
• IS_GRANTABLE
YES if the user has the GRANT OPTION privilege, NO otherwise. The output does not list GRANT OPTION
as a separate row with PRIVILEGE_TYPE='GRANT OPTION'.
Notes
• SCHEMA_PRIVILEGES is a nonstandard INFORMATION_SCHEMA table.
The following statements are not equivalent:
SELECT ... FROM INFORMATION_SCHEMA.SCHEMA_PRIVILEGES
SHOW GRANTS ...

### 21.3.22 The INFORMATION_SCHEMA STATISTICS Table

The STATISTICS table provides information about table indexes.
The STATISTICS table has these columns:
• TABLE_CATALOG
The name of the catalog to which the table containing the index belongs. This value is always def.
• TABLE_SCHEMA
The name of the schema (database) to which the table containing the index belongs.
• TABLE_NAME
The name of the table containing the index.
• NON_UNIQUE
0 if the index cannot contain duplicates, 1 if it can.
• INDEX_SCHEMA
The name of the schema (database) to which the index belongs.
• INDEX_NAME
The name of the index. If the index is the primary key, the name is always PRIMARY.
• SEQ_IN_INDEX
The column sequence number in the index, starting with 1.
• COLUMN_NAME
The column name. See also the description for the EXPRESSION column.

• COLLATION
How the column is sorted in the index. This can have values A (ascending), D (descending), or NULL (not
sorted).
• CARDINALITY
An estimate of the number of unique values in the index. To update this number, run ANALYZE TABLE
or (for MyISAM tables) myisamchk -a.
CARDINALITY is counted based on statistics stored as integers, so the value is not necessarily exact
even for small tables. The higher the cardinality, the greater the chance that MySQL uses the index
when doing joins.
• SUB_PART
The index prefix. That is, the number of indexed characters if the column is only partly indexed, NULL if
the entire column is indexed.
Note
Prefix limits are measured in bytes. However, prefix lengths for index
specifications in CREATE TABLE, ALTER TABLE, and CREATE INDEX
statements are interpreted as number of characters for nonbinary string types
(CHAR, VARCHAR, TEXT) and number of bytes for binary string types (BINARY,
VARBINARY, BLOB). Take this into account when specifying a prefix length for a
nonbinary string column that uses a multibyte character set.
For additional information about index prefixes, see Section 8.3.4, “Column Indexes”, and
Section 13.1.13, “CREATE INDEX Statement”.
• PACKED
Indicates how the key is packed. NULL if it is not.
• NULLABLE
Contains YES if the column may contain NULL values and '' if not.
• INDEX_TYPE
The index method used (BTREE, FULLTEXT, HASH, RTREE).
• COMMENT
Information about the index not described in its own column, such as disabled if the index is disabled.
• INDEX_COMMENT
Any comment provided for the index with a COMMENT attribute when the index was created.
Notes
• There is no standard INFORMATION_SCHEMA table for indexes. The MySQL column list is similar to
what SQL Server 2000 returns for sp_statistics, except that QUALIFIER and OWNER are replaced
with CATALOG and SCHEMA, respectively.
Information about table indexes is also available from the SHOW INDEX statement. See Section 13.7.5.23,
“SHOW INDEX Statement”. The following statements are equivalent:

SELECT * FROM INFORMATION_SCHEMA.STATISTICS
  WHERE table_name = 'tbl_name'
  AND table_schema = 'db_name'
SHOW INDEX
  FROM tbl_name
  FROM db_name

### 21.3.23 The INFORMATION_SCHEMA TABLES Table

The TABLES table provides information about tables in databases.
The TABLES table has these columns:
• TABLE_CATALOG
The name of the catalog to which the table belongs. This value is always def.
• TABLE_SCHEMA
The name of the schema (database) to which the table belongs.
• TABLE_NAME
The name of the table.
• TABLE_TYPE
BASE TABLE for a table, VIEW for a view, or SYSTEM VIEW for an INFORMATION_SCHEMA table.
The TABLES table does not list TEMPORARY tables.
• ENGINE
The storage engine for the table. See Chapter 14, The InnoDB Storage Engine, and Chapter 15,
Alternative Storage Engines.
For partitioned tables, ENGINE shows the name of the storage engine used by all partitions.
• VERSION
The version number of the table's .frm file.
• ROW_FORMAT
The row-storage format (Fixed, Dynamic, Compressed, Redundant, Compact). For MyISAM tables,
Dynamic corresponds to what myisamchk -dvv reports as Packed. InnoDB table format is either
Redundant or Compact when using the Antelope file format, or Compressed or Dynamic when
using the Barracuda file format.
• TABLE_ROWS
The number of rows. Some storage engines, such as MyISAM, store the exact count. For other storage
engines, such as InnoDB, this value is an approximation, and may vary from the actual value by as
much as 40% to 50%. In such cases, use SELECT COUNT(*) to obtain an accurate count.
TABLE_ROWS is NULL for INFORMATION_SCHEMA tables.
For InnoDB tables, the row count is only a rough estimate used in SQL optimization. (This is also true if
the InnoDB table is partitioned.)

• AVG_ROW_LENGTH
The average row length.
Refer to the notes at the end of this section for related information.
• DATA_LENGTH
For MyISAM, DATA_LENGTH is the length of the data file, in bytes.
For InnoDB, DATA_LENGTH is the approximate amount of space allocated for the clustered index, in
bytes. Specifically, it is the clustered index size, in pages, multiplied by the InnoDB page size.
Refer to the notes at the end of this section for information regarding other storage engines.
• MAX_DATA_LENGTH
For MyISAM, MAX_DATA_LENGTH is maximum length of the data file. This is the total number of bytes of
data that can be stored in the table, given the data pointer size used.
Unused for InnoDB.
Refer to the notes at the end of this section for information regarding other storage engines.
• INDEX_LENGTH
For MyISAM, INDEX_LENGTH is the length of the index file, in bytes.
For InnoDB, INDEX_LENGTH is the approximate amount of space allocated for non-clustered indexes,
in bytes. Specifically, it is the sum of non-clustered index sizes, in pages, multiplied by the InnoDB page
size.
Refer to the notes at the end of this section for information regarding other storage engines.
• DATA_FREE
The number of allocated but unused bytes.
InnoDB tables report the free space of the tablespace to which the table belongs. For a table located
in the shared tablespace, this is the free space of the shared tablespace. If you are using multiple
tablespaces and the table has its own tablespace, the free space is for only that table. Free space
means the number of bytes in completely free extents minus a safety margin. Even if free space displays
as 0, it may be possible to insert rows as long as new extents need not be allocated.
For NDB Cluster, DATA_FREE shows the space allocated on disk for, but not used by, a Disk Data table
or fragment on disk. (In-memory data resource usage is reported by the DATA_LENGTH column.)
For partitioned tables, this value is only an estimate and may not be absolutely correct. A more accurate
method of obtaining this information in such cases is to query the INFORMATION_SCHEMA PARTITIONS
table, as shown in this example:
SELECT SUM(DATA_FREE)
    FROM  INFORMATION_SCHEMA.PARTITIONS
    WHERE TABLE_SCHEMA = 'mydb'
    AND   TABLE_NAME   = 'mytable';
For more information, see Section 21.3.14, “The INFORMATION_SCHEMA PARTITIONS Table”.
• AUTO_INCREMENT

The next AUTO_INCREMENT value.
• CREATE_TIME
When the table was created.
Prior to MySQL 5.6.25, for partitioned InnoDB tables, the CREATE_TIME column shows NULL.
This column shows the correct table creation time for such tables in MySQL 5.6.25 and later. (Bug
#17299181, Bug #69990)
• UPDATE_TIME
When the data file was last updated. For some storage engines, this value is NULL. For example,
InnoDB stores multiple tables in its system tablespace and the data file timestamp does not apply. Even
with file-per-table mode with each InnoDB table in a separate .ibd file, change buffering can delay the
write to the data file, so the file modification time is different from the time of the last insert, update, or
delete. For MyISAM, the data file timestamp is used; however, on Windows the timestamp is not updated
by updates, so the value is inaccurate.
For partitioned InnoDB tables, UPDATE_TIME is always NULL.
• CHECK_TIME
When the table was last checked. Not all storage engines update this time, in which case, the value is
always NULL.
For partitioned InnoDB tables, CHECK_TIME is always NULL.
• TABLE_COLLATION
The table default collation. The output does not explicitly list the table default character set, but the
collation name begins with the character set name.
• CHECKSUM
The live checksum value, if any.
• CREATE_OPTIONS
Extra options used with CREATE TABLE.
CREATE_OPTIONS shows partitioned for partitioned tables.
When creating a table with strict mode disabled, the storage engine's default row format is used if the
specified row format is not supported. The actual row format of the table is reported in the ROW_FORMAT
column. CREATE_OPTIONS shows the row format that was specified in the CREATE TABLE statement.
When altering the storage engine of a table, table options that are not applicable to the new storage
engine are retained in the table definition to enable reverting the table with its previously defined options
to the original storage engine, if necessary. The CREATE_OPTIONS column may show retained options.
• TABLE_COMMENT
The comment used when creating the table (or information as to why MySQL could not access the table
information).

Notes
• For NDB tables, the output of this statement shows appropriate values for the AVG_ROW_LENGTH and
DATA_LENGTH columns, with the exception that BLOB columns are not taken into account.
• For NDB tables, DATA_LENGTH includes data stored in main memory only; the MAX_DATA_LENGTH and
DATA_FREE columns apply to Disk Data.
• For NDB Cluster Disk Data tables, MAX_DATA_LENGTH shows the space allocated for the disk part of a
Disk Data table or fragment. (In-memory data resource usage is reported by the DATA_LENGTH column.)
• For MEMORY tables, the DATA_LENGTH, MAX_DATA_LENGTH, and INDEX_LENGTH values approximate
the actual amount of allocated memory. The allocation algorithm reserves memory in large amounts to
reduce the number of allocation operations.
• For views, all TABLES columns are NULL except that TABLE_NAME indicates the view name and
TABLE_COMMENT says VIEW.
Table information is also available from the SHOW TABLE STATUS and SHOW TABLES statements.
See Section 13.7.5.37, “SHOW TABLE STATUS Statement”, and Section 13.7.5.38, “SHOW TABLES
Statement”. The following statements are equivalent:
SELECT
    TABLE_NAME, ENGINE, VERSION, ROW_FORMAT, TABLE_ROWS, AVG_ROW_LENGTH,
    DATA_LENGTH, MAX_DATA_LENGTH, INDEX_LENGTH, DATA_FREE, AUTO_INCREMENT,
    CREATE_TIME, UPDATE_TIME, CHECK_TIME, TABLE_COLLATION, CHECKSUM,
    CREATE_OPTIONS, TABLE_COMMENT
  FROM INFORMATION_SCHEMA.TABLES
  WHERE table_schema = 'db_name'
  [AND table_name LIKE 'wild']
SHOW TABLE STATUS
  FROM db_name
  [LIKE 'wild']
The following statements are equivalent:
SELECT
  TABLE_NAME, TABLE_TYPE
  FROM INFORMATION_SCHEMA.TABLES
  WHERE table_schema = 'db_name'
  [AND table_name LIKE 'wild']
SHOW FULL TABLES
  FROM db_name
  [LIKE 'wild']

### 21.3.24 The INFORMATION_SCHEMA TABLESPACES Table

This table is unused. Other INFORMATION_SCHEMA tables may provide related information:
• For NDB, the INFORMATION_SCHEMA FILES table provides tablespace-related information.
• For InnoDB, the INFORMATION_SCHEMA INNODB_SYS_TABLESPACES and INNODB_SYS_DATAFILES
tables provide tablespace metadata.

### 21.3.25 The INFORMATION_SCHEMA TABLE_CONSTRAINTS Table

The TABLE_CONSTRAINTS table describes which tables have constraints.

The TABLE_CONSTRAINTS table has these columns:
• CONSTRAINT_CATALOG
The name of the catalog to which the constraint belongs. This value is always def.
• CONSTRAINT_SCHEMA
The name of the schema (database) to which the constraint belongs.
• TABLE_SCHEMA
The name of the schema (database) to which the table belongs.
• TABLE_NAME
The name of the table.
• The CONSTRAINT_TYPE
The type of constraint. The value can be UNIQUE, PRIMARY KEY, FOREIGN KEY, or CHECK. This is a
CHAR (not ENUM) column. The CHECK value is not available until MySQL supports CHECK.
The UNIQUE and PRIMARY KEY information is about the same as what you get from the Key_name
column in the output from SHOW INDEX when the Non_unique column is 0.

### 21.3.26 The INFORMATION_SCHEMA TABLE_PRIVILEGES Table

The TABLE_PRIVILEGES table provides information about table privileges. It takes its values from the
mysql.tables_priv system table.
The TABLE_PRIVILEGES table has these columns:
• GRANTEE
The name of the account to which the privilege is granted, in 'user_name'@'host_name' format.
• TABLE_CATALOG
The name of the catalog to which the table belongs. This value is always def.
• TABLE_SCHEMA
The name of the schema (database) to which the table belongs.
• TABLE_NAME
The name of the table.
• PRIVILEGE_TYPE
The privilege granted. The value can be any privilege that can be granted at the table level; see
Section 13.7.1.4, “GRANT Statement”. Each row lists a single privilege, so there is one row per table
privilege held by the grantee.
• IS_GRANTABLE
YES if the user has the GRANT OPTION privilege, NO otherwise. The output does not list GRANT OPTION
as a separate row with PRIVILEGE_TYPE='GRANT OPTION'.

Notes
• TABLE_PRIVILEGES is a nonstandard INFORMATION_SCHEMA table.
The following statements are not equivalent:
SELECT ... FROM INFORMATION_SCHEMA.TABLE_PRIVILEGES
SHOW GRANTS ...

### 21.3.27 The INFORMATION_SCHEMA TRIGGERS Table

The TRIGGERS table provides information about triggers. To see information about a table's triggers, you
must have the TRIGGER privilege for the table.
The TRIGGERS table has these columns:
• TRIGGER_CATALOG
The name of the catalog to which the trigger belongs. This value is always def.
• TRIGGER_SCHEMA
The name of the schema (database) to which the trigger belongs.
• TRIGGER_NAME
The name of the trigger.
• EVENT_MANIPULATION
The trigger event. This is the type of operation on the associated table for which the trigger activates.
The value is INSERT (a row was inserted), DELETE (a row was deleted), or UPDATE (a row was
modified).
• EVENT_OBJECT_CATALOG, EVENT_OBJECT_SCHEMA, and EVENT_OBJECT_TABLE
As noted in Section 20.3, “Using Triggers”, every trigger is associated with exactly one table. These
columns indicate the catalog and schema (database) in which this table occurs, and the table name,
respectively. The EVENT_OBJECT_CATALOG value is always def.
• ACTION_ORDER
The ordinal position of the trigger's action within the list of all similar triggers on the same table.
This value is always 0 because it is not possible to have more than one trigger with the same
EVENT_MANIPULATION and ACTION_TIMING on the same table.
• ACTION_CONDITION
This value is always NULL.
• ACTION_STATEMENT
The trigger body; that is, the statement executed when the trigger activates. This text uses UTF-8
encoding.
• ACTION_ORIENTATION
This value is always ROW.

• ACTION_TIMING
Whether the trigger activates before or after the triggering event. The value is BEFORE or AFTER.
• ACTION_REFERENCE_OLD_TABLE
This value is always NULL.
• ACTION_REFERENCE_NEW_TABLE
This value is always NULL.
• ACTION_REFERENCE_OLD_ROW and ACTION_REFERENCE_NEW_ROW
The old and new column identifiers, respectively. The ACTION_REFERENCE_OLD_ROW value is always
OLD and the ACTION_REFERENCE_NEW_ROW value is always NEW.
• CREATED
This value is always NULL.
• SQL_MODE
The SQL mode in effect when the trigger was created, and under which the trigger executes. For the
permitted values, see Section 5.1.10, “Server SQL Modes”.
• DEFINER
The account named in the DEFINER clause (often the user who created the trigger), in
'user_name'@'host_name' format.
• CHARACTER_SET_CLIENT
The session value of the character_set_client system variable when the trigger was created.
• COLLATION_CONNECTION
The session value of the collation_connection system variable when the trigger was created.
• DATABASE_COLLATION
The collation of the database with which the trigger is associated.
Example
The following example uses the ins_sum trigger defined in Section 20.3, “Using Triggers”:
mysql> SELECT * FROM INFORMATION_SCHEMA.TRIGGERS
       WHERE TRIGGER_SCHEMA='test' AND TRIGGER_NAME='ins_sum'\G
*************************** 1. row ***************************
           TRIGGER_CATALOG: def
            TRIGGER_SCHEMA: test
              TRIGGER_NAME: ins_sum
        EVENT_MANIPULATION: INSERT
      EVENT_OBJECT_CATALOG: def
       EVENT_OBJECT_SCHEMA: test
        EVENT_OBJECT_TABLE: account
              ACTION_ORDER: 0
          ACTION_CONDITION: NULL
          ACTION_STATEMENT: SET @sum = @sum + NEW.amount
        ACTION_ORIENTATION: ROW

ACTION_TIMING: BEFORE
ACTION_REFERENCE_OLD_TABLE: NULL
ACTION_REFERENCE_NEW_TABLE: NULL
  ACTION_REFERENCE_OLD_ROW: OLD
  ACTION_REFERENCE_NEW_ROW: NEW
                   CREATED: NULL
                  SQL_MODE: NO_ENGINE_SUBSTITUTION
                   DEFINER: me@localhost
      CHARACTER_SET_CLIENT: utf8
      COLLATION_CONNECTION: utf8_general_ci
        DATABASE_COLLATION: latin1_swedish_ci
Trigger information is also available from the SHOW TRIGGERS statement. See Section 13.7.5.39, “SHOW
TRIGGERS Statement”.

### 21.3.28 The INFORMATION_SCHEMA USER_PRIVILEGES Table

The USER_PRIVILEGES table provides information about global privileges. It takes its values from the
mysql.user system table.
The USER_PRIVILEGES table has these columns:
• GRANTEE
The name of the account to which the privilege is granted, in 'user_name'@'host_name' format.
• TABLE_CATALOG
The name of the catalog. This value is always def.
• PRIVILEGE_TYPE
The privilege granted. The value can be any privilege that can be granted at the global level; see
Section 13.7.1.4, “GRANT Statement”. Each row lists a single privilege, so there is one row per global
privilege held by the grantee.
• IS_GRANTABLE
YES if the user has the GRANT OPTION privilege, NO otherwise. The output does not list GRANT OPTION
as a separate row with PRIVILEGE_TYPE='GRANT OPTION'.
Notes
• USER_PRIVILEGES is a nonstandard INFORMATION_SCHEMA table.
The following statements are not equivalent:
SELECT ... FROM INFORMATION_SCHEMA.USER_PRIVILEGES
SHOW GRANTS ...

### 21.3.29 The INFORMATION_SCHEMA VIEWS Table

The VIEWS table provides information about views in databases. You must have the SHOW VIEW privilege
to access this table.
The VIEWS table has these columns:
• TABLE_CATALOG
The name of the catalog to which the view belongs. This value is always def.

• TABLE_SCHEMA
The name of the schema (database) to which the view belongs.
• TABLE_NAME
The name of the view.
• VIEW_DEFINITION
The SELECT statement that provides the definition of the view. This column has most of what you see
in the Create Table column that SHOW CREATE VIEW produces. Skip the words before SELECT and
skip the words WITH CHECK OPTION. Suppose that the original statement was:
CREATE VIEW v AS
  SELECT s2,s1 FROM t
  WHERE s1 > 5
  ORDER BY s1
  WITH CHECK OPTION;
Then the view definition looks like this:
SELECT s2,s1 FROM t WHERE s1 > 5 ORDER BY s1
• CHECK_OPTION
The value of the CHECK_OPTION attribute. The value is one of NONE, CASCADE, or LOCAL.
• IS_UPDATABLE
MySQL sets a flag, called the view updatability flag, at CREATE VIEW time. The flag is set to YES (true)
if UPDATE and DELETE (and similar operations) are legal for the view. Otherwise, the flag is set to NO
(false). The IS_UPDATABLE column in the VIEWS table displays the status of this flag. It means that the
server always knows whether a view is updatable.
If a view is not updatable, statements such UPDATE, DELETE, and INSERT are illegal and are rejected.
(Even if a view is updatable, it might not be possible to insert into it; for details, refer to Section 20.5.3,
“Updatable and Insertable Views”.)
• DEFINER
The account of the user who created the view, in 'user_name'@'host_name' format.
• SECURITY_TYPE
The view SQL SECURITY characteristic. The value is one of DEFINER or INVOKER.
• CHARACTER_SET_CLIENT
The session value of the character_set_client system variable when the view was created.
• COLLATION_CONNECTION
The session value of the collation_connection system variable when the view was created.
Notes
MySQL permits different sql_mode settings to tell the server the type of SQL syntax to support. For
example, you might use the ANSI SQL mode to ensure MySQL correctly interprets the standard SQL
concatenation operator, the double bar (||), in your queries. If you then create a view that concatenates
