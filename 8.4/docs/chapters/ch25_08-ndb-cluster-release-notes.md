# 25.8 NDB Cluster Release Notes

> Chapter: Chapter 25 MySQL NDB Cluster 8.4 | Source PDF pages: 4840–4840

NDB$source_server_id: 1
NDB$count           : 1
NDB$OP_TYPE         : WRITE_ROW
NDB$CFT_CAUSE       : DATA_IN_CONFLICT
a                   : 3
1 row in set (0.00 sec)
As we saw earlier, no other rows inserted on the source were rejected by the replica, only those rows
having a lesser timestamp value than the rows in conflict on the replica.

## 25.8 NDB Cluster Release Notes

Changes in NDB Cluster releases are documented separately from this reference manual; you can find
release notes for NDB Cluster 8.4 NDB 8.4 Release Notes.
You can obtain release notes for older versions of NDB Cluster from NDB Cluster Release Notes.
