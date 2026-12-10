# 13.4 Replication Statements

> Chapter: Chapter 13 SQL Statements | Source PDF pages: 1850–1862

If an XA transaction is in the ACTIVE state, you cannot issue any statements that cause an implicit commit.
That would violate the XA contract because you could not roll back the XA transaction. You receive the
following error if you try to execute such a statement:
ERROR 1399 (XAE07): XAER_RMFAIL: The command cannot be executed
when global transaction is in the ACTIVE state
Statements to which the preceding remark applies are listed at Section 13.3.3, “Statements That Cause an
Implicit Commit”.

#### 13.3.7.3 Restrictions on XA Transactions

XA transaction support is limited to the InnoDB storage engine.
For “external XA,” a MySQL server acts as a Resource Manager and client programs act as Transaction
Managers. For “Internal XA”, storage engines within a MySQL server act as RMs, and the server itself
acts as a TM. Internal XA support is limited by the capabilities of individual storage engines. Internal XA
is required for handling XA transactions that involve more than one storage engine. The implementation
of internal XA requires that a storage engine support two-phase commit at the table handler level, and
currently this is true only for InnoDB.
For XA START, the JOIN and RESUME clauses are recognized but have no effect.
For XA END the SUSPEND [FOR MIGRATE] clause is recognized but has no effect.
The requirement that the bqual part of the xid value be different for each XA transaction within a global
transaction is a limitation of the current MySQL XA implementation. It is not part of the XA specification.
If an XA transaction has reached the PREPARED state and the MySQL server is killed (for example, with
kill -9 on Unix) or shuts down abnormally, the transaction can be continued after the server restarts.
However, if the client reconnects and commits the transaction, the transaction is absent from the binary log
even though it has been committed. This means the data and the binary log have gone out of synchrony.
An implication is that XA cannot be used safely together with replication.
It is possible that the server rolls back a pending XA transaction, even one that has reached the PREPARED
state. This happens if a client connection terminates and the server continues to run, or if clients are
connected and the server shuts down gracefully. (In the latter case, the server marks each connection to
be terminated, and then rolls back the PREPARED XA transaction associated with it.) It should be possible
to commit or roll back a PREPARED XA transaction, but this cannot be done without changes to the binary
logging mechanism.
FLUSH TABLES WITH READ LOCK is not compatible with XA transactions.

## 13.4 Replication Statements

Replication can be controlled through the SQL interface using the statements described in this section.
One group of statements controls replication source servers, the other controls replicas.

### 13.4.1 SQL Statements for Controlling Replication Source Servers

This section discusses statements for managing replication source servers. Section 13.4.2, “SQL
Statements for Controlling Replica Servers”, discusses statements for managing replica servers.
In addition to the statements described here, the following SHOW statements are used with replication
source servers. For information about these statements, see Section 13.7.5, “SHOW Statements”.
• SHOW BINARY LOGS

• SHOW BINLOG EVENTS
• SHOW MASTER STATUS
• SHOW SLAVE HOSTS

#### 13.4.1.1 PURGE BINARY LOGS Statement

PURGE { BINARY | MASTER } LOGS {
    TO 'log_name'
  | BEFORE datetime_expr
}
The binary log is a set of files that contain information about data modifications made by the MySQL
server. The log consists of a set of binary log files, plus an index file (see Section 5.4.4, “The Binary Log”).
The PURGE BINARY LOGS statement deletes all the binary log files listed in the log index file prior to the
specified log file name or date. BINARY and MASTER are synonyms. Deleted log files also are removed
from the list recorded in the index file, so that the given log file becomes the first in the list.
This statement has no effect if the server was not started with the --log-bin option to enable binary
logging.
Examples:
PURGE BINARY LOGS TO 'mysql-bin.010';
PURGE BINARY LOGS BEFORE '2019-04-02 22:46:26';
The BEFORE variant's datetime_expr argument should evaluate to a DATETIME value (a value in
'YYYY-MM-DD hh:mm:ss' format).
This statement is safe to run while replicas are replicating. You need not stop them. If you have an active
replica that currently is reading one of the log files you are trying to delete, this statement does not delete
the log file that is in use or any log files later than that one, but it deletes any earlier log files. In MySQL
5.6.12 and later, a warning message is issued in this situation. (Bug #13727933) However, if a replica is
not connected and you happen to purge one of the log files it has yet to read, the replica cannot replicate
after it reconnects.
To safely purge binary log files, follow this procedure:
1. On each replica server, use SHOW SLAVE STATUS to check which log file it is reading.
2. Obtain a listing of the binary log files on the source with SHOW BINARY LOGS.
3. Determine the earliest log file among all the replicas. This is the target file. If all the replicas are up to
date, this is the last log file on the list.
4. Make a backup of all the log files you are about to delete. (This step is optional, but always advisable.)
5. Purge all log files up to but not including the target file.
You can also set the expire_logs_days system variable to expire binary log files automatically after
a given number of days (see Section 5.1.7, “Server System Variables”). If you are using replication, you
should set the variable no lower than the maximum number of days your replicas might lag behind the
source.
PURGE BINARY LOGS TO and PURGE BINARY LOGS BEFORE both fail with an error when binary log
files listed in the .index file had been removed from the system by some other means (such as using

rm on Linux). (Bug #18199, Bug #18453) To handle such errors, edit the .index file (which is a simple
text file) manually to ensure that it lists only the binary log files that are actually present, then run again the
PURGE BINARY LOGS statement that failed.

#### 13.4.1.2 RESET MASTER Statement

RESET MASTER
Deletes all binary log files listed in the index file, resets the binary log index file to be empty, and creates a
new binary log file.
RESET MASTER also clears the values of the gtid_purged system variable as well as the global value
of the gtid_executed system variable (but not its session value); that is, executing this statement sets
each of these values to an empty string ('').
This statement is intended to be used only when the source is started for the first time.
Important
The effects of RESET MASTER differ from those of PURGE BINARY LOGS in 2 key
ways:
1. RESET MASTER removes all binary log files that are listed in the index file,
leaving only a single, empty binary log file with a numeric suffix of .000001,
whereas the numbering is not reset by PURGE BINARY LOGS.
2. RESET MASTER is not intended to be used while any replicas are running. The
behavior of RESET MASTER when used while replicas are running is undefined
(and thus unsupported), whereas PURGE BINARY LOGS may be safely used
while replicas are running.
See also Section 13.4.1.1, “PURGE BINARY LOGS Statement”.
RESET MASTER can prove useful when you first set up the source and the replica, so that you can verify
the setup as follows:
1. Start the source and replica, and start replication (see Section 17.1.1, “How to Set Up Replication”).
2. Execute a few test queries on the source.
3. Check that the queries were replicated to the replica.
4. When replication is running correctly, issue STOP SLAVE followed by RESET SLAVE on the replica,
then verify that any unwanted data no longer exists on the replica.
5. Issue RESET MASTER on the source to clean up the test queries.
After verifying the setup and getting rid of any unwanted and log files generated by testing, you can start
the replica and begin replicating.

#### 13.4.1.3 SET sql_log_bin Statement

SET sql_log_bin = {OFF|ON}
The sql_log_bin variable controls whether logging to the binary log is enabled for the current session
(assuming that the binary log itself is enabled). The default value is ON. To disable or enable binary logging
for the current session, set the session sql_log_bin variable to OFF or ON.

Set this variable to OFF for a session to temporarily disable binary logging while making changes to the
source you do not want replicated to the replica.
Setting the session value of this system variable is a restricted operation. The session user must have
privileges sufficient to set restricted session variables. See Section 5.1.8.1, “System Variable Privileges”.
It is not possible to set the session value of sql_log_bin within a transaction or subquery.
Setting this variable to OFF prevents GTIDs from being assigned to transactions in the binary log. If you
are using GTIDs for replication, this means that, even when binary logging is later enabled once again, the
GTIDs written into the log from this point do not account for any transactions that occurred in the meantime
—in effect, those transactions are lost.
As of MySQL 5.6.22, the global sql_log_bin variable is read only and cannot be modified. The global
scope is deprecated; expect it to be removed in a future MySQL release. Prior to 5.6.22, sql_log_bin
can be set as a global or session variable. Setting sql_log_bin globally is only detected when a new
session is started. Any sessions previously running are not impacted when setting sql_log_bin globally.
Warning
Incorrect use of sql_log_bin with a global scope means any changes made in
an already running session are still being recorded to the binary log and therefore
replicated. Exercise extreme caution using sql_log_bin with a global scope as
the above situation could cause unexpected results including replication failure.

### 13.4.2 SQL Statements for Controlling Replica Servers

This section discusses statements for managing replica servers. Section 13.4.1, “SQL Statements for
Controlling Replication Source Servers”, discusses statements for managing source servers.
In addition to the statements described here, SHOW SLAVE STATUS and SHOW RELAYLOG EVENTS are
also used with replicas. For information about these statements, see Section 13.7.5.35, “SHOW SLAVE
STATUS Statement”, and Section 13.7.5.33, “SHOW RELAYLOG EVENTS Statement”.

#### 13.4.2.1 CHANGE MASTER TO Statement

CHANGE MASTER TO option [, option] ...
option: {
    MASTER_BIND = 'interface_name'
  | MASTER_HOST = 'host_name'
  | MASTER_USER = 'user_name'
  | MASTER_PASSWORD = 'password'
  | MASTER_PORT = port_num
  | MASTER_CONNECT_RETRY = interval
  | MASTER_RETRY_COUNT = count
  | MASTER_DELAY = interval
  | MASTER_HEARTBEAT_PERIOD = interval
  | MASTER_LOG_FILE = 'source_log_name'
  | MASTER_LOG_POS = source_log_pos
  | MASTER_AUTO_POSITION = {0|1}
  | RELAY_LOG_FILE = 'relay_log_name'
  | RELAY_LOG_POS = relay_log_pos
  | MASTER_SSL = {0|1}
  | MASTER_SSL_CA = 'ca_file_name'
  | MASTER_SSL_CAPATH = 'ca_directory_name'
  | MASTER_SSL_CERT = 'cert_file_name'
  | MASTER_SSL_CRL = 'crl_file_name'
  | MASTER_SSL_CRLPATH = 'crl_directory_name'
  | MASTER_SSL_KEY = 'key_file_name'
  | MASTER_SSL_CIPHER = 'cipher_list'

| MASTER_SSL_VERIFY_SERVER_CERT = {0|1}
  | IGNORE_SERVER_IDS = (server_id_list)
}
server_id_list:
    [server_id [, server_id] ... ]
CHANGE MASTER TO changes the parameters that the replica uses for connecting to the replication
source server, for reading the source's binary log, and reading the replica's relay log. It also updates the
contents of the replication metadata repositories (see Section 17.2.2, “Relay Log and Replication Metadata
Repositories”). CHANGE MASTER TO requires the SUPER privilege.
To use CHANGE MASTER TO, the replication threads must be stopped (use STOP SLAVE if necessary). In
MySQL 5.6.11 and later, gtid_next must also be set to AUTOMATIC (Bug #16062608).
Options not specified retain their value, except as indicated in the following discussion. Thus, in most
cases, there is no need to specify options that do not change. For example, if the password to connect to
your MySQL source has changed, issue these statements to tell the replica about the new password:
STOP SLAVE; -- if replication was running
CHANGE MASTER TO MASTER_PASSWORD='new3cret';
START SLAVE; -- if you want to restart replication
MASTER_HOST, MASTER_USER, MASTER_PASSWORD, and MASTER_PORT provide information to the replica
about how to connect to its source:
• MASTER_HOST and MASTER_PORT are the host name (or IP address) of the source host and its TCP/IP
port.
Note
Replication cannot use Unix socket files. You must be able to connect to the
source MySQL server using TCP/IP.
If you specify the MASTER_HOST or MASTER_PORT option, the replica assumes that the source server
is different from before (even if the option value is the same as its current value). In this case, the old
values for the source's binary log file name and position are considered no longer applicable, so if you do
not specify MASTER_LOG_FILE and MASTER_LOG_POS in the statement, MASTER_LOG_FILE='' and
MASTER_LOG_POS=4 are silently appended to it.
Setting MASTER_HOST='' (that is, setting its value explicitly to an empty string) is not the same as
not setting MASTER_HOST at all. Beginning with MySQL 5.5, trying to set MASTER_HOST to an empty
string fails with an error. Previously, setting MASTER_HOST to an empty string caused START SLAVE
subsequently to fail. (Bug #28796)
In MySQL 5.6.5 and later, values used for MASTER_HOST and other CHANGE MASTER TO options are
checked for linefeed (\n or 0x0A) characters; the presence of such characters in these values causes
the statement to fail with ER_MASTER_INFO. (Bug #11758581, Bug #50801)
• MASTER_USER and MASTER_PASSWORD are the user name and password of the account to use for
connecting to the source. If you specify MASTER_PASSWORD, MASTER_USER is also required. The
password used for a replication user account in a CHANGE MASTER TO statement is limited to 32
characters in length; if the password is longer, the statement succeeds, but any excess characters are
silently truncated. This is an issue specific to MySQL Replication, which is fixed in MySQL 5.7. (Bug
#11752299, Bug #43439)
It is possible to set an empty user name by specifying MASTER_USER='', but the replication channel
cannot be started with an empty user name. Only set an empty MASTER_USER user name if you need to

clear previously used credentials from the replica's repositories for security purposes, and do not attempt
to use the channel afterwards. (Bug #13427949)
The text of a running CHANGE MASTER TO statement, including values for MASTER_USER and
MASTER_PASSWORD, can be seen in the output of a concurrent SHOW PROCESSLIST statement. (The
complete text of a START SLAVE statement is also visible to SHOW PROCESSLIST.)
The MASTER_SSL_xxx options provide information about using SSL for the connection. They correspond
to the --ssl-xxx options described in Command Options for Encrypted Connections, and Section 17.3.8,
“Setting Up Replication to Use Encrypted Connections”. These options can be changed even on replicas
that are compiled without SSL support. They are saved to the connection metadata repository, but are
ignored if the replica does not have SSL support enabled. MASTER_SSL_CRL and MASTER_SSL_CRLPATH
were added in MySQL 5.6.3.
Important
To help prevent sophisticated man-in-the-middle attacks, it is important for the
replica to verify the server’s identity. With the additional MASTER_SSL_xxx settings,
the replica checks that the server’s certificate is valid. To implement this level of
verification, you must first ensure that the CA certificate for the server is reliably
available to the replica, otherwise availability issues will result.
MASTER_CONNECT_RETRY specifies how many seconds to wait between connect retries. The default is 60.
MASTER_RETRY_COUNT, added in MySQL 5.6.1, limits the number of reconnection attempts and updates
the value of the Master_Retry_Count column in the output of SHOW SLAVE STATUS (also added in
MySQL 5.6.1). The default value is 24 * 3600 = 86400. MASTER_RETRY_COUNT is intended to replace
the older --master-retry-count server option, and is now the preferred method for setting this limit.
You are encouraged not to rely on --master-retry-count in new applications and, when upgrading to
MySQL 5.6.1 or later from earlier versions of MySQL, to update any existing applications that rely on it, so
that they use CHANGE MASTER TO ... MASTER_RETRY_COUNT instead.
MASTER_DELAY specifies how many seconds behind the source the replica must lag. An event received
from the source is not executed until at least interval seconds later than its execution on the source.
The default is 0. An error occurs if interval is not a nonnegative integer in the range from 0 to 231−1. For
more information, see Section 17.3.10, “Delayed Replication”. This option was added in MySQL 5.6.0.
MASTER_BIND is for use on replicas having multiple network interfaces, and determines which of the
replica's network interfaces is chosen for connecting to the source.
The address configured with this option, if any, can be seen in the Master_Bind column of the output
from SHOW SLAVE STATUS. If you are using tables for the replication metadata repositories (the server
was started with master_info_repository=TABLE), the value can also be seen as the Master_bind
column of the mysql.slave_master_info table.
The ability to bind a replica to a specific network interface was added in MySQL 5.6.2. This is also
supported in MySQL NDB Cluster 7.3 and later.
MASTER_HEARTBEAT_PERIOD sets the interval in seconds between replication heartbeats. Whenever the
source's binary log is updated with an event, the waiting period for the next heartbeat is reset. interval
is a decimal value having the range 0 to 4294967 seconds and a resolution in milliseconds; the smallest
nonzero value is 0.001. Heartbeats are sent by the source only if there are no unsent events in the binary
log file for a period longer than interval.
If you are logging source connection information to tables, MASTER_HEARTBEAT_PERIOD can be seen as
the value of the Heartbeat column of the mysql.slave_master_info table.

Setting interval to 0 disables heartbeats altogether. The default value for interval is equal to the
value of slave_net_timeout divided by 2.
Setting @@GLOBAL.slave_net_timeout to a value less than that of the current heartbeat interval results
in a warning being issued. The effect of issuing RESET SLAVE on the heartbeat interval is to reset it to the
default value.
MASTER_LOG_FILE and MASTER_LOG_POS are the coordinates at which the replication I/O thread should
begin reading from the source the next time the thread starts. RELAY_LOG_FILE and RELAY_LOG_POS
are the coordinates at which the replication SQL thread should begin reading from the relay log the
next time the thread starts. If you specify either of MASTER_LOG_FILE or MASTER_LOG_POS, you
cannot specify RELAY_LOG_FILE or RELAY_LOG_POS. In MySQL 5.6.5 and later, if you specify either
of MASTER_LOG_FILE or MASTER_LOG_POS, you also cannot specify MASTER_AUTO_POSITION =
1 (described later in this section). If neither of MASTER_LOG_FILE or MASTER_LOG_POS is specified,
the replica uses the last coordinates of the replication SQL thread before CHANGE MASTER TO was
issued. This ensures that there is no discontinuity in replication, even if the replication SQL thread was late
compared to the replication I/O thread, when you merely want to change, say, the password to use.
MASTER_AUTO_POSITION was added in MySQL 5.6.5. If MASTER_AUTO_POSITION = 1 is used with
CHANGE MASTER TO, the replica attempts to connect to the source using the GTID-based replication
protocol.
When using GTIDs, the replica tells the source which transactions it has already received, executed,
or both. To compute this set, it reads the global value of gtid_executed and the value of the
Retrieved_gtid_set column from SHOW SLAVE STATUS. Since the GTID of the last transmitted
transaction is included in Retrieved_gtid_set even if the transaction was only partially transmitted, the
last received GTID is subtracted from this set. Thus, the replica computes the following set:
UNION(@@GLOBAL.gtid_executed, Retrieved_gtid_set - last_received_GTID)
This set is sent to the source as part of the initial handshake, and the source sends back all transactions
that it has executed which are not part of the set. If any of these transactions have been already purged
from the source's binary log, the source sends the error ER_MASTER_HAS_PURGED_REQUIRED_GTIDS to
the replica, and replication does not start.
When GTID-based replication is employed, the coordinates represented by MASTER_LOG_FILE and
MASTER_LOG_POS are not used, and global transaction identifiers are used instead. Thus the use of either
or both of these options together with MASTER_AUTO_POSITION causes an error.
Beginning with MySQL 5.6.10, you can see whether replication is running with autopositioning enabled by
checking the output of SHOW SLAVE STATUS. (Bug #15992220)
gtid_mode must also be enabled before issuing CHANGE MASTER TO ... MASTER_AUTO_POSITION
= 1. Otherwise, the statement fails with an error.
To revert to the older file-based replication protocol after using GTIDs, you can issue a new CHANGE
MASTER TO statement that specifies MASTER_AUTO_POSITION = 0, as well as at least one of
MASTER_LOG_FILE or MASTER_LOG_POS.
CHANGE MASTER TO deletes all relay log files and starts a new one, unless you specify
RELAY_LOG_FILE or RELAY_LOG_POS. In that case, relay log files are kept; the relay_log_purge
global variable is set silently to 0.
Prior to MySQL 5.6.2, RELAY_LOG_FILE required an absolute path. Beginning with MySQL 5.6.2, the path
can be relative, in which case it is assumed to be relative to the replica's data directory. (Bug #12190)

IGNORE_SERVER_IDS takes a comma-separated list of 0 or more server IDs. Events originating from the
corresponding servers are ignored, with the exception of log rotation and deletion events, which are still
recorded in the relay log.
In circular replication, the originating server normally acts as the terminator of its own events, so that they
are not applied more than once. Thus, this option is useful in circular replication when one of the servers
in the circle is removed. Suppose that you have a circular replication setup with 4 servers, having server
IDs 1, 2, 3, and 4, and server 3 fails. When bridging the gap by starting replication from server 2 to server
4, you can include IGNORE_SERVER_IDS = (3) in the CHANGE MASTER TO statement that you issue on
server 4 to tell it to use server 2 as its source instead of server 3. Doing so causes it to ignore and not to
propagate any statements that originated with the server that is no longer in use.
When a CHANGE MASTER TO statement is issued without any IGNORE_SERVER_IDS option, any existing
list is preserved. To clear the list of ignored servers, it is necessary to use the option with an empty list:
CHANGE MASTER TO IGNORE_SERVER_IDS = ();
RESET SLAVE ALL has no effect on the server ID list. This issue is fixed in MySQL 5.7. (Bug #18816897)
If IGNORE_SERVER_IDS contains the server's own ID and the server was started with the --replicate-
same-server-id option enabled, an error results.
In MySQL 5.6, the connection metadata repository and the output of SHOW SLAVE STATUS provide the
list of servers that are currently ignored. For more information, see Section 17.2.2.2, “Replication Metadata
Repositories”, and Section 13.7.5.35, “SHOW SLAVE STATUS Statement”.
In MySQL 5.6, invoking CHANGE MASTER TO causes the previous values for MASTER_HOST,
MASTER_PORT, MASTER_LOG_FILE, and MASTER_LOG_POS to be written to the error log, along with other
information about the replica's state prior to execution.
In MySQL 5.6.7 and later, CHANGE MASTER TO causes an implicit commit of an ongoing transaction. See
Section 13.3.3, “Statements That Cause an Implicit Commit”.
CHANGE MASTER TO is useful for setting up a replica when you have the snapshot of the source and
have recorded the source binary log coordinates corresponding to the time of the snapshot. After
loading the snapshot into the replica to synchronize it with the source, you can run CHANGE MASTER
TO MASTER_LOG_FILE='log_name', MASTER_LOG_POS=log_pos on the replica to specify the
coordinates at which the replica should begin reading the source's binary log.
The following example changes the source server the replica uses and establishes the source's binary
log coordinates from which the replica begins reading. This is used when you want to set up the replica to
replicate the source:
CHANGE MASTER TO
  MASTER_HOST='source2.example.com',
  MASTER_USER='replication',
  MASTER_PASSWORD='bigs3cret',
  MASTER_PORT=3306,
  MASTER_LOG_FILE='source2-bin.001',
  MASTER_LOG_POS=4,
  MASTER_CONNECT_RETRY=10;
The next example shows an operation that is less frequently employed. It is used when the replica
has relay log files that you want it to execute again for some reason. To do this, the source need not
be reachable. You need only use CHANGE MASTER TO and start the SQL thread (START SLAVE
SQL_THREAD):
CHANGE MASTER TO
  RELAY_LOG_FILE='replica-relay-bin.006',

RELAY_LOG_POS=4025;
The following table shows the maximum permissible length for the string-valued options.
Option
Maximum Length
MASTER_HOST
60
MASTER_USER
16
MASTER_PASSWORD
32
MASTER_LOG_FILE
255
RELAY_LOG_FILE
255
MASTER_SSL_CA
255
MASTER_SSL_CAPATH
255
MASTER_SSL_CERT
255
MASTER_SSL_CRL
255
MASTER_SSL_CRLPATH
255
MASTER_SSL_KEY
255
MASTER_SSL_CIPHER
511

#### 13.4.2.2 MASTER_POS_WAIT() Statement

SELECT MASTER_POS_WAIT('source_log_file', source_log_pos [, timeout])
This is actually a function, not a statement. It is used to ensure that the replica has read and executed
events up to a given position in the source's binary log. See Section 12.20, “Miscellaneous Functions”, for
a full description.

#### 13.4.2.3 RESET SLAVE Statement

RESET SLAVE [ALL]
RESET SLAVE makes the replica forget its replication position in the source's binary log. This statement
is meant to be used for a clean start: It clears the replication metadata repositories, deletes all the
relay log files, and starts a new relay log file. It also resets to 0 the replication delay specified with
the MASTER_DELAY option to CHANGE MASTER TO. RESET SLAVE does not change the values of
gtid_executed or gtid_purged. To use RESET SLAVE, the replication threads must be stopped, so
on a running replica use STOP SLAVE before issuing RESET SLAVE.
Note
All relay log files are deleted, even if they have not been completely executed by
the replication SQL thread. (This is a condition likely to exist on a replica if you have
issued a STOP SLAVE statement or if the replica is highly loaded.)
In MySQL 5.6 (unlike the case in MySQL 5.1 and earlier), RESET SLAVE does not change any replication
connection parameters such as the source's host name and port or the replication user account name and
password, which are retained in memory. This means that START SLAVE can be issued without requiring a
CHANGE MASTER TO statement following RESET SLAVE.
Connection parameters are reset if the replica mysqld is shut down following RESET SLAVE. In MySQL
5.6.3 and later, you can instead use RESET SLAVE ALL to reset these connection parameters (Bug
#11809016).

RESET SLAVE ALL does not clear the IGNORE_SERVER_IDS list set by CHANGE MASTER TO. This issue
is fixed in MySQL 5.7. (Bug #18816897)
In MySQL 5.6.7 and later, RESET SLAVE causes an implicit commit of an ongoing transaction. See
Section 13.3.3, “Statements That Cause an Implicit Commit”.
If the replication SQL thread was in the middle of replicating temporary tables when it was stopped, and
RESET SLAVE is issued, these replicated temporary tables are deleted on the replica.
Note
When used on an NDB Cluster replica SQL node, RESET SLAVE clears the
mysql.ndb_apply_status table. You should keep in mind when using this
statement that ndb_apply_status uses the NDB storage engine and so is shared
by all SQL nodes attached to the replica cluster.
Beginning with MySQL NDB Cluster 7.4.9, you can override this behavior by issuing
SET GLOBAL @@ndb_clear_apply_status=OFF prior to executing RESET
SLAVE, which keeps the replica from purging the ndb_apply_status table in
such cases.

#### 13.4.2.4 SET GLOBAL sql_slave_skip_counter Statement

SET GLOBAL sql_slave_skip_counter = N
This statement skips the next N events from the source. This is useful for recovering from replication stops
caused by a statement.
This statement is valid only when the replication threads are not running. Otherwise, it produces an error.
When using this statement, it is important to understand that the binary log is actually organized as a
sequence of groups known as event groups. Each event group consists of a sequence of events.
• For transactional tables, an event group corresponds to a transaction.
• For nontransactional tables, an event group corresponds to a single SQL statement.
Note
A single transaction can contain changes to both transactional and nontransactional
tables.
When you use SET GLOBAL sql_slave_skip_counter to skip events and the result is in the middle
of a group, the replica continues to skip events until it reaches the end of the group. Execution then starts
with the next event group.

#### 13.4.2.5 START SLAVE Statement

START SLAVE [thread_types] [until_option] [connection_options]
thread_types:
    [thread_type [, thread_type] ... ]
thread_type:
    IO_THREAD | SQL_THREAD
until_option:
    UNTIL {   {SQL_BEFORE_GTIDS | SQL_AFTER_GTIDS} = gtid_set

|   MASTER_LOG_FILE = 'log_name', MASTER_LOG_POS = log_pos
          |   RELAY_LOG_FILE = 'log_name', RELAY_LOG_POS = log_pos
          |   SQL_AFTER_MTS_GAPS  }
connection_options:
    [USER='user_name'] [PASSWORD='user_pass'] [DEFAULT_AUTH='plugin_name'] [PLUGIN_DIR='plugin_dir']
gtid_set:
    uuid_set [, uuid_set] ...
    | ''
uuid_set:
    uuid:interval[:interval]...
uuid:
    hhhhhhhh-hhhh-hhhh-hhhh-hhhhhhhhhhhh
h:
    [0-9,A-F]
interval:
    n[-n]
    (n >= 1)
START SLAVE with no thread_type options starts both of the replication threads. The I/O thread reads
events from the replication source server and stores them in the relay log. The SQL thread reads events
from the relay log and executes them. START SLAVE requires the SUPER privilege.
If START SLAVE succeeds in starting the replication threads, it returns without any error. However, even
in that case, it might be that the replication threads start and then later stop (for example, because they
do not manage to connect to the source or read its binary log, or some other problem). START SLAVE
does not warn you about this. You must check the replica's error log for error messages generated by the
replication threads, or check that they are running satisfactorily with SHOW SLAVE STATUS.
START SLAVE causes an implicit commit of an ongoing transaction. See Section 13.3.3, “Statements That
Cause an Implicit Commit”.
Beginning with MySQL 5.6.11, gtid_next must be set to AUTOMATIC before issuing this statement (Bug
#16062608).
START SLAVE supports pluggable user-password authentication with the USER, PASSWORD,
DEFAULT_AUTH and PLUGIN_DIR options, as described in the following list:
• USER: User name. Cannot be set to an empty or null string, or left unset if PASSWORD is used.
• PASSWORD: Password.
• DEFAULT_AUTH: Name of plugin; default is MySQL native authentication.
• PLUGIN_DIR: Location of plugin.
You cannot use the SQL_THREAD option when specifying any of USER, PASSWORD, DEFAULT_AUTH, or
PLUGIN_DIR, unless the IO_THREAD option is also provided.
For more information, see Section 6.2.11, “Pluggable Authentication”.
If an insecure connection is used with any these options, the server issues the warning Sending
passwords in plain text without SSL/TLS is extremely insecure.

START SLAVE ... UNTIL supports two additional options for use with global transaction identifiers
(GTIDs) (see Section 17.1.3, “Replication with Global Transaction Identifiers”). Each of these takes a
set of one or more global transaction identifiers gtid_set as an argument (see GTID Sets, for more
information).
When no thread_type is specified, START SLAVE UNTIL SQL_BEFORE_GTIDS causes the replication
SQL thread to process transactions until it has reached the first transaction whose GTID is listed in the
gtid_set. START SLAVE UNTIL SQL_AFTER_GTIDS causes the replication threads to process all
transactions until the last transaction in the gtid_set has been processed by both threads. In other
words, START SLAVE UNTIL SQL_BEFORE_GTIDS causes the replication SQL thread to process all
transactions occurring before the first GTID in the gtid_set is reached, and START SLAVE UNTIL
SQL_AFTER_GTIDS causes the replication threads to handle all transactions, including those whose
GTIDs are found in gtid_set, until each has encountered a transaction whose GTID is not part of the set.
SQL_BEFORE_GTIDS and SQL_AFTER_GTIDS each support the SQL_THREAD and IO_THREAD options,
although using IO_THREAD with them currently has no effect.
For example, START SLAVE SQL_THREAD UNTIL SQL_BEFORE_GTIDS =
3E11FA47-71CA-11E1-9E33-C80AA9429562:11-56 causes the replication SQL thread to process
all transactions originating from the source whose server_uuid is 3E11FA47-71CA-11E1-9E33-
C80AA9429562 until it encounters the transaction having sequence number 11; it then stops without
processing this transaction. In other words, all transactions up to and including the transaction
with sequence number 10 are processed. Executing START SLAVE SQL_THREAD UNTIL
SQL_AFTER_GTIDS = 3E11FA47-71CA-11E1-9E33-C80AA9429562:11-56, on the other hand,
would cause the replication SQL thread to obtain all transactions just mentioned from the source, including
all of the transactions having the sequence numbers 11 through 56, and then to stop without processing
any additional transactions; that is, the transaction having sequence number 56 would be the last
transaction fetched by the replication SQL thread.
Prior to MySQL 5.6.14, SQL_AFTER_GTIDS did not stop the replica once the indicated transaction was
completed, but waited until another GTID event was received (Bug #14767986).
Use the START SLAVE UNTIL SQL_AFTER_MTS_GAPS statement to cause a multithreaded replica's
SQL threads to run until no more gaps are found in the relay log, and then to stop. This statement can
take an SQL_THREAD option, but the effects of the statement remain unchanged. It has no effect on
the replication I/O thread (and cannot be used with the IO_THREAD option). START SLAVE UNTIL
SQL_AFTER_MTS_GAPS should be used before switching the replica from multithreaded mode to single-
threaded mode (that is, when resetting slave_parallel_workers back to 0 from a positive, nonzero
value) after the replica has failed with errors in multithreaded mode.
To change a failed multithreaded replica to single-threaded mode, you can issue the following series of
statements, in the order shown:
START SLAVE UNTIL SQL_AFTER_MTS_GAPS;
SET @@GLOBAL.slave_parallel_workers = 0;
START SLAVE SQL_THREAD;
If you were running the failed multithreaded replica with relay_log_recovery enabled, then you must
issue START SLAVE UNTIL SQL_AFTER_MTS_GAPS prior to executing CHANGE MASTER TO. Otherwise
the latter statement fails.
Note
It is possible to view the entire text of a running START SLAVE ...
statement, including any USER or PASSWORD values used, in the output of

SHOW PROCESSLIST. This is also true for the text of a running CHANGE
MASTER TO statement, including any values it employs for MASTER_USER or
MASTER_PASSWORD.
START SLAVE sends an acknowledgment to the user after both the I/O thread and the SQL thread have
started. However, the I/O thread may not yet have connected. For this reason, a successful START SLAVE
causes SHOW SLAVE STATUS to show Slave_SQL_Running=Yes, but this does not guarantee that
Slave_IO_Running=Yes (because Slave_IO_Running=Yes only if the I/O thread is running and
connected). For more information, see Section 13.7.5.35, “SHOW SLAVE STATUS Statement”, and
Section 17.1.5.1, “Checking Replication Status”.
You can add IO_THREAD and SQL_THREAD options to the statement to name which of the threads to
start. The SQL_THREAD option is disallowed when specifying any of USER, PASSWORD, DEFAULT_AUTH, or
PLUGIN_DIR, unless the IO_THREAD option is also provided.
An UNTIL clause (until_option, in the preceding grammar) may be added to specify that the replica
should start and run until the SQL thread reaches a given point in the source's binary log, specified by the
MASTER_LOG_POS and MASTER_LOG_FILE options, or a given point in the replica's relay log, indicated
with the RELAY_LOG_POS and RELAY_LOG_FILE options. When the SQL thread reaches the point
specified, it stops. If the SQL_THREAD option is specified in the statement, it starts only the SQL thread.
Otherwise, it starts both replication threads. If the SQL thread is running, the UNTIL clause is ignored and
a warning is issued. You cannot use an UNTIL clause with the IO_THREAD option.
It is also possible with START SLAVE UNTIL to specify a stop point relative to a given GTID or set of
GTIDs using one of the options SQL_BEFORE_GTIDS or SQL_AFTER_GTIDS, as explained previously in
this section. When using one of these options, you can specify SQL_THREAD, IO_THREAD, both of these,
or neither of them. If you specify only SQL_THREAD, then only the replication SQL thread is affected by the
statement; if only IO_THREAD is used, then only the replication I/O thread is affected. If both SQL_THREAD
and IO_THREAD are used, or if neither of them is used, then both the replication threads are affected by
the statement.
The UNTIL clause is not supported for multithreaded replicas except when also using
SQL_AFTER_MTS_GAPS.
For an UNTIL clause, you must specify any one of the following:
• Both a log file name and a position in that file
• Either of SQL_BEFORE_GTIDS or SQL_AFTER_GTIDS
• SQL_AFTER_MTS_GAPS
Do not mix binary log and relay log options. Do not mix log file options with GTID options.
Any UNTIL condition is reset by a subsequent STOP SLAVE statement, a START SLAVE statement that
includes no UNTIL clause, or a server restart.
When specifying a log file and position, you can use the IO_THREAD option with START SLAVE ...
UNTIL even though only the SQL thread is affected by this statement. The IO_THREAD option is
ignored in such cases. The preceding restriction does not apply when using one of the GTID options
(SQL_BEFORE_GTIDS and SQL_AFTER_GTIDS); the GTID options support both SQL_THREAD and
IO_THREAD, as explained previously in this section.
The UNTIL clause can be useful for debugging replication, or to cause replication to proceed until just
before the point where you want to avoid having the replica replicate an event. For example, if an unwise
DROP TABLE statement was executed on the source, you can use UNTIL to tell the replica to execute up
