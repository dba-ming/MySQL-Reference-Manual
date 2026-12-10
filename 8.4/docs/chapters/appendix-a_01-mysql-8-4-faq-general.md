# A.1 MySQL 8.4 FAQ: General

> Chapter: Appendix A MySQL 8.4 Frequently Asked Questions | Source PDF pages: 5467–5468

Appendix A MySQL 8.4 Frequently Asked Questions
Table of Contents
A.1 MySQL 8.4 FAQ: General ....................................................................................................... 5435
A.2 MySQL 8.4 FAQ: Storage Engines .......................................................................................... 5437
A.3 MySQL 8.4 FAQ: Server SQL Mode ........................................................................................ 5438
A.4 MySQL 8.4 FAQ: Stored Procedures and Functions ................................................................. 5439
A.5 MySQL 8.4 FAQ: Triggers ...................................................................................................... 5442
A.6 MySQL 8.4 FAQ: Views .......................................................................................................... 5445
A.7 MySQL 8.4 FAQ: INFORMATION_SCHEMA ........................................................................... 5445
A.8 MySQL 8.4 FAQ: Migration ..................................................................................................... 5446
A.9 MySQL 8.4 FAQ: Security ....................................................................................................... 5446
A.10 MySQL 8.4 FAQ: NDB Cluster .............................................................................................. 5449
A.11 MySQL 8.4 FAQ: MySQL Chinese, Japanese, and Korean Character Sets .............................. 5462
A.12 MySQL 8.4 FAQ: Connectors & APIs .................................................................................... 5473
A.13 MySQL 8.4 FAQ: C API, libmysql .......................................................................................... 5473
A.14 MySQL 8.4 FAQ: Replication ................................................................................................ 5474
A.15 MySQL 8.4 FAQ: MySQL Enterprise Thread Pool .................................................................. 5478
A.16 MySQL 8.4 FAQ: InnoDB Change Buffer ............................................................................... 5479
A.17 MySQL 8.4 FAQ: InnoDB Data-at-Rest Encryption ................................................................. 5481
A.18 MySQL 8.4 FAQ: Virtualization Support ................................................................................. 5483

## A.1 MySQL 8.4 FAQ: General

A.1.1 Which version of MySQL is production-ready (GA)? .............................................................. 5435
A.1.2 Why did MySQL version numbering skip versions 6 and 7 and go straight to 8.0? .................... 5436
A.1.3 Can MySQL do subqueries? ................................................................................................ 5436
A.1.4 Can MySQL perform multiple-table inserts, updates, and deletes? .......................................... 5436
A.1.5 Does MySQL have Sequences? ........................................................................................... 5436
A.1.6 Does MySQL have a NOW() function with fractions of seconds? ............................................ 5436
A.1.7 Does MySQL work with multi-core processors? ..................................................................... 5436
A.1.8 Why do I see multiple processes for mysqld? ...................................................................... 5437
A.1.9 Can MySQL perform ACID transactions? .............................................................................. 5437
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
A.1.2. Why did MySQL version numbering skip versions 6 and 7 and go straight to 8.0?
Due to the many new and important features we were introducing in this MySQL version, we
decided to start a fresh new series. As the series numbers 6 and 7 had actually been used before by
MySQL, we went to 8.0.
A.1.3. Can MySQL do subqueries?
Yes. See Section 15.2.15, “Subqueries”.
A.1.4. Can MySQL perform multiple-table inserts, updates, and deletes?
Yes. For the syntax required to perform multiple-table updates, see Section 15.2.17, “UPDATE
Statement”; for that required to perform multiple-table deletes, see Section 15.2.2, “DELETE
Statement”.
A multiple-table insert can be accomplished using a trigger whose FOR EACH ROW clause contains
multiple INSERT statements within a BEGIN ... END block. See Section 27.3, “Using Triggers”.
A.1.5. Does MySQL have Sequences?
No. However, MySQL has an AUTO_INCREMENT system, which can also handle inserts in a multi-
source replication setup. With the auto_increment_increment and auto_increment_offset
system variables, you can set each server to generate auto-increment values that don't conflict with
other servers. The auto_increment_increment value should be greater than the number of
servers, and each server should have a unique offset.
A.1.6. Does MySQL have a NOW() function with fractions of seconds?
Yes, see Section 13.2.6, “Fractional Seconds in Time Values”.
A.1.7. Does MySQL work with multi-core processors?
Yes. MySQL is fully multithreaded, and makes use of all CPUs made available to it. Not all CPUs
may be available; modern operating systems should be able to utilize all underlying CPUs, but also
make it possible to restrict a process to a specific CPU or sets of CPUs.
On Windows, there is currently a limit to the number of (logical) processors that mysqld can use: a
single processor group, which is limited to a maximum of 64 logical processors.
Use of multiple cores may be seen in these ways:
• A single core is usually used to service the commands issued from one session.
• A few background threads make limited use of extra cores; for example, to keep background I/O
tasks moving.
