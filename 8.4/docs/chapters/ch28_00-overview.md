# Chapter 28 INFORMATION_SCHEMA Tables — Overview

> Source PDF pages: 4953–4954

Chapter 28 INFORMATION_SCHEMA Tables
Table of Contents
28.1 Introduction ........................................................................................................................... 4923
28.2 INFORMATION_SCHEMA Table Reference ........................................................................... 4926
28.3 INFORMATION_SCHEMA General Tables ............................................................................. 4929
28.3.1 INFORMATION_SCHEMA General Table Reference ................................................... 4929
28.3.2 The INFORMATION_SCHEMA ADMINISTRABLE_ROLE_AUTHORIZATIONS Table .... 4931
28.3.3 The INFORMATION_SCHEMA APPLICABLE_ROLES Table ........................................ 4932
28.3.4 The INFORMATION_SCHEMA CHARACTER_SETS Table .......................................... 4932
28.3.5 The INFORMATION_SCHEMA CHECK_CONSTRAINTS Table .................................... 4933
28.3.6 The INFORMATION_SCHEMA COLLATIONS Table .................................................... 4933
28.3.7 The INFORMATION_SCHEMA COLLATION_CHARACTER_SET_APPLICABILITY
Table .................................................................................................................................... 4934
28.3.8 The INFORMATION_SCHEMA COLUMNS Table ........................................................ 4934
28.3.9 The INFORMATION_SCHEMA COLUMNS_EXTENSIONS Table ................................. 4937
28.3.10 The INFORMATION_SCHEMA COLUMN_PRIVILEGES Table ................................... 4938
28.3.11 The INFORMATION_SCHEMA COLUMN_STATISTICS Table .................................... 4939
28.3.12 The INFORMATION_SCHEMA ENABLED_ROLES Table .......................................... 4939
28.3.13 The INFORMATION_SCHEMA ENGINES Table ........................................................ 4940
28.3.14 The INFORMATION_SCHEMA EVENTS Table .......................................................... 4941
28.3.15 The INFORMATION_SCHEMA FILES Table .............................................................. 4944
28.3.16 The INFORMATION_SCHEMA KEY_COLUMN_USAGE Table ................................... 4950
28.3.17 The INFORMATION_SCHEMA KEYWORDS Table .................................................... 4952
28.3.18 The INFORMATION_SCHEMA ndb_transid_mysql_connection_map Table ................. 4952
28.3.19 The INFORMATION_SCHEMA OPTIMIZER_TRACE Table ........................................ 4953
28.3.20 The INFORMATION_SCHEMA PARAMETERS Table ................................................ 4954
28.3.21 The INFORMATION_SCHEMA PARTITIONS Table ................................................... 4955
28.3.22 The INFORMATION_SCHEMA PLUGINS Table ........................................................ 4959
28.3.23 The INFORMATION_SCHEMA PROCESSLIST Table ................................................ 4960
28.3.24 The INFORMATION_SCHEMA PROFILING Table ..................................................... 4962
28.3.25 The INFORMATION_SCHEMA REFERENTIAL_CONSTRAINTS Table ....................... 4963
28.3.26 The INFORMATION_SCHEMA RESOURCE_GROUPS Table .................................... 4964
28.3.27 The INFORMATION_SCHEMA ROLE_COLUMN_GRANTS Table .............................. 4964
28.3.28 The INFORMATION_SCHEMA ROLE_ROUTINE_GRANTS Table .............................. 4965
28.3.29 The INFORMATION_SCHEMA ROLE_TABLE_GRANTS Table .................................. 4966
28.3.30 The INFORMATION_SCHEMA ROUTINES Table ...................................................... 4967
28.3.31 The INFORMATION_SCHEMA SCHEMATA Table ..................................................... 4969
28.3.32 The INFORMATION_SCHEMA SCHEMATA_EXTENSIONS Table ............................. 4970
28.3.33 The INFORMATION_SCHEMA SCHEMA_PRIVILEGES Table ................................... 4971
28.3.34 The INFORMATION_SCHEMA STATISTICS Table .................................................... 4972
28.3.35 The INFORMATION_SCHEMA ST_GEOMETRY_COLUMNS Table ............................ 4974
28.3.36 The INFORMATION_SCHEMA ST_SPATIAL_REFERENCE_SYSTEMS Table ............ 4975
28.3.37 The INFORMATION_SCHEMA ST_UNITS_OF_MEASURE Table .............................. 4977
28.3.38 The INFORMATION_SCHEMA TABLES Table .......................................................... 4977
28.3.39 The INFORMATION_SCHEMA TABLES_EXTENSIONS Table ................................... 4981
28.3.40 The INFORMATION_SCHEMA TABLESPACES_EXTENSIONS Table ........................ 4981
28.3.41 The INFORMATION_SCHEMA TABLE_CONSTRAINTS Table ................................... 4982
28.3.42 The INFORMATION_SCHEMA TABLE_CONSTRAINTS_EXTENSIONS Table ............ 4982
28.3.43 The INFORMATION_SCHEMA TABLE_PRIVILEGES Table ....................................... 4983

28.3.44 The INFORMATION_SCHEMA TRIGGERS Table ...................................................... 4984
28.3.45 The INFORMATION_SCHEMA USER_ATTRIBUTES Table ....................................... 4986
28.3.46 The INFORMATION_SCHEMA USER_PRIVILEGES Table ........................................ 4987
28.3.47 The INFORMATION_SCHEMA VIEWS Table ............................................................ 4988
28.3.48 The INFORMATION_SCHEMA VIEW_ROUTINE_USAGE Table ................................ 4989
28.3.49 The INFORMATION_SCHEMA VIEW_TABLE_USAGE Table ..................................... 4990
28.4 INFORMATION_SCHEMA InnoDB Tables .............................................................................. 4990
28.4.1 INFORMATION_SCHEMA InnoDB Table Reference .................................................... 4991
28.4.2 The INFORMATION_SCHEMA INNODB_BUFFER_PAGE Table .................................. 4992
28.4.3 The INFORMATION_SCHEMA INNODB_BUFFER_PAGE_LRU Table ......................... 4995
28.4.4 The INFORMATION_SCHEMA INNODB_BUFFER_POOL_STATS Table ..................... 4999
28.4.5 The INFORMATION_SCHEMA INNODB_CACHED_INDEXES Table ............................ 5002
28.4.6 The INFORMATION_SCHEMA INNODB_CMP and INNODB_CMP_RESET Tables ....... 5003
28.4.7 The INFORMATION_SCHEMA INNODB_CMPMEM and INNODB_CMPMEM_RESET
Tables .................................................................................................................................. 5005
28.4.8 The INFORMATION_SCHEMA INNODB_CMP_PER_INDEX and
INNODB_CMP_PER_INDEX_RESET Tables ......................................................................... 5006
28.4.9 The INFORMATION_SCHEMA INNODB_COLUMNS Table .......................................... 5008
28.4.10 The INFORMATION_SCHEMA INNODB_DATAFILES Table ...................................... 5009
28.4.11 The INFORMATION_SCHEMA INNODB_FIELDS Table ............................................. 5010
28.4.12 The INFORMATION_SCHEMA INNODB_FOREIGN Table ......................................... 5010
28.4.13 The INFORMATION_SCHEMA INNODB_FOREIGN_COLS Table .............................. 5011
28.4.14 The INFORMATION_SCHEMA INNODB_FT_BEING_DELETED Table ....................... 5012
28.4.15 The INFORMATION_SCHEMA INNODB_FT_CONFIG Table ...................................... 5013
28.4.16 The INFORMATION_SCHEMA INNODB_FT_DEFAULT_STOPWORD Table .............. 5014
28.4.17 The INFORMATION_SCHEMA INNODB_FT_DELETED Table ................................... 5015
28.4.18 The INFORMATION_SCHEMA INNODB_FT_INDEX_CACHE Table ........................... 5016
28.4.19 The INFORMATION_SCHEMA INNODB_FT_INDEX_TABLE Table ............................ 5017
28.4.20 The INFORMATION_SCHEMA INNODB_INDEXES Table .......................................... 5019
28.4.21 The INFORMATION_SCHEMA INNODB_METRICS Table ......................................... 5020
28.4.22 The INFORMATION_SCHEMA INNODB_SESSION_TEMP_TABLESPACES Table ..... 5022
28.4.23 The INFORMATION_SCHEMA INNODB_TABLES Table ............................................ 5023
28.4.24 The INFORMATION_SCHEMA INNODB_TABLESPACES Table ................................ 5025
28.4.25 The INFORMATION_SCHEMA INNODB_TABLESPACES_BRIEF Table ..................... 5027
28.4.26 The INFORMATION_SCHEMA INNODB_TABLESTATS View .................................... 5028
28.4.27 The INFORMATION_SCHEMA INNODB_TEMP_TABLE_INFO Table ......................... 5030
28.4.28 The INFORMATION_SCHEMA INNODB_TRX Table .................................................. 5030
28.4.29 The INFORMATION_SCHEMA INNODB_VIRTUAL Table .......................................... 5033
28.5 INFORMATION_SCHEMA Thread Pool Tables ...................................................................... 5035
28.5.1 INFORMATION_SCHEMA Thread Pool Table Reference ............................................. 5035
28.5.2 The INFORMATION_SCHEMA TP_THREAD_GROUP_STATE Table ........................... 5035
28.5.3 The INFORMATION_SCHEMA TP_THREAD_GROUP_STATS Table ........................... 5036
28.5.4 The INFORMATION_SCHEMA TP_THREAD_STATE Table ......................................... 5036
28.6 INFORMATION_SCHEMA Connection Control Tables ............................................................ 5037
28.6.1 INFORMATION_SCHEMA Connection Control Table Reference ................................... 5037
28.6.2 The INFORMATION_SCHEMA
CONNECTION_CONTROL_FAILED_LOGIN_ATTEMPTS Table ............................................. 5037
28.7 INFORMATION_SCHEMA MySQL Enterprise Firewall Tables ................................................. 5038
28.7.1 INFORMATION_SCHEMA Firewall Table Reference .................................................... 5038
28.7.2 The INFORMATION_SCHEMA MYSQL_FIREWALL_USERS Table .............................. 5038
28.7.3 The INFORMATION_SCHEMA MYSQL_FIREWALL_WHITELIST Table ....................... 5038
28.8 Extensions to SHOW Statements .......................................................................................... 5039
