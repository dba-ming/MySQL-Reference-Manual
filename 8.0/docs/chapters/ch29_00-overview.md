# Chapter 29 MySQL Performance Schema — Overview

> Source PDF pages: 5425–5426

Chapter 29 MySQL Performance Schema
Table of Contents
29.1 Performance Schema Quick Start .......................................................................................... 5395
29.2 Performance Schema Build Configuration .............................................................................. 5401
29.3 Performance Schema Startup Configuration ........................................................................... 5402
29.4 Performance Schema Runtime Configuration ......................................................................... 5404
29.4.1 Performance Schema Event Timing ............................................................................ 5404
29.4.2 Performance Schema Event Filtering .......................................................................... 5407
29.4.3 Event Pre-Filtering ...................................................................................................... 5409
29.4.4 Pre-Filtering by Instrument .......................................................................................... 5409
29.4.5 Pre-Filtering by Object ................................................................................................ 5411
29.4.6 Pre-Filtering by Thread ............................................................................................... 5413
29.4.7 Pre-Filtering by Consumer .......................................................................................... 5415
29.4.8 Example Consumer Configurations ............................................................................. 5418
29.4.9 Naming Instruments or Consumers for Filtering Operations .......................................... 5423
29.4.10 Determining What Is Instrumented ............................................................................ 5423
29.5 Performance Schema Queries ............................................................................................... 5424
29.6 Performance Schema Instrument Naming Conventions ........................................................... 5424
29.7 Performance Schema Status Monitoring ................................................................................. 5428
29.8 Performance Schema Atom and Molecule Events ................................................................... 5431
29.9 Performance Schema Tables for Current and Historical Events ............................................... 5432
29.10 Performance Schema Statement Digests and Sampling ........................................................ 5433
29.11 Performance Schema General Table Characteristics ............................................................. 5438
29.12 Performance Schema Table Descriptions ............................................................................. 5439
29.12.1 Performance Schema Table Reference ..................................................................... 5439
29.12.2 Performance Schema Setup Tables .......................................................................... 5443
29.12.3 Performance Schema Instance Tables ...................................................................... 5452
29.12.4 Performance Schema Wait Event Tables ................................................................... 5458
29.12.5 Performance Schema Stage Event Tables ................................................................. 5463
29.12.6 Performance Schema Statement Event Tables .......................................................... 5469
29.12.7 Performance Schema Transaction Tables .................................................................. 5481
29.12.8 Performance Schema Connection Tables .................................................................. 5489
29.12.9 Performance Schema Connection Attribute Tables ..................................................... 5493
29.12.10 Performance Schema User-Defined Variable Tables ................................................. 5498
29.12.11 Performance Schema Replication Tables ................................................................. 5498
29.12.12 Performance Schema NDB Cluster Tables ............................................................... 5523
29.12.13 Performance Schema Lock Tables .......................................................................... 5526
29.12.14 Performance Schema System Variable Tables ......................................................... 5536
29.12.15 Performance Schema Status Variable Tables ........................................................... 5541
29.12.16 Performance Schema Thread Pool Tables ............................................................... 5542
29.12.17 Performance Schema Firewall Tables ...................................................................... 5548
29.12.18 Performance Schema Keyring Tables ...................................................................... 5550
29.12.19 Performance Schema Clone Tables ........................................................................ 5551
29.12.20 Performance Schema Summary Tables ................................................................... 5554
29.12.21 Performance Schema Miscellaneous Tables ............................................................ 5583
29.13 Performance Schema Option and Variable Reference ........................................................... 5604
29.14 Performance Schema Command Options ............................................................................. 5607
29.15 Performance Schema System Variables ............................................................................... 5609
29.16 Performance Schema Status Variables ................................................................................ 5629
29.17 The Performance Schema Memory-Allocation Model ............................................................ 5632

29.18 Performance Schema and Plugins ....................................................................................... 5633
29.19 Using the Performance Schema to Diagnose Problems ......................................................... 5633
29.19.1 Query Profiling Using Performance Schema .............................................................. 5635
29.19.2 Obtaining Parent Event Information ........................................................................... 5637
29.20 Restrictions on Performance Schema ................................................................................... 5638
The MySQL Performance Schema is a feature for monitoring MySQL Server execution at a low level. The
Performance Schema has these characteristics:
• The Performance Schema provides a way to inspect internal execution of the server at runtime. It
is implemented using the PERFORMANCE_SCHEMA storage engine and the performance_schema
database. The Performance Schema focuses primarily on performance data. This differs from
INFORMATION_SCHEMA, which serves for inspection of metadata.
• The Performance Schema monitors server events. An “event” is anything the server does that takes time
and has been instrumented so that timing information can be collected. In general, an event could be a
function call, a wait for the operating system, a stage of an SQL statement execution such as parsing or
sorting, or an entire statement or group of statements. Event collection provides access to information
about synchronization calls (such as for mutexes) file and table I/O, table locks, and so forth for the
server and for several storage engines.
• Performance Schema events are distinct from events written to the server's binary log (which describe
data modifications) and Event Scheduler events (which are a type of stored program).
• Performance Schema events are specific to a given instance of the MySQL Server. Performance
Schema tables are considered local to the server, and changes to them are not replicated or written to
the binary log.
• Current events are available, as well as event histories and summaries. This enables you to determine
how many times instrumented activities were performed and how much time they took. Event information
is available to show the activities of specific threads, or activity associated with particular objects such as
a mutex or file.
• The PERFORMANCE_SCHEMA storage engine collects event data using “instrumentation points” in server
source code.
• Collected events are stored in tables in the performance_schema database. These tables can be
queried using SELECT statements like other tables.
• Performance Schema configuration can be modified dynamically by updating tables in the
performance_schema database through SQL statements. Configuration changes affect data collection
immediately.
• Tables in the Performance Schema are in-memory tables that use no persistent on-disk storage. The
contents are repopulated beginning at server startup and discarded at server shutdown.
• Monitoring is available on all platforms supported by MySQL.
Some limitations might apply: The types of timers might vary per platform. Instruments that apply
to storage engines might not be implemented for all storage engines. Instrumentation of each third-
party engine is the responsibility of the engine maintainer. See also Section 29.20, “Restrictions on
Performance Schema”.
• Data collection is implemented by modifying the server source code to add instrumentation. There are no
separate threads associated with the Performance Schema, unlike other features such as replication or
the Event Scheduler.
