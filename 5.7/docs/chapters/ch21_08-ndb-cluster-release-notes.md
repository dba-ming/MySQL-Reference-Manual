# 21.8 NDB Cluster Release Notes

> Chapter: Chapter 21 MySQL NDB Cluster 7.5 and NDB Cluster 7.6 | Source PDF pages: 3978–3978

mysql> SELECT id, NDB$OP_TYPE, NDB$CFT_CAUSE FROM employee$EX;
+-------+-------------+-------------------+
| id    | NDB$OP_TYPE | NDB$CFT_CAUSE     |
+-------+-------------+-------------------+
...
| 998   | READ_ROW    | TRANS_IN_CONFLICT |
| 999   | READ_ROW    | TRANS_IN_CONFLICT |
| 1000  | READ_ROW    | TRANS_IN_CONFLICT |
...
+-------+-------------+-------------------+
Read tracking is performed on the basis of existing rows only. A read based on a given condition track
conflicts only of any rows that are found and not of any rows that are inserted in an interleaved transaction.
This is similar to how exclusive row locking is performed in a single instance of NDB Cluster.

## 21.8 NDB Cluster Release Notes

Changes in NDB Cluster releases are documented separately from this reference manual; you can find
release notes for the changes in each NDB Cluster 7.5 release at NDB 7.5 Release Notes, and for each
NDB Cluster 7.6 release at NDB 7.6 Release Notes.
You can obtain release notes for older versions of NDB Cluster from NDB Cluster Release Notes.
