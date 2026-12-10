# 27.6 Stored Object Access Control

> Chapter: Chapter 27 Stored Objects | Source PDF pages: 5284–5287

• With LOCAL, the view WHERE clause is checked, then checking recurses to underlying views and applies
the same rules.
• With CASCADED, the view WHERE clause is checked, then checking recurses to underlying views,
adds WITH CASCADED CHECK OPTION to them (for purposes of the check; their definitions remain
unchanged), and applies the same rules.
• With no check option, the view WHERE clause is not checked, then checking recurses to underlying
views, and applies the same rules.
Consider the definitions for the following table and set of views:
CREATE TABLE t1 (a INT);
CREATE VIEW v1 AS SELECT * FROM t1 WHERE a < 2
WITH CHECK OPTION;
CREATE VIEW v2 AS SELECT * FROM v1 WHERE a > 0
WITH LOCAL CHECK OPTION;
CREATE VIEW v3 AS SELECT * FROM v1 WHERE a > 0
WITH CASCADED CHECK OPTION;
Here the v2 and v3 views are defined in terms of another view, v1.
Inserts for v2 are checked against its LOCAL check option, then the check recurses to v1 and the rules are
applied again. The rules for v1 cause a check failure. The check for v3 also fails:
mysql> INSERT INTO v2 VALUES (2);
ERROR 1369 (HY000): CHECK OPTION failed 'test.v2'
mysql> INSERT INTO v3 VALUES (2);
ERROR 1369 (HY000): CHECK OPTION failed 'test.v3'

### 27.5.5 View Metadata

To obtain metadata about views:
• Query the VIEWS table of the INFORMATION_SCHEMA database. See Section 28.3.48, “The
INFORMATION_SCHEMA VIEWS Table”.
• Use the SHOW CREATE VIEW statement. See Section 15.7.7.13, “SHOW CREATE VIEW Statement”.

## 27.6 Stored Object Access Control

Stored programs (procedures, functions, triggers, and events) and views are defined prior to use and,
when referenced, execute within a security context that determines their privileges. The privileges
applicable to execution of a stored object are controlled by its DEFINER attribute and SQL SECURITY
characteristic.
• The DEFINER Attribute
• The SQL SECURITY Characteristic
• Examples
• Orphan Stored Objects
• Risk-Minimization Guidelines
The DEFINER Attribute
A stored object definition can include a DEFINER attribute that names a MySQL account. If a definition
omits the DEFINER attribute, the default object definer is the user who creates it.

The following rules determine which accounts you can specify as the DEFINER attribute for a stored object:
• If you have the SET_USER_ID privilege (or the deprecated SUPER privilege), you can specify any
account as the DEFINER attribute. If the account does not exist, a warning is generated. Additionally, to
set a stored object DEFINER attribute to an account that has the SYSTEM_USER privilege, you must have
the SYSTEM_USER privilege.
• Otherwise, the only permitted account is your own, specified either literally or as CURRENT_USER or
CURRENT_USER(). You cannot set the definer to any other account.
Creating a stored object with a nonexistent DEFINER account creates an orphan object, which may have
negative consequences; see Orphan Stored Objects.
The SQL SECURITY Characteristic
For stored routines (procedures and functions) and views, the object definition can include an SQL
SECURITY characteristic with a value of DEFINER or INVOKER to specify whether the object executes in
definer or invoker context. If the definition omits the SQL SECURITY characteristic, the default is definer
context.
Triggers and events have no SQL SECURITY characteristic and always execute in definer context. The
server invokes these objects automatically as necessary, so there is no invoking user.
Definer and invoker security contexts differ as follows:
• A stored object that executes in definer security context executes with the privileges of the account
named by its DEFINER attribute. These privileges may be entirely different from those of the invoking
user. The invoker must have appropriate privileges to reference the object (for example, EXECUTE to call
a stored procedure or SELECT to select from a view), but during object execution, the invoker's privileges
are ignored and only the DEFINER account privileges matter. If the DEFINER account has few privileges,
the object is correspondingly limited in the operations it can perform. If the DEFINER account is highly
privileged (such as an administrative account), the object can perform powerful operations no matter
who invokes it.
• A stored routine or view that executes in invoker security context can perform only operations for which
the invoker has privileges. The DEFINER attribute has no effect on object execution.
Examples
Consider the following stored procedure, which is declared with SQL SECURITY DEFINER to execute in
definer security context:
CREATE DEFINER = 'admin'@'localhost' PROCEDURE p1()
SQL SECURITY DEFINER
BEGIN
  UPDATE t1 SET counter = counter + 1;
END;
Any user who has the EXECUTE privilege for p1 can invoke it with a CALL statement. However,
when p1 executes, it does so in definer security context and thus executes with the privileges of
'admin'@'localhost', the account named as its DEFINER attribute. This account must have the
EXECUTE privilege for p1 as well as the UPDATE privilege for the table t1 referenced within the object
body. Otherwise, the procedure fails.
Now consider this stored procedure, which is identical to p1 except that its SQL SECURITY characteristic
is INVOKER:

CREATE DEFINER = 'admin'@'localhost' PROCEDURE p2()
SQL SECURITY INVOKER
BEGIN
  UPDATE t1 SET counter = counter + 1;
END;
Unlike p1, p2 executes in invoker security context and thus with the privileges of the invoking user
regardless of the DEFINER attribute value. p2 fails if the invoker lacks the EXECUTE privilege for p2 or the
UPDATE privilege for the table t1.
Orphan Stored Objects
An orphan stored object is one for which its DEFINER attribute names a nonexistent account:
• An orphan stored object can be created by specifying a nonexistent DEFINER account at object-creation
time.
• An existing stored object can become orphaned through execution of a DROP USER statement that drops
the object DEFINER account, or a RENAME USER statement that renames the object DEFINER account.
An orphan stored object may be problematic in these ways:
• Because the DEFINER account does not exist, the object may not work as expected if it executes in
definer security context:
• For a stored routine, an error occurs at routine execution time if the SQL SECURITY value is DEFINER
but the definer account does not exist.
• For a trigger, it is not a good idea for trigger activation to occur until the account actually does exist.
Otherwise, the behavior with respect to privilege checking is undefined.
• For an event, an error occurs at event execution time if the account does not exist.
• For a view, an error occurs when the view is referenced if the SQL SECURITY value is DEFINER but
the definer account does not exist.
• The object may present a security risk if the nonexistent DEFINER account is subsequently re-created for
a purpose unrelated to the object. In this case, the account “adopts” the object and, with the appropriate
privileges, is able to execute it even if that is not intended.
As of MySQL 8.0.22, the server imposes additional account-management security checks designed to
prevent operations that (perhaps inadvertently) cause stored objects to become orphaned or that cause
adoption of stored objects that are currently orphaned:
• DROP USER fails with an error if any account to be dropped is named as the DEFINER attribute for any
stored object. (That is, the statement fails if dropping an account would cause a stored object to become
orphaned.)
• RENAME USER fails with an error if any account to be renamed is named as the DEFINER attribute for
any stored object. (That is, the statement fails if renaming an account would cause a stored object to
become orphaned.)
• CREATE USER fails with an error if any account to be created is named as the DEFINER attribute for
any stored object. (That is, the statement fails if creating an account would cause the account to adopt a
currently orphaned stored object.)
In certain situations, it may be necessary to deliberately execute those account-management statements
even when they would otherwise fail. To make this possible, if a user has the SET_USER_ID privilege, that

privilege overrides the orphan object security checks and the statements succeed with a warning rather
than failing with an error.
To obtain information about the accounts used as stored object definers in a MySQL installation, query the
INFORMATION_SCHEMA.
This query identifies which INFORMATION_SCHEMA tables describe objects that have a DEFINER attribute:
mysql> SELECT TABLE_SCHEMA, TABLE_NAME FROM INFORMATION_SCHEMA.COLUMNS
       WHERE COLUMN_NAME = 'DEFINER';
+--------------------+------------+
| TABLE_SCHEMA       | TABLE_NAME |
+--------------------+------------+
| information_schema | EVENTS     |
| information_schema | ROUTINES   |
| information_schema | TRIGGERS   |
| information_schema | VIEWS      |
+--------------------+------------+
The result tells you which tables to query to discover which stored object DEFINER values exist and which
objects have a particular DEFINER value:
• To identify which DEFINER values exist in each table, use these queries:
SELECT DISTINCT DEFINER FROM INFORMATION_SCHEMA.EVENTS;
SELECT DISTINCT DEFINER FROM INFORMATION_SCHEMA.ROUTINES;
SELECT DISTINCT DEFINER FROM INFORMATION_SCHEMA.TRIGGERS;
SELECT DISTINCT DEFINER FROM INFORMATION_SCHEMA.VIEWS;
The query results are significant for any account displayed as follows:
• If the account exists, dropping or renaming it causes stored objects to become orphaned. If you plan to
drop or rename the account, consider first dropping its associated stored objects or redefining them to
have a different definer.
• If the account does not exist, creating it causes it to adopt currently orphaned stored objects. If you
plan to create the account, consider whether the orphaned objects should be associated with it. If not,
redefine them to have a different definer.
To redefine an object with a different definer, you can use ALTER EVENT or ALTER VIEW to directly
modify the DEFINER account of events and views. For stored procedures and functions and for triggers,
you must drop the object and re-create it to assign a different DEFINER account
• To identify which objects have a given DEFINER account, use these queries, substituting the account of
interest for user_name@host_name:
SELECT EVENT_SCHEMA, EVENT_NAME FROM INFORMATION_SCHEMA.EVENTS
WHERE DEFINER = 'user_name@host_name';
SELECT ROUTINE_SCHEMA, ROUTINE_NAME, ROUTINE_TYPE
FROM INFORMATION_SCHEMA.ROUTINES
WHERE DEFINER = 'user_name@host_name';
SELECT TRIGGER_SCHEMA, TRIGGER_NAME FROM INFORMATION_SCHEMA.TRIGGERS
WHERE DEFINER = 'user_name@host_name';
SELECT TABLE_SCHEMA, TABLE_NAME FROM INFORMATION_SCHEMA.VIEWS
WHERE DEFINER = 'user_name@host_name';
For the ROUTINES table, the query includes the ROUTINE_TYPE column so that output rows distinguish
whether the DEFINER is for a stored procedure or stored function.
If the account you are searching for does not exist, any objects displayed by those queries are orphan
objects.
