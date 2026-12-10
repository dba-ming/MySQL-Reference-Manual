# Chapter 9 Backup and Recovery — Overview

> Source PDF pages: 1911–1911

Chapter 9 Backup and Recovery
Table of Contents
9.1 Backup and Recovery Types ................................................................................................... 1880
9.2 Database Backup Methods ...................................................................................................... 1883
9.3 Example Backup and Recovery Strategy ................................................................................. 1885
9.3.1 Establishing a Backup Policy ........................................................................................ 1886
9.3.2 Using Backups for Recovery ......................................................................................... 1888
9.3.3 Backup Strategy Summary ........................................................................................... 1888
9.4 Using mysqldump for Backups ................................................................................................ 1888
9.4.1 Dumping Data in SQL Format with mysqldump .............................................................. 1889
9.4.2 Reloading SQL-Format Backups ................................................................................... 1890
9.4.3 Dumping Data in Delimited-Text Format with mysqldump ............................................... 1891
9.4.4 Reloading Delimited-Text Format Backups .................................................................... 1892
9.4.5 mysqldump Tips ........................................................................................................... 1893
9.5 Point-in-Time (Incremental) Recovery ...................................................................................... 1895
9.5.1 Point-in-Time Recovery Using Binary Log ..................................................................... 1895
9.5.2 Point-in-Time Recovery Using Event Positions ............................................................... 1896
9.6 MyISAM Table Maintenance and Crash Recovery .................................................................... 1898
9.6.1 Using myisamchk for Crash Recovery ........................................................................... 1899
9.6.2 How to Check MyISAM Tables for Errors ...................................................................... 1899
9.6.3 How to Repair MyISAM Tables ..................................................................................... 1900
9.6.4 MyISAM Table Optimization .......................................................................................... 1902
9.6.5 Setting Up a MyISAM Table Maintenance Schedule ....................................................... 1903
It is important to back up your databases so that you can recover your data and be up and running again
in case problems occur, such as system crashes, hardware failures, or users deleting data by mistake.
Backups are also essential as a safeguard before upgrading a MySQL installation, and they can be used to
transfer a MySQL installation to another system or to set up replica servers.
MySQL offers a variety of backup strategies from which you can choose the methods that best suit the
requirements for your installation. This chapter discusses several backup and recovery topics with which
you should be familiar:
• Types of backups: Logical versus physical, full versus incremental, and so forth.
• Methods for creating backups.
• Recovery methods, including point-in-time recovery.
• Backup scheduling, compression, and encryption.
• Table maintenance, to enable recovery of corrupt tables.
Additional Resources
Resources related to backup or to maintaining data availability include the following:
• Customers of MySQL Enterprise Edition can use the MySQL Enterprise Backup product for backups.
For an overview of the MySQL Enterprise Backup product, see Section 32.1, “MySQL Enterprise Backup
Overview”.
