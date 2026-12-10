# A.7 MySQL 5.6 FAQ: INFORMATION_SCHEMA

> Chapter: Appendix A MySQL 5.6 Frequently Asked Questions | Source PDF pages: 3541–3541

A.6.2. Is there a discussion forum for MySQL Views?
See the MySQL User Forums.
A.6.3. What happens to a view if an underlying table is dropped or renamed?
After a view has been created, it is possible to drop or alter a table or view to which the definition
refers. To check a view definition for problems of this kind, use the CHECK TABLE statement. (See
Section 13.7.2.2, “CHECK TABLE Statement”.)
A.6.4. Does MySQL 5.6 have table snapshots?
No.
A.6.5. Does MySQL 5.6 have materialized views?
No.
A.6.6. Can you insert into views that are based on joins?
It is possible, provided that your INSERT statement has a column list that makes it clear there is only
one table involved.
You cannot insert into multiple tables with a single insert on a view.

## A.7 MySQL 5.6 FAQ: INFORMATION_SCHEMA

A.7.1 Where can I find documentation for the MySQL INFORMATION_SCHEMA database? ................ 3513
A.7.2 Is there a discussion forum for INFORMATION_SCHEMA? ....................................................... 3513
A.7.3 Where can I find the ANSI SQL 2003 specification for INFORMATION_SCHEMA? ..................... 3513
A.7.4 What is the difference between the Oracle Data Dictionary and MySQL
INFORMATION_SCHEMA? .................................................................................................... 3513
A.7.5 Can I add to or otherwise modify the tables found in the INFORMATION_SCHEMA database? .... 3513
A.7.1. Where can I find documentation for the MySQL INFORMATION_SCHEMA database?
See Chapter 21, INFORMATION_SCHEMA Tables.
You may also find the MySQL User Forums to be helpful.
A.7.2. Is there a discussion forum for INFORMATION_SCHEMA?
See the MySQL User Forums.
A.7.3. Where can I find the ANSI SQL 2003 specification for INFORMATION_SCHEMA?
Unfortunately, the official specifications are not freely available. (ANSI makes them available
for purchase.) However, there are books available, such as SQL-99 Complete, Really by Peter
Gulutzan and Trudy Pelzer, that provide a comprehensive overview of the standard, including
INFORMATION_SCHEMA.
A.7.4. What is the difference between the Oracle Data Dictionary and MySQL INFORMATION_SCHEMA?
Both Oracle and MySQL provide metadata in tables. However, Oracle and MySQL use different
table names and column names. The MySQL implementation is more similar to those found in DB2
and SQL Server, which also support INFORMATION_SCHEMA as defined in the SQL standard.
A.7.5. Can I add to or otherwise modify the tables found in the INFORMATION_SCHEMA database?
