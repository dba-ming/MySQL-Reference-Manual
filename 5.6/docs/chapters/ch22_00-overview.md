# Chapter 22 MySQL Performance Schema — Overview

> Source PDF pages: 3389–3390

Chapter 22 MySQL Performance Schema
Table of Contents
22.1 Performance Schema Quick Start .......................................................................................... 3363
22.2 Performance Schema Build Configuration .............................................................................. 3369
22.3 Performance Schema Startup Configuration ........................................................................... 3370
22.4 Performance Schema Runtime Configuration ......................................................................... 3372
22.4.1 Performance Schema Event Timing ............................................................................ 3373
22.4.2 Performance Schema Event Filtering .......................................................................... 3376
22.4.3 Event Pre-Filtering ...................................................................................................... 3378
22.4.4 Pre-Filtering by Instrument .......................................................................................... 3379
22.4.5 Pre-Filtering by Object ................................................................................................ 3380
22.4.6 Pre-Filtering by Thread ............................................................................................... 3382
22.4.7 Pre-Filtering by Consumer .......................................................................................... 3383
22.4.8 Example Consumer Configurations ............................................................................. 3385
22.4.9 Naming Instruments or Consumers for Filtering Operations .......................................... 3390
22.4.10 Determining What Is Instrumented ............................................................................ 3391
22.5 Performance Schema Queries ............................................................................................... 3391
22.6 Performance Schema Instrument Naming Conventions ........................................................... 3392
22.7 Performance Schema Status Monitoring ................................................................................. 3394
22.8 Performance Schema Atom and Molecule Events ................................................................... 3398
22.9 Performance Schema Tables for Current and Historical Events ............................................... 3398
22.10 Performance Schema Statement Digests ............................................................................. 3399
22.11 Performance Schema General Table Characteristics ............................................................. 3403
22.12 Performance Schema Table Descriptions ............................................................................. 3404
22.12.1 Performance Schema Table Reference ..................................................................... 3404
22.12.2 Performance Schema Setup Tables .......................................................................... 3406
22.12.3 Performance Schema Instance Tables ...................................................................... 3411
22.12.4 Performance Schema Wait Event Tables ................................................................... 3416
22.12.5 Performance Schema Stage Event Tables ................................................................. 3421
22.12.6 Performance Schema Statement Event Tables .......................................................... 3425
22.12.7 Performance Schema Connection Tables .................................................................. 3433
22.12.8 Performance Schema Connection Attribute Tables ..................................................... 3436
22.12.9 Performance Schema Summary Tables ..................................................................... 3439
22.12.10 Performance Schema Miscellaneous Tables ............................................................ 3452
22.13 Performance Schema Option and Variable Reference ........................................................... 3460
22.14 Performance Schema Command Options ............................................................................. 3463
22.15 Performance Schema System Variables ............................................................................... 3464
22.16 Performance Schema Status Variables ................................................................................ 3476
22.17 Performance Schema and Plugins ....................................................................................... 3479
22.18 Using the Performance Schema to Diagnose Problems ......................................................... 3479
22.18.1 Query Profiling Using Performance Schema .............................................................. 3480
22.19 Restrictions on Performance Schema ................................................................................... 3482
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
party engine is the responsibility of the engine maintainer. See also Section 22.19, “Restrictions on
Performance Schema”.
• Data collection is implemented by modifying the server source code to add instrumentation. There are no
separate threads associated with the Performance Schema, unlike other features such as replication or
the Event Scheduler.
The Performance Schema is intended to provide access to useful information about server execution while
having minimal impact on server performance. The implementation follows these design goals:
• Activating the Performance Schema causes no changes in server behavior. For example, it does
not cause thread scheduling to change, and it does not cause query execution plans (as shown by
EXPLAIN) to change.
• No memory allocation is done beyond that which occurs during server startup. By using early allocation
of structures with a fixed size, it is never necessary to resize or reallocate them, which is critical for
achieving good runtime performance.
• Server monitoring occurs continuously and unobtrusively with very little overhead. Activating the
Performance Schema does not make the server unusable.
• The parser is unchanged. There are no new keywords or statements.
