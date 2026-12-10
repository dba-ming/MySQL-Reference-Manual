# 14.1 Introduction to InnoDB

> Chapter: Chapter 14 The InnoDB Storage Engine | Source PDF pages: 2011–2015

14.22 InnoDB Limits ..................................................................................................................... 2303
14.23 InnoDB Restrictions and Limitations ..................................................................................... 2304

## 14.1 Introduction to InnoDB

InnoDB is a general-purpose storage engine that balances high reliability and high performance. In
MySQL 5.6, InnoDB is the default MySQL storage engine. Unless you have configured a different default
storage engine, issuing a CREATE TABLE statement without an ENGINE clause creates an InnoDB table.
InnoDB includes all the features that were part of the InnoDB Plugin for MySQL 5.1, plus new features
specific to MySQL 5.5 and higher.
Note
The mysql and INFORMATION_SCHEMA databases that implement some of the
MySQL internals still use MyISAM. In particular, you cannot switch the grant tables
to use InnoDB.
Key Advantages of InnoDB
• Its DML operations follow the ACID model, with transactions featuring commit, rollback, and crash-
recovery capabilities to protect user data. See Section 14.2, “InnoDB and the ACID Model”.
• Row-level locking and Oracle-style consistent reads increase multi-user concurrency and performance.
See Section 14.7, “InnoDB Locking and Transaction Model”.
• InnoDB tables arrange your data on disk to optimize queries based on primary keys. Each InnoDB table
has a primary key index called the clustered index that organizes the data to minimize I/O for primary
key lookups. See Section 14.6.2.1, “Clustered and Secondary Indexes”.
• To maintain data integrity, InnoDB supports FOREIGN KEY constraints. With foreign keys, inserts,
updates, and deletes are checked to ensure they do not result in inconsistencies across related tables.
See Section 13.1.17.5, “FOREIGN KEY Constraints”.
Table 14.1 InnoDB Storage Engine Features
Feature
Support
B-tree indexes
Yes
Backup/point-in-time recovery (Implemented in
the server, rather than in the storage engine.)
Yes
Cluster database support
No
Clustered indexes
Yes
Compressed data
Yes
Data caches
Yes
Encrypted data
Yes (Implemented in the server via encryption
functions; In MySQL 5.7 and later, data-at-rest
encryption is supported.)
Foreign key support
Yes
Full-text search indexes
Yes (Support for FULLTEXT indexes is available in
MySQL 5.6 and later.)
Geospatial data type support
Yes

Feature
Support
Geospatial indexing support
Yes (Support for geospatial indexing is available in
MySQL 5.7 and later.)
Hash indexes
No (InnoDB utilizes hash indexes internally for its
Adaptive Hash Index feature.)
Index caches
Yes
Locking granularity
Row
MVCC
Yes
Replication support (Implemented in the server,
rather than in the storage engine.)
Yes
Storage limits
64TB
T-tree indexes
No
Transactions
Yes
Update statistics for data dictionary
Yes
To compare the features of InnoDB with other storage engines provided with MySQL, see the Storage
Engine Features table in Chapter 15, Alternative Storage Engines.
InnoDB Enhancements and New Features
For information about InnoDB enhancements and new features, refer to:
• The InnoDB enhancements list in Section 1.3, “What Is New in MySQL 5.6”.
• The Release Notes.
Additional InnoDB Information and Resources
• For InnoDB-related terms and definitions, see the MySQL Glossary.
• For a forum dedicated to the InnoDB storage engine, see MySQL Forums::InnoDB.
• InnoDB is published under the same GNU GPL License Version 2 (of June 1991) as MySQL. For more
information on MySQL licensing, see http://www.mysql.com/company/legal/licensing/.

### 14.1.1 Benefits of Using InnoDB Tables

InnoDB tables have the following benefits:
• If the server unexpectedly exits because of a hardware or software issue, regardless of what was
happening in the database at the time, you don't need to do anything special after restarting the
database. InnoDB crash recovery automatically finalizes changes that were committed before the time
of the crash, and undoes changes that were in process but not committed, permitting you to restart and
continue from where you left off. See Section 14.18.2, “InnoDB Recovery”.
• The InnoDB storage engine maintains its own buffer pool that caches table and index data in main
memory as data is accessed. Frequently used data is processed directly from memory. This cache
applies to many types of information and speeds up processing. On dedicated database servers, up to
80% of physical memory is often assigned to the buffer pool. See Section 14.5.1, “Buffer Pool”.
• If you split up related data into different tables, you can set up foreign keys that enforce referential
integrity. See Section 13.1.17.5, “FOREIGN KEY Constraints”.

• If data becomes corrupted on disk or in memory, a checksum mechanism alerts you to the bogus data
before you use it. The innodb_checksum_algorithm variable defines the checksum algorithm used
by InnoDB.
• When you design a database with appropriate primary key columns for each table, operations involving
those columns are automatically optimized. It is very fast to reference the primary key columns in WHERE
clauses, ORDER BY clauses, GROUP BY clauses, and join operations. See Section 14.6.2.1, “Clustered
and Secondary Indexes”.
• Inserts, updates, and deletes are optimized by an automatic mechanism called change buffering.
InnoDB not only allows concurrent read and write access to the same table, it caches changed data to
streamline disk I/O. See Section 14.5.2, “Change Buffer”.
• Performance benefits are not limited to large tables with long-running queries. When the same rows are
accessed over and over from a table, the Adaptive Hash Index takes over to make these lookups even
faster, as if they came out of a hash table. See Section 14.5.3, “Adaptive Hash Index”.
• You can compress tables and associated indexes. See Section 14.9, “InnoDB Table Compression”.
• You can create and drop indexes and perform other DDL operations with much less impact on
performance and availability. See Section 14.13.1, “Online DDL Operations”.
• Truncating a file-per-table tablespace is very fast and can free up disk space for the operating system to
reuse rather than only InnoDB. See Section 14.6.3.2, “File-Per-Table Tablespaces”.
• The storage layout for table data is more efficient for BLOB and long text fields, with the DYNAMIC row
format. See Section 14.11, “InnoDB Row Formats”.
• You can monitor the internal workings of the storage engine by querying INFORMATION_SCHEMA tables.
See Section 14.15, “InnoDB INFORMATION_SCHEMA Tables”.
• You can monitor the performance details of the storage engine by querying Performance Schema tables.
See Section 14.16, “InnoDB Integration with MySQL Performance Schema”.
• You can mix InnoDB tables with tables from other MySQL storage engines, even within the same
statement. For example, you can use a join operation to combine data from InnoDB and MEMORY tables
in a single query.
• InnoDB has been designed for CPU efficiency and maximum performance when processing large data
volumes.
• InnoDB tables can handle large quantities of data, even on operating systems where file size is limited
to 2GB.
For InnoDB-specific tuning techniques you can apply to your MySQL server and application code, see
Section 8.5, “Optimizing for InnoDB Tables”.

### 14.1.2 Best Practices for InnoDB Tables

This section describes best practices when using InnoDB tables.
• Specify a primary key for every table using the most frequently queried column or columns, or an auto-
increment value if there is no obvious primary key.
• Use joins wherever data is pulled from multiple tables based on identical ID values from those tables.
For fast join performance, define foreign keys on the join columns, and declare those columns with the
same data type in each table. Adding foreign keys ensures that referenced columns are indexed, which

can improve performance. Foreign keys also propagate deletes and updates to all affected tables, and
prevent insertion of data in a child table if the corresponding IDs are not present in the parent table.
• Turn off autocommit. Committing hundreds of times a second puts a cap on performance (limited by the
write speed of your storage device).
• Group sets of related DML operations into transactions by bracketing them with START TRANSACTION
and COMMIT statements. While you don't want to commit too often, you also don't want to issue huge
batches of INSERT, UPDATE, or DELETE statements that run for hours without committing.
• Do not use LOCK TABLES statements. InnoDB can handle multiple sessions all reading and writing to
the same table at once without sacrificing reliability or high performance. To get exclusive write access to
a set of rows, use the SELECT ... FOR UPDATE syntax to lock just the rows you intend to update.
• Enable the innodb_file_per_table variable to put the data and indexes for individual tables into
separate files instead of the system tablespace. This setting is required to use other features, such as
table compression. The innodb_file_per_table variable is enabled by default.
• Evaluate whether your data and access patterns benefit from the InnoDB table compression feature.
You can compress InnoDB tables without sacrificing read/write capability.
• Run the server with the --sql_mode=NO_ENGINE_SUBSTITUTION option to prevent tables from being
created with storage engines that you do not want to use.

### 14.1.3 Checking InnoDB Availability

To determine whether your server supports InnoDB:
• Issue the SHOW ENGINES statement to view the available MySQL storage engines.
mysql> SHOW ENGINES;
Alternatively, query the Information Schema ENGINES table.
mysql> SELECT * FROM INFORMATION_SCHEMA.ENGINES;
(Now that InnoDB is the default MySQL storage engine, only very specialized environments might not
support it.)
• If InnoDB is not present, you have a mysqld binary that was compiled without InnoDB support and you
need to get a different one.
• If InnoDB is present but disabled, go back through your startup options and configuration file and get rid
of any --skip-innodb option.

### 14.1.4 Testing and Benchmarking with InnoDB

If InnoDB is not the default storage engine, you can determine if your database server and applications
work correctly with InnoDB by restarting the server with --default-storage-engine=InnoDB on
the command line or with default-storage-engine=innodb defined in the [mysqld] section of the
MySQL server option file.
Since changing the default storage engine only affects newly created tables, run your application
installation and setup steps to confirm that everything installs properly, then exercise the application
features to make sure the data loading, editing, and querying features work. If a table relies on
a feature that is specific to another storage engine, you receive an error. In this case, add the
ENGINE=other_engine_name clause to the CREATE TABLE statement to avoid the error.

If you did not make a deliberate decision about the storage engine, and you want to preview how
certain tables work when created using InnoDB, issue the command ALTER TABLE table_name
ENGINE=InnoDB; for each table. Alternatively, to run test queries and other statements without disturbing
the original table, make a copy:
CREATE TABLE ... ENGINE=InnoDB AS SELECT * FROM other_engine_table;
To assess performance with a full application under a realistic workload, install the latest MySQL server
and run benchmarks.
Test the full application lifecycle, from installation, through heavy usage, and server restart. Kill the server
process while the database is busy to simulate a power failure, and verify that the data is recovered
successfully when you restart the server.
Test any replication configurations, especially if you use different MySQL versions and options on the
source server and replicas.

### 14.1.5 Turning Off InnoDB

Oracle recommends InnoDB as the preferred storage engine for typical database applications, from single-
user wikis and blogs running on a local system, to high-end applications pushing the limits of performance.
In MySQL 5.6, InnoDB is the default storage engine for new tables.
If you do not want to use InnoDB tables:
• Start the server with the --innodb=OFF or --skip-innodb option to disable the InnoDB storage
engine.
Note
As of MySQL 5.6.21, the --skip-innodb option still works but it is deprecated
and returns a warning when used. Expect it to be removed in a future MySQL
release. This also applies to its synonyms (--innodb=OFF, --disable-
innodb, and so forth).
• Because the default storage engine is InnoDB, the server cannot start unless you also use --
default-storage-engine and --default-tmp-storage-engine to set the default to some other
engine for both permanent and TEMPORARY tables.
• To prevent the server from crashing when the InnoDB-related information_schema tables are
queried, also disable the plugins associated with those tables. Specify in the [mysqld] section of the
MySQL configuration file:
loose-innodb-trx=0
loose-innodb-locks=0
loose-innodb-lock-waits=0
loose-innodb-cmp=0
loose-innodb-cmp-per-index=0
loose-innodb-cmp-per-index-reset=0
loose-innodb-cmp-reset=0
loose-innodb-cmpmem=0
loose-innodb-cmpmem-reset=0
loose-innodb-buffer-page=0
loose-innodb-buffer-page-lru=0
loose-innodb-buffer-pool-stats=0
loose-innodb-metrics=0
loose-innodb-ft-default-stopword=0
loose-innodb-ft-inserted=0
loose-innodb-ft-deleted=0
loose-innodb-ft-being-deleted=0
