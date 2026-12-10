# 2.12 Downgrading MySQL

> Chapter: Chapter 2 Installing and Upgrading MySQL | Source PDF pages: 262–266

You can also store the dump in a file, transfer the file to the target machine, and then load the file into the
database there. For example, you can dump a database to a compressed file on the source machine like
this:
mysqldump --quick db_name | gzip > db_name.gz
Transfer the file containing the database contents to the target machine and run these commands there:
mysqladmin create db_name
gunzip < db_name.gz | mysql db_name
You can also use mysqldump and mysqlimport to transfer the database. For large tables, this is much
faster than simply using mysqldump. In the following commands, DUMPDIR represents the full path name
of the directory you use to store the output from mysqldump.
First, create the directory for the output files and dump the database:
mkdir DUMPDIR
mysqldump --tab=DUMPDIR db_name
Then transfer the files in the DUMPDIR directory to some corresponding directory on the target machine
and load the files into MySQL there:
mysqladmin create db_name           # create database
cat DUMPDIR/*.sql | mysql db_name   # create tables in database
mysqlimport db_name DUMPDIR/*.txt   # load data into tables
Do not forget to copy the mysql database because that is where the grant tables are stored. You might
have to run commands as the MySQL root user on the new machine until you have the mysql database
in place.
After you import the mysql database on the new machine, execute mysqladmin flush-privileges
so that the server reloads the grant table information.

## 2.12 Downgrading MySQL

This section describes the steps to downgrade a MySQL installation.
Downgrading is a less common operation than upgrade. Downgrading is typically performed because of a
compatibility or performance issue that occurs on a of some compatibility or performance issue that occurs
on a production system, and was not uncovered during initial upgrade verification on the test systems.
As with the upgrade procedure Section 2.11, “Upgrading MySQL”), perform and verify the downgrade
procedure on some test systems first, before using it on a production system.
Note
In the following discussion, MySQL commands that must be run using a MySQL
account with administrative privileges include -u root on the command line to
specify the MySQL root user. Commands that require a password for root also
include a -p option. Because -p is followed by no option value, such commands
prompt for the password. Type the password when prompted and press Enter.
SQL statements can be executed using the mysql command-line client (connect as
root to ensure that you have the necessary privileges).

### 2.12.1 Before You Begin

Review the information in this section before downgrading. Perform any recommended actions.

• Protect your data by taking a backup. The backup should include the mysql database, which contains
the MySQL system tables. See Section 7.2, “Database Backup Methods”.
• Review Section 2.12.2, “Downgrade Paths” to ensure that your intended downgrade path is supported.
• Review Section 2.12.3, “Downgrade Notes” for items that may require action before downgrading.
Note
The downgrade procedures described in the following sections assume you are
downgrading with data files created or modified by the newer MySQL version.
However, if you did not modify your data after upgrading, downgrading using
backups taken before upgrading to the new MySQL version is recommended.
Many of the changes described in Section 2.12.3, “Downgrade Notes” that
require action are not applicable when downgrading using backups taken before
upgrading to the new MySQL version.
• Use of new features, new configuration options, or new configuration option values that are not
supported by a previous release may cause downgrade errors or failures. Before downgrading, reverse
changes resulting from the use of new features and remove configuration settings that are not supported
by the release you are downgrading to.

### 2.12.2 Downgrade Paths

• Downgrade is only supported between General Availability (GA) releases.
• Downgrade from MySQL 5.6 to 5.5 is supported using the logical downgrade method.
• Downgrade that skips versions is not supported. For example, downgrading directly from MySQL 5.6 to
5.1 is not supported.
• Downgrade within a release series is supported. For example, downgrading from MySQL 5.6.z to 5.6.y
is supported. Skipping a release is also supported. For example, downgrading from MySQL 5.6.z to
5.6.x is supported.

### 2.12.3 Downgrade Notes

Before downgrading from MySQL 5.6, review the information in this section. Some items may require
action before downgrading.
System Tables
• The mysql.user system table in MySQL 5.6 has a password_expired column. The mysql.user
table in MySQL 5.5 does not. This means that an account with an expired password in MySQL 5.6 works
normally in MySQL 5.5.
• The mysql.host table was removed in MySQL 5.6.7. When downgrading to a previous release, startup
on the downgraded server fails with an error if the mysql.host table is not present. You can recreate
the table manually or restore it from a backup taken prior to upgrading to MySQL 5.6.7 or higher. To
recreate the table manually, retrieve the table definition from a pre-MySQL 5.6.7 instance using SHOW
CREATE TABLE, or see Bug #73634.
Data Types
• For TIME, DATETIME, and TIMESTAMP columns, the storage required for tables created before MySQL
5.6.4 differs from storage required for tables created in 5.6.4 and later. This is due to a change in 5.6.4

that permits these temporal types to have a fractional part. To downgrade to a version older than 5.6.4,
dump affected tables with mysqldump before downgrading, and reload the tables after downgrading.
The following query identifies tables and columns that may be affected by this problem. Some of
them are system tables in the mysql database (such as columns_priv and proxies_priv). This
means that mysql is one of the databases you must dump and reload, or server startup may fail after
downgrading.
SELECT TABLE_SCHEMA, TABLE_NAME, COLUMN_NAME, DATA_TYPE
FROM INFORMATION_SCHEMA.COLUMNS
WHERE DATA_TYPE IN ('TIME','DATETIME','TIMESTAMP')
ORDER BY TABLE_SCHEMA, TABLE_NAME, COLUMN_NAME;
InnoDB
• InnoDB search indexes (with a type of FULLTEXT), introduced in MySQL 5.6.4, are not compatible
with earlier versions of MySQL, including earlier releases in the 5.6 series. Drop such indexes before
performing a downgrade.
InnoDB tables with FULLTEXT indexes can be identified using an INFORMATION_SCHEMA query. For
example:
SELECT a.NAME AS Table_name, b.NAME AS Index_name
  FROM INFORMATION_SCHEMA.INNODB_SYS_TABLES a,
       INFORMATION_SCHEMA.INNODB_SYS_INDEXES b
  WHERE a.TABLE_ID = b.TABLE_ID
        AND b.TYPE = 32;
• InnoDB small page sizes specified by the innodb_page_size configuration option, introduced in
MySQL 5.6.4, are not compatible with earlier versions of MySQL, including earlier releases in the 5.6
series. Dump all InnoDB tables in instances that use a smaller InnoDB page size, drop the tables, and
re-create and reload them after the downgrade.
• Tables created using persistent statistics table options (STATS_PERSISTENT, STATS_AUTO_RECALC,
and STATS_SAMPLE_PAGES) introduced in MySQL 5.6.6, are not compatible with earlier releases (Bug
#70778). Remove the options from table definitions prior to downgrading. For information about these
options, see Section 14.8.11.1, “Configuring Persistent Optimizer Statistics Parameters”.
• The innodb_log_file_size default and maximum values were increased in MySQL 5.6. Before
downgrading, ensure that the configured log file size is compatible with the previous release.
• In MySQL 5.6.3, the length limit for index prefix keys is increased from 767 bytes to 3072 bytes, for
InnoDB tables using ROW_FORMAT=DYNAMIC or ROW_FORMAT=COMPRESSED. See Section 14.22,
“InnoDB Limits” for details. This change is also backported to MySQL 5.5.14. If you downgrade from one
of these releases or higher, to an earlier release with a lower length limit, the index prefix keys could be
truncated at 767 bytes or the downgrade could fail. This issue could only occur if the configuration option
innodb_large_prefix was enabled on the server being downgraded.
Replication
• As of MySQL 5.6, the relay-log.info file contains a line count and a replication delay value, so the
file format differs from that in older versions. See Section 17.2.2.2, “Replication Metadata Repositories”.
If you downgrade a replica server to a version older than MySQL 5.6, the older server does not read the
file correctly. To address this, modify the file in a text editor to delete the initial line containing the number
of lines.
• Beginning with MySQL 5.6.6, the MySQL Server employs Version 2 binary log events when writing the
binary log. Binary logs written using Version 2 log events cannot by read by earlier versions of MySQL

Server. To generate a binary log that is written using Version 1 log events readable by older servers,
start the MySQL 5.6.6 or later server using --log-bin-use-v1-row-events=1, which forces the
server to employ Version 1 events when writing the binary log.
• The MySQL 5.6.5 release introduced global transaction identifiers (GTIDs) for MySQL Replication. If you
enabled GTIDs in MySQL 5.6 and want to downgrade to a MySQL release that does not support GTIDs,
you must disable GTIDs before downgrading (see Section 17.1.3.5, “Disabling GTID Transactions”).

### 2.12.4 Downgrading Binary and Package-based Installations on Unix/Linux

This section describes how to downgrade MySQL binary and package-based installations on Unix/Linux.
In-place and logical downgrade methods are described.
• In-Place Downgrade
• Logical Downgrade
In-Place Downgrade
In-place downgrade involves shutting down the new MySQL version, replacing the new MySQL binaries or
packages with the old ones, and restarting the old MySQL version on the existing data directory.
In-place downgrade is supported for downgrades between GA releases within the same release series.
In-place downgrade is not supported for MySQL APT, SLES, and Yum repository installations.
To perform an in-place downgrade:
1. Review the information in Section 2.12.1, “Before You Begin”.
2. If you use XA transactions with InnoDB, run XA RECOVER before downgrading to check for
uncommitted XA transactions. If results are returned, either commit or rollback the XA transactions by
issuing an XA COMMIT or XA ROLLBACK statement.
3. If you use InnoDB, configure MySQL to perform a slow shutdown by setting
innodb_fast_shutdown to 0. For example:
mysql -u root -p --execute="SET GLOBAL innodb_fast_shutdown=0"
With a slow shutdown, InnoDB performs a full purge and change buffer merge before shutting down,
which ensures that data files are fully prepared in case of file format differences between releases.
4. Shut down the newer MySQL server. For example:
mysqladmin -u root -p shutdown
5. After the slow shutdown, remove the InnoDB redo log files (the ib_logfile* files) from the data
directory to avoid downgrade issues related to redo log file format changes that may have occurred
between releases.
rm ib_logfile*
6. Downgrade the MySQL binaries or packages in-place by replacing the newer binaries or packages with
the older ones.
7. Start the older (downgraded) MySQL server, using the existing data directory. For example:
mysqld_safe --user=mysql --datadir=/path/to/existing-datadir

8. Run mysql_upgrade. For example:
mysql_upgrade -u root -p
9. Shut down and restart the MySQL server to ensure that any changes made to the system tables take
effect. For example:
mysqladmin -u root -p shutdown
mysqld_safe --user=mysql --datadir=/path/to/existing-datadir
Logical Downgrade
Logical downgrade involves using mysqldump to dump all tables from the new MySQL version, and then
loading the dump file into the old MySQL version.
Logical downgrades are supported for downgrades between releases within the same release series and
for downgrades to the previous release level. Only downgrades between General Availability (GA) releases
are supported. Before proceeding, review Section 2.12.1, “Before You Begin”.
Note
For MySQL APT, SLES, and Yum repository installations, only downgrades to the
previous release level are supported. Where the instructions call for initializing
an older instance, use the package management utility to remove MySQL 5.6
packages and install MySQL 5.5 packages.
To perform a logical downgrade:
1. Review the information in Section 2.12.1, “Before You Begin”.
2. Dump all databases. For example:
mysqldump -u root -p
  --add-drop-table --routines --events
  --all-databases --force > data-for-downgrade.sql
3. Shut down the newer MySQL server. For example:
mysqladmin -u root -p shutdown
4. Initialize an older MySQL instance, with a new data directory. For example:
scripts/mysql_install_db --user=mysql
5. Start the older MySQL server, using the new data directory. For example:
mysqld_safe --user=mysql --datadir=/path/to/new-datadir
6. Load the dump file into the older MySQL server. For example:
mysql -u root -p --force < data-for-upgrade.sql
7. Run mysql_upgrade. For example:
mysql_upgrade -u root -p
8. Shut down and restart the MySQL server to ensure that any changes made to the system tables take
effect. For example:
mysqladmin -u root -p shutdown
