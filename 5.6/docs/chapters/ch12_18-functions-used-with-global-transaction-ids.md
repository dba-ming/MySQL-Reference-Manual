# 12.18 Functions Used with Global Transaction IDs

> Chapter: Chapter 12 Functions and Operators | Source PDF pages: 1633–1634

• Contains(g1, g2)
MBRContains() and Contains() are synonyms. For more information, see the description of
MBRContains().
• Disjoint(g1, g2)
MBRDisjoint() and Disjoint() are synonyms. For more information, see the description of
MBRDisjoint().
• Equals(g1, g2)
Returns 1 or 0 to indicate whether g1 is spatially equal to g2.
• Intersects(g1, g2)
MBRIntersects() and Intersects() are synonyms. For more information, see the description of
MBRIntersects().
• Overlaps(g1, g2)
MBROverlaps() and Overlaps() are synonyms. For more information, see the description of
MBROverlaps().
• Within(g1, g2)
MBRWithin() and Within() are synonyms. For more information, see the description of
MBRWithin().

## 12.18 Functions Used with Global Transaction IDs

The functions described in this section are used with GTID-based replication. It is important to keep in mind
that all of these functions take string representations of GTID sets as arguments—as such, the GTID sets
must always be quoted when used with them.
The union of two GTID sets is simply their representations as strings, joined together with an interposed
comma. In other words, you can define a very simple function for obtaining the union of two GTID sets,
similar to that created here:
CREATE FUNCTION GTID_UNION(g1 TEXT, g2 TEXT)
    RETURNS TEXT DETERMINISTIC
    RETURN CONCAT(g1,',',g2);
For more information about GTIDs and how these GTID functions are used in practice, see Section 17.1.3,
“Replication with Global Transaction Identifiers”.
Table 12.22 GTID Functions
Name
Description
Deprecated
GTID_SUBSET()
Return true if all GTIDs in subset
are also in set; otherwise false.
GTID_SUBTRACT()
Return all GTIDs in set that are
not in subset.
SQL_THREAD_WAIT_AFTER_GTIDS()
Obsolete. Use
WAIT_FOR_EXECUTED_GTID_SET().
Yes
WAIT_UNTIL_SQL_THREAD_AFTER_GTIDS()
Use
WAIT_FOR_EXECUTED_GTID_SET().

• GTID_SUBSET(subset,set)
Given two sets of global transaction IDs subset and set, returns true (1) if all GTIDs in subset are
also in set. Returns false (0) otherwise.
The GTID sets used with this function are represented as strings, as shown in the following examples:
mysql> SELECT GTID_SUBSET('3E11FA47-71CA-11E1-9E33-C80AA9429562:23',
    ->     '3E11FA47-71CA-11E1-9E33-C80AA9429562:21-57')\G
*************************** 1. row ***************************
GTID_SUBSET('3E11FA47-71CA-11E1-9E33-C80AA9429562:23',
    '3E11FA47-71CA-11E1-9E33-C80AA9429562:21-57'): 1
1 row in set (0.00 sec)
mysql> SELECT GTID_SUBSET('3E11FA47-71CA-11E1-9E33-C80AA9429562:23-25',
    ->     '3E11FA47-71CA-11E1-9E33-C80AA9429562:21-57')\G
*************************** 1. row ***************************
GTID_SUBSET('3E11FA47-71CA-11E1-9E33-C80AA9429562:23-25',
    '3E11FA47-71CA-11E1-9E33-C80AA9429562:21-57'): 1
1 row in set (0.00 sec)
mysql> SELECT GTID_SUBSET('3E11FA47-71CA-11E1-9E33-C80AA9429562:20-25',
    ->     '3E11FA47-71CA-11E1-9E33-C80AA9429562:21-57')\G
*************************** 1. row ***************************
GTID_SUBSET('3E11FA47-71CA-11E1-9E33-C80AA9429562:20-25',
    '3E11FA47-71CA-11E1-9E33-C80AA9429562:21-57'): 0
1 row in set (0.00 sec)
• GTID_SUBTRACT(set,subset)
Given two sets of global transaction IDs subset and set, returns only those GTIDs from set that are
not in subset.
All GTID sets used with this function are represented as strings and must be quoted, as shown in these
examples:
mysql> SELECT GTID_SUBTRACT('3E11FA47-71CA-11E1-9E33-C80AA9429562:21-57',
    ->     '3E11FA47-71CA-11E1-9E33-C80AA9429562:21')\G
*************************** 1. row ***************************
GTID_SUBTRACT('3E11FA47-71CA-11E1-9E33-C80AA9429562:21-57',
    '3E11FA47-71CA-11E1-9E33-C80AA9429562:21'): 3e11fa47-71ca-11e1-9e33-c80aa9429562:22-57
1 row in set (0.00 sec)
mysql> SELECT GTID_SUBTRACT('3E11FA47-71CA-11E1-9E33-C80AA9429562:21-57',
    ->     '3E11FA47-71CA-11E1-9E33-C80AA9429562:20-25')\G
*************************** 1. row ***************************
GTID_SUBTRACT('3E11FA47-71CA-11E1-9E33-C80AA9429562:21-57',
    '3E11FA47-71CA-11E1-9E33-C80AA9429562:20-25'): 3e11fa47-71ca-11e1-9e33-c80aa9429562:26-57
1 row in set (0.00 sec)
mysql> SELECT GTID_SUBTRACT('3E11FA47-71CA-11E1-9E33-C80AA9429562:21-57',
    ->     '3E11FA47-71CA-11E1-9E33-C80AA9429562:23-24')\G
*************************** 1. row ***************************
GTID_SUBTRACT('3E11FA47-71CA-11E1-9E33-C80AA9429562:21-57',
    '3E11FA47-71CA-11E1-9E33-C80AA9429562:23-24'): 3e11fa47-71ca-11e1-9e33-c80aa9429562:21-22:25-57
1 row in set (0.01 sec)
• SQL_THREAD_WAIT_AFTER_GTIDS(gtid_set[, timeout])
SQL_THREAD_WAIT_AFTER_GTIDS() was added in MySQL 5.6.5, and replaced by
WAIT_UNTIL_SQL_THREAD_AFTER_GTIDS() in MySQL 5.6.9. (Bug #14775984)
For more information, see Section 17.1.3, “Replication with Global Transaction Identifiers”.
