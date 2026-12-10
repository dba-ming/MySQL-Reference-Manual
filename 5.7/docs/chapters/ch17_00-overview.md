# Chapter 17 Group Replication — Overview

> Source PDF pages: 3171–3171

Chapter 17 Group Replication
Table of Contents
17.1 Group Replication Background .............................................................................................. 3142
17.1.1 Replication Technologies ............................................................................................ 3143
17.1.2 Group Replication Use Cases ..................................................................................... 3145
17.1.3 Group Replication Details ........................................................................................... 3146
17.2 Getting Started ...................................................................................................................... 3148
17.2.1 Deploying Group Replication in Single-Primary Mode ................................................... 3148
17.2.2 Deploying Group Replication Locally ........................................................................... 3159
17.3 Requirements and Limitations ................................................................................................ 3160
17.3.1 Group Replication Requirements ................................................................................. 3160
17.3.2 Group Replication Limitations ...................................................................................... 3162
17.4 Monitoring Group Replication ................................................................................................. 3164
17.4.1 Group Replication Server States ................................................................................. 3165
17.4.2 The replication_group_members Table ........................................................................ 3166
17.4.3 The replication_group_member_stats Table ................................................................. 3166
17.5 Group Replication Operations ................................................................................................ 3167
17.5.1 Deploying in Multi-Primary or Single-Primary Mode ...................................................... 3167
17.5.2 Tuning Recovery ........................................................................................................ 3169
17.5.3 Network Partitioning ................................................................................................... 3170
17.5.4 Restarting a Group ..................................................................................................... 3175
17.5.5 Using MySQL Enterprise Backup with Group Replication .............................................. 3177
17.6 Group Replication Security .................................................................................................... 3182
17.6.1 Group Replication IP Address Allowlisting ................................................................... 3182
17.6.2 Group Replication Secure Socket Layer (SSL) Support ................................................ 3184
17.6.3 Group Replication and Virtual Private Networks (VPNs) ............................................... 3186
17.7 Group Replication Variables .................................................................................................. 3186
17.7.1 Group Replication System Variables ........................................................................... 3187
17.7.2 Group Replication Status Variables ............................................................................. 3207
17.8 Frequently Asked Questions .................................................................................................. 3207
17.9 Group Replication Technical Details ....................................................................................... 3211
17.9.1 Group Replication Plugin Architecture ......................................................................... 3211
17.9.2 The Group ................................................................................................................. 3213
17.9.3 Data Manipulation Statements .................................................................................... 3213
17.9.4 Data Definition Statements ......................................................................................... 3213
17.9.5 Distributed Recovery .................................................................................................. 3214
17.9.6 Observability .............................................................................................................. 3221
17.9.7 Group Replication Performance .................................................................................. 3221
This chapter explains MySQL Group Replication and how to install, configure and monitor groups. MySQL
Group Replication is a MySQL Server plugin that enables you to create elastic, highly-available, fault-
tolerant replication topologies.
Groups can operate in a single-primary mode with automatic primary election, where only one server
accepts updates at a time. Alternatively, for more advanced users, groups can be deployed in multi-primary
mode, where all servers can accept updates, even if they are issued concurrently.
There is a built-in group membership service that keeps the view of the group consistent and available
for all servers at any given point in time. Servers can leave and join the group and the view is updated
