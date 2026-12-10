# A.5 MySQL 8.4 FAQ: Triggers

> Chapter: Appendix A MySQL 8.4 Frequently Asked Questions | Source PDF pages: 5474–5476

MySQL records each DML event that occurs in a stored procedure and replicates those individual
actions to a replica. The actual calls made to execute stored procedures are not replicated.
Stored functions that change data are logged as function invocations, not as the DML events that
occur inside each function.
A.4.25.Are there special security requirements for using stored procedures and functions together with
replication?
Yes. Because a replica has authority to execute any statement read from a source's binary log,
special security constraints exist for using stored functions with replication. If replication or binary
logging in general (for the purpose of point-in-time recovery) is active, then MySQL DBAs have two
security options open to them:
1. Any user wishing to create stored functions must be granted the SUPER privilege.
2. Alternatively, a DBA can set the log_bin_trust_function_creators system variable to 1,
which enables anyone with the standard CREATE ROUTINE privilege to create stored functions.
A.4.26.What limitations exist for replicating stored procedure and function actions?
Nondeterministic (random) or time-based actions embedded in stored procedures may not
replicate properly. By their very nature, randomly produced results are not predictable and
cannot be exactly reproduced; therefore, random actions replicated to a replica do not mirror
those performed on a source. Declaring stored functions to be DETERMINISTIC or setting the
log_bin_trust_function_creators system variable to 0 keeps random operations producing
random values from being invoked.
In addition, time-based actions cannot be reproduced on a replica because the timing of such
actions in a stored procedure is not reproducible through the binary log used for replication. It
records only DML events and does not factor in timing constraints.
Finally, nontransactional tables for which errors occur during large DML actions (such as bulk
inserts) may experience replication issues in that a source may be partially updated from DML
activity, but no updates are done to the replica because of the errors that occurred. A workaround
is for a function's DML actions to be carried out with the IGNORE keyword so that updates on the
source that cause errors are ignored and updates that do not cause errors are replicated to the
replica.
A.4.27.Do the preceding limitations affect the ability of MySQL to do point-in-time recovery?
The same limitations that affect replication do affect point-in-time recovery.
A.4.28.What is being done to correct the aforementioned limitations?
You can choose either statement-based replication or row-based replication. The original replication
implementation is based on statement-based binary logging. Row-based binary logging resolves the
limitations mentioned earlier.
Mixed replication is also available (by starting the server with --binlog-format=mixed). This
hybrid form of replication “knows” whether statement-level replication can safely be used, or row-
level replication is required.
For additional information, see Section 19.2.1, “Replication Formats”.

## A.5 MySQL 8.4 FAQ: Triggers

A.5.1 Where can I find the documentation for MySQL 8.4 triggers? ................................................. 5443

A.5.2 Is there a discussion forum for MySQL Triggers? .................................................................. 5443
A.5.3 Does MySQL have statement-level or row-level triggers? ....................................................... 5443
A.5.4 Are there any default triggers? ............................................................................................. 5443
A.5.5 How are triggers managed in MySQL? ................................................................................. 5443
A.5.6 Is there a way to view all triggers in a given database? ......................................................... 5443
A.5.7 Where are triggers stored? .................................................................................................. 5443
A.5.8 Can a trigger call a stored procedure? .................................................................................. 5443
A.5.9 Can triggers access tables? ................................................................................................. 5444
A.5.10 Can a table have multiple triggers with the same trigger event and action time? ..................... 5444
A.5.11 Is it possible for a trigger to update tables on a remote server? ............................................ 5444
A.5.12 Do triggers work with replication? ....................................................................................... 5444
A.5.13 How are actions carried out through triggers on a source replicated to a replica? ................... 5444
A.5.1. Where can I find the documentation for MySQL 8.4 triggers?
See Section 27.3, “Using Triggers”.
A.5.2. Is there a discussion forum for MySQL Triggers?
Yes. It is available at https://forums.mysql.com/list.php?99.
A.5.3. Does MySQL have statement-level or row-level triggers?
All triggers are FOR EACH ROW; that is, the trigger is activated for each row that is inserted,
updated, or deleted. MySQL does not support triggers using FOR EACH STATEMENT.
A.5.4. Are there any default triggers?
Not explicitly. MySQL does have specific special behavior for some TIMESTAMP columns, as well as
for columns which are defined using AUTO_INCREMENT.
A.5.5. How are triggers managed in MySQL?
Triggers can be created using the CREATE TRIGGER statement, and dropped using DROP
TRIGGER. See Section 15.1.22, “CREATE TRIGGER Statement”, and Section 15.1.34, “DROP
TRIGGER Statement”, for more about these statements.
Information about triggers can be obtained by querying the INFORMATION_SCHEMA.TRIGGERS
table. See Section 28.3.44, “The INFORMATION_SCHEMA TRIGGERS Table”.
A.5.6. Is there a way to view all triggers in a given database?
Yes. You can obtain a listing of all triggers defined on database dbname using a query on the
INFORMATION_SCHEMA.TRIGGERS table such as the one shown here:
SELECT TRIGGER_NAME, EVENT_MANIPULATION, EVENT_OBJECT_TABLE, ACTION_STATEMENT
    FROM INFORMATION_SCHEMA.TRIGGERS
    WHERE TRIGGER_SCHEMA='dbname';
For more information about this table, see Section 28.3.44, “The INFORMATION_SCHEMA
TRIGGERS Table”.
You can also use the SHOW TRIGGERS statement, which is specific to MySQL. See
Section 15.7.7.40, “SHOW TRIGGERS Statement”.
A.5.7. Where are triggers stored?
Triggers are stored in the mysql.triggers system table, which is part of the data dictionary.
A.5.8. Can a trigger call a stored procedure?

Yes.
A.5.9. Can triggers access tables?
A trigger can access both old and new data in its own table. A trigger can also affect other tables,
but it is not permitted to modify a table that is already being used (for reading or writing) by the
statement that invoked the function or trigger.
A.5.10.Can a table have multiple triggers with the same trigger event and action time?
In MySQL 8.4, it is possible to define multiple triggers for a given table that have the same trigger
event and action time. For example, you can have two BEFORE UPDATE triggers for a table. By
default, triggers that have the same trigger event and action time activate in the order they were
created. To affect trigger order, specify a clause after FOR EACH ROW that indicates FOLLOWS or
PRECEDES and the name of an existing trigger that also has the same trigger event and action time.
With FOLLOWS, the new trigger activates after the existing trigger. With PRECEDES, the new trigger
activates before the existing trigger.
A.5.11.Is it possible for a trigger to update tables on a remote server?
Yes. A table on a remote server could be updated using the FEDERATED storage engine. (See
Section 18.8, “The FEDERATED Storage Engine”).
A.5.12.Do triggers work with replication?
Yes. However, the way in which they work depends whether you are using MySQL's “classic”
statement-based or row-based replication format.
When using statement-based replication, triggers on the replica are executed by statements that are
executed on the source (and replicated to the replica).
When using row-based replication, triggers are not executed on the replica due to statements
that were run on the source and then replicated to the replica. Instead, when using row-based
replication, the changes caused by executing the trigger on the source are applied on the replica.
For more information, see Section 19.5.1.36, “Replication and Triggers”.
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
