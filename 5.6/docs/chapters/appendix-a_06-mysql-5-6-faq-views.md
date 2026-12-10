# A.6 MySQL 5.6 FAQ: Views

> Chapter: Appendix A MySQL 5.6 Frequently Asked Questions | Source PDF pages: 3540–3540

When using row-based replication, triggers are not executed on the replica due to statements
that were run on the source and then replicated to the replica. Instead, when using row-based
replication, the changes caused by executing the trigger on the source are applied on the replica.
For more information, see Section 17.4.1.33, “Replication and Triggers”.
A.5.13.How are actions carried out through triggers on a source replicated to a replica?
Again, this depends on whether you are using statement-based or row-based replication.
Statement-based replication.
 First, the triggers that exist on a source must be re-created on the
replica server. Once this is done, the replication flow works as any other standard DML statement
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
For more information, see Section 17.4.1.33, “Replication and Triggers”.

## A.6 MySQL 5.6 FAQ: Views

A.6.1 Where can I find documentation covering MySQL Views? ...................................................... 3512
A.6.2 Is there a discussion forum for MySQL Views? ..................................................................... 3513
A.6.3 What happens to a view if an underlying table is dropped or renamed? .................................. 3513
A.6.4 Does MySQL 5.6 have table snapshots? .............................................................................. 3513
A.6.5 Does MySQL 5.6 have materialized views? .......................................................................... 3513
A.6.6 Can you insert into views that are based on joins? ................................................................ 3513
A.6.1. Where can I find documentation covering MySQL Views?
See Section 20.5, “Using Views”.
You may also find the MySQL User Forums to be helpful.
