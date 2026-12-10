# Chapter 28 INFORMATION_SCHEMA Tables — Overview

> Source PDF pages: 5301–5302

Chapter 28 INFORMATION_SCHEMA Tables
Table of Contents
28.1 Introduction ........................................................................................................................... 5271
28.2 INFORMATION_SCHEMA Table Reference ........................................................................... 5274
28.3 INFORMATION_SCHEMA General Tables ............................................................................. 5277
28.3.1 INFORMATION_SCHEMA General Table Reference ................................................... 5277
28.3.2 The INFORMATION_SCHEMA ADMINISTRABLE_ROLE_AUTHORIZATIONS Table .... 5279
28.3.3 The INFORMATION_SCHEMA APPLICABLE_ROLES Table ........................................ 5280
28.3.4 The INFORMATION_SCHEMA CHARACTER_SETS Table .......................................... 5281
28.3.5 The INFORMATION_SCHEMA CHECK_CONSTRAINTS Table .................................... 5281
28.3.6 The INFORMATION_SCHEMA COLLATIONS Table .................................................... 5282
28.3.7 The INFORMATION_SCHEMA COLLATION_CHARACTER_SET_APPLICABILITY
Table .................................................................................................................................... 5282
28.3.8 The INFORMATION_SCHEMA COLUMNS Table ........................................................ 5283
28.3.9 The INFORMATION_SCHEMA COLUMNS_EXTENSIONS Table ................................. 5286
28.3.10 The INFORMATION_SCHEMA COLUMN_PRIVILEGES Table ................................... 5286
28.3.11 The INFORMATION_SCHEMA COLUMN_STATISTICS Table .................................... 5287
28.3.12 The INFORMATION_SCHEMA ENABLED_ROLES Table .......................................... 5287
28.3.13 The INFORMATION_SCHEMA ENGINES Table ........................................................ 5288
28.3.14 The INFORMATION_SCHEMA EVENTS Table .......................................................... 5289
28.3.15 The INFORMATION_SCHEMA FILES Table .............................................................. 5292
28.3.16 The INFORMATION_SCHEMA KEY_COLUMN_USAGE Table ................................... 5301
28.3.17 The INFORMATION_SCHEMA KEYWORDS Table .................................................... 5302
28.3.18 The INFORMATION_SCHEMA ndb_transid_mysql_connection_map Table ................. 5303
28.3.19 The INFORMATION_SCHEMA OPTIMIZER_TRACE Table ........................................ 5304
28.3.20 The INFORMATION_SCHEMA PARAMETERS Table ................................................ 5304
28.3.21 The INFORMATION_SCHEMA PARTITIONS Table ................................................... 5306
28.3.22 The INFORMATION_SCHEMA PLUGINS Table ........................................................ 5309
28.3.23 The INFORMATION_SCHEMA PROCESSLIST Table ................................................ 5310
28.3.24 The INFORMATION_SCHEMA PROFILING Table ..................................................... 5312
28.3.25 The INFORMATION_SCHEMA REFERENTIAL_CONSTRAINTS Table ....................... 5313
28.3.26 The INFORMATION_SCHEMA RESOURCE_GROUPS Table .................................... 5314
28.3.27 The INFORMATION_SCHEMA ROLE_COLUMN_GRANTS Table .............................. 5315
28.3.28 The INFORMATION_SCHEMA ROLE_ROUTINE_GRANTS Table .............................. 5315
28.3.29 The INFORMATION_SCHEMA ROLE_TABLE_GRANTS Table .................................. 5316
28.3.30 The INFORMATION_SCHEMA ROUTINES Table ...................................................... 5317
28.3.31 The INFORMATION_SCHEMA SCHEMATA Table ..................................................... 5320
28.3.32 The INFORMATION_SCHEMA SCHEMATA_EXTENSIONS Table ............................. 5321
28.3.33 The INFORMATION_SCHEMA SCHEMA_PRIVILEGES Table ................................... 5321
28.3.34 The INFORMATION_SCHEMA STATISTICS Table .................................................... 5322
28.3.35 The INFORMATION_SCHEMA ST_GEOMETRY_COLUMNS Table ............................ 5325
28.3.36 The INFORMATION_SCHEMA ST_SPATIAL_REFERENCE_SYSTEMS Table ............ 5325
28.3.37 The INFORMATION_SCHEMA ST_UNITS_OF_MEASURE Table .............................. 5327
28.3.38 The INFORMATION_SCHEMA TABLES Table .......................................................... 5327
28.3.39 The INFORMATION_SCHEMA TABLES_EXTENSIONS Table ................................... 5331
28.3.40 The INFORMATION_SCHEMA TABLESPACES Table ............................................... 5332
28.3.41 The INFORMATION_SCHEMA TABLESPACES_EXTENSIONS Table ........................ 5332
28.3.42 The INFORMATION_SCHEMA TABLE_CONSTRAINTS Table ................................... 5332
28.3.43 The INFORMATION_SCHEMA TABLE_CONSTRAINTS_EXTENSIONS Table ............ 5333

28.3.44 The INFORMATION_SCHEMA TABLE_PRIVILEGES Table ....................................... 5334
28.3.45 The INFORMATION_SCHEMA TRIGGERS Table ...................................................... 5334
28.3.46 The INFORMATION_SCHEMA USER_ATTRIBUTES Table ....................................... 5336
28.3.47 The INFORMATION_SCHEMA USER_PRIVILEGES Table ........................................ 5338
28.3.48 The INFORMATION_SCHEMA VIEWS Table ............................................................ 5338
28.3.49 The INFORMATION_SCHEMA VIEW_ROUTINE_USAGE Table ................................ 5340
28.3.50 The INFORMATION_SCHEMA VIEW_TABLE_USAGE Table ..................................... 5340
28.4 INFORMATION_SCHEMA InnoDB Tables .............................................................................. 5341
28.4.1 INFORMATION_SCHEMA InnoDB Table Reference .................................................... 5341
28.4.2 The INFORMATION_SCHEMA INNODB_BUFFER_PAGE Table .................................. 5342
28.4.3 The INFORMATION_SCHEMA INNODB_BUFFER_PAGE_LRU Table ......................... 5346
28.4.4 The INFORMATION_SCHEMA INNODB_BUFFER_POOL_STATS Table ..................... 5350
28.4.5 The INFORMATION_SCHEMA INNODB_CACHED_INDEXES Table ............................ 5353
28.4.6 The INFORMATION_SCHEMA INNODB_CMP and INNODB_CMP_RESET Tables ....... 5354
28.4.7 The INFORMATION_SCHEMA INNODB_CMPMEM and INNODB_CMPMEM_RESET
Tables .................................................................................................................................. 5355
28.4.8 The INFORMATION_SCHEMA INNODB_CMP_PER_INDEX and
INNODB_CMP_PER_INDEX_RESET Tables ......................................................................... 5357
28.4.9 The INFORMATION_SCHEMA INNODB_COLUMNS Table .......................................... 5358
28.4.10 The INFORMATION_SCHEMA INNODB_DATAFILES Table ...................................... 5360
28.4.11 The INFORMATION_SCHEMA INNODB_FIELDS Table ............................................. 5360
28.4.12 The INFORMATION_SCHEMA INNODB_FOREIGN Table ......................................... 5361
28.4.13 The INFORMATION_SCHEMA INNODB_FOREIGN_COLS Table .............................. 5362
28.4.14 The INFORMATION_SCHEMA INNODB_FT_BEING_DELETED Table ....................... 5363
28.4.15 The INFORMATION_SCHEMA INNODB_FT_CONFIG Table ...................................... 5363
28.4.16 The INFORMATION_SCHEMA INNODB_FT_DEFAULT_STOPWORD Table .............. 5364
28.4.17 The INFORMATION_SCHEMA INNODB_FT_DELETED Table ................................... 5365
28.4.18 The INFORMATION_SCHEMA INNODB_FT_INDEX_CACHE Table ........................... 5366
28.4.19 The INFORMATION_SCHEMA INNODB_FT_INDEX_TABLE Table ............................ 5368
28.4.20 The INFORMATION_SCHEMA INNODB_INDEXES Table .......................................... 5369
28.4.21 The INFORMATION_SCHEMA INNODB_METRICS Table ......................................... 5371
28.4.22 The INFORMATION_SCHEMA INNODB_SESSION_TEMP_TABLESPACES Table ..... 5373
28.4.23 The INFORMATION_SCHEMA INNODB_TABLES Table ............................................ 5374
28.4.24 The INFORMATION_SCHEMA INNODB_TABLESPACES Table ................................ 5375
28.4.25 The INFORMATION_SCHEMA INNODB_TABLESPACES_BRIEF Table ..................... 5378
28.4.26 The INFORMATION_SCHEMA INNODB_TABLESTATS View .................................... 5379
28.4.27 The INFORMATION_SCHEMA INNODB_TEMP_TABLE_INFO Table ......................... 5380
28.4.28 The INFORMATION_SCHEMA INNODB_TRX Table .................................................. 5381
28.4.29 The INFORMATION_SCHEMA INNODB_VIRTUAL Table .......................................... 5384
28.5 INFORMATION_SCHEMA Thread Pool Tables ...................................................................... 5385
28.5.1 INFORMATION_SCHEMA Thread Pool Table Reference ............................................. 5386
28.5.2 The INFORMATION_SCHEMA TP_THREAD_GROUP_STATE Table ........................... 5386
28.5.3 The INFORMATION_SCHEMA TP_THREAD_GROUP_STATS Table ........................... 5387
28.5.4 The INFORMATION_SCHEMA TP_THREAD_STATE Table ......................................... 5387
28.6 INFORMATION_SCHEMA Connection Control Tables ............................................................ 5387
28.6.1 INFORMATION_SCHEMA Connection Control Table Reference ................................... 5387
28.6.2 The INFORMATION_SCHEMA
CONNECTION_CONTROL_FAILED_LOGIN_ATTEMPTS Table ............................................. 5388
28.7 INFORMATION_SCHEMA MySQL Enterprise Firewall Tables ................................................. 5388
28.7.1 INFORMATION_SCHEMA Firewall Table Reference .................................................... 5388
28.7.2 The INFORMATION_SCHEMA MYSQL_FIREWALL_USERS Table .............................. 5389
28.7.3 The INFORMATION_SCHEMA MYSQL_FIREWALL_WHITELIST Table ....................... 5389
28.8 Extensions to SHOW Statements .......................................................................................... 5389
