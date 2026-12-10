# A.8 MySQL 5.6 FAQ: Migration

> Chapter: Appendix A MySQL 5.6 Frequently Asked Questions | Source PDF pages: 3542–3542

No. Since applications may rely on a certain standard structure, this should not be modified.
For this reason, we cannot support bugs or other issues which result from modifying
INFORMATION_SCHEMA tables or data.

## A.8 MySQL 5.6 FAQ: Migration

A.8.1 Where can I find information on how to migrate from MySQL 5.5 to MySQL 5.6? ..................... 3514
A.8.2 How has storage engine (table type) support changed in MySQL 5.6 from previous versions? ... 3514
A.8.1. Where can I find information on how to migrate from MySQL 5.5 to MySQL 5.6?
For detailed upgrade information, see Section 2.11, “Upgrading MySQL”. Do not skip a major
version when upgrading, but rather complete the process in steps, upgrading from one major
version to the next in each step. This may seem more complicated, but ultimately saves time and
trouble. If you encounter problems during the upgrade, their origin is easier to identify, either by you
or, if you have a MySQL Enterprise subscription, by MySQL support.
A.8.2. How has storage engine (table type) support changed in MySQL 5.6 from previous versions?
Storage engine support has changed as follows:
• Support for ISAM tables was removed in MySQL 5.0 and you should now use the MyISAM storage
engine in place of ISAM. To convert a table tblname from ISAM to MyISAM, simply issue a
statement such as this one:
ALTER TABLE tblname ENGINE=MYISAM;
• Internal RAID for MyISAM tables was also removed in MySQL 5.0. This was formerly used to
allow large tables in file systems that did not support file sizes greater than 2GB. All modern file
systems allow for larger tables; in addition, there are now other solutions such as MERGE tables
and views.
• The VARCHAR column type now retains trailing spaces in all storage engines.
• MEMORY tables (formerly known as HEAP tables) can also contain VARCHAR columns.

## A.9 MySQL 5.6 FAQ: Security

A.9.1 Where can I find documentation that addresses security issues for MySQL? ........................... 3514
A.9.2 What is the default authentication plugin in MySQL 5.6? ........................................................ 3515
A.9.3 Does MySQL 5.6 have native support for SSL? .................................................................... 3515
A.9.4 Is SSL support built into MySQL binaries, or must I recompile the binary myself to enable it? .... 3515
A.9.5 Does MySQL 5.6 have built-in authentication against LDAP directories? ................................. 3515
A.9.6 Does MySQL 5.6 include support for Roles Based Access Control (RBAC)? ........................... 3515
A.9.1. Where can I find documentation that addresses security issues for MySQL?
The best place to start is Chapter 6, Security.
Other portions of the MySQL Documentation which you may find useful with regard to specific
security concerns include the following:
• Section 6.1.1, “Security Guidelines”.
• Section 6.1.3, “Making MySQL Secure Against Attackers”.
• Section B.3.3.2, “How to Reset the Root Password”.
