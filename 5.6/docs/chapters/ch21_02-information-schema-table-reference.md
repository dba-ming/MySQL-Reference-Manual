# 21.2 INFORMATION_SCHEMA Table Reference

> Chapter: Chapter 21 INFORMATION_SCHEMA Tables | Source PDF pages: 3293–3295

Conventions in the INFORMATION_SCHEMA Reference Sections
The following sections describe each of the tables and columns in INFORMATION_SCHEMA. For each
column, there are three pieces of information:
• “INFORMATION_SCHEMA Name” indicates the name for the column in the INFORMATION_SCHEMA table.
This corresponds to the standard SQL name unless the “Remarks” field says “MySQL extension.”
• “SHOW Name” indicates the equivalent field name in the closest SHOW statement, if there is one.
• “Remarks” provides additional information where applicable. If this field is NULL, it means that the value
of the column is always NULL. If this field says “MySQL extension,” the column is a MySQL extension to
standard SQL.
Many sections indicate what SHOW statement is equivalent to a SELECT that retrieves information from
INFORMATION_SCHEMA. For SHOW statements that display information for the default database if you omit
a FROM db_name clause, you can often select information for the default database by adding an AND
TABLE_SCHEMA = SCHEMA() condition to the WHERE clause of a query that retrieves information from an
INFORMATION_SCHEMA table.
Related Information
These sections discuss additional INFORMATION_SCHEMA-related topics:
• information about INFORMATION_SCHEMA tables specific to the InnoDB storage engine: Section 21.4,
“INFORMATION_SCHEMA InnoDB Tables”
• information about INFORMATION_SCHEMA tables specific to the NDB storage engine (NDB Cluster):
Section 21.5, “INFORMATION_SCHEMA NDB Cluster Tables”
• information about INFORMATION_SCHEMA tables specific to the thread pool plugin: Section 21.6,
“INFORMATION_SCHEMA Thread Pool Tables”
• information about INFORMATION_SCHEMA tables specific to the CONNECTION_CONTROL plugin:
Section 21.7, “INFORMATION_SCHEMA Connection-Control Tables”
• Answers to questions that are often asked concerning the INFORMATION_SCHEMA database:
Section A.7, “MySQL 5.6 FAQ: INFORMATION_SCHEMA”
• INFORMATION_SCHEMA queries and the optimizer: Section 8.2.3, “Optimizing
INFORMATION_SCHEMA Queries”
• The effect of collation on INFORMATION_SCHEMA comparisons: Section 10.8.7, “Using Collation in
INFORMATION_SCHEMA Searches”
• As of MySQL 5.6.49, you must have the PROCESS privilege to query this table.

## 21.2 INFORMATION_SCHEMA Table Reference

The following table summarizes all available INFORMATION_SCHEMA tables. For greater detail, see the
individual table descriptions.
Table 21.1 INFORMATION_SCHEMA Tables
Table Name
Description
Introduced
CHARACTER_SETS
Available character sets
COLLATION_CHARACTER_SET_APPLICABILITY
Character set applicable to each
collation

Table Name
Description
Introduced
COLLATIONS
Collations for each character set
COLUMN_PRIVILEGES
Privileges defined on columns
COLUMNS
Columns in each table
CONNECTION_CONTROL_FAILED_LOGIN_ATTEMPTS
Current number of consecutive
failed connection attempts per
account
5.6.35
ENGINES
Storage engine properties
EVENTS
Event Manager events
FILES
Files that store tablespace data
GLOBAL_STATUS
Global status variables
GLOBAL_VARIABLES
Global system variables
INNODB_BUFFER_PAGE
Pages in InnoDB buffer pool
INNODB_BUFFER_PAGE_LRU
LRU ordering of pages in InnoDB
buffer pool
INNODB_BUFFER_POOL_STATS
InnoDB buffer pool statistics
INNODB_CMP
Status for operations related to
compressed InnoDB tables
INNODB_CMP_PER_INDEX
Status for operations related to
compressed InnoDB tables and
indexes
INNODB_CMP_PER_INDEX_RESET Status for operations related to
compressed InnoDB tables and
indexes
INNODB_CMP_RESET
Status for operations related to
compressed InnoDB tables
INNODB_CMPMEM
Status for compressed pages
within InnoDB buffer pool
INNODB_CMPMEM_RESET
Status for compressed pages
within InnoDB buffer pool
INNODB_FT_BEING_DELETED
Snapshot of
INNODB_FT_DELETED table
INNODB_FT_CONFIG
Metadata for InnoDB table
FULLTEXT index and associated
processing
INNODB_FT_DEFAULT_STOPWORD Default list of stopwords for
InnoDB FULLTEXT indexes
INNODB_FT_DELETED
Rows deleted from InnoDB table
FULLTEXT index
INNODB_FT_INDEX_CACHE
Token information for newly
inserted rows in InnoDB
FULLTEXT index

Table Name
Description
Introduced
INNODB_FT_INDEX_TABLE
Inverted index information for
processing text searches against
InnoDB table FULLTEXT index
INNODB_LOCK_WAITS
InnoDB transaction lock-wait
information
INNODB_LOCKS
InnoDB transaction lock
information
INNODB_METRICS
InnoDB performance information
INNODB_SYS_COLUMNS
Columns in each InnoDB table
INNODB_SYS_DATAFILES
Data file path information for
InnoDB file-per-table and general
tablespaces
INNODB_SYS_FIELDS
Key columns of InnoDB indexes
INNODB_SYS_FOREIGN
InnoDB foreign-key metadata
INNODB_SYS_FOREIGN_COLS
InnoDB foreign-key column status
information
INNODB_SYS_INDEXES
InnoDB index metadata
INNODB_SYS_TABLES
InnoDB table metadata
INNODB_SYS_TABLESPACES
InnoDB file-per-table, general, and
undo tablespace metadata
INNODB_SYS_TABLESTATS
InnoDB table low-level status
information
INNODB_TRX
Active InnoDB transaction
information
KEY_COLUMN_USAGE
Which key columns have
constraints
MYSQL_FIREWALL_USERS
Firewall in-memory data for
account profiles
MYSQL_FIREWALL_WHITELIST
Firewall in-memory data for
account profile allowlists
ndb_transid_mysql_connection_map
NDB transaction information
OPTIMIZER_TRACE
Information produced by optimizer
trace activity
PARAMETERS
Stored routine parameters and
stored function return values
PARTITIONS
Table partition information
PLUGINS
Plugin information
PROCESSLIST
Information about currently
executing threads
PROFILING
Statement profiling information
REFERENTIAL_CONSTRAINTS
Foreign key information
ROUTINES
Stored routine information
