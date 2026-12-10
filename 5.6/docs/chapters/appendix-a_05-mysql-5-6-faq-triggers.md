# A.5 MySQL 5.6 FAQ: Triggers

> Chapter: Appendix A MySQL 5.6 Frequently Asked Questions | Source PDF pages: 3538–3539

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
For additional information, see Section 17.1.2, “Replication Formats”.

## A.5 MySQL 5.6 FAQ: Triggers

A.5.1 Where can I find the documentation for MySQL 5.6 triggers? ................................................. 3510
A.5.2 Is there a discussion forum for MySQL Triggers? .................................................................. 3510
A.5.3 Does MySQL 5.6 have statement-level or row-level triggers? ................................................. 3510
A.5.4 Are there any default triggers? ............................................................................................. 3510
A.5.5 How are triggers managed in MySQL? ................................................................................. 3511
A.5.6 Is there a way to view all triggers in a given database? ......................................................... 3511
A.5.7 Where are triggers stored? .................................................................................................. 3511
A.5.8 Can a trigger call a stored procedure? .................................................................................. 3511
A.5.9 Can triggers access tables? ................................................................................................. 3511
A.5.10 Can a table have multiple triggers with the same trigger event and action time? ..................... 3511
A.5.11 Is it possible for a trigger to update tables on a remote server? ............................................ 3511
A.5.12 Do triggers work with replication? ....................................................................................... 3511
A.5.13 How are actions carried out through triggers on a source replicated to a replica? ................... 3512
A.5.1. Where can I find the documentation for MySQL 5.6 triggers?
See Section 20.3, “Using Triggers”.
A.5.2. Is there a discussion forum for MySQL Triggers?
Yes. It is available at https://forums.mysql.com/list.php?99.
A.5.3. Does MySQL 5.6 have statement-level or row-level triggers?
In MySQL 5.6, all triggers are FOR EACH ROW; that is, the trigger is activated for each row that is
inserted, updated, or deleted. MySQL 5.6 does not support triggers using FOR EACH STATEMENT.
A.5.4. Are there any default triggers?

Not explicitly. MySQL does have specific special behavior for some TIMESTAMP columns, as well as
for columns which are defined using AUTO_INCREMENT.
A.5.5. How are triggers managed in MySQL?
In MySQL 5.6, triggers can be created using the CREATE TRIGGER statement, and dropped using
DROP TRIGGER. See Section 13.1.19, “CREATE TRIGGER Statement”, and Section 13.1.30,
“DROP TRIGGER Statement”, for more about these statements.
Information about triggers can be obtained by querying the INFORMATION_SCHEMA.TRIGGERS
table. See Section 21.3.27, “The INFORMATION_SCHEMA TRIGGERS Table”.
A.5.6. Is there a way to view all triggers in a given database?
Yes. You can obtain a listing of all triggers defined on database dbname using a query on the
INFORMATION_SCHEMA.TRIGGERS table such as the one shown here:
SELECT TRIGGER_NAME, EVENT_MANIPULATION, EVENT_OBJECT_TABLE, ACTION_STATEMENT
    FROM INFORMATION_SCHEMA.TRIGGERS
    WHERE TRIGGER_SCHEMA='dbname';
For more information about this table, see Section 21.3.27, “The INFORMATION_SCHEMA
TRIGGERS Table”.
You can also use the SHOW TRIGGERS statement, which is specific to MySQL. See
Section 13.7.5.39, “SHOW TRIGGERS Statement”.
A.5.7. Where are triggers stored?
Triggers are stored in .TRG files, with one such file one per table.
A.5.8. Can a trigger call a stored procedure?
Yes.
A.5.9. Can triggers access tables?
A trigger can access both old and new data in its own table. A trigger can also affect other tables,
but it is not permitted to modify a table that is already being used (for reading or writing) by the
statement that invoked the function or trigger.
A.5.10.Can a table have multiple triggers with the same trigger event and action time?
In MySQL 5.6, there cannot be multiple triggers for a given table that have the same trigger event
and action time. For example, you cannot have two BEFORE UPDATE triggers for a table. This
limitation is lifted in MySQL 5.7.
A.5.11.Is it possible for a trigger to update tables on a remote server?
Yes. A table on a remote server could be updated using the FEDERATED storage engine. (See
Section 15.8, “The FEDERATED Storage Engine”).
A.5.12.Do triggers work with replication?
Yes. However, the way in which they work depends whether you are using MySQL's “classic”
statement-based or row-based replication format.
When using statement-based replication, triggers on the replica are executed by statements that are
executed on the source (and replicated to the replica).
