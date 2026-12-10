# Chapter 15 Alternative Storage Engines — Overview

> Source PDF pages: 2335–2338

Chapter 15 Alternative Storage Engines
Table of Contents
15.1 Setting the Storage Engine .................................................................................................... 2311
15.2 The MyISAM Storage Engine ................................................................................................ 2311
15.2.1 MyISAM Startup Options ............................................................................................ 2314
15.2.2 Space Needed for Keys ............................................................................................. 2316
15.2.3 MyISAM Table Storage Formats ................................................................................. 2316
15.2.4 MyISAM Table Problems ............................................................................................ 2319
15.3 The MEMORY Storage Engine .............................................................................................. 2320
15.4 The CSV Storage Engine ...................................................................................................... 2325
15.4.1 Repairing and Checking CSV Tables .......................................................................... 2326
15.4.2 CSV Limitations ......................................................................................................... 2326
15.5 The ARCHIVE Storage Engine .............................................................................................. 2326
15.6 The BLACKHOLE Storage Engine ......................................................................................... 2328
15.7 The MERGE Storage Engine ................................................................................................. 2331
15.7.1 MERGE Table Advantages and Disadvantages ........................................................... 2333
15.7.2 MERGE Table Problems ............................................................................................ 2334
15.8 The FEDERATED Storage Engine ......................................................................................... 2336
15.8.1 FEDERATED Storage Engine Overview ...................................................................... 2336
15.8.2 How to Create FEDERATED Tables ........................................................................... 2337
15.8.3 FEDERATED Storage Engine Notes and Tips ............................................................. 2340
15.8.4 FEDERATED Storage Engine Resources .................................................................... 2341
15.9 The EXAMPLE Storage Engine ............................................................................................. 2341
15.10 Other Storage Engines ........................................................................................................ 2342
15.11 Overview of MySQL Storage Engine Architecture ................................................................. 2342
15.11.1 Pluggable Storage Engine Architecture ...................................................................... 2343
15.11.2 The Common Database Server Layer ....................................................................... 2343
Storage engines are MySQL components that handle the SQL operations for different table types. InnoDB
is the default and most general-purpose storage engine, and Oracle recommends using it for tables except
for specialized use cases. (The CREATE TABLE statement in MySQL 5.6 creates InnoDB tables by
default.)
MySQL Server uses a pluggable storage engine architecture that enables storage engines to be loaded
into and unloaded from a running MySQL server.
To determine which storage engines your server supports, use the SHOW ENGINES statement. The
value in the Support column indicates whether an engine can be used. A value of YES, NO, or DEFAULT
indicates that an engine is available, not available, or available and currently set as the default storage
engine.
mysql> SHOW ENGINES\G
*************************** 1. row ***************************
      Engine: PERFORMANCE_SCHEMA
     Support: YES
     Comment: Performance Schema
Transactions: NO
          XA: NO
  Savepoints: NO

*************************** 2. row ***************************
      Engine: InnoDB
     Support: DEFAULT
     Comment: Supports transactions, row-level locking, and foreign keys
Transactions: YES
          XA: YES
  Savepoints: YES
*************************** 3. row ***************************
      Engine: MRG_MYISAM
     Support: YES
     Comment: Collection of identical MyISAM tables
Transactions: NO
          XA: NO
  Savepoints: NO
*************************** 4. row ***************************
      Engine: BLACKHOLE
     Support: YES
     Comment: /dev/null storage engine (anything you write to it disappears)
Transactions: NO
          XA: NO
  Savepoints: NO
*************************** 5. row ***************************
      Engine: MyISAM
     Support: YES
     Comment: MyISAM storage engine
Transactions: NO
          XA: NO
  Savepoints: NO
...
This chapter covers use cases for special-purpose MySQL storage engines. It does not cover the default
InnoDB storage engine or the NDB storage engine which are covered in Chapter 14, The InnoDB Storage
Engine and Chapter 18, MySQL NDB Cluster 7.3 and NDB Cluster 7.4. For advanced users, this chapter
also contains a description of the pluggable storage engine architecture (see Section 15.11, “Overview of
MySQL Storage Engine Architecture”).
For information about features offered in commercial MySQL Server binaries, see MySQL Editions, on the
MySQL website. The storage engines available might depend on which edition of MySQL you are using.
For answers to commonly asked questions about MySQL storage engines, see Section A.2, “MySQL 5.6
FAQ: Storage Engines”.
MySQL 5.6 Supported Storage Engines
• InnoDB: The default storage engine in MySQL 5.6. InnoDB is a transaction-safe (ACID compliant)
storage engine for MySQL that has commit, rollback, and crash-recovery capabilities to protect user
data. InnoDB row-level locking (without escalation to coarser granularity locks) and Oracle-style
consistent nonlocking reads increase multi-user concurrency and performance. InnoDB stores user
data in clustered indexes to reduce I/O for common queries based on primary keys. To maintain data
integrity, InnoDB also supports FOREIGN KEY referential-integrity constraints. For more information
about InnoDB, see Chapter 14, The InnoDB Storage Engine.
• MyISAM: These tables have a small footprint. Table-level locking limits the performance in read/write
workloads, so it is often used in read-only or read-mostly workloads in Web and data warehousing
configurations.
• Memory: Stores all data in RAM, for fast access in environments that require quick lookups of non-critical
data. This engine was formerly known as the HEAP engine. Its use cases are decreasing; InnoDB with
its buffer pool memory area provides a general-purpose and durable way to keep most or all data in
memory, and NDBCLUSTER provides fast key-value lookups for huge distributed data sets.

• CSV: Its tables are really text files with comma-separated values. CSV tables let you import or dump
data in CSV format, to exchange data with scripts and applications that read and write that same format.
Because CSV tables are not indexed, you typically keep the data in InnoDB tables during normal
operation, and only use CSV tables during the import or export stage.
• Archive: These compact, unindexed tables are intended for storing and retrieving large amounts of
seldom-referenced historical, archived, or security audit information.
• Blackhole: The Blackhole storage engine accepts but does not store data, similar to the Unix /dev/
null device. Queries always return an empty set. These tables can be used in replication configurations
where DML statements are sent to replicas, but the source server does not keep its own copy of the
data.
• NDB (also known as NDBCLUSTER)—This clustered database engine is particularly suited for applications
that require the highest possible degree of uptime and availability.
Note
The NDB storage engine is not supported in standard MySQL 5.6 releases.
Currently supported NDB Cluster releases include MySQL NDB Cluster 7.1,
which is based on MySQL 5.1; MySQL NDB Cluster 7.2, which is based on
MySQL 5.5; and MySQL NDB Cluster 7.3, which is based on MySQL 5.6. While
based on MySQL Server, these releases also contain support for NDB. MySQL
NDB Cluster 7.4, currently in development and also based on MySQL 5.6, is now
also available in a Developer Milestone release.
• Merge: Enables a MySQL DBA or developer to logically group a series of identical MyISAM tables and
reference them as one object. Good for VLDB environments such as data warehousing.
• Federated: Offers the ability to link separate MySQL servers to create one logical database from many
physical servers. Very good for distributed or data mart environments.
• Example: This engine serves as an example in the MySQL source code that illustrates how to begin
writing new storage engines. It is primarily of interest to developers. The storage engine is a “stub” that
does nothing. You can create tables with this engine, but no data can be stored in them or retrieved from
them.
You are not restricted to using the same storage engine for an entire server or schema. You can specify
the storage engine for any table. For example, an application might use mostly InnoDB tables, with one
CSV table for exporting data to a spreadsheet and a few MEMORY tables for temporary workspaces.
Choosing a Storage Engine
The various storage engines provided with MySQL are designed with different use cases in mind. The
following table provides an overview of some storage engines provided with MySQL, with clarifying notes
following the table.
Table 15.1 Storage Engines Feature Summary
Feature
MyISAM
Memory
InnoDB
Archive
NDB
B-tree indexes
Yes
Yes
Yes
No
No
Backup/point-
in-time recovery
(note 1)
Yes
Yes
Yes
Yes
Yes

Feature
MyISAM
Memory
InnoDB
Archive
NDB
Cluster
database
support
No
No
No
No
Yes
Clustered
indexes
No
No
Yes
No
No
Compressed
data
Yes (note 2)
No
Yes
Yes
No
Data caches
No
N/A
Yes
No
Yes
Encrypted data
Yes (note 3)
Yes (note 3)
Yes (note 4)
Yes (note 3)
Yes (note 3)
Foreign key
support
No
No
Yes
No
Yes (note 5)
Full-text search
indexes
Yes
No
Yes (note 6)
No
No
Geospatial data
type support
Yes
No
Yes
Yes
Yes
Geospatial
indexing support
Yes
No
Yes (note 7)
No
No
Hash indexes
No
Yes
No (note 8)
No
Yes
Index caches
Yes
N/A
Yes
No
Yes
Locking
granularity
Table
Table
Row
Row
Row
MVCC
No
No
Yes
No
No
Replication
support (note 1)
Yes
Limited (note 9)
Yes
Yes
Yes
Storage limits
256TB
RAM
64TB
None
384EB
T-tree indexes
No
No
No
No
Yes
Transactions
No
No
Yes
No
Yes
Update statistics
for data
dictionary
Yes
Yes
Yes
Yes
Yes
Notes:
1. Implemented in the server, rather than in the storage engine.
2. Compressed MyISAM tables are supported only when using the compressed row format. Tables using
the compressed row format with MyISAM are read only.
3. Implemented in the server via encryption functions.
4. Implemented in the server via encryption functions; In MySQL 5.7 and later, data-at-rest encryption is
supported.
5. Support for foreign keys is available in MySQL Cluster NDB 7.3 and later.
6. Support for FULLTEXT indexes is available in MySQL 5.6 and later.
7. Support for geospatial indexing is available in MySQL 5.7 and later.
