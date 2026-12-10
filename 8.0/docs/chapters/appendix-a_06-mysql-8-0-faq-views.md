# A.6 MySQL 8.0 FAQ: Views

> Chapter: Appendix A MySQL 8.0 Frequently Asked Questions | Source PDF pages: 5785–5785

that participates in replication. For example, consider a table EMP that has an AFTER insert trigger,
which exists on a replication source server. The same EMP table and AFTER insert trigger exist on
the replica server as well. The replication flow would be:
1. An INSERT statement is made to EMP.
2. The AFTER trigger on EMP activates.
3. The INSERT statement is written to the binary log.
4. The replica picks up the INSERT statement to EMP and executes it.
5. The AFTER trigger on EMP that exists on the replica activates.
Row-based replication.
 When you use row-based replication, the changes caused by executing
the trigger on the source are applied on the replica. However, the triggers themselves are not
actually executed on the replica under row-based replication. This is because, if both the source and
the replica applied the changes from the source and, in addition, the trigger causing these changes
were applied on the replica, the changes would in effect be applied twice on the replica, leading to
different data on the source and the replica.
In most cases, the outcome is the same for both row-based and statement-based replication.
However, if you use different triggers on the source and replica, you cannot use row-based
replication. (This is because the row-based format replicates the changes made by triggers
executing on the source to the replicas, rather than the statements that caused the triggers to
execute, and the corresponding triggers on the replica are not executed.) Instead, any statements
causing such triggers to be executed must be replicated using statement-based replication.
For more information, see Section 19.5.1.36, “Replication and Triggers”.

## A.6 MySQL 8.0 FAQ: Views

A.6.1 Where can I find documentation covering MySQL Views? ...................................................... 5753
A.6.2 Is there a discussion forum for MySQL Views? ..................................................................... 5753
A.6.3 What happens to a view if an underlying table is dropped or renamed? .................................. 5753
A.6.4 Does MySQL have table snapshots? .................................................................................... 5753
A.6.5 Does MySQL have materialized views? ................................................................................ 5754
A.6.6 Can you insert into views that are based on joins? ................................................................ 5754
A.6.1. Where can I find documentation covering MySQL Views?
See Section 27.5, “Using Views”.
You may also find the MySQL User Forums to be helpful.
A.6.2. Is there a discussion forum for MySQL Views?
See the MySQL User Forums.
A.6.3. What happens to a view if an underlying table is dropped or renamed?
After a view has been created, it is possible to drop or alter a table or view to which the definition
refers. To check a view definition for problems of this kind, use the CHECK TABLE statement. (See
Section 15.7.3.2, “CHECK TABLE Statement”.)
A.6.4. Does MySQL have table snapshots?
