# Chapter 29 MySQL Performance Schema — Overview

> Source PDF pages: 5073–5074

Chapter 29 MySQL Performance Schema
Table of Contents
29.1 Performance Schema Quick Start .......................................................................................... 5043
29.2 Performance Schema Build Configuration .............................................................................. 5049
29.3 Performance Schema Startup Configuration ........................................................................... 5050
29.4 Performance Schema Runtime Configuration ......................................................................... 5052
29.4.1 Performance Schema Event Timing ............................................................................ 5052
29.4.2 Performance Schema Event Filtering .......................................................................... 5055
29.4.3 Event Pre-Filtering ...................................................................................................... 5057
29.4.4 Pre-Filtering by Instrument .......................................................................................... 5057
29.4.5 Pre-Filtering by Object ................................................................................................ 5059
29.4.6 Pre-Filtering by Thread ............................................................................................... 5061
29.4.7 Pre-Filtering by Consumer .......................................................................................... 5063
29.4.8 Example Consumer Configurations ............................................................................. 5066
29.4.9 Naming Instruments or Consumers for Filtering Operations .......................................... 5071
29.4.10 Determining What Is Instrumented ............................................................................ 5071
29.5 Performance Schema Queries ............................................................................................... 5072
29.6 Performance Schema Instrument Naming Conventions ........................................................... 5072
29.7 Performance Schema Status Monitoring ................................................................................. 5076
29.8 Performance Schema Atom and Molecule Events ................................................................... 5079
29.9 Performance Schema Tables for Current and Historical Events ............................................... 5080
29.10 Performance Schema Statement Digests and Sampling ........................................................ 5081
29.11 Performance Schema General Table Characteristics ............................................................. 5086
29.12 Performance Schema Table Descriptions ............................................................................. 5087
29.12.1 Performance Schema Table Reference ..................................................................... 5087
29.12.2 Performance Schema Setup Tables .......................................................................... 5091
29.12.3 Performance Schema Instance Tables ...................................................................... 5100
29.12.4 Performance Schema Wait Event Tables ................................................................... 5106
29.12.5 Performance Schema Stage Event Tables ................................................................. 5112
29.12.6 Performance Schema Statement Event Tables .......................................................... 5117
29.12.7 Performance Schema Transaction Tables .................................................................. 5129
29.12.8 Performance Schema Connection Tables .................................................................. 5137
29.12.9 Performance Schema Connection Attribute Tables ..................................................... 5141
29.12.10 Performance Schema User-Defined Variable Tables ................................................. 5145
29.12.11 Performance Schema Replication Tables ................................................................. 5146
29.12.12 Performance Schema NDB Cluster Tables ............................................................... 5170
29.12.13 Performance Schema Lock Tables .......................................................................... 5173
29.12.14 Performance Schema System Variable Tables ......................................................... 5182
29.12.15 Performance Schema Status Variable Tables ........................................................... 5186
29.12.16 Performance Schema Thread Pool Tables ............................................................... 5188
29.12.17 Performance Schema Firewall Tables ...................................................................... 5196
29.12.18 Performance Schema Keyring Tables ...................................................................... 5197
29.12.19 Performance Schema Clone Tables ........................................................................ 5198
29.12.20 Performance Schema Summary Tables ................................................................... 5201
29.12.21 Performance Schema Telemetry Tables .................................................................. 5230
29.12.22 Performance Schema Miscellaneous Tables ............................................................ 5234
29.13 Performance Schema Option and Variable Reference ........................................................... 5254
29.14 Performance Schema Command Options ............................................................................. 5258
29.15 Performance Schema System Variables ............................................................................... 5260
29.16 Performance Schema Status Variables ................................................................................ 5281

29.17 The Performance Schema Memory-Allocation Model ............................................................ 5284
29.18 Performance Schema and Plugins ....................................................................................... 5286
29.19 Using the Performance Schema to Diagnose Problems ......................................................... 5286
29.19.1 Query Profiling Using Performance Schema .............................................................. 5287
29.19.2 Obtaining Parent Event Information ........................................................................... 5289
29.20 Restrictions on Performance Schema ................................................................................... 5290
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
