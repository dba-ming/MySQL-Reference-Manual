# 17.1 Introduction to InnoDB

> Chapter: Chapter 17 The InnoDB Storage Engine | Source PDF pages: 3386–3389

17.11.4 Defragmenting a Table ............................................................................................. 3537
17.11.5 Reclaiming Disk Space with TRUNCATE TABLE ....................................................... 3538
17.12 InnoDB and Online DDL ...................................................................................................... 3538
17.12.1 Online DDL Operations ............................................................................................. 3539
17.12.2 Online DDL Performance and Concurrency ............................................................... 3555
17.12.3 Online DDL Space Requirements .............................................................................. 3559
17.12.4 Online DDL Memory Management ............................................................................ 3559
17.12.5 Configuring Parallel Threads for Online DDL Operations ............................................. 3560
17.12.6 Simplifying DDL Statements with Online DDL ............................................................ 3560
17.12.7 Online DDL Failure Conditions .................................................................................. 3561
17.12.8 Online DDL Limitations ............................................................................................. 3561
17.13 InnoDB Data-at-Rest Encryption .......................................................................................... 3562
17.14 InnoDB Startup Options and System Variables ..................................................................... 3571
17.15 InnoDB INFORMATION_SCHEMA Tables ............................................................................ 3666
17.15.1 InnoDB INFORMATION_SCHEMA Tables about Compression ................................... 3667
17.15.2 InnoDB INFORMATION_SCHEMA Transaction and Locking Information ..................... 3668
17.15.3 InnoDB INFORMATION_SCHEMA Schema Object Tables ......................................... 3676
17.15.4 InnoDB INFORMATION_SCHEMA FULLTEXT Index Tables ...................................... 3682
17.15.5 InnoDB INFORMATION_SCHEMA Buffer Pool Tables ............................................... 3685
17.15.6 InnoDB INFORMATION_SCHEMA Metrics Table ....................................................... 3689
17.15.7 InnoDB INFORMATION_SCHEMA Temporary Table Info Table .................................. 3699
17.15.8 Retrieving InnoDB Tablespace Metadata from INFORMATION_SCHEMA.FILES .......... 3700
17.16 InnoDB Integration with MySQL Performance Schema .......................................................... 3701
17.16.1 Monitoring ALTER TABLE Progress for InnoDB Tables Using Performance Schema ..... 3703
17.16.2 Monitoring InnoDB Mutex Waits Using Performance Schema ...................................... 3705
17.17 InnoDB Monitors ................................................................................................................. 3709
17.17.1 InnoDB Monitor Types .............................................................................................. 3709
17.17.2 Enabling InnoDB Monitors ........................................................................................ 3710
17.17.3 InnoDB Standard Monitor and Lock Monitor Output .................................................... 3711
17.18 InnoDB Backup and Recovery ............................................................................................. 3716
17.18.1 InnoDB Backup ........................................................................................................ 3716
17.18.2 InnoDB Recovery ..................................................................................................... 3717
17.19 InnoDB and MySQL Replication ........................................................................................... 3719
17.20 InnoDB memcached Plugin .................................................................................................. 3721
17.20.1 Benefits of the InnoDB memcached Plugin ................................................................ 3721
17.20.2 InnoDB memcached Architecture .............................................................................. 3723
17.20.3 Setting Up the InnoDB memcached Plugin ................................................................ 3724
17.20.4 InnoDB memcached Multiple get and Range Query Support ....................................... 3730
17.20.5 Security Considerations for the InnoDB memcached Plugin ........................................ 3732
17.20.6 Writing Applications for the InnoDB memcached Plugin .............................................. 3734
17.20.7 The InnoDB memcached Plugin and Replication ........................................................ 3746
17.20.8 InnoDB memcached Plugin Internals ......................................................................... 3750
17.20.9 Troubleshooting the InnoDB memcached Plugin ........................................................ 3755
17.21 InnoDB Troubleshooting ...................................................................................................... 3757
17.21.1 Troubleshooting InnoDB I/O Problems ....................................................................... 3758
17.21.2 Troubleshooting Recovery Failures ............................................................................ 3758
17.21.3 Forcing InnoDB Recovery ......................................................................................... 3759
17.21.4 Troubleshooting InnoDB Data Dictionary Operations .................................................. 3760
17.21.5 InnoDB Error Handling .............................................................................................. 3761
17.22 InnoDB Limits ..................................................................................................................... 3762
17.23 InnoDB Restrictions and Limitations ..................................................................................... 3763

## 17.1 Introduction to InnoDB

InnoDB is a general-purpose storage engine that balances high reliability and high performance. In
MySQL 8.0, InnoDB is the default MySQL storage engine. Unless you have configured a different default
storage engine, issuing a CREATE TABLE statement without an ENGINE clause creates an InnoDB table.
Key Advantages of InnoDB
• Its DML operations follow the ACID model, with transactions featuring commit, rollback, and crash-
recovery capabilities to protect user data. See Section 17.2, “InnoDB and the ACID Model”.
• Row-level locking and Oracle-style consistent reads increase multi-user concurrency and performance.
See Section 17.7, “InnoDB Locking and Transaction Model”.
• InnoDB tables arrange your data on disk to optimize queries based on primary keys. Each InnoDB table
has a primary key index called the clustered index that organizes the data to minimize I/O for primary
key lookups. See Section 17.6.2.1, “Clustered and Secondary Indexes”.
• To maintain data integrity, InnoDB supports FOREIGN KEY constraints. With foreign keys, inserts,
updates, and deletes are checked to ensure they do not result in inconsistencies across related tables.
See Section 15.1.20.5, “FOREIGN KEY Constraints”.
Table 17.1 InnoDB Storage Engine Features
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

Feature
Support
Transactions
Yes
Update statistics for data dictionary
Yes
To compare the features of InnoDB with other storage engines provided with MySQL, see the Storage
Engine Features table in Chapter 18, Alternative Storage Engines.
InnoDB Enhancements and New Features
For information about InnoDB enhancements and new features, refer to:
• The InnoDB enhancements list in Section 1.3, “What Is New in MySQL 8.0”.
• The Release Notes.
Additional InnoDB Information and Resources
• For InnoDB-related terms and definitions, see the MySQL Glossary.
• For a forum dedicated to the InnoDB storage engine, see MySQL Forums::InnoDB.
• InnoDB is published under the same GNU GPL License Version 2 (of June 1991) as MySQL. For more
information on MySQL licensing, see http://www.mysql.com/company/legal/licensing/.

### 17.1.1 Benefits of Using InnoDB Tables

InnoDB tables have the following benefits:
• If the server unexpectedly exits because of a hardware or software issue, regardless of what was
happening in the database at the time, you don't need to do anything special after restarting the
database. InnoDB crash recovery automatically finalizes changes that were committed before the time
of the crash, and undoes changes that were in process but not committed, permitting you to restart and
continue from where you left off. See Section 17.18.2, “InnoDB Recovery”.
• The InnoDB storage engine maintains its own buffer pool that caches table and index data in main
memory as data is accessed. Frequently used data is processed directly from memory. This cache
applies to many types of information and speeds up processing. On dedicated database servers, up to
80% of physical memory is often assigned to the buffer pool. See Section 17.5.1, “Buffer Pool”.
• If you split up related data into different tables, you can set up foreign keys that enforce referential
integrity. See Section 15.1.20.5, “FOREIGN KEY Constraints”.
• If data becomes corrupted on disk or in memory, a checksum mechanism alerts you to the bogus data
before you use it. The innodb_checksum_algorithm variable defines the checksum algorithm used
by InnoDB.
• When you design a database with appropriate primary key columns for each table, operations involving
those columns are automatically optimized. It is very fast to reference the primary key columns in WHERE
clauses, ORDER BY clauses, GROUP BY clauses, and join operations. See Section 17.6.2.1, “Clustered
and Secondary Indexes”.
• Inserts, updates, and deletes are optimized by an automatic mechanism called change buffering.
InnoDB not only allows concurrent read and write access to the same table, it caches changed data to
streamline disk I/O. See Section 17.5.2, “Change Buffer”.

• Performance benefits are not limited to large tables with long-running queries. When the same rows are
accessed over and over from a table, the Adaptive Hash Index takes over to make these lookups even
faster, as if they came out of a hash table. See Section 17.5.3, “Adaptive Hash Index”.
• You can compress tables and associated indexes. See Section 17.9, “InnoDB Table and Page
Compression”.
• You can encrypt your data. See Section 17.13, “InnoDB Data-at-Rest Encryption”.
• You can create and drop indexes and perform other DDL operations with much less impact on
performance and availability. See Section 17.12.1, “Online DDL Operations”.
• Truncating a file-per-table tablespace is very fast and can free up disk space for the operating system to
reuse rather than only InnoDB. See Section 17.6.3.2, “File-Per-Table Tablespaces”.
• The storage layout for table data is more efficient for BLOB and long text fields, with the DYNAMIC row
format. See Section 17.10, “InnoDB Row Formats”.
• You can monitor the internal workings of the storage engine by querying INFORMATION_SCHEMA tables.
See Section 17.15, “InnoDB INFORMATION_SCHEMA Tables”.
• You can monitor the performance details of the storage engine by querying Performance Schema tables.
See Section 17.16, “InnoDB Integration with MySQL Performance Schema”.
• You can mix InnoDB tables with tables from other MySQL storage engines, even within the same
statement. For example, you can use a join operation to combine data from InnoDB and MEMORY tables
in a single query.
• InnoDB has been designed for CPU efficiency and maximum performance when processing large data
volumes.
• InnoDB tables can handle large quantities of data, even on operating systems where file size is limited
to 2GB.
For InnoDB-specific tuning techniques you can apply to your MySQL server and application code, see
Section 10.5, “Optimizing for InnoDB Tables”.

### 17.1.2 Best Practices for InnoDB Tables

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
