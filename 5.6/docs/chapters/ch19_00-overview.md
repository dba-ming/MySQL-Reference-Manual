# Chapter 19 Partitioning — Overview

> Source PDF pages: 3175–3176

Chapter 19 Partitioning
Table of Contents
19.1 Overview of Partitioning in MySQL ......................................................................................... 3149
19.2 Partitioning Types ................................................................................................................. 3152
19.2.1 RANGE Partitioning .................................................................................................... 3154
19.2.2 LIST Partitioning ......................................................................................................... 3158
19.2.3 COLUMNS Partitioning ............................................................................................... 3160
19.2.4 HASH Partitioning ...................................................................................................... 3168
19.2.5 KEY Partitioning ......................................................................................................... 3171
19.2.6 Subpartitioning ........................................................................................................... 3173
19.2.7 How MySQL Partitioning Handles NULL ...................................................................... 3176
19.3 Partition Management ........................................................................................................... 3180
19.3.1 Management of RANGE and LIST Partitions ............................................................... 3181
19.3.2 Management of HASH and KEY Partitions .................................................................. 3187
19.3.3 Exchanging Partitions and Subpartitions with Tables .................................................... 3188
19.3.4 Maintenance of Partitions ........................................................................................... 3194
19.3.5 Obtaining Information About Partitions ......................................................................... 3195
19.4 Partition Pruning ................................................................................................................... 3197
19.5 Partition Selection ................................................................................................................. 3200
19.6 Restrictions and Limitations on Partitioning ............................................................................ 3206
19.6.1 Partitioning Keys, Primary Keys, and Unique Keys ....................................................... 3214
19.6.2 Partitioning Limitations Relating to Storage Engines ..................................................... 3217
19.6.3 Partitioning Limitations Relating to Functions ............................................................... 3218
19.6.4 Partitioning and Locking ............................................................................................. 3220
This chapter discusses MySQL's implementation of user-defined partitioning. You can determine whether
your MySQL Server supports partitioning by checking the output of the SHOW PLUGINS statement, like
this:
Note
Previous versions of MySQL had the have_partitioning variable, which was
deprecated and removed in MySQL 5.6.1.
mysql> SHOW PLUGINS;
+------------+----------+----------------+---------+---------+
| Name       | Status   | Type           | Library | License |
+------------+----------+----------------+---------+---------+
| binlog     | ACTIVE   | STORAGE ENGINE | NULL    | GPL     |
| partition  | ACTIVE   | STORAGE ENGINE | NULL    | GPL     |
| ARCHIVE    | ACTIVE   | STORAGE ENGINE | NULL    | GPL     |
| BLACKHOLE  | ACTIVE   | STORAGE ENGINE | NULL    | GPL     |
| CSV        | ACTIVE   | STORAGE ENGINE | NULL    | GPL     |
| FEDERATED  | DISABLED | STORAGE ENGINE | NULL    | GPL     |
| MEMORY     | ACTIVE   | STORAGE ENGINE | NULL    | GPL     |
| InnoDB     | ACTIVE   | STORAGE ENGINE | NULL    | GPL     |
| MRG_MYISAM | ACTIVE   | STORAGE ENGINE | NULL    | GPL     |
| MyISAM     | ACTIVE   | STORAGE ENGINE | NULL    | GPL     |
| ndbcluster | DISABLED | STORAGE ENGINE | NULL    | GPL     |
+------------+----------+----------------+---------+---------+
11 rows in set (0.00 sec)
You can also check the Information Schema PLUGINS table with a query similar to this one:

mysql> SELECT
    ->     PLUGIN_NAME as Name,
    ->     PLUGIN_VERSION as Version,
    ->     PLUGIN_STATUS as Status
    -> FROM INFORMATION_SCHEMA.PLUGINS
    -> WHERE PLUGIN_TYPE='STORAGE ENGINE';
+--------------------+---------+--------+
| Name               | Version | Status |
+--------------------+---------+--------+
| binlog             | 1.0     | ACTIVE |
| CSV                | 1.0     | ACTIVE |
| MEMORY             | 1.0     | ACTIVE |
| MRG_MYISAM         | 1.0     | ACTIVE |
| MyISAM             | 1.0     | ACTIVE |
| PERFORMANCE_SCHEMA | 0.1     | ACTIVE |
| BLACKHOLE          | 1.0     | ACTIVE |
| ARCHIVE            | 3.0     | ACTIVE |
| InnoDB             | 5.6     | ACTIVE |
| partition          | 1.0     | ACTIVE |
+--------------------+---------+--------+
10 rows in set (0.00 sec)
In either case, if you do not see the partition plugin listed with the value ACTIVE for the Status
column in the output (shown in bold text in each of the examples just given), then your version of MySQL
was not built with partitioning support.
MySQL 5.6 Community binaries provided by Oracle include partitioning support. For information about
partitioning support offered in MySQL Enterprise Edition binaries, see Chapter 24, MySQL Enterprise
Edition.
To enable partitioning if you are compiling MySQL 5.6 from source, the build must be configured with the -
DWITH_PARTITION_STORAGE_ENGINE option. For more information, see Section 2.9, “Installing MySQL
from Source”.
If your MySQL binary is built with partitioning support, nothing further needs to be done to enable it (for
example, no special entries are required in your my.cnf file).
If you want to disable partitioning support, you can start the MySQL Server with the --skip-partition
option. When partitioning support is disabled, you can see any existing partitioned tables and drop them
(although doing this is not advised), but you cannot otherwise manipulate them or access their data.
See Section 19.1, “Overview of Partitioning in MySQL”, for an introduction to partitioning and partitioning
concepts.
MySQL supports several types of partitioning as well as subpartitioning; see Section 19.2, “Partitioning
Types”, and Section 19.2.6, “Subpartitioning”.
Section 19.3, “Partition Management”, covers methods of adding, removing, and altering partitions in
existing partitioned tables.
Section 19.3.4, “Maintenance of Partitions”, discusses table maintenance commands for use with
partitioned tables.
The PARTITIONS table in the INFORMATION_SCHEMA database provides information about partitions and
partitioned tables. See Section 21.3.14, “The INFORMATION_SCHEMA PARTITIONS Table”, for more
information; for some examples of queries against this table, see Section 19.2.7, “How MySQL Partitioning
Handles NULL”.
For known issues with partitioning in MySQL 5.6, see Section 19.6, “Restrictions and Limitations on
Partitioning”.
