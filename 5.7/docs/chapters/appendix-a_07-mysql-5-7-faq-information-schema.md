# A.7 MySQL 5.7 FAQ: INFORMATION_SCHEMA

> Chapter: Appendix A MySQL 5.7 Frequently Asked Questions | Source PDF pages: 4502–4502

A.6.6. Can you insert into views that are based on joins?
It is possible, provided that your INSERT statement has a column list that makes it clear there is only
one table involved.
You cannot insert into multiple tables with a single insert on a view.

## A.7 MySQL 5.7 FAQ: INFORMATION_SCHEMA

A.7.1 Where can I find documentation for the MySQL INFORMATION_SCHEMA database? ................ 4472
A.7.2 Is there a discussion forum for INFORMATION_SCHEMA? ....................................................... 4472
A.7.3 Where can I find the ANSI SQL 2003 specification for INFORMATION_SCHEMA? ..................... 4472
A.7.4 What is the difference between the Oracle Data Dictionary and MySQL
INFORMATION_SCHEMA? .................................................................................................... 4472
A.7.5 Can I add to or otherwise modify the tables found in the INFORMATION_SCHEMA database? .... 4472
A.7.1. Where can I find documentation for the MySQL INFORMATION_SCHEMA database?
See Chapter 24, INFORMATION_SCHEMA Tables.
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
No. Since applications may rely on a certain standard structure, this should not be modified.
For this reason, we cannot support bugs or other issues which result from modifying
INFORMATION_SCHEMA tables or data.

## A.8 MySQL 5.7 FAQ: Migration

A.8.1 Where can I find information on how to upgrade or downgrade MySQL? ................................. 4472
A.8.2 How has storage engine (table type) support changed in MySQL 5.7 from previous versions? ... 4472
A.8.1. Where can I find information on how to upgrade or downgrade MySQL?
For detailed upgrade information, see Section 2.10, “Upgrading MySQL”. Do not skip a major
version when upgrading, but rather complete the process in steps, upgrading from one major
version to the next in each step. This may seem more complicated, but ultimately saves time and
trouble. If you encounter problems during the upgrade, their origin is easier to identify, either by you
or, if you have a MySQL Enterprise subscription, by MySQL support.
A.8.2. How has storage engine (table type) support changed in MySQL 5.7 from previous versions?
