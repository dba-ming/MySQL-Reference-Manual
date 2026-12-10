# Chapter 17 Replication — Overview

> Source PDF pages: 2439–2439

Chapter 17 Replication
Table of Contents
17.1 Replication Configuration ....................................................................................................... 2412
17.1.1 How to Set Up Replication .......................................................................................... 2413
17.1.2 Replication Formats .................................................................................................... 2423
17.1.3 Replication with Global Transaction Identifiers ............................................................. 2431
17.1.4 Replication and Binary Logging Options and Variables ................................................. 2440
17.1.5 Common Replication Administration Tasks .................................................................. 2506
17.2 Replication Implementation .................................................................................................... 2508
17.2.1 Replication Threads .................................................................................................... 2509
17.2.2 Relay Log and Replication Metadata Repositories ........................................................ 2512
17.2.3 How Servers Evaluate Replication Filtering Rules ........................................................ 2518
17.3 Replication Solutions ............................................................................................................. 2524
17.3.1 Using Replication for Backups .................................................................................... 2524
17.3.2 Handling an Unexpected Halt of a Replica Server ........................................................ 2528
17.3.3 Using Replication with Different Source and Replica Storage Engines ........................... 2530
17.3.4 Using Replication for Scale-Out .................................................................................. 2531
17.3.5 Replicating Different Databases to Different Replicas ................................................... 2533
17.3.6 Improving Replication Performance ............................................................................. 2534
17.3.7 Switching Sources During Failover .............................................................................. 2536
17.3.8 Setting Up Replication to Use Encrypted Connections .................................................. 2538
17.3.9 Semisynchronous Replication ..................................................................................... 2540
17.3.10 Delayed Replication .................................................................................................. 2544
17.4 Replication Notes and Tips .................................................................................................... 2545
17.4.1 Replication Features and Issues ................................................................................. 2545
17.4.2 Replication Compatibility Between MySQL Versions ..................................................... 2569
17.4.3 Upgrading a Replication Setup .................................................................................... 2570
17.4.4 Troubleshooting Replication ........................................................................................ 2572
17.4.5 How to Report Replication Bugs or Problems .............................................................. 2573
Replication enables data from one MySQL database server (the source) to be replicated to one or more
MySQL database servers (the replicas). Replication is asynchronous by default, therefore replicas do not
need to be connected permanently to receive updates from the source. This means that updates can occur
over long-distance connections and even over temporary or intermittent connections such as a dial-up
service. Depending on the configuration, you can replicate all databases, selected databases, or even
selected tables within a database.
For answers to some questions often asked by those who are new to MySQL Replication, see
Section A.14, “MySQL 5.6 FAQ: Replication”.
Advantages of replication in MySQL include:
• Scale-out solutions - spreading the load among multiple replicas to improve performance. In this
environment, all writes and updates must take place on the replication source server. Reads, however,
may take place on one or more replicas. This model can improve the performance of writes (since the
source is dedicated to updates), while dramatically increasing read speed across an increasing number
of replicas.
• Data security - because data is replicated to the replica, and the replica can pause the replication
process, it is possible to run backup services on the replica without corrupting the corresponding data on
the source.
