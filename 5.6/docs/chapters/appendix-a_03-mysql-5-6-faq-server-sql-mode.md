# A.3 MySQL 5.6 FAQ: Server SQL Mode

> Chapter: Appendix A MySQL 5.6 Frequently Asked Questions | Source PDF pages: 3533–3533

mysqld is a single-process program, not a multi-process program, and does not fork or launch other
processes. However, mysqld is multithreaded and some process-reporting system utilities display
separate entries for each thread of multithreaded processes, which may lead to the appearance of
multiple mysqld processes when in fact there is only one.
A.1.9. Can MySQL 5.6 perform ACID transactions?
Yes. All current MySQL versions support transactions. The InnoDB storage engine offers full ACID
transactions with row-level locking, multi-versioning, nonlocking repeatable reads, and all four SQL
standard isolation levels.
The NDB storage engine supports the READ COMMITTED transaction isolation level only.

## A.2 MySQL 5.6 FAQ: Storage Engines

A.2.1 Where can I obtain complete documentation for MySQL storage engines? .............................. 3505
A.2.2 Are there any new storage engines in MySQL 5.6? ............................................................... 3505
A.2.3 Have any storage engines been removed in MySQL 5.6? ...................................................... 3505
A.2.4 What are the unique benefits of the ARCHIVE storage engine? .............................................. 3505
A.2.1. Where can I obtain complete documentation for MySQL storage engines?
See Chapter 15, Alternative Storage Engines. That chapter contains information about all MySQL
storage engines except for the InnoDB storage engine and the NDB storage engine (used for
MySQL Cluster). InnoDB is covered in Chapter 14, The InnoDB Storage Engine. NDB is covered in
Chapter 18, MySQL NDB Cluster 7.3 and NDB Cluster 7.4.
A.2.2. Are there any new storage engines in MySQL 5.6?
The features from the optional InnoDB Plugin from MySQL 5.1 are folded into the built-in InnoDB
storage engine, so you can take advantage of features such as the Barracuda file format, InnoDB
table compression, and the new configuration options for performance. See Chapter 14, The
InnoDB Storage Engine for details. InnoDB also becomes the default storage engine for new tables.
See Section 14.1, “Introduction to InnoDB” for details.
A.2.3. Have any storage engines been removed in MySQL 5.6?
No.
A.2.4. What are the unique benefits of the ARCHIVE storage engine?
The ARCHIVE storage engine stores large amounts of data without indexes; it has a small footprint,
and performs selects using table scans. See Section 15.5, “The ARCHIVE Storage Engine”, for
details.

## A.3 MySQL 5.6 FAQ: Server SQL Mode

A.3.1 What are server SQL modes? .............................................................................................. 3505
A.3.2 How many server SQL modes are there? ............................................................................. 3506
A.3.3 How do you determine the server SQL mode? ...................................................................... 3506
A.3.4 Is the mode dependent on the database or connection? ........................................................ 3506
A.3.5 Can the rules for strict mode be extended? .......................................................................... 3506
A.3.6 Does strict mode impact performance? ................................................................................. 3506
A.3.7 What is the default server SQL mode when MySQL 5.6 is installed? ...................................... 3506
A.3.1. What are server SQL modes?
