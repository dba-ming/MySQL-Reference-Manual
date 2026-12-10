# 9.2 Database Backup Methods

> Chapter: Chapter 9 Backup and Recovery | Source PDF pages: 1757–1758

Full Versus Point-in-Time (Incremental) Recovery
A full recovery restores all data from a full backup. This restores the server instance to the state that it
had when the backup was made. If that state is not sufficiently current, a full recovery can be followed by
recovery of incremental backups made since the full backup, to bring the server to a more up-to-date state.
Incremental recovery is recovery of changes made during a given time span. This is also called point-in-
time recovery because it makes a server's state current up to a given time. Point-in-time recovery is based
on the binary log and typically follows a full recovery from the backup files that restores the server to its
state when the backup was made. Then the data changes written in the binary log files are applied as
incremental recovery to redo data modifications and bring the server up to the desired point in time.
Table Maintenance
Data integrity can be compromised if tables become corrupt. For InnoDB tables, this is not a typical issue.
For programs to check MyISAM tables and repair them if problems are found, see Section 9.6, “MyISAM
Table Maintenance and Crash Recovery”.
Backup Scheduling, Compression, and Encryption
Backup scheduling is valuable for automating backup procedures. Compression of backup output reduces
space requirements, and encryption of the output provides better security against unauthorized access of
backed-up data. MySQL itself does not provide these capabilities. The MySQL Enterprise Backup product
can compress InnoDB backups, and compression or encryption of backup output can be achieved using
file system utilities. Other third-party solutions may be available.

## 9.2 Database Backup Methods

This section summarizes some general methods for making backups.
Making a Hot Backup with MySQL Enterprise Backup
Customers of MySQL Enterprise Edition can use the MySQL Enterprise Backup product to do physical
backups of entire instances or selected databases, tables, or both. This product includes features for
incremental and compressed backups. Backing up the physical database files makes restore much faster
than logical techniques such as the mysqldump command. InnoDB tables are copied using a hot backup
mechanism. (Ideally, the InnoDB tables should represent a substantial majority of the data.) Tables
from other storage engines are copied using a warm backup mechanism. For an overview of the MySQL
Enterprise Backup product, see Section 32.1, “MySQL Enterprise Backup Overview”.
Making Backups with mysqldump
The mysqldump program can make backups. It can back up all kinds of tables. (See Section 9.4, “Using
mysqldump for Backups”.)
For InnoDB tables, it is possible to perform an online backup that takes no locks on tables using the --
single-transaction option to mysqldump. See Section 9.3.1, “Establishing a Backup Policy”.
Making Backups by Copying Table Files
MyISAM tables can be backed up by copying table files (*.MYD, *.MYI files, and associated *.sdi files).
To get a consistent backup, stop the server or lock and flush the relevant tables:
FLUSH TABLES tbl_list WITH READ LOCK;

You need only a read lock; this enables other clients to continue to query the tables while you are making a
copy of the files in the database directory. The flush is needed to ensure that the all active index pages are
written to disk before you start the backup. See Section 15.3.6, “LOCK TABLES and UNLOCK TABLES
Statements”, and Section 15.7.8.3, “FLUSH Statement”.
You can also create a binary backup simply by copying the table files, as long as the server is not updating
anything. (But note that table file copying methods do not work if your database contains InnoDB tables.
Also, even if the server is not actively updating data, InnoDB may still have modified data cached in
memory and not flushed to disk.)
For an example of this backup method, refer to the export and import example in Section 15.2.6, “IMPORT
TABLE Statement”.
Making Delimited-Text File Backups
To create a text file containing a table's data, you can use SELECT * INTO OUTFILE 'file_name'
FROM tbl_name. The file is created on the MySQL server host, not the client host. For this statement, the
output file cannot already exist because permitting files to be overwritten constitutes a security risk. See
Section 15.2.13, “SELECT Statement”. This method works for any kind of data file, but saves only table
data, not the table structure.
Another way to create text data files (along with files containing CREATE TABLE statements for the backed
up tables) is to use mysqldump with the --tab option. See Section 9.4.3, “Dumping Data in Delimited-
Text Format with mysqldump”.
To reload a delimited-text data file, use LOAD DATA or mysqlimport.
Making Incremental Backups by Enabling the Binary Log
MySQL supports incremental backups using the binary log. The binary log files provide you with the
information you need to replicate changes to the database that are made subsequent to the point at which
you performed a backup. Therefore, to allow a server to be restored to a point-in-time, binary logging must
be enabled on it, which is the default setting for MySQL 8.4 ; see Section 7.4.4, “The Binary Log”.
At the moment you want to make an incremental backup (containing all changes that happened since the
last full or incremental backup), you should rotate the binary log by using FLUSH LOGS. This done, you
need to copy to the backup location all binary logs which range from the one of the moment of the last full
or incremental backup to the last but one. These binary logs are the incremental backup; at restore time,
you apply them as explained in Section 9.5, “Point-in-Time (Incremental) Recovery”. The next time you do
a full backup, you should also rotate the binary log using FLUSH LOGS or mysqldump --flush-logs.
See Section 6.5.4, “mysqldump — A Database Backup Program”.
Making Backups Using Replicas
If you have performance problems with a server while making backups, one strategy that can help is to set
up replication and perform backups on the replica rather than on the source. See Section 19.4.1, “Using
Replication for Backups”.
If you are backing up a replica, you should back up its connection metadata repository and applier
metadata repository (see Section 19.2.4, “Relay Log and Replication Metadata Repositories”) when you
back up the replica's databases, regardless of the backup method you choose. This information is always
needed to resume replication after you restore the replica's data. If your replica is replicating LOAD DATA
statements, you should also back up any SQL_LOAD-* files that exist in the directory that the replica
uses for this purpose. The replica needs these files to resume replication of any interrupted LOAD DATA
