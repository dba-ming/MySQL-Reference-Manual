# A.1 MySQL 5.7 FAQ: General

> Chapter: Appendix A MySQL 5.7 Frequently Asked Questions | Source PDF pages: 4491–4492

Appendix A MySQL 5.7 Frequently Asked Questions
Table of Contents
A.1 MySQL 5.7 FAQ: General ....................................................................................................... 4461
A.2 MySQL 5.7 FAQ: Storage Engines .......................................................................................... 4463
A.3 MySQL 5.7 FAQ: Server SQL Mode ........................................................................................ 4464
A.4 MySQL 5.7 FAQ: Stored Procedures and Functions ................................................................. 4465
A.5 MySQL 5.7 FAQ: Triggers ...................................................................................................... 4469
A.6 MySQL 5.7 FAQ: Views .......................................................................................................... 4471
A.7 MySQL 5.7 FAQ: INFORMATION_SCHEMA ........................................................................... 4472
A.8 MySQL 5.7 FAQ: Migration ..................................................................................................... 4472
A.9 MySQL 5.7 FAQ: Security ....................................................................................................... 4473
A.10 MySQL 5.7 FAQ: NDB Cluster .............................................................................................. 4475
A.11 MySQL 5.7 FAQ: MySQL Chinese, Japanese, and Korean Character Sets .............................. 4488
A.12 MySQL 5.7 FAQ: Connectors & APIs .................................................................................... 4501
A.13 MySQL 5.7 FAQ: C API, libmysql .......................................................................................... 4501
A.14 MySQL 5.7 FAQ: Replication ................................................................................................ 4502
A.15 MySQL 5.7 FAQ: MySQL Enterprise Thread Pool .................................................................. 4506
A.16 MySQL 5.7 FAQ: InnoDB Change Buffer ............................................................................... 4508
A.17 MySQL 5.7 FAQ: InnoDB Data-at-Rest Encryption ................................................................. 4509
A.18 MySQL 5.7 FAQ: Virtualization Support ................................................................................. 4512

## A.1 MySQL 5.7 FAQ: General

A.1.1 Which version of MySQL is production-ready (GA)? .............................................................. 4461
A.1.2 Can MySQL do subqueries? ................................................................................................ 4462
A.1.3 Can MySQL perform multiple-table inserts, updates, and deletes? .......................................... 4462
A.1.4 Does MySQL 5.7 have a Query Cache? Does it work on Server, Instance or Database? .......... 4462
A.1.5 Does MySQL have Sequences? ........................................................................................... 4462
A.1.6 Does MySQL have a NOW() function with fractions of seconds? ............................................ 4462
A.1.7 Does MySQL work with multi-core processors? ..................................................................... 4462
A.1.8 Why do I see multiple processes for mysqld? ...................................................................... 4463
A.1.9 Can MySQL perform ACID transactions? .............................................................................. 4463
A.1.1. Which version of MySQL is production-ready (GA)?
MySQL 26.7, 8.4, and 8.0 are actively supported for production use.
The MySQL 9 Innovation series began with the MySQL 9.0.0 release on 01 July 2024.
The MySQL 8.4 LTS series began with the MySQL 8.4.0 release on 30 April 2024.
The MySQL 8 Innovation series began with the MySQL 8.1.0 release on 18 July 2023. Active
development ended on 2024-01-16 with the MySQL 8.3.0 release.
MySQL 8.0 achieved General Availability (GA) status with MySQL 8.0.11, which was released for
production use on 19 April 2018. It became a bugfix series as of MySQL 8.0.34 with the introduction
of the Innovation and LTS release model.
MySQL 5.7 achieved General Availability (GA) status with MySQL 5.7.9, which was released for
production use on 21 October 2015. Active development for MySQL 5.7 ended on 25 October 2023
with the MySQL 5.7.44 release.

MySQL 5.6 achieved General Availability (GA) status with MySQL 5.6.10, which was released for
production use on 5 February 2013. Active development for MySQL 5.6 has ended.
MySQL 5.5 achieved General Availability (GA) status with MySQL 5.5.8, which was released for
production use on 3 December 2010. Active development for MySQL 5.5 has ended.
MySQL 5.1 achieved General Availability (GA) status with MySQL 5.1.30, which was released for
production use on 14 November 2008. Active development for MySQL 5.1 has ended.
MySQL 5.0 achieved General Availability (GA) status with MySQL 5.0.15, which was released for
production use on 19 October 2005. Active development for MySQL 5.0 has ended.
A.1.2. Can MySQL do subqueries?
Yes. See Section 13.2.10, “Subqueries”.
A.1.3. Can MySQL perform multiple-table inserts, updates, and deletes?
Yes. For the syntax required to perform multiple-table updates, see Section 13.2.11, “UPDATE
Statement”; for that required to perform multiple-table deletes, see Section 13.2.2, “DELETE
Statement”.
A multiple-table insert can be accomplished using a trigger whose FOR EACH ROW clause contains
multiple INSERT statements within a BEGIN ... END block. See Section 23.3, “Using Triggers”.
A.1.4. Does MySQL 5.7 have a Query Cache? Does it work on Server, Instance or Database?
Yes. (However, the query cache is deprecated as of MySQL 5.7.20, and is removed in MySQL
8.0.) The query cache operates on the server level, caching complete result sets matched with
the original query string. If an exactly identical query is made (which often happens, particularly in
web applications), no parsing or execution is necessary; the result is sent directly from the cache.
Various tuning options are available. See Section 8.10.3, “The MySQL Query Cache”.
A.1.5. Does MySQL have Sequences?
No. However, MySQL has an AUTO_INCREMENT system, which can also handle inserts in a multi-
source replication setup. With the auto_increment_increment and auto_increment_offset
system variables, you can set each server to generate auto-increment values that don't conflict with
other servers. The auto_increment_increment value should be greater than the number of
servers, and each server should have a unique offset.
A.1.6. Does MySQL have a NOW() function with fractions of seconds?
Yes, see Section 11.2.7, “Fractional Seconds in Time Values”.
A.1.7. Does MySQL work with multi-core processors?
Yes. MySQL is fully multithreaded, and makes use of all CPUs made available to it. Not all CPUs
may be available; modern operating systems should be able to utilize all underlying CPUs, but also
make it possible to restrict a process to a specific CPU or sets of CPUs.
On Windows, there is currently a limit to the number of (logical) processors that mysqld can use: a
single processor group, which is limited to a maximum of 64 logical processors.
Use of multiple cores may be seen in these ways:
• A single core is usually used to service the commands issued from one session.
