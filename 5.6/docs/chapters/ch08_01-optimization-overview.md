# 8.1 Optimization Overview

> Chapter: Chapter 8 Optimization | Source PDF pages: 1078–1079

8.9 Controlling the Query Optimizer ............................................................................................... 1163
8.9.1 Controlling Query Plan Evaluation ................................................................................. 1163
8.9.2 Switchable Optimizations .............................................................................................. 1164
8.9.3 Index Hints .................................................................................................................. 1167
8.10 Buffering and Caching ........................................................................................................... 1169
8.10.1 InnoDB Buffer Pool Optimization ................................................................................. 1169
8.10.2 The MyISAM Key Cache ............................................................................................ 1169
8.10.3 The MySQL Query Cache .......................................................................................... 1174
8.10.4 Caching of Prepared Statements and Stored Programs ................................................ 1181
8.11 Optimizing Locking Operations .............................................................................................. 1182
8.11.1 Internal Locking Methods ............................................................................................ 1182
8.11.2 Table Locking Issues .................................................................................................. 1185
8.11.3 Concurrent Inserts ...................................................................................................... 1186
8.11.4 Metadata Locking ....................................................................................................... 1187
8.11.5 External Locking ......................................................................................................... 1190
8.12 Optimizing the MySQL Server ............................................................................................... 1191
8.12.1 System Factors .......................................................................................................... 1191
8.12.2 Optimizing Disk I/O .................................................................................................... 1192
8.12.3 Using Symbolic Links ................................................................................................. 1193
8.12.4 Optimizing Memory Use ............................................................................................. 1197
8.13 Measuring Performance (Benchmarking) ................................................................................ 1200
8.13.1 Measuring the Speed of Expressions and Functions .................................................... 1201
8.13.2 The MySQL Benchmark Suite ..................................................................................... 1201
8.13.3 Using Your Own Benchmarks ..................................................................................... 1202
8.13.4 Measuring Performance with performance_schema ...................................................... 1203
8.14 Examining Server Thread (Process) Information ..................................................................... 1203
8.14.1 Accessing the Process List ......................................................................................... 1203
8.14.2 Thread Command Values ........................................................................................... 1205
8.14.3 General Thread States ............................................................................................... 1207
8.14.4 Delayed-Insert Thread States ...................................................................................... 1213
8.14.5 Query Cache Thread States ....................................................................................... 1214
8.14.6 Replication Source Thread States ............................................................................... 1215
8.14.7 Replication Replica I/O Thread States ......................................................................... 1215
8.14.8 Replication Replica SQL Thread States ....................................................................... 1216
8.14.9 Replication Replica Connection Thread States ............................................................. 1217
8.14.10 NDB Cluster Thread States ....................................................................................... 1218
8.14.11 Event Scheduler Thread States ................................................................................. 1218
This chapter explains how to optimize MySQL performance and provides examples. Optimization involves
configuring, tuning, and measuring performance, at several levels. Depending on your job role (developer,
DBA, or a combination of both), you might optimize at the level of individual SQL statements, entire
applications, a single database server, or multiple networked database servers. Sometimes you can be
proactive and plan in advance for performance, while other times you might troubleshoot a configuration
or code issue after a problem occurs. Optimizing CPU and memory usage can also improve scalability,
allowing the database to handle more load without slowing down.

## 8.1 Optimization Overview

Database performance depends on several factors at the database level, such as tables, queries, and
configuration settings. These software constructs result in CPU and I/O operations at the hardware level,
which you must minimize and make as efficient as possible. As you work on database performance, you
start by learning the high-level rules and guidelines for the software side, and measuring performance

using wall-clock time. As you become an expert, you learn more about what happens internally, and start
measuring things such as CPU cycles and I/O operations.
Typical users aim to get the best database performance out of their existing software and hardware
configurations. Advanced users look for opportunities to improve the MySQL software itself, or develop
their own storage engines and hardware appliances to expand the MySQL ecosystem.
• Optimizing at the Database Level
• Optimizing at the Hardware Level
• Balancing Portability and Performance
Optimizing at the Database Level
The most important factor in making a database application fast is its basic design:
• Are the tables structured properly? In particular, do the columns have the right data types, and does
each table have the appropriate columns for the type of work? For example, applications that perform
frequent updates often have many tables with few columns, while applications that analyze large
amounts of data often have few tables with many columns.
• Are the right indexes in place to make queries efficient?
• Are you using the appropriate storage engine for each table, and taking advantage of the strengths and
features of each storage engine you use? In particular, the choice of a transactional storage engine
such as InnoDB or a nontransactional one such as MyISAM can be very important for performance and
scalability.
Note
InnoDB is the default storage engine for new tables. In practice, the advanced
InnoDB performance features mean that InnoDB tables often outperform the
simpler MyISAM tables, especially for a busy database.
• Does each table use an appropriate row format? This choice also depends on the storage engine used
for the table. In particular, compressed tables use less disk space and so require less disk I/O to read
and write the data. Compression is available for all kinds of workloads with InnoDB tables, and for read-
only MyISAM tables.
• Does the application use an appropriate locking strategy? For example, by allowing shared access
when possible so that database operations can run concurrently, and requesting exclusive access when
appropriate so that critical operations get top priority. Again, the choice of storage engine is significant.
The InnoDB storage engine handles most locking issues without involvement from you, allowing for
better concurrency in the database and reducing the amount of experimentation and tuning for your
code.
• Are all memory areas used for caching sized correctly? That is, large enough to hold frequently
accessed data, but not so large that they overload physical memory and cause paging. The main
memory areas to configure are the InnoDB buffer pool, the MyISAM key cache, and the MySQL query
cache.
Optimizing at the Hardware Level
Any database application eventually hits hardware limits as the database becomes more and more busy.
A DBA must evaluate whether it is possible to tune the application or reconfigure the server to avoid these
