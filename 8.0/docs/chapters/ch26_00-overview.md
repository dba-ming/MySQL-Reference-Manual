# Chapter 26 Partitioning — Overview

> Source PDF pages: 5189–5189

Chapter 26 Partitioning
Table of Contents
26.1 Overview of Partitioning in MySQL ......................................................................................... 5158
26.2 Partitioning Types ................................................................................................................. 5161
26.2.1 RANGE Partitioning .................................................................................................... 5163
26.2.2 LIST Partitioning ......................................................................................................... 5167
26.2.3 COLUMNS Partitioning ............................................................................................... 5169
26.2.4 HASH Partitioning ...................................................................................................... 5177
26.2.5 KEY Partitioning ......................................................................................................... 5180
26.2.6 Subpartitioning ........................................................................................................... 5182
26.2.7 How MySQL Partitioning Handles NULL ...................................................................... 5183
26.3 Partition Management ........................................................................................................... 5188
26.3.1 Management of RANGE and LIST Partitions ............................................................... 5189
26.3.2 Management of HASH and KEY Partitions .................................................................. 5195
26.3.3 Exchanging Partitions and Subpartitions with Tables .................................................... 5196
26.3.4 Maintenance of Partitions ........................................................................................... 5204
26.3.5 Obtaining Information About Partitions ......................................................................... 5205
26.4 Partition Pruning ................................................................................................................... 5207
26.5 Partition Selection ................................................................................................................. 5210
26.6 Restrictions and Limitations on Partitioning ............................................................................ 5216
26.6.1 Partitioning Keys, Primary Keys, and Unique Keys ....................................................... 5222
26.6.2 Partitioning Limitations Relating to Storage Engines ..................................................... 5226
26.6.3 Partitioning Limitations Relating to Functions ............................................................... 5227
This chapter discusses user-defined partitioning.
Note
Table partitioning differs from partitioning as used by window functions. For
information about window functions, see Section 14.20, “Window Functions”.
In MySQL 8.0, partitioning support is provided by the InnoDB and NDB storage engines.
MySQL 8.0 does not currently support partitioning of tables using any storage engine other than InnoDB
or NDB, such as MyISAM. An attempt to create a partitioned tables using a storage engine that does not
supply native partitioning support fails with ER_CHECK_NOT_IMPLEMENTED.
If you are compiling MySQL 8.0 from source, configuring the build with InnoDB support is sufficient to
produce binaries with partition support for InnoDB tables. For more information, see Section 2.8, “Installing
MySQL from Source”.
Nothing further needs to be done to enable partitioning support by InnoDB (for example, no special entries
are required in the my.cnf file).
It is not possible to disable partitioning support by the InnoDB storage engine.
See Section 26.1, “Overview of Partitioning in MySQL”, for an introduction to partitioning and partitioning
concepts.
Several types of partitioning are supported, as well as subpartitioning; see Section 26.2, “Partitioning
Types”, and Section 26.2.6, “Subpartitioning”.
