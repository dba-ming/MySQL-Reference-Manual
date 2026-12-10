# Chapter 25 MySQL Performance Schema — Overview

> Source PDF pages: 4205–4206

Chapter 25 MySQL Performance Schema
Table of Contents
25.1 Performance Schema Quick Start .......................................................................................... 4177
25.2 Performance Schema Build Configuration .............................................................................. 4183
25.3 Performance Schema Startup Configuration ........................................................................... 4184
25.4 Performance Schema Runtime Configuration ......................................................................... 4186
25.4.1 Performance Schema Event Timing ............................................................................ 4187
25.4.2 Performance Schema Event Filtering .......................................................................... 4190
25.4.3 Event Pre-Filtering ...................................................................................................... 4192
25.4.4 Pre-Filtering by Instrument .......................................................................................... 4193
25.4.5 Pre-Filtering by Object ................................................................................................ 4194
25.4.6 Pre-Filtering by Thread ............................................................................................... 4196
25.4.7 Pre-Filtering by Consumer .......................................................................................... 4198
25.4.8 Example Consumer Configurations ............................................................................. 4201
25.4.9 Naming Instruments or Consumers for Filtering Operations .......................................... 4206
25.4.10 Determining What Is Instrumented ............................................................................ 4207
25.5 Performance Schema Queries ............................................................................................... 4207
25.6 Performance Schema Instrument Naming Conventions ........................................................... 4208
25.7 Performance Schema Status Monitoring ................................................................................. 4211
25.8 Performance Schema Atom and Molecule Events ................................................................... 4214
25.9 Performance Schema Tables for Current and Historical Events ............................................... 4215
25.10 Performance Schema Statement Digests ............................................................................. 4216
25.11 Performance Schema General Table Characteristics ............................................................. 4220
25.12 Performance Schema Table Descriptions ............................................................................. 4221
25.12.1 Performance Schema Table Reference ..................................................................... 4221
25.12.2 Performance Schema Setup Tables .......................................................................... 4225
25.12.3 Performance Schema Instance Tables ...................................................................... 4230
25.12.4 Performance Schema Wait Event Tables ................................................................... 4235
25.12.5 Performance Schema Stage Event Tables ................................................................. 4241
25.12.6 Performance Schema Statement Event Tables .......................................................... 4247
25.12.7 Performance Schema Transaction Tables .................................................................. 4258
25.12.8 Performance Schema Connection Tables .................................................................. 4266
25.12.9 Performance Schema Connection Attribute Tables ..................................................... 4269
25.12.10 Performance Schema User-Defined Variable Tables ................................................. 4272
25.12.11 Performance Schema Replication Tables ................................................................. 4273
25.12.12 Performance Schema Lock Tables .......................................................................... 4284
25.12.13 Performance Schema System Variable Tables ......................................................... 4288
25.12.14 Performance Schema Status Variable Tables ........................................................... 4289
25.12.15 Performance Schema Summary Tables ................................................................... 4291
25.12.16 Performance Schema Miscellaneous Tables ............................................................ 4311
25.13 Performance Schema Option and Variable Reference ........................................................... 4323
25.14 Performance Schema Command Options ............................................................................. 4327
25.15 Performance Schema System Variables ............................................................................... 4328
25.16 Performance Schema Status Variables ................................................................................ 4346
25.17 The Performance Schema Memory-Allocation Model ............................................................ 4349
25.18 Performance Schema and Plugins ....................................................................................... 4350
25.19 Using the Performance Schema to Diagnose Problems ......................................................... 4350
25.19.1 Query Profiling Using Performance Schema .............................................................. 4351
25.20 Migrating to Performance Schema System and Status Variable Tables .................................. 4353
25.21 Restrictions on Performance Schema ................................................................................... 4355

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
party engine is the responsibility of the engine maintainer. See also Section 25.21, “Restrictions on
Performance Schema”.
• Data collection is implemented by modifying the server source code to add instrumentation. There are no
separate threads associated with the Performance Schema, unlike other features such as replication or
the Event Scheduler.
The Performance Schema is intended to provide access to useful information about server execution while
having minimal impact on server performance. The implementation follows these design goals:
• Activating the Performance Schema causes no changes in server behavior. For example, it does
not cause thread scheduling to change, and it does not cause query execution plans (as shown by
EXPLAIN) to change.
