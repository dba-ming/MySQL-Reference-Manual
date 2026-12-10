# 17.1 Replication Configuration

> Chapter: Chapter 17 Replication | Source PDF pages: 2440–2535

• Analytics - live data can be created on the source, while the analysis of the information can take place on
the replica without affecting the performance of the source.
• Long-distance data distribution - if a branch office would like to work with a copy of your main data, you
can use replication to create a local copy of the data for their use without requiring permanent access to
the source.
Replication in MySQL features support for one-way, asynchronous replication, in which one server acts
as the source, while one or more other servers act as replicas. This is in contrast to the synchronous
replication which is a characteristic of NDB Cluster (see Chapter 18, MySQL NDB Cluster 7.3 and NDB
Cluster 7.4). In MySQL 5.6, an interface to semisynchronous replication is supported in addition to
the built-in asynchronous replication. With semisynchronous replication, a commit performed on the
source blocks before returning to the session that performed the transaction until at least one replica
acknowledges that it has received and logged the events for the transaction. See Section 17.3.9,
“Semisynchronous Replication” MySQL 5.6 also supports delayed replication such that a replica server
deliberately lags behind the source by at least a specified amount of time. See Section 17.3.10, “Delayed
Replication”. For scenarios where synchronous replication is required, use NDB Cluster (see Chapter 18,
MySQL NDB Cluster 7.3 and NDB Cluster 7.4).
There are a number of solutions available for setting up replication between two servers, but the best
method to use depends on the presence of data and the engine types you are using. For more information
on the available options, see Section 17.1.1, “How to Set Up Replication”.
There are two core types of replication format, Statement Based Replication (SBR), which replicates entire
SQL statements, and Row Based Replication (RBR), which replicates only the changed rows. You may
also use a third variety, Mixed Based Replication (MBR). For more information on the different replication
formats, see Section 17.1.2, “Replication Formats”. In MySQL 5.6, statement-based format is the default.
MySQL 5.6.5 and later supports transactional replication based on global transaction identifiers (GTIDs).
When using this type of replication, it is not necessary to work directly with log files or positions within
these files, which greatly simplifies many common replication tasks. Because replication using GTIDs is
entirely transactional, consistency between source and replica is guaranteed as long as all transactions
committed on the source have also been applied on the replica. For more information about GTIDs and
GTID-based replication, see Section 17.1.3, “Replication with Global Transaction Identifiers”.
Replication is controlled through a number of different options and variables. These control the core
operation of the replication, timeouts, and the databases and filters that can be applied on databases and
tables. For more information on the available options, see Section 17.1.4, “Replication and Binary Logging
Options and Variables”.
You can use replication to solve a number of different problems, including problems with performance,
supporting the backup of different databases, and as part of a larger solution to alleviate system failures.
For information on how to address these issues, see Section 17.3, “Replication Solutions”.
For notes and tips on how different data types and statements are treated during replication, including
details of replication features, version compatibility, upgrades, and problems and their resolution, including
an FAQ, see Section 17.4, “Replication Notes and Tips”.
For detailed information on the implementation of replication, how replication works, the process and
contents of the binary log, background threads and the rules used to decide how statements are recorded
and replication, see Section 17.2, “Replication Implementation”.

## 17.1 Replication Configuration

Replication between servers in MySQL is based on the binary logging mechanism. The MySQL instance
operating as the replication source server (the source of the database changes) writes updates and
changes as “events” to the binary log. The information in the binary log is stored in different logging formats

according to the database changes being recorded. Replicas are configured to read the binary log from the
source and to execute the events in the binary log on the replica's local database.
Important
You cannot configure the source to log only certain events.
The source is “dumb” in this scenario. Once binary logging has been enabled, all statements are recorded
in the binary log. Each replica receives a copy of the entire contents of the binary log. It is the responsibility
of the replica to decide which statements in the binary log should be executed; you cannot configure the
source to log only certain events. If you do not specify otherwise, all events in the source's binary log are
executed on the replica. If required, you can configure the replica to process only events that apply to
particular databases or tables.
Each replica keeps a record of the binary log coordinates: The file name and position within the file that it
has read and processed from the source. This means that multiple replicas can be connected to the source
and executing different parts of the same binary log. Because the replicas control this process, individual
replicas can be connected and disconnected from the server without affecting the source's operation. Also,
because each replica records the current position within the binary log, it is possible for replicas to be
disconnected, reconnect and then resume processing.
The source and each replica must be configured with a unique ID (using the server_id system variable).
In addition, each replica must be configured with information about the source's host name, log file name,
and position within that file. These details can be controlled from within a MySQL session using the
CHANGE MASTER TO statement on the replica. The details are stored within the replica's connection
metadata repository, which can be either a file or a table (see Section 17.2.2, “Relay Log and Replication
Metadata Repositories”).
This section describes the setup and configuration required for a replication environment, including step-
by-step instructions for creating a new replication environment. The major components of this section are:
• For a guide to setting up two or more servers for replication, Section 17.1.1, “How to Set Up Replication”,
deals with the configuration of the systems and provides methods for copying data between the source
and replicas.
• Events in the binary log are recorded using a number of formats. These are referred to as statement-
based replication (SBR) or row-based replication (RBR). A third type, mixed-format replication (MIXED),
uses SBR or RBR replication automatically to take advantage of the benefits of both SBR and RBR
formats when appropriate. The different formats are discussed in Section 17.1.2, “Replication Formats”.
• Detailed information on the different configuration options and variables that apply to replication is
provided in Section 17.1.4, “Replication and Binary Logging Options and Variables”.
• Once started, the replication process should require little administration or monitoring. However, for
advice on common tasks that you may want to execute, see Section 17.1.5, “Common Replication
Administration Tasks”.

### 17.1.1 How to Set Up Replication

This section describes how to set up complete replication of a MySQL server. There are a number of
different methods for setting up replication, and the exact method to use depends on how you are setting
up replication, and whether you already have data within your source database.
There are some generic tasks that are common to all replication setups:
• On the source, you must enable binary logging and configure a unique server ID. This might require a
server restart. See Section 17.1.1.1, “Setting the Replication Source Configuration”.

• On each replica that you want to connect to the source, you must configure a unique server ID. This
might require a server restart. See Section 17.1.1.2, “Setting the Replica Configuration”.
• Optionally, create a separate user for your replicas to use during authentication with the source when
reading the binary log for replication. See Section 17.1.1.3, “Creating a User for Replication”.
• Before creating a data snapshot or starting the replication process, you should record the position of
the binary log on the source. You need this information when configuring the replica so that the replica
knows where within the binary log to start executing events. See Section 17.1.1.4, “Obtaining the
Replication Source Binary Log Coordinates”.
• If you already have data on your source and want to use it to synchronize your replica, you need to
create a data snapshot. There are different methods to create the database snapshot, depending
on the size of the database and the location of the files. Create a snapshot using mysqldump (see
Section 17.1.1.5, “Creating a Data Snapshot Using mysqldump”) or by copying the data files directly (see
Section 17.1.1.6, “Creating a Data Snapshot Using Raw Data Files”).
• Configure the replica with settings for connecting to the source, such as the host name, login credentials,
and binary log file name and position. See Section 17.1.1.10, “Setting the Source Configuration on the
Replica”.
After configuring the basic options, select your scenario:
• To set up replication for a fresh installation of a source and replicas that contain no data, see
Section 17.1.1.7, “Setting Up Replication with New Source and Replicas”.
• To set up replication of a new source using the data from an existing MySQL server, see
Section 17.1.1.8, “Setting Up Replication with Existing Data”.
• To add replicas to an existing replication environment, see Section 17.1.1.9, “Introducing Additional
Replicas to an Existing Replication Environment”.
Before administering MySQL replication servers, read this entire chapter and try all statements mentioned
in Section 13.4.1, “SQL Statements for Controlling Replication Source Servers”, and Section 13.4.2, “SQL
Statements for Controlling Replica Servers”. Also familiarize yourself with the replication startup options
described in Section 17.1.4, “Replication and Binary Logging Options and Variables”.
Note
Certain steps within the setup process require the SUPER privilege. If you do not
have this privilege, it might not be possible to enable replication.

#### 17.1.1.1 Setting the Replication Source Configuration

On a replication source server, you must enable binary logging and establish a unique server ID. If this has
not already been done, a server restart is required.
Binary logging must be enabled on the source because the binary log is the basis for replicating changes
from the source to its replicas. If binary logging is not enabled using the log-bin option, replication is not
possible.
Each server within a replication group must be configured with a unique server ID. This ID is used to
identify individual servers within the group, and must be a positive integer between 1 and (232)−1. How you
organize and select the numbers is your choice.
To configure the binary log and server ID options, shut down the MySQL server and edit the my.cnf or
my.ini file. Within the [mysqld] section of the configuration file, add the log-bin and server-id

options. If these options already exist, but are commented out, uncomment the options and alter them
according to your needs. For example, to enable binary logging using a log file name prefix of mysql-bin,
and configure a server ID of 1, use these lines:
[mysqld]
log-bin=mysql-bin
server-id=1
After making the changes, restart the server.
Note
If you do not set server_id (or set it explicitly to its default value of 0), the source
refuses any connections from replicas.
Note
For the greatest possible durability and consistency in a
replication setup using InnoDB with transactions, you should use
innodb_flush_log_at_trx_commit=1 and sync_binlog=1 in the source
my.cnf file.
Note
Ensure that the skip_networking system variable is not enabled on your
replication source server. If networking has been disabled, the replica can not
communicate with the source and replication fails.

#### 17.1.1.2 Setting the Replica Configuration

On a replica, you must establish a unique server ID. If this has not already been done, this part of replica
setup requires a server restart.
If the replica server ID is not already set, or the current value conflicts with the value that you have chosen
for the replication source server, shut down the replica server and edit the [mysqld] section of the
configuration file to specify a unique server ID. For example:
[mysqld]
server-id=2
After making the changes, restart the server.
If you are setting up multiple replicas, each one must have a unique server_id value that differs from
that of the source and from any of the other replicas.
Note
If you do not set server_id (or set it explicitly to its default value of 0), the replica
refuses to connect to a source.
You do not have to enable binary logging on the replica for replication to be set up. However, if you enable
binary logging on the replica, you can use the replica's binary log for data backups and crash recovery, and
also use the replica as part of a more complex replication topology. For example, where this replica then
acts as a source to other replicas.

#### 17.1.1.3 Creating a User for Replication

Each replica connects to the source using a MySQL user name and password, so there must be a user
account on the source server that the replica can use to connect. Any account can be used for this

operation, providing it has been granted the REPLICATION SLAVE privilege. You can choose to create a
different account for each replica, or connect to the source using the same account for each replica.
Although you do not have to create an account specifically for replication, you should be aware that the
replication user name and password are stored in plain text in the replica's connection metadata repository
file or table (see Section 17.2.2.2, “Replication Metadata Repositories”). Therefore, you may want to
create a separate account that has privileges only for the replication process, to minimize the possibility of
compromise to other accounts.
To create a new account, use CREATE USER. To grant this account the privileges required for replication,
use the GRANT statement. If you create an account solely for the purposes of replication, that account
needs only the REPLICATION SLAVE privilege. For example, to set up a new user, repl, that can
connect for replication from any host within the example.com domain, issue these statements on the
source:
mysql> CREATE USER 'repl'@'%.example.com' IDENTIFIED BY 'password';
mysql> GRANT REPLICATION SLAVE ON *.* TO 'repl'@'%.example.com';
See Section 13.7.1, “Account Management Statements”, for more information on statements for
manipulation of user accounts.

#### 17.1.1.4 Obtaining the Replication Source Binary Log Coordinates

To configure the replica to start the replication process at the correct point, you need to note the source's
current coordinates within its binary log.
Warning
This procedure uses FLUSH TABLES WITH READ LOCK, which blocks COMMIT
operations for InnoDB tables.
If you have existing data on your source server that you want to synchronize on your replicas before
starting the replication process, you must stop processing statements on the source, and then obtain
its current binary log coordinates and dump its data, before permitting the source to continue executing
statements. If you do not stop the execution of statements, the data dump and the source status
information that you use does not match and you may end up with inconsistent or corrupted databases on
the replicas.
If you are planning to shut down the source to create a data snapshot, you can optionally skip this
procedure and instead store a copy of the binary log index file along with the data snapshot. In that
situation, the source creates a new binary log file on restart. The source's binary log coordinates where the
replica must start the replication process are therefore the start of that new file, which is the next binary log
file on the source following after the files that are listed in the copied binary log index file.
To obtain the source's binary log coordinates, follow these steps:
1. Start a session on the source by connecting to it with the command-line client, and flush all tables and
block write statements by executing the FLUSH TABLES WITH READ LOCK statement:
mysql> FLUSH TABLES WITH READ LOCK;
Warning
Leave the client from which you issued the FLUSH TABLES statement running
so that the read lock remains in effect. If you exit the client, the lock is released.
2. In a different session on the source, use the SHOW MASTER STATUS statement to determine the
current binary log file name and position:

mysql > SHOW MASTER STATUS;
+------------------+----------+--------------+------------------+
| File             | Position | Binlog_Do_DB | Binlog_Ignore_DB |
+------------------+----------+--------------+------------------+
| mysql-bin.000003 | 73       | test         | manual,mysql     |
+------------------+----------+--------------+------------------+
The File column shows the name of the log file and Position shows the position within the file. In
this example, the binary log file is mysql-bin.000003 and the position is 73. Record these values.
You need them later when you are setting up the replica. They represent the replication coordinates at
which the replica should begin processing new updates from the source.
If the source has been running previously without binary logging enabled, the log file name and position
values displayed by SHOW MASTER STATUS or mysqldump --master-data is empty. In that case,
the values that you need to use later when specifying the binary log file and position are the empty
string ('') and 4.
You now have the information you need to enable the replica to start reading from the binary log in the
correct place to start replication.
If you have existing data that needs be to synchronized with the replica before you start replication, leave
the client running so that the lock remains in place and then proceed to Section 17.1.1.5, “Creating a Data
Snapshot Using mysqldump”, or Section 17.1.1.6, “Creating a Data Snapshot Using Raw Data Files”. The
idea here is to prevent any further changes so that the data copied to the replicas is in synchrony with the
source.
If you are setting up a brand new source and replica replication group, you can exit the first session to
release the read lock.

#### 17.1.1.5 Creating a Data Snapshot Using mysqldump

One way to create a snapshot of the data in an existing source database is to use the mysqldump tool to
create a dump of all the databases you want to replicate. Once the data dump has been completed, you
then import this data into the replica before starting the replication process.
The example shown here dumps all databases to a file named dbdump.db, and includes the --master-
data option which automatically appends the CHANGE MASTER TO statement required on the replica to
start the replication process:
$> mysqldump --all-databases --master-data > dbdump.db
If you do not use --master-data, then it is necessary to lock all tables in a separate session manually
(using FLUSH TABLES WITH READ LOCK) prior to running mysqldump, then exiting or running UNLOCK
TABLES from the second session to release the locks. You must also obtain binary log position information
matching the snapshot, using SHOW MASTER STATUS, and use this to issue the appropriate CHANGE
MASTER TO statement when starting the replica.
When choosing databases to include in the dump, remember that you need to filter out databases on each
replica that you do not want to include in the replication process.
To import the data, either copy the dump file to the replica, or access the file from the source when
connecting remotely to the replica.

#### 17.1.1.6 Creating a Data Snapshot Using Raw Data Files

If your database is large, copying the raw data files can be more efficient than using mysqldump and
importing the file on each replica. This technique skips the overhead of updating indexes as the INSERT
statements are replayed.

Using this method with tables in storage engines with complex caching or logging algorithms requires
extra steps to produce a perfect “point in time” snapshot: the initial copy command might leave out cache
information and logging updates, even if you have acquired a global read lock. How the storage engine
responds to this depends on its crash recovery abilities.
This method also does not work reliably if the source and replica have different values for
ft_stopword_file, ft_min_word_len, or ft_max_word_len and you are copying tables having full-
text indexes.
If you use InnoDB tables, you can use the mysqlbackup command from the MySQL Enterprise
Backup component to produce a consistent snapshot. This command records the log name and offset
corresponding to the snapshot to be later used on the replica. MySQL Enterprise Backup is a commercial
product that is included as part of a MySQL Enterprise subscription. See Section 24.2, “MySQL Enterprise
Backup Overview” for detailed information.
Otherwise, use the cold backup technique to obtain a reliable binary snapshot of InnoDB tables: copy all
data files after doing a slow shutdown of the MySQL Server.
To create a raw data snapshot of MyISAM tables, you can use standard copy tools such as cp or copy, a
remote copy tool such as scp or rsync, an archiving tool such as zip or tar, or a file system snapshot
tool such as dump, providing that your MySQL data files exist on a single file system. If you are replicating
only certain databases, copy only those files that relate to those tables. (For InnoDB, all tables in all
databases are stored in the system tablespace files, unless you have the innodb_file_per_table
option enabled.)
You might want to specifically exclude the following files from your archive:
• Files relating to the mysql database.
• The replica's connection metadata repository file, if used (see Section 17.2.2, “Relay Log and Replication
Metadata Repositories”).
• The source's binary log files, with the exception of the binary log index file if you are going to use this to
locate the source's binary log coordinates for the replica.
• Any relay log files.
To get the most consistent results with a raw data snapshot, shut down the source server during the
process, as follows:
1. Acquire a read lock and get the source's status. See Section 17.1.1.4, “Obtaining the Replication
Source Binary Log Coordinates”.
2. In a separate session, shut down the source server:
$> mysqladmin shutdown
3. Make a copy of the MySQL data files. The following examples show common ways to do this. You need
to choose only one of them:
$> tar cf /tmp/db.tar ./data
$> zip -r /tmp/db.zip ./data
$> rsync --recursive ./data /tmp/dbdata
4. Restart the source server.
If you are not using InnoDB tables, you can get a snapshot of the system from a source without shutting
down the server as described in the following steps:

1. Acquire a read lock and get the source's status. See Section 17.1.1.4, “Obtaining the Replication
Source Binary Log Coordinates”.
2. Make a copy of the MySQL data files. The following examples show common ways to do this. You need
to choose only one of them:
$> tar cf /tmp/db.tar ./data
$> zip -r /tmp/db.zip ./data
$> rsync --recursive ./data /tmp/dbdata
3. In the client where you acquired the read lock, release the lock:
mysql> UNLOCK TABLES;
Once you have created the archive or copy of the database, copy the files to each replica before starting
the replication process.

#### 17.1.1.7 Setting Up Replication with New Source and Replicas

The easiest and most straightforward method for setting up replication is to use new source and replica
servers.
You can also use this method if you are setting up new servers but have an existing dump of the
databases from a different server that you want to load into your replication configuration. By loading the
data into a new source, the data is automatically replicated to the replicas.
To set up replication between a new source and replica:
1. Configure the MySQL source with the necessary configuration properties. See Section 17.1.1.1,
“Setting the Replication Source Configuration”.
2. Start up the MySQL source.
3. Set up a user. See Section 17.1.1.3, “Creating a User for Replication”.
4. Obtain the source's status information, or a copy of the source's binary log index file made during a
shutdown for the data snapshot. See Section 17.1.1.4, “Obtaining the Replication Source Binary Log
Coordinates”.
5. On the source, release the read lock:
mysql> UNLOCK TABLES;
6. On the replica, edit the MySQL configuration. See Section 17.1.1.2, “Setting the Replica Configuration”.
7. Start up the MySQL replica server.
8. Execute a CHANGE MASTER TO statement to set the replication source server configuration. See
Section 17.1.1.10, “Setting the Source Configuration on the Replica”.
Perform the replica setup steps on each replica.
Because there is no data to load or exchange on a new server configuration you do not need to copy or
import any information.
If you are setting up a new replication environment using the data from a different existing database server,
you must now run the dump file generated from that server on the new source. The database updates are
automatically propagated to the replicas:
$> mysql -h source < fulldb.dump

#### 17.1.1.8 Setting Up Replication with Existing Data

When setting up replication with existing data, you must decide how best to get the data from the source to
the replica before starting the replication service.
The basic process for setting up replication with existing data is as follows:
1. With the MySQL source running, create a user to be used by the replica when connecting to the source
during replication. See Section 17.1.1.3, “Creating a User for Replication”.
2. If you have not already configured the server_id system variable and enabled binary logging on the
source server, you must shut it down to configure these options. See Section 17.1.1.1, “Setting the
Replication Source Configuration”.
If you have to shut down your source server, this is a good opportunity to take a snapshot of its
databases. You should obtain the source status (see Section 17.1.1.4, “Obtaining the Replication
Source Binary Log Coordinates”) before taking down the source, updating the configuration and taking
a snapshot. For information on how to create a snapshot using raw data files, see Section 17.1.1.6,
“Creating a Data Snapshot Using Raw Data Files”.
3. If your source server is already correctly configured, obtain its status (see Section 17.1.1.4, “Obtaining
the Replication Source Binary Log Coordinates”) and then use mysqldump to take a snapshot (see
Section 17.1.1.5, “Creating a Data Snapshot Using mysqldump”) or take a raw snapshot of the live
server using the guide in Section 17.1.1.6, “Creating a Data Snapshot Using Raw Data Files”.
4. Update the configuration of the replica. See Section 17.1.1.2, “Setting the Replica Configuration”.
5. The next step depends on how you created the snapshot of data on the source.
If you used mysqldump:
a. Start the replica, using the --skip-slave-start option so that replication does not start.
b. Import the dump file:
$> mysql < fulldb.dump
If you created a snapshot using the raw data files:
a. Extract the data files into the replica's data directory. For example:
$> tar xvf dbdump.tar
You may need to set permissions and ownership on the files so that the replica server can access
and modify them.
b. Start the replica, using the --skip-slave-start option so that replication does not start.
6. Configure the replica with the replication coordinates from the source. This tells the replica the binary
log file and position within the file where replication needs to start. Also, configure the replica with the
login credentials and host name of the source. For more information on the CHANGE MASTER TO
statement required, see Section 17.1.1.10, “Setting the Source Configuration on the Replica”.
7. Start the replication threads:
mysql> START SLAVE;
After you have performed this procedure, the replica should connect to the source and catch up on any
updates that have occurred since the snapshot was taken.

If you have forgotten to set the server_id system variable for the source, replicas cannot connect to it.
If you have forgotten to set the server_id system variable for the replica, you get the following error in
the replica's error log:
Warning: You should set server-id to a non-0 value if master_host
is set; we will force server id to 2, but this MySQL server will
not act as a slave.
You also find error messages in the replica's error log if it is not able to replicate for any other reason.
The replica uses information stored in its connection metadata repository to keep track of how much
of the source's binary log it has processed. The repository can be in the form of files or a table, as
determined by the value set for the master_info_repository system variable. When a replica runs
with master_info_repository=FILE, you can find in its data directory two files, named master.info
and relay-log.info. If master_info_repository=TABLE instead, this information is saved in the
table master_slave_info in the mysql system database. In either case, do not remove or edit the files
or table unless you know exactly what you are doing and fully understand the implications. Even in that
case, it is preferred that you use the CHANGE MASTER TO statement to change replication parameters.
The replica can use the values specified in the statement to update the status files automatically. See
Section 17.2.2, “Relay Log and Replication Metadata Repositories”, for more information.
Note
The contents of the connection metadata repository override some of the server
options specified on the command line or in my.cnf. See Section 17.1.4,
“Replication and Binary Logging Options and Variables”, for more details.
A single snapshot of the source suffices for multiple replicas. To set up additional replicas, use the same
source snapshot and follow the replica portion of the procedure just described.

#### 17.1.1.9 Introducing Additional Replicas to an Existing Replication Environment

You can add another replica to an existing replication configuration without stopping the source. To do
this, you can set up the new replica by copying the data directory of an existing replica, and giving the new
replica a different server ID (which is user-specified) and server UUID (which is generated at startup).
To duplicate an existing replica:
1. Stop the existing replica and record the replica status information, particularly the source's binary log
file and relay log file positions. You can view the replica status by issuing SHOW SLAVE STATUS as
follows:
mysql> STOP SLAVE;
mysql> SHOW SLAVE STATUS\G
2. Shut down the existing replica:
$> mysqladmin shutdown
3. Copy the data directory from the existing replica to the new replica, including the log files and relay log
files. You can do this by creating an archive using tar or WinZip, or by performing a direct copy using
a tool such as cp or rsync.
Important
• Before copying, verify that all the files relating to the existing replica actually
are stored in the data directory. For example, the InnoDB system tablespace,
undo tablespace, and redo log might be stored in an alternative location.

InnoDB tablespace files and file-per-table tablespaces might have been
created in other directories. The binary logs and relay logs for the replica
might be in their own directories outside the data directory. Check through
the system variables that are set for the existing replica and look for any
alternative paths that have been specified. If you find any, copy these
directories over as well.
• During copying, if files have been used for the replication metadata
repositories (see Section 17.2.2, “Relay Log and Replication Metadata
Repositories”), which is the default in MySQL 5.6, ensure that you also copy
these files from the existing replica to the new replica. If tables have been
used for the repositories, the tables are in the data directory.
• After copying, delete the auto.cnf file from the copy of the data directory on
the new replica, so that the new replica is started with a different generated
server UUID. The server UUID must be unique.
A common problem that is encountered when adding new replicas is that the new slave fails with a
series of warning and error messages like these:
071118 16:44:10 [Warning] Neither --relay-log nor --relay-log-index were used; so
replication may break when this MySQL server acts as a slave and has his hostname
changed!! Please use '--relay-log=new_replica_hostname-relay-bin' to avoid this problem.
071118 16:44:10 [ERROR] Failed to open the relay log './old_replica_hostname-relay-bin.003525'
(relay_log_pos 22940879)
071118 16:44:10 [ERROR] Could not find target log during relay log initialization
071118 16:44:10 [ERROR] Failed to initialize the master info structure
This situation can occur if the relay_log system variable is not specified, as the relay log files
contain the host name as part of their file names. This is also true of the relay log index file if the
relay_log_index system variable is not used. For more information about these variables, see
Section 17.1.4, “Replication and Binary Logging Options and Variables”.
To avoid this problem, use the same value for relay_log on the new replica that was
used on the existing replica. If this option was not set explicitly on the existing replica, use
existing_replica_hostname-relay-bin. If this is not possible, copy the existing replica's relay
log index file to the new replica and set the relay_log_index system variable on the new replica to
match what was used on the existing replica. If this option was not set explicitly on the existing replica,
use existing_replica_hostname-relay-bin.index. Alternatively, if you have already tried to
start the new replica after following the remaining steps in this section and have encountered errors like
those described previously, then perform the following steps:
a. If you have not already done so, issue STOP SLAVE on the new replica.
If you have already started the existing replica again, issue STOP SLAVE on the existing replica as
well.
b. Copy the contents of the existing replica's relay log index file into the new replica's relay log index
file, making sure to overwrite any content already in the file.
c.
Proceed with the remaining steps in this section.
4. When copying is complete, restart the existing replica.
5. On the new replica, edit the configuration and give the new replica a unique server ID (using the
server_id system variable) that is not used by the source or any of the existing replicas.

6. Start the new replica server, specifying the --skip-slave-start option so that replication does not
start yet. Issue SHOW SLAVE STATUS to confirm that the new replica has the correct settings when
compared with the existing replica. Also display the server ID and server UUID and verify that these are
correct and unique for the new replica.
7. Start the replication threads by issuing a START SLAVE statement:
mysql> START SLAVE;
The new replica now uses the information in its connection metadata repository to start the replication
process.

#### 17.1.1.10 Setting the Source Configuration on the Replica

To set up the replica to communicate with the source for replication, you must tell the replica the necessary
connection information. To do this, execute the following statement on the replica, replacing the option
values with the actual values relevant to your system:
mysql> CHANGE MASTER TO
    ->     MASTER_HOST='source_host_name',
    ->     MASTER_USER='replication_user_name',
    ->     MASTER_PASSWORD='replication_password',
    ->     MASTER_LOG_FILE='recorded_log_file_name',
    ->     MASTER_LOG_POS=recorded_log_position;
Note
Replication cannot use Unix socket files. You must be able to connect to the
replication source server using TCP/IP.
The CHANGE MASTER TO statement has other options as well. For example, it is possible to set up secure
replication using SSL. For a full list of options, and information about the maximum permissible length for
the string-valued options, see Section 13.4.2.1, “CHANGE MASTER TO Statement”.

### 17.1.2 Replication Formats

Replication works because events written to the binary log are read from the source and then processed
on the replica. The events are recorded within the binary log in different formats according to the type of
event. The different replication formats used correspond to the binary logging format used when the events
were recorded in the source's binary log. The correlation between binary logging formats and the terms
used during replication are:
• When using statement-based binary logging, the source writes SQL statements to the binary log.
Replication of the source to the replica works by executing the SQL statements on the replica. This
is called statement-based replication (often abbreviated as SBR), which corresponds to the standard
MySQL statement-based binary logging format. Replication capabilities in MySQL version 5.1.4 and
earlier used this format exclusively.
• When using row-based logging, the source writes events to the binary log that indicate how individual
table rows are changed. Replication of the source to the replica works by copying the events
representing the changes to the table rows to the replica. This is called row-based replication (often
abbreviated as RBR). In row-based replication, the source writes events to the binary log that indicate
how individual table rows are changed.
• You can also configure MySQL to use a mix of both statement-based and row-based logging, depending
on which is most appropriate for the change to be logged. This is called mixed-format logging. When
using mixed-format logging, a statement-based log is used by default. Depending on certain statements,

and also the storage engine being used, the log is automatically switched to row-based in particular
cases. Replication using the mixed format is often referred to as mixed-based replication or mixed-format
replication. For more information, see Section 5.4.4.3, “Mixed Binary Logging Format”.
In MySQL 5.6, statement-based format is the default.
NDB Cluster.
 The default binary logging format in all MySQL NDB Cluster 7.3 and MySQL NDB Cluster
7.4 releases is MIXED. You should note that NDB Cluster Replication always uses row-based replication,
and that the NDB storage engine is incompatible with statement-based replication. See Section 18.7.2,
“General Requirements for NDB Cluster Replication”, for more information.
When using MIXED format, the binary logging format is determined in part by the storage engine being
used and the statement being executed. For more information on mixed-format logging and the rules
governing the support of different logging formats, see Section 5.4.4.3, “Mixed Binary Logging Format”.
The logging format in a running MySQL server is controlled by setting the binlog_format server system
variable. This variable can be set with session or global scope. The rules governing when and how the
new setting takes effect are the same as for other MySQL server system variables. Setting the variable for
the current session lasts only until the end of that session, and the change is not visible to other sessions.
Setting the variable globally takes effect for clients that connect after the change, but not for any current
client sessions, including the session where the variable setting was changed. To make the global system
variable setting permanent so that it applies across server restarts, you must set it in an option file. For
more information, see Section 13.7.4.1, “SET Syntax for Variable Assignment”.
There are conditions under which you cannot change the binary logging format at runtime or doing so
causes replication to fail. See Section 5.4.4.2, “Setting The Binary Log Format”.
Changing the global binlog_format value requires privileges sufficient to set global system variables.
Changing the session binlog_format value requires privileges sufficient to set restricted session system
variables. See Section 5.1.8.1, “System Variable Privileges”.
The statement-based and row-based replication formats have different issues and limitations. For a
comparison of their relative advantages and disadvantages, see Section 17.1.2.1, “Advantages and
Disadvantages of Statement-Based and Row-Based Replication”.
With statement-based replication, you may encounter issues with replicating stored routines or
triggers. You can avoid these issues by using row-based replication instead. For more information, see
Section 20.7, “Stored Program Binary Logging”.

#### 17.1.2.1 Advantages and Disadvantages of Statement-Based and Row-Based Replication

Each binary logging format has advantages and disadvantages. For most users, the mixed replication
format should provide the best combination of data integrity and performance. If, however, you want to
take advantage of the features specific to the statement-based or row-based replication format when
performing certain tasks, you can use the information in this section, which provides a summary of their
relative advantages and disadvantages, to determine which is best for your needs.
• Advantages of statement-based replication
• Disadvantages of statement-based replication
• Advantages of row-based replication
• Disadvantages of row-based replication
Advantages of statement-based replication

• Proven technology.
• Less data written to log files. When updates or deletes affect many rows, this results in much less
storage space required for log files. This also means that taking and restoring from backups can be
accomplished more quickly.
• Log files contain all statements that made any changes, so they can be used to audit the database.
Disadvantages of statement-based replication
• Statements that are unsafe for SBR.
Not all statements which modify data (such as INSERT DELETE, UPDATE, and REPLACE statements)
can be replicated using statement-based replication. Any nondeterministic behavior is difficult to
replicate when using statement-based replication. Examples of such DML (Data Modification Language)
statements include the following:
• A statement that depends on a loadable function or stored program that is nondeterministic, since the
value returned by such a function or stored program or depends on factors other than the parameters
supplied to it. (Row-based replication, however, simply replicates the value returned by the function or
stored program, so its effect on table rows and data is the same on both the source and replica.) See
Section 17.4.1.16, “Replication of Invoked Features”, for more information.
• DELETE and UPDATE statements that use a LIMIT clause without an ORDER BY are nondeterministic.
See Section 17.4.1.17, “Replication and LIMIT”.
• Statements using any of the following functions cannot be replicated properly using statement-based
replication:
• LOAD_FILE()
• UUID(), UUID_SHORT()
• USER()
• FOUND_ROWS()
• SYSDATE() (unless both the source and the replica are started with the --sysdate-is-now
option)
• GET_LOCK()
• IS_FREE_LOCK()
• IS_USED_LOCK()
• MASTER_POS_WAIT()
• RAND()
• RELEASE_LOCK()
• SLEEP()
• VERSION()
However, all other functions are replicated correctly using statement-based replication, including
NOW() and so forth.

For more information, see Section 17.4.1.15, “Replication and System Functions”.
Statements that cannot be replicated correctly using statement-based replication are logged with a
warning like the one shown here:
[Warning] Statement is not safe to log in statement format.
A similar warning is also issued to the client in such cases. The client can display it using SHOW
WARNINGS.
• INSERT ... SELECT requires a greater number of row-level locks than with row-based replication.
• UPDATE statements that require a table scan (because no index is used in the WHERE clause) must lock
a greater number of rows than with row-based replication.
• For InnoDB: An INSERT statement that uses AUTO_INCREMENT blocks other nonconflicting INSERT
statements.
• For complex statements, the statement must be evaluated and executed on the replica before the rows
are updated or inserted. With row-based replication, the replica only has to modify the affected rows, not
execute the full statement.
• If there is an error in evaluation on the replica, particularly when executing complex statements,
statement-based replication may slowly increase the margin of error across the affected rows over time.
See Section 17.4.1.27, “Replica Errors During Replication”.
• Stored functions execute with the same NOW() value as the calling statement. However, this is not true
of stored procedures.
• Deterministic loadable functions must be applied on the replicas.
• Table definitions must be (nearly) identical on source and replica. See Section 17.4.1.9, “Replication with
Differing Table Definitions on Source and Replica”, for more information.
Advantages of row-based replication
• All changes can be replicated. This is the safest form of replication.
Note
Statements that update the information in the mysql database, such as GRANT,
REVOKE and the manipulation of triggers, stored routines (including stored
procedures), and views, are all replicated to replicas using statement-based
replication.
For statements such as CREATE TABLE ... SELECT, a CREATE statement is
generated from the table definition and replicated using statement-based format,
while the row insertions are replicated using row-based format.
• The technology is the same as in most other database management systems; knowledge about other
systems transfers to MySQL.
• Fewer row locks are required on the source, which thus achieves higher concurrency, for the following
types of statements:
• INSERT ... SELECT
• INSERT statements with AUTO_INCREMENT

• UPDATE or DELETE statements with WHERE clauses that do not use keys or do not change most of the
examined rows.
• Fewer row locks are required on the replica for any INSERT, UPDATE, or DELETE statement.
Disadvantages of row-based replication
• RBR can generate more data that must be logged. To replicate a DML statement (such as an UPDATE or
DELETE statement), statement-based replication writes only the statement to the binary log. By contrast,
row-based replication writes each changed row to the binary log. If the statement changes many rows,
row-based replication may write significantly more data to the binary log; this is true even for statements
that are rolled back. This also means that taking and restoring from backup can require more time.
In addition, the binary log is locked for a longer time to write the data, which may cause concurrency
problems. Use binlog_row_image=minimal to reduce the disadvantage considerably.
• Deterministic loadable functions that generate large BLOB values take longer to replicate with row-based
replication than with statement-based replication. This is because the BLOB column value is logged,
rather than the statement generating the data.
• You cannot see on the replica what statements were received from the source and executed.
However, you can see what data was changed using mysqlbinlog with the options --base64-
output=DECODE-ROWS and --verbose.
Alternatively, use the binlog_rows_query_log_events variable added in MySQL 5.6.2, which if
enabled adds a Rows_query event with the statement to mysqlbinlog output when the -vv option is
used.
• For tables using the MyISAM storage engine, a stronger lock is required on the replica for INSERT
statements when applying them as row-based events to the binary log than when applying them as
statements. This means that concurrent inserts on MyISAM tables are not supported when using row-
based replication.

#### 17.1.2.2 Usage of Row-Based Logging and Replication

MySQL uses statement-based logging (SBL), row-based logging (RBL) or mixed-format logging. The type
of binary log used impacts the size and efficiency of logging. Therefore the choice between row-based
replication (RBR) or statement-based replication (SBR) depends on your application and environment. This
section describes known issues when using a row-based format log, and discusses some best practices
using it in replication.
For additional information, see Section 17.1.2, “Replication Formats”, and Section 17.1.2.1, “Advantages
and Disadvantages of Statement-Based and Row-Based Replication”.
For information about issues specific to NDB Cluster Replication (which depends on row-based
replication), see Section 18.7.3, “Known Issues in NDB Cluster Replication”.
• Row-based logging of temporary tables.
 As noted in Section 17.4.1.29, “Replication and
Temporary Tables”, temporary tables are not replicated when using row-based format. When using
mixed format logging, “safe” statements involving temporary tables are logged using statement-based
format. For more information, see Section 17.1.2.1, “Advantages and Disadvantages of Statement-
Based and Row-Based Replication”.
Temporary tables are not replicated when using row-based format because there is no need. In addition,
because temporary tables can be read only from the thread which created them, there is seldom if ever
any benefit obtained from replicating them, even when using statement-based format.

In MySQL 5.6, you can switch from statement-based to row-based binary logging mode even when
temporary tables have been created. However, while using the row-based format, the MySQL server
cannot determine the logging mode that was in effect when a given temporary table was created. For
this reason, the server in such cases logs a DROP TEMPORARY TABLE IF EXISTS statement for each
temporary table that still exists for a given client session when that session ends. While this means
that it is possible that an unnecessary DROP TEMPORARY TABLE statement might be logged in some
cases, the statement is harmless, and does not cause an error even if the table does not exist, due to
the presence of the IF EXISTS option.
Note
From MySQL 8.0, this behavior is changed because the MySQL server tracks
the logging mode that was in effect when each temporary table was created. The
DROP TEMPORARY TABLE IF EXISTS statement is therefore not necessarily
logged for each temporary table. From that release, when a given client session
ends, the server logs a DROP TEMPORARY TABLE IF EXISTS statement for
each temporary table that still exists and was created when statement-based
binary logging was in use. If row-based or mixed format binary logging was in
use when the table was created, the DROP TEMPORARY TABLE IF EXISTS
statement is not logged.
Nontransactional DML statements involving temporary tables are allowed when using
binlog_format=ROW, as long as any nontransactional tables affected by the statements are temporary
tables (Bug #14272672).
• RBL and synchronization of nontransactional tables.
 When many rows are affected, the set of
changes is split into several events; when the statement commits, all of these events are written to the
binary log. When executing on the replica, a table lock is taken on all tables involved, and then the rows
are applied in batch mode. (This may or may not be effective, depending on the engine used for the
replica's copy of the table.)
• Latency and binary log size.
 RBL writes changes for each row to the binary log and so its size can
increase quite rapidly. This can significantly increase the time required to make changes on the replica
that match those on the source. You should be aware of the potential for this delay in your applications.
• Reading the binary log.
 mysqlbinlog displays row-based events in the binary log using the
BINLOG statement (see Section 13.7.6.1, “BINLOG Statement”). This statement displays an event as
a base 64-encoded string, the meaning of which is not evident. When invoked with the --base64-
output=DECODE-ROWS and --verbose options, mysqlbinlog formats the contents of the binary log
to be human readable. When binary log events were written in row-based format and you want to read or
recover from a replication or database failure you can use this command to read contents of the binary
log. For more information, see Section 4.6.8.2, “mysqlbinlog Row Event Display”.
• Binary log execution errors and slave_exec_mode.
 If slave_exec_mode is IDEMPOTENT, a
failure to apply changes from RBL because the original row cannot be found does not trigger an error or
cause replication to fail. This means that it is possible that updates are not applied on the replica, so that
the source and replica are no longer synchronized. Latency issues and use of nontransactional tables
with RBR when slave_exec_mode is IDEMPOTENT can cause the source and replica to diverge even
further. For more information about slave_exec_mode, see Section 5.1.7, “Server System Variables”.
Note
slave_exec_mode=IDEMPOTENT is generally useful only for circular replication
or multi-source replication with NDB Cluster, for which IDEMPOTENT is the default
value.

For other scenarios, setting slave_exec_mode to STRICT is normally sufficient; this is the default
value.
Note
Formerly, the default value when using NDB Cluster was
slave_exec_mode=IDEMPOTENT, but this is no longer the case in MySQL NDB
Cluster 7.3 and later.
• Filtering based on server ID not supported.
 In MySQL 5.6, you can filter based on server ID by
using the IGNORE_SERVER_IDS option for the CHANGE MASTER TO statement. This option works with
statement-based and row-based logging formats. Another method to filter out changes on some replicas
is to use a WHERE clause that includes the relation @@server_id <> id_value clause with UPDATE
and DELETE statements. For example, WHERE @@server_id <> 1. However, this does not work
correctly with row-based logging. To use the server_id system variable for statement filtering, use
statement-based logging.
• Database-level replication options.
 The effects of the --replicate-do-db, --replicate-
ignore-db, and --replicate-rewrite-db options differ considerably depending on whether row-
based or statement-based logging is used. Therefore, it is recommended to avoid database-level options
and instead use table-level options such as --replicate-do-table and --replicate-ignore-
table. For more information about these options and the impact replication format has on how they
operate, see Section 17.1.4, “Replication and Binary Logging Options and Variables”.
• RBL, nontransactional tables, and stopped replicas.
 When using row-based logging, if the replica
server is stopped while a replication thread is updating a nontransactional table, the replica database
can reach an inconsistent state. For this reason, it is recommended that you use a transactional storage
engine such as InnoDB for all tables replicated using the row-based format. Use of STOP SLAVE or
STOP SLAVE SQL_THREAD prior to shutting down the replica MySQL server helps prevent issues from
occurring, and is always recommended regardless of the logging format or storage engine you use.

#### 17.1.2.3 Determination of Safe and Unsafe Statements in Binary Logging

The “safeness” of a statement in MySQL Replication, refers to whether the statement and its effects can be
replicated correctly using statement-based format. If this is true of the statement, we refer to the statement
as safe; otherwise, we refer to it as unsafe.
In general, a statement is safe if it deterministic, and unsafe if it is not. However, certain nondeterministic
functions are not considered unsafe (see Nondeterministic functions not considered unsafe, later in this
section). In addition, statements using results from floating-point math functions—which are hardware-
dependent—are always considered unsafe (see Section 17.4.1.12, “Replication and Floating-Point
Values”).
Handling of safe and unsafe statements.
 A statement is treated differently depending on whether the
statement is considered safe, and with respect to the binary logging format (that is, the current value of
binlog_format).
• When using row-based logging, no distinction is made in the treatment of safe and unsafe statements.
• When using mixed-format logging, statements flagged as unsafe are logged using the row-based format;
statements regarded as safe are logged using the statement-based format.
• When using statement-based logging, statements flagged as being unsafe generate a warning to this
effect. Safe statements are logged normally.

Each statement flagged as unsafe generates a warning. Formerly, if a large number of such statements
were executed on the source, this could lead to excessively large error log files. To prevent this, MySQL
provides a warning suppression mechanism (introduced in MySQL 5.6.7), which behaves as follows:
Whenever the 50 most recent ER_BINLOG_UNSAFE_STATEMENT warnings have been generated more
than 50 times in any 50-second period, warning suppression is enabled. When activated, this causes such
warnings not to be written to the error log; instead, for each 50 warnings of this type, a note The last
warning was repeated N times in last S seconds is written to the error log. This continues as
long as the 50 most recent such warnings were issued in 50 seconds or less; once the rate has decreased
below this threshold, the warnings are once again logged normally. Warning suppression has no effect on
how the safety of statements for statement-based logging is determined, nor on how warnings are sent to
the client. MySQL clients still receive one warning for each such statement.
For more information, see Section 17.1.2, “Replication Formats”.
Statements considered unsafe.
Statements with the following characteristics are considered unsafe:
• Statements containing system functions that may return a different value on replica.
These functions include FOUND_ROWS(), GET_LOCK(), IS_FREE_LOCK(), IS_USED_LOCK(),
LOAD_FILE(), MASTER_POS_WAIT(), PASSWORD(), RAND(), RELEASE_LOCK(), ROW_COUNT(),
SESSION_USER(), SLEEP(), SYSDATE(), SYSTEM_USER(), USER(), UUID(), and UUID_SHORT().
Nondeterministic functions not considered unsafe.
 Although these functions are not deterministic,
they are treated as safe for purposes of logging and replication: CONNECTION_ID(), CURDATE(),
CURRENT_DATE(), CURRENT_TIME(), CURRENT_TIMESTAMP(), CURTIME(),, LAST_INSERT_ID(),
LOCALTIME(), LOCALTIMESTAMP(), NOW(), UNIX_TIMESTAMP(), UTC_DATE(), UTC_TIME(), and
UTC_TIMESTAMP().
For more information, see Section 17.4.1.15, “Replication and System Functions”.
• References to system variables.
 Most system variables are not replicated correctly using the
statement-based format. See Section 17.4.1.35, “Replication and Variables”. For exceptions, see
Section 5.4.4.3, “Mixed Binary Logging Format”.
• Loadable Functions.
 Since we have no control over what a loadable function does, we must assume
that it is executing unsafe statements.
• Trigger or stored program updates a table having an AUTO_INCREMENT column.
 This is unsafe
because the order in which the rows are updated may differ on the source and the replica.
In addition, an INSERT into a table that has a composite primary key containing an AUTO_INCREMENT
column that is not the first column of this composite key is unsafe.
For more information, see Section 17.4.1.1, “Replication and AUTO_INCREMENT”.
• INSERT DELAYED statement.
 This statement is considered unsafe because the insertion of the
rows may interleave with concurrently executing statements.
• INSERT ... ON DUPLICATE KEY UPDATE statements on tables with multiple primary or unique
keys.
 When executed against a table that contains more than one primary or unique key, this
statement is considered unsafe, being sensitive to the order in which the storage engine checks
the keys, which is not deterministic, and on which the choice of rows updated by the MySQL Server
depends.
An INSERT ... ON DUPLICATE KEY UPDATE statement against a table having more than one
unique or primary key is marked as unsafe for statement-based replication beginning with MySQL 5.6.6.
(Bug #11765650, Bug #58637)

• Updates using LIMIT.
 The order in which rows are retrieved is not specified, and is therefore
considered unsafe. See Section 17.4.1.17, “Replication and LIMIT”.
• Accesses or references log tables.
 The contents of the system log table may differ between source
and replica.
• Nontransactional operations after transactional operations.
 Within a transaction, allowing any
nontransactional reads or writes to execute after any transactional reads or writes is considered unsafe.
For more information, see Section 17.4.1.32, “Replication and Transactions”.
• Accesses or references self-logging tables.
 All reads and writes to self-logging tables are
considered unsafe. Within a transaction, any statement following a read or write to self-logging tables is
also considered unsafe.
• LOAD DATA statements.
 LOAD DATA is treated as unsafe and when binlog_format=mixed the
statement is logged in row-based format. When binlog_format=statement LOAD DATA does not
generate a warning, unlike other unsafe statements.
For additional information, see Section 17.4.1, “Replication Features and Issues”.

### 17.1.3 Replication with Global Transaction Identifiers

This section explains transaction-based replication using global transaction identifiers (GTIDs), introduced
in MySQL 5.6.5. When using GTIDs, each transaction can be identified and tracked as it is committed on
the originating server and applied by any replicas; this means that it is not necessary when using GTIDs to
refer to log files or positions within those files when starting a new replica or failing over to a new source,
which greatly simplifies these tasks. Because GTID-based replication is completely transaction-based, it
is simple to determine whether sources and replicas are consistent; as long as all transactions committed
on a source are also committed on a replica, consistency between the two is guaranteed. You can use
either statement-based or row-based replication with GTIDs (see Section 17.1.2, “Replication Formats”);
however, for best results, we recommend that you use the row-based format.
This section discusses the following topics:
• How GTIDs are defined and created, and how they are represented in the MySQL Server (see
Section 17.1.3.1, “GTID Concepts”).
• A general procedure for setting up and starting GTID-based replication (see Section 17.1.3.2, “Setting
Up Replication Using GTIDs”).
• Suggested methods for provisioning new replication servers when using GTIDs (see Section 17.1.3.3,
“Using GTIDs for Failover and Scaleout”).
• Restrictions and limitations that you should be aware of when using GTID-based replication (see
Section 17.1.3.4, “Restrictions on Replication with GTIDs”).
• A procedure for disabling GTIDs, which you must do if you have enabled GTIDs and are downgrading to
a MySQL release that does not support GTIDs (see Section 17.1.3.5, “Disabling GTID Transactions”).
For information about MySQL Server options and variables relating to GTID-based replication, see
Section 17.1.4.5, “Global Transaction ID Options and Variables”. See also Section 12.18, “Functions Used
with Global Transaction IDs”, which describes SQL functions supported by MySQL 5.6 for use with GTIDs.

Note
GTIDs are not compatible or supported with the NDB storage engine used by NDB
Cluster. Enabling GTIDs in NDB Cluster is very likely to cause problems with NDB,
and to cause NDB Cluster Replication to fail as well.

#### 17.1.3.1 GTID Concepts

A global transaction identifier (GTID) is a unique identifier created and associated with each transaction
committed on the server of origin (source). This identifier is unique not only to the server on which it
originated, but is unique across all servers in a given replication setup. There is a 1-to-1 mapping between
all transactions and all GTIDs.
A GTID is represented as a pair of coordinates, separated by a colon character (:), as shown here:
GTID = source_id:transaction_id
The source_id identifies the originating server. Normally, the server's server_uuid is used for
this purpose. The transaction_id is a sequence number determined by the order in which the
transaction was committed on this server; for example, the first transaction to be committed has 1 as its
transaction_id, and the tenth transaction to be committed on the same originating server is assigned
a transaction_id of 10. It is not possible for a transaction to have 0 as a sequence number in a
GTID. For example, the twenty-third transaction to be committed originally on the server with the UUID
3E11FA47-71CA-11E1-9E33-C80AA9429562 has this GTID:
3E11FA47-71CA-11E1-9E33-C80AA9429562:23
This format is used to represent GTIDs in the output of statements such as SHOW SLAVE STATUS as
well as in the binary log. They can also be seen when viewing the log file with mysqlbinlog --base64-
output=DECODE-ROWS or in the output from SHOW BINLOG EVENTS.
As written in the output of statements such as SHOW MASTER STATUS or SHOW SLAVE STATUS, a
sequence of GTIDs originating from the same server may be collapsed into a single expression, as shown
here.
3E11FA47-71CA-11E1-9E33-C80AA9429562:1-5
The example just shown represents the first through fifth transactions originating on the MySQL Server
whose server_uuid is 3E11FA47-71CA-11E1-9E33-C80AA9429562.
In MySQL 5.6.6 and later, this format is also used to supply the argument required by the START SLAVE
options SQL_BEFORE_GTIDS and SQL_AFTER_GTIDS.
GTID Sets
A GTID set is a set of global transaction identifiers which is represented as shown here:
gtid_set:
    uuid_set [, uuid_set] ...
    | ''
uuid_set:
    uuid:interval[:interval]...
uuid:
    hhhhhhhh-hhhh-hhhh-hhhh-hhhhhhhhhhhh
h:
    [0-9|A-F]

interval:
    n[-n]
    (n >= 1)
GTID sets are used in the MySQL Server in several ways. For example, the values stored by the
gtid_executed and gtid_purged system variables are represented as GTID sets. In addition, the
functions GTID_SUBSET() and GTID_SUBTRACT() require GTID sets as input.
GTIDs are always preserved between source and replica. This means that you can always determine
the source for any transaction applied on any replica by examining its binary log. In addition, once a
transaction with a given GTID is committed on a given server, any subsequent transaction having the same
GTID is ignored by that server. Thus, a transaction committed on the source can be applied no more than
once on the replica, which helps to guarantee consistency.
When GTIDs are in use, the replica has no need for any nonlocal data, such as the name of a file on
the source and a position within that file. All necessary information for synchronizing with the source is
obtained directly from the replication data stream. From the perspective of the database administrator
or developer, GTIDs entirely take the place of the file-offset pairs previously required to determine
points for starting, stopping, or resuming the flow of data between source and replica. This means that,
when you are using GTIDs for replication, you do not need (or want) to include MASTER_LOG_FILE or
MASTER_LOG_POS options in the CHANGE MASTER TO statement used to direct a replica to replicate from
a given source; in place of these options, it is necessary only to enable the MASTER_AUTO_POSITION
option introduced in MySQL 5.6.5. For the exact steps needed to configure and start sources and replicas
using GTID-based replication, see Section 17.1.3.2, “Setting Up Replication Using GTIDs”.
The generation and lifecycle of a GTID consists of the following steps:
1. A transaction is executed and committed on the source.
This transaction is assigned a GTID using the source's UUID and the smallest nonzero transaction
sequence number not yet used on this server; the GTID is written to the source's binary log
(immediately preceding the transaction itself in the log).
2. After the binary log data is transmitted to the replica and stored in the replica's relay log (using
established mechanisms for this process—see Section 17.2, “Replication Implementation”, for details),
the replica reads the GTID and sets the value of its gtid_next system variable as this GTID. This tells
the replica that the next transaction must be logged using this GTID.
The replica sets gtid_next in a session context.
3. The replica checks to make sure that this GTID has not already been used to log a transaction in its
own binary log. If and only if this GTID has not been used, the replica then writes the GTID and applies
the transaction (and writes the transaction to its binary log). By reading and checking the transaction's
GTID first, before processing the transaction itself, the replica guarantees not only that no previous
transaction having this GTID has been applied on the replica, but also that no other session has
already read this GTID but has not yet committed the associated transaction. In other words, multiple
clients are not permitted to apply the same transaction concurrently.
4. Because gtid_next is not empty, the replica does not attempt to generate a GTID for this transaction
but instead writes the GTID stored in this variable, that is, the GTID obtained from the source,
immediately preceding the transaction in its binary log.

#### 17.1.3.2 Setting Up Replication Using GTIDs

This section describes a process for configuring and starting GTID-based replication in MySQL 5.6. This is
a “cold start” procedure that assumes either that you are starting the replication source server for the first

time, or that it is possible to stop it; for information about provisioning replicas using GTIDs from a running
source, see Section 17.1.3.3, “Using GTIDs for Failover and Scaleout”.
The key steps in this startup process for the simplest possible GTID replication topology, consisting of one
source and one replica, are as follows:
1. If replication is already running, synchronize both servers by making them read-only.
2. Stop both servers.
3. Restart both servers with GTIDs, binary logging, and replica update logging enabled, and with
statements that are unsafe for GTID-based replication disabled. In addition, the servers should be
started in read-only mode, and the replication SQL and I/O threads should be prevented from starting
on the replica.
The mysqld options necessary to start the servers as described are discussed in the example that
follows later in this section.
4. Instruct the replica to use the source as the replication data source and to use auto-positioning. The
SQL statements needed to accomplish this step are described in the example that follows later in this
section.
5. Take a new backup. Binary logs containing transactions without GTIDs cannot be used on servers
where GTIDs are enabled, so backups taken before this point cannot be used with your new
configuration.
6. Start the replica, then disable read-only mode again on both servers, so that they can accept updates.
In the following example, two servers are already running as source and replica, using MySQL's “classic”
file-based replication protocol.
Most of the steps that follow require the use of the MySQL root account or another MySQL user
account that has the SUPER privilege. mysqladmin shutdown requires either the SUPER privilege or the
SHUTDOWN privilege.
Step 1: Synchronize the servers.
 Make the servers read-only. To do this, enable the read_only
system variable by executing the following statement on both servers:
mysql> SET @@GLOBAL.read_only = ON;
Wait for all ongoing transactions to commit or roll back. Then, allow the replica to catch up with the source.
It is extremely important that you make sure the replica has processed all updates before continuing.
If you use binary logs for anything other than replication, for example to do point in time backup and
restore, wait until you do not need the old binary logs containing transactions without GTIDs. Ideally, wait
for the server to purge all binary logs, and wait for any existing backup to expire.
Important
It is important to understand that logs containing transactions without GTIDs cannot
be used on servers where GTIDs are enabled. Before proceeding, you must be
sure that transactions without GTIDs do not exist anywhere in the topology.
Step 2: Stop both servers.
 Stop each server using mysqladmin as shown here, where username is
the user name for a MySQL user having sufficient privileges to shut down the server:
$> mysqladmin -uusername -p shutdown
Then supply this user's password at the prompt.

Step 3: Restart both servers with GTIDs enabled.
 To enable binary logging with global transaction
identifiers, each server must be started with GTID mode, binary logging, replica update logging enabled,
and with statements that are unsafe for GTID-based replication disabled. In addition, you should prevent
unwanted or accidental updates from being performed on either server by starting both in read-only mode.
This means that both servers must be started with (at least) the options shown in the following invocation
of mysqld_safe:
$> mysqld_safe --gtid_mode=ON --log-bin --log-slave-updates --enforce-gtid-consistency &
In addition, you should start the replica with the --skip-slave-start option along with the other server
options specified in the example just shown.
Note
gtid_mode is not a boolean, but an enumeration. Use one of the values ON or OFF
only, when setting this option. Using a numeric value such as 0 or 1 can lead to
unexpected results.
For more information about the gtid_mode and enforce_gtid_consistency system variables, see
Section 17.1.4.5, “Global Transaction ID Options and Variables”.
Depending on your configuration, supply additional options to mysqld_safe or other mysqld startup
script.
Step 4: Direct the replica to use the source.
 Tell the replica to use the replication source server as
the data source, and to use GTID-based auto-positioning rather than file-based positioning. Execute a
CHANGE MASTER TO statement on the replica, using the MASTER_AUTO_POSITION option to tell the
replica that transactions are identified by GTIDs.
You may also need to supply appropriate values for the source's host name and port number as well as
the user name and password for a replication user account which can be used by the replica to connect
to the source; if these have already been set prior to Step 1 and no further changes need to be made, the
corresponding options can safely be omitted from the statement shown here.
mysql> CHANGE MASTER TO
     >     MASTER_HOST = host,
     >     MASTER_PORT = port,
     >     MASTER_USER = user,
     >     MASTER_PASSWORD = password,
     >     MASTER_AUTO_POSITION = 1;
Neither the MASTER_LOG_FILE option nor the MASTER_LOG_POS option may be used with
MASTER_AUTO_POSITION set equal to 1. Attempting to do so causes the CHANGE MASTER TO statement
to fail with an error.
Step 5: Take a new backup.
 Existing backups that were made before you enabled GTIDs can no
longer be used on these servers now that you have enabled GTIDs. Take a new backup at this point, so
that you are not left without a usable backup.
For instance, you can execute FLUSH LOGS on the server where you are taking backups. Then either
explicitly take a backup or wait for the next iteration of any periodic backup routine you may have set up.
Step 6: Start the replica and disable read-only mode.
 Start the replica like this:
mysql> START SLAVE;
Allow the source to begin accepting updates once again by running the following statement:
mysql> SET @@GLOBAL.read_only = OFF;

GTID-based replication should now be running, and you can begin (or resume) activity on the source as
before. Section 17.1.3.3, “Using GTIDs for Failover and Scaleout”, discusses creation of new replicas when
using GTIDs.

#### 17.1.3.3 Using GTIDs for Failover and Scaleout

There are a number of techniques when using MySQL Replication with Global Transaction Identifiers
(GTIDs) in MySQL 5.6.9 and later for provisioning a new replica which can then be used for scaleout, being
promoted to source as necessary for failover. In this section, we discuss the four techniques listed here:
• Simple replication
• Copying data and transactions to the replica
• Injecting empty transactions
• Excluding transactions with gtid_purged
Global transaction identifiers were added to MySQL Replication for the purpose of simplifying in general
management of the replication data flow and of failover activities in particular. Each identifier uniquely
identifies a set of binary log events that together make up a transaction. GTIDs play a key role in applying
changes to the database: the server automatically skips any transaction having an identifier which the
server recognizes as one that it has processed before. This behavior is critical for automatic replication
positioning and correct failover.
The mapping between identifiers and sets of events comprising a given transaction is captured in the
binary log. This poses some challenges when provisioning a new server with data from another existing
server. To reproduce the identifier set on the new server, it is necessary to copy the identifiers from the old
server to the new one, and to preserve the relationship between the identifiers and the actual events This
is neccessary for restoring a replica that is immediately available as a candidate to become a new source
on failover or switchover.
Simple replication.
 This is the easiest way to reproduce all identifiers and transactions on a new
server; you simply make the new server into the replica of a source that has the entire execution history,
and enable global transaction identifiers on both servers. See Section 17.1.3.2, “Setting Up Replication
Using GTIDs”, for more information.
Once replication is started, the new server copies the entire binary log from the source and thus obtains all
information about all GTIDs.
This method is simple and effective, but requires the replica to read the binary log from the source; it can
sometimes take a comparatively long time for the new replica to catch up with the source, so this method is
not suitable for fast failover or restoring from backup. This section explains how to avoid fetching all of the
execution history from the source by copying binary log files to the new server.
Copying data and transactions to the replica.
 Playing back the entire transaction history can be
time-consuming, and represents a major bottleneck when setting up a new replica. To eliminate this
requirement, a snapshot of the data set, the binary logs and the global transaction information the source
contains is imported to the replica. The binary log is played back, after which replication can be started,
allowing the replica to become current with any remaining transactions.
There are several variants of this method, the difference being in the manner in which data dumps and
transactions from binary logs are transferred to the replica, as outlined here:
Data Set
1. Use the mysql client to import a dump file created with mysqldump.
Use the --master-data option to include binary logging
information and --set-gtid-purged (available in MySQL 5.6.9

and later) to AUTO (the default) or ON, to include information about
executed transactions. You should have gtid_mode=ON while
importing the dump on the replica. (Bug #14832472)
2. Stop the replica, copy the contents of the source's data directory to
the replica's data directory, then restart the replica.
Transaction History
If gtid_mode is not ON, restart the server with GTID mode enabled.
1. Import the binary log using mysqlbinlog, with the --read-from-
remote-server and --read-from-remote-master options.
2. Copy the source's binary log files to the replica. You can make
copies from the replica using mysqlbinlog --read-from-
remote-server --raw. These can be read in to the replica in
either of the following ways:
• Update the replica's binlog.index file to point to the copied
log files. Then execute a CHANGE MASTER TO statement in the
mysql client to point to the first log file, and START SLAVE to
read them.
• Use mysqlbinlog > file (without the --raw option) to export
the binary log files to SQL files that can be processed by the
mysql client.
See also Section 4.6.8.3, “Using mysqlbinlog to Back Up Binary Log Files”.
This method has the advantage that a new server is available almost immediately; only those transactions
that were committed while the snapshot or dump file was being replayed still need to be obtained from the
existing source. This means that the replica's availability is not instantanteous, but only a relatively short
amount of time should be required for the replica to catch up with these few remaining transactions.
Copying over binary logs to the target server in advance is usually faster than reading the entire
transaction execution history from the source in real time. However, it may not always be feasible to move
these files to the target when required, due to size or other considerations. The two remaining methods
for provisioning a new replica discussed in this section use other means to transfer information about
transactions to the new replica.
Injecting empty transactions.
 The source's global gtid_executed variable contains the set of all
transactions executed on the source. Rather than copy the binary logs when taking a snapshot to provision
a new server, you can instead note the content of gtid_executed on the server from which the snapshot
was taken. Before adding the new server to the replication chain, simply commit an empty transaction on
the new server for each transaction identifier contained in the source's gtid_executed, like this:
SET GTID_NEXT='aaa-bbb-ccc-ddd:N';
BEGIN;
COMMIT;
SET GTID_NEXT='AUTOMATIC';
Once all transaction identifiers have been reinstated in this way using empty transactions, you must flush
and purge the replica's binary logs, as shown here, where N is the nonzero suffix of the current binary log
file name:
FLUSH LOGS;
PURGE BINARY LOGS TO 'source-bin.00000N';

You should do this to prevent this server from flooding the replication stream with false transactions in the
event that it is later promoted to source. (The FLUSH LOGS statement forces the creation of a new binary
log file; PURGE BINARY LOGS purges the empty transactions, but retains their identifiers.)
This method creates a server that is essentially a snapshot, but in time is able to become a source as its
binary log history converges with that of the replication stream (that is, as it catches up with the source or
sources). This outcome is similar in effect to that obtained using the remaining provisioning method, which
we discuss in the next few paragraphs.
Excluding transactions with gtid_purged.
 The source's global gtid_purged variable contains the
set of all transactions that have been purged from the source's binary log. As with the method discussed
previously (see Injecting empty transactions), you can record the value of gtid_executed on the server
from which the snapshot was taken (in place of copying the binary logs to the new server). Unlike the
previous method, there is no need to commit empty transactions (or to issue PURGE BINARY LOGS);
instead, you can set gtid_purged on the replica directly, based on the value of gtid_executed on the
server from which the backup or snapshot was taken.
Note
Prior to MySQL 5.6.9, gtid_purged was not settable. (Bug #14797808)
As with the method using empty transactions, this method creates a server that is functionally a snapshot,
but in time is able to become a source as its binary log history converges with that of the replication source
server or group.

#### 17.1.3.4 Restrictions on Replication with GTIDs

Because GTID-based replication is dependent on transactions, some features otherwise available in
MySQL are not supported when using it. This section provides information about restrictions on and
limitations of replication with GTIDs.
Updates involving nontransactional storage engines.
 When using GTIDs, updates to tables using
nontransactional storage engines such as MyISAM cannot be made in the same statement or transaction
as updates to tables using transactional storage engines such as InnoDB.
This restriction is due to the fact that updates to tables that use a nontransactional storage engine mixed
with updates to tables that use a transactional storage engine within the same transaction can result in
multiple GTIDs being assigned to the same transaction.
Such problems can also occur when the source and the replica use different storage engines for their
respective versions of the same table, where one storage engine is transactional and the other is not.
In any of the cases just mentioned, the one-to-one correspondence between transactions and GTIDs is
broken, with the result that GTID-based replication cannot function correctly.
CREATE TABLE ... SELECT statements.
 CREATE TABLE ... SELECT is not safe for statement-
based replication. When using row-based replication, this statement is actually logged as two separate
events—one for the creation of the table, and another for the insertion of rows from the source table into
the new table just created. When this statement is executed within a transaction, it is possible in some
cases for these two events to receive the same transaction identifier, which means that the transaction
containing the inserts is skipped by the replica. Therefore, CREATE TABLE ... SELECT is not supported
when using GTID-based replication.
Temporary tables.
 CREATE TEMPORARY TABLE and DROP TEMPORARY TABLE statements are
not supported inside transactions when using GTIDs (that is, when the server was started with the --
enforce-gtid-consistency option). It is possible to use these statements with GTIDs enabled, but
only outside of any transaction, and only with autocommit=1.

Preventing execution of unsupported statements.
 In order to prevent execution of statements
that would cause GTID-based replication to fail, all servers must be started with the --enforce-gtid-
consistency option when enabling GTIDs. This causes statements of any of the types discussed
previously in this section to fail with an error.
For information about other required startup options when enabling GTIDs, see Section 17.1.3.2, “Setting
Up Replication Using GTIDs”.
sql_slave_skip_counter is not supported when using GTIDs. If you need to skip transactions, use
the value of the source's gtid_executed variable instead; see Injecting empty transactions, for more
information.
GTID mode and mysqldump.
 In MySQL 5.6.9 and later, it is possible to import a dump made using
mysqldump into a MySQL Server running with GTID mode enabled, provided that there are no GTIDs in
the target server's binary log.
Prior to MySQL 5.6.9, mysqldump did not record global transaction IDs, and it was necessary to use the
binary log and mysqlbinlog to restore GTIDs. (Bug #14797808, Bug #14832472)
GTID mode and mysql_upgrade.
 Prior to MySQL 5.6.7, mysql_upgrade could not connect to a
MySQL Server that was running with global transaction identifiers (GTIDs) enabled (gtid_mode=ON)
unless mysql_upgrade was run with --write-binlog=OFF. Otherwise, mysqld had to be restarted
with gtid_mode=OFF before running mysql_upgrade, then restarted with gtid_mode=ON afterwards.
In MySQL 5.6.7 and later, where mysql_upgrade runs with --write-binlog=OFF by default. (Bug
#13833710). Do not enable this option when the server is running with (gtid_mode=ON).

#### 17.1.3.5 Disabling GTID Transactions

If you have enabled GTIDs in MySQL 5.6 and want to downgrade to a MySQL release that does not
support GTIDs, you must carry out this procedure to disable GTIDs before downgrading. In MySQL 5.6,
you must take the servers offline in order to disable GTIDs.
1. On each replica, disable auto-positioning by running the following statements:
STOP SLAVE;
CHANGE MASTER TO MASTER_AUTO_POSITION = 0, MASTER_LOG_FILE = file, \
MASTER_LOG_POS = position;
START SLAVE;

2. On each server, stop updates by running the following statement:
SET @@GLOBAL.READ_ONLY = ON;
3. Wait for all ongoing transactions to commit or roll back. Then, wait for a safe period of time, depending
on your deployment, for all transactions that currently exist in any binary log to replicate to all replicas. It
is extremely important that you make sure all replicas have processed all updates before continuing.
If you use binary logs for anything other than replication, for example to do point in time backup and
restore, wait until you do not need the old binary logs containing GTID transactions. Ideally, wait for the
server to purge all binary logs, and wait for any existing backup to expire.
Important
It is important to understand that logs containing GTID transactions cannot be
used on servers where GTIDs are disabled. Before proceeding, you must be
sure that GTID transactions do not exist anywhere in the topology.

4. Stop each server using mysqladmin as shown here, where username is the user name for a MySQL
user having sufficient privileges to shut down the server:
$> mysqladmin -uusername -p shutdown
Then supply this user's password at the prompt.
5. On each server, set gtid_mode=OFF and enforce_gtid_consistency=OFF in my.cnf.
6. Restart each server in read-only mode, using mysqld_safe or another mysqld startup script, and
specifying the option --read_only=ON on the command line. Starting the servers in read-only mode
prevents unwanted or accidental updates from being performed on any server.
7. Take a new backup at this point, so that you are not left without a usable backup. Existing backups
that were made before you disabled GTIDs can no longer be used on these servers now that you
have disabled GTIDs. For instance, you can execute FLUSH LOGS on the server where you are taking
backups. Then either explicitly take a backup or wait for the next iteration of any periodic backup
routine you may have set up.
8. On each server, re-enable updates by running the following statement:
SET @@GLOBAL.READ_ONLY = OFF;
If you want to downgrade to an earlier version of MySQL, you can do so now, using the normal downgrade
procedure.

### 17.1.4 Replication and Binary Logging Options and Variables

The following sections contain information about mysqld options and server variables that are used in
replication and for controlling the binary log. Options and variables for use on replication source servers
and replicas are covered separately, as are options and variables relating to binary logging. A set of quick-
reference tables providing basic information about these options and variables is also included.
Of particular importance is the server_id system variable.
Command-Line Format
--server-id=#
System Variable
server_id
Scope
Global
Dynamic
Yes
Type
Integer
Default Value
0
Minimum Value
0
Maximum Value
4294967295
This variable specifies the server ID.
On a replication source server and each replica, you must specify server_id to establish a unique
replication ID in the range from 1 to 232 − 1. “Unique”, means that each ID must be different from
every other ID in use by any other replication source server or replica. For additional information, see
Section 17.1.4.2, “Replication Source Options and Variables”, and Section 17.1.4.3, “Replica Server
Options and Variables”.
If you do not specify server_id, the default server ID is 0. If the server ID is set to 0, binary logging takes
place, but a source with a server ID of 0 refuses any connections from replicas, and a replica with a server
ID of 0 refuses to connect to a source. Note that although you can change the server ID dynamically to a

nonzero value, doing so does not enable replication to start immediately. You must change the server ID
and then restart the server to initialize the replica.
In MySQL 5.6, whether the server ID is set to 0 explicitly or the default is allowed to be used, the server
sets the server_id system variable to 1; this is a known issue that is fixed in MySQL 5.7.
For more information, see Section 17.1.1.2, “Setting the Replica Configuration”.
server_uuid
Beginning with MySQL 5.6, the server generates a true UUID in addition to the server_id value supplied
by the user. This is available as the global, read-only server_uuid system variable.
System Variable
server_uuid
Scope
Global
Dynamic
No
Type
String
When starting, the MySQL server automatically obtains a UUID as follows:
1.  Attempt to read and use the UUID written in the file data_dir/auto.cnf (where data_dir is the
server's data directory).
2. If data_dir/auto.cnf is not found, generate a new UUID and save it to this file, creating the file if
necessary.
The auto.cnf file has a format similar to that used for my.cnf or my.ini files. In MySQL 5.6, auto.cnf
has only a single [auto] section containing a single server_uuid setting and value; the file's contents
appear similar to what is shown here:
[auto]
server_uuid=8a94f357-aab4-11df-86ab-c80aa9429562
Important
The auto.cnf file is automatically generated; do not attempt to write or modify this
file.
Also beginning with MySQL 5.6, when using MySQL replication, sources and replicas know one another's
UUIDs. The value of a replica's UUID can be seen in the output of SHOW SLAVE HOSTS. Once START
SLAVE has been executed (but not before), the value of the source's UUID is available on the replica in the
output of SHOW SLAVE STATUS.
Note
Issuing a STOP SLAVE or RESET SLAVE statement does not reset the source's
UUID as used on the replica.
A server's server_uuid is also used in GTIDs for transactions originating on that server. For more
information, see Section 17.1.3, “Replication with Global Transaction Identifiers”.
When starting, the replication I/O thread generates an error and aborts if its source's UUID is equal to its
own unless the --replicate-same-server-id option has been set. In addition, the replication I/O
thread generates a warning if either of the following is true:
• No source having the expected server_uuid exists.
• The source's server_uuid has changed, although no CHANGE MASTER TO statement has ever been
executed.

Note
The addition of the server_uuid system variable in MySQL 5.6 does not change
the requirement for setting a unique server_id value for each MySQL server
as part of preparing and running MySQL replication, as described earlier in this
section.

#### 17.1.4.1 Replication and Binary Logging Option and Variable Reference

The following two sections provide basic information about the MySQL command-line options and system
variables applicable to replication and the binary log.
Replication Options and Variables
The command-line options and system variables in the following list relate to replication source servers and
replicas. Section 17.1.4.2, “Replication Source Options and Variables” provides more detailed information
about options and variables relating to replication source servers. For more information about options and
variables relating to replicas, see Section 17.1.4.3, “Replica Server Options and Variables”.
• abort-slave-event-count: Option used by mysql-test for debugging and testing of replication.
• auto_increment_increment: AUTO_INCREMENT columns are incremented by this value.
• auto_increment_offset: Offset added to AUTO_INCREMENT columns.
• Com_change_master: Count of CHANGE REPLICATION SOURCE TO and CHANGE MASTER TO
statements.
• Com_show_master_status: Count of SHOW MASTER STATUS statements.
• Com_show_slave_hosts: Count of SHOW REPLICAS and SHOW SLAVE HOSTS statements.
• Com_show_slave_status: Count of SHOW REPLICA STATUS and SHOW SLAVE STATUS
statements.
• Com_slave_start: Count of START REPLICA and START SLAVE statements.
• Com_slave_stop: Count of STOP REPLICA and STOP SLAVE statements.
• disconnect-slave-event-count: Option used by mysql-test for debugging and testing of
replication.
• enforce_gtid_consistency: Prevents execution of statements that cannot be logged in
transactionally safe manner.
• expire_logs_days: Purge binary logs after this many days.
• gtid_executed: Global: All GTIDs in binary log (global) or current transaction (session). Read-only.
• gtid_mode: Controls whether GTID based logging is enabled and what type of transactions logs can
contain.
• gtid_next: Specifies GTID for next statement to execute; see documentation for details.
• gtid_owned: Set of GTIDs owned by this client (session), or by all clients, together with thread ID of
owner (global). Read-only.
• gtid_purged: Set of all GTIDs that have been purged from binary log.
• init_slave: Statements that are executed when replica connects to source.

• log_bin_trust_function_creators: If equal to 0 (default), then when --log-bin is used, stored
function creation is allowed only to users having SUPER privilege and only if function created does not
break binary logging.
• master-info-file: Location and name of file that remembers source and where I/O replication thread
is in source's binary log.
• master-retry-count: Number of tries replica makes to connect to source before giving up.
• master_info_repository: Whether to write connection metadata repository, containing source
information and replication I/O thread location in source's binary log, to file or table.
• max_relay_log_size: If nonzero, relay log is rotated automatically when its size exceeds this value. If
zero, size at which rotation occurs is determined by value of max_binlog_size.
• relay_log: Location and base name to use for relay logs.
• relay_log_basename: Complete path to relay log, including file name.
• relay_log_index: Location and name to use for file that keeps list of last relay logs.
• relay_log_info_file: File name for applier metadata repository in which replica records information
about relay logs.
• relay_log_info_repository: Whether to write location of replication SQL thread in relay logs to file
or table.
• relay_log_purge: Determines whether relay logs are purged.
• relay_log_recovery: Whether automatic recovery of relay log files from source at startup is enabled;
must be enabled for crash-safe replica.
• relay_log_space_limit: Maximum space to use for all relay logs.
• replicate-do-db: Tells replication SQL thread to restrict replication to specified database.
• replicate-do-table: Tells replication SQL thread to restrict replication to specified table.
• replicate-ignore-db: Tells replication SQL thread not to replicate to specified database.
• replicate-ignore-table: Tells replication SQL thread not to replicate to specified table.
• replicate-rewrite-db: Updates to database with different name from original.
• replicate-same-server-id: In replication, if enabled, do not skip events having our server id.
• replicate-wild-do-table: Tells replication SQL thread to restrict replication to tables that match
specified wildcard pattern.
• replicate-wild-ignore-table: Tells replication SQL thread not to replicate to tables that match
given wildcard pattern.
• report_host: Host name or IP of replica to be reported to source during replica registration.
• report_password: Arbitrary password which replica server should report to source; not same as
password for replication user account.
• report_port: Port for connecting to replica reported to source during replica registration.
• report_user: Arbitrary user name which replica server should report to source; not same as name
used for replication user account.

• Rpl_semi_sync_master_clients: Number of semisynchronous replicas.
• rpl_semi_sync_master_enabled: Whether semisynchronous replication is enabled on source.
• Rpl_semi_sync_master_net_avg_wait_time: Average time source has waited for replies from
replica.
• Rpl_semi_sync_master_net_wait_time: Total time source has waited for replies from replica.
• Rpl_semi_sync_master_net_waits: Total number of times source waited for replies from replica.
• Rpl_semi_sync_master_no_times: Number of times source turned off semisynchronous replication.
• Rpl_semi_sync_master_no_tx: Number of commits not acknowledged successfully.
• Rpl_semi_sync_master_status: Whether semisynchronous replication is operational on source.
• Rpl_semi_sync_master_timefunc_failures: Number of times source failed when calling time
functions.
• rpl_semi_sync_master_timeout: Number of milliseconds to wait for replica acknowledgment.
• rpl_semi_sync_master_trace_level: Semisynchronous replication debug trace level on source.
• Rpl_semi_sync_master_tx_avg_wait_time: Average time source waited for each transaction.
• Rpl_semi_sync_master_tx_wait_time: Total time source waited for transactions.
• Rpl_semi_sync_master_tx_waits: Total number of times source waited for transactions.
• rpl_semi_sync_master_wait_no_slave: Whether source waits for timeout even with no replicas.
• Rpl_semi_sync_master_wait_pos_backtraverse: Total number of times source has waited for
event with binary coordinates lower than events waited for previously.
• Rpl_semi_sync_master_wait_sessions: Number of sessions currently waiting for replica replies.
• Rpl_semi_sync_master_yes_tx: Number of commits acknowledged successfully.
• rpl_semi_sync_slave_enabled: Whether semisynchronous replication is enabled on replica.
• Rpl_semi_sync_slave_status: Whether semisynchronous replication is operational on replica.
• rpl_semi_sync_slave_trace_level: Semisynchronous replication debug trace level on replica.
• rpl_stop_slave_timeout: Number of seconds that STOP REPLICA or STOP SLAVE waits before
timing out.
• server_uuid: Server's globally unique ID, automatically (re)generated at server start.
• show-slave-auth-info: Show user name and password in SHOW REPLICAS and SHOW SLAVE
HOSTS on this source.
• simplified_binlog_gtid_recovery: Renamed to binlog_gtid_simple_recovery.
• skip-slave-start: If set, replication is not autostarted when replica server starts.
• slave-skip-errors: Tells replication thread to continue replication when query returns error from
provided list.
• slave_checkpoint_group: Maximum number of transactions processed by multithreaded replica
before checkpoint operation is called to update progress status. Not supported by NDB Cluster.

• slave_checkpoint_period: Update progress status of multithreaded replica and flush relay log info
to disk after this number of milliseconds. Not supported by NDB Cluster.
• slave_compressed_protocol: Use compression of source/replica protocol.
• slave_exec_mode: Allows for switching replication thread between IDEMPOTENT mode (key and
some other errors suppressed) and STRICT mode; STRICT mode is default, except for NDB Cluster,
where IDEMPOTENT is always used.
• Slave_heartbeat_period: Replica's replication heartbeat interval, in seconds.
• Slave_last_heartbeat: Shows when latest heartbeat signal was received, in TIMESTAMP format.
• slave_load_tmpdir: Location where replica should put its temporary files when replicating LOAD
DATA statements.
• slave_max_allowed_packet: Maximum size, in bytes, of packet that can be sent from replication
source server to replica; overrides max_allowed_packet.
• slave_net_timeout: Number of seconds to wait for more data from source/replica connection before
aborting read.
• Slave_open_temp_tables: Number of temporary tables that replication SQL thread currently has
open.
• slave_parallel_workers: Number of applier threads for executing replication transactions in
parallel; 0 or 1 disables replica multithreading. NDB Cluster: see documentation.
• slave_pending_jobs_size_max: Maximum size of replica worker queues holding events not yet
applied.
• Slave_received_heartbeats: Number of heartbeats received by replica since previous reset.
• Slave_retried_transactions: Total number of times since startup that replication SQL thread has
retried transactions.
• Slave_rows_last_search_algorithm_used: Search algorithm most recently used by this replica
to locate rows for row-based replication (index, table, or hash scan).
• slave_rows_search_algorithms: Determines search algorithms used for replica update batching.
Any 2 or 3 from this list: INDEX_SEARCH, TABLE_SCAN, HASH_SCAN.
• Slave_running: State of this server as replica (replication I/O thread status).
• slave_transaction_retries: Number of times replication SQL thread retries transaction in case it
failed with deadlock or elapsed lock wait timeout, before giving up and stopping.
• slave_type_conversions: Controls type conversion mode on replica. Value is list of zero or
more elements from this list: ALL_LOSSY, ALL_NON_LOSSY. Set to empty string to disallow type
conversions between source and replica.
• sql_log_bin: Controls binary logging for current session.
• sql_slave_skip_counter: Number of events from source that replica should skip. Not compatible
with GTID replication.
• sync_master_info: Synchronize source information after every #th event.
• sync_relay_log: Synchronize relay log to disk after every #th event.
• sync_relay_log_info: Synchronize relay.info file to disk after every #th event.

For a listing of all command-line options, system variables, and status variables used with mysqld, see
Section 5.1.3, “Server Option, System Variable, and Status Variable Reference”.
Binary Logging Options and Variables
The command-line options and system variables in the following list relate to the binary log.
Section 17.1.4.4, “Binary Log Options and Variables”, provides more detailed information about options
and variables relating to binary logging. For additional general information about the binary log, see
Section 5.4.4, “The Binary Log”.
• binlog-checksum: Enable/disable binary log checksums.
• binlog-do-db: Limits binary logging to specific databases.
• binlog-ignore-db: Tells source that updates to given database should not be written to binary log.
• binlog-row-event-max-size: Binary log max event size.
• Binlog_cache_disk_use: Number of transactions which used temporary file instead of binary log
cache.
• binlog_cache_size: Size of cache to hold SQL statements for binary log during transaction.
• Binlog_cache_use: Number of transactions that used temporary binary log cache.
• binlog_checksum: Enable/disable binary log checksums.
• binlog_direct_non_transactional_updates: Causes updates using statement format to
nontransactional engines to be written directly to binary log. See documentation before using.
• binlog_error_action: Controls what happens when server cannot write to binary log.
• binlog_format: Specifies format of binary log.
• binlog_gtid_simple_recovery: Controls how binary logs are iterated during GTID recovery.
• binlog_max_flush_queue_time: How long to read transactions before flushing to binary log.
• binlog_order_commits: Whether to commit in same order as writes to binary log.
• binlog_row_image: Use full or minimal images when logging row changes.
• binlog_rows_query_log_events: When enabled, enables logging of rows query log events when
using row-based logging. Disabled by default. Do not enable when producing logs for pre-5.6 replicas/
readers.
• Binlog_stmt_cache_disk_use: Number of nontransactional statements that used temporary file
instead of binary log statement cache.
• binlog_stmt_cache_size: Size of cache to hold nontransactional statements for binary log during
transaction.
• Binlog_stmt_cache_use: Number of statements that used temporary binary log statement cache.
• binlogging_impossible_mode: Deprecated and later removed. Use binlog_error_action instead.
• Com_show_binlog_events: Count of SHOW BINLOG EVENTS statements.
• Com_show_binlogs: Count of SHOW BINLOGS statements.
• log-bin: Base name for binary log files.

• log-bin-index: Name of binary log index file.
• log_bin: Whether binary log is enabled.
• log_bin_basename: Path and base name for binary log files.
• log_bin_use_v1_row_events: Whether server is using version 1 binary log row events.
• log_slave_updates: Whether replica should log updates performed by its replication SQL thread to
its own binary log.
• master_verify_checksum: Cause source to examine checksums when reading from binary log.
• max-binlog-dump-events: Option used by mysql-test for debugging and testing of replication.
• max_binlog_cache_size: Can be used to restrict total size used to cache multi-statement
transaction.
• max_binlog_size: Binary log is rotated automatically when size exceeds this value.
• max_binlog_stmt_cache_size: Can be used to restrict total size used to cache all nontransactional
statements during transaction.
• slave-sql-verify-checksum: Cause replica to examine checksums when reading from relay log.
• slave_sql_verify_checksum: Cause replica to examine checksums when reading from relay log.
• sporadic-binlog-dump-fail: Option used by mysql-test for debugging and testing of replication.
• sync_binlog: Synchronously flush binary log to disk after every #th event.
For a listing of all command-line options, system and status variables used with mysqld, see
Section 5.1.3, “Server Option, System Variable, and Status Variable Reference”.

#### 17.1.4.2 Replication Source Options and Variables

This section describes the server options and system variables that you can use on replication source
servers. You can specify the options either on the command line or in an option file. You can specify
system variable values using SET.
On the source and each replica, you must set the server_id system variable to establish a unique
replication ID. For each server, you should pick a unique positive integer in the range from 1 to 232 − 1,
and each ID must be different from every other ID in use by any other replication source server or replica.
Example: server-id=3.
For options used on the source for controlling binary logging, see Section 17.1.4.4, “Binary Log Options
and Variables”.
Startup Options for Replication Source Servers
The following list describes startup options for controlling replication source servers. Replication-related
system variables are discussed later in this section.
• --show-slave-auth-info
Command-Line Format
--show-slave-auth-info[={OFF|ON}]
Type
Boolean
Default Value
OFF

Display replica user names and passwords in the output of SHOW SLAVE HOSTS on the replication
source server for replicas started with the --report-user and --report-password options.
System Variables Used on Replication Sources
The following system variables are used to control replication source servers:
• auto_increment_increment
Command-Line Format
--auto-increment-increment=#
System Variable
auto_increment_increment
Scope
Global, Session
Dynamic
Yes
Type
Integer
Default Value
1
Minimum Value
1
Maximum Value
65535
auto_increment_increment and auto_increment_offset are intended for use with source-
to-source replication, and can be used to control the operation of AUTO_INCREMENT columns. Both
variables have global and session values, and each can assume an integer value between 1 and
65,535 inclusive. Setting the value of either of these two variables to 0 causes its value to be set
to 1 instead. Attempting to set the value of either of these two variables to an integer greater than
65,535 or less than 0 causes its value to be set to 65,535 instead. Attempting to set the value of
auto_increment_increment or auto_increment_offset to a noninteger value produces an
error, and the actual value of the variable remains unchanged.
Note
auto_increment_increment is also supported for use with NDB tables.
These two variables affect AUTO_INCREMENT column behavior as follows:
• auto_increment_increment controls the interval between successive column values. For
example:
mysql> SHOW VARIABLES LIKE 'auto_inc%';
+--------------------------+-------+
| Variable_name            | Value |
+--------------------------+-------+
| auto_increment_increment | 1     |
| auto_increment_offset    | 1     |
+--------------------------+-------+
2 rows in set (0.00 sec)
mysql> CREATE TABLE autoinc1
    -> (col INT NOT NULL AUTO_INCREMENT PRIMARY KEY);
  Query OK, 0 rows affected (0.04 sec)
mysql> SET @@auto_increment_increment=10;
Query OK, 0 rows affected (0.00 sec)
mysql> SHOW VARIABLES LIKE 'auto_inc%';
+--------------------------+-------+
| Variable_name            | Value |

+--------------------------+-------+
| auto_increment_increment | 10    |
| auto_increment_offset    | 1     |
+--------------------------+-------+
2 rows in set (0.01 sec)
mysql> INSERT INTO autoinc1 VALUES (NULL), (NULL), (NULL), (NULL);
Query OK, 4 rows affected (0.00 sec)
Records: 4  Duplicates: 0  Warnings: 0
mysql> SELECT col FROM autoinc1;
+-----+
| col |
+-----+
|   1 |
|  11 |
|  21 |
|  31 |
+-----+
4 rows in set (0.00 sec)
• auto_increment_offset determines the starting point for the AUTO_INCREMENT column value.
Consider the following, assuming that these statements are executed during the same session as the
example given in the description for auto_increment_increment:
mysql> SET @@auto_increment_offset=5;
Query OK, 0 rows affected (0.00 sec)
mysql> SHOW VARIABLES LIKE 'auto_inc%';
+--------------------------+-------+
| Variable_name            | Value |
+--------------------------+-------+
| auto_increment_increment | 10    |
| auto_increment_offset    | 5     |
+--------------------------+-------+
2 rows in set (0.00 sec)
mysql> CREATE TABLE autoinc2
    -> (col INT NOT NULL AUTO_INCREMENT PRIMARY KEY);
Query OK, 0 rows affected (0.06 sec)
mysql> INSERT INTO autoinc2 VALUES (NULL), (NULL), (NULL), (NULL);
Query OK, 4 rows affected (0.00 sec)
Records: 4  Duplicates: 0  Warnings: 0
mysql> SELECT col FROM autoinc2;
+-----+
| col |
+-----+
|   5 |
|  15 |
|  25 |
|  35 |
+-----+
4 rows in set (0.02 sec)
When the value of auto_increment_offset is greater than that of
auto_increment_increment, the value of auto_increment_offset is ignored.
If either of these variables is changed, and then new rows inserted into a table containing
an AUTO_INCREMENT column, the results may seem counterintuitive because the series of
AUTO_INCREMENT values is calculated without regard to any values already present in the column, and

the next value inserted is the least value in the series that is greater than the maximum existing value in
the AUTO_INCREMENT column. The series is calculated like this:
auto_increment_offset + N × auto_increment_increment
where N is a positive integer value in the series [1, 2, 3, ...]. For example:
mysql> SHOW VARIABLES LIKE 'auto_inc%';
+--------------------------+-------+
| Variable_name            | Value |
+--------------------------+-------+
| auto_increment_increment | 10    |
| auto_increment_offset    | 5     |
+--------------------------+-------+
2 rows in set (0.00 sec)
mysql> SELECT col FROM autoinc1;
+-----+
| col |
+-----+
|   1 |
|  11 |
|  21 |
|  31 |
+-----+
4 rows in set (0.00 sec)
mysql> INSERT INTO autoinc1 VALUES (NULL), (NULL), (NULL), (NULL);
Query OK, 4 rows affected (0.00 sec)
Records: 4  Duplicates: 0  Warnings: 0
mysql> SELECT col FROM autoinc1;
+-----+
| col |
+-----+
|   1 |
|  11 |
|  21 |
|  31 |
|  35 |
|  45 |
|  55 |
|  65 |
+-----+
8 rows in set (0.00 sec)
The values shown for auto_increment_increment and auto_increment_offset generate the
series 5 + N × 10, that is, [5, 15, 25, 35, 45, ...]. The highest value present in the col column prior to the
INSERT is 31, and the next available value in the AUTO_INCREMENT series is 35, so the inserted values
for col begin at that point and the results are as shown for the SELECT query.
It is not possible to restrict the effects of these two variables to a single table; these variables control the
behavior of all AUTO_INCREMENT columns in all tables on the MySQL server. If the global value of either
variable is set, its effects persist until the global value is changed or overridden by setting the session
value, or until mysqld is restarted. If the local value is set, the new value affects AUTO_INCREMENT
columns for all tables into which new rows are inserted by the current user for the duration of the
session, unless the values are changed during that session.
The default value of auto_increment_increment is 1. See Section 17.4.1.1, “Replication and
AUTO_INCREMENT”.

• auto_increment_offset
Command-Line Format
--auto-increment-offset=#
System Variable
auto_increment_offset
Scope
Global, Session
Dynamic
Yes
Type
Integer
Default Value
1
Minimum Value
1
Maximum Value
65535
This variable has a default value of 1. For more information, see the description for
auto_increment_increment.
Note
auto_increment_offset is also supported for use with NDB tables.
• rpl_semi_sync_master_enabled
Command-Line Format
--rpl-semi-sync-master-enabled[={OFF|
ON}]
System Variable
rpl_semi_sync_master_enabled
Scope
Global
Dynamic
Yes
Type
Boolean
Default Value
OFF
Controls whether semisynchronous replication is enabled on the source. To enable or disable the plugin,
set this variable to ON or OFF (or 1 or 0), respectively. The default is OFF.
This variable is available only if the source-side semisynchronous replication plugin is installed.
• rpl_semi_sync_master_timeout
Command-Line Format
--rpl-semi-sync-master-timeout=#
System Variable
rpl_semi_sync_master_timeout
Scope
Global
Dynamic
Yes
Type
Integer
Default Value
10000
Minimum Value
0
Maximum Value
4294967295

Unit
milliseconds
A value in milliseconds that controls how long the source waits on a commit for acknowledgment from
a replica before timing out and reverting to asynchronous replication. The default value is 10000 (10
seconds).
This variable is available only if the source-side semisynchronous replication plugin is installed.
• rpl_semi_sync_master_trace_level
Command-Line Format
--rpl-semi-sync-master-trace-level=#
System Variable
rpl_semi_sync_master_trace_level
Scope
Global
Dynamic
Yes
Type
Integer
Default Value
32
Minimum Value
0
Maximum Value
4294967295
The semisynchronous replication debug trace level on the source. Four levels are defined:
• 1 = general level (for example, time function failures)
• 16 = detail level (more verbose information)
• 32 = net wait level (more information about network waits)
• 64 = function level (information about function entry and exit)
This variable is available only if the source-side semisynchronous replication plugin is installed.
• rpl_semi_sync_master_wait_no_slave
Command-Line Format
--rpl-semi-sync-master-wait-no-
slave[={OFF|ON}]
System Variable
rpl_semi_sync_master_wait_no_slave
Scope
Global
Dynamic
Yes
Type
Boolean
Default Value
ON
With semisynchronous replication, for each transaction, the source waits until timeout for
acknowledgment of receipt from some semisynchronous replica. If no response occurs during this
period, the source reverts to normal replication. This variable controls whether the source waits for the
timeout to expire before reverting to normal replication even if the replica count drops to zero during the
timeout period.
If the value is ON (the default), it is permissible for the replica count to drop to zero during the timeout
period (for example, if replicas disconnect). The source still waits for the timeout, so as long as some
replica reconnects and acknowledges the transaction within the timeout interval, semisynchronous
replication continues.

If the value is OFF, the source reverts to normal replication if the replica count drops to zero during the
timeout period.
This variable is available only if the source-side semisynchronous replication plugin is installed.

#### 17.1.4.3 Replica Server Options and Variables

• Startup Options for Replica Servers
• Options for Logging Replica Status to Tables
• Obsolete Replica Options
• System Variables Used on Replica Servers
Specify the options either on the command line or in an option file. Many of the options can be set while the
server is running by using the CHANGE MASTER TO statement. Specify system variable values using SET.
Server ID.
 On the source and each slave, you must set the server_id system variable to establish
a unique replication ID in the range from 1 to 232 − 1. “Unique” means that each ID must be different from
every other ID in use by any other replication source server or replica. Example my.cnf file:
[mysqld]
server-id=3
Startup Options for Replica Servers
This section explains startup options for controlling replicas. Many of these options can be set while the
server is running by using the CHANGE MASTER TO statement. Others, such as the --replicate-*
options, can be set only when the replica server starts. Replication-related system variables are discussed
later in this section.
• --abort-slave-event-count
Command-Line Format
--abort-slave-event-count=#
Type
Integer
Default Value
0
Minimum Value
0
When this option is set to some positive integer value other than 0 (the default) it affects replication
behavior as follows: After the replication SQL thread has started, value log events are permitted to be
executed; after that, the replication SQL thread does not receive any more events, just as if the network
connection from the source were cut. The thread continues to run, and the output from SHOW SLAVE
STATUS displays Yes in both the Slave_IO_Running and the Slave_SQL_Running columns, but no
further events are read from the relay log.
This option is used internally by the MySQL test suite for replication testing and debugging. It is not
intended for use in a production setting.
• --disconnect-slave-event-count
Command-Line Format
--disconnect-slave-event-count=#
Type
Integer
Default Value
0

This option is used internally by the MySQL test suite for replication testing and debugging. It is not
intended for use in a production setting.
• --log-slow-slave-statements
Command-Line Format
--log-slow-slave-statements[={OFF|
ON}] (5.6.10)
Removed
5.6.11
Type
Boolean
Default Value
OFF
This command-line option was removed in MySQL 5.6.11 and replaced by the
log_slow_slave_statements system variable. The system variable can be set on the command line
or in option files the same way as the option, so there is no need for any changes at server startup, but
the system variable also makes it possible to examine or set the value at runtime.
•   --log-warnings[=level]
Command-Line Format
--log-warnings[=#]
System Variable
log_warnings
Scope
Global
Dynamic
Yes
Type
Integer
Default Value
1
Minimum Value
0
Maximum Value (64-bit platforms)
18446744073709551615
Maximum Value (32-bit platforms)
4294967295
Causes the server to record more messages to the error log about what it is doing. With respect
to replication, the server generates warnings that it succeeded in reconnecting after a network or
connection failure, and provides information about how each replication thread started. This option is
enabled (1) by default; to disable it, use --log-warnings=0. If the value is greater than 1, aborted
connections are written to the error log, and access-denied errors for new connection attempts are
written. See Section B.3.2.10, “Communication Errors and Aborted Connections”.
Note
The effects of this option are not limited to replication. It affects diagnostic
messages across a spectrum of server activities.
• --master-info-file=file_name
Command-Line Format
--master-info-file=file_name
Type
File name
Default Value
master.info
The name to use for the file in which the replica records information about the replication source server.
The default name is master.info in the data directory. For information about the format of this file, see
Section 17.2.2.2, “Replication Metadata Repositories”.

• --master-retry-count=count
Command-Line Format
--master-retry-count=#
Deprecated
Yes
Type
Integer
Default Value
86400
Minimum Value
0
Maximum Value (64-bit platforms)
18446744073709551615
Maximum Value (32-bit platforms)
4294967295
The number of times that the replica tries to connect to the replication source server before giving up.
Reconnects are attempted at intervals set by the MASTER_CONNECT_RETRY option of the CHANGE
MASTER TO statement (default 60). Reconnection attempts are triggered when the replica reaches its
connection timeout (specified by the slave_net_timeout system variable) without receiving data from
the source. The default value is 86400. A value of 0 means “infinite”; the replica attempts to connect
forever.
This option is deprecated; expect it be removed in a future MySQL release. Applications should be
updated to use the MASTER_RETRY_COUNT option of the CHANGE MASTER TO statement instead.
• --max-relay-log-size=size
Command-Line Format
--max-relay-log-size=#
System Variable
max_relay_log_size
Scope
Global
Dynamic
Yes
Type
Integer
Default Value
0
Minimum Value
0
Maximum Value
1073741824
Unit
bytes
Block Size
4096
The size at which the server rotates relay log files automatically. If this value is nonzero, the relay log is
rotated automatically when its size exceeds this value. If this value is zero (the default), the size at which
relay log rotation occurs is determined by the value of max_binlog_size. For more information, see
Section 17.2.2.1, “The Relay Log”.
• --relay-log-purge={0|1}
Command-Line Format
--relay-log-purge[={OFF|ON}]
System Variable
relay_log_purge
Scope
Global
Dynamic
Yes
Type
Boolean

Default Value
ON
Disable or enable automatic purging of relay logs as soon as they are no longer needed. The default
value is 1 (enabled). This is a global variable that can be changed dynamically with SET GLOBAL
relay_log_purge = N. Disabling purging of relay logs when enabling the --relay-log-recovery
option puts data consistency at risk.
• --relay-log-space-limit=size
Command-Line Format
--relay-log-space-limit=#
System Variable
relay_log_space_limit
Scope
Global
Dynamic
No
Type
Integer
Default Value
0
Minimum Value
0
Maximum Value
18446744073709551615
Unit
bytes
This option places an upper limit on the total size in bytes of all relay logs on the replica. A value of 0
means “no limit”. This is useful for a replica server host that has limited disk space. When the limit is
reached, the replication I/O thread stops reading binary log events from the replication source server
until the SQL thread has caught up and deleted some unused relay logs. Note that this limit is not
absolute: There are cases where the SQL thread needs more events before it can delete relay logs. In
that case, the I/O thread exceeds the limit until it becomes possible for the SQL thread to delete some
relay logs because not doing so would cause a deadlock. You should not set --relay-log-space-
limit to less than twice the value of --max-relay-log-size (or --max-binlog-size if --max-
relay-log-size is 0). In that case, there is a chance that the I/O thread waits for free space because
--relay-log-space-limit is exceeded, but the SQL thread has no relay log to purge and is unable
to satisfy the I/O thread. This forces the I/O thread to ignore --relay-log-space-limit temporarily.
• --replicate-do-db=db_name
Command-Line Format
--replicate-do-db=name
Type
String
The effects of this option depend on whether statement-based or row-based replication is in use.
Statement-based replication.
 Tell the replication SQL thread to restrict replication to statements
where the default database (that is, the one selected by USE) is db_name. To specify more than one
database, use this option multiple times, once for each database; however, doing so does not replicate

cross-database statements such as UPDATE some_db.some_table SET foo='bar' while a
different database (or no database) is selected.
Warning
To specify multiple databases you must use multiple instances of this option.
Because database names can contain commas, if you supply a comma
separated list, then the list is treated as the name of a single database.
An example of what does not work as you might expect when using statement-based replication: If the
replica is started with --replicate-do-db=sales and you issue the following statements on the
source, the UPDATE statement is not replicated:
USE prices;
UPDATE sales.january SET amount=amount+1000;
The main reason for this “check just the default database” behavior is that it is difficult from the statement
alone to know whether it should be replicated (for example, if you are using multiple-table DELETE
statements or multiple-table UPDATE statements that act across multiple databases). It is also faster to
check only the default database rather than all databases if there is no need.
Row-based replication.
 Tells the replication SQL thread to restrict replication to database db_name.
Only tables belonging to db_name are changed; the current database has no effect on this. Suppose
that the replica is started with --replicate-do-db=sales and row-based replication is in effect, and
then the following statements are run on the source:
USE prices;
UPDATE sales.february SET amount=amount+100;
The february table in the sales database on the replica is changed in accordance with the UPDATE
statement; this occurs whether or not the USE statement was issued. However, issuing the following
statements on the source has no effect on the replica when using row-based replication and --
replicate-do-db=sales:
USE prices;
UPDATE prices.march SET amount=amount-25;
Even if the statement USE prices were changed to USE sales, the UPDATE statement's effects would
still not be replicated.
Another important difference in how --replicate-do-db is handled in statement-based replication
as opposed to row-based replication occurs with regard to statements that refer to multiple databases.
Suppose that the replica is started with --replicate-do-db=db1, and the following statements are
executed on the source:
USE db1;
UPDATE db1.table1, db2.table2 SET db1.table1.col1 = 10, db2.table2.col2 = 20;
If you are using statement-based replication, then both tables are updated on the replica. However,
when using row-based replication, only table1 is affected on the replica; since table2 is in a different
database, table2 on the replica is not changed by the UPDATE. Now suppose that, instead of the USE
db1 statement, a USE db4 statement had been used:
USE db4;
UPDATE db1.table1, db2.table2 SET db1.table1.col1 = 10, db2.table2.col2 = 20;
In this case, the UPDATE statement would have no effect on the replica when using statement-based

replica, but not table2—in other words, only tables in the database named by --replicate-do-db
are changed, and the choice of default database has no effect on this behavior.
If you need cross-database updates to work, use --replicate-wild-do-table=db_name.%
instead. See Section 17.2.3, “How Servers Evaluate Replication Filtering Rules”.
Note
This option affects replication in the same manner that --binlog-do-db affects
binary logging, and the effects of the replication format on how --replicate-
do-db affects replication behavior are the same as those of the logging format on
the behavior of --binlog-do-db.
This option has no effect on BEGIN, COMMIT, or ROLLBACK statements.
• --replicate-ignore-db=db_name
Command-Line Format
--replicate-ignore-db=name
Type
String
As with --replicate-do-db, the effects of this option depend on whether statement-based or row-
based replication is in use.
Statement-based replication.
 Tells the replication SQL thread not to replicate any statement where
the default database (that is, the one selected by USE) is db_name.
Row-based replication.
 Tells the replication SQL thread not to update any tables in the database
db_name. The default database has no effect.
When using statement-based replication, the following example does not work as you might expect.
Suppose that the replica is started with --replicate-ignore-db=sales and you issue the following
statements on the source:
USE prices;
UPDATE sales.january SET amount=amount+1000;
The UPDATE statement is replicated in such a case because --replicate-ignore-db applies
only to the default database (determined by the USE statement). Because the sales database was
specified explicitly in the statement, the statement has not been filtered. However, when using row-
based replication, the UPDATE statement's effects are not propagated to the replica, and the replica's
copy of the sales.january table is unchanged; in this instance, --replicate-ignore-db=sales

causes all changes made to tables in the source's copy of the sales database to be ignored by the
replica.
To specify more than one database to ignore, use this option multiple times, once for each database.
Because database names can contain commas, if you supply a comma separated list, then the list is
treated as the name of a single database.
You should not use this option if you are using cross-database updates and you do not want these
updates to be replicated. See Section 17.2.3, “How Servers Evaluate Replication Filtering Rules”.
If you need cross-database updates to work, use --replicate-wild-ignore-table=db_name.%
instead. See Section 17.2.3, “How Servers Evaluate Replication Filtering Rules”.
Note
This option affects replication in the same manner that --binlog-ignore-
db affects binary logging, and the effects of the replication format on how --
replicate-ignore-db affects replication behavior are the same as those of
the logging format on the behavior of --binlog-ignore-db.
This option has no effect on BEGIN, COMMIT, or ROLLBACK statements.
• --replicate-do-table=db_name.tbl_name
Command-Line Format
--replicate-do-table=name
Type
String
Creates a replication filter by telling the replication SQL thread to restrict replication to a given table.
To specify more than one table, use this option multiple times, once for each table. This works for both
cross-database updates and default database updates, in contrast to --replicate-do-db. See
Section 17.2.3, “How Servers Evaluate Replication Filtering Rules”.
This option affects only statements that apply to tables. It does not affect statements that apply only to
other database objects, such as stored routines. To filter statements operating on stored routines, use
one or more of the --replicate-*-db options.
• --replicate-ignore-table=db_name.tbl_name
Command-Line Format
--replicate-ignore-table=name
Type
String
Creates a replication filter by telling the replication SQL thread not to replicate any statement that
updates the specified table, even if any other tables might be updated by the same statement. To
specify more than one table to ignore, use this option multiple times, once for each table. This works for
cross-database updates, in contrast to --replicate-ignore-db. See Section 17.2.3, “How Servers
Evaluate Replication Filtering Rules”.
This option affects only statements that apply to tables. It does not affect statements that apply only to
other database objects, such as stored routines. To filter statements operating on stored routines, use
one or more of the --replicate-*-db options.
• --replicate-rewrite-db=from_name->to_name
Command-Line Format
--replicate-rewrite-db=old_name-
>new_name

Type
String
Tells the replica to create a replication filter that translates the specified database to to_name if it was
from_name on the source. Only statements involving tables are affected, not statements such as
CREATE DATABASE, DROP DATABASE, and ALTER DATABASE.
To specify multiple rewrites, use this option multiple times. The server uses the first one with a
from_name value that matches. The database name translation is done before the --replicate-
* rules are tested. You can also create such a filter by issuing a CHANGE REPLICATION FILTER
REPLICATE_REWRITE_DB statement.
If you use the --replicate-rewrite-db option on the command line and the > character is special
to your command interpreter, quote the option value. For example:
$> mysqld --replicate-rewrite-db="olddb->newdb"
The effect of the --replicate-rewrite-db option differs depending on whether statement-based or
row-based binary logging format is used for the query. With statement-based format, DML statements
are translated based on the current database, as specified by the USE statement. With row-based
format, DML statements are translated based on the database where the modified table exists. DDL
statements are always filtered based on the current database, as specified by the USE statement,
regardless of the binary logging format.
To ensure that rewriting produces the expected results, particularly in combination with other replication
filtering options, follow these recommendations when you use the --replicate-rewrite-db option:
• Create the from_name and to_name databases manually on the source and the replica with different
names.
• If you use statement-based or mixed binary logging format, do not use cross-database queries, and do
not specify database names in queries. For both DDL and DML statements, rely on the USE statement
to specify the current database, and use only the table name in queries.
• If you use row-based binary logging format exclusively, for DDL statements, rely on the USE statement
to specify the current database, and use only the table name in queries. For DML statements, you can
use a fully qualified table name (db.table) if you want.
If these recommendations are followed, it is safe to use the --replicate-rewrite-db option in
combination with table-level replication filtering options such as --replicate-do-table.
• --replicate-same-server-id
Command-Line Format
--replicate-same-server-id[={OFF|ON}]
Type
Boolean
Default Value
OFF
To be used on replica servers. Usually you should use the default setting of 0, to prevent infinite loops
caused by circular replication. If set to 1, the replica does not skip events having its own server ID.
Normally, this is useful only in rare configurations. Cannot be set to 1 if log_slave_updates is
enabled. By default, the replication I/O thread does not write binary log events to the relay log if they
have the replica's server ID (this optimization helps save disk usage). If you want to use --replicate-
same-server-id, be sure to start the replica with this option before you make the replica read its own
events that you want the replication SQL thread to execute.

• --replicate-wild-do-table=db_name.tbl_name
Command-Line Format
--replicate-wild-do-table=name
Type
String
Creates a replication filter by telling the replication SQL thread to restrict replication to statements where
any of the updated tables match the specified database and table name patterns. Patterns can contain
the % and _ wildcard characters, which have the same meaning as for the LIKE pattern-matching
operator. To specify more than one table, use this option multiple times, once for each table. This works
for cross-database updates. See Section 17.2.3, “How Servers Evaluate Replication Filtering Rules”.
This option applies to tables, views, and triggers. It does not apply to stored procedures and functions, or
events. To filter statements operating on the latter objects, use one or more of the --replicate-*-db
options.
Example: --replicate-wild-do-table=foo%.bar% replicates only updates that use a table where
the database name starts with foo and the table name starts with bar.
If the table name pattern is %, it matches any table name and the option also applies to database-level
statements (CREATE DATABASE, DROP DATABASE, and ALTER DATABASE). For example, if you use
--replicate-wild-do-table=foo%.%, database-level statements are replicated if the database
name matches the pattern foo%.
To include literal wildcard characters in the database or table name patterns, escape them with a
backslash. For example, to replicate all tables of a database that is named my_own%db, but not replicate
tables from the my1ownAABCdb database, you should escape the _ and % characters like this: --
replicate-wild-do-table=my\_own\%db. If you use the option on the command line, you might
need to double the backslashes or quote the option value, depending on your command interpreter. For
example, with the bash shell, you would need to type --replicate-wild-do-table=my\\_own\\
%db.
• --replicate-wild-ignore-table=db_name.tbl_name
Command-Line Format
--replicate-wild-ignore-table=name
Type
String
Creates a replication filter which keeps the replication SQL thread from replicating a statement in which
any table matches the given wildcard pattern. To specify more than one table to ignore, use this option
multiple times, once for each table. This works for cross-database updates. See Section 17.2.3, “How
Servers Evaluate Replication Filtering Rules”.
Example: --replicate-wild-ignore-table=foo%.bar% does not replicate updates that use a
table where the database name starts with foo and the table name starts with bar.
For information about how matching works, see the description of the --replicate-wild-do-table
option. The rules for including literal wildcard characters in the option value are the same as for --
replicate-wild-ignore-table as well.
• --skip-slave-start
Command-Line Format
--skip-slave-start[={OFF|ON}]
S

Dynamic
No
Type
Boolean
Default Value
OFF
Tells the replica server not to start the replication threads when the server starts. To start the threads
later, use a START SLAVE statement.
• --slave-skip-errors=[err_code1,err_code2,...|all|ddl_exist_errors]
Command-Line Format
--slave-skip-errors=name
System Variable
slave_skip_errors
Scope
Global
Dynamic
No
Type
String
Default Value
OFF
Valid Values
OFF
[list of error codes]
all
ddl_exist_errors
Normally, replication stops when an error occurs on the replica. This gives you the opportunity to resolve
the inconsistency in the data manually. This option tells the replication SQL thread to continue replication
when a statement returns any of the errors listed in the option value.
Do not use this option unless you fully understand why you are getting errors. If there are no bugs in
your replication setup and client programs, and no bugs in MySQL itself, an error that stops replication
should never occur. Indiscriminate use of this option results in replicas becoming hopelessly out of
synchrony with the source, with you having no idea why this has occurred.
For error codes, you should use the numbers provided by the error message in the replica's error log
and in the output of SHOW SLAVE STATUS. Appendix B, Error Messages and Common Problems, lists
server error codes.
You can also (but should not) use the very nonrecommended value of all to cause the replica to ignore
all error messages and keeps going regardless of what happens. Needless to say, if you use all, there
are no guarantees regarding the integrity of your data. Please do not complain (or file bug reports) in this
case if the replica's data is not anywhere close to what it is on the source. You have been warned.
MySQL 5.6 as well as MySQL NDB Cluster 7.3 and later support an additional
shorthand value ddl_exist_errors, which is equivalent to the error code list
1007,1008,1050,1051,1054,1060,1061,1068,1094,1146.
This option does not work in the same way when replicating between NDB Clusters, due to the internal
NDB mechanism for checking epoch sequence numbers; as soon as NDB detects an epoch number that
is missing or otherwise out of sequence, it immediately stops the replica applier thread.
Examples:
l
ki
1062 1053

--slave-skip-errors=ddl_exist_errors
• --slave-sql-verify-checksum={0|1}
Command-Line Format
--slave-sql-verify-checksum[={OFF|
ON}]
Type
Boolean
Default Value
ON
When this option is enabled, the replica examines checksums read from the relay log. In the event of a
mismatch, replication stops with an error.
Options for Logging Replica Status to Tables
MySQL 5.6 and higher supports logging of replica status information to tables rather than files. Writing of
the replica's connection metadata repository and applier metadata repository can be configured separately
using these two system variables:
• master_info_repository
• relay_log_info_repository
For information about these variables, see Section 17.1.4.3, “Replica Server Options and Variables”.
The replication metadata repositories and their contents are considered local to a given MySQL Server.
They are not replicated, and changes to them are not written to the binary log.
For more information, see Section 17.2.2, “Relay Log and Replication Metadata Repositories”.
Obsolete Replica Options
The following options have been removed and replaced by the functions of the CHANGE MASTER TO ...
statement (see Section 13.4.2.1, “CHANGE MASTER TO Statement”). If you attempt to start mysqld with
any of these options in MySQL 5.6, the server aborts with an unknown variable error.
• --master-host
• --master-user
• --master-password
• --master-port
• --master-connect-retry
• --master-ssl
• --master-ssl-ca
• --master-ssl-capath
• --master-ssl-cert
• --master-ssl-cipher
• --master-ssl-key

System Variables Used on Replica Servers
The following list describes system variables for controlling replica servers. They can be set at server
startup and some of them can be changed at runtime using SET. Server options used with replicas are
listed earlier in this section.
• init_slave
Command-Line Format
--init-slave=name
System Variable
init_slave
Scope
Global
Dynamic
Yes
Type
String
This variable is similar to init_connect, but is a string to be executed by a replica server each
time the replication SQL thread starts. The format of the string is the same as for the init_connect
variable.
Note
The replication SQL thread sends an acknowledgment to the client before it
executes init_slave. Therefore, it is not guaranteed that init_slave has
been executed when START SLAVE returns. See Section 13.4.2.5, “START
SLAVE Statement”, for more information.
• log_slow_slave_statements
Command-Line Format
--log-slow-slave-statements[={OFF|
ON}]
Introduced
5.6.11
System Variable
log_slow_slave_statements
Scope
Global
Dynamic
Yes
Type
Boolean
Default Value
OFF
When the slow query log is enabled, this variable enables logging for queries that have taken more
than long_query_time seconds to execute on the replica. Note that if row-based replication is in use
(binlog_format=ROW), log_slow_slave_statements has no effect. Queries are only added to
the replica's slow query log when they are logged in statement format in the binary log, that is, when
binlog_format=STATEMENT is set, or when binlog_format=MIXED is set and the statement is
logged in statement format. Slow queries that are logged in row format when binlog_format=MIXED
is set, or that are logged when binlog_format=ROW is set, are not added to the replica's slow query
log, even if log_slow_slave_statements is enabled.
Setting log_slow_slave_statements has no immediate effect. The state of the variable applies
on all subsequent START SLAVE statements. Also note that the global setting for long_query_time
applies for the lifetime of the SQL thread. If you change that setting, you must stop and restart the
replication SQL thread to implement the change there (for example, by issuing STOP SLAVE and START
t t
t
ith th
ti
)

• master_info_repository
Command-Line Format
--master-info-repository={FILE|TABLE}
System Variable
master_info_repository
Scope
Global
Dynamic
Yes
Type
String
Default Value
FILE
Valid Values
FILE
TABLE
The setting of this variable determines whether the replica server logs source status and connection
information to a FILE (master.info), or to a TABLE (mysql.slave_master_info).
The setting of this variable also has a direct influence on the effect had by the setting of the
sync_master_info system variable; see that variable description for further information.
For FILE logging, you can change the name of the file using the --master-info-file server option.
• max_relay_log_size
Command-Line Format
--max-relay-log-size=#
System Variable
max_relay_log_size
Scope
Global
Dynamic
Yes
Type
Integer
Default Value
0
Minimum Value
0
Maximum Value
1073741824
Unit
bytes
Block Size
4096
If a write by a replica to its relay log causes the current log file size to exceed the value of this
variable, the replica rotates the relay logs (closes the current file and opens the next one). If
max_relay_log_size is 0, the server uses max_binlog_size for both the binary log and the relay
log. If max_relay_log_size is greater than 0, it constrains the size of the relay log, which enables you
to have different sizes for the two logs. You must set max_relay_log_size to between 4096 bytes
and 1GB (inclusive), or to 0. The default value is 0. See Section 17.2.1, “Replication Threads”.
• relay_log
Command-Line Format
--relay-log=file_name
System Variable
relay_log
Scope
Global
Dynamic
No

Type
File name
The base name for the relay log. The default base name is host_name-relay-bin.
The server writes the file in the data directory unless the base name is given with a leading absolute path
name to specify a different directory. The server creates relay log files in sequence by adding a numeric
suffix to the base name.
Due to the manner in which MySQL parses server options, if you specify this variable at server startup,
you must supply a value; the default base name is used only if the option is not actually specified. If
you specify the relay_log system variable at server startup without specifying a value, unexpected
behavior is likely to result; this behavior depends on the other options used, the order in which they are
specified, and whether they are specified on the command line or in an option file. For more information
about how MySQL handles server options, see Section 4.2.2, “Specifying Program Options”.
If you specify this variable, the value specified is also used as the base name for the relay log index
file. You can override this behavior by specifying a different relay log index file base name using the
relay_log_index system variable.
When the server reads an entry from the index file, it checks whether the entry contains a relative path. If
it does, the relative part of the path is replaced with the absolute path set using the relay_log system
variable. An absolute path remains unchanged; in such a case, the index must be edited manually to
enable the new path or paths to be used.
You may find the relay_log system variable useful in performing the following tasks:
• Creating relay logs whose names are independent of host names.
• If you need to put the relay logs in some area other than the data directory because your relay logs
tend to be very large and you do not want to decrease max_relay_log_size.
• To increase speed by using load-balancing between disks.
You can obtain the relay log file name (and path) from the relay_log_basename system variable.
• relay_log_basename
System Variable
relay_log_basename
Scope
Global
Dynamic
No
Type
File name
Default Value
datadir + '/' + hostname + '-relay-
bin'
Holds the base name and complete path to the relay log file. The maximum variable length is 256. This
variable is set by the server and is read only.
• relay_log_index
Command-Line Format
--relay-log-index=file_name
System Variable
relay_log_index
Scope
Global
Dynamic
No

Type
File name
Default Value
*host_name*-relay-bin.index
The name for the relay log index file. The maximum variable length is 256. The default name is
host_name-relay-bin.index in the data directory, where host_name is the name of the replica
server.
Due to the manner in which MySQL parses server options, if you specify this variable at server startup,
you must supply a value; the default base name is used only if the option is not actually specified. If you
specify the relay_log_index system variable at server startup without specifying a value, unexpected
behavior is likely to result; this behavior depends on the other options used, the order in which they are
specified, and whether they are specified on the command line or in an option file. For more information
about how MySQL handles server options, see Section 4.2.2, “Specifying Program Options”.
• relay_log_info_file
Command-Line Format
--relay-log-info-file=file_name
System Variable
relay_log_info_file
Scope
Global
Dynamic
No
Type
File name
Default Value
relay-log.info
The name of the file in which the replica records information about the relay logs. The default
name is relay-log.info in the data directory. For information about the format of this file, see
Section 17.2.2.2, “Replication Metadata Repositories”.
• relay_log_info_repository
Command-Line Format
--relay-log-info-repository=value
System Variable
relay_log_info_repository
Scope
Global
Dynamic
Yes
Type
String
Default Value
FILE
Valid Values
FILE
TABLE
This variable determines whether the replica's position in the relay logs is written to a FILE (relay-
log.info) or to a TABLE (mysql.slave_relay_log_info).
The setting of this variable also has a direct influence on the effect had by the setting of the
sync_relay_log_info system variable; see that variable descrption for further information.
This option can be used to make a replica resilient to unexpected halts. See Section 17.3.2, “Handling
an Unexpected Halt of a Replica Server”, for more information.

• relay_log_purge
Command-Line Format
--relay-log-purge[={OFF|ON}]
System Variable
relay_log_purge
Scope
Global
Dynamic
Yes
Type
Boolean
Default Value
ON
Disables or enables automatic purging of relay log files as soon as they are not needed any more. The
default value is 1 (ON).
• relay_log_recovery
Command-Line Format
--relay-log-recovery[={OFF|ON}]
System Variable
relay_log_recovery
Scope
Global
Dynamic
No
Type
Boolean
Default Value
OFF
If enabled, this variable enables automatic relay log recovery immediately following server startup.
The recovery process creates a new relay log file, initializes the SQL thread position to this new relay
log, and initializes the I/O thread to the SQL thread position. Reading of the relay log from the source
then continues. This global variable is read-only at runtime. Its value can set with the --relay-log-
recovery option at replica startup, which should be used following an unexpected halt of a replica
to ensure that no possibly corrupted relay logs are processed. This option can be enabled to make a
replica resilient to unexpected halts. See Section 17.3.2, “Handling an Unexpected Halt of a Replica
Server” for more information.
This variable also interacts with the relay_log_purge variable, which controls purging of logs when
they are no longer needed. Enabling relay_log_recovery when relay_log_purge is disabled
risks reading the relay log from files that were not purged, leading to data inconsistency.
When relay_log_recovery is enabled and the replica has stopped due to errors encountered while
running in multithreaded mode, you cannot execute CHANGE MASTER TO if there are any gaps in the
log. The solution in this situation is to issue START SLAVE UNTIL SQL_AFTER_MTS_GAPS to ensure
that all gaps are processed before switching back to single-threaded mode or executing a CHANGE
MASTER TO statement.
• relay_log_space_limit
Command-Line Format
--relay-log-space-limit=#
System Variable
relay_log_space_limit
Scope
Global
Dynamic
No
Type
Integer

Minimum Value
0
Maximum Value
18446744073709551615
Unit
bytes
The maximum amount of space to use for all relay logs.
• report_host
Command-Line Format
--report-host=host_name
System Variable
report_host
Scope
Global
Dynamic
No
Type
String
The host name or IP address of the replica to be reported to the replication source server during replica
registration. This value appears in the output of SHOW SLAVE HOSTS on the source server. Leave the
value unset if you do not want the replica to register itself with the source.
Note
It is not sufficient for the source to simply read the IP address of the replica from
the TCP/IP socket after the replica connects. Due to NAT and other routing
issues, that IP may not be valid for connecting to the replica from the source or
other hosts.
• report_password
Command-Line Format
--report-password=name
System Variable
report_password
Scope
Global
Dynamic
No
Type
String
The account password to be reported to the source during replica registration. This value appears in the
output of SHOW SLAVE HOSTS on the source if the source was started with --show-slave-auth-
info.
Although the name of this variable might imply otherwise, report_password is not connected to the
MySQL user privilege system and so is not necessarily (or even likely to be) the same as the password
for the MySQL replication user account.
• report_port
Command-Line Format
--report-port=port_num
System Variable
report_port
Scope
Global
Dynamic
No
Type
Integer
Default Value
[slave_port]

Minimum Value
0
Maximum Value
65535
The TCP/IP port number for connecting to the replica, to be reported to the source during replica
registration. Set this only if the replica is listening on a nondefault port or if you have a special tunnel
from the source or other clients to the replica. If you are not sure, do not use this option.
The default value for this option is the port number actually used by the replica. This is also the default
value displayed by SHOW SLAVE HOSTS.
• report_user
Command-Line Format
--report-user=name
System Variable
report_user
Scope
Global
Dynamic
No
Type
String
The account user name of the replica to be reported to the replication source server during replica
registration. This value appears in the output of SHOW SLAVE HOSTS on the source if the source was
started with --show-slave-auth-info.
Although the name of this variable might imply otherwise, report_user is not connected to the MySQL
user privilege system and so is not necessarily (or even likely to be) the same as the name of the
MySQL replication user account.
• rpl_semi_sync_slave_enabled
Command-Line Format
--rpl-semi-sync-slave-enabled[={OFF|
ON}]
System Variable
rpl_semi_sync_slave_enabled
Scope
Global
Dynamic
Yes
Type
Boolean
Default Value
OFF
Controls whether semisynchronous replication is enabled on the replica. To enable or disable the plugin,
set this variable to ON or OFF (or 1 or 0), respectively. The default is OFF.
This variable is available only if the replica-side semisynchronous replication plugin is installed.
• rpl_semi_sync_slave_trace_level
Command-Line Format
--rpl-semi-sync-slave-trace-level=#
System Variable
rpl_semi_sync_slave_trace_level
Scope
Global
Dynamic
Yes
Type
Integer
Default Value
32

Minimum Value
0
Maximum Value
4294967295
The semisynchronous replication debug trace level on the replica. See
rpl_semi_sync_master_trace_level for the permissible values.
This variable is available only if the replica-side semisynchronous replication plugin is installed.
• rpl_stop_slave_timeout
Command-Line Format
--rpl-stop-slave-timeout=#
Introduced
5.6.13
System Variable
rpl_stop_slave_timeout
Scope
Global
Dynamic
Yes
Type
Integer
Default Value
31536000
Minimum Value
2
Maximum Value
31536000
Unit
seconds
In MySQL 5.6.13 and higher, you can control the length of time (in seconds) that STOP SLAVE waits
before timing out by setting this variable. This can be used to avoid deadlocks between STOP SLAVE
and other SQL statements using different client connections to the replica.
The maximum and default value of rpl_stop_slave_timeout is 31536000 seconds (1 year). The
minimum is 2 seconds. Changes to this variable take effect for subsequent STOP SLAVE statements.
This variable affects only the client that issues a STOP SLAVE statement. When the timeout is reached,
the issuing client returns an error message stating that the command execution is incomplete. The client
then stops waiting for the replication threads to stop, but the replication threads continue to try to stop,
and the STOP SLAVE instruction remains in effect. Once the replication threads are no longer busy, the
STOP SLAVE statement is executed and the replica stops.
• slave_checkpoint_group
Command-Line Format
--slave-checkpoint-group=#
System Variable
slave_checkpoint_group
Scope
Global
Dynamic
Yes
Type
Integer
Default Value
512
Minimum Value
32
Maximum Value
524280

Block Size
8
Sets the maximum number of transactions that can be processed by a multithreaded replica before
a checkpoint operation is called to update its status as shown by SHOW SLAVE STATUS. Setting this
variable has no effect on replicas for which multithreading is not enabled.
Note
Multithreaded replicas are not currently supported by NDB Cluster, which silently
ignores the setting for this variable. See Section 18.7.3, “Known Issues in NDB
Cluster Replication”, for more information.
This variable works in combination with the slave_checkpoint_period system variable in such a
way that, when either limit is exceeded, the checkpoint is executed and the counters tracking both the
number of transactions and the time elapsed since the last checkpoint are reset.
The minimum allowed value for this variable is 32, unless the server was built using -DWITH_DEBUG, in
which case the minimum value is 1. The effective value is always a multiple of 8; you can set it to a value
that is not such a multiple, but the server rounds it down to the next lower multiple of 8 before storing the
value. (Exception: No such rounding is performed by the debug server.) Regardless of how the server
was built, the default value is 512, and the maximum allowed value is 524280.
• slave_checkpoint_period
Command-Line Format
--slave-checkpoint-period=#
System Variable
slave_checkpoint_period
Scope
Global
Dynamic
Yes
Type
Integer
Default Value
300
Minimum Value
1
Maximum Value
4294967295
Unit
milliseconds
Sets the maximum time (in milliseconds) that is allowed to pass before a checkpoint operation is called
to update the status of a multithreaded replica as shown by SHOW SLAVE STATUS. Setting this variable
has no effect on replicas for which multithreading is not enabled.
Note
Multithreaded replicas are not currently supported by NDB Cluster, which silently
ignores the setting for this variable. See Section 18.7.3, “Known Issues in NDB
Cluster Replication”, for more information.
This variable works in combination with the slave_checkpoint_group system variable in such a
way that, when either limit is exceeded, the checkpoint is executed and the counters tracking both the
number of transactions and the time elapsed since the last checkpoint are reset.
The minimum allowed value for this variable is 1, unless the server was built using -DWITH_DEBUG,
in which case the minimum value is 0. Regardless of how the server was built, the default value is 300
milliseconds and the maximum possible value is 4294967295 milliseconds (approximately 49 7 days)

• slave_compressed_protocol
Command-Line Format
--slave-compressed-protocol[={OFF|
ON}]
System Variable
slave_compressed_protocol
Scope
Global
Dynamic
Yes
Type
Boolean
Default Value
OFF
Whether to use compression of the source/replica protocol if both source and replica support it. If this
variable is disabled (the default), connections are uncompressed. See also Section 4.2.6, “Connection
Compression Control”.
• slave_exec_mode
Command-Line Format
--slave-exec-mode=mode
System Variable
slave_exec_mode
Scope
Global
Dynamic
Yes
Type
Enumeration
Default Value
IDEMPOTENT (NDB)
STRICT (Other)
Valid Values
STRICT
IDEMPOTENT
Controls how a replication thread resolves conflicts and errors during replication. IDEMPOTENT mode
causes suppression of duplicate-key and no-key-found errors; STRICT means no such suppression
takes place.
IDEMPOTENT mode is intended for use in multi-source replication, circular replication, and some
other special replication scenarios for NDB Cluster Replication. (See Section 18.7.10, “NDB
Cluster Replication: Bidirectional and Circular Replication”, and Section 18.7.11, “NDB Cluster
Replication Conflict Resolution”, for more information.) NDB Cluster ignores any value explicitly set for
slave_exec_mode, and always treats it as IDEMPOTENT.
In MySQL Server 5.6, STRICT mode is the default value.
For storage engines other than NDB, IDEMPOTENT mode should be used only when you are absolutely
sure that duplicate-key errors and key-not-found errors can safely be ignored. It is meant to be used in
fail-over scenarios for NDB Cluster where multi-source replication or circular replication is employed, and
is not recommended for use in other cases.
• slave_load_tmpdir
Command-Line Format
--slave-load-tmpdir=dir_name
System Variable
slave_load_tmpdir
Scope
Global

Dynamic
No
Type
Directory name
Default Value
Value of --tmpdir
The name of the directory where the replica creates temporary files. Setting this variable takes effect for
all replication channels immediately, including running channels. The variable value is by default equal
to the value of the tmpdir system variable, or the default that applies when that system variable is not
specified.
When the replication SQL thread replicates a LOAD DATA statement, it extracts the file to be loaded
from the relay log into temporary files, and then loads these into the table. If the file loaded on the
source is huge, the temporary files on the replica are huge, too. Therefore, it might be advisable to use
this option to tell the replica to put temporary files in a directory located in some file system that has a
lot of available space. In that case, the relay logs are huge as well, so you might also want to set the
relay_log system variable to place the relay logs in that file system.
The directory specified by this option should be located in a disk-based file system (not a memory-based
file system) so that the temporary files used to replicate LOAD DATA statements can survive machine
restarts. The directory also should not be one that is cleared by the operating system during the system
startup process. However, replication can now continue after a restart if the temporary files have been
removed.
• slave_max_allowed_packet
Command-Line Format
--slave-max-allowed-packet=#
System Variable
slave_max_allowed_packet
Scope
Global
Dynamic
Yes
Type
Integer
Default Value
1073741824
Minimum Value
1024
Maximum Value
1073741824
Unit
bytes
Block Size
1024
This variable sets the maximum packet size for the replication SQL and I/O threads, so that large
updates using row-based replication do not cause replication to fail because an update exceeded
max_allowed_packet.
This global variable always has a value that is a positive integer multiple of 1024; if you set it to some
value that is not, the value is rounded down to the next highest multiple of 1024 for it is stored or used;
setting slave_max_allowed_packet to 0 causes 1024 to be used. (A truncation warning is issued in
all such cases.) The default and maximum value is 1073741824 (1 GB); the minimum is 1024.
• slave_net_timeout
Command-Line Format
--slave-net-timeout=#
System Variable
slave_net_timeout

Dynamic
Yes
Type
Integer
Default Value
3600
Minimum Value
1
Maximum Value
31536000
Unit
seconds
The number of seconds to wait for more data from the source before the replica considers the
connection broken, aborts the read, and tries to reconnect. The first retry occurs immediately after
the timeout. The interval between retries is controlled by the MASTER_CONNECT_RETRY option for the
CHANGE MASTER TO statement, and the number of reconnection attempts is limited by the --master-
retry-count option. The default is 3600 seconds (one hour).
• slave_parallel_workers
Command-Line Format
--slave-parallel-workers=#
System Variable
slave_parallel_workers
Scope
Global
Dynamic
Yes
Type
Integer
Default Value
0
Minimum Value
0
Maximum Value
1024
Sets the number of worker threads on the replica for executing replication events (transactions) in
parallel. Setting this variable to 0 (the default) disables parallel execution. The maximum is 1024.
Note
Multithreaded replicas are not currently supported by NDB Cluster, which silently
ignores the setting for this variable. See Section 18.7.3, “Known Issues in NDB
Cluster Replication”, for more information.
When parallel execution is enabled, the replication SQL thread acts as the coordinator for the worker
threads, among which transactions are distributed on a per-database basis. This means that a worker
thread on the replica can process successive transactions on a given database without waiting for
updates to other databases to complete. The current implementation of multithreading on the replica
assumes that the data is partitioned per database, and that updates within a given database occur in the
same relative order as they do on the source, in order to work correctly. However, transactions do not
need to be coordinated between any two databases.
Due to the fact that transactions on different databases can occur in a different order on the replica than
on the source, checking for the most recently executed transaction does not guarantee that all previous
transactions from the source have been executed on the replica. This has implications for logging and
recovery when using a multithreaded replica. For information about how to interpret binary logging
information when using multithreading on the replica, see Section 13.7.5.35, “SHOW SLAVE STATUS

Statement”. In addition, this means that START SLAVE UNTIL is not supported with a multithreaded
replica.
When multithreading is enabled, slave_transaction_retries is treated as equal to 0, and cannot
be changed. (Currently, retrying of transactions is not supported with multithreaded replicas.)
You should also note that enforcing foreign key relationships between tables in different databases
causes multithreaded replicas to use sequential rather than parallel mode, which can have a negative
impact on performance. (Bug #14092635)
Multithreaded replicas are not currently supported by NDB Cluster. See Section 18.7.3, “Known Issues in
NDB Cluster Replication”, for more information about how NDB handles settings for this variable.
• slave_pending_jobs_size_max
Command-Line Format
--slave-pending-jobs-size-max=#
System Variable
slave_pending_jobs_size_max
Scope
Global
Dynamic
Yes
Type
Integer
Default Value
16M
Minimum Value
1024
Maximum Value
16EiB
Unit
bytes
Block Size
1024
For multithreaded replicas, this variable sets the maximum amount of memory (in bytes) available
to worker queues on the replica holding events not yet applied. Setting this variable has no effect on
replicas for which multithreading is not enabled.
The minimum possible value for this variable is 1024; the default is 16MB. The maximum possible value
is 18446744073709551615 (16 exabytes). Values that are not exact multiples of 1024 are rounded down
to the next-highest multiple of 1024 prior to being stored.
The value of this variable is a soft limit and can be set to match the normal workload. If an unusually
large event exceeds this size, the transaction is held until all the worker threads on the replica have
empty queues, and then processed. All subsequent transactions are held until the large transaction has
been completed.
• slave_rows_search_algorithms
Command-Line Format
--slave-rows-search-algorithms=value
System Variable
slave_rows_search_algorithms
Scope
Global
Dynamic
Yes
Type
Set
Default Value
TABLE_SCAN,INDEX_SCAN
Valid Values
TABLE SCAN,INDEX SCAN

INDEX_SCAN,HASH_SCAN
TABLE_SCAN,HASH_SCAN
TABLE_SCAN,INDEX_SCAN,HASH_SCAN
(equivalent to INDEX_SCAN,HASH_SCAN)
When preparing batches of rows for row-based logging and replication, this variable controls how the
rows are searched for matches—that is, whether or not hashing is used for searches using a primary
or unique key, some other key, or using no key at all. Setting this variable takes effect for all replication
channels immediately, including running channels. option.
Specify a comma-separated list of any 2 (or all 3) values from the list INDEX_SCAN, TABLE_SCAN,
HASH_SCAN. The value is expected as a string, so if set at runtime rather than at server startup, the
value must be quoted. In addition, the value must not contain any spaces. Possible combinations (lists)
and their effects are shown in the following table:
Index used / option
value
INDEX_SCAN,HASH_SCAN
or
INDEX_SCAN,TABLE_SCAN,HASH_SCAN
INDEX_SCAN,TABLE_SCAN
TABLE_SCAN,HASH_SCAN
Primary key or unique
key
Index scan
Index scan
Hash scan over index
(Other) Key
Hash scan over index
Index scan
Hash scan over index
No index
Hash scan
Table scan
Hash scan
The order in which the algorithms are specified in the list makes no difference to the order in which they
are displayed by a SELECT or SHOW VARIABLES statement (which is the same as that used in the table
just shown previously).
• The default value is TABLE_SCAN,INDEX_SCAN, which means that all searches that can use indexes
do use them, and searches without any indexes use table scans.
• To use hashing for any searches that do not use a primary or unique key, set this option to
INDEX_SCAN,HASH_SCAN. Specifying INDEX_SCAN,TABLE_SCAN,HASH_SCAN has the same effect
as specifying INDEX_SCAN,HASH_SCAN.
• To force hashing for all searches, set this option to TABLE_SCAN,HASH_SCAN.
It is possible to specify a single value, but this is not optimal, because setting a single value limits
searches to using only that algorithm. In particular, setting INDEX_SCAN alone is not recommended, as
in that case searches are unable to find rows at all if no index is present.
Note
There is a performance advantage for INDEX_SCAN and HASH_SCAN only if
the row events are big enough. The size of row events is configured using --
binlog-row-event-max-size. For example, suppose a DELETE statement
which deletes 25,000 rows generates large Delete_row_event events. In
this case if slave_rows_search_algorithms is set to INDEX_SCAN or
HASH_SCAN there is a performance improvement. However, if there are 25,000
DELETE statements and each is represented by a separate event then setting
slave_rows_search_algorithms to INDEX_SCAN or HASH_SCAN provides
no performance improvement while executing these separate events.

• slave_skip_errors
Command-Line Format
--slave-skip-errors=name
System Variable
slave_skip_errors
Scope
Global
Dynamic
No
Type
String
Default Value
OFF
Valid Values
OFF
[list of error codes]
all
ddl_exist_errors
Normally, replication stops when an error occurs on the replica. This gives you the opportunity to
resolve the inconsistency in the data manually. This variable tells the replication SQL thread to continue
replication when a statement returns any of the errors listed in the variable value.
• slave_sql_verify_checksum
Command-Line Format
--slave-sql-verify-checksum[={OFF|
ON}]
System Variable
slave_sql_verify_checksum
Scope
Global
Dynamic
Yes
Type
Boolean
Default Value
ON
Cause the replication SQL thread to verify data using the checksums read from the relay log. In the
event of a mismatch, the replica stops with an error.
Note
The replication I/O thread always reads checksums if possible when accepting
events from over the network.
• slave_transaction_retries
Command-Line Format
--slave-transaction-retries=#
System Variable
slave_transaction_retries
Scope
Global
Dynamic
Yes
Type
Integer
Default Value
10
Minimum Value
0

Maximum Value (32-bit platforms)
4294967295
If a replication SQL thread fails to execute a transaction because of an InnoDB deadlock or because
the transaction's execution time exceeded InnoDB's innodb_lock_wait_timeout or NDB's
TransactionDeadlockDetectionTimeout or TransactionInactiveTimeout, it automatically
retries slave_transaction_retries times before stopping with an error. The default value is 10.
Transactions cannot be retried when using a multithreaded replica. In other words, whenever
slave_parallel_workers is greater than 0, slave_transaction_retries is treated as equal to
0, and cannot be changed.
• slave_type_conversions
Command-Line Format
--slave-type-conversions=set
System Variable
slave_type_conversions
Scope
Global
Dynamic
Yes
Type
Set
Default Value
Valid Values (≥ 5.6.13)
ALL_LOSSY
ALL_NON_LOSSY
ALL_SIGNED
ALL_UNSIGNED
Valid Values (≤ 5.6.12)
ALL_LOSSY
ALL_NON_LOSSY
Controls the type conversion mode in effect on the replica when using row-based replication. In
MySQL 5.6.13 and higher, its value is a comma-delimited set of zero or more elements from the list:
ALL_LOSSY, ALL_NON_LOSSY, ALL_SIGNED, ALL_UNSIGNED. Set this variable to an empty string to
disallow type conversions between the source and the replica. Changes require a restart of the replica to
take effect.
ALL_SIGNED and ALL_UNSIGNED were added in MySQL 5.6.13 (Bug#15831300). For additional
information on type conversion modes applicable to attribute promotion and demotion in row-based
replication, see Row-based replication: attribute promotion and demotion.
• sql_slave_skip_counter
System Variable
sql_slave_skip_counter
Scope
Global
Dynamic
Yes
Type
Integer
Default Value
0
Minimum Value
0

Maximum Value
4294967295
The number of events from the source that a replica server should skip.
This option is incompatible with GTID-based replication, and must not be set to a nonzero value
when gtid_mode=ON. In MySQL 5.6.10 and higher, trying to do so is specifically disallowed. (Bug
#15833516) If you need to skip transactions when employing GTIDs, use gtid_executed from the
source instead. See Injecting empty transactions, for information about how to do this.
Important
If skipping the number of events specified by setting this variable would cause
the replica to begin in the middle of an event group, the replica continues to skip
until it finds the beginning of the next event group and begins from that point. For
more information, see Section 13.4.2.4, “SET GLOBAL sql_slave_skip_counter
Statement”.
• sync_master_info
Command-Line Format
--sync-master-info=#
System Variable
sync_master_info
Scope
Global
Dynamic
Yes
Type
Integer
Default Value
10000
Minimum Value
0
Maximum Value
4294967295
The effects of this variable on a replica depend on whether the replica's master_info_repository is
set to FILE or TABLE, as explained in the following paragraphs.
master_info_repository = FILE.
 If the value of sync_master_info is greater than 0, the replica
synchronizes its master.info file to disk (using fdatasync()) after every sync_master_info
events. If it is 0, the MySQL server performs no synchronization of the master.info file to disk;
instead, the server relies on the operating system to flush its contents periodically as with any other file.
master_info_repository = TABLE.
 If the value of sync_master_info is greater than 0, the replica
updates its connection metadata repository table after every sync_master_info events. If it is 0, the
table is never updated.
• sync_relay_log
Command-Line Format
--sync-relay-log=#
System Variable
sync_relay_log
Scope
Global
Dynamic
Yes
Type
Integer
Default Value
10000

Maximum Value
4294967295
If the value of this variable is greater than 0, the MySQL server synchronizes its relay log to disk (using
fdatasync()) after every sync_relay_log events are written to the relay log.
Setting sync_relay_log to 0 causes no synchronization to be done to disk; in this case, the server
relies on the operating system to flush the relay log's contents from time to time as for any other file.
A value of 1 is the safest choice because in the event of an unexpected exit you lose at most one event
from the relay log. However, it is also the slowest choice (unless the disk has a battery-backed cache,
which makes synchronization very fast).
• sync_relay_log_info
Command-Line Format
--sync-relay-log-info=#
System Variable
sync_relay_log_info
Scope
Global
Dynamic
Yes
Type
Integer
Default Value
10000
Minimum Value
0
Maximum Value
4294967295
The default value for sync_relay_log_info is 10000.
The effects of this variable on the replica depend on the server's relay_log_info_repository
setting (FILE or TABLE). If the setting is TABLE, the effects of the variable also depend on whether the
storage engine used by the relay log info table is transactional (such as InnoDB) or not transactional
(MyISAM). The effects of these factors on the behavior of the server for sync_relay_log_info values
of zero and greater than zero are as follows:
sync_relay_log_info = 0
• If relay_log_info_repository is set to FILE, the MySQL
server performs no synchronization of the relay-log.info file to
disk; instead, the server relies on the operating system to flush its
contents periodically as with any other file.
• If relay_log_info_repository is set to TABLE, and the
storage engine for that table is transactional, the table is updated
after each transaction. (The sync_relay_log_info setting is
effectively ignored in this case.)
• If relay_log_info_repository is set to TABLE, and the
storage engine for that table is not transactional, the table is never
updated.
sync_relay_log_info = N
> 0
• If relay_log_info_repository is set to FILE, the
replica synchronizes its relay-log.info file to disk (using
fdatasync()) after every N transactions.
• If relay_log_info_repository is set to TABLE, and the
storage engine for that table is transactional, the table is updated

after each transaction. (The sync_relay_log_info setting is
effectively ignored in this case.)
• If relay_log_info_repository is set to TABLE, and the
storage engine for that table is not transactional, the table is
updated after every N events.

#### 17.1.4.4 Binary Log Options and Variables

• Startup Options Used with Binary Logging
• System Variables Used with Binary Logging
You can use the mysqld options and system variables that are described in this section to affect the
operation of the binary log as well as to control which statements are written to the binary log. For
additional information about the binary log, see Section 5.4.4, “The Binary Log”. For additional information
about using MySQL server options and system variables, see Section 5.1.6, “Server Command Options”,
and Section 5.1.7, “Server System Variables”.
Startup Options Used with Binary Logging
The following list describes startup options for enabling and configuring the binary log. System variables
used with binary logging are discussed later in this section.
• --binlog-row-event-max-size=N
Command-Line Format
--binlog-row-event-max-size=#
Type
Integer
Default Value
8192
Minimum Value
256
Maximum Value (64-bit platforms)
18446744073709551615
Maximum Value (32-bit platforms)
4294967295
Unit
bytes
Specify the maximum size of a row-based binary log event, in bytes. Rows are grouped into events
smaller than this size if possible. The value should be a multiple of 256. See Section 17.1.2, “Replication
Formats”.
• --log-bin[=base_name]
Command-Line Format
--log-bin=file_name
Type
File name
Enables binary logging. With binary logging enabled, the server logs all statements that change data
to the binary log, which is used for backup and replication. The binary log is a sequence of files with a
base name and numeric extension. For information on the format and management of the binary log, see
Section 5.4.4, “The Binary Log”.
The option value, if given, is the base name for the log sequence. The server creates binary log files in
sequence by adding a numeric suffix to the base name. It is recommended that you specify a base name
(see Section B.3.7, “Known Issues in MySQL”, for the reason). Otherwise, MySQL uses host name-

If you supply a value for the --log-bin option, the value is used as the base name for the log
sequence. The server creates binary log files in sequence by adding a numeric suffix to the base name.
In MySQL 5.6, the default base name is the name of the process ID file, with the suffix -bin. That
name can be set with the --pid-file option, and it defaults to the name of the host machine. It is
recommended that you specify a base name using the --log-bin option, so that you can continue to
use the same binary log file names regardless of changes to the default name.
The default location for binary log files is the data directory. You can use the --log-bin option to
specify an alternative location, by adding a leading absolute path name to the base name to specify a
different directory. When the server reads an entry from the binary log index file, which tracks the binary
log files that have been used, it checks whether the entry contains a relative path. If it does, the relative
part of the path is replaced with the absolute path set using the --log-bin option. An absolute path
recorded in the binary log index file remains unchanged; in such a case, the index file must be edited
manually to enable a new path or paths to be used. (In older versions of MySQL, manual intervention
was required whenever relocating the binary log or relay log files.) (Bug #11745230, Bug #12133)
Setting this option causes the log_bin system variable to be set to ON (or 1), and not to the base name.
The binary log file base name and any specified path are available as the log_bin_basename system
variable.
If you want to disable binary logging for a server start but keep the --log-bin setting intact, you can
specify the --skip-log-bin or --disable-log-bin option at startup. Specify the option after the
--log-bin option, so that it takes precedence. When binary logging is disabled, the log_bin system
variable is set to OFF.
• --log-bin-index[=file_name]
Command-Line Format
--log-bin-index=file_name
System Variable
log_bin_index
Scope
Global
Dynamic
No
Type
File name
The name for the binary log index file, which contains the names of the binary log files. By default, it has
the same location and base name as the value specified for the binary log files using the --log-bin
option, plus the extension .index. If you do not specify --log-bin, the default binary log index file
name is binlog.index. If you omit the file name and do not specify one with --log-bin, the default
binary log index file name is host_name-bin.index, using the name of the host machine.
For information on the format and management of the binary log, see Section 5.4.4, “The Binary Log”.
Statement selection options.
 The options in the following list affect which statements are written to
the binary log, and thus sent by a replication source server to its replicas. There are also options for replica
servers that control which statements received from the source should be executed or ignored. For details,
see Section 17.1.4.3, “Replica Server Options and Variables”.
• --binlog-do-db=db_name
Command-Line Format
--binlog-do-db=name
Type
String

This option affects binary logging in a manner similar to the way that --replicate-do-db affects
replication.
The effects of this option depend on whether the statement-based or row-based logging format is in
use, in the same way that the effects of --replicate-do-db depend on whether statement-based or
row-based replication is in use. You should keep in mind that the format used to log a given statement
may not necessarily be the same as that indicated by the value of binlog_format. For example, DDL
statements such as CREATE TABLE and ALTER TABLE are always logged as statements, without
regard to the logging format in effect, so the following statement-based rules for --binlog-do-db
always apply in determining whether or not the statement is logged.
Statement-based logging.
 Only those statements are written to the binary log where the default
database (that is, the one selected by USE) is db_name. To specify more than one database, use this
option multiple times, once for each database; however, doing so does not cause cross-database
statements such as UPDATE some_db.some_table SET foo='bar' to be logged while a different
database (or no database) is selected.
Warning
To specify multiple databases you must use multiple instances of this option.
Because database names can contain commas, the list is treated as the name of
a single database if you supply a comma-separated list.
An example of what does not work as you might expect when using statement-based logging: If the
server is started with --binlog-do-db=sales and you issue the following statements, the UPDATE
statement is not logged:
USE prices;
UPDATE sales.january SET amount=amount+1000;
The main reason for this “just check the default database” behavior is that it is difficult from the statement
alone to know whether it should be replicated (for example, if you are using multiple-table DELETE
statements or multiple-table UPDATE statements that act across multiple databases). It is also faster to
check only the default database rather than all databases if there is no need.
Another case which may not be self-evident occurs when a given database is replicated even though it
was not specified when setting the option. If the server is started with --binlog-do-db=sales, the
following UPDATE statement is logged even though prices was not included when setting --binlog-
do-db:
USE sales;
UPDATE prices.discounts SET percentage = percentage + 10;
Because sales is the default database when the UPDATE statement is issued, the UPDATE is logged.
Row-based logging.
 Logging is restricted to database db_name. Only changes to tables belonging
to db_name are logged; the default database has no effect on this. Suppose that the server is started
with --binlog-do-db=sales and row-based logging is in effect, and then the following statements
are executed:
USE prices;
UPDATE sales.february SET amount=amount+100;
The changes to the february table in the sales database are logged in accordance with the UPDATE
statement; this occurs whether or not the USE statement was issued. However, when using the row-

based logging format and --binlog-do-db=sales, changes made by the following UPDATE are not
logged:
USE prices;
UPDATE prices.march SET amount=amount-25;
Even if the USE prices statement were changed to USE sales, the UPDATE statement's effects would
still not be written to the binary log.
Another important difference in --binlog-do-db handling for statement-based logging as opposed to
the row-based logging occurs with regard to statements that refer to multiple databases. Suppose that
the server is started with --binlog-do-db=db1, and the following statements are executed:
USE db1;
UPDATE db1.table1, db2.table2 SET db1.table1.col1 = 10, db2.table2.col2 = 20;
If you are using statement-based logging, the updates to both tables are written to the binary log.
However, when using the row-based format, only the changes to table1 are logged; table2 is in a
different database, so it is not changed by the UPDATE. Now suppose that, instead of the USE db1
statement, a USE db4 statement had been used:
USE db4;
UPDATE db1.table1, db2.table2 SET db1.table1.col1 = 10, db2.table2.col2 = 20;
In this case, the UPDATE statement is not written to the binary log when using statement-based logging.
However, when using row-based logging, the change to table1 is logged, but not that to table2—in
other words, only changes to tables in the database named by --binlog-do-db are logged, and the
choice of default database has no effect on this behavior.
• --binlog-ignore-db=db_name
Command-Line Format
--binlog-ignore-db=name
Type
String
This option affects binary logging in a manner similar to the way that --replicate-ignore-db affects
replication.
The effects of this option depend on whether the statement-based or row-based logging format is in use,
in the same way that the effects of --replicate-ignore-db depend on whether statement-based or
row-based replication is in use. You should keep in mind that the format used to log a given statement
may not necessarily be the same as that indicated by the value of binlog_format. For example, DDL
statements such as CREATE TABLE and ALTER TABLE are always logged as statements, without
regard to the logging format in effect, so the following statement-based rules for --binlog-ignore-db
always apply in determining whether or not the statement is logged.
Statement-based logging.
 Tells the server to not log any statement where the default database (that
is, the one selected by USE) is db_name.
Prior to MySQL 5.6.12, this option caused any statements containing fully qualified table names not to be
logged if there was no default database specified (that is, when SELECT DATABASE() returned NULL).

In MySQL 5.6.12 and higher, when there is no default database, no --binlog-ignore-db options are
applied, and such statements are always logged. (Bug #11829838, Bug #60188)
Row-based format.
 Tells the server not to log updates to any tables in the database db_name. The
current database has no effect.
When using statement-based logging, the following example does not work as you might expect.
Suppose that the server is started with --binlog-ignore-db=sales and you issue the following
statements:
USE prices;
UPDATE sales.january SET amount=amount+1000;
The UPDATE statement is logged in such a case because --binlog-ignore-db applies only to the
default database (determined by the USE statement). Because the sales database was specified
explicitly in the statement, the statement has not been filtered. However, when using row-based logging,
the UPDATE statement's effects are not written to the binary log, which means that no changes to the
sales.january table are logged; in this instance, --binlog-ignore-db=sales causes all changes
made to tables in the source's copy of the sales database to be ignored for purposes of binary logging.
To specify more than one database to ignore, use this option multiple times, once for each database.
Because database names can contain commas, the list is treated as the name of a single database if
you supply a comma-separated list.
You should not use this option if you are using cross-database updates and you do not want these
updates to be logged.
Checksum options.
 MySQL supports reading and writing of binary log checksums. These are enabled
using the two options listed here:
• --binlog-checksum={NONE|CRC32}
Command-Line Format
--binlog-checksum=type
Type
String
Default Value
CRC32
Valid Values
NONE
CRC32
Enabling this option causes the source to write checksums for events written to the binary log. Set to
NONE to disable, or the name of the algorithm to be used for generating checksums; currently, only
CRC32 checksums are supported.
To control reading of checksums by the replica (from the relay log), use the --slave-sql-verify-
checksum option.
Testing and debugging options.
 The following binary log options are used in replication testing and
debugging. They are not intended for use in normal operations.
• --max-binlog-dump-events=N
Command-Line Format
--max-binlog-dump-events=#
Type
Integer
Default Value
0

This option is used internally by the MySQL test suite for replication testing and debugging.
• --sporadic-binlog-dump-fail
Command-Line Format
--sporadic-binlog-dump-fail[={OFF|
ON}]
Type
Boolean
Default Value
OFF
This option is used internally by the MySQL test suite for replication testing and debugging.
System Variables Used with Binary Logging
The following list describes system variables for controlling binary logging. They can be set at server
startup and some of them can be changed at runtime using SET. Server options used to control binary
logging are listed earlier in this section.
• binlog_cache_size
Command-Line Format
--binlog-cache-size=#
System Variable
binlog_cache_size
Scope
Global
Dynamic
Yes
Type
Integer
Default Value
32768
Minimum Value
4096
Maximum Value (64-bit platforms)
18446744073709547520
Maximum Value (32-bit platforms)
4294963200
Unit
bytes
Block Size
4096
The size of the cache to hold changes to the binary log during a transaction. A binary log cache is
allocated for each client if the server supports any transactional storage engines and if the server has
the binary log enabled (--log-bin option). If you often use large transactions, you can increase this
cache size to get better performance. The Binlog_cache_use and Binlog_cache_disk_use status
variables can be useful for tuning the size of this variable. See Section 5.4.4, “The Binary Log”.
binlog_cache_size sets the size for the transaction cache only; the size of the statement cache is
governed by the binlog_stmt_cache_size system variable.
• binlog_checksum
Command-Line Format
--binlog-checksum=name
System Variable
binlog_checksum
Scope
Global
Dynamic
Yes
Type
String
Default Value
CRC32

Valid Values
NONE
CRC32
When enabled, this variable causes the replication source server to write a checksum for each event
in the binary log. binlog_checksum supports the values NONE (disabled) and CRC32. The default is
CRC32.
When binlog_checksum is disabled (value NONE), the server verifies that it is writing only complete
events to the binary log by writing and checking the event length (rather than a checksum) for each
event.
Changing the value of this variable causes the binary log to be rotated; checksums are always written to
an entire binary log file, and never to only part of one.
Setting this variable on the source to a value unrecognized by the replica causes the replica to set
its own binlog_checksum value to NONE, and to stop replication with an error. (Bug #13553750,
Bug #61096) If backward compatibility with older replicas is a concern, you may want to set the value
explicitly to NONE.
• binlog_direct_non_transactional_updates
Command-Line Format
--binlog-direct-non-transactional-
updates[={OFF|ON}]
System Variable
binlog_direct_non_transactional_updates
Scope
Global, Session
Dynamic
Yes
Type
Boolean
Default Value
OFF
Due to concurrency issues, a replica can become inconsistent when a transaction contains updates
to both transactional and nontransactional tables. MySQL tries to preserve causality among these
statements by writing nontransactional statements to the transaction cache, which is flushed upon
commit. However, problems arise when modifications done to nontransactional tables on behalf of a
transaction become immediately visible to other connections because these changes may not be written
immediately into the binary log.
The binlog_direct_non_transactional_updates variable offers one possible workaround to this
issue. By default, this variable is disabled. Enabling binlog_direct_non_transactional_updates
causes updates to nontransactional tables to be written directly to the binary log, rather than to the
transaction cache.
binlog_direct_non_transactional_updates works only for statements that are replicated using
the statement-based binary logging format; that is, it works only when the value of binlog_format
is STATEMENT, or when binlog_format is MIXED and a given statement is being replicated using
the statement-based format. This variable has no effect when the binary log format is ROW, or when
binlog_format is set to MIXED and a given statement is replicated using the row-based format.
Important
Before enabling this variable, you must make certain that there are no
dependencies between transactional and nontransactional tables; an example

SELECT * FROM innodb_table. Otherwise, such statements are likely to
cause the replica to diverge from the source.
In MySQL 5.6, this variable has no effect when the binary log format is ROW or MIXED. (Bug #51291)
• binlog_error_action
Command-Line Format
--binlog-error-action[=value]
Introduced
5.6.22
System Variable
binlog_error_action
Scope
Global
Dynamic
Yes
Type
Enumeration
Default Value
IGNORE_ERROR
Valid Values
IGNORE_ERROR
ABORT_SERVER
Controls what happens when the server encounters an error such as not being able to write to, flush or
synchronize the binary log, which can cause the source's binary log to become inconsistent and replicas
to lose synchronization.
In MySQL 5.6, this variable defaults to IGNORE_ERROR. If the server encounters such an error, it
continues the ongoing transaction, logs the error then halts logging, and continues performing updates.
To resume binary logging log_bin must be enabled again, which requires a server restart. This setting
provides backward compatibility with older versions of MySQL.
Setting this variable to ABORT_SERVER makes the server halt logging and shut down whenever it
encounters such an error with the binary log. On restart, recovery proceeds as in the case of an
unexpected server halt (see Section 17.3.2, “Handling an Unexpected Halt of a Replica Server”). This is
the recommended setting, particularly in complex replication environments.
In previous releases this variable was named binlogging_impossible_mode.
• binlog_format
Command-Line Format
--binlog-format=format
System Variable
binlog_format
Scope
Global, Session
Dynamic
Yes
Type
Enumeration
Default Value (≥ 5.6.10-ndb-7.3.1)
MIXED
Default Value
STATEMENT
Valid Values
MIXED
STATEMENT

ROW
This variable sets the binary logging format, and can be any one of STATEMENT, ROW, or MIXED. See
Section 17.1.2, “Replication Formats”.
binlog_format can be set at startup or at runtime, except that under some conditions, changing this
variable at runtime is not possible or causes replication to fail, as described later.
In MySQL 5.6, the default format is STATEMENT. Exception: In MySQL NDB Cluster 7.3 and later, the
default is MIXED; statement-based replication is not supported for NDB Cluster.
Setting the session value of this system variable is a restricted operation. The session user must have
privileges sufficient to set restricted session variables. See Section 5.1.8.1, “System Variable Privileges”.
The rules governing when changes to this variable take effect and how long the effect lasts are the same
as for other MySQL server system variables. For more information, see Section 13.7.4.1, “SET Syntax
for Variable Assignment”.
When MIXED is specified, statement-based replication is used, except for cases where only row-based
replication is guaranteed to lead to proper results. For example, this happens when statements contain
loadable functions or the UUID() function.
For details of how stored programs (stored procedures and functions, triggers, and events) are handled
when each binary logging format is set, see Section 20.7, “Stored Program Binary Logging”.
There are exceptions when you cannot switch the replication format at runtime:
• From within a stored function or a trigger.
• If the session is currently in row-based replication mode and has open temporary tables.
• From within a transaction.
Trying to switch the format in those cases results in an error.
Changing the logging format on a replication source server does not cause a replica to change its
logging format to match. Switching the replication format while replication is ongoing can cause issues
if a replica has binary logging enabled, and the change results in the replica using STATEMENT format
logging while the source is using ROW or MIXED format logging. A replica is not able to convert binary
log entries received in ROW logging format to STATEMENT format for use in its own binary log, so this
situation can cause replication to fail. For more information, see Section 5.4.4.2, “Setting The Binary Log
Format”.
The binary log format affects the behavior of the following server options:
• --replicate-do-db
• --replicate-ignore-db
• --binlog-do-db
• --binlog-ignore-db
These effects are discussed in detail in the descriptions of the individual options.

• binlogging_impossible_mode
Command-Line Format
--binlogging-impossible-mode[=value]
Introduced
5.6.20
Deprecated
5.6.22
System Variable
binlogging_impossible_mode
Scope
Global, Session
Dynamic
Yes
Type
Enumeration
Default Value
IGNORE_ERROR
Valid Values
IGNORE_ERROR
ABORT_SERVER
This option is deprecated; expect it to be removed in a future MySQL release. Use the
binlog_error_action variable to control what happens when the server cannot write to the binary
log.
• binlog_max_flush_queue_time
Command-Line Format
--binlog-max-flush-queue-time=#
System Variable
binlog_max_flush_queue_time
Scope
Global
Dynamic
Yes
Type
Integer
Default Value
0
Minimum Value
0
Maximum Value
100000
Unit
microseconds
How long in microseconds to keep reading transactions from the flush queue before proceeding with
the group commit (and syncing the log to disk, if sync_binlog is greater than 0). If the value is 0 (the
default), there is no timeout and the server keeps reading new transactions until the queue is empty.
Normally, binlog_max_flush_queue_time can remain set to 0. If the server processes a large
number of connections (for example, 100 or more) and many short transactions with low-latency
requirements, it may be useful to set the value larger than 0 to force more frequent flushes to disk.
• binlog_order_commits
Command-Line Format
--binlog-order-commits[={OFF|ON}]
System Variable
binlog_order_commits
Scope
Global
Dynamic
Yes
Type
Boolean

Default Value
ON
When this variable is enabled on a replication source server (which is the default), transaction commit
instructions issued to storage engines are serialized on a single thread, so that transactions are always
committed in the same order as they are written to the binary log. Disabling this variable permits
transaction commit instructions to be issued using multiple threads. Used in combination with binary log
group commit, this prevents the commit rate of a single transaction being a bottleneck to throughput, and
might therefore produce a performance improvement.
Transactions are written to the binary log at the point when all the storage engines involved have
confirmed that the transaction is prepared to commit. The binary log group commit logic then commits
a group of transactions after their binary log write has taken place. When binlog_order_commits is
disabled, because multiple threads are used for this process, transactions in a commit group might be
committed in a different order from their order in the binary log. (Transactions from a single client always
commit in chronological order.) In many cases this does not matter, as operations carried out in separate
transactions should produce consistent results, and if that is not the case, a single transaction ought to
be used instead.
• binlog_row_image
Command-Line Format
--binlog-row-image=image_type
System Variable
binlog_row_image
Scope
Global, Session
Dynamic
Yes
Type
Enumeration
Default Value
full
Valid Values
full (Log all columns)
minimal (Log only changed columns, and
columns needed to identify rows)
noblob (Log all columns, except for unneeded
BLOB and TEXT columns)
For MySQL row-based replication, this variable determines how row images are written to the binary log.
In MySQL row-based replication, each row change event contains two images, a “before” image whose
columns are matched against when searching for the row to be updated, and an “after” image containing
the changes. Normally, MySQL logs full rows (that is, all columns) for both the before and after images.
However, it is not strictly necessary to include every column in both images, and we can often save disk,
memory, and network usage by logging only those columns which are actually required.
Note
When deleting a row, only the before image is logged, since there are no
changed values to propagate following the deletion. When inserting a row, only
the after image is logged, since there is no existing row to be matched. Only
when updating a row are both the before and after images required, and both
written to the binary log.
For the before image, it is necessary only that the minimum set of columns required to uniquely identify
rows is logged. If the table containing the row has a primary key, then only the primary key column or
columns are written to the binary log. Otherwise, if the table has a unique key all of whose columns are

NOT NULL, then only the columns in the unique key need be logged. (If the table has neither a primary
key nor a unique key without any NULL columns, then all columns must be used in the before image, and
logged.) In the after image, it is necessary to log only the columns which have actually changed.
You can cause the server to log full or minimal rows using the binlog_row_image system variable.
This variable actually takes one of three possible values, as shown in the following list:
• full: Log all columns in both the before image and the after image.
• minimal: Log only those columns in the before image that are required to identify the row to
be changed; log only those columns in the after image where a value was specified by the SQL
statement, or generated by auto-increment.
• noblob: Log all columns (same as full), except for BLOB and TEXT columns that are not required to
identify rows, or that have not changed.
Note
This variable is not supported by NDB Cluster; setting it has no effect on the
logging of NDB tables. (Bug #16316828)
The default value is full.
When using minimal or noblob, deletes and updates are guaranteed to work correctly for a given table
if and only if the following conditions are true for both the source and destination tables:
• All columns must be present and in the same order; each column must use the same data type as its
counterpart in the other table.
• The tables must have identical primary key definitions.
(In other words, the tables must be identical with the possible exception of indexes that are not part of
the tables' primary keys.)
If these conditions are not met, it is possible that the primary key column values in the destination table
may prove insufficient to provide a unique match for a delete or update. In this event, no warning or error
is issued; the source and replica silently diverge, thus breaking consistency.
Setting this variable has no effect when the binary logging format is STATEMENT. When
binlog_format is MIXED, the setting for binlog_row_image is applied to changes that are logged
using row-based format, but this setting has no effect on changes logged as statements.
Setting binlog_row_image on either the global or session level does not cause an implicit commit;
this means that this variable can be changed while a transaction is in progress without affecting the
transaction.
• binlog_rows_query_log_events
Command-Line Format
--binlog-rows-query-log-events[={OFF|
ON}]
System Variable
binlog_rows_query_log_events
Scope
Global, Session
Dynamic
Yes
Type
Boolean

Default Value
OFF
This system variable affects row-based logging only. When enabled, it causes the server to write
informational log events such as row query log events into its binary log. This information can be used
for debugging and related purposes, such as obtaining the original query issued on the source when it
cannot be reconstructed from the row updates.
These informational events are normally ignored by MySQL programs reading the binary log and so
cause no issues when replicating or restoring from backup. To view them, increase the verbosity level by
using mysqlbinlog's --verbose option twice, either as -vv or --verbose --verbose.
• binlog_stmt_cache_size
Command-Line Format
--binlog-stmt-cache-size=#
System Variable
binlog_stmt_cache_size
Scope
Global
Dynamic
Yes
Type
Integer
Default Value
32768
Minimum Value
4096
Maximum Value (64-bit platforms)
18446744073709547520
Maximum Value (32-bit platforms)
4294963200
Unit
bytes
Block Size
4096
This variable determines the size of the cache for the binary log to hold nontransactional statements
issued during a transaction. Separate binary log transaction and statement caches are allocated for
each client if the server supports any transactional storage engines and if the server has the binary log
enabled (--log-bin option). If you often use large nontransactional statements during transactions,
you can increase this cache size to get better performance. The Binlog_stmt_cache_use and
Binlog_stmt_cache_disk_use status variables can be useful for tuning the size of this variable. See
Section 5.4.4, “The Binary Log”.
The binlog_cache_size system variable sets the size for the transaction cache.
• expire_logs_days
Command-Line Format
--expire-logs-days=#
System Variable
expire_logs_days
Scope
Global
Dynamic
Yes
Type
Integer
Default Value
0
Minimum Value
0
Maximum Value
99

Unit
days
The number of days for automatic binary log file removal. The default is 0, which means “no automatic
removal.” Possible removals happen at startup and when the binary log is flushed. Log flushing occurs
as indicated in Section 5.4, “MySQL Server Logs”.
To remove binary log files manually, use the PURGE BINARY LOGS statement. See Section 13.4.1.1,
“PURGE BINARY LOGS Statement”.
• log_bin
System Variable
log_bin
Scope
Global
Dynamic
No
Type
Boolean
Whether the binary log is enabled. If the --log-bin option is used, then the value of this variable is
ON; otherwise it is OFF. This variable reports only on the status of binary logging (enabled or disabled); it
does not actually report the value to which --log-bin is set.
See Section 5.4.4, “The Binary Log”.
• log_bin_basename
System Variable
log_bin_basename
Scope
Global
Dynamic
No
Type
File name
Holds the base name and path for the binary log files, which can be set with the --log-bin server
option. The maximum variable length is 256. In MySQL 5.6, the default base name is the name of the
process ID file, with the suffix -bin. That name can be set with the --pid-file option, and it defaults
to the name of the host machine. The default location for the binary log files is the data directory.
• log_bin_index
Command-Line Format
--log-bin-index=file_name
System Variable
log_bin_index
Scope
Global
Dynamic
No
Type
File name
Holds the base name and path for the binary log index file, which can be set with the --log-bin-
index server option. The maximum variable length is 256.
• log_bin_trust_function_creators
Command Line Format
log bin trust function

Scope
Global
Dynamic
Yes
Type
Boolean
Default Value
OFF
This variable applies when binary logging is enabled. It controls whether stored function creators can
be trusted not to create stored functions that cause unsafe events to be written to the binary log. If set
to 0 (the default), users are not permitted to create or alter stored functions unless they have the SUPER
privilege in addition to the CREATE ROUTINE or ALTER ROUTINE privilege. A setting of 0 also enforces
the restriction that a function must be declared with the DETERMINISTIC characteristic, or with the
READS SQL DATA or NO SQL characteristic. If the variable is set to 1, MySQL does not enforce these
restrictions on stored function creation. This variable also applies to trigger creation. See Section 20.7,
“Stored Program Binary Logging”.
• log_bin_use_v1_row_events
Command-Line Format
--log-bin-use-v1-row-events[={OFF|
ON}]
System Variable
log_bin_use_v1_row_events
Scope
Global
Dynamic
Yes
Type
Boolean
Default Value
OFF
Whether Version 2 binary logging is in use. If this variable is 0 (disabled, the default), Version 2 binary
log events are in use. If this variable is 1 (enabled), the server writes the binary log using Version 1
logging events (the only version of binary log events used in previous releases), and thus produces a
binary log that can be read by older replicas.
MySQL 5.6 uses Version 2 binary log row events by default. However, Version 2 events cannot be read
by MySQL Server releases prior to MySQL 5.6.6. Enabling log_bin_use_v1_row_events causes
mysqld to write the binary log using Version 1 logging events.
This variable is read-only at runtime. To switch between Version 1 and Version 2 binary event binary
logging, it is necessary to set log_bin_use_v1_row_events at server startup.
Other than when performing upgrades of NDB Cluster Replication, log_bin_use_v1_row_events
is chiefly of interest when setting up replication conflict detection and resolution using NDB
$EPOCH_TRANS() as the conflict detection function, which requires Version 2 binary log row events.
Thus, this variable and --ndb-log-transaction-id are not compatible.
Note
MySQL NDB Cluster 7.3 and higher use Version 2 binary log row events by
default. You should keep this mind when planning upgrades or downgrades, and
for setups using NDB Cluster Replication.
For more information, see Section 18.7.11, “NDB Cluster Replication Conflict Resolution”.
• log_slave_updates
Command-Line Format
--log-slave-updates[={OFF|ON}]

System Variable
log_slave_updates
Scope
Global
Dynamic
No
Type
Boolean
Default Value
OFF
Whether updates received by a replica from a replication source server should be logged to the replica's
own binary log.
Normally, a replica does not log to its own binary log any updates that are received from a source.
Enabling this variable causes the replica to write the updates performed by its replication SQL thread to
its own binary log. For this option to have any effect, the replica must also be started with the --log-
bin option to enable binary logging. See Section 17.1.4, “Replication and Binary Logging Options and
Variables”. A warning is issued if you enable log_slave_updates without also starting the server with
the --log-bin option.
log_slave_updates is enabled when you want to chain replication servers. For example, you might
want to set up replication servers using this arrangement:
A -> B -> C
Here, A serves as the source for the replica B, and B serves as the source for the replica C. For this to
work, B must be both a source and a replica. You must start both A and B with --log-bin to enable
binary logging, and B with log_slave_updates enabled so that updates received from A are logged by
B to its binary log.
• master_verify_checksum
Command-Line Format
--master-verify-checksum[={OFF|ON}]
System Variable
master_verify_checksum
Scope
Global
Dynamic
Yes
Type
Boolean
Default Value
OFF
Enabling this variable causes the source to verify events read from the binary log by examining
checksums, and to stop with an error in the event of a mismatch. master_verify_checksum is
disabled by default; in this case, the source uses the event length from the binary log to verify events, so
that only complete events are read from the binary log.
• max_binlog_cache_size
Command-Line Format
--max-binlog-cache-size=#
System Variable
max_binlog_cache_size
Scope
Global
Dynamic
Yes
Type
Integer
Default Value
18446744073709547520

Maximum Value
18446744073709547520
Unit
bytes
Block Size
4096
If a transaction requires more than this many bytes of memory, the server generates a Multi-
statement transaction required more than 'max_binlog_cache_size' bytes of
storage error. The minimum value is 4096. The maximum possible value is 16EB (exabytes). The
maximum recommended value is 4GB; this is due to the fact that MySQL currently cannot work with
binary log positions greater than 4GB.
max_binlog_cache_size sets the size for the transaction cache only; the upper limit for the statement
cache is governed by the max_binlog_stmt_cache_size system variable.
In MySQL 5.6, the visibility to sessions of max_binlog_cache_size matches that of the
binlog_cache_size system variable; in other words, changing its value effects only new sessions that
are started after the value is changed.
• max_binlog_size
Command-Line Format
--max-binlog-size=#
System Variable
max_binlog_size
Scope
Global
Dynamic
Yes
Type
Integer
Default Value
1073741824
Minimum Value
4096
Maximum Value
1073741824
Unit
bytes
Block Size
4096
If a write to the binary log causes the current log file size to exceed the value of this variable, the server
rotates the binary logs (closes the current file and opens the next one). The minimum value is 4096
bytes. The maximum and default value is 1GB.
A transaction is written in one chunk to the binary log, so it is never split between several binary logs.
Therefore, if you have big transactions, you might see binary log files larger than max_binlog_size.
If max_relay_log_size is 0, the value of max_binlog_size applies to relay logs as well.
• max_binlog_stmt_cache_size
Command-Line Format
--max-binlog-stmt-cache-size=#
System Variable
max_binlog_stmt_cache_size
Scope
Global
Dynamic
Yes
Type
Integer
Default Value
18446744073709547520

Maximum Value
18446744073709547520
Unit
bytes
Block Size
4096
If nontransactional statements within a transaction require more than this many bytes of memory, the
server generates an error. The minimum value is 4096. The maximum and default values are 4GB on
32-bit platforms and 16EB (exabytes) on 64-bit platforms.
max_binlog_stmt_cache_size sets the size for the statement cache only; the upper limit for the
transaction cache is governed exclusively by the max_binlog_cache_size system variable.
• sql_log_bin
System Variable
sql_log_bin
Scope
Session
Dynamic
Yes
Type
Boolean
Default Value
ON
This variable controls whether logging to the binary log is enabled for the current session (assuming
that the binary log itself is enabled). The default value is ON. To disable or enable binary logging for the
current session, set the session sql_log_bin variable to OFF or ON.
Set this variable to OFF for a session to temporarily disable binary logging while making changes to the
source you do not want replicated to the replica.
Setting the session value of this system variable is a restricted operation. The session user must have
privileges sufficient to set restricted session variables. See Section 5.1.8.1, “System Variable Privileges”.
It is not possible to set the session value of sql_log_bin within a transaction or subquery.
Setting this variable to OFF prevents GTIDs from being assigned to transactions in the binary log. If you
are using GTIDs for replication, this means that, even when binary logging is later enabled once again,
the GTIDs written into the log from this point do not account for any transactions that occurred in the
meantime—in effect, those transactions are lost.
As of MySQL 5.6.22, the global sql_log_bin variable is read only and cannot be modified. The global
scope is deprecated; expect it to be removed in a future MySQL release. Prior to 5.6.22, sql_log_bin
can be set as a global or session variable. Setting sql_log_bin globally is only detected when a
new session is started. Any sessions previously running are not impacted when setting sql_log_bin
globally.
Warning
Incorrect use of sql_log_bin with a global scope means any changes made in
an already running session are still being recorded to the binary log and therefore
replicated. Exercise extreme caution using sql_log_bin with a global scope as
the above situation could cause unexpected results including replication failure.
• sync_binlog

System Variable
sync_binlog
Scope
Global
Dynamic
Yes
Type
Integer
Default Value
0
Minimum Value
0
Maximum Value
4294967295
Controls how often the MySQL server synchronizes the binary log to disk.
• sync_binlog=0: Disables synchronization of the binary log to disk by the MySQL server. Instead,
the MySQL server relies on the operating system to flush the binary log to disk from time to time as it
does for any other file. This setting provides the best performance, but in the event of a power failure
or operating system crash, it is possible that the server has committed transactions that have not been
synchronized to the binary log.
• sync_binlog=1: Enables synchronization of the binary log to disk before transactions are
committed. This is the safest setting but can have a negative impact on performance due to
the increased number of disk writes. In the event of a power failure or operating system crash,
transactions that are missing from the binary log are only in a prepared state. This permits the
automatic recovery routine to roll back the transactions, which guarantees that no transaction is lost
from the binary log.
• sync_binlog=N, where N is a value other than 0 or 1: The binary log is synchronized to disk after
N binary log commit groups have been collected. In the event of a power failure or operating system
crash, it is possible that the server has committed transactions that have not been flushed to the
binary log. This setting can have a negative impact on performance due to the increased number of
disk writes. A higher value improves performance, but with an increased risk of data loss.
For the greatest possible durability and consistency in a replication setup that uses InnoDB with
transactions, use these settings:
• sync_binlog=1.
• innodb_flush_log_at_trx_commit=1.
Caution
Many operating systems and some disk hardware fool the flush-to-disk operation.
They may tell mysqld that the flush has taken place, even though it has not.
In this case, the durability of transactions is not guaranteed even with the
recommended settings, and in the worst case, a power outage can corrupt
InnoDB data. Using a battery-backed disk cache in the SCSI disk controller or in
the disk itself speeds up file flushes, and makes the operation safer. You can also
try to disable the caching of disk writes in hardware caches.

#### 17.1.4.5 Global Transaction ID Options and Variables

• System Variables Used with GTID Replication
The MySQL Server system variables described in this section are used to monitor and control Global
Transaction Identifiers (GTIDs). For additional information, see Section 17.1.3, “Replication with Global
Transaction Identifiers”.

System Variables Used with GTID Replication
The following system variables are used with GTID-based replication:
• binlog_gtid_simple_recovery
Command-Line Format
--binlog-gtid-simple-recovery[={OFF|
ON}]
Introduced
5.6.23
System Variable
binlog_gtid_simple_recovery
Scope
Global
Dynamic
No
Type
Boolean
Default Value
OFF
This variable controls how binary log files are iterated during the search for GTIDs when MySQL starts or
restarts. In MySQL version 5.6.21, this variable was added as simplified_binlog_gtid_recovery
and in MySQL version 5.6.23 it was renamed to binlog_gtid_simple_recovery.
When binlog_gtid_simple_recovery=FALSE, the iteration starts from the newest file to initialize
gtid_executed, and starts from the oldest file to initialize gtid_purged. This process could take a
long time if you had a large number of binary log files without GTID events, for example created when
gtid_mode=OFF.
When binlog_gtid_simple_recovery=TRUE, the server does not open more than two binary logs
when iterating to populate gtid_purged and gtid_executed, either during server restart or when
binary logs are being purged.
Note
If this option is enabled, gtid_executed and gtid_purged may be initialized
incorrectly in the following situations:
• Some binary logs were generated when gtid_mode was ON, but gtid_mode
was OFF for the newest binary log.
• A SET GTID_PURGED statement was issued after the oldest existing binary log
was generated.
If an incorrect GTID set is computed in either situation, it remains incorrect even if
the server is later restarted, regardless of the value of this option.
• enforce_gtid_consistency
Command-Line Format
--enforce-gtid-consistency[=value]
System Variable
enforce_gtid_consistency
Scope
Global
Dynamic
No
Type
Boolean
Default Value
OFF

When this variable is true, the server enforces GTID consistency by allowing execution of only those
statements that can be logged in a transactionally safe manner. You must enable GTID consistency
(by enabling enforce_gtid_consistency) before you can start the server with gtid_mode=ON;
otherwise, enabling GTID mode fails with an error. You can (and should) enable GTID consistency prior
to using gtid_mode, in order to test whether the system is ready to use GTIDs.
Since only transactionally safe statements can be logged when enforce_gtid_consistency is true,
it follows that the operations listed here cannot be used when this is the case:
• CREATE TABLE ... SELECT statements
• CREATE TEMPORARY TABLE statements inside transactions
• Transactions or statements that update both transactional and nontransactional tables.
This variable is read-only at runtime and must be set at server startup.
Nontransactional DML statements involving temporary tables are allowed when using
binlog_format=ROW, as long as any nontransactional tables affected by the statements are temporary
tables (Bug #14272672).
In MySQL 5.6, it is possible but not recommended to run mysql_upgrade on a server where
gtid_mode=ON, since the MySQL system tables use the MyISAM storage engine, which is
nontransactional.
This option allows single statements updating nontransactional tables, which is intended chiefly for use
with programs such as mysql_install_db and mysql_upgrade. (Bug #14722659)
• gtid_executed
System Variable
gtid_executed
Scope
Global, Session
Dynamic
No
Type
String

Unit
set of GTIDs
When used with global scope, this variable contains a representation of the set of all transactions that
are logged in the binary log. This is the same as the value of the Executed_Gtid_Set column in the
output of SHOW MASTER STATUS and SHOW SLAVE STATUS.
When used with session scope, this variable contains a representation of the set of transactions that are
written to the cache in the current session.
The set of transactions that can be found in the binary logs at any given time is equal to
GTID_SUBTRACT(@@GLOBAL.gtid_executed, @@GLOBAL.gtid_purged); that is, to all
transactions in the binary log that have not yet been purged.
When the server starts, @@GLOBAL.gtid_executed is initialized to the union of the following two sets:
• The GTIDs listed in the Previous_gtids_log_event of the newest binary log
• The GTIDs found in every Gtid_log_event in the newest binary log.
Thereafter, GTIDs are added to the set as transactions are executed.
Issuing RESET MASTER causes the global value (but not the session value) of this variable to be reset to
an empty string. GTIDs are not otherwise removed from this set other than when the set is cleared due
to RESET MASTER. The set is also cleared if the server is shut down and all binary logs are removed.
• gtid_mode
Command-Line Format
--gtid-mode=MODE
System Variable
gtid_mode
Scope
Global
Dynamic
No
Type
Enumeration
Default Value
OFF
Valid Values
OFF
UPGRADE_STEP_1
UPGRADE_STEP_2
ON
This variable specifies whether global transaction identifiers (GTIDs) are used to identify transactions.
This variable is read-only at runtime and must be set at server startup.
Starting the server with gtid_mode=ON requires that the server also be started with the --log-bin, --
log-slave-updates, and --enforce-gtid-consistency options.
Setting this option to OFF when there are GTIDs in the binary log or in the relay log, or to ON when there
remain anonymous transactions to be executed, causes an error.
Important
This option does not employ boolean values; its values are in fact enumerated.
You should not attempt to use numeric values when setting this option, as

these may lead to unexpected results. The values UPGRADE_STEP_1 and
UPGRADE_STEP_2 are reserved for future use, but currently are not supported
in production; if you set gtid_mode to either of these two values, the server
refuses to start.
The values of gtid_purged and gtid_executed are not persistent while gtid_mode=off.
Therefore, after changing gtid_mode to OFF, once all binary logs containing GTIDs are purged, the
values of these variables are lost.
• gtid_next
System Variable
gtid_next
Scope
Session
Dynamic
Yes
Type
Enumeration
Default Value
AUTOMATIC
Valid Values
AUTOMATIC
ANONYMOUS
UUID:NUMBER
This variable is used to specify whether and how the next GTID is obtained.
Setting the session value of this system variable is a restricted operation. The session user must have
privileges sufficient to set restricted session variables. See Section 5.1.8.1, “System Variable Privileges”.
gtid_next can take any of the following values:
• AUTOMATIC: Use the next automatically-generated global transaction ID.
• ANONYMOUS: Transactions do not have global identifiers, and are identified by file and position only.
• A global transaction ID in UUID:NUMBER format.
Setting this variable has no effect if gtid_mode is OFF.
Prior to MySQL 5.6.20, when GTIDs were enabled but gtid_next was not AUTOMATIC, DROP TABLE
did not work correctly when used on a combination of nontemporary tables with temporary tables, or
of temporary tables using transactional storage engines with temporary tables using nontransactional
storage engines. In MySQL 5.6.20 and higher, DROP TABLE or DROP TEMPORARY TABLE fails with an
explicit error when used with either of these combinations of tables. (Bug #17620053)
In MySQL 5.6.11 only, you cannot execute any of the statements CHANGE MASTER TO, START SLAVE,
STOP SLAVE, REPAIR TABLE, OPTIMIZE TABLE, ANALYZE TABLE, CHECK TABLE, CREATE
SERVER, ALTER SERVER, DROP SERVER, CACHE INDEX, LOAD INDEX INTO CACHE, FLUSH, or
RESET when gtid_next is set to any value other than AUTOMATIC; in such cases, the statement fails
with an error. Such statements are not disallowed in MySQL 5.6.12 and later. (Bug #16062608, Bug
#16715809, Bug #69045)
• gtid_owned
System Variable
gtid_owned
Scope
Global, Session

Dynamic
No
Type
String
Unit
set of GTIDs
This read-only variable holds a list whose contents depend on its scope. When used with session scope,
the list holds all GTIDs that are owned by this client; when used with global scope, it holds a list of all
GTIDs along with their owners.
• gtid_purged
System Variable
gtid_purged
Scope
Global
Dynamic
Yes
Type
String
Unit
set of GTIDs
The set of all transactions that have been purged from the binary log. This is a subset of the set of
transactions in gtid_executed.
When the server starts, the global value of gtid_purged is initialized to the set of GTIDs contained by
the Previous_gtid_log_event of the oldest binary log. When a binary log is purged, gtid_purged
is re-read from the binary log that has now become the oldest one.
To update the value of this variable, gtid_mode must be ON, gtid_executed must be the empty
string, and therefore gtid_purged is also the empty string. This can occur either when replication has
not been started previously, or when replication was not previously using GTIDs.
After executing SET gtid_purged, you should note down the current binary log file name, which can
be checked using SHOW MASTER STATUS. If the server is restarted before this file has been purged,
then you should use binlog_gtid_simple_recovery=0 (the default in 5.6) to avoid gtid_purged
or gtid_executed being computed incorrectly.
Issuing RESET MASTER causes the value of this variable to be reset to an empty string.
• simplified_binlog_gtid_recovery
Command-Line Format
--simplified-binlog-gtid-
recovery[={OFF|ON}]
Introduced
5.6.21
Deprecated
5.6.23
System Variable
simplified_binlog_gtid_recovery
Scope
Global
Dynamic
No
Type
Boolean
Default Value
OFF
This option is deprecated; expect it to be removed in a future MySQL release. Use the
binlog_gtid_simple_recovery variable to control how MySQL iterates through binary log files after

### 17.1.5 Common Replication Administration Tasks

Once replication has been started it should execute without requiring much regular administration.
Depending on your replication environment, you should check the replication status of each slave
periodically, daily, or even more frequently.

#### 17.1.5.1 Checking Replication Status

The most common task when managing a replication process is to ensure that replication is taking place
and that there have been no errors between the slave and the source. The primary statement for this is
SHOW SLAVE STATUS, which you must execute on each slave:
mysql> SHOW SLAVE STATUS\G
*************************** 1. row ***************************
               Slave_IO_State: Waiting for master to send event
                  Master_Host: source1
                  Master_User: root
                  Master_Port: 3306
                Connect_Retry: 60
              Master_Log_File: mysql-bin.000004
          Read_Master_Log_Pos: 931
               Relay_Log_File: slave1-relay-bin.000056
                Relay_Log_Pos: 950
        Relay_Master_Log_File: mysql-bin.000004
             Slave_IO_Running: Yes
            Slave_SQL_Running: Yes
              Replicate_Do_DB:
          Replicate_Ignore_DB:
           Replicate_Do_Table:
       Replicate_Ignore_Table:
      Replicate_Wild_Do_Table:
  Replicate_Wild_Ignore_Table:
                   Last_Errno: 0
                   Last_Error:
                 Skip_Counter: 0
          Exec_Master_Log_Pos: 931
              Relay_Log_Space: 1365
              Until_Condition: None
               Until_Log_File:
                Until_Log_Pos: 0
           Master_SSL_Allowed: No
           Master_SSL_CA_File:
           Master_SSL_CA_Path:
              Master_SSL_Cert:
            Master_SSL_Cipher:
               Master_SSL_Key:
        Seconds_Behind_Master: 0
Master_SSL_Verify_Server_Cert: No
                Last_IO_Errno: 0
                Last_IO_Error:
               Last_SQL_Errno: 0
               Last_SQL_Error:
  Replicate_Ignore_Server_Ids: 0
The key fields from the status report to examine are:
• Slave_IO_State: The current status of the slave. See Section 8.14.7, “Replication Replica I/O Thread
States”, and Section 8.14.8, “Replication Replica SQL Thread States”, for more information.
• Slave_IO_Running: Whether the I/O thread for reading the source's binary log is running. Normally,
you want this to be Yes unless you have not yet started replication or have explicitly stopped it with STOP
SLAVE.

• Slave_SQL_Running: Whether the SQL thread for executing events in the relay log is running. As with
the I/O thread, this should normally be Yes.
• Last_IO_Error, Last_SQL_Error: The last errors registered by the I/O and SQL threads when
processing the relay log. Ideally these should be blank, indicating no errors.
• Seconds_Behind_Master: The number of seconds that the slave SQL thread is behind processing the
source's binary log. A high number (or an increasing one) can indicate that the slave is unable to handle
events from the source in a timely fashion.
A value of 0 for Seconds_Behind_Master can usually be interpreted as meaning that the slave has
caught up with the source, but there are some cases where this is not strictly true. For example, this can
occur if the network connection between source and slave is broken but the slave I/O thread has not yet
noticed this—that is, slave_net_timeout has not yet elapsed.
It is also possible that transient values for Seconds_Behind_Master may not reflect the situation
accurately. When the slave SQL thread has caught up on I/O, Seconds_Behind_Master displays 0;
but when the slave I/O thread is still queuing up a new event, Seconds_Behind_Master may show
a large value until the SQL thread finishes executing the new event. This is especially likely when the
events have old timestamps; in such cases, if you execute SHOW SLAVE STATUS several times in
a relatively short period, you may see this value change back and forth repeatedly between 0 and a
relatively large value.
Several pairs of fields provide information about the progress of the slave in reading events from the
source's binary log and processing them in the relay log:
• (Master_Log_file, Read_Master_Log_Pos): Coordinates in the source's binary log indicating how
far the slave I/O thread has read events from that log.
• (Relay_Master_Log_File, Exec_Master_Log_Pos): Coordinates in the source's binary log
indicating how far the slave SQL thread has executed events received from that log.
• (Relay_Log_File, Relay_Log_Pos): Coordinates in the slave relay log indicating how far the
slave SQL thread has executed the relay log. These correspond to the preceding coordinates, but are
expressed in the replica's relay log coordinates rather than the source's binary log coordinates.
The SHOW STATUS statement also provides some information relating specifically to replication slaves. The
replication heartbeat information displayed by SHOW STATUS lets you check that the replication connection
is active even if the source has not sent events to the slave recently. The source sends a heartbeat signal
to a slave if there are no updates to, and no unsent events in, the binary log for a longer period than the
heartbeat interval. The MASTER_HEARTBEAT_PERIOD setting on the source (set by the CHANGE MASTER
TO statement) specifies the frequency of the heartbeat, which defaults to half of the connection timeout
interval for the slave (slave_net_timeout). The Slave_last_heartbeat variable for SHOW STATUS
shows when the replication slave last received a heartbeat signal.
On the source, you can check the status of connected slaves using SHOW PROCESSLIST to examine the
list of running processes. Slave connections have Binlog Dump in the Command field:
mysql> SHOW PROCESSLIST \G;
*************************** 4. row ***************************
     Id: 10
   User: root
   Host: slave1:58371
     db: NULL
Command: Binlog Dump
   Time: 777
  State: Has sent all binlog to slave; waiting for binlog to be updated
   Info: NULL
