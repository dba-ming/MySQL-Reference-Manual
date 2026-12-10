# A.1 MySQL 5.6 FAQ: General

> Chapter: Appendix A MySQL 5.6 Frequently Asked Questions | Source PDF pages: 3531–3532

Appendix A MySQL 5.6 Frequently Asked Questions
Table of Contents
A.1 MySQL 5.6 FAQ: General ....................................................................................................... 3503
A.2 MySQL 5.6 FAQ: Storage Engines .......................................................................................... 3505
A.3 MySQL 5.6 FAQ: Server SQL Mode ........................................................................................ 3505
A.4 MySQL 5.6 FAQ: Stored Procedures and Functions ................................................................. 3506
A.5 MySQL 5.6 FAQ: Triggers ...................................................................................................... 3510
A.6 MySQL 5.6 FAQ: Views .......................................................................................................... 3512
A.7 MySQL 5.6 FAQ: INFORMATION_SCHEMA ........................................................................... 3513
A.8 MySQL 5.6 FAQ: Migration ..................................................................................................... 3514
A.9 MySQL 5.6 FAQ: Security ....................................................................................................... 3514
A.10 MySQL 5.6 FAQ: NDB Cluster .............................................................................................. 3515
A.11 MySQL 5.6 FAQ: MySQL Chinese, Japanese, and Korean Character Sets .............................. 3529
A.12 MySQL 5.6 FAQ: Connectors & APIs .................................................................................... 3541
A.13 MySQL 5.6 FAQ: C API, libmysql .......................................................................................... 3542
A.14 MySQL 5.6 FAQ: Replication ................................................................................................ 3542
A.15 MySQL 5.6 FAQ: MySQL Enterprise Thread Pool .................................................................. 3546
A.16 MySQL 5.6 FAQ: InnoDB Change Buffer ............................................................................... 3548
A.17 MySQL 5.6 FAQ: Virtualization Support ................................................................................. 3550

## A.1 MySQL 5.6 FAQ: General

A.1.1 Which version of MySQL is production-ready (GA)? .............................................................. 3503
A.1.2 Can MySQL 5.6 do subqueries? .......................................................................................... 3504
A.1.3 Can MySQL 5.6 perform multiple-table inserts, updates, and deletes? .................................... 3504
A.1.4 Does MySQL 5.6 have a Query Cache? Does it work on Server, Instance or Database? .......... 3504
A.1.5 Does MySQL 5.6 have Sequences? ..................................................................................... 3504
A.1.6 Does MySQL 5.6 have a NOW() function with fractions of seconds? ....................................... 3504
A.1.7 Does MySQL 5.6 work with multi-core processors? ............................................................... 3504
A.1.8 Why do I see multiple processes for mysqld? ...................................................................... 3504
A.1.9 Can MySQL 5.6 perform ACID transactions? ........................................................................ 3505
A.1.1. Which version of MySQL is production-ready (GA)?
MySQL 8.0, 5.7, and MySQL 5.6 are supported for production use.
MySQL 8.0 achieved General Availability (GA) status with MySQL 8.0.11, which was released for
production use on 19 April 2018.
MySQL 5.7 achieved General Availability (GA) status with MySQL 5.7.9, which was released for
production use on 21 October 2015.
MySQL 5.6 achieved General Availability (GA) status with MySQL 5.6.10, which was released for
production use on 5 February 2013.
MySQL 5.5 achieved General Availability (GA) status with MySQL 5.5.8, which was released for
production use on 3 December 2010. Active development for MySQL 5.5 has ended.
MySQL 5.1 achieved General Availability (GA) status with MySQL 5.1.30, which was released for
production use on 14 November 2008. Active development for MySQL 5.1 has ended.

MySQL 5.0 achieved General Availability (GA) status with MySQL 5.0.15, which was released for
production use on 19 October 2005. Active development for MySQL 5.0 has ended.
A.1.2. Can MySQL 5.6 do subqueries?
Yes. See Section 13.2.10, “Subqueries”.
A.1.3. Can MySQL 5.6 perform multiple-table inserts, updates, and deletes?
Yes. For the syntax required to perform multiple-table updates, see Section 13.2.11, “UPDATE
Statement”; for that required to perform multiple-table deletes, see Section 13.2.2, “DELETE
Statement”.
A multiple-table insert can be accomplished using a trigger whose FOR EACH ROW clause contains
multiple INSERT statements within a BEGIN ... END block. See Section 20.3, “Using Triggers”.
A.1.4. Does MySQL 5.6 have a Query Cache? Does it work on Server, Instance or Database?
Yes. The query cache operates on the server level, caching complete result sets matched with
the original query string. If an exactly identical query is made (which often happens, particularly in
web applications), no parsing or execution is necessary; the result is sent directly from the cache.
Various tuning options are available. See Section 8.10.3, “The MySQL Query Cache”.
A.1.5. Does MySQL 5.6 have Sequences?
No. However, MySQL has an AUTO_INCREMENT system, which in MySQL 5.6 can also handle
inserts in a multi-source replication setup. With the auto_increment_increment and
auto_increment_offset system variables, you can set each server to generate auto-increment
values that don't conflict with other servers. The auto_increment_increment value should be
greater than the number of servers, and each server should have a unique offset.
A.1.6. Does MySQL 5.6 have a NOW() function with fractions of seconds?
Yes, see Section 11.2.7, “Fractional Seconds in Time Values”.
A.1.7. Does MySQL 5.6 work with multi-core processors?
Yes. MySQL is fully multithreaded, and makes use of all CPUs made available to it. Not all CPUs
may be available; modern operating systems should be able to utilize all underlying CPUs, but also
make it possible to restrict a process to a specific CPU or sets of CPUs.
On Windows, there is currently a limit to the number of (logical) processors that mysqld can use: a
single processor group, which is limited to a maximum of 64 logical processors.
Use of multiple cores may be seen in these ways:
• A single core is usually used to service the commands issued from one session.
• A few background threads make limited use of extra cores; for example, to keep background I/O
tasks moving.
• If the database is I/O-bound (indicated by CPU consumption less than capacity), adding more
CPUs is futile. If the database is partitioned into an I/O-bound part and a CPU-bond part, adding
CPUs may still be useful.
A.1.8. Why do I see multiple processes for mysqld?
