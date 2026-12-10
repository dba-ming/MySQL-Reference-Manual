# A.2 MySQL 8.4 FAQ: Storage Engines

> Chapter: Appendix A MySQL 8.4 Frequently Asked Questions | Source PDF pages: 5469–5469

• If the database is I/O-bound (indicated by CPU consumption less than capacity), adding more
CPUs is futile. If the database is partitioned into an I/O-bound part and a CPU-bond part, adding
CPUs may still be useful.
A.1.8. Why do I see multiple processes for mysqld?
mysqld is a single-process program, not a multi-process program, and does not fork or launch other
processes. However, mysqld is multithreaded and some process-reporting system utilities display
separate entries for each thread of multithreaded processes, which may lead to the appearance of
multiple mysqld processes when in fact there is only one.
A.1.9. Can MySQL perform ACID transactions?
Yes. All current MySQL versions support transactions. The InnoDB storage engine offers full ACID
transactions with row-level locking, multi-versioning, nonlocking repeatable reads, and all four SQL
standard isolation levels.
The NDB storage engine supports the READ COMMITTED transaction isolation level only.

## A.2 MySQL 8.4 FAQ: Storage Engines

A.2.1 Where can I obtain complete documentation for MySQL storage engines? .............................. 5437
A.2.2 Are there any new storage engines in MySQL 8.4? ............................................................... 5437
A.2.3 Have any storage engines been removed in MySQL 8.4? ...................................................... 5437
A.2.4 Can I prevent the use of a particular storage engine? ............................................................ 5437
A.2.5 Is there an advantage to using the InnoDB storage engine exclusively, as opposed to a
combination of InnoDB and non-InnoDB storage engines? .................................................. 5437
A.2.6 What are the unique benefits of the ARCHIVE storage engine? .............................................. 5438
A.2.1. Where can I obtain complete documentation for MySQL storage engines?
See Chapter 18, Alternative Storage Engines. That chapter contains information about all MySQL
storage engines except for the InnoDB storage engine and the NDB storage engine (used for
MySQL Cluster). InnoDB is covered in Chapter 17, The InnoDB Storage Engine. NDB is covered in
Chapter 25, MySQL NDB Cluster 8.4.
A.2.2. Are there any new storage engines in MySQL 8.4?
No. InnoDB is the default storage engine for new tables. See Section 17.1, “Introduction to InnoDB”
for details.
A.2.3. Have any storage engines been removed in MySQL 8.4?
No.
A.2.4. Can I prevent the use of a particular storage engine?
Yes. The disabled_storage_engines configuration option defines which storage engines
cannot be used to create tables or tablespaces. By default, disabled_storage_engines is
empty (no engines disabled), but it can be set to a comma-separated list of one or more engines.
A.2.5. Is there an advantage to using the InnoDB storage engine exclusively, as opposed to a combination
of InnoDB and non-InnoDB storage engines?
Yes. Using InnoDB tables exclusively can simplify backup and recovery operations. MySQL
Enterprise Backup does a hot backup of all tables that use the InnoDB storage engine. For tables
using MyISAM or other non-InnoDB storage engines, it does a “warm” backup, where the database
