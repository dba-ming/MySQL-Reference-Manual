# 5.2 The MySQL Data Directory

> Chapter: Chapter 5 MySQL Server Administration | Source PDF pages: 790–790

Note
If a thread is updating a nontransactional table, an operation such as a multiple-
row UPDATE or INSERT may leave the table partially updated because the
operation can terminate before completion.
If the server is a source replication server, it treats threads associated with currently connected replicas
like other client threads. That is, each one is marked as killed and exits when it next checks its state.
If the server is a replica, it stops the I/O and SQL threads, if they are active, before marking client
threads as killed. The SQL thread is permitted to finish its current statement (to avoid causing
replication problems), and then stops. If the SQL thread is in the middle of a transaction at this point,
the server waits until the current replication event group (if any) has finished executing, or until the user
issues a KILL QUERY or KILL CONNECTION statement. See also Section 13.4.2.6, “STOP SLAVE
Statement”. Since nontransactional statements cannot be rolled back, in order to guarantee crash-safe
replication, only transactional tables should be used.
Note
To guarantee crash safety on the replica, you must run the replica with --
relay-log-recovery enabled.
See also Section 17.2.2, “Relay Log and Replication Metadata Repositories”).
5. The server shuts down or closes storage engines.
At this stage, the server flushes the table cache and closes all open tables.
Each storage engine performs any actions necessary for tables that it manages. InnoDB flushes its
buffer pool to disk (unless innodb_fast_shutdown is 2), writes the current LSN to the tablespace,
and terminates its own internal threads. MyISAM flushes any pending index writes for a table.
6. The server exits.

## 5.2 The MySQL Data Directory

Information managed by the MySQL server is stored under a directory known as the data directory. The
following list briefly describes the items typically found in the data directory, with cross references for
additional information:
• Data directory subdirectories. Each subdirectory of the data directory is a database directory and
corresponds to a database managed by the server. All MySQL installations have certain standard
databases:
• The mysql directory corresponds to the mysql system database, which contains information required
by the MySQL server as it runs. See Section 5.3, “The mysql System Database”.
• The performance_schema directory corresponds to the Performance Schema, which provides
information used to inspect the internal execution of the server at runtime. See Chapter 22, MySQL
Performance Schema.
• The ndbinfo directory corresponds to the ndbinfo database that stores information specific to NDB
Cluster (present only for installations built to include NDB Cluster). See Section 18.6.15, “ndbinfo: The
NDB Cluster Information Database”.
Other subdirectories correspond to databases created by users or applications.
