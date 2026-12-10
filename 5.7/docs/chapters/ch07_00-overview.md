# Chapter 7 Backup and Recovery — Overview

> Source PDF pages: 1427–1427

Chapter 7 Backup and Recovery
Table of Contents
7.1 Backup and Recovery Types ................................................................................................... 1398
7.2 Database Backup Methods ...................................................................................................... 1401
7.3 Example Backup and Recovery Strategy ................................................................................. 1403
7.3.1 Establishing a Backup Policy ........................................................................................ 1404
7.3.2 Using Backups for Recovery ......................................................................................... 1406
7.3.3 Backup Strategy Summary ........................................................................................... 1406
7.4 Using mysqldump for Backups ................................................................................................ 1406
7.4.1 Dumping Data in SQL Format with mysqldump .............................................................. 1407
7.4.2 Reloading SQL-Format Backups ................................................................................... 1408
7.4.3 Dumping Data in Delimited-Text Format with mysqldump ............................................... 1409
7.4.4 Reloading Delimited-Text Format Backups .................................................................... 1410
7.4.5 mysqldump Tips ........................................................................................................... 1410
7.5 Point-in-Time (Incremental) Recovery ...................................................................................... 1412
7.5.1 Point-in-Time Recovery Using Binary Log ..................................................................... 1413
7.5.2 Point-in-Time Recovery Using Event Positions ............................................................... 1414
7.6 MyISAM Table Maintenance and Crash Recovery .................................................................... 1415
7.6.1 Using myisamchk for Crash Recovery ........................................................................... 1416
7.6.2 How to Check MyISAM Tables for Errors ...................................................................... 1417
7.6.3 How to Repair MyISAM Tables ..................................................................................... 1417
7.6.4 MyISAM Table Optimization .......................................................................................... 1420
7.6.5 Setting Up a MyISAM Table Maintenance Schedule ....................................................... 1420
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
For an overview of the MySQL Enterprise Backup product, see Section 28.1, “MySQL Enterprise Backup
Overview”.
