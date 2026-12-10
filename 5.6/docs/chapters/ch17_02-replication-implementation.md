# 17.2 Replication Implementation

> Chapter: Chapter 17 Replication | Source PDF pages: 2536–2551

Because it is the slave that drives the replication process, very little information is available in this report.
For slaves that were started with the --report-host option and are connected to the source, the SHOW
SLAVE HOSTS statement on the source shows basic information about the slaves. The output includes the
ID of the slave server, the value of the --report-host option, the connecting port, and source ID:
mysql> SHOW SLAVE HOSTS;
+-----------+--------+------+-------------------+-----------+
| Server_id | Host   | Port | Rpl_recovery_rank | Master_id |
+-----------+--------+------+-------------------+-----------+
|        10 | slave1 | 3306 |                 0 |         1 |
+-----------+--------+------+-------------------+-----------+
1 row in set (0.00 sec)

#### 17.1.5.2 Pausing Replication on the Slave

You can stop and start the replication of statements on the slave using the STOP SLAVE and START
SLAVE statements.
To stop processing of the binary log from the source, use STOP SLAVE:
mysql> STOP SLAVE;
When replication is stopped, the slave I/O thread stops reading events from the source's binary log and
writing them to the relay log, and the SQL thread stops reading events from the relay log and executing
them. You can pause the I/O or SQL thread individually by specifying the thread type:
mysql> STOP SLAVE IO_THREAD;
mysql> STOP SLAVE SQL_THREAD;
To start execution again, use the START SLAVE statement:
mysql> START SLAVE;
To start a particular thread, specify the thread type:
mysql> START SLAVE IO_THREAD;
mysql> START SLAVE SQL_THREAD;
For a slave that performs updates only by processing events from the source, stopping only the SQL
thread can be useful if you want to perform a backup or other task. The I/O thread continues to read events
from the source but they are not executed. This makes it easier for the slave to catch up when you restart
the SQL thread.
Stopping only the I/O thread enables the events in the relay log to be executed by the SQL thread up to
the point where the relay log ends. This can be useful when you want to pause execution to catch up with
events already received from the source, when you want to perform administration on the slave but also
ensure that it has processed all updates to a specific point. This method can also be used to pause event
receipt on the slave while you conduct administration on the source. Stopping the I/O thread but permitting
the SQL thread to run helps ensure that there is not a massive backlog of events to be executed when
replication is started again.

## 17.2 Replication Implementation

Replication is based on the replication source server keeping track of all changes to its databases
(updates, deletes, and so on) in its binary log. The binary log serves as a written record of all events that
modify database structure or content (data) from the moment the server was started. Typically, SELECT
statements are not recorded because they modify neither database structure nor content.
Each replica that connects to the replication source server requests a copy of the binary log. That is, it pulls
the data from the source, rather than the source pushing the data to the replica. The replica also executes

the events from the binary log that it receives. This has the effect of repeating the original changes just as
they were made on the source. Tables are created or their structure modified, and data is inserted, deleted,
and updated according to the changes that were originally made on the source.
Because each replica is independent, the replaying of the changes from the source's binary log occurs
independently on each replica that is connected to the source. In addition, because each replica receives a
copy of the binary log only by requesting it from the source, the replica is able to read and update the copy
of the database at its own pace and can start and stop the replication process at will without affecting the
ability to update to the latest database status on either the source or replica side.
For more information on the specifics of the replication implementation, see Section 17.2.1, “Replication
Threads”.
Sources and replicas report their status in respect of the replication process regularly so that you can
monitor them. See Section 8.14, “Examining Server Thread (Process) Information”, for descriptions of all
replicated-related states.
The source's binary log is written to a local relay log on the replica before it is processed. The replica also
records information about the current position with the source's binary log and the local relay log. See
Section 17.2.2, “Relay Log and Replication Metadata Repositories”.
Database changes are filtered on the replica according to a set of rules that are applied according to the
various configuration options and variables that control event evaluation. For details on how these rules are
applied, see Section 17.2.3, “How Servers Evaluate Replication Filtering Rules”.

### 17.2.1 Replication Threads

MySQL replication capabilities are implemented using three main threads, one on the source server and
two on the replica:
• Binary log dump thread.
 The source creates a thread to send the binary log contents to a replica
when the replica connects. This thread can be identified in the output of SHOW PROCESSLIST on the
source as the Binlog Dump thread.
The binary log dump thread acquires a lock on the source's binary log for reading each event that is to
be sent to the replica. As soon as the event has been read, the lock is released, even before the event is
sent to the replica.
• Replication I/O thread.
 When a START SLAVE statement is issued on a replica server, the replica
creates an I/O thread, which connects to the source and asks it to send the updates recorded in its
binary logs.
The replication I/O thread reads the updates that the source's Binlog Dump thread sends (see previous
item) and copies them to local files that comprise the replica's relay log.
The state of this thread is shown as Slave_IO_running in the output of SHOW SLAVE STATUS.
• Replication SQL thread.
 The replica creates an SQL thread to read the relay log that is written by
the replication I/O thread and execute the transactions contained in it.
There are three main threads for each source/replica connection. A source that has multiple replicas
creates one binary log dump thread for each currently connected replica, and each replica has its own
replication I/O and SQL threads.
A replica uses two threads to separate reading updates from the source and executing them into
independent tasks. Thus, the task of reading transactions is not slowed down if the process of applying
them is slow. For example, if the replica server has not been running for a while, its I/O thread can quickly
fetch all the binary log contents from the source when the replica starts, even if the SQL thread lags far

behind. If the replica stops before the SQL thread has executed all the fetched statements, the I/O thread
has at least fetched everything so that a safe copy of the transactions is stored locally in the replica's relay
logs, ready for execution the next time that the replica starts.
You can enable further parallelization for tasks on a replica by setting the slave_parallel_workers
system variable to a value greater than 0 (the default). When this system variable is set, the replica creates
the specified number of worker threads to apply transactions, plus a coordinator thread to manage them.
A replica with slave_parallel_workers set to a value greater than 0 is called a multithreaded replica.
With this setup, transactions that fail can be retried.
Note
Multithreaded replicas are not currently supported by NDB Cluster, which silently
ignores the setting for this variable. See Section 18.7.3, “Known Issues in NDB
Cluster Replication” for more information.

#### 17.2.1.1 Monitoring Replication Main Threads

The SHOW PROCESSLIST statement provides information that tells you what is happening on the source
and on the replica regarding replication. For information on source states, see Section 8.14.6, “Replication
Source Thread States”. For replica states, see Section 8.14.7, “Replication Replica I/O Thread States”, and
Section 8.14.8, “Replication Replica SQL Thread States”.
The following example illustrates how the three main replication threads, the binary log dump thread,
replicatin I/O thread, and replication SQL thread, show up in the output from SHOW PROCESSLIST.
On the source server, the output from SHOW PROCESSLIST looks like this:
mysql> SHOW PROCESSLIST\G
*************************** 1. row ***************************
     Id: 2
   User: root
   Host: localhost:32931
     db: NULL
Command: Binlog Dump
   Time: 94
  State: Has sent all binlog to slave; waiting for binlog to
         be updated
   Info: NULL
Here, thread 2 is a Binlog Dump thread that services a connected replica. The State information
indicates that all outstanding updates have been sent to the replica and that the source is waiting for more
updates to occur. If you see no Binlog Dump threads on a source server, this means that replication is
not running; that is, no replicas are currently connected.
On a replica server, the output from SHOW PROCESSLIST looks like this:
mysql> SHOW PROCESSLIST\G
*************************** 1. row ***************************
     Id: 10
   User: system user
   Host:
     db: NULL
Command: Connect
   Time: 11
  State: Waiting for master to send event
   Info: NULL
*************************** 2. row ***************************
     Id: 11
   User: system user
   Host:
     db: NULL

Command: Connect
   Time: 11
  State: Has read all relay log; waiting for the slave I/O
         thread to update it
   Info: NULL
The State information indicates that thread 10 is the replication I/O thread that is communicating with
the source server, and thread 11 is the replication SQL thread that is processing the updates stored in
the relay logs. At the time that SHOW PROCESSLIST was run, both threads were idle, waiting for further
updates.
The value in the Time column can show how late the replica is compared to the source. See Section A.14,
“MySQL 5.6 FAQ: Replication”. If sufficient time elapses on the source side without activity on the Binlog
Dump thread, the source determines that the replica is no longer connected. As for any other client
connection, the timeouts for this depend on the values of net_write_timeout and net_retry_count;
for more information about these, see Section 5.1.7, “Server System Variables”.
The SHOW SLAVE STATUS statement provides additional information about replication processing on a
replica server. See Section 17.1.5.1, “Checking Replication Status”.

#### 17.2.1.2 Monitoring Replication Applier Worker Threads

A multithreaded replica's coordinator thread prints statistics to the replica's error log on a regular basis
if the verbosity setting is set to display informational messages. The statistics are printed depending on
the volume of events that the coordinator thread has assigned to applier worker threads, with a maximum
frequency of once every 120 seconds. The message lists the following statistics:
Seconds elapsed
The difference in seconds between the current time and the last time
this information was printed to the error log.
Events assigned
The total number of events that the coordinator thread has queued to all
applier worker threads since the coordinator thread was started.
Worker queues filled over
overrun level
The current number of events that are queued to any of the applier
worker threads in excess of the overrun level, which is set at 90% of the
maximum queue length of 16384 events. If this value is zero, no applier
worker threads are operating at the upper limit of their capacity.
Waited due to worker queue full
The number of times that the coordinator thread had to wait to schedule
an event because an applier worker thread's queue was full. If this value
is zero, no applier worker threads exhausted their capacity.
Waited due to the total size
The number of times that the coordinator thread had to wait to schedule
an event because the slave_pending_jobs_size_max limit had
been reached. This system variable sets the maximum amount of
memory (in bytes) available to applier worker thread queues holding
events not yet applied. If an unusually large event exceeds this size,
the transaction is held until all the applier worker threads have empty
queues, and then processed. All subsequent transactions are held until
the large transaction has been completed.
Waited at clock conflicts
The number of nanoseconds that the coordinator thread had to wait
to schedule an event because a transaction that the event depended
on had not yet been committed. If slave_parallel_type is set to
DATABASE (rather than LOGICAL_CLOCK), this value is always zero.
Waited (count) when workers
occupied
The number of times that the coordinator thread slept for a short
period, which it might do in two situations. The first situation is where

the coordinator thread assigns an event and finds the applier worker
thread's queue is filled beyond the underrun level of 10% of the
maximum queue length, in which case it sleeps for a maximum of 1
millisecond. The second situation is where slave_parallel_type is
set to LOGICAL_CLOCK and the coordinator thread needs to assign the
first event of a transaction to an applier worker thread's queue, it only
does this to a worker with an empty queue, so if no queues are empty,
the coordinator thread sleeps until one becomes empty.
Waited when workers occupied
The number of nanoseconds that the coordinator thread slept while
waiting for an empty applier worker thread queue (that is, in the second
situation described above, where slave_parallel_type is set
to LOGICAL_CLOCK and the first event of a transaction needs to be
assigned).

### 17.2.2 Relay Log and Replication Metadata Repositories

A replica server creates several repositories of information to use for the replication process:
• The replica's relay log, which is written by the replication I/O thread, contains the transactions read from
the replication source server's binary log. The transactions in the relay log are applied on the replica by
the replication SQL thread. For information about the relay log, see Section 17.2.2.1, “The Relay Log”.
• The replica's connection metadata repository contains information that the replication I/O thread
needs to connect to the replication source server and retrieve transactions from the source's
binary log. The connection metadata repository is written to the master.info file or to the
mysql.slave_master_info table.
• The replica's applier metadata repository contains information that the replication SQL thread needs to
read and apply transactions from the replica's relay log. The applier metadata repository is written to the
relay-log.info file or to the mysql.slave_relay_log_info table.
The connection metadata repository and applier metadata repository are collectively known as the
replication metadata repositories. For information about these, see Section 17.2.2.2, “Replication Metadata
Repositories”.
The mysql.slave_master_info and mysql.slave_relay_log_info tables are created using
the transactional storage engine InnoDB. Updates to the replica's applier metadata repository table are
committed together with the transactions, meaning that the replica's progress information recorded in
that repository is always consistent with what has been applied to the database, even in the event of
an unexpected server halt. The --relay-log-recovery option must be enabled on the replica to
guarantee resilience. For more details, see Section 17.3.2, “Handling an Unexpected Halt of a Replica
Server”.

#### 17.2.2.1 The Relay Log

The relay log, like the binary log, consists of a set of numbered files containing events that describe
database changes, and an index file that contains the names of all used relay log files.
The term “relay log file” generally denotes an individual numbered file containing database events. The
term “relay log” collectively denotes the set of numbered relay log files plus the index file.
Relay log files have the same format as binary log files and can be read using mysqlbinlog (see
Section 4.6.8, “mysqlbinlog — Utility for Processing Binary Log Files”).
By default, relay log file names have the form host_name-relay-bin.nnnnnn in the data directory,
where host_name is the name of the replica server host and nnnnnn is a sequence number. Successive

relay log files are created using successive sequence numbers, beginning with 000001. The replica
uses an index file to track the relay log files currently in use. The default relay log index file name is
host_name-relay-bin.index in the data directory.
The default relay log file and relay log index file names can be overridden with, respectively, the
relay_log and relay_log_index system variables (see Section 17.1.4, “Replication and Binary
Logging Options and Variables”).
If a replica uses the default host-based relay log file names, changing the replica server's host name after
replication has been set up can cause replication to fail with the errors Failed to open the relay
log and Could not find target log during relay log initialization. This is a known
issue (see Bug #2122). If you anticipate that a replica's host name might change in the future (for example,
if networking is set up on the replica such that its host name can be modified using DHCP), you can avoid
this issue entirely by using the relay_log and relay_log_index system variables to specify relay log
file names explicitly when you initially set up the replica. This makes the names independent of server host
name changes.
If you encounter the issue after replication has already begun, one way to work around it is to stop the
replica server, prepend the contents of the old relay log index file to the new one, and then restart the
replica. On a Unix system, this can be done as shown here:
$> cat new_relay_log_name.index >> old_relay_log_name.index
$> mv old_relay_log_name.index new_relay_log_name.index
A replica server creates a new relay log file under the following conditions:
• Each time the I/O thread starts.
• When the logs are flushed (for example, with FLUSH LOGS or mysqladmin flush-logs).
• When the size of the current relay log file becomes “too large,” determined as follows:
• If the value of max_relay_log_size is greater than 0, that is the maximum relay log file size.
• If the value of max_relay_log_size is 0, max_binlog_size determines the maximum relay log
file size.
The SQL thread automatically deletes each relay log file after it has executed all events in the file and no
longer needs it. There is no explicit mechanism for deleting relay logs because the SQL thread takes care
of doing so. However, FLUSH LOGS rotates relay logs, which influences when the SQL thread deletes
them.

#### 17.2.2.2 Replication Metadata Repositories

A replica server creates two replication metadata repositories, the connection metadata repository and the
applier metadata repository. The replication metadata repositories survive a replica server's shutdown. If
binary log file position based replication is in use, when the replica restarts, it reads the two repositories to
determine how far it previously proceeded in reading the binary log from the source and in processing its
own relay log.
• The replica's connection metadata repository contains information that the replication I/O thread needs
to connect to the replication source server and retrieve transactions from the source's binary log. The
metadata in this repository includes the connection configuration, the replication user account details,
the SSL settings for the connection, and the file name and position where the replication I/O thread is
currently reading from the source's binary log.
• The replica's applier metadata repository contains information that the replication SQL thread needs to
read and apply transactions from the replica's relay log. The metadata in this repository includes the file

name and position up to which the replication SQL thread has executed the transactions in the relay
log, and the equivalent position in the source's binary log. It also includes metadata for the process of
applying transactions, such as the number of worker threads.
By default, the replication metadata repositories are created as files in the data directory named
master.info and relay-log.info, or with alternative names and locations specified by the
--master-info-file option and relay_log_info_file system variable. To create the
replication metadata repositories as tables, specify master_info_repository=TABLE and
relay_log_info_repository=TABLE at server startup. In that case, the replica's connection metadata
repository is written to the slave_master_info table in the mysql system schema, and the replica's
applier metadata repository is written to the slave_relay_log_info table in the mysql system schema.
A warning message is issued if mysqld is unable to initialize the tables for the replication metadata
repositories, but the replica is allowed to continue starting. This situation is most likely to occur when
upgrading from a version of MySQL that does not support the use of tables for the repositories to one in
which they are supported.
Important
1. Do not attempt to update or insert rows in the mysql.slave_master_info
or mysql.slave_relay_log_info tables manually. Doing so can cause
undefined behavior, and is not supported. Execution of any statement
requiring a write lock on either or both of the slave_master_info and
slave_relay_log_info tables is disallowed while replication is ongoing
(although statements that perform only reads are permitted at any time).
2. Access to the replica's connection metadata repository file or table should be
restricted to the database administrator, because it contains the replication
user account name and password for connecting to the source. Use a restricted
access mode to protect database backups that include this repository.
RESET SLAVE clears the data in the replication metadata repositories, with the exception of the replication
connection parameters (depending on the MySQL Server release and repository type). For details, see the
description for RESET SLAVE.
In MySQL 5.6.5 and earlier, the slave_master_info and slave_relay_log_info tables used
MyISAM by default, which meant that it was necessary before starting replication to change the storage
engine used by these tables by issuing ALTER TABLE ... ENGINE=InnoDB, as shown here:
ALTER TABLE mysql.slave_master_info ENGINE=InnoDB;
ALTER TABLE mysql.slave_relay_log_info ENGINE=InnoDB;
The ALTER TABLE statements must be executed by the MySQL root or other user account with the
appropriate privileges on the mysql system database. You should not attempt to do this while replication
is running; beginning with MySQL 5.6.3, trying to execute an ALTER TABLE on either these tables while
replication is ongoing is disallowed.
From MySQL 5.6.6, if you set master_info_repository and relay_log_info_repository to
TABLE, the mysql.slave_master_info and mysql.slave_relay_log_info tables are created
using the InnoDB transactional storage engine. As a table, updates to the replica's applier metadata
repository are committed together with the transactions, meaning that the replica's progress information
recorded in that log is always consistent with what has been applied to the database, even in the event
of an unexpected server halt. The --relay-log-recovery option must be enabled on the replica to
guarantee resilience. For more details, see Section 17.3.2, “Handling an Unexpected Halt of a Replica
Server”.
When you back up the replica's data or transfer a snapshot of its data to create a new replica, ensure that
you include the mysql.slave_master_info and mysql.slave_relay_log_info tables containing

the replication metadata repositories, or the equivalent files (master.info and relay-log.info in the
data directory, unless you specified alternative names and locations). When binary log file position based
replication is in use, the replication metadata repositories are needed to resume replication after restarting
the restored or copied replica. If you do not have the relay log files, but still have the replica's applier
metadata repository, you can check it to determine how far the replication SQL thread has executed in the
source's binary log. Then you can use a CHANGE MASTER TO statement with the MASTER_LOG_FILE
and MASTER_LOG_POS options to tell the replica to re-read the binary logs from the source from that point
(provided that the required binary logs still exist on the source).
One additional repository, the applier worker metadata repository, is created primarily for internal use, and
holds status information about worker threads on a multithreaded replica. The applier worker metadata
repository includes the names and positions for the relay log file and the source's binary log file for each
worker thread. If the replica's applier metadata repository is created as a table, which is the default,
the applier worker metadata repository is written to the mysql.slave_worker_info table. If the
applier metadata repository is written to a file, the applier worker metadata repository is written to the
worker-relay-log.info file. For external use, status information for worker threads is presented in the
Performance Schema replication_applier_status_by_worker table.
The replication metadata repositories originally contained information similar to that shown in the output
of the SHOW SLAVE STATUS statement, which is discussed in Section 13.4.2, “SQL Statements for
Controlling Replica Servers”. Further information has since been added to the replication metadata
repositories which is not displayed by the SHOW SLAVE STATUS statement.
For the connection metadata repository, the following table shows the correspondence between the
columns in the mysql.slave_master_info table, the columns displayed by SHOW SLAVE STATUS,
and the lines in the master.info file.
master.info File Line
slave_master_info
Table Column
SHOW SLAVE STATUS
Column
Description
1
Number_of_lines
[None]
Number of lines in the
file, or columns in the
table
2
Master_log_name
Master_Log_File
The name of the binary
log currently being read
from the source
3
Master_log_pos
Read_Master_Log_Pos The current position
within the binary log that
has been read from the
source
4
Host
Master_Host
The host name of the
source server
5
User_name
Master_User
The replication user
name used to connect to
the source
6
User_password
Password (not shown by
SHOW SLAVE STATUS)
The password used to
connect to the source
7
Port
Master_Port
The network port used to
connect to the source
8
Connect_retry
Connect_Retry
The period (in seconds)
that the replica waits
before trying to reconnect
to the source

master.info File Line
slave_master_info
Table Column
SHOW SLAVE STATUS
Column
Description
9
Enabled_ssl
Master_SSL_Allowed
Indicates whether the
server supports SSL
connections
10
Ssl_ca
Master_SSL_CA_File
The file used for the
Certificate Authority (CA)
certificate
11
Ssl_capath
Master_SSL_CA_Path
The path to the
Certificate Authority (CA)
certificates
12
Ssl_cert
Master_SSL_Cert
The name of the SSL
certificate file
13
Ssl_cipher
Master_SSL_Cipher
The list of possible
ciphers used in the
handshake for the SSL
connection
14
Ssl_key
Master_SSL_Key
The name of the SSL key
file
15
Ssl_verify_server_cert
Master_SSL_Verify_Server_Cert
Whether to verify the
server certificate
16
Heartbeat
[None]
Interval between
replication heartbeats, in
seconds
17
Bind
Master_Bind
Which of the replica's
network interfaces should
be used for connecting to
the source
18
Ignored_server_ids
Replicate_Ignore_Server_Ids
The list of server IDs to
be ignored. Note that for
Ignored_server_ids
the list of server IDs is
preceded by the total
number of server IDs to
ignore.
19
Uuid
Master_UUID
The source's unique ID
20
Retry_count
Master_Retry_Count
Maximum number of
reconnection attempts
permitted
21
Ssl_crl
[None]
Path to an SSL certificate
revocation-list file
22
Ssl_crl_path
[None]
Path to a directory
containing SSL certificate
revocation-list files
23
Enabled_auto_positionAuto_position
If autopositioning is in
use or not (added in
MySQL version 5.6.5)

For the applier metadata repository, the following table shows the correspondence between the columns
in the mysql.slave_relay_log_info table, the columns displayed by SHOW SLAVE STATUS, and the
lines in the relay-log.info file.
Line in relay-
log.info
slave_relay_log_info
Table Column
SHOW SLAVE STATUS
Column
Description
1
Number_of_lines
[None]
Number of lines in the file
or columns in the table
2
Relay_log_name
Relay_Log_File
The name of the current
relay log file
3
Relay_log_pos
Relay_Log_Pos
The current position
within the relay log file;
events up to this position
have been executed on
the replica database
4
Master_log_name
Relay_Master_Log_FileThe name of the source's
binary log file from which
the events in the relay log
file were read
5
Master_log_pos
Exec_Master_Log_Pos The equivalent position
within the source's
binary log file of events
that have already been
executed
5
Sql_delay
SQL_Delay
The number of seconds
that the replica must lag
the source
6
Number_of_workers
[None]
The number of worker
threads on the replica
for executing replication
events (transactions) in
parallel
7
Id
[None]
ID used for internal
purposes; currently this is
always 1
Prior to MySQL 5.6, the relay-log.info file does not include a line count or a delay value (and the
slave_relay_log_info table is not available).
Line
Status Column
Description
1
Relay_Log_File
The name of the current relay log
file
2
Relay_Log_Pos
The current position within the
relay log file; events up to this
position have been executed on
the replica database
3
Relay_Master_Log_File
The name of the source's binary
log file from which the events in
the relay log file were read

Line
Status Column
Description
4
Exec_Master_Log_Pos
The equivalent position within the
source's binary log file of events
that have already been executed
Note
If you downgrade a replica server to a version older than MySQL 5.6, the older
server does not read the relay-log.info file correctly. To address this, modify
the file in a text editor by deleting the initial line containing the number of lines.
The contents of the relay-log.info file and the states shown by the SHOW SLAVE STATUS statement
might not match if the relay-log.info file has not been flushed to disk. Ideally, you should only view
relay-log.info on a replica that is offline (that is, mysqld is not running). For a running system, you
can use SHOW SLAVE STATUS, or query the slave_master_info and slave_relay_log_info
tables if you are writing the replication metadata repositories to tables.

### 17.2.3 How Servers Evaluate Replication Filtering Rules

If a replication source server does not write a statement to its binary log, the statement is not replicated.
If the server does log the statement, the statement is sent to all replicas and each replica determines
whether to execute it or ignore it.
On the source, you can control which databases to log changes for by using the --binlog-do-db and
--binlog-ignore-db options to control binary logging. For a description of the rules that servers use
in evaluating these options, see Section 17.2.3.1, “Evaluation of Database-Level Replication and Binary
Logging Options”. You should not use these options to control which databases and tables are replicated.
Instead, use filtering on the replica to control the events that are executed on the replica.
On the replica side, decisions about whether to execute or ignore statements received from the source are
made according to the --replicate-* options that the replica was started with. (See Section 17.1.4,
“Replication and Binary Logging Options and Variables”.)
In the simplest case, when there are no --replicate-* options, the replica executes all statements that
it receives from the source. Otherwise, the result depends on the particular options given.
Database-level options (--replicate-do-db, --replicate-ignore-db) are checked first; see
Section 17.2.3.1, “Evaluation of Database-Level Replication and Binary Logging Options”, for a description
of this process. If no database-level options are used, option checking proceeds to any table-level options
that may be in use (see Section 17.2.3.2, “Evaluation of Table-Level Replication Options”, for a discussion
of these). If one or more database-level options are used but none are matched, the statement is not
replicated.
For statements affecting databases only (that is, CREATE DATABASE, DROP DATABASE, and ALTER
DATABASE), database-level options always take precedence over any --replicate-wild-do-table
options. In other words, for such statements, --replicate-wild-do-table options are checked if
and only if there are no database-level options that apply. This is a change in behavior from previous
versions of MySQL, where the statement CREATE DATABASE dbx was not replicated if the replica had
been started with --replicate-do-db=dbx --replicate-wild-do-table=db%.t1. (Bug #46110)
To make it easier to determine what effect an option set has, it is recommended that you avoid mixing *-
do-* and *-ignore-* options, or wildcard options with options that do not employ wildcards.
If any --replicate-rewrite-db options were specified, they are applied before the --replicate-*
filtering rules are tested.

Note
In MySQL 5.6, all replication filtering options follow the same rules for case
sensitivity that apply to names of databases and tables elsewhere in the MySQL
server, including the effects of the lower_case_table_names system variable.
This is a change from previous versions of MySQL. (Bug #51639)

#### 17.2.3.1 Evaluation of Database-Level Replication and Binary Logging Options

When evaluating replication options, the replica begins by checking to see whether there are any --
replicate-do-db or --replicate-ignore-db options that apply. When using --binlog-do-db or
--binlog-ignore-db, the process is similar, but the options are checked on the source.
The database that is checked for a match depends on the binary log format of the statement that is being
handled. If the statement has been logged using the row format, the database where data is to be changed
is the database that is checked. If the statement has been logged using the statement format, the default
database (specified with a USE statement) is the database that is checked.
Note
Only DML statements can be logged using the row format. DDL statements
are always logged as statements, even when binlog_format=ROW. All DDL
statements are therefore always filtered according to the rules for statement-based
replication. This means that you must select the default database explicitly with a
USE statement in order for a DDL statement to be applied.
For replication, the steps involved are listed here:
1. Which logging format is used?
• STATEMENT.
 Test the default database.
• ROW.
 Test the database affected by the changes.
2. Are there any --replicate-do-db options?
• Yes.
 Does the database match any of them?
• Yes.
 Continue to Step 4.
• No.
 Ignore the update and exit.
• No.
 Continue to step 3.
3. Are there any --replicate-ignore-db options?
• Yes.
 Does the database match any of them?
• Yes.
 Ignore the update and exit.
• No.
 Continue to step 4.
• No.
 Continue to step 4.
4. Proceed to checking the table-level replication options, if there are any. For a description of how these
options are checked, see Section 17.2.3.2, “Evaluation of Table-Level Replication Options”.

Important
A statement that is still permitted at this stage is not yet actually executed. The
statement is not executed until all table-level options (if any) have also been
checked, and the outcome of that process permits execution of the statement.
For binary logging, the steps involved are listed here:
1. Are there any --binlog-do-db or --binlog-ignore-db options?
• Yes.
 Continue to step 2.
• No.
 Log the statement and exit.
2. Is there a default database (has any database been selected by USE)?
• Yes.
 Continue to step 3.
• No.
 Ignore the statement and exit.
3. There is a default database. Are there any --binlog-do-db options?
• Yes.
 Do any of them match the database?
• Yes.
 Log the statement and exit.
• No.
 Ignore the statement and exit.
• No.
 Continue to step 4.
4. Do any of the --binlog-ignore-db options match the database?
• Yes.
 Ignore the statement and exit.
• No.
 Log the statement and exit.
Important
For statement-based logging, an exception is made in the rules just given for the
CREATE DATABASE, ALTER DATABASE, and DROP DATABASE statements. In
those cases, the database being created, altered, or dropped replaces the default
database when determining whether to log or ignore updates.
--binlog-do-db can sometimes mean “ignore other databases”. For example, when using statement-
based logging, a server running with only --binlog-do-db=sales does not write to the binary log
statements for which the default database differs from sales. When using row-based logging with the
same option, the server logs only those updates that change data in sales.

#### 17.2.3.2 Evaluation of Table-Level Replication Options

The replica checks for and evaluates table options only if either of the following two conditions is true:
• No matching database options were found.
• One or more database options were found, and were evaluated to arrive at an “execute” condition
according to the rules described in the previous section (see Section 17.2.3.1, “Evaluation of Database-
Level Replication and Binary Logging Options”).

First, as a preliminary condition, the replica checks whether statement-based replication is enabled. If so,
and the statement occurs within a stored function, the replica executes the statement and exits. If row-
based replication is enabled, the replica does not know whether a statement occurred within a stored
function on the source, so this condition does not apply.
Note
For statement-based replication, replication events represent statements (all
changes making up a given event are associated with a single SQL statement); for
row-based replication, each event represents a change in a single table row (thus
a single statement such as UPDATE mytable SET mycol = 1 may yield many
row-based events). When viewed in terms of events, the process of checking table
options is the same for both row-based and statement-based replication.
Having reached this point, if there are no table options, the replica simply executes all events. If there are
any --replicate-do-table or --replicate-wild-do-table options, the event must match one of
these if it is to be executed; otherwise, it is ignored. If there are any --replicate-ignore-table or --
replicate-wild-ignore-table options, all events are executed except those that match any of these
options.
The following steps describe this evaluation in more detail. The starting point is the end of the evaluation
of the database-level options, as described in Section 17.2.3.1, “Evaluation of Database-Level Replication
and Binary Logging Options”.
1. Are there any table replication options?
• Yes.
 Continue to step 2.
• No.
 Execute the update and exit.
2. Which logging format is used?
• STATEMENT.
 Carry out the remaining steps for each statement that performs an update.
• ROW.
 Carry out the remaining steps for each update of a table row.
3. Are there any --replicate-do-table options?
• Yes.
 Does the table match any of them?
• Yes.
 Execute the update and exit.
• No.
 Continue to step 4.
• No.
 Continue to step 4.
4. Are there any --replicate-ignore-table options?
• Yes.
 Does the table match any of them?
• Yes.
 Ignore the update and exit.
• No.
 Continue to step 5.
• No.
 Continue to step 5.
5. Are there any --replicate-wild-do-table options?

• Yes.
 Does the table match any of them?
• Yes.
 Execute the update and exit.
• No.
 Continue to step 6.
• No.
 Continue to step 6.
6. Are there any --replicate-wild-ignore-table options?
• Yes.
 Does the table match any of them?
• Yes.
 Ignore the update and exit.
• No.
 Continue to step 7.
• No.
 Continue to step 7.
7. Is there another table to be tested?
• Yes.
 Go back to step 3.
• No.
 Continue to step 8.
8. Are there any --replicate-do-table or --replicate-wild-do-table options?
• Yes.
 Ignore the update and exit.
• No.
 Execute the update and exit.
Note
Statement-based replication stops if a single SQL statement operates on both a
table that is included by a --replicate-do-table or --replicate-wild-
do-table option, and another table that is ignored by a --replicate-ignore-
table or --replicate-wild-ignore-table option. The replica must either
execute or ignore the complete statement (which forms a replication event), and
it cannot logically do this. This also applies to row-based replication for DDL
statements, because DDL statements are always logged as statements, without
regard to the logging format in effect. The only type of statement that can update
both an included and an ignored table and still be replicated successfully is a DML
statement that has been logged with binlog_format=ROW.

#### 17.2.3.3 Interactions Between Replication Filtering Options

If you use a combination of database-level and table-level replication filtering options, the replica first
accepts or ignores events using the database options, then it evaluates all events permitted by those
options according to the table options. This can sometimes lead to results that seem counterintuitive. It is
also important to note that the results vary depending on whether the operation is logged using statement-
based or row-based binary logging format. If you want to be sure that your replication filters always operate
in the same way independently of the binary logging format, which is particularly important if you are using
mixed binary logging format, follow the guidance in this topic.
The effect of the replication filtering options differs between binary logging formats because of the way
the database name is identified. With statement-based format, DML statements are handled based on the
current database, as specified by the USE statement. With row-based format, DML statements are handled

based on the database where the modified table exists. DDL statements are always filtered based on the
current database, as specified by the USE statement, regardless of the binary logging format.
An operation that involves multiple tables can also be affected differently by replication filtering options
depending on the binary logging format. Operations to watch out for include transactions involving multi-
table UPDATE statements, triggers, cascading foreign keys, stored functions that update multiple tables,
and DML statements that invoke stored functions that update one or more tables. If these operations
update both filtered-in and filtered-out tables, the results can vary with the binary logging format.
If you need to guarantee that your replication filters operate consistently regardless of the binary logging
format, particularly if you are using mixed binary logging format (binlog_format=MIXED), use only table-
level replication filtering options, and do not use database-level replication filtering options. Also, do not
use multi-table DML statements that update both filtered-in and filtered-out tables.
If you need to use a combination of database-level and table-level replication filters, and want these to
operate as consistently as possible, choose one of the following strategies:
1. If you use row-based binary logging format (binlog_format=ROW), for DDL statements, rely on
the USE statement to set the database and do not specify the database name. You can consider
changing to row-based binary logging format for improved consistency with replication filtering. See
Section 5.4.4.2, “Setting The Binary Log Format” for the conditions that apply to changing the binary
logging format.
2. If you use statement-based or mixed binary logging format (binlog_format=STATEMENT or MIXED),
for both DML and DDL statements, rely on the USE statement and do not use the database name. Also,
do not use multi-table DML statements that update both filtered-in and filtered-out tables.
Example 17.1 A --replicate-ignore-db option and a --replicate-do-table option
On the replication source server, the following statements are issued:
USE db1;
CREATE TABLE t2 LIKE t1;
INSERT INTO db2.t3 VALUES (1);
The replica has the following replication filtering options set:
replicate-ignore-db = db1
replicate-do-table = db2.t3
The DDL statement CREATE TABLE creates the table in db1, as specified by the preceding USE
statement. The replica filters out this statement according to its --replicate-ignore-db = db1
option, because db1 is the current database. This result is the same whatever the binary logging format is
on the replication source server. However, the result of the DML INSERT statement is different depending
on the binary logging format:
• If row-based binary logging format is in use on the source (binlog_format=ROW), the replica evaluates
the INSERT operation using the database where the table exists, which is named as db2. The database-
level option --replicate-ignore-db = db1, which is evaluated first, therefore does not apply. The
table-level option --replicate-do-table = db2.t3 does apply, so the replica applies the change
to table t3.
• If statement-based binary logging format is in use on the source (binlog_format=STATEMENT), the
replica evaluates the INSERT operation using the default database, which was set by the USE statement
to db1 and has not been changed. According to its database-level --replicate-ignore-db = db1
option, it therefore ignores the operation and does not apply the change to table t3. The table-level
option --replicate-do-table = db2.t3 is not checked, because the statement already matched a
database-level option and was ignored.
