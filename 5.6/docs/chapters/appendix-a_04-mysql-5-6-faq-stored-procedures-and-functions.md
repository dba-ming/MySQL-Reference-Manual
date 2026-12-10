# A.4 MySQL 5.6 FAQ: Stored Procedures and Functions

> Chapter: Appendix A MySQL 5.6 Frequently Asked Questions | Source PDF pages: 3534–3537

Server SQL modes define what SQL syntax MySQL should support and what kind of data validation
checks it should perform. This makes it easier to use MySQL in different environments and to use
MySQL together with other database servers. The MySQL Server apply these modes individually to
different clients. For more information, see Section 5.1.10, “Server SQL Modes”.
A.3.2. How many server SQL modes are there?
Each mode can be independently switched on and off. See Section 5.1.10, “Server SQL Modes”, for
a complete list of available modes.
A.3.3. How do you determine the server SQL mode?
You can set the default SQL mode (for mysqld startup) with the --sql-mode option. Using the
statement SET [GLOBAL|SESSION] sql_mode='modes', you can change the settings from
within a connection, either locally to the connection, or to take effect globally. You can retrieve the
current mode by issuing a SELECT @@sql_mode statement.
A.3.4. Is the mode dependent on the database or connection?
A mode is not linked to a particular database. Modes can be set locally to the session (connection),
or globally for the server. you can change these settings using SET [GLOBAL|SESSION]
sql_mode='modes'.
A.3.5. Can the rules for strict mode be extended?
When we refer to strict mode, we mean a mode where at least one of the modes TRADITIONAL,
STRICT_TRANS_TABLES, or STRICT_ALL_TABLES is enabled. Options can be combined, so you
can add restrictions to a mode. See Section 5.1.10, “Server SQL Modes”, for more information.
A.3.6. Does strict mode impact performance?
The intensive validation of input data that some settings requires more time than if the validation
is not done. While the performance impact is not that great, if you do not require such validation
(perhaps your application already handles all of this), then MySQL gives you the option of leaving
strict mode disabled. However, if you do require it, strict mode can provide such validation.
A.3.7. What is the default server SQL mode when MySQL 5.6 is installed?
The default SQL mode is NO_ENGINE_SUBSTITUTION. For information about all available modes
and default MySQL behavior, see Section 5.1.10, “Server SQL Modes”.

## A.4 MySQL 5.6 FAQ: Stored Procedures and Functions

A.4.1 Does MySQL 5.6 support stored procedures and functions? .................................................. 3507
A.4.2 Where can I find documentation for MySQL stored procedures and stored functions? .............. 3507
A.4.3 Is there a discussion forum for MySQL stored procedures? .................................................... 3507
A.4.4 Where can I find the ANSI SQL 2003 specification for stored procedures? .............................. 3507
A.4.5 How do you manage stored routines? .................................................................................. 3507
A.4.6 Is there a way to view all stored procedures and stored functions in a given database? ............ 3507
A.4.7 Where are stored procedures stored? ................................................................................... 3508
A.4.8 Is it possible to group stored procedures or stored functions into packages? ........................... 3508
A.4.9 Can a stored procedure call another stored procedure? ......................................................... 3508
A.4.10 Can a stored procedure call a trigger? ................................................................................ 3508
A.4.11 Can a stored procedure access tables? .............................................................................. 3508
A.4.12 Do stored procedures have a statement for raising application errors? .................................. 3508
A.4.13 Do stored procedures provide exception handling? .............................................................. 3508
A.4.14 Can MySQL 5.6 stored routines return result sets? .............................................................. 3508
A.4.15 Is WITH RECOMPILE supported for stored procedures? ...................................................... 3508

A.4.16 Is there a MySQL equivalent to using mod_plsql as a gateway on Apache to talk directly to
a stored procedure in the database? ................................................................................... 3508
A.4.17 Can I pass an array as input to a stored procedure? ........................................................... 3508
A.4.18 Can I pass a cursor as an IN parameter to a stored procedure? .......................................... 3508
A.4.19 Can I return a cursor as an OUT parameter from a stored procedure? ................................... 3509
A.4.20 Can I print out a variable's value within a stored routine for debugging purposes? .................. 3509
A.4.21 Can I commit or roll back transactions inside a stored procedure? ........................................ 3509
A.4.22 Do MySQL 5.6 stored procedures and functions work with replication? ................................. 3509
A.4.23 Are stored procedures and functions created on a replication source server replicated to a
replica? .............................................................................................................................. 3509
A.4.24 How are actions that take place inside stored procedures and functions replicated? ............... 3509
A.4.25 Are there special security requirements for using stored procedures and functions together
with replication? .................................................................................................................. 3509
A.4.26 What limitations exist for replicating stored procedure and function actions? .......................... 3509
A.4.27 Do the preceding limitations affect the ability of MySQL to do point-in-time recovery? ............. 3510
A.4.28 What is being done to correct the aforementioned limitations? .............................................. 3510
A.4.1. Does MySQL 5.6 support stored procedures and functions?
Yes. MySQL 5.6 supports two types of stored routines, stored procedures and stored functions.
A.4.2. Where can I find documentation for MySQL stored procedures and stored functions?
See Section 20.2, “Using Stored Routines”.
A.4.3. Is there a discussion forum for MySQL stored procedures?
Yes. See https://forums.mysql.com/list.php?98.
A.4.4. Where can I find the ANSI SQL 2003 specification for stored procedures?
Unfortunately, the official specifications are not freely available (ANSI makes them available for
purchase). However, there are books, such as SQL-99 Complete, Really by Peter Gulutzan and
Trudy Pelzer, that provide a comprehensive overview of the standard, including coverage of stored
procedures.
A.4.5. How do you manage stored routines?
It is always good practice to use a clear naming scheme for your stored routines. You can
manage stored procedures with CREATE [FUNCTION|PROCEDURE], ALTER [FUNCTION|
PROCEDURE], DROP [FUNCTION|PROCEDURE], and SHOW CREATE [FUNCTION|PROCEDURE].
You can obtain information about existing stored procedures using the ROUTINES table in
the INFORMATION_SCHEMA database (see Section 21.3.19, “The INFORMATION_SCHEMA
ROUTINES Table”).
A.4.6. Is there a way to view all stored procedures and stored functions in a given database?
Yes. For a database named dbname, use this query on the INFORMATION_SCHEMA.ROUTINES
table:
SELECT ROUTINE_TYPE, ROUTINE_NAME
    FROM INFORMATION_SCHEMA.ROUTINES
    WHERE ROUTINE_SCHEMA='dbname';
For more information, see Section 21.3.19, “The INFORMATION_SCHEMA ROUTINES Table”.
The body of a stored routine can be viewed using SHOW CREATE FUNCTION (for a stored function)
or SHOW CREATE PROCEDURE (for a stored procedure). See Section 13.7.5.11, “SHOW CREATE
PROCEDURE Statement”, for more information.

A.4.7. Where are stored procedures stored?
In the proc table of the mysql system database. However, you should not access the tables
in the system database directly. Instead, query the INFORMATION_SCHEMA ROUTINES and
PARAMETERS tables. See Section 21.3.19, “The INFORMATION_SCHEMA ROUTINES Table”, and
Section 21.3.13, “The INFORMATION_SCHEMA PARAMETERS Table”.
You can also use SHOW CREATE FUNCTION to obtain information about stored functions, and
SHOW CREATE PROCEDURE to obtain information about stored procedures. See Section 13.7.5.11,
“SHOW CREATE PROCEDURE Statement”.
A.4.8. Is it possible to group stored procedures or stored functions into packages?
No. This is not supported in MySQL 5.6.
A.4.9. Can a stored procedure call another stored procedure?
Yes.
A.4.10.Can a stored procedure call a trigger?
A stored procedure can execute an SQL statement, such as an UPDATE, that causes a trigger to
activate.
A.4.11.Can a stored procedure access tables?
Yes. A stored procedure can access one or more tables as required.
A.4.12.Do stored procedures have a statement for raising application errors?
Yes. MySQL 5.6 implements the SQL standard SIGNAL and RESIGNAL statements. See
Section 13.6.7, “Condition Handling”.
A.4.13.Do stored procedures provide exception handling?
MySQL implements HANDLER definitions according to the SQL standard. See Section 13.6.7.2,
“DECLARE ... HANDLER Statement”, for details.
A.4.14.Can MySQL 5.6 stored routines return result sets?
Stored procedures can, but stored functions cannot. If you perform an ordinary SELECT inside a
stored procedure, the result set is returned directly to the client. You need to use the MySQL 4.1 (or
higher) client/server protocol for this to work. This means that, for example, in PHP, you need to use
the mysqli extension rather than the old mysql extension.
A.4.15.Is WITH RECOMPILE supported for stored procedures?
Not in MySQL 5.6.
A.4.16.Is there a MySQL equivalent to using mod_plsql as a gateway on Apache to talk directly to a
stored procedure in the database?
There is no equivalent in MySQL 5.6.
A.4.17.Can I pass an array as input to a stored procedure?
Not in MySQL 5.6.
A.4.18.Can I pass a cursor as an IN parameter to a stored procedure?
In MySQL 5.6, cursors are available inside stored procedures only.

A.4.19.Can I return a cursor as an OUT parameter from a stored procedure?
In MySQL 5.6, cursors are available inside stored procedures only. However, if you do not open a
cursor on a SELECT, the result is sent directly to the client. You can also SELECT INTO variables.
See Section 13.2.9, “SELECT Statement”.
A.4.20.Can I print out a variable's value within a stored routine for debugging purposes?
Yes, you can do this in a stored procedure, but not in a stored function. If you perform an ordinary
SELECT inside a stored procedure, the result set is returned directly to the client. You must use the
MySQL 4.1 (or above) client/server protocol for this to work. This means that, for example, in PHP,
you need to use the mysqli extension rather than the old mysql extension.
A.4.21.Can I commit or roll back transactions inside a stored procedure?
Yes. However, you cannot perform transactional operations within a stored function.
A.4.22.Do MySQL 5.6 stored procedures and functions work with replication?
Yes, standard actions carried out in stored procedures and functions are replicated from a
replication source server to a replica. There are a few limitations that are described in detail in
Section 20.7, “Stored Program Binary Logging”.
A.4.23.Are stored procedures and functions created on a replication source server replicated to a replica?
Yes, creation of stored procedures and functions carried out through normal DDL statements on a
replication source server are replicated to a replica, so that the objects exist on both servers. ALTER
and DROP statements for stored procedures and functions are also replicated.
A.4.24.How are actions that take place inside stored procedures and functions replicated?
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
