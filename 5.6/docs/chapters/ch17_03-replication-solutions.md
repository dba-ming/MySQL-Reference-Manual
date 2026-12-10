# 17.3 Replication Solutions

> Chapter: Chapter 17 Replication | Source PDF pages: 2552–2572

If the --replicate-ignore-db = db1 option on the replica is necessary, and the use of statement-
based (or mixed) binary logging format on the source is also necessary, the results can be made
consistent by omitting the database name from the INSERT statement and relying on a USE statement
instead, as follows:
USE db1;
CREATE TABLE t2 LIKE t1;
USE db2;
INSERT INTO t3 VALUES (1);
In this case, the replica always evaluates the INSERT statement based on the database db2. Whether the
operation is logged in statement-based or row-based binary format, the results remain the same.

## 17.3 Replication Solutions

Replication can be used in many different environments for a range of purposes. This section provides
general notes and advice on using replication for specific solution types.
For information on using replication in a backup environment, including notes on the setup, backup
procedure, and files to back up, see Section 17.3.1, “Using Replication for Backups”.
For advice and tips on using different storage engines on the source and replicas, see Section 17.3.3,
“Using Replication with Different Source and Replica Storage Engines”.
Using replication as a scale-out solution requires some changes in the logic and operation of applications
that use the solution. See Section 17.3.4, “Using Replication for Scale-Out”.
For performance or data distribution reasons, you may want to replicate different databases to different
replicas. See Section 17.3.5, “Replicating Different Databases to Different Replicas”
As the number of replicas increases, the load on the source can increase and lead to reduced performance
(because of the need to replicate the binary log to each replica). For tips on improving your replication
performance, including using a single secondary server as a replication source server, see Section 17.3.6,
“Improving Replication Performance”.
For guidance on switching sources, or converting replicas into sources as part of an emergency failover
solution, see Section 17.3.7, “Switching Sources During Failover”.
To secure your replication communication, you can encrypt the communication channel. For step-by-step
instructions, see Section 17.3.8, “Setting Up Replication to Use Encrypted Connections”.

### 17.3.1 Using Replication for Backups

To use replication as a backup solution, replicate data from the source to a replica, and then back up the
replica. The replica can be paused and shut down without affecting the running operation of the source,
so you can produce an effective snapshot of “live” data that would otherwise require the source to be shut
down.
How you back up a database depends on its size and whether you are backing up only the data, or the
data and the replica state so that you can rebuild the replica in the event of failure. There are therefore two
choices:
• If you are using replication as a solution to enable you to back up the data on the source, and the size of
your database is not too large, the mysqldump tool may be suitable. See Section 17.3.1.1, “Backing Up
a Replica Using mysqldump”.

• For larger databases, where mysqldump would be impractical or inefficient, you can back up the raw
data files instead. Using the raw data files option also means that you can back up the binary and relay
logs that enable you to recreate the replica in the event of a replica failure. For more information, see
Section 17.3.1.2, “Backing Up Raw Data from a Replica”.
Another backup strategy, which can be used for either source or replica servers, is to put the server in a
read-only state. The backup is performed against the read-only server, which then is changed back to its
usual read/write operational status. See Section 17.3.1.3, “Backing Up a Source or Replica by Making It
Read Only”.

#### 17.3.1.1 Backing Up a Replica Using mysqldump

Using mysqldump to create a copy of a database enables you to capture all of the data in the database
in a format that enables the information to be imported into another instance of MySQL Server (see
Section 4.5.4, “mysqldump — A Database Backup Program”). Because the format of the information is
SQL statements, the file can easily be distributed and applied to running servers in the event that you need
access to the data in an emergency. However, if the size of your data set is very large, mysqldump may
be impractical.
When using mysqldump, you should stop replication on the replica before starting the dump process to
ensure that the dump contains a consistent set of data:
1. Stop the replica from processing requests. You can stop replication completely on the replica using
mysqladmin:
$> mysqladmin stop-slave
Alternatively, you can stop only the replication SQL thread to pause event execution:
$> mysql -e 'STOP SLAVE SQL_THREAD;'
This enables the replica to continue to receive data change events from the source's binary log and
store them in the relay logs using the I/O thread, but prevents the replica from executing these events
and changing its data. Within busy replication environments, permitting the I/O thread to run during
backup may speed up the catch-up process when you restart the replication SQL thread.
2. Run mysqldump to dump your databases. You may either dump all databases or select databases to
be dumped. For example, to dump all databases:
$> mysqldump --all-databases > fulldb.dump
3. Once the dump has completed, start replication operations again:
$> mysqladmin start-slave
In the preceding example, you may want to add login credentials (user name, password) to the commands,
and bundle the process up into a script that you can run automatically each day.
If you use this approach, make sure you monitor the replication process to ensure that the time taken
to run the backup does not affect the replica's ability to keep up with events from the source. See
Section 17.1.5.1, “Checking Replication Status”. If the replica is unable to keep up, you may want to add
another replica and distribute the backup process. For an example of how to configure this scenario, see
Section 17.3.5, “Replicating Different Databases to Different Replicas”.

#### 17.3.1.2 Backing Up Raw Data from a Replica

To guarantee the integrity of the files that are copied, backing up the raw data files on your replica should
take place while the replica server is shut down. If the MySQL server is still running, background tasks may

still be updating the database files, particularly those involving storage engines with background processes
such as InnoDB. With InnoDB, these problems should be resolved during crash recovery, but since the
replica server can be shut down during the backup process without affecting the execution of the source it
makes sense to take advantage of this capability.
To shut down the server and back up the files:
1. Shut down the replica MySQL server:
$> mysqladmin shutdown
2. Copy the data files. You can use any suitable copying or archive utility, including cp, tar or WinZip.
For example, assuming that the data directory is located under the current directory, you can archive
the entire directory as follows:
$> tar cf /tmp/dbbackup.tar ./data
3. Start the MySQL server again. Under Unix:
$> mysqld_safe &
Under Windows:
C:\> "C:\Program Files\MySQL\MySQL Server 5.6\bin\mysqld"
Normally you should back up the entire data directory for the replica MySQL server. If you want to be able
to restore the data and operate as a replica (for example, in the event of failure of the replica), then in
addition to the replica's data, you should also back up the replication metadata repositories, and the relay
log files. These files are needed to resume replication after you restore the replica's data.
If you lose the relay logs but still have the relay-log.info file, you can check it to determine how far
the SQL thread has executed in the source's binary logs. Then you can use CHANGE MASTER TO with the
MASTER_LOG_FILE and MASTER_LOG_POS options to tell the replica to re-read the binary logs from that
point. This requires that the binary logs still exist on the replication source server.
If your replica is replicating LOAD DATA statements, you should also back up any SQL_LOAD-* files
that exist in the directory that the replica uses for this purpose. The replica needs these files to resume
replication of any interrupted LOAD DATA operations. The location of this directory is the value of the
slave_load_tmpdir system variable. If the server was not started with that variable set, the directory
location is the value of the tmpdir system variable.

#### 17.3.1.3 Backing Up a Source or Replica by Making It Read Only

It is possible to back up either source or replica servers in a replication setup by acquiring a global read
lock and manipulating the read_only system variable to change the read-only state of the server to be
backed up:
1. Make the server read-only, so that it processes only retrievals and blocks updates.
2. Perform the backup.
3. Change the server back to its normal read/write state.
Note
The instructions in this section place the server to be backed up in a state that is
safe for backup methods that get the data from the server, such as mysqldump
(see Section 4.5.4, “mysqldump — A Database Backup Program”). You should not

attempt to use these instructions to make a binary backup by copying files directly
because the server may still have modified data cached in memory and not flushed
to disk.
The following instructions describe how to do this for a replication source server and for a replica. For both
scenarios discussed here, suppose that you have the following replication setup:
• A replication source server S1
• A replica server R1 that has S1 as its source
• A client C1 connected to S1
• A client C2 connected to R1
In either scenario, the statements to acquire the global read lock and manipulate the read_only variable
are performed on the server to be backed up and do not propagate to any replicas of that server.
Scenario 1: Backup with a Read-Only Source
Put the source S1 in a read-only state by executing these statements on it:
mysql> FLUSH TABLES WITH READ LOCK;
mysql> SET GLOBAL read_only = ON;
While S1 is in a read-only state, the following properties are true:
• Requests for updates sent by C1 to S1 block because the server is in read-only mode.
• Requests for query results sent by C1 to S1 succeed.
• Making a backup on S1 is safe.
• Making a backup on R1 is not safe. This server is still running, and might be processing the binary log or
update requests coming from client C2.
While S1 is read only, perform the backup. For example, you can use mysqldump.
After the backup operation on S1 completes, restore S1 to its normal operational state by executing these
statements:
mysql> SET GLOBAL read_only = OFF;
mysql> UNLOCK TABLES;
Although performing the backup on S1 is safe (as far as the backup is concerned), it is not optimal for
performance because clients of S1 are blocked from executing updates.
This strategy applies to backing up a source server in a replication setup, but can also be used for a single
server in a nonreplication setting.
Scenario 2: Backup with a Read-Only Replica
Put the replica R1 in a read-only state by executing these statements on it:
mysql> FLUSH TABLES WITH READ LOCK;
mysql> SET GLOBAL read_only = ON;
While R1 is in a read-only state, the following properties are true:

• The source S1 continues to operate, so making a backup on S1 is not safe.
• The replica R1 is stopped, so making a backup on R1 is safe.
These properties provide the basis for a popular backup scenario: Having one replica busy performing a
backup for a while is not a problem because it does not affect the entire network, and the system is still
running during the backup. In particular, clients can still perform updates on the replication source server,
which remains unaffected by backup activity on the replica.
While R1 is read only, perform the backup. For example, you can use mysqldump.
After the backup operation on R1 completes, restore R1 to its normal operational state by executing these
statements:
mysql> SET GLOBAL read_only = OFF;
mysql> UNLOCK TABLES;
After the replica is restored to normal operation, it again synchronizes to the source by catching up with
any outstanding updates from the binary log of the source.

### 17.3.2 Handling an Unexpected Halt of a Replica Server

In order for replication to be resilient to unexpected halts of the server (sometimes described as crash-
safe) it must be possible for the replica to recover its state before halting. This section describes the impact
of an unexpected halt of a replica during replication and how to configure a replica for the best chance of
recovery to continue replication.
After an unexpected halt of a replica, upon restart the replica's SQL thread must recover which
transactions have been executed already. The information required for recovery is stored in the replica's
applier metadata repository. In older MySQL Server versions, this log could only be created as a file in
the data directory that was updated after the transaction had been applied. This held the risk of losing
synchrony with the source depending at which stage of processing a transaction the replica halted, or
even corruption of the file itself. In MySQL 5.6 you can instead use an InnoDB table to store the applier
metadata repository. By using this transactional storage engine the information is always recoverable upon
restart. As a table, updates to the applier metadata repository are committed together with the transactions,
meaning that the replica's progress information recorded in that repository is always consistent with what
has been applied to the database, even in the event of an unexpected server halt.
To configure MySQL 5.6 to store the applier metadata repository as an InnoDB table, set the system
variable relay_log_info_repository to TABLE. The server then stores information required for
the recovery of the replication SQL thread in the mysql.slave_relay_log_info table. For further
information on the replication metadata repositories, see Section 17.2.2, “Relay Log and Replication
Metadata Repositories”.
Exactly how a replica recovers from an unexpected halt is influenced by the chosen method of
replication, whether the replica is single-threaded or multithreaded, the setting of variables such as
relay_log_recovery, and whether features such as MASTER_AUTO_POSITION are being used.
The following table shows the impact of these different factors on how a single-threaded replica recovers
from an unexpected halt.
Table 17.1 Factors Influencing Single-threaded Replica Recovery
GTID
MASTER_AUTO_POSITION
relay_log_recovery
relay_log_info_repository
Crash type
Recovery
guaranteed
Relay log
impact
OFF
Not relevant
1
TABLE
Server
Yes
Lost

GTID
MASTER_AUTO_POSITION
relay_log_recovery
relay_log_info_repository
Crash type
Recovery
guaranteed
Relay log
impact
OFF
Not relevant
1
Any
OS
No
Lost
OFF
Not relevant
0
TABLE
Server
Yes
Remains
OFF
Not relevant
0
TABLE
OS
No
Remains
ON
ON
1
Not relevant
Not relevant
Yes
Lost
ON
OFF
0
TABLE
Server
Yes
Remains
ON
OFF
0
Any
OS
No
Remains
As the table shows, when using a single-threaded replica the following configurations are most resilient to
unexpected halts:
• When using GTIDs and MASTER_AUTO_POSITION, set relay_log_recovery=1. With this
configuration the setting of relay_log_info_repository and other variables does not impact on
recovery. Note that to guarantee recovery, sync_binlog=1 must also be set on the replica, so that the
replica's binary log is synchronized to disk at each write. Otherwise, committed transactions might not be
present in the replica's binary log.
• When using file position based replication, set relay_log_recovery=1 and
relay_log_info_repository=TABLE.
Note
During recovery the relay log is lost.
The following table shows the impact of these different factors on how a multithreaded replica recovers
from an unexpected halt.
Table 17.2 Factors Influencing Multithreaded Replica Recovery
GTID
sync_relay_log
MASTER_AUTO_POSITION
relay_log_recovery
relay_log_info_repository
Crash type Recovery
guaranteed
Relay log
impact
OFF
1
Not relevant 1
TABLE
Any
Yes
Lost
OFF
>1
Not relevant 1
TABLE
Server
Yes
Lost
OFF
>1
Not relevant 1
Any
OS
No
Lost
OFF
1
Not relevant 0
TABLE
Server
Yes
Remains
OFF
1
Not relevant 0
TABLE
OS
No
Remains
ON
Any
ON
1
Any
Any
Yes
Lost
ON
1
OFF
0
TABLE
Server
Yes
Remains
ON
1
OFF
0
Any
OS
No
Remains
As the table shows, when using a multithreaded replica the following configurations are most resilient to
unexpected halts:
• When using GTIDs and MASTER_AUTO_POSITION, set relay_log_recovery=1. With this
configuration the setting of relay_log_info_repository and other variables does not impact on
recovery.
• When using file position based replication, set relay_log_recovery=1, sync_relay_log=1, and
relay_log_info_repository=TABLE.

Note
During recovery the relay log is lost.
It is important to note the impact of sync_relay_log=1, which requires a write of to the relay log
per transaction. Although this setting is the most resilient to an unexpected halt, with at most one
unwritten transaction being lost, it also has the potential to greatly increase the load on storage. Without
sync_relay_log=1, the effect of an unexpected halt depends on how the relay log is handled by the
operating system. Also note that when relay_log_recovery=0, the next time the replica is started after
an unexpected halt the relay log is processed as part of recovery. After this process completes, the relay
log is deleted.
An unexpected halt of a multithreaded replica using the recommended file position based replication
configuration above may result in a relay log with transaction inconsistencies (gaps in the sequence of
transactions) caused by the unexpected halt. See Replication and Transaction Inconsistencies. In MySQL
5.7.13 and later, if the relay log recovery process encounters such transaction inconsistencies they are
filled and the recovery process continues automatically. In MySQL versions prior to MySQL 5.7.13, this
process is not automatic and requires starting the server with relay_log_recovery=0, starting the
replica with START SLAVE UNTIL SQL_AFTER_MTS_GAPS to fix any transaction inconsistencies and
then restarting the replica with relay_log_recovery=1.
When you are using multi-source replication and relay_log_recovery=1, after restarting due to an
unexpected halt all replication channels go through the relay log recovery process. Any inconsistencies
found in the relay log due to an unexpected halt of a multithreaded replica are filled.

### 17.3.3 Using Replication with Different Source and Replica Storage Engines

It does not matter for the replication process whether the source table on the replication source server and
the replicated table on the replica use different engine types. In fact, the default_storage_engine and
storage_engine system variables are not replicated.
This provides a number of benefits in the replication process in that you can take advantage of different
engine types for different replication scenarios. For example, in a typical scale-out scenario (see
Section 17.3.4, “Using Replication for Scale-Out”), you want to use InnoDB tables on the source to take
advantage of the transactional functionality, but use MyISAM on the replicas where transaction support is
not required because the data is only read. When using replication in a data-logging environment you may
want to use the Archive storage engine on the replica.
Configuring different engines on the source and replica depends on how you set up the initial replication
process:
• If you used mysqldump to create the database snapshot on your source, you could edit the dump file
text to change the engine type used on each table.
Another alternative for mysqldump is to disable engine types that you do not want to use on the
replica before using the dump to build the data on the replica. For example, you can add the --skip-
federated option on your replica to disable the FEDERATED engine. If a specific engine does not exist
for a table to be created, MySQL will use the default engine type, usually MyISAM. (This requires that the
NO_ENGINE_SUBSTITUTION SQL mode is not enabled.) If you want to disable additional engines in this
way, you may want to consider building a special binary to be used on the replica that only supports the
engines you want.
• If you are using raw data files (a binary backup) to set up the replica, you cannot change the initial table
format. Instead, use ALTER TABLE to change the table types after the replica has been started.

• For new source/replica replication setups where there are currently no tables on the source, avoid
specifying the engine type when creating new tables.
If you are already running a replication solution and want to convert your existing tables to another engine
type, follow these steps:
1. Stop the replica from running replication updates:
mysql> STOP SLAVE;
This enables you to change engine types without interruptions.
2. Execute an ALTER TABLE ... ENGINE='engine_type' for each table to be changed.
3. Start the replication process again:
mysql> START SLAVE;
Although the default_storage_engine variable is not replicated, be aware that CREATE TABLE and
ALTER TABLE statements that include the engine specification are correctly replicated to the replica. For
example, if you have a CSV table and you execute:
mysql> ALTER TABLE csvtable Engine='MyISAM';
The previous statement is replicated to the replica and the engine type on the replica is converted to
MyISAM, even if you have previously changed the table type on the replica to an engine other than
CSV. If you want to retain engine differences on the source and replica, you should be careful to use the
default_storage_engine variable on the source when creating a new table. For example, instead of:
mysql> CREATE TABLE tablea (columna int) Engine=MyISAM;
Use this format:
mysql> SET default_storage_engine=MyISAM;
mysql> CREATE TABLE tablea (columna int);
When replicated, the default_storage_engine variable is ignored, and the CREATE TABLE statement
executes on the replica using the replica's default engine.

### 17.3.4 Using Replication for Scale-Out

You can use replication as a scale-out solution; that is, where you want to split up the load of database
queries across multiple database servers, within some reasonable limitations.
Because replication works from the distribution of one source to one or more replicas, using replication
for scale-out works best in an environment where you have a high number of reads and low number of
writes/updates. Most websites fit into this category, where users are browsing the website, reading articles,
posts, or viewing products. Updates only occur during session management, or when making a purchase
or adding a comment/message to a forum.
Replication in this situation enables you to distribute the reads over the replicas, while still enabling your
web servers to communicate with the replication source server when a write is required. You can see
a sample replication layout for this scenario in Figure 17.1, “Using Replication to Improve Performance
During Scale-Out”.

Figure 17.1 Using Replication to Improve Performance During Scale-Out
If the part of your code that is responsible for database access has been properly abstracted/modularized,
converting it to run with a replicated setup should be very smooth and easy. Change the implementation of
your database access to send all writes to the source, and to send reads to either the source or a replica. If
your code does not have this level of abstraction, setting up a replicated system gives you the opportunity
and motivation to clean it up. Start by creating a wrapper library or module that implements the following
functions:

• safe_writer_connect()
• safe_reader_connect()
• safe_reader_statement()
• safe_writer_statement()
safe_ in each function name means that the function takes care of handling all error conditions. You can
use different names for the functions. The important thing is to have a unified interface for connecting for
reads, connecting for writes, doing a read, and doing a write.
Then convert your client code to use the wrapper library. This may be a painful and scary process at
first, but it pays off in the long run. All applications that use the approach just described are able to take
advantage of a source/replica configuration, even one involving multiple replicas. The code is much easier
to maintain, and adding troubleshooting options is trivial. You need modify only one or two functions (for
example, to log how long each statement took, or which statement among those issued gave you an error).
If you have written a lot of code, you may want to automate the conversion task by using the replace
utility that comes with standard MySQL distributions, or write your own conversion script. Ideally, your code
uses consistent programming style conventions. If not, then you are probably better off rewriting it anyway,
or at least going through and manually regularizing it to use a consistent style.

### 17.3.5 Replicating Different Databases to Different Replicas

There may be situations where you have a single source and want to replicate different databases to
different replicas. For example, you may want to distribute different sales data to different departments to
help spread the load during data analysis. A sample of this layout is shown in Figure 17.2, “Replicating
Databases to Separate Replicas”.
Figure 17.2 Replicating Databases to Separate Replicas
You can achieve this separation by configuring the source and replicas as normal, and then limiting
the binary log statements that each replica processes by using the --replicate-wild-do-table
configuration option on each replica.
Important
You should not use --replicate-do-db for this purpose when using statement-
based replication, since statement-based replication causes this option's effects
to vary according to the database that is currently selected. This applies to mixed-

format replication as well, since this enables some updates to be replicated using
the statement-based format.
However, it should be safe to use --replicate-do-db for this purpose if you are
using row-based replication only, since in this case the currently selected database
has no effect on the option's operation.
For example, to support the separation as shown in Figure 17.2, “Replicating Databases to Separate
Replicas”, you should configure each replica as follows, before executing START SLAVE:
• Replica 1 should use --replicate-wild-do-table=databaseA.%.
• Replica 2 should use --replicate-wild-do-table=databaseB.%.
• Replica 3 should use --replicate-wild-do-table=databaseC.%.
Each replica in this configuration receives the entire binary log from the source, but executes only those
events from the binary log that apply to the databases and tables included by the --replicate-wild-
do-table option in effect on that replica.
If you have data that must be synchronized to the replicas before replication starts, you have a number of
choices:
• Synchronize all the data to each replica, and delete the databases, tables, or both that you do not want
to keep.
• Use mysqldump to create a separate dump file for each database and load the appropriate dump file on
each replica.
• Use a raw data file dump and include only the specific files and databases that you need for each
replica.
Note
This does not work with InnoDB databases unless you use
innodb_file_per_table.

### 17.3.6 Improving Replication Performance

As the number of replicas connecting to a replication source server increases, the load, although minimal,
also increases, as each replica uses a client connection to the source. Also, as each replica must receive
a full copy of the source's binary log, the network load on the source may also increase and create a
bottleneck.
If you are using a large number of replicas connected to one source, and that source is also busy
processing requests (for example, as part of a scale-out solution), then you may want to improve the
performance of the replication process.
One way to improve the performance of the replication process is to create a deeper replication structure
that enables the source to replicate to only one replica, and for the remaining replicas to connect to
this primary replica for their individual replication requirements. A sample of this structure is shown in
Figure 17.3, “Using an Additional Replication Source to Improve Performance”.

Figure 17.3 Using an Additional Replication Source to Improve Performance
For this to work, you must configure the MySQL instances as follows:
• Source 1 is the primary source where all changes and updates are written to the database. Binary
logging should be enabled on this machine.
• Source 2 is the replica to Source 1 that provides the replication functionality to the remainder of the
replicas in the replication structure. Source 2 is the only machine permitted to connect to Source 1.
Source 2 also has binary logging enabled, and the log_slave_updates system variable enabled so
that replication instructions from Source 1 are also written to Source 2's binary log so that they can then
be replicated to the true replicas.
• Replica 1, Replica 2, and Replica 3 act as replicas to Source 2, and replicate the information from
Source 2, which actually consists of the updates logged on Source 1.
The above solution reduces the client load and the network interface load on the primary source, which
should improve the overall performance of the primary source when used as a direct database solution.
If your replicas are having trouble keeping up with the replication process on the source, there are a
number of options available:
• If possible, put the relay logs and the data files on different physical drives. To do this, set the
relay_log system variable to specify the location of the relay log.
• If the replicas are significantly slower than the source, you may want to divide up the responsibility for
replicating different databases to different replicas. See Section 17.3.5, “Replicating Different Databases
to Different Replicas”.
• If your source makes use of transactions and you are not concerned about transaction support on your
replicas, use MyISAM or another nontransactional engine on the replicas. See Section 17.3.3, “Using
Replication with Different Source and Replica Storage Engines”.
• If your replicas are not acting as sources, and you have a potential solution in place to ensure that you
can bring up a source in the event of failure, then you can disable the log_slave_updates system
variable. This prevents “dumb” replicas from also logging events they have executed into their own
binary log.

### 17.3.7 Switching Sources During Failover

You can tell a replica to change to a new source using the CHANGE MASTER TO statement. The replica
does not check whether the databases on the source are compatible with those on the replica; it simply
begins reading and executing events from the specified coordinates in the new source's binary log. In a
failover situation, all the servers in the group are typically executing the same events from the same binary
log file, so changing the source of the events should not affect the structure or integrity of the database,
provided that you exercise care in making the change.
Replicas should be run with binary logging enabled (the --log-bin option), which is the default. If you are
not using GTIDs for replication, then the replicas should also be run with --log-slave-updates=OFF
(logging replica updates is the default). In this way, the replica is ready to become a source without
restarting the replica mysqld. Assume that you have the structure shown in Figure 17.4, “Redundancy
Using Replication, Initial Structure”.
Figure 17.4 Redundancy Using Replication, Initial Structure
In this diagram, the Source holds the source database, the Replica* hosts are replicas, and the Web
Client machines are issuing database reads and writes. Web clients that issue only reads (and would
normally be connected to the replicas) are not shown, as they do not need to switch to a new server
in the event of failure. For a more detailed example of a read/write scale-out replication structure, see
Section 17.3.4, “Using Replication for Scale-Out”.
Each MySQL replica (Replica 1, Replica 2, and Replica 3) is a replica running with binary logging
enabled, and with --log-slave-updates=OFF. Because updates received by a replica from the source

are not written to the binary log when --log-slave-updates=OFF is specified, the binary log on each
replica is initially empty. If for some reason Source becomes unavailable, you can pick one of the replicas
to become the new source. For example, if you pick Replica 1, all Web Clients should be redirected
to Replica 1, which writes the updates to its binary log. Replica 2 and Replica 3 should then
replicate from Replica 1.
The reason for running the replica with --log-slave-updates=OFF is to prevent replicas from receiving
updates twice in case you cause one of the replicas to become the new source. If Replica 1 has --
log-slave-updates enabled, which is the default, it writes any updates that it receives from Source in
its own binary log. This means that, when Replica 2 changes from Source to Replica 1 as its source,
it may receive updates from Replica 1 that it has already received from Source.
Make sure that all replicas have processed any statements in their relay log. On each replica, issue STOP
SLAVE IO_THREAD, then check the output of SHOW PROCESSLIST until you see Has read all relay
log. When this is true for all replicas, they can be reconfigured to the new setup. On the replica Replica
1 being promoted to become the source, issue STOP SLAVE and RESET MASTER.
On the other replicas Replica 2 and Replica 3, use STOP SLAVE and CHANGE MASTER TO
MASTER_HOST='Replica1' (where 'Replica1' represents the real host name of Replica 1). To
use CHANGE MASTER TO, add all information about how to connect to Replica 1 from Replica 2 or
Replica 3 (user, password, port). When issuing the statement in this scenario, there is no need to
specify the name of the Replica 1 binary log file or log position to read from, since the first binary log file
and position 4 are the defaults. Finally, execute START SLAVE on Replica 2 and Replica 3.
Once the new replication setup is in place, you need to tell each Web Client to direct its statements
to Replica 1. From that point on, all updates sent by Web Client to Replica 1 are written to the
binary log of Replica 1, which then contains every update sent to Replica 1 since Source became
unavailable.
The resulting server structure is shown in Figure 17.5, “Redundancy Using Replication, After Source
Failure”.

Figure 17.5 Redundancy Using Replication, After Source Failure
When Source becomes available again, you should make it a replica of Replica 1. To do this, issue
on Source the same CHANGE MASTER TO statement as that issued on Replica 2 and Replica 3
previously. Source then becomes a replica of Replica 1 and picks up the Web Client writes that it
missed while it was offline.
To make Source a source again, use the preceding procedure as if Replica 1 were unavailable and
Source were to be the new source. During this procedure, do not forget to run RESET MASTER on
Source before making Replica 1, Replica 2, and Replica 3 replicas of Source. If you fail to do
this, the replicas may pick up stale writes from the Web Client applications dating from before the point
at which Source became unavailable.
You should be aware that there is no synchronization between replicas, even when they share the same
source, and thus some replicas might be considerably ahead of others. This means that in some cases the
procedure outlined in the previous example might not work as expected. In practice, however, relay logs on
all replicas should be relatively close together.
One way to keep applications informed about the location of the source is to have a dynamic DNS entry for
the source host. With BIND, you can use nsupdate to update the DNS dynamically.

### 17.3.8 Setting Up Replication to Use Encrypted Connections

To use an encrypted connection for the transfer of the binary log required during replication, both the
source and the replica servers must support encrypted network connections. If either server does not
support encrypted connections (because it has not been compiled or configured for them), replication
through an encrypted connection is not possible.

Setting up encrypted connections for replication is similar to doing so for client/server connections.
You must obtain (or create) a suitable security certificate that you can use on the source, and a similar
certificate (from the same certificate authority) on each replica. You must also obtain suitable key files.
For more information on setting up a server and client for encrypted connections, see Section 6.3.1,
“Configuring MySQL to Use Encrypted Connections”.
To enable encrypted connections on the source, you must create or obtain suitable certificate and key files,
and then add the following configuration parameters to the source's configuration within the [mysqld]
section of the source's my.cnf file, changing the file names as necessary:
[mysqld]
ssl_ca=cacert.pem
ssl_cert=server-cert.pem
ssl_key=server-key.pem
The paths to the files may be relative or absolute; we recommend that you always use complete paths for
this purpose.
The configuration parameters are as follows:
• ssl_ca: The path name of the Certificate Authority (CA) certificate file. (--ssl-capath is similar but
specifies the path name of a directory of CA certificate files.)
• ssl_cert: The path name of the server public key certificate file. This certificate can be sent to the
client and authenticated against the CA certificate that it has.
• ssl_key: The path name of the server private key file.
To enable encrypted connections on the replica, use the CHANGE MASTER TO statement.
• To name the replica's certificate and SSL private key files using CHANGE MASTER TO, add the
appropriate MASTER_SSL_xxx options, like this:
    -> MASTER_SSL_CA = 'ca_file_name',
    -> MASTER_SSL_CAPATH = 'ca_directory_name',
    -> MASTER_SSL_CERT = 'cert_file_name',
    -> MASTER_SSL_KEY = 'key_file_name',
These options correspond to the --ssl-xxx options with the same names, as described in Command
Options for Encrypted Connections. For these options to take effect, MASTER_SSL=1 must also be set.
For a replication connection, specifying a value for either of MASTER_SSL_CA or MASTER_SSL_CAPATH
corresponds to setting --ssl-mode=VERIFY_CA. The connection attempt succeeds only if a valid
matching Certificate Authority (CA) certificate is found using the specified information.
• To activate host name identity verification, add the MASTER_SSL_VERIFY_SERVER_CERT option:
    -> MASTER_SSL_VERIFY_SERVER_CERT=1,
• After the source information has been updated, start the replication process on the replica, like this:
mysql> START SLAVE;
You can use the SHOW SLAVE STATUS statement to confirm that an encrypted connection was
established successfully.
• If you want to enforce the use of encrypted connections during replication, create a user with the
REPLICATION SLAVE privilege and use the REQUIRE SSL option for that user. For example:
mysql> CREATE USER 'repl'@'%.example.com' IDENTIFIED BY 'password';
mysql> GRANT REPLICATION SLAVE ON *.*

-> TO 'repl'@'%.example.com' REQUIRE SSL;
If you have an existing replication user account on the source, you can add REQUIRE SSL to it with this
statement:
mysql> GRANT USAGE ON *.*
    -> TO 'repl'@'%.example.com' REQUIRE SSL;

### 17.3.9 Semisynchronous Replication

In addition to the built-in asynchronous replication, MySQL 5.6 supports an interface to semisynchronous
replication that is implemented by plugins. This section discusses what semisynchronous replication is and
how it works. The following sections cover the administrative interface to semisynchronous replication and
how to install, configure, and monitor it.
MySQL replication by default is asynchronous. The source writes events to its binary log and replicas
request them when they are ready. The source does not know whether or when a replica has retrieved
and processed the transactions, and there is no guarantee that any event ever reaches any replica. With
asynchronous replication, if the source crashes, transactions that it has committed might not have been
transmitted to any replica. Failover from source to replica in this case might result in failover to a server
that is missing transactions relative to the source.
With fully synchronous replication, when a source commits a transaction, all replicas must also have
committed the transaction before the source returns to the session that performed the transaction.
Fully synchronous replication means failover from the source to any replica is possible at any time. The
drawback of fully synchronous replication is that there might be a lot of delay to complete a transaction.
Semisynchronous replication falls between asynchronous and fully synchronous replication. The source
waits until at least one replica has received and logged the events, and then commits the transaction. The
source does not wait for all replicas to acknowledge receipt, and it requires only an acknowledgement
from the replicas, not that the events have been fully executed and committed on the replica side.
Semisynchronous replication therefore guarantees that if the source crashes, all the transactions that it has
committed have been transmitted to at least one replica.
Important
With semisynchronous replication, if the source crashes and a failover to a replica is
carried out, the failed source should not be reused as the replication source server,
and should be discarded. It could have transactions that were not acknowledged by
any replica, which were therefore not committed before the failover.
The performance impact of semisynchronous replication compared to asynchronous replication is the
tradeoff for increased data integrity. The amount of slowdown is at least the TCP/IP roundtrip time to
send the commit to the replica and wait for the acknowledgment of receipt by the replica. This means that
semisynchronous replication works best for close servers communicating over fast networks, and worst for
distant servers communicating over slow networks. Semisynchronous replication also places a rate limit
on busy sessions by constraining the speed at which binary log events can be sent from source to replica.
When one user is too busy, this slows it down, which can be useful in some deployment situations.
Semisynchronous replication between a source and its replicas operates as follows:
• A replica indicates whether it is semisynchronous-capable when it connects to the source.
• If semisynchronous replication is enabled on the source side and there is at least one semisynchronous
replica, a thread that performs a transaction commit on the source blocks after the commit is done and
waits until at least one semisynchronous replica acknowledges that it has received all events for the
transaction, or until a timeout occurs.

• The replica acknowledges receipt of a transaction's events only after the events have been written to its
relay log and flushed to disk.
• If a timeout occurs without any replica having acknowledged the transaction, the source reverts to
asynchronous replication. When at least one semisynchronous replica catches up, the source returns to
semisynchronous replication.
• Semisynchronous replication must be enabled on both the source and replica sides. If semisynchronous
replication is disabled on the source, or enabled on the source but on no replicas, the source uses
asynchronous replication.
While the source is blocking (waiting for acknowledgment from a replica after having performed a commit),
it does not return to the session that performed the transaction. When the block ends, the source returns
to the session, which then can proceed to execute other statements. At this point, the transaction has
committed on the source side, and receipt of its events has been acknowledged by at least one replica.
Blocking also occurs after rollbacks that are written to the binary log, which occurs when a transaction that
modifies nontransactional tables is rolled back. The rolled-back transaction is logged even though it has
no effect for transactional tables because the modifications to the nontransactional tables cannot be rolled
back and must be sent to replicas.
For statements that do not occur in transactional context (that is, when no transaction has been started
with START TRANSACTION or SET autocommit = 0), autocommit is enabled and each statement
commits implicitly. With semisynchronous replication, the source blocks after committing each such
statement, just as it does for explicit transaction commits.

#### 17.3.9.1 Semisynchronous Replication Administrative Interface

The administrative interface to semisynchronous replication has several components:
• Two plugins implement semisynchronous capability. There is one plugin for the source side and one for
the replica side.
• System variables control plugin behavior. Some examples:
• rpl_semi_sync_master_enabled
Controls whether semisynchronous replication is enabled on the source. To enable or disable the
plugin, set this variable to 1 or 0, respectively. The default is 0 (off).
• rpl_semi_sync_master_timeout
A value in milliseconds that controls how long the source waits on a commit for acknowledgment from
a replica before timing out and reverting to asynchronous replication. The default value is 10000 (10
seconds).
• rpl_semi_sync_slave_enabled
Similar to rpl_semi_sync_master_enabled, but controls the replica plugin.
All rpl_semi_sync_xxx system variables are described at Section 17.1.4.2, “Replication Source
Options and Variables”.
• Status variables enable semisynchronous replication monitoring. Some examples:
• Rpl_semi_sync_master_clients
The number of semisynchronous replicas.

• Rpl_semi_sync_master_status
Whether semisynchronous replication currently is operational on the source. The value is 1 if the
plugin has been enabled and a commit acknowledgment has not occurred. It is 0 if the plugin is not
enabled or the source has fallen back to asynchronous replication due to commit acknowledgment
timeout.
• Rpl_semi_sync_master_no_tx
The number of commits that were not acknowledged successfully by a replica.
• Rpl_semi_sync_master_yes_tx
The number of commits that were acknowledged successfully by a replica.
• Rpl_semi_sync_slave_status
Whether semisynchronous replication currently is operational on the replica. This is 1 if the plugin has
been enabled and the replication I/O thread is running, 0 otherwise.
All Rpl_semi_sync_xxx status variables are described at Section 5.1.9, “Server Status Variables”.
The system and status variables are available only if the appropriate source or replica plugin has been
installed with INSTALL PLUGIN.

#### 17.3.9.2 Semisynchronous Replication Installation and Configuration

Semisynchronous replication is implemented using plugins, so the plugins must be installed into the server
to make them available. After a plugin has been installed, you control it by means of the system variables
associated with it. These system variables are unavailable until the associated plugin has been installed.
This section describes how to install the semisynchronous replication plugins. For general information
about installing plugins, see Section 5.5.1, “Installing and Uninstalling Plugins”.
To use semisynchronous replication, the following requirements must be satisfied:
• The capability of installing plugins requires a MySQL server that supports dynamic loading. To verify
this, check that the value of the have_dynamic_loading system variable is YES. Binary distributions
should support dynamic loading.
• Replication must already be working, see Section 17.1, “Replication Configuration”.
To set up semisynchronous replication, use the following instructions. The INSTALL PLUGIN, SET
GLOBAL, STOP SLAVE, and START SLAVE statements mentioned here require the SUPER privilege.
MySQL distributions include semisynchronous replication plugin files for the source side and the replica
side.
To be usable by a source or replica server, the appropriate plugin library file must be located in the MySQL
plugin directory (the directory named by the plugin_dir system variable). If necessary, configure the
plugin directory location by setting the value of plugin_dir at server startup.
The plugin library file base names are semisync_master and semisync_slave. The file name suffix
differs per platform (for example, .so for Unix and Unix-like systems, .dll for Windows).
The source plugin library file must be present in the plugin directory of the source server. The replica plugin
library file must be present in the plugin directory of each replica server.

To load the plugins, use the INSTALL PLUGIN statement on the source and on each replica that is to be
semisynchronous, adjusting the .so suffix for your platform as necessary.
On the source:
INSTALL PLUGIN rpl_semi_sync_master SONAME 'semisync_master.so';
On each replica:
INSTALL PLUGIN rpl_semi_sync_slave SONAME 'semisync_slave.so';
If an attempt to install a plugin results in an error on Linux similar to that shown here, you must install
libimf:
mysql> INSTALL PLUGIN rpl_semi_sync_master SONAME 'semisync_master.so';
ERROR 1126 (HY000): Can't open shared library
'/usr/local/mysql/lib/plugin/semisync_master.so'
(errno: 22 libimf.so: cannot open shared object file:
No such file or directory)
You can obtain libimf from https://dev.mysql.com/downloads/os-linux.html.
To see which plugins are installed, use the SHOW PLUGINS statement, or query the Information Schema
PLUGINS table.
To verify plugin installation, examine the Information Schema PLUGINS table or use the SHOW PLUGINS
statement (see Section 5.5.2, “Obtaining Server Plugin Information”). For example:
mysql> SELECT PLUGIN_NAME, PLUGIN_STATUS
       FROM INFORMATION_SCHEMA.PLUGINS
       WHERE PLUGIN_NAME LIKE '%semi%';
+----------------------+---------------+
| PLUGIN_NAME          | PLUGIN_STATUS |
+----------------------+---------------+
| rpl_semi_sync_master | ACTIVE        |
+----------------------+---------------+
If the plugin fails to initialize, check the server error log for diagnostic messages.
After a semisynchronous replication plugin has been installed, it is disabled by default. The plugins must
be enabled both on the source side and the replica side to enable semisynchronous replication. If only one
side is enabled, replication is asynchronous.
To control whether an installed plugin is enabled, set the appropriate system variables. You can set these
variables at runtime using SET GLOBAL, or at server startup on the command line or in an option file.
At runtime, these source-side system variables are available:
SET GLOBAL rpl_semi_sync_master_enabled = {0|1};
SET GLOBAL rpl_semi_sync_master_timeout = N;
On the replica side, this system variable is available:
SET GLOBAL rpl_semi_sync_slave_enabled = {0|1};
For rpl_semi_sync_master_enabled or rpl_semi_sync_slave_enabled, the value should be 1 to
enable semisynchronous replication or 0 to disable it. By default, these variables are set to 0.
For rpl_semi_sync_master_timeout, the value N is given in milliseconds. The default value is 10000
(10 seconds).

If you enable semisynchronous replication on a replica at runtime, you must also start the replication I/O
thread (stopping it first if it is already running) to cause the replica to connect to the source and register as
a semisynchronous replica:
STOP SLAVE IO_THREAD;
START SLAVE IO_THREAD;
If the I/O thread is already running and you do not restart it, the replica continues to use asynchronous
replication.
At server startup, the variables that control semisynchronous replication can be set as command-line
options or in an option file. A setting listed in an option file takes effect each time the server starts. For
example, you can set the variables in my.cnf files on the source and replica sides as follows.
On the source:
[mysqld]
rpl_semi_sync_master_enabled=1
rpl_semi_sync_master_timeout=1000 # 1 second
On each replica:
[mysqld]
rpl_semi_sync_slave_enabled=1

#### 17.3.9.3 Semisynchronous Replication Monitoring

The plugins for the semisynchronous replication capability expose several system and status variables that
you can examine to determine its configuration and operational state.
The system variable reflect how semisynchronous replication is configured. To check their values, use
SHOW VARIABLES:
mysql> SHOW VARIABLES LIKE 'rpl_semi_sync%';
The status variables enable you to monitor the operation of semisynchronous replication. To check their
values, use SHOW STATUS:
mysql> SHOW STATUS LIKE 'Rpl_semi_sync%';
When the source switches between asynchronous or semisynchronous replication due to commit-blocking
timeout or a replica catching up, it sets the value of the Rpl_semi_sync_master_status status variable
appropriately. Automatic fallback from semisynchronous to asynchronous replication on the source means
that it is possible for the rpl_semi_sync_master_enabled system variable to have a value of 1 on
the source side even when semisynchronous replication is in fact not operational at the moment. You can
monitor the Rpl_semi_sync_master_status status variable to determine whether the source currently
is using asynchronous or semisynchronous replication.
To see how many semisynchronous replicas are connected, check Rpl_semi_sync_master_clients.
The number of commits that have been acknowledged successfully or unsuccessfully by replicas are
indicated by the Rpl_semi_sync_master_yes_tx and Rpl_semi_sync_master_no_tx variables.
On the replica side, Rpl_semi_sync_slave_status indicates whether semisynchronous replication
currently is operational.

### 17.3.10 Delayed Replication
