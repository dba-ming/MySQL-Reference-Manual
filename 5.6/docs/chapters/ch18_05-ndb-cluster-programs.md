# 18.5 NDB Cluster Programs

> Chapter: Chapter 18 MySQL NDB Cluster 7.3 and NDB Cluster 7.4 | Source PDF pages: 2839–2987

Regardless of the transporter used, NDB attempts to make sure that communication with data node
processes is done using chunks that are as large as possible since this benefits all types of data
transmission.

## 18.5 NDB Cluster Programs

Using and managing an NDB Cluster requires several specialized programs, which we describe in this
chapter. We discuss the purposes of these programs in an NDB Cluster, how to use the programs, and
what startup options are available for each of them.
These programs include the NDB Cluster data, management, and SQL node processes (ndbd, ndbmtd,
ndb_mgmd, and mysqld) and the management client (ndb_mgm).
For information about using mysqld as an NDB Cluster process, see Section 18.6.10, “MySQL Server
Usage for NDB Cluster”.
Other NDB utility, diagnostic, and example programs are included with the NDB Cluster distribution. These
include ndb_restore, ndb_show_tables, and ndb_config. These programs are also covered in this
section.

### 18.5.1 ndbd — The NDB Cluster Data Node Daemon

ndbd is the process that is used to handle all the data in tables using the NDB Cluster storage engine. This
is the process that empowers a data node to accomplish distributed transaction handling, node recovery,
checkpointing to disk, online backup, and related tasks.
In an NDB Cluster, a set of ndbd processes cooperate in handling data. These processes can execute
on the same computer (host) or on different computers. The correspondences between data nodes and
Cluster hosts is completely configurable.
Options that can be used with ndbd are shown in the following table. Additional descriptions follow the
table.
Table 18.17 Command-line options used with the program ndbd
Format
Description
Added, Deprecated, or
Removed
--bind-address=name
Local bind address
(Supported in all NDB releases
based on MySQL 5.6)
--character-sets-dir=path
Directory containing character
sets
(Supported in all NDB releases
based on MySQL 5.6)
--connect-delay=#
Obsolete synonym for --connect-
retry-delay, which should be used
instead of this option
DEPRECATED: NDB 7.4.9
--connect-retries=#
Set the number of times to retry
a connection before giving up;
0 means 1 attempt only (and
no retries); -1 means continue
retrying indefinitely
(Supported in all NDB releases
based on MySQL 5.6)
--connect-retry-delay=#
Time to wait between attempts
to contact a management server,
in seconds; 0 means do not wait
between attempts
ADDED: NDB 7.4.9
--connect-
string=connection_string,
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)

Format
Description
Added, Deprecated, or
Removed
-c connection_string
--core-file
Write core file on error; used in
debugging
(Supported in all NDB releases
based on MySQL 5.6)
--daemon,
-d
Start ndbd as daemon (default);
override with --nodaemon
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-extra-
file=path
Read given file after global files
are read
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-file=path
Read default options from given
file only
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-group-
suffix=string
Also read groups with
concat(group, suffix)
(Supported in all NDB releases
based on MySQL 5.6)
--foreground
Run ndbd in foreground, provided
for debugging purposes (implies --
nodaemon)
(Supported in all NDB releases
based on MySQL 5.6)
--help,
-?
Display help text and exit
(Supported in all NDB releases
based on MySQL 5.6)
--initial
Perform initial start of ndbd,
including file system cleanup;
consult documentation before
using this option
(Supported in all NDB releases
based on MySQL 5.6)
--initial-start
Perform partial initial start
(requires --nowait-nodes)
(Supported in all NDB releases
based on MySQL 5.6)
--install[=name]
Used to install data node process
as Windows service; does not
apply on other platforms
(Supported in all NDB releases
based on MySQL 5.6)
--login-path=path
Read given path from login file
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-
connectstring=connection_string,
-c connection_string
Set connect string for
connecting to ndb_mgmd.
Syntax: "[nodeid=id;]
[host=]hostname[:port]".
Overrides entries in
NDB_CONNECTSTRING and
my.cnf
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-mgmd-
host=connection_string,
-c connection_string
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-nodeid=#
Set node ID for this node,
overriding any ID set by --ndb-
connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--nodaemon
Do not start ndbd as daemon;
provided for testing purposes
(Supported in all NDB releases
based on MySQL 5.6)

Format
Description
Added, Deprecated, or
Removed
--no-defaults
Do not read default options from
any option file other than login file
(Supported in all NDB releases
based on MySQL 5.6)
--nostart,
-n
Do not start ndbd immediately;
ndbd waits for command to start
from ndb_mgm
(Supported in all NDB releases
based on MySQL 5.6)
--nowait-nodes=list
Do not wait for these data nodes
to start (takes comma-separated
list of node IDs); requires --ndb-
nodeid
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-optimized-node-
selection
Enable optimizations for selection
of nodes for transactions. Enabled
by default; use --skip-ndb-
optimized-node-selection to
disable
(Supported in all NDB releases
based on MySQL 5.6)
--print-defaults
Print program argument list and
exit
(Supported in all NDB releases
based on MySQL 5.6)
--remove[=name]
Used to remove data node
process that was previously
installed as Windows service;
does not apply on other platforms
(Supported in all NDB releases
based on MySQL 5.6)
--usage,
-?
Display help text and exit; same
as --help
(Supported in all NDB releases
based on MySQL 5.6)
--verbose,
-v
Write extra debugging information
to node log
(Supported in all NDB releases
based on MySQL 5.6)
--version,
-V
Display version information and
exit
(Supported in all NDB releases
based on MySQL 5.6)
Note
All of these options also apply to the multithreaded version of this program
(ndbmtd) and you may substitute “ndbmtd” for “ndbd” wherever the latter occurs in
this section.
• --bind-address
Command-Line Format
--bind-address=name
Type
String
Default Value
Causes ndbd to bind to a specific network interface (host name or IP address). This option has no
default value.
• --character-sets-dir
Command-Line Format
--character-sets-dir=path

Directory containing character sets.
• --connect-delay=#
Command-Line Format
--connect-delay=#
Deprecated
5.6.28-ndb-7.4.9
Type
Numeric
Default Value
5
Minimum Value
0
Maximum Value
3600
Determines the time to wait between attempts to contact a management server when starting (the
number of attempts is controlled by the --connect-retries option). The default is 5 seconds.
This option is deprecated in NDB 7.4.9, and is subject to removal in a future release of NDB Cluster. Use
--connect-retry-delay instead.
• --connect-retries=#
Command-Line Format
--connect-retries=#
Type
Numeric
Default Value
12
Minimum Value
0
Maximum Value
65535
Set the number of times to retry a connection before giving up; 0 means 1 attempt only (and no retries).
The default is 12 attempts. The time to wait between attempts is controlled by the --connect-retry-
delay option in MySQL NDB 7.4.9 and later (previously, this was --connect-delay).
• --connect-string
Command-Line Format
--connect-string=connection_string
Type
String
Default Value
[none]
Same as --ndb-connectstring.
• --connect-retry-delay=#
Command-Line Format
--connect-retry-delay=#
Introduced
5.6.28-ndb-7.4.9
Type
Numeric
Default Value
5
Minimum Value
0
Maximum Value
4294967295
Determines the time to wait between attempts to contact a management server when starting (the time
between attempts is controlled by the --connect-retries option). The default is 5 seconds.

This option was added in NDB 7.4.9, and is intended to take the place of the --connect-delay option,
which is now deprecated and subject to removal in a future release of NDB Cluster.
• --core-file
Command-Line Format
--core-file
Write core file on error; used in debugging.
• --daemon, -d
Command-Line Format
--daemon
Instructs ndbd or ndbmtd to execute as a daemon process. This is the default behavior. --nodaemon
can be used to prevent the process from running as a daemon.
This option has no effect when running ndbd or ndbmtd on Windows platforms.
• --defaults-extra-file
Command-Line Format
--defaults-extra-file=path
Type
String
Default Value
[none]
Read given file after global files are read.
• --defaults-file
Command-Line Format
--defaults-file=path
Type
String
Default Value
[none]
Read default options from given file only.
• --defaults-group-suffix
Command-Line Format
--defaults-group-suffix=string
Type
String
Default Value
[none]
Also read groups with concat(group, suffix).
• --foreground
Command-Line Format
--foreground
Causes ndbd or ndbmtd to execute as a foreground process, primarily for debugging purposes. This
option implies the
d
option

• --help
Command-Line Format
--help
Display help text and exit.
• --initial
Command-Line Format
--initial
Instructs ndbd to perform an initial start. An initial start erases any files created for recovery purposes by
earlier instances of ndbd. It also re-creates recovery log files. On some operating systems, this process
can take a substantial amount of time.
An --initial start is to be used only when starting the ndbd process under very special
circumstances; this is because this option causes all files to be removed from the NDB Cluster file
system and all redo log files to be re-created. These circumstances are listed here:
• When performing a software upgrade which has changed the contents of any files.
• When restarting the node with a new version of ndbd.
• As a measure of last resort when for some reason the node restart or system restart repeatedly fails.
In this case, be aware that this node can no longer be used to restore data due to the destruction of
the data files.
Warning
To avoid the possibility of eventual data loss, it is recommended that you not
use the --initial option together with StopOnError = 0. Instead, set
StopOnError to 0 in config.ini only after the cluster has been started, then
restart the data nodes normally—that is, without the --initial option. See
the description of the StopOnError parameter for a detailed explanation of this
issue. (Bug #24945638)
Use of this option prevents the StartPartialTimeout and StartPartitionedTimeout
configuration parameters from having any effect.
Important
This option does not affect either of the following types of files:
• Backup files that have already been created by the affected node
• NDB Cluster Disk Data files (see Section 18.6.11, “NDB Cluster Disk Data
Tables”).
This option also has no effect on recovery of data by a data node that is just
starting (or restarting) from data nodes that are already running. This recovery of
data occurs automatically, and requires no user intervention in an NDB Cluster
that is running normally.
It is permissible to use this option when starting the cluster for the very first time (that is, before any data
node files have been created); however, it is not necessary to do so.

• --initial-start
Command-Line Format
--initial-start
This option is used when performing a partial initial start of the cluster. Each node should be started with
this option, as well as --nowait-nodes.
Suppose that you have a 4-node cluster whose data nodes have the IDs 2, 3, 4, and 5, and you wish to
perform a partial initial start using only nodes 2, 4, and 5—that is, omitting node 3:
$> ndbd --ndb-nodeid=2 --nowait-nodes=3 --initial-start
$> ndbd --ndb-nodeid=4 --nowait-nodes=3 --initial-start
$> ndbd --ndb-nodeid=5 --nowait-nodes=3 --initial-start
When using this option, you must also specify the node ID for the data node being started with the --
ndb-nodeid option.
Important
Do not confuse this option with the --nowait-nodes option for ndb_mgmd,
which can be used to enable a cluster configured with multiple management
servers to be started without all management servers being online.
• --install[=name]
Command-Line Format
--install[=name]
Platform Specific
Windows
Type
String
Default Value
ndbd
Causes ndbd to be installed as a Windows service. Optionally, you can specify a name for the service;
if not set, the service name defaults to ndbd. Although it is preferable to specify other ndbd program
options in a my.ini or my.cnf configuration file, it is possible to use together with --install.
However, in such cases, the --install option must be specified first, before any other options are
given, for the Windows service installation to succeed.
It is generally not advisable to use this option together with the --initial option, since this causes
the data node file system to be wiped and rebuilt every time the service is stopped and started. Extreme
care should also be taken if you intend to use any of the other ndbd options that affect the starting of
data nodes—including --initial-start, --nostart, and --nowait-nodes—together with --
install, and you should make absolutely certain you fully understand and allow for any possible
consequences of doing so.
The --install option has no effect on non-Windows platforms.
• --login-path
Command-Line Format
--login-path=path
Type
String
Default Value
[none]

• --ndb-connectstring
Command-Line Format
--ndb-connectstring=connection_string
Type
String
Default Value
[none]
Set connect string for connecting to ndb_mgmd. Syntax: "[nodeid=id;][host=]hostname[:port]". Overrides
entries in NDB_CONNECTSTRING and my.cnf.
• --ndb-mgmd-host
Command-Line Format
--ndb-mgmd-host=connection_string
Type
String
Default Value
[none]
Same as --ndb-connectstring.
• --ndb-nodeid
Command-Line Format
--ndb-nodeid=#
Type
Integer
Default Value
[none]
Set node ID for this node, overriding any ID set by --ndb-connectstring.
• --ndb-optimized-node-selection
Command-Line Format
--ndb-optimized-node-selection
Enable optimizations for selection of nodes for transactions. Enabled by default; use --skip-ndb-
optimized-node-selection to disable.
• --nodaemon
Command-Line Format
--nodaemon
Prevents ndbd or ndbmtd from executing as a daemon process. This option overrides the --daemon
option. This is useful for redirecting output to the screen when debugging the binary.
The default behavior for ndbd and ndbmtd on Windows is to run in the foreground, making this option
unnecessary on Windows platforms, where it has no effect.
• --no-defaults
Command-Line Format
--no-defaults
Do not read default options from any option file other than login file.

• --nostart, -n
Command-Line Format
--nostart
Instructs ndbd not to start automatically. When this option is used, ndbd connects to the management
server, obtains configuration data from it, and initializes communication objects. However, it does not
actually start the execution engine until specifically requested to do so by the management server.
This can be accomplished by issuing the proper START command in the management client (see
Section 18.6.1, “Commands in the NDB Cluster Management Client”).
• --nowait-nodes=node_id_1[, node_id_2[, ...]]
Command-Line Format
--nowait-nodes=list
Type
String
Default Value
This option takes a list of data nodes which for which the cluster does not wait for before starting.
This can be used to start the cluster in a partitioned state. For example, to start the cluster with only half
of the data nodes (nodes 2, 3, 4, and 5) running in a 4-node cluster, you can start each ndbd process
with --nowait-nodes=3,5. In this case, the cluster starts as soon as nodes 2 and 4 connect, and
does not wait StartPartitionedTimeout milliseconds for nodes 3 and 5 to connect as it would
otherwise.
If you wanted to start up the same cluster as in the previous example without one ndbd (say, for
example, that the host machine for node 3 has suffered a hardware failure) then start nodes 2, 4, and 5
with --nowait-nodes=3. Then the cluster starts as soon as nodes 2, 4, and 5 connect and does not
wait for node 3 to start.
• --print-defaults
Command-Line Format
--print-defaults
Print program argument list and exit.
• --remove[=name]
Command-Line Format
--remove[=name]
Platform Specific
Windows
Type
String
Default Value
ndbd
Causes an ndbd process that was previously installed as a Windows service to be removed. Optionally,
you can specify a name for the service to be uninstalled; if not set, the service name defaults to ndbd.
The --remove option has no effect on non-Windows platforms.
• --usage
Command-Line Format
--usage
Display help text and exit; same as --help.
• --verbose, -v

Causes extra debug output to be written to the node log.
• --version
Command-Line Format
--version
Display version information and exit.
ndbd generates a set of log files which are placed in the directory specified by DataDir in the
config.ini configuration file.
These log files are listed below. node_id is and represents the node's unique identifier. For example,
ndb_2_error.log is the error log generated by the data node whose node ID is 2.
•   ndb_node_id_error.log is a file containing records of all crashes which the referenced ndbd
process has encountered. Each record in this file contains a brief error string and a reference to a trace
file for this crash. A typical entry in this file might appear as shown here:
Date/Time: Saturday 30 July 2004 - 00:20:01
Type of error: error
Message: Internal program error (failed ndbrequire)
Fault ID: 2341
Problem data: DbtupFixAlloc.cpp
Object of reference: DBTUP (Line: 173)
ProgramName: NDB Kernel
ProcessID: 14909
TraceFile: ndb_2_trace.log.2
***EOM***
Listings of possible ndbd exit codes and messages generated when a data node process shuts down
prematurely can be found in Data Node Error Messages.
Important
The last entry in the error log file is not necessarily the newest one (nor is
it likely to be). Entries in the error log are not listed in chronological order;
rather, they correspond to the order of the trace files as determined in the
ndb_node_id_trace.log.next file (see below). Error log entries are thus
overwritten in a cyclical and not sequential fashion.
•   ndb_node_id_trace.log.trace_id is a trace file describing exactly what happened just before
the error occurred. This information is useful for analysis by the NDB Cluster development team.
It is possible to configure the number of these trace files that are created before old files are overwritten.
trace_id is a number which is incremented for each successive trace file.
• ndb_node_id_trace.log.next is the file that keeps track of the next trace file number to be
assigned.
• ndb_node_id_out.log is a file containing any data output by the ndbd process. This file is created
only if ndbd is started as a daemon, which is the default behavior.
• ndb_node_id.pid is a file containing the process ID of the ndbd process when started as a daemon. It
also functions as a lock file to avoid the starting of nodes with the same identifier.
• ndb_node_id_signal.log is a file used only in debug versions of ndbd, where it is possible to trace
all incoming, outgoing, and internal messages with their data in the ndbd process.

It is recommended not to use a directory mounted through NFS because in some environments this can
cause problems whereby the lock on the .pid file remains in effect even after the process has terminated.
To start ndbd, it may also be necessary to specify the host name of the management server and the port
on which it is listening. Optionally, one may also specify the node ID that the process is to use.
$> ndbd --connect-string="nodeid=2;host=ndb_mgmd.mysql.com:1186"
See Section 18.4.3.3, “NDB Cluster Connection Strings”, for additional information about this issue. For
more information about data node configuration parameters, see Section 18.4.3.6, “Defining NDB Cluster
Data Nodes”.
When ndbd starts, it actually initiates two processes. The first of these is called the “angel process”; its
only job is to discover when the execution process has been completed, and then to restart the ndbd
process if it is configured to do so. Thus, if you attempt to kill ndbd using the Unix kill command, it is
necessary to kill both processes, beginning with the angel process. The preferred method of terminating an
ndbd process is to use the management client and stop the process from there.
The execution process uses one thread for reading, writing, and scanning data, as well as all other
activities. This thread is implemented asynchronously so that it can easily handle thousands of concurrent
actions. In addition, a watch-dog thread supervises the execution thread to make sure that it does not
hang in an endless loop. A pool of threads handles file I/O, with each thread able to handle one open file.
Threads can also be used for transporter connections by the transporters in the ndbd process. In a multi-
processor system performing a large number of operations (including updates), the ndbd process can
consume up to 2 CPUs if permitted to do so.
For a machine with many CPUs it is possible to use several ndbd processes which belong to different
node groups; however, such a configuration is still considered experimental and is not supported for
MySQL 5.6 in a production setting. See Section 18.2.7, “Known Limitations of NDB Cluster”.

### 18.5.2 ndbinfo_select_all — Select From ndbinfo Tables

ndbinfo_select_all is a client program that selects all rows and columns from one or more tables in
the ndbinfo database.
Not all ndbinfo tables available in the mysql client can be read by this program (see later in this section).
In addition, ndbinfo_select_all can show information about some tables internal to ndbinfo which
cannot be accessed using SQL, including the tables and columns metadata tables.
To select from one or more ndbinfo tables using ndbinfo_select_all, it is necessary to supply the
names of the tables when invoking the program as shown here:
$> ndbinfo_select_all table_name1  [table_name2] [...]
For example:
$> ndbinfo_select_all logbuffers logspaces
== logbuffers ==
node_id log_type        log_id  log_part        total   used    high
5       0       0       0       33554432        262144  0
6       0       0       0       33554432        262144  0
7       0       0       0       33554432        262144  0
8       0       0       0       33554432        262144  0
== logspaces ==
node_id log_type        log_id  log_part        total   used    high
5       0       0       0       268435456       0       0
5       0       0       1       268435456       0       0
5       0       0       2       268435456       0       0
5       0       0       3       268435456       0       0

6       0       0       0       268435456       0       0
6       0       0       1       268435456       0       0
6       0       0       2       268435456       0       0
6       0       0       3       268435456       0       0
7       0       0       0       268435456       0       0
7       0       0       1       268435456       0       0
7       0       0       2       268435456       0       0
7       0       0       3       268435456       0       0
8       0       0       0       268435456       0       0
8       0       0       1       268435456       0       0
8       0       0       2       268435456       0       0
8       0       0       3       268435456       0       0
$>
Options that can be used with ndbinfo_select_all are shown in the following table. Additional
descriptions follow the table.
Table 18.18 Command-line options used with the program ndbinfo_select_all
Format
Description
Added, Deprecated, or
Removed
--character-sets-dir=path
Directory containing character
sets
(Supported in all NDB releases
based on MySQL 5.6)
--connect-retries=#
Number of times to retry
connection before giving up
ADDED: NDB 7.4.9
--connect-retry-delay=#
Number of seconds to wait
between attempts to contact
management server
ADDED: NDB 7.4.9
--connect-
string=connection-string,
-c connection_string
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--core-file
Write core file on error; used in
debugging
(Supported in all NDB releases
based on MySQL 5.6)
--database=db_name,
-d
Name of database where table is
located
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-extra-
file=path
Read given file after global files
are read
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-file=path
Read default options from given
file only
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-group-
suffix=string
Also read groups with
concat(group, suffix)
(Supported in all NDB releases
based on MySQL 5.6)
--delay=#
Set delay in seconds between
loops
(Supported in all NDB releases
based on MySQL 5.6)
--help,
-?
Display help text and exit
(Supported in all NDB releases
based on MySQL 5.6)
--login-path=path
Read given path from login file
(Supported in all NDB releases
based on MySQL 5.6)
--loops=#,
-l
Set number of times to perform
select
(Supported in all NDB releases
based on MySQL 5.6)

Format
Description
Added, Deprecated, or
Removed
--ndb-
connectstring=connection-
string,
-c
Set connect string for
connecting to ndb_mgmd.
Syntax: "[nodeid=id;]
[host=]hostname[:port]".
Overrides entries in
NDB_CONNECTSTRING and
my.cnf
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-mgmd-
host=connection-string,
-c
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-nodeid=#
Set node ID for this node,
overriding any ID set by --ndb-
connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--no-defaults
Do not read default options from
any option file other than login file
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-optimized-node-
selection
Enable optimizations for selection
of nodes for transactions. Enabled
by default; use --skip-ndb-
optimized-node-selection to
disable
(Supported in all NDB releases
based on MySQL 5.6)
--parallelism=#,
-p
Set degree of parallelism
(Supported in all NDB releases
based on MySQL 5.6)
--print-defaults
Print program argument list and
exit
(Supported in all NDB releases
based on MySQL 5.6)
--usage,
-?
Display help text and exit; same
as --help
(Supported in all NDB releases
based on MySQL 5.6)
--version,
-V
Display version information and
exit
(Supported in all NDB releases
based on MySQL 5.6)
• --character-sets-dir
Command-Line Format
--character-sets-dir=path
Directory containing character sets.
• --connect-retries
Command-Line Format
--connect-retries=#
Introduced
5.6.28-ndb-7.4.9
Type
Integer
Default Value
12
Minimum Value
0

Maximum Value
12
Number of times to retry connection before giving up.
• --connect-retry-delay
Command-Line Format
--connect-retry-delay=#
Introduced
5.6.28-ndb-7.4.9
Type
Integer
Default Value
5
Minimum Value
0
Maximum Value
5
Number of seconds to wait between attempts to contact management server.
• --connect-string
Command-Line Format
--connect-string=connection-string
Type
String
Default Value
[none]
Same as --ndb-connectstring.
• --core-file
Command-Line Format
--core-file
Write core file on error; used in debugging.
• --defaults-extra-file
Command-Line Format
--defaults-extra-file=path
Type
String
Default Value
[none]
Read given file after global files are read.
• --defaults-file
Command-Line Format
--defaults-file=path
Type
String
Default Value
[none]
Read default options from given file only.
• --defaults-group-suffix
Command-Line Format
--defaults-group-suffix=string
Type
String
Default Value
[none]

Also read groups with concat(group, suffix).
• --delay=seconds
Command-Line Format
--delay=#
Type
Numeric
Default Value
5
Minimum Value
0
Maximum Value
MAX_INT
This option sets the number of seconds to wait between executing loops. Has no effect if --loops is set
to 0 or 1.
• --help
Command-Line Format
--help
Display help text and exit.
• --login-path
Command-Line Format
--login-path=path
Type
String
Default Value
[none]
Read given path from login file.
• --loops=number, -l number
Command-Line Format
--loops=#
Type
Numeric
Default Value
1
Minimum Value
0
Maximum Value
MAX_INT
This option sets the number of times to execute the select. Use --delay to set the time between loops.
• --ndb-connectstring
Command-Line Format
--ndb-connectstring=connection-string
Type
String
Default Value
[none]
Set connect string for connecting to ndb_mgmd. Syntax: "[nodeid=id;][host=]hostname[:port]". Overrides
entries in NDB_CONNECTSTRING and my.cnf.

Type
String
Default Value
[none]
Same as --ndb-connectstring.
• --ndb-nodeid
Command-Line Format
--ndb-nodeid=#
Type
Integer
Default Value
[none]
Set node ID for this node, overriding any ID set by --ndb-connectstring.
• --ndb-optimized-node-selection
Command-Line Format
--ndb-optimized-node-selection
Enable optimizations for selection of nodes for transactions. Enabled by default; use --skip-ndb-
optimized-node-selection to disable.
• --no-defaults
Command-Line Format
--no-defaults
Do not read default options from any option file other than login file.
• --print-defaults
Command-Line Format
--print-defaults
Print program argument list and exit.
• --usage
Command-Line Format
--usage
Display help text and exit; same as --help.
• --version
Command-Line Format
--version
Display version information and exit.
ndbinfo_select_all is unable to read the following tables:
• arbitrator_validity_detail
• arbitrator_validity_summary
• cluster_locks
• cluster_operations
• cluster_transactions

• disk_write_speed_aggregate_node
• locks_per_fragment
• memory_per_fragment
• memoryusage
• operations_per_fragment
• server_locks
• server_operations
• server_transactions
• table_info

### 18.5.3 ndbmtd — The NDB Cluster Data Node Daemon (Multi-Threaded)

ndbmtd is a multithreaded version of ndbd, the process that is used to handle all the data in tables
using the NDBCLUSTER storage engine. ndbmtd is intended for use on host computers having multiple
CPU cores. Except where otherwise noted, ndbmtd functions in the same way as ndbd; therefore, in
this section, we concentrate on the ways in which ndbmtd differs from ndbd, and you should consult
Section 18.5.1, “ndbd — The NDB Cluster Data Node Daemon”, for additional information about running
NDB Cluster data nodes that apply to both the single-threaded and multithreaded versions of the data node
process.
Command-line options and configuration parameters used with ndbd also apply to ndbmtd. For more
information about these options and parameters, see Section 18.5.1, “ndbd — The NDB Cluster Data Node
Daemon”, and Section 18.4.3.6, “Defining NDB Cluster Data Nodes”, respectively.
ndbmtd is also file system-compatible with ndbd. In other words, a data node running ndbd can be
stopped, the binary replaced with ndbmtd, and then restarted without any loss of data. (However,
when doing this, you must make sure that MaxNoOfExecutionThreads is set to an apppriate value
before restarting the node if you wish for ndbmtd to run in multithreaded fashion.) Similarly, an ndbmtd
binary can be replaced with ndbd simply by stopping the node and then starting ndbd in place of the
multithreaded binary. It is not necessary when switching between the two to start the data node binary
using --initial.
Using ndbmtd differs from using ndbd in two key respects:
1. Because ndbmtd runs by default in single-threaded mode (that is, it behaves like ndbd), you
must configure it to use multiple threads. This can be done by setting an appropriate value in
the config.ini file for the MaxNoOfExecutionThreads configuration parameter or the
ThreadConfig configuration parameter. Using MaxNoOfExecutionThreads is simpler, but
ThreadConfig offers more flexibility. For more information about these configuration parameters and
their use, see Multi-Threading Configuration Parameters (ndbmtd).
2. Trace files are generated by critical errors in ndbmtd processes in a somewhat different fashion from
how these are generated by ndbd failures. These differences are discussed in more detail in the next
few paragraphs.
Like ndbd, ndbmtd generates a set of log files which are placed in the directory specified by DataDir in
the config.ini configuration file. Except for trace files, these are generated in the same way and have
the same names as those generated by ndbd.

In the event of a critical error, ndbmtd generates trace files describing what happened just prior to the
error' occurrence. These files, which can be found in the data node's DataDir, are useful for analysis
of problems by the NDB Cluster Development and Support teams. One trace file is generated for each
ndbmtd thread. The names of these files have the following pattern:
ndb_node_id_trace.log.trace_id_tthread_id,
In this pattern, node_id stands for the data node's unique node ID in the cluster, trace_id
is a trace sequence number, and thread_id is the thread ID. For example, in the event of the
failure of an ndbmtd process running as an NDB Cluster data node having the node ID 3 and with
MaxNoOfExecutionThreads equal to 4, four trace files are generated in the data node's data directory.
If the is the first time this node has failed, then these files are named ndb_3_trace.log.1_t1,
ndb_3_trace.log.1_t2, ndb_3_trace.log.1_t3, and ndb_3_trace.log.1_t4. Internally, these
trace files follow the same format as ndbd trace files.
The ndbd exit codes and messages that are generated when a data node process shuts down prematurely
are also used by ndbmtd. See Data Node Error Messages, for a listing of these.
Note
It is possible to use ndbd and ndbmtd concurrently on different data nodes in the
same NDB Cluster. However, such configurations have not been tested extensively;
thus, we cannot recommend doing so in a production setting at this time.

### 18.5.4 ndb_mgmd — The NDB Cluster Management Server Daemon

The management server is the process that reads the cluster configuration file and distributes this
information to all nodes in the cluster that request it. It also maintains a log of cluster activities.
Management clients can connect to the management server and check the cluster's status.
Options that can be used with ndb_mgmd are shown in the following table. Additional descriptions follow
the table.
Table 18.19 Command-line options used with the program ndb_mgmd
Format
Description
Added, Deprecated, or
Removed
--bind-address=host
Local bind address
(Supported in all NDB releases
based on MySQL 5.6)
--character-sets-dir=path
Directory containing character
sets
(Supported in all NDB releases
based on MySQL 5.6)
--config-cache[=TRUE|
FALSE]
Enable management server
configuration cache; true by
default
(Supported in all NDB releases
based on MySQL 5.6)
--config-file=file,
-f file
Specify cluster configuration file;
also specify --reload or --initial to
override configuration cache if
present
(Supported in all NDB releases
based on MySQL 5.6)
--configdir=directory,
--config-dir=directory
Specify cluster management
server configuration cache
directory
(Supported in all NDB releases
based on MySQL 5.6)
--connect-retries=#
Number of times to retry
connection before giving up
ADDED: NDB 7.4.9

Format
Description
Added, Deprecated, or
Removed
--connect-retry-delay=#
Number of seconds to wait
between attempts to contact
management server
ADDED: NDB 7.4.9
--connect-
string=connection_string,
-c connection_string
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--core-file
Write core file on error; used in
debugging
(Supported in all NDB releases
based on MySQL 5.6)
--daemon,
-d
Run ndb_mgmd in daemon mode
(default)
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-extra-
file=path
Read given file after global files
are read
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-file=path
Read default options from given
file only
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-group-
suffix=string
Also read groups with
concat(group, suffix)
(Supported in all NDB releases
based on MySQL 5.6)
--help,
-?
Display help text and exit
(Supported in all NDB releases
based on MySQL 5.6)
--initial
Causes management server to
reload configuration data from
configuration file, bypassing
configuration cache
(Supported in all NDB releases
based on MySQL 5.6)
--install[=name]
Used to install management
server process as Windows
service; does not apply on other
platforms
(Supported in all NDB releases
based on MySQL 5.6)
--interactive
Run ndb_mgmd in interactive
mode (not officially supported in
production; for testing purposes
only)
(Supported in all NDB releases
based on MySQL 5.6)
--log-name=name
Name to use when writing cluster
log messages applying to this
node
(Supported in all NDB releases
based on MySQL 5.6)
--login-path=path
Read given path from login file
(Supported in all NDB releases
based on MySQL 5.6)
--mycnf
Read cluster configuration data
from my.cnf file
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-
connectstring=connection_string,
-c connection_string
Set connect string for
connecting to ndb_mgmd.
Syntax: "[nodeid=id;]
[host=]hostname[:port]".
Overrides entries in
NDB_CONNECTSTRING and
my.cnf
(Supported in all NDB releases
based on MySQL 5.6)

Format
Description
Added, Deprecated, or
Removed
--ndb-mgmd-
host=connection_string,
-c connection_string
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-nodeid=#
Set node ID for this node,
overriding any ID set by --ndb-
connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-optimized-node-
selection
Enable optimizations for selection
of nodes for transactions. Enabled
by default; use --skip-ndb-
optimized-node-selection to
disable
(Supported in all NDB releases
based on MySQL 5.6)
--no-defaults
Do not read default options from
any option file other than login file
(Supported in all NDB releases
based on MySQL 5.6)
--no-nodeid-checks
Do not perform any node ID
checks
(Supported in all NDB releases
based on MySQL 5.6)
--nodaemon
Do not run ndb_mgmd as a
daemon
(Supported in all NDB releases
based on MySQL 5.6)
--nowait-nodes=list
Do not wait for management
nodes specified when starting this
management server; requires --
ndb-nodeid option
(Supported in all NDB releases
based on MySQL 5.6)
--print-defaults
Print program argument list and
exit
(Supported in all NDB releases
based on MySQL 5.6)
--print-full-config,
-P
Print full configuration and exit
(Supported in all NDB releases
based on MySQL 5.6)
--reload
Causes management server to
compare configuration file with
configuration cache
(Supported in all NDB releases
based on MySQL 5.6)
--remove[=name]
Used to remove management
server process that was previously
installed as Windows service,
optionally specifying name of
service to be removed; does not
apply on other platforms
(Supported in all NDB releases
based on MySQL 5.6)
--usage,
-?
Display help text and exit; same
as --help
(Supported in all NDB releases
based on MySQL 5.6)
--skip-config-file
Do not use configuration file
(Supported in all NDB releases
based on MySQL 5.6)
--verbose,
-v
Write additional information to log
(Supported in all NDB releases
based on MySQL 5.6)
--version,
-V
Display version information and
exit
(Supported in all NDB releases
based on MySQL 5.6)

• --bind-address=host
Command-Line Format
--bind-address=host
Type
String
Default Value
[none]
Causes the management server to bind to a specific network interface (host name or IP address). This
option has no default value.
• --config-cache
Command-Line Format
--config-cache[=TRUE|FALSE]
Type
Boolean
Default Value
TRUE
This option, whose default value is 1 (or TRUE, or ON), can be used to disable the management server's
configuration cache, so that it reads its configuration from config.ini every time it starts (see
Section 18.4.3, “NDB Cluster Configuration Files”). You can do this by starting the ndb_mgmd process
with any one of the following options:
• --config-cache=0
• --config-cache=FALSE
• --config-cache=OFF
• --skip-config-cache
Using one of the options just listed is effective only if the management server has no stored configuration
at the time it is started. If the management server finds any configuration cache files, then the --
config-cache option or the --skip-config-cache option is ignored. Therefore, to disable
configuration caching, the option should be used the first time that the management server is started.
Otherwise—that is, if you wish to disable configuration caching for a management server that has
already created a configuration cache—you must stop the management server, delete any existing
configuration cache files manually, then restart the management server with --skip-config-cache
(or with --config-cache set equal to 0, OFF, or FALSE).
Configuration cache files are normally created in a directory named mysql-cluster under the
installation directory (unless this location has been overridden using the --configdir option). Each
time the management server updates its configuration data, it writes a new cache file. The files are
named sequentially in order of creation using the following format:
ndb_node-id_config.bin.seq-number
node-id is the management server's node ID; seq-number is a sequence number, beginning with
1. For example, if the management server's node ID is 5, then the first three configuration cache files

would, when they are created, be named ndb_5_config.bin.1, ndb_5_config.bin.2, and
ndb_5_config.bin.3.
If your intent is to purge or reload the configuration cache without actually disabling caching, you should
start ndb_mgmd with one of the options --reload or --initial instead of --skip-config-cache.
To re-enable the configuration cache, simply restart the management server, but without the --config-
cache or --skip-config-cache option that was used previously to disable the configuration cache.
ndb_mgmd does not check for the configuration directory (--configdir) or attempts to create one
when --skip-config-cache is used. (Bug #13428853)
• --character-sets-dir
Command-Line Format
--character-sets-dir=path
Directory containing character sets.
• --config-file=filename, -f filename
Command-Line Format
--config-file=file
Disabled by
skip-config-file
Type
File name
Default Value
[none]
Instructs the management server as to which file it should use for its configuration file. By default,
the management server looks for a file named config.ini in the same directory as the ndb_mgmd
executable; otherwise the file name and location must be specified explicitly.
This option has no default value, and is ignored unless the management server is forced to read the
configuration file, either because ndb_mgmd was started with the --reload or --initial option, or
because the management server could not find any configuration cache.
The --config-file option is also read if ndb_mgmd was started with --config-cache=OFF. See
Section 18.4.3, “NDB Cluster Configuration Files”, for more information.
Formerly, using this option together with --initial caused removal of the configuration cache even if
the file was not found. This issue was resolved in NDB 7.3.2. (Bug #1299289)
• --configdir=dir_name
Command-Line Format
--configdir=directory
--config-dir=directory
Type
File name
Default Value
$INSTALLDIR/mysql-cluster
Specifies the cluster management server's configuration cache directory. --config-dir is an alias for
this option.
• --connect-retries

Introduced
5.6.28-ndb-7.4.9
Type
Integer
Default Value
12
Minimum Value
0
Maximum Value
12
Number of times to retry connection before giving up.
• --connect-retry-delay
Command-Line Format
--connect-retry-delay=#
Introduced
5.6.28-ndb-7.4.9
Type
Integer
Default Value
5
Minimum Value
0
Maximum Value
5
Number of seconds to wait between attempts to contact management server.
• --connect-string
Command-Line Format
--connect-string=connection_string
Type
String
Default Value
[none]
Same as --ndb-connectstring.
• --core-file
Command-Line Format
--core-file
Write core file on error; used in debugging.
• --daemon, -d
Command-Line Format
--daemon
Instructs ndb_mgmd to start as a daemon process. This is the default behavior.
This option has no effect when running ndb_mgmd on Windows platforms.
• --defaults-extra-file
Command-Line Format
--defaults-extra-file=path
Type
String
Default Value
[none]
Read given file after global files are read.
• --defaults-file

Command-Line Format
--defaults-file=path
Type
String
Default Value
[none]
Read default options from given file only.
• --defaults-group-suffix
Command-Line Format
--defaults-group-suffix=string
Type
String
Default Value
[none]
Also read groups with concat(group, suffix).
• --help
Command-Line Format
--help
Display help text and exit.
• --initial
Command-Line Format
--initial
Configuration data is cached internally, rather than being read from the cluster global configuration file
each time the management server is started (see Section 18.4.3, “NDB Cluster Configuration Files”).
Using the --initial option overrides this behavior, by forcing the management server to delete any
existing cache files, and then to re-read the configuration data from the cluster configuration file and to
build a new cache.
This differs in two ways from the --reload option. First, --reload forces the server to check the
configuration file against the cache and reload its data only if the contents of the file are different from
the cache. Second, --reload does not delete any existing cache files.
If ndb_mgmd is invoked with --initial but cannot find a global configuration file, the management
server cannot start.
When a management server starts, it checks for another management server in the same NDB Cluster
and tries to use the other management server's configuration data. This behavior has implications when
performing a rolling restart of an NDB Cluster with multiple management nodes. See Section 18.6.5,
“Performing a Rolling Restart of an NDB Cluster”, for more information.
Formerly, using this option together with the --config-file option caused removal of the
configuration cache even if the file was not found. Starting with NDB 7.3.2, the cache is cleared in such
cases only if the configuration file is actually found. (Bug #1299289)
• --install[=name]
Command-Line Format
--install[=name]
Platform Specific
Windows
Type
String
Default Value
ndb_mgmd

Causes ndb_mgmd to be installed as a Windows service. Optionally, you can specify a name for the
service; if not set, the service name defaults to ndb_mgmd. Although it is preferable to specify other
ndb_mgmd program options in a my.ini or my.cnf configuration file, it is possible to use them together
with --install. However, in such cases, the --install option must be specified first, before any
other options are given, for the Windows service installation to succeed.
It is generally not advisable to use this option together with the --initial option, since this causes
the configuration cache to be wiped and rebuilt every time the service is stopped and started. Care
should also be taken if you intend to use any other ndb_mgmd options that affect the starting of the
management server, and you should make absolutely certain you fully understand and allow for any
possible consequences of doing so.
The --install option has no effect on non-Windows platforms.
• --interactive
Command-Line Format
--interactive
Starts ndb_mgmd in interactive mode; that is, an ndb_mgm client session is started as soon as the
management server is running. This option does not start any other NDB Cluster nodes.
• --login-path
Command-Line Format
--login-path=path
Type
String
Default Value
[none]
Read given path from login file.
• --log-name=name
Command-Line Format
--log-name=name
Type
String
Default Value
MgmtSrvr
Provides a name to be used for this node in the cluster log.
• --mycnf
Command-Line Format
--mycnf
Read configuration data from the my.cnf file.
• --ndb-connectstring
Command-Line Format
--ndb-connectstring=connection_string
Type
String
Default Value
[none]
Set connection string. Syntax: [nodeid=id;][host=]hostname[:port]. Overrides entries in
NDB_CONNECTSTRING and my.cnf; ignored if --config-file is specified.
• --ndb-mgmd-host

Command-Line Format
--ndb-mgmd-host=connection_string
Type
String
Default Value
[none]
Same as --ndb-connectstring.
• --ndb-nodeid
Command-Line Format
--ndb-nodeid=#
Type
Integer
Default Value
[none]
Set node ID for this node, overriding any ID set by --ndb-connectstring.
• --ndb-optimized-node-selection
Command-Line Format
--ndb-optimized-node-selection
Enable optimizations for selection of nodes for transactions. Enabled by default; use --skip-ndb-
optimized-node-selection to disable.
• --no-defaults
Command-Line Format
--no-defaults
Do not read default options from any option file other than login file.
• --no-nodeid-checks
Command-Line Format
--no-nodeid-checks
Do not perform any checks of node IDs.
• --nodaemon
Command-Line Format
--nodaemon
Instructs ndb_mgmd not to start as a daemon process.
The default behavior for ndb_mgmd on Windows is to run in the foreground, making this option
unnecessary on Windows platforms.
• --nowait-nodes
Command-Line Format
--nowait-nodes=list
Type
Numeric
Default Value
[none]

Maximum Value
255
When starting an NDB Cluster is configured with two management nodes, each management server
normally checks to see whether the other ndb_mgmd is also operational and whether the other
management server's configuration is identical to its own. However, it is sometimes desirable to start
the cluster with only one management node (and perhaps to allow the other ndb_mgmd to be started
later). This option causes the management node to bypass any checks for any other management nodes
whose node IDs are passed to this option, permitting the cluster to start as though configured to use only
the management node that was started.
For purposes of illustration, consider the following portion of a config.ini file (where we have omitted
most of the configuration parameters that are not relevant to this example):
[ndbd]
NodeId = 1
HostName = 198.51.100.101
[ndbd]
NodeId = 2
HostName = 198.51.100.102
[ndbd]
NodeId = 3
HostName = 198.51.100.103
[ndbd]
NodeId = 4
HostName = 198.51.100.104
[ndb_mgmd]
NodeId = 10
HostName = 198.51.100.150
[ndb_mgmd]
NodeId = 11
HostName = 198.51.100.151
[api]
NodeId = 20
HostName = 198.51.100.200
[api]
NodeId = 21
HostName = 198.51.100.201
Assume that you wish to start this cluster using only the management server having node ID 10 and
running on the host having the IP address 198.51.100.150. (Suppose, for example, that the host
computer on which you intend to the other management server is temporarily unavailable due to
a hardware failure, and you are waiting for it to be repaired.) To start the cluster in this way, use a
command line on the machine at 198.51.100.150 to enter the following command:
$> ndb_mgmd --ndb-nodeid=10 --nowait-nodes=11
As shown in the preceding example, when using --nowait-nodes, you must also use the --ndb-
nodeid option to specify the node ID of this ndb_mgmd process.
You can then start each of the cluster's data nodes in the usual way. If you wish to start and use
the second management server in addition to the first management server at a later time without

restarting the data nodes, you must start each data node with a connection string that references both
management servers, like this:
$> ndbd -c 198.51.100.150,198.51.100.151
The same is true with regard to the connection string used with any mysqld processes that you wish
to start as NDB Cluster SQL nodes connected to this cluster. See Section 18.4.3.3, “NDB Cluster
Connection Strings”, for more information.
When used with ndb_mgmd, this option affects the behavior of the management node with regard to
other management nodes only. Do not confuse it with the --nowait-nodes option used with ndbd or
ndbmtd to permit a cluster to start with fewer than its full complement of data nodes; when used with
data nodes, this option affects their behavior only with regard to other data nodes.
Multiple management node IDs may be passed to this option as a comma-separated list. Each node
ID must be no less than 1 and no greater than 255. In practice, it is quite rare to use more than two
management servers for the same NDB Cluster (or to have any need for doing so); in most cases you
need to pass to this option only the single node ID for the one management server that you do not wish
to use when starting the cluster.
Note
When you later start the “missing” management server, its configuration must
match that of the management server that is already in use by the cluster.
Otherwise, it fails the configuration check performed by the existing management
server, and does not start.
• --print-full-config, -P
Command-Line Format
--print-full-config
Shows extended information regarding the configuration of the cluster. With this option on the command
line the ndb_mgmd process prints information about the cluster setup including an extensive list of the
cluster configuration sections as well as parameters and their values. Normally used together with the --
config-file (-f) option.
• --print-defaults
Command-Line Format
--print-defaults
Print program argument list and exit.
• --reload
Command-Line Format
--reload
NDB Cluster configuration data is stored internally rather than being read from the cluster global
configuration file each time the management server is started (see Section 18.4.3, “NDB Cluster
Configuration Files”). Using this option forces the management server to check its internal data store

against the cluster configuration file and to reload the configuration if it finds that the configuration file
does not match the cache. Existing configuration cache files are preserved, but not used.
This differs in two ways from the --initial option. First, --initial causes all cache files to be
deleted. Second, --initial forces the management server to re-read the global configuration file and
construct a new cache.
If the management server cannot find a global configuration file, then the --reload option is ignored.
When --reload is used, the management server must be able to communicate with data nodes and
any other management servers in the cluster before it attempts to read the global configuration file;
otherwise, the management server fails to start. This can happen due to changes in the networking
environment, such as new IP addresses for nodes or an altered firewall configuration. In such cases, you
must use --initial instead to force the exsiting cached configuration to be discarded and reloaded
from the file. See Section 18.6.5, “Performing a Rolling Restart of an NDB Cluster”, for additional
information.
• --remove{=name]
Command-Line Format
--remove[=name]
Platform Specific
Windows
Type
String
Default Value
ndb_mgmd
Remove a management server process that has been installed as a Windows service, optionally
specifying the name of the service to be removed. Applies only to Windows platforms.
• --skip-config-file
Command-Line Format
--skip-config-file
Do not read cluster configuration file; ignore --initial and --reload options if specified.
• --usage
Command-Line Format
--usage
Display help text and exit; same as --help.
• --verbose, -v
Command-Line Format
--verbose
Remove a management server process that has been installed as a Windows service, optionally
specifying the name of the service to be removed. Applies only to Windows platforms.
• --version
Command-Line Format
--version
Display version information and exit.
It is not strictly necessary to specify a connection string when starting the management server. However, if
you are using more than one management server, a connection string should be provided and each node
in the cluster should specify its node ID explicitly.

See Section 18.4.3.3, “NDB Cluster Connection Strings”, for information about using connection strings.
Section 18.5.4, “ndb_mgmd — The NDB Cluster Management Server Daemon”, describes other options
for ndb_mgmd.
The following files are created or used by ndb_mgmd in its starting directory, and are placed in the
DataDir as specified in the config.ini configuration file. In the list that follows, node_id is the unique
node identifier.
•    config.ini is the configuration file for the cluster as a whole. This file is created by the user and
read by the management server. Section 18.4, “Configuration of NDB Cluster”, discusses how to set up
this file.
• ndb_node_id_cluster.log is the cluster events log file. Examples of such events include checkpoint
startup and completion, node startup events, node failures, and levels of memory usage. A complete
listing of cluster events with descriptions may be found in Section 18.6, “Management of NDB Cluster”.
By default, when the size of the cluster log reaches one million bytes, the file is renamed to
ndb_node_id_cluster.log.seq_id, where seq_id is the sequence number of the cluster log file.
(For example: If files with the sequence numbers 1, 2, and 3 already exist, the next log file is named
using the number 4.) You can change the size and number of files, and other characteristics of the
cluster log, using the LogDestination configuration parameter.
• ndb_node_id_out.log is the file used for stdout and stderr when running the management server
as a daemon.
• ndb_node_id.pid is the process ID file used when running the management server as a daemon.

### 18.5.5 ndb_mgm — The NDB Cluster Management Client

The ndb_mgm management client process is actually not needed to run the cluster. Its value lies in
providing a set of commands for checking the cluster's status, starting backups, and performing other
administrative functions. The management client accesses the management server using a C API.
Advanced users can also employ this API for programming dedicated management processes to perform
tasks similar to those performed by ndb_mgm.
To start the management client, it is necessary to supply the host name and port number of the
management server:
$> ndb_mgm [host_name [port_num]]
For example:
$> ndb_mgm ndb_mgmd.mysql.com 1186
The default host name and port number are localhost and 1186, respectively.
Options that can be used with ndb_mgm are shown in the following table. Additional descriptions follow the
table.
Table 18.20 Command-line options used with the program ndb_mgm
Format
Description
Added, Deprecated, or
Removed
--character-sets-dir=path
Directory containing character
sets
(Supported in all NDB releases
based on MySQL 5.6)
--connect-retries=#
Set number of times to retry
connection before giving up; 0
ADDED: NDB 7.4.9

Format
Description
Added, Deprecated, or
Removed
means 1 attempt only (and no
retries)
--connect-retry-delay=#
Number of seconds to wait
between attempts to contact
management server
ADDED: NDB 7.4.9
--connect-
string=connection_string,
-c connection_string
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--core-file
Write core file on error; used in
debugging
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-extra-
file=path
Read given file after global files
are read
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-file=path
Read default options from given
file only
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-group-
suffix=string
Also read groups with
concat(group, suffix)
(Supported in all NDB releases
based on MySQL 5.6)
--execute=command,
-e command
Execute command and exit
(Supported in all NDB releases
based on MySQL 5.6)
--help,
-?
Display help text and exit
(Supported in all NDB releases
based on MySQL 5.6)
--login-path=path
Read given path from login file
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-
connectstring=connection_string,
-c connection_string
Set connect string for
connecting to ndb_mgmd.
Syntax: "[nodeid=id;]
[host=]hostname[:port]".
Overrides entries in
NDB_CONNECTSTRING and
my.cnf
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-mgmd-
host=connection_string,
-c connection_string
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-nodeid=#
Set node ID for this node,
overriding any ID set by --ndb-
connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-optimized-node-
selection
Enable optimizations for selection
of nodes for transactions. Enabled
by default; use --skip-ndb-
optimized-node-selection to
disable
(Supported in all NDB releases
based on MySQL 5.6)
--no-defaults
Do not read default options from
any option file other than login file
(Supported in all NDB releases
based on MySQL 5.6)

Format
Description
Added, Deprecated, or
Removed
--print-defaults
Print program argument list and
exit
(Supported in all NDB releases
based on MySQL 5.6)
--try-reconnect=#,
-t #
Set number of times to retry
connection before giving up;
synonym for --connect-retries
DEPRECATED: NDB 7.4.9
--usage,
-?
Display help text and exit; same
as --help
(Supported in all NDB releases
based on MySQL 5.6)
--version,
-V
Display version information and
exit
(Supported in all NDB releases
based on MySQL 5.6)
• --character-sets-dir
Command-Line Format
--character-sets-dir=path
Directory containing character sets.
• --connect-retries=#
Command-Line Format
--connect-retries=#
Introduced
5.6.28-ndb-7.4.9
Type
Numeric
Default Value
3
Minimum Value
0
Maximum Value
4294967295
This option specifies the number of times following the first attempt to retry a connection before giving up
(the client always tries the connection at least once). The length of time to wait per attempt is set using
--connect-retry-delay.
This option is synonymous with the --try-reconnect option, which is now deprecated.
• --connect-retry-delay
Command-Line Format
--connect-retry-delay=#
Introduced
5.6.28-ndb-7.4.9
Type
Integer
Default Value
5
Minimum Value
0
Maximum Value
5
Number of seconds to wait between attempts to contact management server.
• --connect-string

Type
String
Default Value
[none]
Same as --ndb-connectstring.
• --core-file
Command-Line Format
--core-file
Write core file on error; used in debugging.
• --defaults-extra-file
Command-Line Format
--defaults-extra-file=path
Type
String
Default Value
[none]
Read given file after global files are read.
• --defaults-file
Command-Line Format
--defaults-file=path
Type
String
Default Value
[none]
Read default options from given file only.
• --defaults-group-suffix
Command-Line Format
--defaults-group-suffix=string
Type
String
Default Value
[none]
Also read groups with concat(group, suffix).
• --execute=command, -e command
Command-Line Format
--execute=command
This option can be used to send a command to the NDB Cluster management client from the system
shell. For example, either of the following is equivalent to executing SHOW in the management client:
$> ndb_mgm -e "SHOW"
$> ndb_mgm --execute="SHOW"
This is analogous to how the --execute or -e option works with the mysql command-line client. See
Section 4.2.2.1, “Using Options on the Command Line”.

Either single or double quotation marks may be used. If the management client
command contains no space characters, the quotation marks are optional.
• --help
Command-Line Format
--help
Display help text and exit.
• --login-path
Command-Line Format
--login-path=path
Type
String
Default Value
[none]
Read given path from login file.
• --ndb-connectstring
Command-Line Format
--ndb-connectstring=connection_string
Type
String
Default Value
[none]
Set connect string for connecting to ndb_mgmd. Syntax: [nodeid=id;][host=]hostname[:port].
Overrides entries in NDB_CONNECTSTRING and my.cnf.
• --ndb-mgmd-host
Command-Line Format
--ndb-mgmd-host=connection_string
Type
String
Default Value
[none]
Same as --ndb-connectstring.
• --ndb-nodeid
Command-Line Format
--ndb-nodeid=#
Type
Integer
Default Value
[none]
Set node ID for this node, overriding any ID set by --ndb-connectstring.
• --ndb-optimized-node-selection
Command-Line Format
--ndb-optimized-node-selection
Enable optimizations for selection of nodes for transactions. Enabled by default; use --skip-ndb-
optimized-node-selection to disable.
• --no-defaults
Command-Line Format
--no-defaults

Do not read default options from any option file other than login file.
• --print-defaults
Command-Line Format
--print-defaults
Print program argument list and exit.
• --try-reconnect=number
Command-Line Format
--try-reconnect=#
Deprecated
5.6.28-ndb-7.4.9
Type
Integer
Default Value
3
Minimum Value
0
Maximum Value
4294967295
If the connection to the management server is broken, the node tries to reconnect to it every 5 seconds
until it succeeds. By using this option, it is possible to limit the number of attempts to number before
giving up and reporting an error instead.
This option is deprecated and subject to removal in a future release. Use --connect-retries,
instead.
• --usage
Command-Line Format
--usage
Display help text and exit; same as --help.
• --version
Command-Line Format
--version
Display version information and exit.
Additional information about using ndb_mgm can be found in Section 18.6.1, “Commands in the NDB
Cluster Management Client”.
18.5.6 ndb_blob_tool — Check and Repair BLOB and TEXT columns of NDB
Cluster Tables
This tool can be used to check for and remove orphaned BLOB column parts from NDB tables, as well as
to generate a file listing any orphaned parts. It is sometimes useful in diagnosing and repairing corrupted or
damaged NDB tables containing BLOB or TEXT columns.
The basic syntax for ndb_blob_tool is shown here:
ndb_blob_tool [options] table [column, ...]
Unless you use the --help option, you must specify an action to be performed by including one or
more of the options --check-orphans, --delete-orphans, or --dump-file. These options cause

ndb_blob_tool to check for orphaned BLOB parts, remove any orphaned BLOB parts, and generate a
dump file listing orphaned BLOB parts, respectively, and are described in more detail later in this section.
You must also specify the name of a table when invoking ndb_blob_tool. In addition, you can optionally
follow the table name with the (comma-separated) names of one or more BLOB or TEXT columns from that
table. If no columns are listed, the tool works on all of the table's BLOB and TEXT columns. If you need to
specify a database, use the --database (-d) option.
The --verbose option provides additional information in the output about the tool's progress.
Options that can be used with ndb_blob_tool are shown in the following table. Additional descriptions
follow the table.
Table 18.21 Command-line options used with the program ndb_blob_tool
Format
Description
Added, Deprecated, or
Removed
--character-sets-dir=path
Directory containing character
sets
(Supported in all NDB releases
based on MySQL 5.6)
--check-orphans
Check for blob parts having no
corresponding inline parts
(Supported in all NDB releases
based on MySQL 5.6)
--connect-retries=#
Number of times to retry
connection before giving up
ADDED: NDB 7.4.9
--connect-retry-delay=#
Number of seconds to wait
between attempts to contact
management server
ADDED: NDB 7.4.9
--connect-
string=connection_string,
-c connection_string
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--core-file
Write core file on error; used in
debugging
(Supported in all NDB releases
based on MySQL 5.6)
--database=name,
-d name
Database to find the table in
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-extra-
file=path
Read given file after global files
are read
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-file=path
Read default options from given
file only
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-group-
suffix=string
Also read groups with
concat(group, suffix)
(Supported in all NDB releases
based on MySQL 5.6)
--delete-orphans
Delete blob parts having no
corresponding inline parts
(Supported in all NDB releases
based on MySQL 5.6)
--dump-file=file
Write orphan keys to specified file
(Supported in all NDB releases
based on MySQL 5.6)
--help,
-?
Display help text and exit
(Supported in all NDB releases
based on MySQL 5.6)
--login-path=path
Read given path from login file
(Supported in all NDB releases
based on MySQL 5.6)

Format
Description
Added, Deprecated, or
Removed
--ndb-
connectstring=connection_string,
-c connection_string
Set connect string for
connecting to ndb_mgmd.
Syntax: "[nodeid=id;]
[host=]hostname[:port]".
Overrides entries in
NDB_CONNECTSTRING and
my.cnf
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-mgmd-
host=connection_string,
-c connection_string
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-nodeid=#
Set node ID for this node,
overriding any ID set by --ndb-
connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-optimized-node-
selection
Enable optimizations for selection
of nodes for transactions. Enabled
by default; use --skip-ndb-
optimized-node-selection to
disable
(Supported in all NDB releases
based on MySQL 5.6)
--no-defaults
Do not read default options from
any option file other than login file
(Supported in all NDB releases
based on MySQL 5.6)
--print-defaults
Print program argument list and
exit
(Supported in all NDB releases
based on MySQL 5.6)
--usage,
-?
Display help text and exit; same
as --help
(Supported in all NDB releases
based on MySQL 5.6)
--verbose,
-v
Verbose output
(Supported in all NDB releases
based on MySQL 5.6)
--version,
-V
Display version information and
exit
(Supported in all NDB releases
based on MySQL 5.6)
• --add-missing
Command-Line Format
--add-missing
For each inline part in NDB Cluster tables which has no corresponding BLOB part, write a dummy BLOB
part of the required length, consisting of spaces.
• --character-sets-dir
Command-Line Format
--character-sets-dir=path
Directory containing character sets.

• --check-missing
Command-Line Format
--check-missing
Check for inline parts in NDB Cluster tables which have no corresponding BLOB parts.
• --check-orphans
Command-Line Format
--check-orphans
Check for BLOB parts in NDB Cluster tables which have no corresponding inline parts.
• --connect-retries
Command-Line Format
--connect-retries=#
Introduced
5.6.28-ndb-7.4.9
Type
Integer
Default Value
12
Minimum Value
0
Maximum Value
12
Number of times to retry connection before giving up.
• --connect-retry-delay
Command-Line Format
--connect-retry-delay=#
Introduced
5.6.28-ndb-7.4.9
Type
Integer
Default Value
5
Minimum Value
0
Maximum Value
5
Number of seconds to wait between attempts to contact management server.
• --connect-string
Command-Line Format
--connect-string=connection_string
Type
String
Default Value
[none]
Same as --ndb-connectstring.
• --core-file
Command-Line Format
--core-file
Write core file on error; used in debugging.
• --database=db_name, -d
Command-Line Format
--database=name

Type
String
Default Value
[none]
Specify the database to find the table in.
• --defaults-extra-file
Command-Line Format
--defaults-extra-file=path
Type
String
Default Value
[none]
Read given file after global files are read.
• --defaults-file
Command-Line Format
--defaults-file=path
Type
String
Default Value
[none]
Read default options from given file only.
• --defaults-group-suffix
Command-Line Format
--defaults-group-suffix=string
Type
String
Default Value
[none]
Also read groups with concat(group, suffix).
• --delete-orphans
Command-Line Format
--delete-orphans
Remove BLOB parts from NDB Cluster tables which have no corresponding inline parts.
• --dump-file=file
Command-Line Format
--dump-file=file
Type
File name
Default Value
[none]
Writes a list of orphaned BLOB column parts to file. The information written to the file includes the
table key and BLOB part number for each orphaned BLOB part.
• --help

• --login-path
Command-Line Format
--login-path=path
Type
String
Default Value
[none]
Read given path from login file.
• --ndb-connectstring
Command-Line Format
--ndb-connectstring=connection_string
Type
String
Default Value
[none]
Set connect string for connecting to ndb_mgmd. Syntax: "[nodeid=id;][host=]hostname[:port]". Overrides
entries in NDB_CONNECTSTRING and my.cnf.
• --ndb-mgmd-host
Command-Line Format
--ndb-mgmd-host=connection_string
Type
String
Default Value
[none]
Same as --ndb-connectstring.
• --ndb-nodeid
Command-Line Format
--ndb-nodeid=#
Type
Integer
Default Value
[none]
Set node ID for this node, overriding any ID set by --ndb-connectstring.
• --ndb-optimized-node-selection
Command-Line Format
--ndb-optimized-node-selection
Enable optimizations for selection of nodes for transactions. Enabled by default; use --skip-ndb-
optimized-node-selection to disable.
• --no-defaults
Command-Line Format
--no-defaults
Do not read default options from any option file other than login file.
• --print-defaults
Command-Line Format
--print-defaults
Print program argument list and exit.
• --usage

Command-Line Format
--usage
Display help text and exit; same as --help.
• --verbose
Command-Line Format
--verbose
Provide extra information in the tool's output regarding its progress.
• --version
Command-Line Format
--version
Display version information and exit.
Example
First we create an NDB table in the test database, using the CREATE TABLE statement shown here:
USE test;
CREATE TABLE btest (
    c0 BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    c1 TEXT,
    c2 BLOB
)   ENGINE=NDB;
Then we insert a few rows into this table, using a series of statements similar to this one:
INSERT INTO btest VALUES (NULL, 'x', REPEAT('x', 1000));
When run with --check-orphans against this table, ndb_blob_tool generates the following output:
$> ndb_blob_tool --check-orphans --verbose -d test btest
connected
processing 2 blobs
processing blob #0 c1 NDB$BLOB_19_1
NDB$BLOB_19_1: nextResult: res=1
total parts: 0
orphan parts: 0
processing blob #1 c2 NDB$BLOB_19_2
NDB$BLOB_19_2: nextResult: res=0
NDB$BLOB_19_2: nextResult: res=0
NDB$BLOB_19_2: nextResult: res=0
NDB$BLOB_19_2: nextResult: res=0
NDB$BLOB_19_2: nextResult: res=0
NDB$BLOB_19_2: nextResult: res=0
NDB$BLOB_19_2: nextResult: res=0
NDB$BLOB_19_2: nextResult: res=0
NDB$BLOB_19_2: nextResult: res=0
NDB$BLOB_19_2: nextResult: res=0
NDB$BLOB_19_2: nextResult: res=1
total parts: 10
orphan parts: 0
disconnected
NDBT_ProgramExit: 0 - OK
The tool reports that there are no NDB BLOB column parts associated with column c1, even though c1
is a TEXT column. This is due to the fact that, in an NDB table, only the first 256 bytes of a BLOB or TEXT
column value are stored inline, and only the excess, if any, is stored separately; thus, if there are no values

using more than 256 bytes in a given column of one of these types, no BLOB column parts are created by
NDB for this column. See Section 11.6, “Data Type Storage Requirements”, for more information.

### 18.5.7 ndb_config — Extract NDB Cluster Configuration Information

This tool extracts current configuration information for data nodes, SQL nodes, and API nodes from one of
a number of sources: an NDB Cluster management node, or its config.ini or my.cnf file. By default,
the management node is the source for the configuration data; to override the default, execute ndb_config
with the --config-file or --mycnf option. It is also possible to use a data node as the source by
specifying its node ID with --config_from_node=node_id.
ndb_config can also provide an offline dump of all configuration parameters which can be used, along
with their default, maximum, and minimum values and other information. The dump can be produced in
either text or XML format; for more information, see the discussion of the --configinfo and --xml
options later in this section).
You can filter the results by section (DB, SYSTEM, or CONNECTIONS) using one of the options --nodes, --
system, or --connections.
Options that can be used with ndb_config are shown in the following table. Additional descriptions follow
the table.
Table 18.22 Command-line options used with the program ndb_config
Format
Description
Added, Deprecated, or
Removed
--character-sets-dir=path
Directory containing character
sets
(Supported in all NDB releases
based on MySQL 5.6)
--config-file=file_name
Set the path to config.ini file
(Supported in all NDB releases
based on MySQL 5.6)
--config-from-node=#
Obtain configuration data from the
node having this ID (must be a
data node)
(Supported in all NDB releases
based on MySQL 5.6)
--configinfo
Dumps information about all NDB
configuration parameters in text
format with default, maximum, and
minimum values. Use with --xml to
obtain XML output
(Supported in all NDB releases
based on MySQL 5.6)
--connections
Print information only about
connections specified in [tcp], [tcp
default], [sci], [sci default], [shm],
or [shm default] sections of cluster
configuration file. Cannot be used
with --system or --nodes
(Supported in all NDB releases
based on MySQL 5.6)
--connect-retries=#
Number of times to retry
connection before giving up
ADDED: NDB 7.4.9
--connect-retry-delay=#
Number of seconds to wait
between attempts to contact
management server
ADDED: NDB 7.4.9
--connect-
string=connection_string,
-c connection_string
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)

Format
Description
Added, Deprecated, or
Removed
--core-file
Write core file on error; used in
debugging
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-extra-
file=path
Read given file after global files
are read
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-file=path
Read default options from given
file only
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-group-
suffix=string
Also read groups with
concat(group, suffix)
(Supported in all NDB releases
based on MySQL 5.6)
--diff-default
Print only configuration
parameters that have non-default
values
ADDED: NDB 7.4.16
--fields=string,
-f
Field separator
(Supported in all NDB releases
based on MySQL 5.6)
--help,
-?
Display help text and exit
(Supported in all NDB releases
based on MySQL 5.6)
--host=name
Specify host
(Supported in all NDB releases
based on MySQL 5.6)
--login-path=path
Read given path from login file
(Supported in all NDB releases
based on MySQL 5.6)
--mycnf
Read configuration data from
my.cnf file
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-
connectstring=connection_string,
-c connection_string
Set connect string for
connecting to ndb_mgmd.
Syntax: "[nodeid=id;]
[host=]hostname[:port]".
Overrides entries in
NDB_CONNECTSTRING and
my.cnf
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-mgmd-
host=connection_string,
-c connection_string
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-nodeid=#
Set node ID for this node,
overriding any ID set by --ndb-
connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-optimized-node-
selection
Enable optimizations for selection
of nodes for transactions. Enabled
by default; use --skip-ndb-
optimized-node-selection to
disable
(Supported in all NDB releases
based on MySQL 5.6)
--no-defaults
Do not read default options from
any option file other than login file
(Supported in all NDB releases
based on MySQL 5.6)
--nodeid=#,
Get configuration of node with this
ID
(Supported in all NDB releases
based on MySQL 5.6)

Format
Description
Added, Deprecated, or
Removed
--id # (<=7.5.0)
--nodes
Print node information ([ndbd] or
[ndbd default] section of cluster
configuration file) only. Cannot
be used with --system or --
connections
(Supported in all NDB releases
based on MySQL 5.6)
--query=string,
-q string
One or more query options
(attributes)
(Supported in all NDB releases
based on MySQL 5.6)
--query-all,
-a
Dumps all parameters and values
to a single comma-delimited string
(Supported in all NDB releases
based on MySQL 5.6)
--print-defaults
Print program argument list and
exit
(Supported in all NDB releases
based on MySQL 5.6)
--rows=string,
-r string
Row separator
(Supported in all NDB releases
based on MySQL 5.6)
--system
Print SYSTEM section information
only (see ndb_config --configinfo
output). Cannot be used with --
nodes or --connections
(Supported in all NDB releases
based on MySQL 5.6)
--type=name
Specify node type
(Supported in all NDB releases
based on MySQL 5.6)
--usage,
-?
Display help text and exit; same
as --help
(Supported in all NDB releases
based on MySQL 5.6)
--version,
-V
Display version information and
exit
(Supported in all NDB releases
based on MySQL 5.6)
--configinfo --xml
Use --xml with --configinfo
to obtain a dump of all NDB
configuration parameters in XML
format with default, maximum, and
minimum values
(Supported in all NDB releases
based on MySQL 5.6)
• --character-sets-dir
Command-Line Format
--character-sets-dir=path
Directory containing character sets.
• --configinfo
The --configinfo option causes ndb_config to dump a list of each NDB Cluster configuration
parameter supported by the NDB Cluster distribution of which ndb_config is a part, including the
following information:
• A brief description of each parameter's purpose, effects, and usage
• The section of the config.ini file where the parameter may be used

• The parameter's data type or unit of measurement
• Where applicable, the parameter's default, minimum, and maximum values
• NDB Cluster release version and build information
By default, this output is in text format. Part of this output is shown here:
$> ndb_config --configinfo
****** SYSTEM ******
Name (String)
Name of system (NDB Cluster)
MANDATORY
PrimaryMGMNode (Non-negative Integer)
Node id of Primary ndb_mgmd(MGM) node
Default: 0 (Min: 0, Max: 4294967039)
ConfigGenerationNumber (Non-negative Integer)
Configuration generation number
Default: 0 (Min: 0, Max: 4294967039)
****** DB ******
MaxNoOfSubscriptions (Non-negative Integer)
Max no of subscriptions (default 0 == MaxNoOfTables)
Default: 0 (Min: 0, Max: 4294967039)
MaxNoOfSubscribers (Non-negative Integer)
Max no of subscribers (default 0 == 2 * MaxNoOfTables)
Default: 0 (Min: 0, Max: 4294967039)
…
Use this option together with the --xml option to obtain output in XML format.
• --config-file=path-to-file
Command-Line Format
--config-file=file_name
Type
File name
Default Value
Gives the path to the management server's configuration file (config.ini). This may be a relative or
absolute path. If the management node resides on a different host from the one on which ndb_config
is invoked, then an absolute path must be used.
• --config_from_node=#
Command-Line Format
--config-from-node=#
Type
Numeric
Default Value
none
Minimum Value
1

Maximum Value
48
Obtain the cluster's configuration data from the data node that has this ID.
If the node having this ID is not a data node, ndb_config fails with an error. (To obtain configuration
data from the management node instead, simply omit this option.)
• --connections
Command-Line Format
--connections
Tells ndb_config to print CONNECTIONS information only—that is, information about parameters found
in the [tcp], [tcp default], [shm], or [shm default] sections of the cluster configuration file
(see Section 18.4.3.9, “NDB Cluster TCP/IP Connections”, and Section 18.4.3.11, “NDB Cluster Shared-
Memory Connections”, for more information).
This option is mutually exclusive with --nodes and --system; only one of these 3 options can be used.
• --connect-retries
Command-Line Format
--connect-retries=#
Introduced
5.6.28-ndb-7.4.9
Type
Integer
Default Value
12
Minimum Value
0
Maximum Value
12
Number of times to retry connection before giving up.
• --connect-retry-delay
Command-Line Format
--connect-retry-delay=#
Introduced
5.6.28-ndb-7.4.9
Type
Integer
Default Value
5
Minimum Value
0
Maximum Value
5
Number of seconds to wait between attempts to contact management server.
• --connect-string
Command-Line Format
--connect-string=connection_string
Type
String
Default Value
[none]
Same as --ndb-connectstring

• --core-file
Command-Line Format
--core-file
Write core file on error; used in debugging.
• --defaults-extra-file
Command-Line Format
--defaults-extra-file=path
Type
String
Default Value
[none]
Read given file after global files are read.
• --defaults-file
Command-Line Format
--defaults-file=path
Type
String
Default Value
[none]
Read default options from given file only.
• --defaults-group-suffix
Command-Line Format
--defaults-group-suffix=string
Type
String
Default Value
[none]
Also read groups with concat(group, suffix).
• --diff-default
Command-Line Format
--diff-default
Introduced
5.6.36-ndb-7.4.16
Print only configuration parameters that have non-default values.
• --fields=delimiter, -f delimiter
Command-Line Format
--fields=string
Type
String
Default Value
Specifies a delimiter string used to separate the fields in the result. The default is , (the comma
character).
Note
If the delimiter contains spaces or escapes (such as \n for the linefeed
character), then it must be quoted.
• --help

Command-Line Format
--help
Display help text and exit.
• --host=hostname
Command-Line Format
--host=name
Type
String
Default Value
Specifies the host name of the node for which configuration information is to be obtained.
Note
While the hostname localhost usually resolves to the IP address 127.0.0.1,
this may not necessarily be true for all operating platforms and configurations.
This means that it is possible, when localhost is used in config.ini, for
ndb_config --host=localhost to fail if ndb_config is run on a different
host where localhost resolves to a different address (for example, on some
versions of SUSE Linux, this is 127.0.0.2). In general, for best results, you
should use numeric IP addresses for all NDB Cluster configuration values relating
to hosts, or verify that all NDB Cluster hosts handle localhost in the same
fashion.
• --login-path
Command-Line Format
--login-path=path
Type
String
Default Value
[none]
Read given path from login file.
• --mycnf
Command-Line Format
--mycnf
Read configuration data from the my.cnf file.
• --ndb-connectstring=connection_string, -c connection_string
Command-Line Format
--ndb-connectstring=connection_string
Type
String
Default Value
[none]
Specifies the connection string to use in connecting to the management server. The format for the
connection string is the same as described in Section 18.4.3.3, “NDB Cluster Connection Strings”, and
defaults to localhost:1186.
• --ndb-mgmd-host

Type
String
Default Value
[none]
Same as --ndb-connectstring.
• --ndb-nodeid
Command-Line Format
--ndb-nodeid=#
Type
Integer
Default Value
[none]
Set node ID for this node, overriding any ID set by --ndb-connectstring.
• --ndb-optimized-node-selection
Command-Line Format
--ndb-optimized-node-selection
Enable optimizations for selection of nodes for transactions. Enabled by default; use --skip-ndb-
optimized-node-selection to disable.
• --no-defaults
Command-Line Format
--no-defaults
Do not read default options from any option file other than login file.
• --nodeid=node_id
Command-Line Format
--ndb-nodeid=#
Type
Integer
Default Value
[none]
Specify the node ID of the node for which configuration information is to be obtained. Formerly, --id
could be used as a synonym for this option; in NDB 7.5 and later, the only form accepted is --nodeid.
• --nodes
Command-Line Format
--nodes
Tells ndb_config to print information relating only to parameters defined in an [ndbd] or [ndbd
default] section of the cluster configuration file (see Section 18.4.3.6, “Defining NDB Cluster Data
Nodes”).
This option is mutually exclusive with --connections and --system; only one of these 3 options can
be used.
• --query=query-options, -q query-options

Default Value
This is a comma-delimited list of query options—that is, a list of one or more node attributes to be
returned. These include nodeid (node ID), type (node type—that is, ndbd, mysqld, or ndb_mgmd), and
any configuration parameters whose values are to be obtained.
For example, --query=nodeid,type,datamemory,datadir returns the node ID, node type,
DataMemory, and DataDir for each node.
Formerly, id was accepted as a synonym for nodeid, but has been removed in NDB 7.5 and later.
Note
If a given parameter is not applicable to a certain type of node, than an empty
string is returned for the corresponding value. See the examples later in this
section for more information.
• --query-all, -a
Command-Line Format
--query-all
Returns a comma-delimited list of all query options (node attributes; note that this list is a single string.
This option was introduced in NDB 7.5.7 (Bug #60095, Bug #11766869).
• --print-defaults
Command-Line Format
--print-defaults
Print program argument list and exit.
• --rows=separator, -r separator
Command-Line Format
--rows=string
Type
String
Default Value
Specifies a separator string used to separate the rows in the result. The default is a space character.
Note
If the separator contains spaces or escapes (such as \n for the linefeed
character), then it must be quoted.
• --system
Command-Line Format
--system
Tells ndb_config to print SYSTEM information only. This consists of system variables that cannot
be changed at run time; thus, there is no corresponding section of the cluster configuration file for
them. They can be seen (prefixed with ****** SYSTEM ******) in the output of ndb_config --
configinfo.
This option is mutually exclusive with --nodes and --connections; only one of these 3 options can
be used.

• --type=node_type
Command-Line Format
--type=name
Type
Enumeration
Default Value
[none]
Valid Values
ndbd
mysqld
ndb_mgmd
Filters results so that only configuration values applying to nodes of the specified node_type (ndbd,
mysqld, or ndb_mgmd) are returned.
• --usage, --help, or -?
Command-Line Format
--help
Causes ndb_config to print a list of available options, and then exit. Synonym for --help.
• --version, -V
Command-Line Format
--version
Causes ndb_config to print a version information string, and then exit.
• --configinfo --xml
Command-Line Format
--configinfo --xml
Cause ndb_config --configinfo to provide output as XML by adding this option. A portion of such
output is shown in this example:
$> ndb_config --configinfo --xml
<configvariables protocolversion="1" ndbversionstring="5.7.41-ndb-7.5.30"
                    ndbversion="460032" ndbversionmajor="7" ndbversionminor="5"
                    ndbversionbuild="0">
  <section name="SYSTEM">
    <param name="Name" comment="Name of system (NDB Cluster)" type="string"
              mandatory="true"/>
    <param name="PrimaryMGMNode" comment="Node id of Primary ndb_mgmd(MGM) node"
              type="unsigned" default="0" min="0" max="4294967039"/>
    <param name="ConfigGenerationNumber" comment="Configuration generation number"
              type="unsigned" default="0" min="0" max="4294967039"/>
  </section>
  <section name="MYSQLD" primarykeys="NodeId">
    <param name="wan" comment="Use WAN TCP setting as default" type="bool"
              default="false"/>
    <param name="HostName" comment="Name of computer for this node"
              type="string" default=""/>
    <param name="Id" comment="NodeId" type="unsigned" mandatory="true"
              min="1" max="255" deprecated="true"/>
    <param name="NodeId" comment="Number identifying application node (mysqld(API))"
              type="unsigned" mandatory="true" min="1" max="255"/>
    <param name="ExecuteOnComputer" comment="HostName" type="string"
              deprecated="true"/>
    …

</section>
  …
</configvariables>
Note
Normally, the XML output produced by ndb_config --configinfo --xml
is formatted using one line per element; we have added extra whitespace in
the previous example, as well as the next one, for reasons of legibility. This
should not make any difference to applications using this output, since most XML
processors either ignore nonessential whitespace as a matter of course, or can
be instructed to do so.
The XML output also indicates when changing a given parameter requires that data nodes be restarted
using the --initial option. This is shown by the presence of an initial="true" attribute in the
corresponding <param> element. In addition, the restart type (system or node) is also shown; if a
given parameter requires a system restart, this is indicated by the presence of a restart="system"
attribute in the corresponding <param> element. For example, changing the value set for the Diskless
parameter requires a system initial restart, as shown here (with the restart and initial attributes
highlighted for visibility):
<param name="Diskless" comment="Run wo/ disk" type="bool" default="false"
          restart="system" initial="true"/>
Currently, no initial attribute is included in the XML output for <param> elements corresponding to
parameters which do not require initial restarts; in other words, initial="false" is the default, and
the value false should be assumed if the attribute is not present. Similarly, the default restart type is
node (that is, an online or “rolling” restart of the cluster), but the restart attribute is included only if
the restart type is system (meaning that all cluster nodes must be shut down at the same time, then
restarted).
Deprecated parameters are indicated in the XML output by the deprecated attribute, as shown here:
<param name="NoOfDiskPagesToDiskAfterRestartACC" comment="DiskCheckpointSpeed"
       type="unsigned" default="20" min="1" max="4294967039" deprecated="true"/>
In such cases, the comment refers to one or more parameters that supersede the deprecated
parameter. Similarly to initial, the deprecated attribute is indicated only when the parameter
is deprecated, with deprecated="true", and does not appear at all for parameters which are not
deprecated. (Bug #21127135)
Beginning with NDB 7.5.0, parameters that are required are indicated with mandatory="true", as
shown here:
<param name="NodeId"
          comment="Number identifying application node (mysqld(API))"

type="unsigned" mandatory="true" min="1" max="255"/>
In much the same way that the initial or deprecated attribute is displayed only for a parameter
that requires an intial restart or that is deprecated, the mandatory attribute is included only if the given
parameter is actually required.
Important
The --xml option can be used only with the --configinfo option. Using --
xml without --configinfo fails with an error.
Unlike the options used with this program to obtain current configuration data, --configinfo and --
xml use information obtained from the NDB Cluster sources when ndb_config was compiled. For this
reason, no connection to a running NDB Cluster or access to a config.ini or my.cnf file is required
for these two options.
Combining other ndb_config options (such as --query or --type) with --configinfo (with or
without the --xml option) is not supported. Currently, if you attempt to do so, the usual result is that
all other options besides --configinfo or --xml are simply ignored. However, this behavior is not
guaranteed and is subject to change at any time. In addition, since ndb_config, when used with the --
configinfo option, does not access the NDB Cluster or read any files, trying to specify additional options
such as --ndb-connectstring or --config-file with --configinfo serves no purpose.
Examples
1. To obtain the node ID and type of each node in the cluster:
$> ./ndb_config -q nodeid,type --fields=':' --rows='\n'
1:ndbd
2:ndbd
3:ndbd
4:ndbd
5:ndb_mgmd
6:mysqld
7:mysqld
8:mysqld
9:mysqld
In this example, we used the --fields options to separate the node ID and type of each node with
a colon character (:), and the --rows options to place the values for each node on a new line in the
output.
2. To produce a connection string that can be used by data, SQL, and API nodes to connect to the
management server:
$> ./ndb_config --config-file=usr/local/mysql/cluster-data/config.ini \
--query=hostname,portnumber --fields=: --rows=, --type=ndb_mgmd
198.51.100.179:1186
3. This invocation of ndb_config checks only data nodes (using the --type option), and shows
the values for each node's ID and host name, as well as the values set for its DataMemory,
IndexMemory, and DataDir parameters:
$> ./ndb_config --type=ndbd --query=nodeid,host,datamemory,indexmemory,datadir -f ' : ' -r '\n'
1 : 198.51.100.193 : 83886080 : 18874368 : /usr/local/mysql/cluster-data
2 : 198.51.100.112 : 83886080 : 18874368 : /usr/local/mysql/cluster-data
3 : 198.51.100.176 : 83886080 : 18874368 : /usr/local/mysql/cluster-data
4 : 198.51.100.119 : 83886080 : 18874368 : /usr/local/mysql/cluster-data

In this example, we used the short options -f and -r for setting the field delimiter and row separator,
respectively, as well as the short option -q to pass a list of parameters to be obtained.
4. To exclude results from any host except one in particular, use the --host option:
$> ./ndb_config --host=198.51.100.176 -f : -r '\n' -q id,type
3:ndbd
5:ndb_mgmd
In this example, we also used the short form -q to determine the attributes to be queried.
Similarly, you can limit results to a node with a specific ID using the --nodeid option.

### 18.5.8 ndb_cpcd — Automate Testing for NDB Development

A utility having this name was formerly part of an internal automated test framework used in testing and
debugging NDB Cluster. It is no longer included in NDB Cluster distributions provided by Oracle.

### 18.5.9 ndb_delete_all — Delete All Rows from an NDB Table

ndb_delete_all deletes all rows from the given NDB table. In some cases, this can be much faster than
DELETE or even TRUNCATE TABLE.
Usage
ndb_delete_all -c connection_string tbl_name -d db_name
This deletes all rows from the table named tbl_name in the database named db_name. It is exactly
equivalent to executing TRUNCATE db_name.tbl_name in MySQL.
Options that can be used with ndb_delete_all are shown in the following table. Additional descriptions
follow the table.
Table 18.23 Command-line options used with the program ndb_delete_all
Format
Description
Added, Deprecated, or
Removed
--character-sets-dir=path
Directory containing character
sets
(Supported in all NDB releases
based on MySQL 5.6)
--connect-retries=#
Number of times to retry
connection before giving up
ADDED: NDB 7.4.9
--connect-retry-delay=#
Number of seconds to wait
between attempts to contact
management server
ADDED: NDB 7.4.9
--connect-
string=connection_string,
-c connection_string
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--core-file
Write core file on error; used in
debugging
(Supported in all NDB releases
based on MySQL 5.6)
--database=name,
-d name
Name of the database in which
the table is found
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-extra-
file=path
Read given file after global files
are read
(Supported in all NDB releases
based on MySQL 5.6)

Format
Description
Added, Deprecated, or
Removed
--defaults-file=path
Read default options from given
file only
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-group-
suffix=string
Also read groups with
concat(group, suffix)
(Supported in all NDB releases
based on MySQL 5.6)
--diskscan
Perform disk scan
(Supported in all NDB releases
based on MySQL 5.6)
--help,
-?
Display help text and exit
(Supported in all NDB releases
based on MySQL 5.6)
--login-path=path
Read given path from login file
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-
connectstring=connection_string,
-c connection_string
Set connect string for
connecting to ndb_mgmd.
Syntax: "[nodeid=id;]
[host=]hostname[:port]".
Overrides entries in
NDB_CONNECTSTRING and
my.cnf
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-mgmd-
host=connection_string,
-c connection_string
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-nodeid=#
Set node ID for this node,
overriding any ID set by --ndb-
connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-optimized-node-
selection
Enable optimizations for selection
of nodes for transactions. Enabled
by default; use --skip-ndb-
optimized-node-selection to
disable
(Supported in all NDB releases
based on MySQL 5.6)
--no-defaults
Do not read default options from
any option file other than login file
(Supported in all NDB releases
based on MySQL 5.6)
--print-defaults
Print program argument list and
exit
(Supported in all NDB releases
based on MySQL 5.6)
--transactional,
-t
Perform delete in one single
transaction; possible to run out of
operations when used
(Supported in all NDB releases
based on MySQL 5.6)
--tupscan
Perform tuple scan
(Supported in all NDB releases
based on MySQL 5.6)
--usage,
-?
Display help text and exit; same
as --help
(Supported in all NDB releases
based on MySQL 5.6)
--version,
-V
Display version information and
exit
(Supported in all NDB releases
based on MySQL 5.6)

• --character-sets-dir
Command-Line Format
--character-sets-dir=path
Directory containing character sets.
• --connect-retries
Command-Line Format
--connect-retries=#
Introduced
5.6.28-ndb-7.4.9
Type
Integer
Default Value
12
Minimum Value
0
Maximum Value
12
Number of times to retry connection before giving up.
• --connect-retry-delay
Command-Line Format
--connect-retry-delay=#
Introduced
5.6.28-ndb-7.4.9
Type
Integer
Default Value
5
Minimum Value
0
Maximum Value
5
Number of seconds to wait between attempts to contact management server.
• --connect-string
Command-Line Format
--connect-string=connection_string
Type
String
Default Value
[none]
Same as --ndb-connectstring.
• --core-file
Command-Line Format
--core-file
Write core file on error; used in debugging.
• --database, -d
Command-Line Format
--database=name

• --defaults-extra-file
Command-Line Format
--defaults-extra-file=path
Type
String
Default Value
[none]
Read given file after global files are read.
• --defaults-file
Command-Line Format
--defaults-file=path
Type
String
Default Value
[none]
Read default options from given file only.
• --defaults-group-suffix
Command-Line Format
--defaults-group-suffix=string
Type
String
Default Value
[none]
Also read groups with concat(group, suffix).
• --diskscan
Command-Line Format
--diskscan
Run a disk scan.
• --help
Command-Line Format
--help
Display help text and exit.
• --login-path
Command-Line Format
--login-path=path
Type
String
Default Value
[none]
Read given path from login file.
• --ndb-connectstring

Default Value
[none]
Set connect string for connecting to ndb_mgmd. Syntax: "[nodeid=id;][host=]hostname[:port]". Overrides
entries in NDB_CONNECTSTRING and my.cnf.
• --ndb-mgmd-host
Command-Line Format
--ndb-mgmd-host=connection_string
Type
String
Default Value
[none]
Same as --ndb-connectstring.
• --ndb-nodeid
Command-Line Format
--ndb-nodeid=#
Type
Integer
Default Value
[none]
Set node ID for this node, overriding any ID set by --ndb-connectstring.
• --ndb-optimized-node-selection
Command-Line Format
--ndb-optimized-node-selection
Enable optimizations for selection of nodes for transactions. Enabled by default; use --skip-ndb-
optimized-node-selection to disable.
• --no-defaults
Command-Line Format
--no-defaults
Do not read default options from any option file other than login file.
• --print-defaults
Command-Line Format
--print-defaults
Print program argument list and exit.
• --transactional, -t
Use of this option causes the delete operation to be performed as a single transaction.
Warning
With very large tables, using this option may cause the number of operations
available to the cluster to be exceeded.

• --usage
Command-Line Format
--usage
Display help text and exit; same as --help.
• --version
Command-Line Format
--version
Display version information and exit.

### 18.5.10 ndb_desc — Describe NDB Tables

ndb_desc provides a detailed description of one or more NDB tables.
Usage
ndb_desc -c connection_string tbl_name -d db_name [options]
ndb_desc -c connection_string index_name -d db_name -t tbl_name
Additional options that can be used with ndb_desc are listed later in this section.
Sample Output
MySQL table creation and population statements:
USE test;
CREATE TABLE fish (
    id INT(11) NOT NULL AUTO_INCREMENT,
    name VARCHAR(20) NOT NULL,
    length_mm INT(11) NOT NULL,
    weight_gm INT(11) NOT NULL,
    PRIMARY KEY pk (id),
    UNIQUE KEY uk (name)
) ENGINE=NDB;
INSERT INTO fish VALUES
    ('','guppy', 35, 2), ('','tuna', 2500, 150000),
    ('','shark', 3000, 110000), ('','manta ray', 1500, 50000),
    ('','grouper', 900, 125000), ('','puffer', 250, 2500);
Output from ndb_desc:
$> ./ndb_desc -c localhost fish -d test -p
-- fish --
Version: 2
Fragment type: 9
K Value: 6
Min load factor: 78
Max load factor: 80
Temporary table: no
Number of attributes: 4
Number of primary keys: 1
Length of frm data: 311
Row Checksum: 1
Row GCI: 1
SingleUserMode: 0
ForceVarPart: 1

FragmentCount: 2
TableStatus: Retrieved
-- Attributes --
id Int PRIMARY KEY DISTRIBUTION KEY AT=FIXED ST=MEMORY AUTO_INCR
name Varchar(20;latin1_swedish_ci) NOT NULL AT=SHORT_VAR ST=MEMORY
length_mm Int NOT NULL AT=FIXED ST=MEMORY
weight_gm Int NOT NULL AT=FIXED ST=MEMORY
-- Indexes --
PRIMARY KEY(id) - UniqueHashIndex
PRIMARY(id) - OrderedIndex
uk$unique(name) - UniqueHashIndex
uk(name) - OrderedIndex
-- Per partition info --
Partition  Row count  Commit count  Frag fixed memory ...
0          2          2             32768             ...
1          4          4             32768             ...
... Frag varsized memory  Extent_space  Free extent_space
... 32768                 0             0
... 32768                 0             0
NDBT_ProgramExit: 0 - OK
Information about multiple tables can be obtained in a single invocation of ndb_desc by using their names,
separated by spaces. All of the tables must be in the same database.
You can obtain additional information about a specific index using the --table (short form: -t) option and
supplying the name of the index as the first argument to ndb_desc, as shown here:
$> ./ndb_desc uk -d test -t fish
-- uk --
Version: 3
Base table: fish
Number of attributes: 1
Logging: 0
Index type: OrderedIndex
Index status: Retrieved
-- Attributes --
name Varchar(20;latin1_swedish_ci) NOT NULL AT=SHORT_VAR ST=MEMORY
-- IndexTable 10/uk --
Version: 3
Fragment type: FragUndefined
K Value: 6
Min load factor: 78
Max load factor: 80
Temporary table: yes
Number of attributes: 2
Number of primary keys: 1
Length of frm data: 0
Row Checksum: 1
Row GCI: 1
SingleUserMode: 2
ForceVarPart: 0
FragmentCount: 4
ExtraRowGciBits: 0
ExtraRowAuthorBits: 0
TableStatus: Retrieved
-- Attributes --
name Varchar(20;latin1_swedish_ci) NOT NULL AT=SHORT_VAR ST=MEMORY
NDB$TNODE Unsigned [64] PRIMARY KEY DISTRIBUTION KEY AT=FIXED ST=MEMORY
-- Indexes --
PRIMARY KEY(NDB$TNODE) - UniqueHashIndex
NDBT_ProgramExit: 0 - OK

When an index is specified in this way, the --extra-partition-info and --extra-node-info
options have no effect.
The Version column in the output contains the table's schema object version. For information about
interpreting this value, see NDB Schema Object Versions.
The Extent_space and Free extent_space columns are applicable only to NDB tables having
columns on disk; for tables having only in-memory columns, these columns always contain the value 0.
To illustrate their use, we modify the previous example. First, we must create the necessary Disk Data
objects, as shown here:
CREATE LOGFILE GROUP lg_1
    ADD UNDOFILE 'undo_1.log'
    INITIAL_SIZE 16M
    UNDO_BUFFER_SIZE 2M
    ENGINE NDB;
ALTER LOGFILE GROUP lg_1
    ADD UNDOFILE 'undo_2.log'
    INITIAL_SIZE 12M
    ENGINE NDB;
CREATE TABLESPACE ts_1
    ADD DATAFILE 'data_1.dat'
    USE LOGFILE GROUP lg_1
    INITIAL_SIZE 32M
    ENGINE NDB;
ALTER TABLESPACE ts_1
    ADD DATAFILE 'data_2.dat'
    INITIAL_SIZE 48M
    ENGINE NDB;
(For more information on the statements just shown and the objects created by them, see
Section 18.6.11.1, “NDB Cluster Disk Data Objects”, as well as Section 13.1.14, “CREATE LOGFILE
GROUP Statement”, and Section 13.1.18, “CREATE TABLESPACE Statement”.)
Now we can create and populate a version of the fish table that stores 2 of its columns on disk (deleting
the previous version of the table first, if it already exists):
CREATE TABLE fish (
    id INT(11) NOT NULL AUTO_INCREMENT,
    name VARCHAR(20) NOT NULL,
    length_mm INT(11) NOT NULL,
    weight_gm INT(11) NOT NULL,
    PRIMARY KEY pk (id),
    UNIQUE KEY uk (name)
) TABLESPACE ts_1 STORAGE DISK
ENGINE=NDB;
INSERT INTO fish VALUES
    ('','guppy', 35, 2), ('','tuna', 2500, 150000),
    ('','shark', 3000, 110000), ('','manta ray', 1500, 50000),
    ('','grouper', 900, 125000), ('','puffer', 250, 2500);
When run against this version of the table, ndb_desc displays the following output:
$> ./ndb_desc -c localhost fish -d test -p
-- fish --
Version: 3
Fragment type: 9
K Value: 6
Min load factor: 78

Max load factor: 80
Temporary table: no
Number of attributes: 4
Number of primary keys: 1
Length of frm data: 321
Row Checksum: 1
Row GCI: 1
SingleUserMode: 0
ForceVarPart: 1
FragmentCount: 2
TableStatus: Retrieved
-- Attributes --
id Int PRIMARY KEY DISTRIBUTION KEY AT=FIXED ST=MEMORY AUTO_INCR
name Varchar(20;latin1_swedish_ci) NOT NULL AT=SHORT_VAR ST=MEMORY
length_mm Int NOT NULL AT=FIXED ST=DISK
weight_gm Int NOT NULL AT=FIXED ST=DISK
-- Indexes --
PRIMARY KEY(id) - UniqueHashIndex
PRIMARY(id) - OrderedIndex
uk$unique(name) - UniqueHashIndex
uk(name) - OrderedIndex
-- Per partition info --
Partition  Row count  Commit count  Frag fixed memory ...
0          2          2             32768             ...
1          4          4             32768             ...
... Frag varsized memory  Extent_space  Free extent_space
... 32768                 0             0
... 32768                 0             0
NDBT_ProgramExit: 0 - OK
This means that 1048576 bytes are allocated from the tablespace for this table on each partition, of which
1044440 bytes remain free for additional storage. In other words, 1048576 - 1044440 = 4136 bytes per
partition is currently being used to store the data from this table's disk-based columns. The number of
bytes shown as Free extent_space is available for storing on-disk column data from the fish table
only; for this reason, it is not visible when selecting from the Information Schema FILES table.
Options that can be used with ndb_desc are shown in the following table. Additional descriptions follow
the table.
Table 18.24 Command-line options used with the program ndb_desc
Format
Description
Added, Deprecated, or
Removed
--blob-info,
-b
Include partition information for
BLOB tables in output. Requires
that the -p option also be used
(Supported in all NDB releases
based on MySQL 5.6)
--character-sets-dir=path
Directory containing character
sets
(Supported in all NDB releases
based on MySQL 5.6)
--connect-retries=#
Number of times to retry
connection before giving up
ADDED: NDB 7.4.9
--connect-retry-delay=#
Number of seconds to wait
between attempts to contact
management server
ADDED: NDB 7.4.9
--connect-
string=connection_string,
-c connection_string
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)

Format
Description
Added, Deprecated, or
Removed
--core-file
Write core file on error; used in
debugging
(Supported in all NDB releases
based on MySQL 5.6)
--database=name,
-d name
Name of database containing
table
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-extra-
file=path
Read given file after global files
are read
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-file=path
Read default options from given
file only
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-group-
suffix=string
Also read groups with
concat(group, suffix)
(Supported in all NDB releases
based on MySQL 5.6)
--extra-node-info,
-n
Include partition-to-data-node
mappings in output; requires --
extra-partition-info
(Supported in all NDB releases
based on MySQL 5.6)
--extra-partition-info,
-p
Display information about
partitions
(Supported in all NDB releases
based on MySQL 5.6)
--help,
-?
Display help text and exit
(Supported in all NDB releases
based on MySQL 5.6)
--login-path=path
Read given path from login file
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-
connectstring=connection_string,
-c connection_string
Set connect string for
connecting to ndb_mgmd.
Syntax: "[nodeid=id;]
[host=]hostname[:port]".
Overrides entries in
NDB_CONNECTSTRING and
my.cnf
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-mgmd-
host=connection_string,
-c connection_string
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-nodeid=#
Set node ID for this node,
overriding any ID set by --ndb-
connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-optimized-node-
selection
Enable optimizations for selection
of nodes for transactions. Enabled
by default; use --skip-ndb-
optimized-node-selection to
disable
(Supported in all NDB releases
based on MySQL 5.6)
--no-defaults
Do not read default options from
any option file other than login file
(Supported in all NDB releases
based on MySQL 5.6)
--print-defaults
Print program argument list and
exit
(Supported in all NDB releases
based on MySQL 5.6)
--retries=#,
Number of times to retry the
connection (once per second)
(Supported in all NDB releases
based on MySQL 5.6)

Format
Description
Added, Deprecated, or
Removed
-r #
--table=name,
-t name
Specify the table in which to find
an index. When this option is
used, -p and -n have no effect and
are ignored
(Supported in all NDB releases
based on MySQL 5.6)
--unqualified,
-u
Use unqualified table names
(Supported in all NDB releases
based on MySQL 5.6)
--usage,
-?
Display help text and exit; same
as --help
(Supported in all NDB releases
based on MySQL 5.6)
--version,
-V
Display version information and
exit
(Supported in all NDB releases
based on MySQL 5.6)
• --auto-inc, -a
Show the next value for a table's AUTO_INCREMENT column, if it has one.
• --blob-info, -b
Include information about subordinate BLOB and TEXT columns.
Use of this option also requires the use of the --extra-partition-info (-p) option.
• --character-sets-dir
Command-Line Format
--character-sets-dir=path
Directory containing character sets.
• --connect-retries
Command-Line Format
--connect-retries=#
Introduced
5.6.28-ndb-7.4.9
Type
Integer
Default Value
12
Minimum Value
0
Maximum Value
12
Number of times to retry connection before giving up.
• --connect-retry-delay
Command-Line Format
--connect-retry-delay=#
Introduced
5.6.28-ndb-7.4.9
Type
Integer
Default Value
5
Minimum Value
0

Maximum Value
5
Number of seconds to wait between attempts to contact management server.
• --connect-string
Command-Line Format
--connect-string=connection_string
Type
String
Default Value
[none]
Same as --ndb-connectstring.
• --context, -x
Show additional contextual information for the table such as schema, database name, table name, and
the table's internal ID.
• --core-file
Command-Line Format
--core-file
Write core file on error; used in debugging.
• --database=db_name, -d
Specify the database in which the table should be found.
• --defaults-extra-file
Command-Line Format
--defaults-extra-file=path
Type
String
Default Value
[none]
Read given file after global files are read.
• --defaults-file
Command-Line Format
--defaults-file=path
Type
String
Default Value
[none]
Read default options from given file only.
• --defaults-group-suffix
Command-Line Format
--defaults-group-suffix=string
Type
String
Default Value
[none]

• --extra-node-info, -n
Include information about the mappings between table partitions and the data nodes upon which they
reside. This information can be useful for verifying distribution awareness mechanisms and supporting
more efficient application access to the data stored in NDB Cluster.
Use of this option also requires the use of the --extra-partition-info (-p) option.
• --extra-partition-info, -p
Print additional information about the table's partitions.
• --help
Command-Line Format
--help
Display help text and exit.
• --login-path
Command-Line Format
--login-path=path
Type
String
Default Value
[none]
Read given path from login file.
• --ndb-connectstring
Command-Line Format
--ndb-connectstring=connection_string
Type
String
Default Value
[none]
Set connect string for connecting to ndb_mgmd. Syntax: "[nodeid=id;][host=]hostname[:port]". Overrides
entries in NDB_CONNECTSTRING and my.cnf.
• --ndb-mgmd-host
Command-Line Format
--ndb-mgmd-host=connection_string
Type
String
Default Value
[none]
Same as --ndb-connectstring.
• --ndb-nodeid
Command-Line Format
--ndb-nodeid=#
Type
Integer
Default Value
[none]

• --ndb-optimized-node-selection
Command-Line Format
--ndb-optimized-node-selection
Enable optimizations for selection of nodes for transactions. Enabled by default; use --skip-ndb-
optimized-node-selection to disable.
• --no-defaults
Command-Line Format
--no-defaults
Do not read default options from any option file other than login file.
• --print-defaults
Command-Line Format
--print-defaults
Print program argument list and exit.
• --retries=#, -r
Try to connect this many times before giving up. One connect attempt is made per second.
• --table=tbl_name, -t
Specify the table in which to look for an index.
• --unqualified, -u
Use unqualified table names.
• --usage
Command-Line Format
--usage
Display help text and exit; same as --help.
• --version
Command-Line Format
--version
Display version information and exit.
In NDB 7.3 and NDB 7.4, ordering of table indexes listed in the output is not deterministic, and can vary
between platforms. This issue is addressed in NDB 7.5. (Bug #81763, Bug #23547742)

### 18.5.11 ndb_drop_index — Drop Index from an NDB Table

ndb_drop_index drops the specified index from an NDB table. It is recommended that you use this utility
only as an example for writing NDB API applications—see the Warning later in this section for details.
Usage
ndb_drop_index -c connection_string table_name index -d db_name
The statement shown above drops the index named index from the table in the database.

Options that can be used with ndb_drop_index are shown in the following table. Additional descriptions
follow the table.
Table 18.25 Command-line options used with the program ndb_drop_index
Format
Description
Added, Deprecated, or
Removed
--character-sets-dir=path
Directory containing character
sets
(Supported in all NDB releases
based on MySQL 5.6)
--connect-retries=#
Number of times to retry
connection before giving up
ADDED: NDB 7.4.9
--connect-retry-delay=#
Number of seconds to wait
between attempts to contact
management server
ADDED: NDB 7.4.9
--connect-
string=connection_string,
-c connection_string
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--core-file
Write core file on error; used in
debugging
(Supported in all NDB releases
based on MySQL 5.6)
--database=name,
-d name
Name of database in which table
is found
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-extra-
file=path
Read given file after global files
are read
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-file=path
Read default options from given
file only
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-group-
suffix=string
Also read groups with
concat(group, suffix)
(Supported in all NDB releases
based on MySQL 5.6)
--help,
-?
Display help text and exit
(Supported in all NDB releases
based on MySQL 5.6)
--login-path=path
Read given path from login file
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-
connectstring=connection_string,
-c connection_string
Set connect string for
connecting to ndb_mgmd.
Syntax: "[nodeid=id;]
[host=]hostname[:port]".
Overrides entries in
NDB_CONNECTSTRING and
my.cnf
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-mgmd-
host=connection_string,
-c connection_string
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-nodeid=#
Set node ID for this node,
overriding any ID set by --ndb-
connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-optimized-node-
selection
Enable optimizations for selection
of nodes for transactions. Enabled
(Supported in all NDB releases
based on MySQL 5.6)

Format
Description
Added, Deprecated, or
Removed
by default; use --skip-ndb-
optimized-node-selection to
disable
--no-defaults
Do not read default options from
any option file other than login file
(Supported in all NDB releases
based on MySQL 5.6)
--print-defaults
Print program argument list and
exit
(Supported in all NDB releases
based on MySQL 5.6)
--usage,
-?
Display help text and exit; same
as --help
(Supported in all NDB releases
based on MySQL 5.6)
--version,
-V
Display version information and
exit
(Supported in all NDB releases
based on MySQL 5.6)
• --character-sets-dir
Command-Line Format
--character-sets-dir=path
Directory containing character sets.
• --connect-retries
Command-Line Format
--connect-retries=#
Introduced
5.6.28-ndb-7.4.9
Type
Integer
Default Value
12
Minimum Value
0
Maximum Value
12
Number of times to retry connection before giving up.
• --connect-retry-delay
Command-Line Format
--connect-retry-delay=#
Introduced
5.6.28-ndb-7.4.9
Type
Integer
Default Value
5
Minimum Value
0
Maximum Value
5
Number of seconds to wait between attempts to contact management server.
• --connect-string
C
d Li
F
t

Default Value
[none]
Same as --ndb-connectstring.
• --core-file
Command-Line Format
--core-file
Write core file on error; used in debugging.
• --database, -d
Command-Line Format
--database=name
Type
String
Default Value
TEST_DB
Name of the database in which the table resides.
• --defaults-extra-file
Command-Line Format
--defaults-extra-file=path
Type
String
Default Value
[none]
Read given file after global files are read.
• --defaults-file
Command-Line Format
--defaults-file=path
Type
String
Default Value
[none]
Read default options from given file only.
• --defaults-group-suffix
Command-Line Format
--defaults-group-suffix=string
Type
String
Default Value
[none]
Also read groups with concat(group, suffix).
• --help
Command-Line Format
--help
Display help text and exit.
• --login-path
Command-Line Format
--login-path=path
Type
String

Default Value
[none]
Read given path from login file.
• --ndb-connectstring
Command-Line Format
--ndb-connectstring=connection_string
Type
String
Default Value
[none]
Set connect string for connecting to ndb_mgmd. Syntax: "[nodeid=id;][host=]hostname[:port]". Overrides
entries in NDB_CONNECTSTRING and my.cnf.
• --ndb-mgmd-host
Command-Line Format
--ndb-mgmd-host=connection_string
Type
String
Default Value
[none]
Same as --ndb-connectstring.
• --ndb-nodeid
Command-Line Format
--ndb-nodeid=#
Type
Integer
Default Value
[none]
Set node ID for this node, overriding any ID set by --ndb-connectstring.
• --ndb-optimized-node-selection
Command-Line Format
--ndb-optimized-node-selection
Enable optimizations for selection of nodes for transactions. Enabled by default; use --skip-ndb-
optimized-node-selection to disable.
• --no-defaults
Command-Line Format
--no-defaults
Do not read default options from any option file other than login file.
• --print-defaults
Command-Line Format
--print-defaults
Print program argument list and exit.
• --usage
Command-Line Format
--usage
Display help text and exit; same as --help.

• --version
Command-Line Format
--version
Display version information and exit.
Warning
Operations performed on Cluster table indexes using the NDB API are not visible to
MySQL and make the table unusable by a MySQL server. If you use this program
to drop an index, then try to access the table from an SQL node, an error results, as
shown here:
$> ./ndb_drop_index -c localhost dogs ix -d ctest1
Dropping index dogs/idx...OK
NDBT_ProgramExit: 0 - OK
$> ./mysql -u jon -p ctest1
Enter password: *******
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 7 to server version: 5.6.51-ndb-7.3.33
Type 'help;' or '\h' for help. Type '\c' to clear the buffer.
mysql> SHOW TABLES;
+------------------+
| Tables_in_ctest1 |
+------------------+
| a                |
| bt1              |
| bt2              |
| dogs             |
| employees        |
| fish             |
+------------------+
6 rows in set (0.00 sec)
mysql> SELECT * FROM dogs;
ERROR 1296 (HY000): Got error 4243 'Index not found' from NDBCLUSTER
In such a case, your only option for making the table available to MySQL again is to drop the table and
re-create it. You can use either the SQL statementDROP TABLE or the ndb_drop_table utility (see
Section 18.5.12, “ndb_drop_table — Drop an NDB Table”) to drop the table.

### 18.5.12 ndb_drop_table — Drop an NDB Table

ndb_drop_table drops the specified NDB table. (If you try to use this on a table created with a storage
engine other than NDB, the attempt fails with the error 723: No such table exists.) This operation
is extremely fast; in some cases, it can be an order of magnitude faster than using a MySQL DROP TABLE
statement on an NDB table.
Usage
ndb_drop_table -c connection_string tbl_name -d db_name
Options that can be used with ndb_drop_table are shown in the following table. Additional descriptions
follow the table.

Table 18.26 Command-line options used with the program ndb_drop_table
Format
Description
Added, Deprecated, or
Removed
--character-sets-dir=path
Directory containing character
sets
(Supported in all NDB releases
based on MySQL 5.6)
--connect-retries=#
Number of times to retry
connection before giving up
ADDED: NDB 7.4.9
--connect-retry-delay=#
Number of seconds to wait
between attempts to contact
management server
ADDED: NDB 7.4.9
--connect-
string=connection_string,
-c connection_string
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--core-file
Write core file on error; used in
debugging
(Supported in all NDB releases
based on MySQL 5.6)
--database=name,
-d name
Name of database in which table
is found
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-extra-
file=path
Read given file after global files
are read
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-file=path
Read default options from given
file only
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-group-
suffix=string
Also read groups with
concat(group, suffix)
(Supported in all NDB releases
based on MySQL 5.6)
--help,
-?
Display help text and exit
(Supported in all NDB releases
based on MySQL 5.6)
--login-path=path
Read given path from login file
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-
connectstring=connection_string,
-c connection_string
Set connect string for
connecting to ndb_mgmd.
Syntax: "[nodeid=id;]
[host=]hostname[:port]".
Overrides entries in
NDB_CONNECTSTRING and
my.cnf
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-mgmd-
host=connection_string,
-c connection_string
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-nodeid=#
Set node ID for this node,
overriding any ID set by --ndb-
connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-optimized-node-
selection
Enable optimizations for selection
of nodes for transactions. Enabled
by default; use --skip-ndb-
(Supported in all NDB releases
based on MySQL 5.6)

Format
Description
Added, Deprecated, or
Removed
optimized-node-selection to
disable
--no-defaults
Do not read default options from
any option file other than login file
(Supported in all NDB releases
based on MySQL 5.6)
--print-defaults
Print program argument list and
exit
(Supported in all NDB releases
based on MySQL 5.6)
--usage,
-?
Display help text and exit; same
as --help
(Supported in all NDB releases
based on MySQL 5.6)
--version,
-V
Display version information and
exit
(Supported in all NDB releases
based on MySQL 5.6)
• --character-sets-dir
Command-Line Format
--character-sets-dir=path
Directory containing character sets.
• --connect-retries
Command-Line Format
--connect-retries=#
Introduced
5.6.28-ndb-7.4.9
Type
Integer
Default Value
12
Minimum Value
0
Maximum Value
12
Number of times to retry connection before giving up.
• --connect-retry-delay
Command-Line Format
--connect-retry-delay=#
Introduced
5.6.28-ndb-7.4.9
Type
Integer
Default Value
5
Minimum Value
0
Maximum Value
5
Number of seconds to wait between attempts to contact management server.
• --connect-string
Command-Line Format
--connect-string=connection_string

Default Value
[none]
Same as --ndb-connectstring.
• --core-file
Command-Line Format
--core-file
Write core file on error; used in debugging.
• --database, -d
Command-Line Format
--database=name
Type
String
Default Value
TEST_DB
Name of the database in which the table resides.
• --defaults-extra-file
Command-Line Format
--defaults-extra-file=path
Type
String
Default Value
[none]
Read given file after global files are read.
• --defaults-file
Command-Line Format
--defaults-file=path
Type
String
Default Value
[none]
Read default options from given file only.
• --defaults-group-suffix
Command-Line Format
--defaults-group-suffix=string
Type
String
Default Value
[none]
Also read groups with concat(group, suffix).
• --help
Command-Line Format
--help
Display help text and exit.
• --login-path
Command-Line Format
--login-path=path
Type
String

Default Value
[none]
Read given path from login file.
• --ndb-connectstring
Command-Line Format
--ndb-connectstring=connection_string
Type
String
Default Value
[none]
Set connect string for connecting to ndb_mgmd. Syntax: "[nodeid=id;][host=]hostname[:port]". Overrides
entries in NDB_CONNECTSTRING and my.cnf.
• --ndb-mgmd-host
Command-Line Format
--ndb-mgmd-host=connection_string
Type
String
Default Value
[none]
Same as --ndb-connectstring.
• --ndb-nodeid
Command-Line Format
--ndb-nodeid=#
Type
Integer
Default Value
[none]
Set node ID for this node, overriding any ID set by --ndb-connectstring.
• --ndb-optimized-node-selection
Command-Line Format
--ndb-optimized-node-selection
Enable optimizations for selection of nodes for transactions. Enabled by default; use --skip-ndb-
optimized-node-selection to disable.
• --no-defaults
Command-Line Format
--no-defaults
Do not read default options from any option file other than login file.
• --print-defaults
Command-Line Format
--print-defaults
Print program argument list and exit.
• --usage
Command-Line Format
--usage
Display help text and exit; same as --help.

• --version
Command-Line Format
--version
Display version information and exit.

### 18.5.13 ndb_error_reporter — NDB Error-Reporting Utility

ndb_error_reporter creates an archive from data node and management node log files that can be
used to help diagnose bugs or other problems with a cluster. It is highly recommended that you make use
of this utility when filing reports of bugs in NDB Cluster.
Options that can be used with ndb_error_reporter are shown in the following table. Additional
descriptions follow the table.
ndb_error_reporter did not support the --help option prior to NDB 7.3.3 (Bug #11756666, Bug
#48606). The --connection-timeout --dry-scp, and --skip-nodegroup options were also added
in this release (Bug #16602002).
Table 18.27 Command-line options used with the program ndb_error_reporter
Format
Description
Added, Deprecated, or
Removed
--connection-timeout=#
Number of seconds to wait when
connecting to nodes before timing
out
ADDED: NDB 7.3.3
--dry-scp
Disable scp with remote hosts;
used in testing only
ADDED: NDB 7.3.3
--fs
Include file system data in error
report; can use a large amount of
disk space
(Supported in all NDB releases
based on MySQL 5.6)
--help,
-?
Display help text and exit
(Supported in all NDB releases
based on MySQL 5.6)
--skip-nodegroup=#
Skip all nodes in the node group
having this ID
ADDED: NDB 7.3.3
Usage
ndb_error_reporter path/to/config-file [username] [options]
This utility is intended for use on a management node host, and requires the path to the management host
configuration file (usually named config.ini). Optionally, you can supply the name of a user that is able
to access the cluster's data nodes using SSH, to copy the data node log files. ndb_error_reporter
then includes all of these files in archive that is created in the same directory in which it is run. The archive
is named ndb_error_report_YYYYMMDDhhmmss.tar.bz2, where YYYYMMDDhhmmss is a datetime
string.
 ndb_error_reporter also accepts the options listed here:
• --connection-timeout=timeout
Command-Line Format
--connection-timeout=#

Introduced
5.6.14-ndb-7.3.3
Type
Integer
Default Value
0
Wait this many seconds when trying to connect to nodes before timing out.
• --dry-scp
Command-Line Format
--dry-scp
Introduced
5.6.14-ndb-7.3.3
Run ndb_error_reporter without using scp from remote hosts. Used for testing only.
• --fs
Command-Line Format
--fs
Copy the data node file systems to the management host and include them in the archive.
Because data node file systems can be extremely large, even after being compressed, we ask that you
please do not send archives created using this option to Oracle unless you are specifically requested to
do so.
• --help
Command-Line Format
--help
Display help text and exit.
• --skip-nodegroup=nodegroup_id
Command-Line Format
--connection-timeout=#
Introduced
5.6.14-ndb-7.3.3
Type
Integer
Default Value
0
Skip all nodes belong to the node group having the supplied node group ID.

### 18.5.14 ndb_index_stat — NDB Index Statistics Utility

ndb_index_stat provides per-fragment statistical information about indexes on NDB tables. This includes
cache version and age, number of index entries per partition, and memory consumption by indexes.
Usage
To obtain basic index statistics about a given NDB table, invoke ndb_index_stat as shown here, with
the name of the table as the first argument and the name of the database containing this table specified
immediately following it, using the --database (-d) option:
ndb_index_stat table -d database
In this example, we use ndb_index_stat to obtain such information about an NDB table named mytable
in the test database:

$> ndb_index_stat -d test mytable
table:City index:PRIMARY fragCount:2
sampleVersion:3 loadTime:1399585986 sampleCount:1994 keyBytes:7976
query cache: valid:1 sampleCount:1994 totalBytes:27916
times in ms: save: 7.133 sort: 1.974 sort per sample: 0.000
NDBT_ProgramExit: 0 - OK
sampleVersion is the version number of the cache from which the statistics data is taken. Running
ndb_index_stat with the --update option causes sampleVersion to be incremented.
loadTime shows when the cache was last updated. This is expressed as seconds since the Unix Epoch.
sampleCount is the number of index entries found per partition. You can estimate the total number of
entries by multiplying this by the number of fragments (shown as fragCount).
sampleCount can be compared with the cardinality of SHOW INDEX or
INFORMATION_SCHEMA.STATISTICS, although the latter two provide a view of the table as a whole,
while ndb_index_stat provides a per-fragment average.
keyBytes is the number of bytes used by the index. In this example, the primary key is an integer, which
requires four bytes for each index, so keyBytes can be calculated in this case as shown here:
    keyBytes = sampleCount * (4 bytes per index) = 1994 * 4 = 7976
This information can also be obtained using the corresponding column definitions from the Information
Schema COLUMNS table (this requires a MySQL Server and a MySQL client application).
totalBytes is the total memory consumed by all indexes on the table, in bytes.
Timings shown in the preceding examples are specific to each invocation of ndb_index_stat.
The --verbose option provides some additional output, as shown here:
$> ndb_index_stat -d test mytable --verbose
random seed 1337010518
connected
loop 1 of 1
table:mytable index:PRIMARY fragCount:4
sampleVersion:2 loadTime:1336751773 sampleCount:0 keyBytes:0
read stats
query cache created
query cache: valid:1 sampleCount:0 totalBytes:0
times in ms: save: 20.766 sort: 0.001
disconnected
NDBT_ProgramExit: 0 - OK
$>
If the only output from the program is NDBT_ProgramExit: 0 - OK, this may indicate that no statistics
yet exist. To force them to be created (or updated if they already exist), invoke ndb_index_stat with the
--update option, or execute ANALYZE TABLE on the table in the mysql client.
Options
The following table includes options that are specific to the NDB Cluster ndb_index_stat utility.
Additional descriptions are listed following the table.

Table 18.28 Command-line options used with the program ndb_index_stat
Format
Description
Added, Deprecated, or
Removed
--character-sets-dir=path
Directory containing character
sets
(Supported in all NDB releases
based on MySQL 5.6)
--connect-retries=#
Number of times to retry
connection before giving up
ADDED: NDB 7.4.9
--connect-retry-delay=#
Number of seconds to wait
between attempts to contact
management server
ADDED: NDB 7.4.9
--connect-
string=connection_string,
-c connection_string
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--core-file
Write core file on error; used in
debugging
(Supported in all NDB releases
based on MySQL 5.6)
--database=name,
-d name
Name of database containing
table
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-extra-
file=path
Read given file after global files
are read
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-file=path
Read default options from given
file only
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-group-
suffix=string
Also read groups with
concat(group, suffix)
(Supported in all NDB releases
based on MySQL 5.6)
--delete
Delete index statistics for table,
stopping any auto-update
previously configured
(Supported in all NDB releases
based on MySQL 5.6)
--dump
Print query cache
(Supported in all NDB releases
based on MySQL 5.6)
--help,
-?
Display help text and exit
(Supported in all NDB releases
based on MySQL 5.6)
--login-path=path
Read given path from login file
(Supported in all NDB releases
based on MySQL 5.6)
--loops=#
Set the number of times to
perform given command; default is
0
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-
connectstring=connection_string,
-c connection_string
Set connect string for
connecting to ndb_mgmd.
Syntax: "[nodeid=id;]
[host=]hostname[:port]".
Overrides entries in
NDB_CONNECTSTRING and
my.cnf
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-mgmd-
host=connection_string,
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)

Format
Description
Added, Deprecated, or
Removed
-c connection_string
--ndb-nodeid=#
Set node ID for this node,
overriding any ID set by --ndb-
connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-optimized-node-
selection
Enable optimizations for selection
of nodes for transactions. Enabled
by default; use --skip-ndb-
optimized-node-selection to
disable
(Supported in all NDB releases
based on MySQL 5.6)
--no-defaults
Do not read default options from
any option file other than login file
(Supported in all NDB releases
based on MySQL 5.6)
--print-defaults
Print program argument list and
exit
(Supported in all NDB releases
based on MySQL 5.6)
--query=#
Perform random range queries on
first key attr (must be int unsigned)
(Supported in all NDB releases
based on MySQL 5.6)
--sys-drop
Drop any statistics tables and
events in NDB kernel (all statistics
are lost)
(Supported in all NDB releases
based on MySQL 5.6)
--sys-create
Create all statistics tables and
events in NDB kernel, if none of
them already exist
(Supported in all NDB releases
based on MySQL 5.6)
--sys-create-if-not-exist
Create any statistics tables and
events in NDB kernel that do not
already exist
(Supported in all NDB releases
based on MySQL 5.6)
--sys-create-if-not-valid
Create any statistics tables or
events that do not already exist
in the NDB kernel, after dropping
any that are invalid
(Supported in all NDB releases
based on MySQL 5.6)
--sys-check
Verify that NDB system index
statistics and event tables exist
(Supported in all NDB releases
based on MySQL 5.6)
--sys-skip-tables
Do not apply sys-* options to
tables
(Supported in all NDB releases
based on MySQL 5.6)
--sys-skip-events
Do not apply sys-* options to
events
(Supported in all NDB releases
based on MySQL 5.6)
--update
Update index statistics for table,
restarting any auto-update
previously configured
(Supported in all NDB releases
based on MySQL 5.6)
--usage,
-?
Display help text and exit; same
as --help
(Supported in all NDB releases
based on MySQL 5.6)
--verbose,
-v
Turn on verbose output
(Supported in all NDB releases
based on MySQL 5.6)
--version,
-V
Display version information and
exit
(Supported in all NDB releases
based on MySQL 5.6)

• --character-sets-dir
Command-Line Format
--character-sets-dir=path
Directory containing character sets.
• --connect-retries
Command-Line Format
--connect-retries=#
Introduced
5.6.28-ndb-7.4.9
Type
Integer
Default Value
12
Minimum Value
0
Maximum Value
12
Number of times to retry connection before giving up.
• --connect-retry-delay
Command-Line Format
--connect-retry-delay=#
Introduced
5.6.28-ndb-7.4.9
Type
Integer
Default Value
5
Minimum Value
0
Maximum Value
5
Number of seconds to wait between attempts to contact management server.
• --connect-string
Command-Line Format
--connect-string=connection_string
Type
String
Default Value
[none]
Same as --ndb-connectstring.
• --core-file
Command-Line Format
--core-file
Write core file on error; used in debugging.
• --database=name, -d name
Command-Line Format
--database=name
Type
String
Default Value
[none]
Minimum Value
Maximum Value

The name of the database that contains the table being queried.
• --defaults-extra-file
Command-Line Format
--defaults-extra-file=path
Type
String
Default Value
[none]
Read given file after global files are read.
• --defaults-file
Command-Line Format
--defaults-file=path
Type
String
Default Value
[none]
Read default options from given file only.
• --defaults-group-suffix
Command-Line Format
--defaults-group-suffix=string
Type
String
Default Value
[none]
Also read groups with concat(group, suffix).
• --delete
Command-Line Format
--delete
Delete the index statistics for the given table, stopping any auto-update that was previously configured.
• --dump
Command-Line Format
--dump
Dump the contents of the query cache.
• --help
Command-Line Format
--help
Display help text and exit.
• --login-path
Command-Line Format
--login-path=path

• --loops=#
Command-Line Format
--loops=#
Type
Numeric
Default Value
0
Minimum Value
0
Maximum Value
MAX_INT
Repeat commands this number of times (for use in testing).
• --ndb-connectstring
Command-Line Format
--ndb-connectstring=connection_string
Type
String
Default Value
[none]
Set connect string for connecting to ndb_mgmd. Syntax: "[nodeid=id;][host=]hostname[:port]". Overrides
entries in NDB_CONNECTSTRING and my.cnf.
• --ndb-mgmd-host
Command-Line Format
--ndb-mgmd-host=connection_string
Type
String
Default Value
[none]
Same as --ndb-connectstring.
• --ndb-nodeid
Command-Line Format
--ndb-nodeid=#
Type
Integer
Default Value
[none]
Set node ID for this node, overriding any ID set by --ndb-connectstring.
• --ndb-optimized-node-selection
Command-Line Format
--ndb-optimized-node-selection
Enable optimizations for selection of nodes for transactions. Enabled by default; use --skip-ndb-
optimized-node-selection to disable.
• --no-defaults
Command-Line Format
--no-defaults
Do not read default options from any option file other than login file.
• --print-defaults
Command-Line Format
--print-defaults

Print program argument list and exit.
• --query=#
Command-Line Format
--query=#
Type
Numeric
Default Value
0
Minimum Value
0
Maximum Value
MAX_INT
Perform random range queries on first key attribute (must be int unsigned).
• --sys-drop
Command-Line Format
--sys-drop
Drop all statistics tables and events in the NDB kernel. This causes all statistics to be lost.
• --sys-create
Command-Line Format
--sys-create
Create all statistics tables and events in the NDB kernel. This works only if none of them exist previously.
• --sys-create-if-not-exist
Command-Line Format
--sys-create-if-not-exist
Create any NDB system statistics tables or events (or both) that do not already exist when the program
is invoked.
• --sys-create-if-not-valid
Command-Line Format
--sys-create-if-not-valid
Create any NDB system statistics tables or events that do not already exist, after dropping any that are
invalid.
• --sys-check
Command-Line Format
--sys-check
Verify that all required system statistics tables and events exist in the NDB kernel.
• --sys-skip-tables
Command-Line Format
--sys-skip-tables
Do not apply any --sys-* options to any statistics tables.
• --sys-skip-events
Command-Line Format
--sys-skip-events

Do not apply any --sys-* options to any events.
• --update
Command-Line Format
--update
Update the index statistics for the given table, and restart any auto-update that was previously
configured.
• --usage
Command-Line Format
--usage
Display help text and exit; same as --help.
• --verbose
Command-Line Format
--verbose
Turn on verbose output.
• --version
Command-Line Format
--version
Display version information and exit.
ndb_index_stat system options.
 The following options are used to generate and update the statistics
tables in the NDB kernel. None of these options can be mixed with statistics options (see ndb_index_stat
statistics options).
• --sys-drop
• --sys-create
• --sys-create-if-not-exist
• --sys-create-if-not-valid
• --sys-check
• --sys-skip-tables
• --sys-skip-events
ndb_index_stat statistics options.
 The options listed here are used to generate index statistics. They
work with a given table and database. They cannot be mixed with system options (see ndb_index_stat
system options).
• --database
• --delete
• --update
• --dump

• --query

### 18.5.15 ndb_move_data — NDB Data Copy Utility

ndb_move_data copies data from one NDB table to another.
Usage
The program is invoked with the names of the source and target tables; either or both of these may be
qualified optionally with the database name. Both tables must use the NDB storage engine.
ndb_move_data options source target
Options that can be used with ndb_move_data are shown in the following table. Additional descriptions
follow the table.
Table 18.29 Command-line options used with the program ndb_move_data
Format
Description
Added, Deprecated, or
Removed
--abort-on-error
Dump core on permanent error
(debug option)
(Supported in all NDB releases
based on MySQL 5.6)
--character-sets-dir=path
Directory where character sets are (Supported in all NDB releases
based on MySQL 5.6)
--connect-retries=#
Number of times to retry
connection before giving up
ADDED: NDB 7.4.9
--connect-retry-delay=#
Number of seconds to wait
between attempts to contact
management server
ADDED: NDB 7.4.9
--connect-
string=connection_string,
-c connection_string
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--core-file
Write core file on error; used in
debugging
(Supported in all NDB releases
based on MySQL 5.6)
--database=name,
-d name
Name of database in which table
is found
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-extra-
file=path
Read given file after global files
are read
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-file=path
Read default options from given
file only
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-group-
suffix=string
Also read groups with
concat(group, suffix)
(Supported in all NDB releases
based on MySQL 5.6)
--drop-source
Drop source table after all rows
have been moved
(Supported in all NDB releases
based on MySQL 5.6)
--error-insert
Insert random temporary errors
(used in testing)
(Supported in all NDB releases
based on MySQL 5.6)
--exclude-missing-columns
Ignore extra columns in source or
target table
(Supported in all NDB releases
based on MySQL 5.6)

Format
Description
Added, Deprecated, or
Removed
--help,
-?
Display help text and exit
(Supported in all NDB releases
based on MySQL 5.6)
--login-path=path
Read given path from login file
(Supported in all NDB releases
based on MySQL 5.6)
--lossy-conversions,
-l
Allow attribute data to be
truncated when converted to
smaller type
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-
connectstring=connection_string,
-c connection_string
Set connect string for
connecting to ndb_mgmd.
Syntax: "[nodeid=id;]
[host=]hostname[:port]".
Overrides entries in
NDB_CONNECTSTRING and
my.cnf
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-mgmd-
host=connection_string,
-c connection_string
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-nodeid=#
Set node ID for this node,
overriding any ID set by --ndb-
connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-optimized-node-
selection
Enable optimizations for selection
of nodes for transactions. Enabled
by default; use --skip-ndb-
optimized-node-selection to
disable
(Supported in all NDB releases
based on MySQL 5.6)
--no-defaults
Do not read default options from
any option file other than login file
(Supported in all NDB releases
based on MySQL 5.6)
--print-defaults
Print program argument list and
exit
(Supported in all NDB releases
based on MySQL 5.6)
--promote-attributes,
-A
Allow attribute data to be
converted to larger type
(Supported in all NDB releases
based on MySQL 5.6)
--staging-tries=x[,y[,z]]
Specify tries on temporary errors;
format is x[,y[,z]] where x=max
tries (0=no limit), y=min delay
(ms), z=max delay (ms)
(Supported in all NDB releases
based on MySQL 5.6)
--usage,
-?
Display help text and exit; same
as --help
(Supported in all NDB releases
based on MySQL 5.6)
--verbose
Enable verbose messages
(Supported in all NDB releases
based on MySQL 5.6)
--version,
-V
Display version information and
exit
(Supported in all NDB releases
based on MySQL 5.6)
• --abort-on-error

Command-Line Format
--abort-on-error
Dump core on permanent error (debug option).
• --character-sets-dir=name
Command-Line Format
--character-sets-dir=path
Type
String
Default Value
[none]
Directory where character sets are.
• --connect-retry-delay
Command-Line Format
--connect-retry-delay=#
Introduced
5.6.28-ndb-7.4.9
Type
Integer
Default Value
5
Minimum Value
0
Maximum Value
5
Number of seconds to wait between attempts to contact management server.
• --connect-retries
Command-Line Format
--connect-retries=#
Introduced
5.6.28-ndb-7.4.9
Type
Integer
Default Value
12
Minimum Value
0
Maximum Value
12
Number of times to retry connection before giving up.
• --connect-string
Command-Line Format
--connect-string=connection_string
Type
String
Default Value
[none]
Same as --ndb-connectstring.
• --core-file
Command-Line Format
--core-file
Write core file on error; used in debugging.
• --database=dbname, -d

Command-Line Format
--database=name
Type
String
Default Value
TEST_DB
Name of the database in which the table is found.
• --defaults-extra-file
Command-Line Format
--defaults-extra-file=path
Type
String
Default Value
[none]
Read given file after global files are read.
• --defaults-file
Command-Line Format
--defaults-file=path
Type
String
Default Value
[none]
Read default options from given file only.
• --defaults-group-suffix
Command-Line Format
--defaults-group-suffix=string
Type
String
Default Value
[none]
Also read groups with concat(group, suffix).
• --drop-source
Command-Line Format
--drop-source
Drop source table after all rows have been moved.
• --error-insert
Command-Line Format
--error-insert
Insert random temporary errors (testing option).
• --exclude-missing-columns
Command-Line Format
--exclude-missing-columns
Ignore extra columns in source or target table.
• --help
Command-Line Format
--help

Display help text and exit.
• --login-path
Command-Line Format
--login-path=path
Type
String
Default Value
[none]
Read given path from login file.
• --lossy-conversions, -l
Command-Line Format
--lossy-conversions
Allow attribute data to be truncated when converted to a smaller type.
• --ndb-connectstring
Command-Line Format
--ndb-connectstring=connection_string
Type
String
Default Value
[none]
Set connect string for connecting to ndb_mgmd. Syntax: "[nodeid=id;][host=]hostname[:port]". Overrides
entries in NDB_CONNECTSTRING and my.cnf.
• --ndb-mgmd-host
Command-Line Format
--ndb-mgmd-host=connection_string
Type
String
Default Value
[none]
Same as --ndb-connectstring.
• --ndb-nodeid
Command-Line Format
--ndb-nodeid=#
Type
Integer
Default Value
[none]
Set node ID for this node, overriding any ID set by --ndb-connectstring.
• --ndb-optimized-node-selection
Command-Line Format
--ndb-optimized-node-selection
Enable optimizations for selection of nodes for transactions. Enabled by default; use --skip-ndb-
optimized-node-selection to disable.
• --no-defaults
Command-Line Format
--no-defaults

Do not read default options from any option file other than login file.
• --print-defaults
Command-Line Format
--print-defaults
Print program argument list and exit.
• --promote-attributes, -A
Command-Line Format
--promote-attributes
Allow attribute data to be converted to a larger type.
• --staging-tries=x[,y[,z]]
Command-Line Format
--staging-tries=x[,y[,z]]
Type
String
Default Value
0,1000,60000
Specify tries on temporary errors. Format is x[,y[,z]] where x=max tries (0=no limit), y=min delay (ms),
z=max delay (ms).
• --usage
Command-Line Format
--usage
Display help text and exit; same as --help.
• --verbose
Command-Line Format
--verbose
Enable verbose messages.
• --version
Command-Line Format
--version
Display version information and exit.

### 18.5.16 ndb_print_backup_file — Print NDB Backup File Contents

ndb_print_backup_file obtains diagnostic information from a cluster backup file.
Usage
ndb_print_backup_file file_name
file_name is the name of a cluster backup file. This can be any of the files (.Data, .ctl, or .log file)
f
d i
l
t
b
k
di
t
Th
fil
f
d i
th
d t
d ' b
k
di
t
d
th

Like ndb_print_schema_file and ndb_print_sys_file (and unlike most of the other NDB utilities
that are intended to be run on a management server host or to connect to a management server)
ndb_print_backup_file must be run on a cluster data node, since it accesses the data node file
system directly. Because it does not make use of the management server, this utility can be used when the
management server is not running, and even when the cluster has been completely shut down.
Additional Options
None.

### 18.5.17 ndb_print_file — Print NDB Disk Data File Contents

ndb_print_file obtains information from an NDB Cluster Disk Data file.
Usage
ndb_print_file [-v] [-q] file_name+
file_name is the name of an NDB Cluster Disk Data file. Multiple filenames are accepted, separated by
spaces.
Like ndb_print_schema_file and ndb_print_sys_file (and unlike most of the other NDB utilities
that are intended to be run on a management server host or to connect to a management server)
ndb_print_file must be run on an NDB Cluster data node, since it accesses the data node file system
directly. Because it does not make use of the management server, this utility can be used when the
management server is not running, and even when the cluster has been completely shut down.
Additional Options
ndb_print_file supports the following options:
• -v: Make output verbose.
• -q: Suppress output (quiet mode).
• --help, -h, -?: Print help message.
This option did not work correctly prior to NDB 7.3.7. (Bug #17069285)
For more information, see Section 18.6.11, “NDB Cluster Disk Data Tables”.

### 18.5.18 ndb_print_frag_file — Print NDB Fragment List File Contents

ndb_print_frag_file obtains information from a cluster fragment list file. It is intended for use in
helping to diagnose issues with data node restarts.
Usage
ndb_print_frag_file file_name
file_name is the name of a cluster fragment list file, which matches the pattern SX.FragList, where X
is a digit in the range 2-9 inclusive, and are found in the data node file system of the data node having the
node ID nodeid, in directories named ndb_nodeid_fs/DN/DBDIH/, where N is 1 or 2. Each fragment
file contains records of the fragments belonging to each NDB table. For more information about cluster
fragment files, see NDB Cluster Data Node File System Directory.

Like ndb_print_backup_file, ndb_print_sys_file, and ndb_print_schema_file (and unlike
most of the other NDB utilities that are intended to be run on a management server host or to connect to a
management server), ndb_print_frag_file must be run on a cluster data node, since it accesses the
data node file system directly. Because it does not make use of the management server, this utility can be
used when the management server is not running, and even when the cluster has been completely shut
down.
Additional Options
None.
Sample Output
$> ndb_print_frag_file /usr/local/mysqld/data/ndb_3_fs/D1/DBDIH/S2.FragList
Filename: /usr/local/mysqld/data/ndb_3_fs/D1/DBDIH/S2.FragList with size 8192
noOfPages = 1 noOfWords = 182
Table Data
----------
Num Frags: 2 NoOfReplicas: 2 hashpointer: 4294967040
kvalue: 6 mask: 0x00000000 method: HashMap
Storage is on Logged and checkpointed, survives SR
------ Fragment with FragId: 0 --------
Preferred Primary: 2 numStoredReplicas: 2 numOldStoredReplicas: 0 distKey: 0 LogPartId: 0
-------Stored Replica----------
Replica node is: 2 initialGci: 2 numCrashedReplicas = 0 nextLcpNo = 1
LcpNo[0]: maxGciCompleted: 1 maxGciStarted: 2 lcpId: 1 lcpStatus: valid
LcpNo[1]: maxGciCompleted: 0 maxGciStarted: 0 lcpId: 0 lcpStatus: invalid
-------Stored Replica----------
Replica node is: 3 initialGci: 2 numCrashedReplicas = 0 nextLcpNo = 1
LcpNo[0]: maxGciCompleted: 1 maxGciStarted: 2 lcpId: 1 lcpStatus: valid
LcpNo[1]: maxGciCompleted: 0 maxGciStarted: 0 lcpId: 0 lcpStatus: invalid
------ Fragment with FragId: 1 --------
Preferred Primary: 3 numStoredReplicas: 2 numOldStoredReplicas: 0 distKey: 0 LogPartId: 1
-------Stored Replica----------
Replica node is: 3 initialGci: 2 numCrashedReplicas = 0 nextLcpNo = 1
LcpNo[0]: maxGciCompleted: 1 maxGciStarted: 2 lcpId: 1 lcpStatus: valid
LcpNo[1]: maxGciCompleted: 0 maxGciStarted: 0 lcpId: 0 lcpStatus: invalid
-------Stored Replica----------
Replica node is: 2 initialGci: 2 numCrashedReplicas = 0 nextLcpNo = 1
LcpNo[0]: maxGciCompleted: 1 maxGciStarted: 2 lcpId: 1 lcpStatus: valid
LcpNo[1]: maxGciCompleted: 0 maxGciStarted: 0 lcpId: 0 lcpStatus: invalid
This program was added in MySQL NDB Cluster 7.4.3. (Bug #74594, Bug #19898269)

### 18.5.19 ndb_print_schema_file — Print NDB Schema File Contents

ndb_print_schema_file obtains diagnostic information from a cluster schema file.
Usage
ndb_print_schema_file file_name
file_name is the name of a cluster schema file. For more information about cluster schema files, see
NDB Cluster Data Node File System Directory.
Like ndb_print_backup_file and ndb_print_sys_file (and unlike most of the other NDB utilities
that are intended to be run on a management server host or to connect to a management server)
ndb_print_schema_file must be run on a cluster data node, since it accesses the data node file
system directly. Because it does not make use of the management server, this utility can be used when the
management server is not running, and even when the cluster has been completely shut down.

Additional Options
None.

### 18.5.20 ndb_print_sys_file — Print NDB System File Contents

ndb_print_sys_file obtains diagnostic information from an NDB Cluster system file.
Usage
ndb_print_sys_file file_name
file_name is the name of a cluster system file (sysfile). Cluster system files are located in a data node's
data directory (DataDir); the path under this directory to system files matches the pattern ndb_#_fs/D#/
DBDIH/P#.sysfile. In each case, the # represents a number (not necessarily the same number). For
more information, see NDB Cluster Data Node File System Directory.
Like ndb_print_backup_file and ndb_print_schema_file (and unlike most of the other NDB
utilities that are intended to be run on a management server host or to connect to a management server)
ndb_print_backup_file must be run on a cluster data node, since it accesses the data node file
system directly. Because it does not make use of the management server, this utility can be used when the
management server is not running, and even when the cluster has been completely shut down.
Additional Options
None.

### 18.5.21 ndb_redo_log_reader — Check and Print Content of Cluster Redo Log

Reads a redo log file, checking it for errors, printing its contents in a human-readable format, or both.
ndb_redo_log_reader is intended for use primarily by NDB Cluster developers and Support personnel
in debugging and diagnosing problems.
This utility remains under development, and its syntax and behavior are subject to change in future NDB
Cluster releases.
The C++ source files for ndb_redo_log_reader can be found in the directory /storage/ndb/src/
kernel/blocks/dblqh/redoLogReader.
Options that can be used with ndb_redo_log_reader are shown in the following table. Additional
descriptions follow the table.
Table 18.30 Command-line options used with the program ndb_redo_log_reader
Format
Description
Added, Deprecated, or
Removed
-dump
Print dump info
(Supported in all NDB releases
based on MySQL 5.6)
-filedescriptors
Print file descriptors only
(Supported in all NDB releases
based on MySQL 5.6)
--help
Print usage information (has no
short form)
ADDED: NDB 7.3.4
-lap
Provide lap info, with max GCI
started and completed
(Supported in all NDB releases
based on MySQL 5.6)

Format
Description
Added, Deprecated, or
Removed
-mbyte #
Starting megabyte
(Supported in all NDB releases
based on MySQL 5.6)
-mbyteheaders
Show only first page header of
each megabyte in file
(Supported in all NDB releases
based on MySQL 5.6)
-nocheck
Do not check records for errors
(Supported in all NDB releases
based on MySQL 5.6)
-noprint
Do not print records
(Supported in all NDB releases
based on MySQL 5.6)
-page #
Start with this page
(Supported in all NDB releases
based on MySQL 5.6)
-pageheaders
Show page headers only
(Supported in all NDB releases
based on MySQL 5.6)
-pageindex #
Start with this page index
(Supported in all NDB releases
based on MySQL 5.6)
-twiddle
Bit-shifted dump
(Supported in all NDB releases
based on MySQL 5.6)
Usage
ndb_redo_log_reader file_name [options]
file_name is the name of a cluster redo log file. redo log files are located in the numbered directories
under the data node's data directory (DataDir); the path under this directory to the redo log files matches
the pattern ndb_nodeid_fs/D#/DBLQH/S#.FragLog. nodeid is the data node's node ID. The two
instances of # each represent a number (not necessarily the same number); the number following D
is in the range 8-39 inclusive; the range of the number following S varies according to the value of the
NoOfFragmentLogFiles configuration parameter, whose default value is 16; thus, the default range
of the number in the file name is 0-15 inclusive. For more information, see NDB Cluster Data Node File
System Directory.
The name of the file to be read may be followed by one or more of the options listed here:
• -dump
Command-Line Format
-dump
Print dump info.
•
Command-Line Format
-filedescriptors
-filedescriptors: Print file descriptors only.
•
Command-Line Format
--help
Introduced
5.6.15-ndb-7.3.4
--help: Print usage information.
Added in NDB 7.3.4. (Bug #11749591, Bug #36805)
• -lap

Command-Line Format
-lap
Provide lap info, with max GCI started and completed.
•
Command-Line Format
-mbyte #
Type
Numeric
Default Value
0
Minimum Value
0
Maximum Value
15
-mbyte #: Starting megabyte.
# is an integer in the range 0 to 15, inclusive.
•
Command-Line Format
-mbyteheaders
-mbyteheaders: Show only the first page header of every megabyte in the file.
•
Command-Line Format
-noprint
-noprint: Do not print the contents of the log file.
•
Command-Line Format
-nocheck
-nocheck: Do not check the log file for errors.
•
Command-Line Format
-page #
Type
Integer
Default Value
0
Minimum Value
0
Maximum Value
31
-page #: Start at this page.
# is an integer in the range 0 to 31, inclusive.
•
Command-Line Format
-pageheaders
-pageheaders: Show page headers only.
•
Command-Line Format
-pageindex #
Type
Integer
Default Value
12
Minimum Value
12
Maximum Value
8191
-pageindex #: Start at this page index.
# is an integer between 12 and 8191, inclusive.

• -twiddle
Command-Line Format
-twiddle
Bit-shifted dump.
Like ndb_print_backup_file and ndb_print_schema_file (and unlike most of the NDB utilities
that are intended to be run on a management server host or to connect to a management server)
ndb_redo_log_reader must be run on a cluster data node, since it accesses the data node file system
directly. Because it does not make use of the management server, this utility can be used when the
management server is not running, and even when the cluster has been completely shut down.

### 18.5.22 ndb_restore — Restore an NDB Cluster Backup

The NDB Cluster restoration program is implemented as a separate command-line utility ndb_restore,
which can normally be found in the MySQL bin directory. This program reads the files created as a result
of the backup and inserts the stored information into the database.
Note
Beginning with NDB 7.3.25 and 7.4.24, this program no longer prints
NDBT_ProgramExit: ... when it finishes its run. Applications depending on this
behavior should be modified accordingly when upgrading from earlier releases.
ndb_restore must be executed once for each of the backup files that were created by the START
BACKUP command used to create the backup (see Section 18.6.8.2, “Using The NDB Cluster Management
Client to Create a Backup”). This is equal to the number of data nodes in the cluster at the time that the
backup was created.
Note
Before using ndb_restore, it is recommended that the cluster be running in
single user mode, unless you are restoring multiple data nodes in parallel. See
Section 18.6.6, “NDB Cluster Single User Mode”, for more information.
Options that can be used with ndb_restore are shown in the following table. Additional descriptions
follow the table.
Table 18.31 Command-line options used with the program ndb_restore
Format
Description
Added, Deprecated, or
Removed
--append
Append data to tab-delimited file
(Supported in all NDB releases
based on MySQL 5.6)
--backup-path=path
Path to backup files directory
(Supported in all NDB releases
based on MySQL 5.6)
--backupid=#,
-b #
Restore from backup having this
ID
(Supported in all NDB releases
based on MySQL 5.6)
--character-sets-dir=path
Directory containing character
sets
(Supported in all NDB releases
based on MySQL 5.6)
--
connect=connection_string,
-c connection_string
Alias for --connectstring
(Supported in all NDB releases
based on MySQL 5.6)

Format
Description
Added, Deprecated, or
Removed
--connect-retries=#
Number of times to retry
connection before giving up
ADDED: NDB 7.4.9
--connect-retry-delay=#
Number of seconds to wait
between attempts to contact
management server
ADDED: NDB 7.4.9
--connect-
string=connection_string,
-c connection_string
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--core-file
Write core file on error; used in
debugging
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-extra-
file=path
Read given file after global files
are read
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-file=path
Read default options from given
file only
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-group-
suffix=string
Also read groups with
concat(group, suffix)
(Supported in all NDB releases
based on MySQL 5.6)
--disable-indexes
Causes indexes from backup to
be ignored; may decrease time
needed to restore data
(Supported in all NDB releases
based on MySQL 5.6)
--dont-ignore-systab-0,
-f
Do not ignore system table during
restore; experimental only; not for
production use
(Supported in all NDB releases
based on MySQL 5.6)
--exclude-databases=list
List of one or more databases
to exclude (includes those not
named)
(Supported in all NDB releases
based on MySQL 5.6)
--exclude-intermediate-
sql-tables[=TRUE|FALSE]
Do not restore any intermediate
tables (having names prefixed
with '#sql-') that were left over
from copying ALTER TABLE
operations; specify FALSE to
restore such tables
ADDED: NDB 7.3.6
--exclude-missing-columns
Causes columns from backup
version of table that are missing
from version of table in database
to be ignored
(Supported in all NDB releases
based on MySQL 5.6)
--exclude-missing-tables
Causes tables from backup that
are missing from database to be
ignored
ADDED: NDB 7.3.7
--exclude-tables=list
List of one or more tables to
exclude (includes those in same
database that are not named);
each table reference must include
database name
(Supported in all NDB releases
based on MySQL 5.6)
--fields-enclosed-by=char
Fields are enclosed by this
character
(Supported in all NDB releases
based on MySQL 5.6)

Format
Description
Added, Deprecated, or
Removed
--fields-optionally-
enclosed-by
Fields are optionally enclosed by
this character
(Supported in all NDB releases
based on MySQL 5.6)
--fields-terminated-
by=char
Fields are terminated by this
character
(Supported in all NDB releases
based on MySQL 5.6)
--help,
-?
Display help text and exit
(Supported in all NDB releases
based on MySQL 5.6)
--hex
Print binary types in hexadecimal
format
(Supported in all NDB releases
based on MySQL 5.6)
--include-databases=list
List of one or more databases
to restore (excludes those not
named)
(Supported in all NDB releases
based on MySQL 5.6)
--include-tables=list
List of one or more tables to
restore (excludes those in same
database that are not named);
each table reference must include
database name
(Supported in all NDB releases
based on MySQL 5.6)
--lines-terminated-
by=char
Lines are terminated by this
character
(Supported in all NDB releases
based on MySQL 5.6)
--login-path=path
Read given path from login file
(Supported in all NDB releases
based on MySQL 5.6)
--lossy-conversions,
-L
Allow lossy conversions of
column values (type demotions or
changes in sign) when restoring
data from backup
(Supported in all NDB releases
based on MySQL 5.6)
--no-binlog
If mysqld is connected and using
binary logging, do not log restored
data
(Supported in all NDB releases
based on MySQL 5.6)
--no-defaults
Do not read default options from
any option file other than login file
(Supported in all NDB releases
based on MySQL 5.6)
--no-restore-disk-objects,
-d
Do not restore objects relating to
Disk Data
(Supported in all NDB releases
based on MySQL 5.6)
--no-upgrade,
-u
Do not upgrade array type for
varsize attributes which do not
already resize VAR data, and do
not change column attributes
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-
connectstring=connection_string,
-c connection_string
Set connect string for
connecting to ndb_mgmd.
Syntax: "[nodeid=id;]
[host=]hostname[:port]".
Overrides entries in
NDB_CONNECTSTRING and
my.cnf
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-mgmd-
host=connection_string,
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)

Format
Description
Added, Deprecated, or
Removed
-c connection_string
--ndb-nodegroup-map=map,
-z
Specify node group map; unused,
unsupported
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-nodeid=#
Set node ID for this node,
overriding any ID set by --ndb-
connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-optimized-node-
selection
Enable optimizations for selection
of nodes for transactions. Enabled
by default; use --skip-ndb-
optimized-node-selection to
disable
(Supported in all NDB releases
based on MySQL 5.6)
--nodeid=#,
-n #
ID of node where backup was
taken
(Supported in all NDB releases
based on MySQL 5.6)
--parallelism=#,
-p #
Number of parallel transactions to
use while restoring data
(Supported in all NDB releases
based on MySQL 5.6)
--preserve-trailing-
spaces,
-P
Allow preservation of trailing
spaces (including padding) when
promoting fixed-width string types
to variable-width types
(Supported in all NDB releases
based on MySQL 5.6)
--print
Print metadata, data, and log to
stdout (equivalent to --print-meta
--print-data --print-log)
(Supported in all NDB releases
based on MySQL 5.6)
--print-data
Print data to stdout
(Supported in all NDB releases
based on MySQL 5.6)
--print-defaults
Print program argument list and
exit
(Supported in all NDB releases
based on MySQL 5.6)
--print-log
Print log to stdout
(Supported in all NDB releases
based on MySQL 5.6)
--print-meta
Print metadata to stdout
(Supported in all NDB releases
based on MySQL 5.6)
--progress-frequency=#
Print status of restore each given
number of seconds
(Supported in all NDB releases
based on MySQL 5.6)
--promote-attributes,
-A
Allow attributes to be promoted
when restoring data from backup
(Supported in all NDB releases
based on MySQL 5.6)
--rebuild-indexes
Causes multithreaded rebuilding
of ordered indexes found in
backup; number of threads
used is determined by setting
BuildIndexThreads
(Supported in all NDB releases
based on MySQL 5.6)
--restore-data,
-r
Restore table data and logs into
NDB Cluster using NDB API
(Supported in all NDB releases
based on MySQL 5.6)

Format
Description
Added, Deprecated, or
Removed
--restore-epoch,
-e
Restore epoch info into
status table; useful on replica
cluster for starting replication;
updates or inserts row in
mysql.ndb_apply_status with ID 0
(Supported in all NDB releases
based on MySQL 5.6)
--restore-meta,
-m
Restore metadata to NDB Cluster
using NDB API
(Supported in all NDB releases
based on MySQL 5.6)
--restore-privilege-
tables
Restore MySQL privilege tables
that were previously moved to
NDB
(Supported in all NDB releases
based on MySQL 5.6)
--rewrite-database=string
Restore to differently named
database; format is olddb,newdb
(Supported in all NDB releases
based on MySQL 5.6)
--skip-broken-objects
Ignore missing blob tables in
backup file
(Supported in all NDB releases
based on MySQL 5.6)
--skip-table-check,
-s
Skip table structure check during
restore
(Supported in all NDB releases
based on MySQL 5.6)
--skip-unknown-objects
Causes schema objects not
recognized by ndb_restore to be
ignored when restoring backup
made from newer NDB version to
older version
(Supported in all NDB releases
based on MySQL 5.6)
--tab=path,
-T path
Creates a tab-separated .txt file
for each table in path provided
(Supported in all NDB releases
based on MySQL 5.6)
--usage,
-?
Display help text and exit; same
as --help
(Supported in all NDB releases
based on MySQL 5.6)
--verbose=#
Level of verbosity in output
(Supported in all NDB releases
based on MySQL 5.6)
--version,
-V
Display version information and
exit
(Supported in all NDB releases
based on MySQL 5.6)
• --append
Command-Line Format
--append
When used with the --tab and --print-data options, this causes the data to be appended to any
existing files having the same names.
• --backup-path=dir_name
Command-Line Format
--backup-path=path
Type
Directory name

Default Value
./
The path to the backup directory is required; this is supplied to ndb_restore using the --backup-
path option, and must include the subdirectory corresponding to the ID backup of the backup to be
restored. For example, if the data node's DataDir is /var/lib/mysql-cluster, then the backup
directory is /var/lib/mysql-cluster/BACKUP, and the backup files for the backup with the ID 3 can
be found in /var/lib/mysql-cluster/BACKUP/BACKUP-3. The path may be absolute or relative
to the directory in which the ndb_restore executable is located, and may be optionally prefixed with
backup-path=.
It is possible to restore a backup to a database with a different configuration than it was created from.
For example, suppose that a backup with backup ID 12, created in a cluster with two storage nodes
having the node IDs 2 and 3, is to be restored to a cluster with four nodes. Then ndb_restore
must be run twice—once for each storage node in the cluster where the backup was taken. However,
ndb_restore cannot always restore backups made from a cluster running one version of MySQL to
a cluster running a different MySQL version. See Section 18.3.7, “Upgrading and Downgrading NDB
Cluster”, for more information.
Important
It is not possible to restore a backup made from a newer version of NDB Cluster
using an older version of ndb_restore. You can restore a backup made from
a newer version of MySQL to an older cluster, but you must use a copy of
ndb_restore from the newer NDB Cluster version to do so.
For example, to restore a cluster backup taken from a cluster running NDB
Cluster 7.4.39 to a cluster running NDB Cluster 7.3.33, you must use the
ndb_restore that comes with the NDB Cluster 7.4.39 distribution.
For more rapid restoration, the data may be restored in parallel, provided that there is a sufficient
number of cluster connections available. That is, when restoring to multiple nodes in parallel, you must
have an [api] or [mysqld] section in the cluster config.ini file available for each concurrent
ndb_restore process. However, the data files must always be applied before the logs.
• --backupid=#, -b
Command-Line Format
--backupid=#
Type
Numeric
Default Value
none
This option is used to specify the ID or sequence number of the backup, and is the same number
shown by the management client in the Backup backup_id completed message displayed upon
completion of a backup. (See Section 18.6.8.2, “Using The NDB Cluster Management Client to Create a
Backup”.)
Important
When restoring cluster backups, you must be sure to restore all data nodes from
backups having the same backup ID. Using files from different backups at best
results in restoring the cluster to an inconsistent state, and may fail altogether.

• --character-sets-dir
Command-Line Format
--character-sets-dir=path
Directory containing character sets.
• --connect, -c
Command-Line Format
--connect=connection_string
Type
String
Default Value
localhost:1186
Alias for --ndb-connectstring.
• --connect-retries
Command-Line Format
--connect-retries=#
Introduced
5.6.28-ndb-7.4.9
Type
Integer
Default Value
12
Minimum Value
0
Maximum Value
12
Number of times to retry connection before giving up.
• --connect-retry-delay
Command-Line Format
--connect-retry-delay=#
Introduced
5.6.28-ndb-7.4.9
Type
Integer
Default Value
5
Minimum Value
0
Maximum Value
5
Number of seconds to wait between attempts to contact management server.
• --connect-string
Command-Line Format
--connect-string=connection_string
Type
String
Default Value
[none]
Same as --ndb-connectstring.
• --core-file

• --defaults-extra-file
Command-Line Format
--defaults-extra-file=path
Type
String
Default Value
[none]
Read given file after global files are read.
• --defaults-file
Command-Line Format
--defaults-file=path
Type
String
Default Value
[none]
Read default options from given file only.
• --defaults-group-suffix
Command-Line Format
--defaults-group-suffix=string
Type
String
Default Value
[none]
Also read groups with concat(group, suffix).
• --disable-indexes
Command-Line Format
--disable-indexes
Disable restoration of indexes during restoration of the data from a native NDB backup. Afterwards, you
can restore indexes for all tables at once with multithreaded building of indexes using --rebuild-
indexes, which should be faster than rebuilding indexes concurrently for very large tables.
In NDB 7.4.34 and later, this option also drops any foreign keys specified in the backup.
• --dont-ignore-systab-0, -f
Command-Line Format
--dont-ignore-systab-0
Normally, when restoring table data and metadata, ndb_restore ignores the copy of the NDB system
table that is present in the backup. --dont-ignore-systab-0 causes the system table to be
restored. This option is intended for experimental and development use only, and is not recommended in
a production environment.
• --exclude-databases=db-list
Command-Line Format
--exclude-databases=list
Type
String

Default Value
Comma-delimited list of one or more databases which should not be restored.
This option is often used in combination with --exclude-tables; see that option's description for
further information and examples.
• --exclude-intermediate-sql-tables[=TRUE|FALSE]
Command-Line Format
--exclude-intermediate-sql-
tables[=TRUE|FALSE]
Introduced
5.6.17-ndb-7.3.6
Type
Boolean
Default Value
TRUE
When performing copying ALTER TABLE operations, mysqld creates intermediate tables (whose
names are prefixed with #sql-). When TRUE, the --exclude-intermediate-sql-tables option
keeps ndb_restore from restoring such tables that may have been left over from these operations.
This option is TRUE by default.
This option was introduced in NDB 7.3.6. (Bug #17882305)
• --exclude-missing-columns
Command-Line Format
--exclude-missing-columns
It is possible to restore only selected table columns using this option, which causes ndb_restore to
ignore any columns missing from tables being restored as compared to the versions of those tables
found in the backup. This option applies to all tables being restored. If you wish to apply this option only
to selected tables or databases, you can use it in combination with one or more of the --include-* or
--exclude-* options described elsewhere in this section to do so, then restore data to the remaining
tables using a complementary set of these options.
• --exclude-missing-tables
Command-Line Format
--exclude-missing-tables
Introduced
5.6.21-ndb-7.3.7
It is possible to restore only selected tables using this option, which causes ndb_restore to ignore any
tables from the backup that are not found in the target database.
This option was introduced in NDB 7.3.7.
• --exclude-tables=table-list
Command-Line Format
--exclude-tables=list
Type
String

Default Value
List of one or more tables to exclude; each table reference must include the database name. Often used
together with --exclude-databases.
When --exclude-databases or --exclude-tables is used, only those databases or tables named
by the option are excluded; all other databases and tables are restored by ndb_restore.
This table shows several invocations of ndb_restore usng --exclude-* options (other options
possibly required have been omitted for clarity), and the effects these options have on restoring from an
NDB Cluster backup:
Table 18.32 Several invocations of ndb_restore using --exclude-* options, and the effects these
options have on restoring from an NDB Cluster backup.
Option
Result
--exclude-databases=db1
All tables in all databases except db1 are restored;
no tables in db1 are restored
--exclude-databases=db1,db2 (or --
exclude-databases=db1 --exclude-
databases=db2)
All tables in all databases except db1 and db2 are
restored; no tables in db1 or db2 are restored
--exclude-tables=db1.t1
All tables except t1 in database db1 are restored;
all other tables in db1 are restored; all tables in all
other databases are restored
--exclude-tables=db1.t2,db2.t1 (or
--exclude-tables=db1.t2 --exclude-
tables=db2.t1)
All tables in database db1 except for t2 and
all tables in database db2 except for table t1
are restored; no other tables in db1 or db2 are

Option
Result
restored; all tables in all other databases are
restored
You can use these two options together. For example, the following causes all tables in all databases
except for databases db1 and db2, and tables t1 and t2 in database db3, to be restored:
$> ndb_restore [...] --exclude-databases=db1,db2 --exclude-tables=db3.t1,db3.t2
(Again, we have omitted other possibly necessary options in the interest of clarity and brevity from the
example just shown.)
You can use --include-* and --exclude-* options together, subject to the following rules:
• The actions of all --include-* and --exclude-* options are cumulative.
• All --include-* and --exclude-* options are evaluated in the order passed to ndb_restore, from
right to left.
• In the event of conflicting options, the first (rightmost) option takes precedence. In other words, the first
option (going from right to left) that matches against a given database or table “wins”.
For example, the following set of options causes ndb_restore to restore all tables from database db1
except db1.t1, while restoring no other tables from any other databases:
--include-databases=db1 --exclude-tables=db1.t1
However, reversing the order of the options just given simply causes all tables from database db1 to
be restored (including db1.t1, but no tables from any other database), because the --include-
databases option, being farthest to the right, is the first match against database db1 and thus takes
precedence over any other option that matches db1 or any tables in db1:
--exclude-tables=db1.t1 --include-databases=db1
• --fields-enclosed-by=char
Command-Line Format
--fields-enclosed-by=char
Type
String
Default Value
Each column value is enclosed by the string passed to this option (regardless of data type; see the
description of --fields-optionally-enclosed-by).
• --fields-optionally-enclosed-by
Command-Line Format
--fields-optionally-enclosed-by
Type
String
Default Value
The string passed to this option is used to enclose column values containing character data (such as
CHAR, VARCHAR, BINARY, TEXT, or ENUM).
• --fields-terminated-by=char
Command-Line Format
--fields-terminated-by=char

Type
String
Default Value
\t (tab)
The string passed to this option is used to separate column values. The default value is a tab character
(\t).
• --help
Command-Line Format
--help
Display help text and exit.
• --hex
Command-Line Format
--hex
If this option is used, all binary values are output in hexadecimal format.
• --include-databases=db-list
Command-Line Format
--include-databases=list
Type
String
Default Value
Comma-delimited list of one or more databases to restore. Often used together with --include-
tables; see the description of that option for further information and examples.
• --include-tables=table-list
Command-Line Format
--include-tables=list
Type
String
Default Value
Comma-delimited list of tables to restore; each table reference must include the database name.
When --include-databases or --include-tables is used, only those databases or tables named
by the option are restored; all other databases and tables are excluded by ndb_restore, and are not
restored.
The following table shows several invocations of ndb_restore using --include-* options (other
options possibly required have been omitted for clarity), and the effects these have on restoring from an
NDB Cluster backup:
Table 18.33 Several invocations of ndb_restore using --include-* options, and their effects on
restoring from an NDB Cluster backup.
Option
Result
--include-databases=db1
Only tables in database db1 are restored; all tables
i
ll
th
d t b
i
d

Option
Result
--include-tables=db1.t1
Only table t1 in database db1 is restored; no other
tables in db1 or in any other database are restored
--include-tables=db1.t2,db2.t1 (or
--include-tables=db1.t2 --include-
tables=db2.t1)
Only the table t2 in database db1 and the table
t1 in database db2 are restored; no other tables in
db1, db2, or any other database are restored
You can also use these two options together. For example, the following causes all tables in databases
db1 and db2, together with the tables t1 and t2 in database db3, to be restored (and no other
databases or tables):
$> ndb_restore [...] --include-databases=db1,db2 --include-tables=db3.t1,db3.t2
(Again we have omitted other, possibly required, options in the example just shown.)
It also possible to restore only selected databases, or selected tables from a single database, without
any --include-* (or --exclude-*) options, using the syntax shown here:
ndb_restore other_options db_name,[db_name[,...] | tbl_name[,tbl_name][,...]]
In other words, you can specify either of the following to be restored:
• All tables from one or more databases
• One or more tables from a single database
• --lines-terminated-by=char
Command-Line Format
--lines-terminated-by=char
Type
String
Default Value
\n (linebreak)
Specifies the string used to end each line of output. The default is a linefeed character (\n).
• --login-path
Command-Line Format
--login-path=path
Type
String
Default Value
[none]
Read given path from login file.
• --lossy-conversions, -L
Command-Line Format
--lossy-conversions
This option is intended to complement the --promote-attributes option. Using --lossy-
conversions allows lossy conversions of column values (type demotions or changes in sign) when
restoring data from backup. With some exceptions, the rules governing demotion are the same as for
MySQL replication; see Replication of Columns Having Different Data Types, for information about
specific type conversions currently supported by attribute demotion.
ndb_restore reports any truncation of data that it performs during lossy conversions once per attribute
and column.

• --no-binlog
Command-Line Format
--no-binlog
This option prevents any connected SQL nodes from writing data restored by ndb_restore to their
binary logs.
• --no-defaults
Command-Line Format
--no-defaults
Do not read default options from any option file other than login file.
• --no-restore-disk-objects, -d
Command-Line Format
--no-restore-disk-objects
This option stops ndb_restore from restoring any NDB Cluster Disk Data objects, such as tablespaces
and log file groups; see Section 18.6.11, “NDB Cluster Disk Data Tables”, for more information about
these.
• --no-upgrade, -u
Command-Line Format
--no-upgrade
When using ndb_restore to restore a backup, VARCHAR columns created using the old fixed format
are resized and recreated using the variable-width format now employed. This behavior can be
overridden by specifying --no-upgrade.
• --ndb-connectstring
Command-Line Format
--ndb-connectstring=connection_string
Type
String
Default Value
[none]
Set connect string for connecting to ndb_mgmd. Syntax: "[nodeid=id;][host=]hostname[:port]". Overrides
entries in NDB_CONNECTSTRING and my.cnf.
• --ndb-mgmd-host
Command-Line Format
--ndb-mgmd-host=connection_string
Type
String
Default Value
[none]
Same as --ndb-connectstring.
• --ndb-nodegroup-map=map, -z
Command-Line Format
--ndb-nodegroup-map=map
Intended for restoring a backup taken from one node group to a different node group, but never
completely implemented; unsupported.
• --ndb-nodeid

Command-Line Format
--ndb-nodeid=#
Type
Integer
Default Value
[none]
Set node ID for this node, overriding any ID set by --ndb-connectstring.
• --ndb-optimized-node-selection
Command-Line Format
--ndb-optimized-node-selection
Enable optimizations for selection of nodes for transactions. Enabled by default; use --skip-ndb-
optimized-node-selection to disable.
• --nodeid=#, -n
Command-Line Format
--nodeid=#
Type
Numeric
Default Value
none
Specify the node ID of the data node on which the backup was taken.
When restoring to a cluster with different number of data nodes from that where the backup was
taken, this information helps identify the correct set or sets of files to be restored to a given node. (In
such cases, multiple files usually need to be restored to a single data node.) See Section 18.5.22.2,
“Restoring to a different number of data nodes”, for additional information and examples.
• --parallelism=#, -p
Command-Line Format
--parallelism=#
Type
Numeric
Default Value
128
Minimum Value
1
Maximum Value
1024
ndb_restore uses single-row transactions to apply many rows concurrently. This parameter
determines the number of parallel transactions (concurrent rows) that an instance of ndb_restore tries
to use. By default, this is 128; the minimum is 1, and the maximum is 1024.
The work of performing the inserts is parallelized across the threads in the data nodes involved. This
mechanism is employed for restoring bulk data from the .Data file—that is, the fuzzy snapshot of the
data; it is not used for building or rebuilding indexes. The change log is applied serially; index drops and
builds are DDL operations and handled separately. There is no thread-level parallelism on the client side
of the restore.
• --preserve-trailing-spaces, -P
Command-Line Format
--preserve-trailing-spaces

to VARBINARY. Otherwise, any trailing spaces are dropped from such column values when they are
inserted into the new columns.
Note
Although you can promote CHAR columns to VARCHAR and BINARY columns to
VARBINARY, you cannot promote VARCHAR columns to CHAR or VARBINARY
columns to BINARY.
• --print
Command-Line Format
--print
Causes ndb_restore to print all data, metadata, and logs to stdout. Equivalent to using the --
print-data, --print-meta, and --print-log options together.
Note
Use of --print or any of the --print_* options is in effect performing a dry
run. Including one or more of these options causes any output to be redirected
to stdout; in such cases, ndb_restore makes no attempt to restore data or
metadata to an NDB Cluster.
• --print-data
Command-Line Format
--print-data
Cause ndb_restore to direct its output to stdout. Often used together with one or more of --tab, --
fields-enclosed-by, --fields-optionally-enclosed-by, --fields-terminated-by, --
hex, and --append.
TEXT and BLOB column values are always truncated. In NDB 7.3.7 and earlier, such values are
truncated to the first 240 bytes in the output; in NDB 7.3.8 and later, they are truncated to 256 bytes.
(Bug #14571512, Bug #65467) This cannot currently be overridden when using --print-data.
• --print-defaults
Command-Line Format
--print-defaults
Print program argument list and exit.
• --print-log
Command-Line Format
--print-log
Cause ndb_restore to output its log to stdout.
• --print-meta
Command-Line Format
--print-meta
Print all metadata to stdout.
• --progress-frequency=N
Command-Line Format
--progress-frequency=#

Type
Numeric
Default Value
0
Minimum Value
0
Maximum Value
65535
Print a status report each N seconds while the restore is in progress. 0 (the default) causes no status
reports to be printed. The maximum is 65535.
• --promote-attributes, -A
Command-Line Format
--promote-attributes
ndb_restore supports limited attribute promotion in much the same way that it is supported by MySQL
replication; that is, data backed up from a column of a given type can generally be restored to a column
using a “larger, similar” type. For example, data from a CHAR(20) column can be restored to a column
declared as VARCHAR(20), VARCHAR(30), or CHAR(30); data from a MEDIUMINT column can be
restored to a column of type INT or BIGINT. See Replication of Columns Having Different Data Types,
for a table of type conversions currently supported by attribute promotion.
Attribute promotion by ndb_restore must be enabled explicitly, as follows:
1. Prepare the table to which the backup is to be restored. ndb_restore cannot be used to re-create
the table with a different definition from the original; this means that you must either create the table
manually, or alter the columns which you wish to promote using ALTER TABLE after restoring the
table metadata but before restoring the data.
2. Invoke ndb_restore with the --promote-attributes option (short form -A) when restoring the
table data. Attribute promotion does not occur if this option is not used; instead, the restore operation
fails with an error.
Prior to NDB 7.3.3, conversions between character data types and TEXT or BLOB were not handled
correctly (Bug #17325051).
Prior to NDB 7.3.7, demotion of TEXT to TINYTEXT was not handled correctly (Bug #18875137).
When converting between character data types and TEXT or BLOB, only conversions between character
types (CHAR and VARCHAR) and binary types (BINARY and VARBINARY) can be performed at the same
time. For example, you cannot promote an INT column to BIGINT while promoting a VARCHAR column
to TEXT in the same invocation of ndb_restore.
Converting between TEXT columns using different character sets is not supported. Beginning with NDB
7.3.7, it is expressly disallowed (Bug #18875137).
When performing conversions of character or binary types to TEXT or BLOB with ndb_restore, you
may notice that it creates and uses one or more staging tables named table_name$STnode_id.
These tables are not needed afterwards, and are normally deleted by ndb_restore following a
successful restoration.

• --rebuild-indexes
Command-Line Format
--rebuild-indexes
Enable multithreaded rebuilding of the ordered indexes while restoring a native NDB backup. The number
of threads used for building ordered indexes by ndb_restore with this option is controlled by the
BuildIndexThreads data node configuration parameter and the number of LDMs.
It is necessary to use this option only for the first run of ndb_restore; this causes all ordered indexes
to be rebuilt without using --rebuild-indexes again when restoring subsequent nodes. You should
use this option prior to inserting new rows into the database; otherwise, it is possible for a row to be
inserted that later causes a unique constraint violation when trying to rebuild the indexes.
Building of ordered indices is parallelized with the number of LDMs by default. Offline index builds
performed during node and system restarts can be made faster using the BuildIndexThreads data
node configuration parameter; this parameter has no effect on dropping and rebuilding of indexes by
ndb_restore, which is performed online.
Rebuilding of unique indexes uses disk write bandwidth for redo logging and local checkpointing. An
insufficient amount of this bandwith can lead to redo buffer overload or log overload errors. In such
cases you can run ndb_restore --rebuild-indexes again; the process resumes at the point where
the error occurred. You can also do this when you have encountered temporary errors. You can repeat
execution of ndb_restore --rebuild-indexes indefinitely; you may be able to stop such errors by
reducing the value of --parallelism. If the problem is insufficient space, you can increase the size of
the redo log (FragmentLogFileSize node configuration parameter), or you can increase the speed at
which LCPs are performed (MaxDiskWriteSpeed and related parameters), in order to free space more
quickly.
• --restore-data, -r
Command-Line Format
--restore-data
Output NDB table data and logs.
• --restore-epoch, -e
Command-Line Format
--restore-epoch
Add (or restore) epoch information to the cluster replication status table. This is useful for
starting replication on an NDB Cluster replica. When this option is used, the row in the
mysql.ndb_apply_status having 0 in the id column is updated if it already exists; such a row
is inserted if it does not already exist. (See Section 18.7.9, “NDB Cluster Backups With NDB Cluster
Replication”.)
• --restore-meta, -m
Command-Line Format
--restore-meta
This option causes ndb_restore to print NDB table metadata.
The first time you run the ndb_restore restoration program, you also need to restore the metadata.
I
th
d
t
t
th
d t b
t bl
thi
b
d
b
i
it
ith th

restore-meta (-m) option. Restoring the metadata need be done only on a single data node; this is
sufficient to restore it to the entire cluster.
Note
The cluster should have an empty database when starting to restore a backup.
(In other words, you should start the data nodes with --initial prior to
performing the restore.)
• --restore-privilege-tables
Command-Line Format
--restore-privilege-tables
ndb_restore does not by default restore distributed MySQL privilege tables. This option causes
ndb_restore to restore the privilege tables.
This works only if the privilege tables were converted to NDB before the backup was taken. For more
information, see Section 18.6.13, “Distributed Privileges Using Shared Grant Tables”.
• --rewrite-database=olddb,newdb
Command-Line Format
--rewrite-database=string
Type
String
Default Value
none
This option makes it possible to restore to a database having a different name from that used in the
backup. For example, if a backup is made of a database named products, you can restore the data it
contains to a database named inventory, use this option as shown here (omitting any other options
that might be required):
$> ndb_restore --rewrite-database=product,inventory
The option can be employed multiple times in a single invocation of ndb_restore. Thus it is
possible to restore simultaneously from a database named db1 to a database named db2 and from
a database named db3 to one named db4 using --rewrite-database=db1,db2 --rewrite-
database=db3,db4. Other ndb_restore options may be used between multiple occurrences of --
rewrite-database.
In the event of conflicts between multiple --rewrite-database options, the last --rewrite-
database option used, reading from left to right, is the one that takes effect. For example, if --
rewrite-database=db1,db2 --rewrite-database=db1,db3 is used, only --rewrite-
database=db1,db3 is honored, and --rewrite-database=db1,db2 is ignored. It is also possible
to restore from multiple databases to a single database, so that --rewrite-database=db1,db3 --
rewrite-database=db2,db3 restores all tables and data from databases db1 and db2 into database
db3.
Important
When restoring from multiple backup databases into a single target database
using --rewrite-database, no check is made for collisions between table or
other object names, and the order in which rows are restored is not guaranteed.
This means that it is possible in such cases for rows to be overwritten and
updates to be lost

• --skip-broken-objects
Command-Line Format
--skip-broken-objects
This option causes ndb_restore to ignore corrupt tables while reading a native NDB backup, and to
continue restoring any remaining tables (that are not also corrupted). Currently, the --skip-broken-
objects option works only in the case of missing blob parts tables.
• --skip-table-check, -s
Command-Line Format
--skip-table-check
It is possible to restore data without restoring table metadata. By default when doing this, ndb_restore
fails with an error if a mismatch is found between the table data and the table schema; this option
overrides that behavior.
Some of the restrictions on mismatches in column definitions when restoring data using ndb_restore
are relaxed; when one of these types of mismatches is encountered, ndb_restore does not stop with
an error as it did previously, but rather accepts the data and inserts it into the target table while issuing a
warning to the user that this is being done. This behavior occurs whether or not either of the options --
skip-table-check or --promote-attributes is in use. These differences in column definitions
are of the following types:
• Different COLUMN_FORMAT settings (FIXED, DYNAMIC, DEFAULT)
• Different STORAGE settings (MEMORY, DISK)
• Different default values
• Different distribution key settings
• --skip-unknown-objects
Command-Line Format
--skip-unknown-objects
This option causes ndb_restore to ignore any schema objects it does not recognize while reading a
native NDB backup. This can be used for restoring a backup made from a cluster running (for example)
NDB 7.4 to a cluster running NDB Cluster 7.3.
• --tab=dir_name, -T dir_name
Command-Line Format
--tab=path
Type
Directory name
Causes --print-data to create dump files, one per table, each named tbl_name.txt. It requires as
its argument the path to the directory where the files should be saved; use . for the current directory.
• --usage
Command-Line Format
--usage

• --verbose=#
Command-Line Format
--verbose=#
Type
Numeric
Default Value
1
Minimum Value
0
Maximum Value
255
Sets the level for the verbosity of the output. The minimum is 0; the maximum is 255. The default value
is 1.
• --version
Command-Line Format
--version
Display version information and exit.
Typical options for this utility are shown here:
ndb_restore [-c connection_string] -n node_id -b backup_id \
      [-m] -r --backup-path=/path/to/backup/files
Normally, when restoring from an NDB Cluster backup, ndb_restore requires at a minimum the --
nodeid (short form: -n), --backupid (short form: -b), and --backup-path options. In addition, when
ndb_restore is used to restore any tables containing unique indexes, you must include --disable-
indexes or --rebuild-indexes. (Bug #57782, Bug #11764893)
The -c option is used to specify a connection string which tells ndb_restore where to locate the cluster
management server (see Section 18.4.3.3, “NDB Cluster Connection Strings”). If this option is not used,
then ndb_restore attempts to connect to a management server on localhost:1186. This utility acts
as a cluster API node, and so requires a free connection “slot” to connect to the cluster management
server. This means that there must be at least one [api] or [mysqld] section that can be used by it
in the cluster config.ini file. It is a good idea to keep at least one empty [api] or [mysqld] section
in config.ini that is not being used for a MySQL server or other application for this reason (see
Section 18.4.3.7, “Defining SQL and Other API Nodes in an NDB Cluster”).
You can verify that ndb_restore is connected to the cluster by using the SHOW command in the ndb_mgm
management client. You can also accomplish this from a system shell, as shown here:
$> ndb_mgm -e "SHOW"
Note
In NDB 7.3.11 and NDB 7.4.8 only, when ndb_restore is used to restore any
tables containing unique indexes, you must include --disable-indexes or --
rebuild-indexes. (Bug #57782, Bug #11764893) This is not a requirement in
later versions. (Bug #22345748)
Error reporting.
ndb_restore reports both temporary and permanent errors. In the case of temporary errors, it may able
to recover from them, and reports Restore successful, but encountered temporary error,

Important
After using ndb_restore to initialize an NDB Cluster for use in circular replication,
binary logs on the SQL node acting as the replica are not automatically created,
and you must cause them to be created manually. To cause the binary logs to be
created, issue a SHOW TABLES statement on that SQL node before running START
SLAVE. This is a known issue in NDB Cluster.

#### 18.5.22.1 Restoring an NDB Backup to a Different Version of NDB Cluster

The following two sections provide information about restoring a native NDB backup to a different version
of NDB Cluster from the version in which the backup was taken.
In addition, you should consult Section 18.3.7, “Upgrading and Downgrading NDB Cluster”, for other issues
you may encounter when attempting to restore an NDB backup to a cluster running a different version of
the NDB software.
It is also advisable to review What is New in NDB Cluster 8.0, as well as Section 2.11.3, “Changes in
MySQL 5.6”, for other changes between NDB 8.0 and previous versions of NDB Cluster that may be
relevant to your particular circumstances.

##### Restoring an NDB backup to a previous version of NDB Cluster

You may encounter issues when restoring a backup taken from a later version of NDB Cluster to a
previous one, due to the use of features which do not exist in the earlier version. Some of these issues are
listed here:
• Tables created in NDB 8.0 by default use the utf8mb4_ai_ci character set, which is not available
in NDB 7.6 and earlier, and so cannot be read by an ndb_restore binary from one of these earlier
versions. In such cases, it is necessary to alter any tables using utf8mb4_ai_ci so that they use a
character set supported in the older version prior to performing the backup.
• Due to changes in how the MySQL Server and NDB handle table metadata, tables created or
altered using the included MySQL server binary from NDB 8.0.14 or later cannot be restored using
ndb_restore to an earlier version of NDB Cluster. Such tables use .sdi files which are not
understood by older versions of mysqld.
A backup taken in NDB 8.0.14 or later of tables which were created in NDB 8.0.13 or earlier, and which
have not been altered since upgrading to NDB 8.0.14 or later, should be restorable to older versions of
NDB Cluster.
Since it is possible to restore metadata and table data separately, you can in such cases restore the
table schemas from a dump made using mysqldump, or by executing the necessary CREATE TABLE
statements manually, then import only the table data using ndb_restore with the --restore-data
option.
• Encrypted backups created in NDB 8.0.22 and later cannot be restored using ndb_restore from NDB
8.0.21 or earlier.
• The NDB_STORED_USER privilege is not supported prior to NDB 8.0.18.
• NDB Cluster 8.0.18 and later supports up to 144 data nodes, while earlier versions support a maximum
of only 48 data nodes. See Restoring to Fewer Nodes Than the Original, for information with situations in
which this incompatibility causes an issue.

##### Restoring an NDB backup to a later version of NDB Cluster

In general, it should be possible to restore a backup created using the ndb_mgm client START BACKUP
command in an older version of NDB to a newer version, provided that you use the ndb_restore binary
that comes with the newer version. (It may be possible to use the older version of ndb_restore, but this
is not recommended.) Additional potential issues are listed here:
• When restoring the metadata from a backup (--restore-meta option), ndb_restore normally
attempts to reproduce the captured table schema exactly as it was when the backup was taken.
Tables created in versions of NDB prior to 8.0.14 use .frm files for their metadata. These files can be
read by the mysqld in NDB 8.0.14 and later, which can use the information contained therein to create
the .sdi files used by the MySQL data dictionary in later versions.
• When restoring an older backup to a newer version of NDB, it may not be possible to take advantage
of newer features such as hashmap partitioning, greater number of hashmap buckets, read backup,
and different partitioning layouts. For this reason, it may be preferable to restore older schemas using
mysqldump and the mysql client, which allows NDB to make use of the new schema features.
• Tables using the old temporal types which did not support fractional seconds (used prior to MySQL
5.6.4 and NDB 7.3.31) cannot be restored to NDB 8.0 using ndb_restore. You can check such tables
using CHECK TABLE, and then upgrade them to the newer temporal column format, if necessary, using
REPAIR TABLE in the mysql client; this must be done prior to taking the backup. See Preparing Your
Installation for Upgrade, for more information.
You also also restore such tables using a dump created with mysqldump.
• Distributed grant tables created in NDB 7.6 and earlier are not supported in NDB 8.0. Such tables can be
restored to an NDB 8.0 cluster, but they have no effect on access control.

#### 18.5.22.2 Restoring to a different number of data nodes

It is possible to restore from an NDB backup to a cluster having a different number of data nodes than
the original from which the backup was taken. The following two sections discuss, respectively, the cases
where the target cluster has a lesser or greater number of data nodes than the source of the backup.

##### Restoring to Fewer Nodes Than the Original

You can restore to a cluster having fewer data nodes than the original provided that the larger number of
nodes is an even multiple of the smaller number. In the following example, we use a backup taken on a
cluster having four data nodes to a cluster having two data nodes.
1. The management server for the original cluster is on host host10. The original cluster has four data
nodes, with the node IDs and host names shown in the following extract from the management server's
config.ini file:
[ndbd]
NodeId=2
HostName=host2
[ndbd]
NodeId=4
HostName=host4
[ndbd]
NodeId=6
HostName=host6
[ndbd]
NodeId=8
HostName=host8

We assume that each data node was originally started with ndbmtd --ndb-
connectstring=host10 or the equivalent.
2. Perform a backup in the normal manner. See Section 18.6.8.2, “Using The NDB Cluster Management
Client to Create a Backup”, for information about how to do this.
3. The files created by the backup on each data node are listed here, where N is the node ID and B is the
backup ID.
• BACKUP-B-0.N.Data
• BACKUP-B.N.ctl
• BACKUP-B.N.log
These files are found under BackupDataDir/BACKUP/BACKUP-B, on each data node. For the rest of
this example, we assume that the backup ID is 1.
Have all of these files available for later copying to the new data nodes (where they can be accessed
on the data node's local file system by ndb_restore). It is simplest to copy them all to a single
location; we assume that this is what you have done.
4. The management server for the target cluster is on host host20, and the target has two data nodes,
with the node IDs and host names shown, from the management server config.ini file on host20:
[ndbd]
NodeId=3
hostname=host3
[ndbd]
NodeId=5
hostname=host5
Each of the data node processes on host3 and host5 should be started with ndbmtd -c host20 --
initial or the equivalent, so that the new (target) cluster starts with clean data node file systems.

5. Copy two different sets of two backup files to each of the target data nodes. For this example, copy the
backup files from nodes 2 and 4 from the original cluster to node 3 in the target cluster. These files are
listed here:
• BACKUP-1-0.2.Data
• BACKUP-1.2.ctl
• BACKUP-1.2.log
• BACKUP-1-0.4.Data
• BACKUP-1.4.ctl
• BACKUP-1.4.log
Then copy the backup files from nodes 6 and 8 to node 5; these files are shown in the following list:
• BACKUP-1-0.6.Data
• BACKUP-1.6.ctl
• BACKUP-1.6.log
• BACKUP-1-0.8.Data
• BACKUP-1.8.ctl
• BACKUP-1.8.log
For the remainder of this example, we assume that the respective backup files have been saved to the
directory /BACKUP-1 on each of nodes 3 and 5.
6. On each of the two target data nodes, you must restore from both sets of backups. First, restore the
backups from nodes 2 and 4 to node 3 by invoking ndb_restore on host3 as shown here:
$> ndb_restore -c host20 --nodeid=2 --backupid=1 --restore-data --backup-path=/BACKUP-1
$> ndb_restore -c host20 --nodeid=4 --backupid=1 --restore-data --backup-path=/BACKUP-1
Then restore the backups from nodes 6 and 8 to node 5 by invoking ndb_restore on host5, like this:
$> ndb_restore -c host20 --nodeid=6 --backupid=1 --restore-data --backup-path=/BACKUP-1
$> ndb_restore -c host20 --nodeid=8 --backupid=1 --restore-data --backup-path=/BACKUP-1

##### Restoring to More Nodes Than the Original

The node ID specified for a given ndb_restore command is that of the node in the original backup and
not that of the data node to restore it to. When performing a backup using the method described in this
section, ndb_restore connects to the management server and obtains a list of data nodes in the cluster
the backup is being restored to. The restored data is distributed accordingly, so that the number of nodes
in the target cluster does not need to be to be known or calculated when performing the backup.
Note
When changing the total number of LCP threads or LQH threads per node group,
you should recreate the schema from backup created using mysqldump.

1. Create the backup of the data. You can do this by invoking the ndb_mgm client START BACKUP
command from the system shell, like this:
$> ndb_mgm -e "START BACKUP 1"
This assumes that the desired backup ID is 1.
2. Create a backup of the schema (see also below):
$> mysqldump --no-data --routines --events --triggers --databases > myschema.sql
Important
You must not make any schema changes between the first and second steps.
3. Copy the backup directories from above to the new cluster. For example if the backup you want to
restore is has ID 1 and BackupDataDir = /backups/node_nodeid, then the path to the backup on
this node is /backups/node_1/BACKUP/BACKUP-1. Inside this directory there are three files, listed
here:
• BACKUP-1-0.1.Data
• BACKUP-1.1.ctl
• BACKUP-1.1.log
You should copy the entire directory to the new node.
There is no requirement for the backup to be restored from a specific node or nodes.
To restore from the backup just created, perform the following steps:
1. Restore the schema. Import the schema file using the mysql client, as shown here:
$> mysql < myschema.sql
2. Restore the data. The following commands can be run in parallel:
ndb_restore --nodeid=1 --backupid=1 --restore-data --backup-path=/backups/node_1/BACKUP/BACKUP-1 --disa
ndb_restore --nodeid=2 --backupid=1 --restore-data --backup-path=/backups/node_2/BACKUP/BACKUP-1 --disa
ndb_restore --nodeid=3 --backupid=1 --restore-data --backup-path=/backups/node_3/BACKUP/BACKUP-1 --disa
ndb_restore --nodeid=4 --backupid=1 --restore-data --backup-path=/backups/node_4/BACKUP/BACKUP-1 --disa
ndb_restore --nodeid=5 --backupid=1 --restore-data --backup-path=/backups/node_5/BACKUP/BACKUP-1 --disa
ndb_restore --nodeid=6 --backupid=1 --restore-data --backup-path=/backups/node_6/BACKUP/BACKUP-1 --disa
ndb_restore --nodeid=7 --backupid=1 --restore-data --backup-path=/backups/node_7/BACKUP/BACKUP-1 --disa
ndb_restore --nodeid=8 --backupid=1 --restore-data --backup-path=/backups/node_8/BACKUP/BACKUP-1 --disa
Add the --ndb-connectstring option as needed.
If you in 3. for example copied the backups from the “old” nodes having node IDs 1 and 2 to a “new”
node whose node ID is 1, you should perform the two invocations of ndb_restore with --nodeid=1
and --nodeid=2 on the new node that has 1 as its node ID.
3. Rebuild the indexes. These were disabled by the --disable-indexes option used in the commands
just shown. Recreating the indexes avoids errors due to the restore not being consistent at all points.
Rebuilding the indexes can also improve performance in some cases. To rebuild the indexes, execute
the following command once, on a single node:
$>
db
t
d id 1
b
k
id 1
b
k
th /b
k
/
d
1/BACKUP/BACKUP 1
b ild i d

Important
You should be aware that the supported number of partitions in each table depends
on the number of data nodes, node groups, and LDM threads in the cluster. Other
conditions (such as the values of MaxNoOfExecutionThreads, ThreadConfig,
NoOfReplicas, and so on) being the same, a cluster with (for example) two data
nodes supports fewer partitions than a cluster with eight data nodes supports.
This means that using ndb_restore --restore-meta to restore the schema
does not always work since this restores a given table with the same number of
partitions as in the original; it is safer to restore the schema from a backup written
by mysqldump—as in the example shown previously—when restoring to a cluster
having fewer data nodes, LDM threads, or both, than were used in the original
cluster.
The support for fewer partitions when restoring to a smaller cluster also means the
maximum number of rows per table is lower.

### 18.5.23 ndb_select_all — Print Rows from an NDB Table

ndb_select_all prints all rows from an NDB table to stdout.
Usage
ndb_select_all -c connection_string tbl_name -d db_name [> file_name]
Options that can be used with ndb_select_all are shown in the following table. Additional descriptions
follow the table.
Table 18.34 Command-line options used with the program ndb_select_all
Format
Description
Added, Deprecated, or
Removed
--character-sets-dir=path
Directory containing character
sets
(Supported in all NDB releases
based on MySQL 5.6)
--connect-retries=#
Number of times to retry
connection before giving up
ADDED: NDB 7.4.9
--connect-retry-delay=#
Number of seconds to wait
between attempts to contact
management server
ADDED: NDB 7.4.9
--connect-
string=connection_string,
-c connection_string
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--core-file
Write core file on error; used in
debugging
(Supported in all NDB releases
based on MySQL 5.6)
--database=name,
-d name
Name of database in which table
is found
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-extra-
file=path
Read given file after global files
are read
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-file=path
Read default options from given
file only
(Supported in all NDB releases
based on MySQL 5.6)

Format
Description
Added, Deprecated, or
Removed
--defaults-group-
suffix=string
Also read groups with
concat(group, suffix)
(Supported in all NDB releases
based on MySQL 5.6)
--delimiter=char,
-D char
Set column delimiter
(Supported in all NDB releases
based on MySQL 5.6)
--descending,
-z
Sort resultset in descending order
(requires --order)
(Supported in all NDB releases
based on MySQL 5.6)
--disk
Print disk references (useful
only for Disk Data tables having
unindexed columns)
(Supported in all NDB releases
based on MySQL 5.6)
--gci
Include GCI in output
(Supported in all NDB releases
based on MySQL 5.6)
--gci64
Include GCI and row epoch in
output
(Supported in all NDB releases
based on MySQL 5.6)
--header[=value],
-h
Print header (set to 0|FALSE to
disable headers in output)
(Supported in all NDB releases
based on MySQL 5.6)
--lock=#,
-l #
Lock type
(Supported in all NDB releases
based on MySQL 5.6)
--login-path=path
Read given path from login file
(Supported in all NDB releases
based on MySQL 5.6)
--help,
-?
Display help text and exit
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-
connectstring=connection_string,
-c connection_string
Set connect string for
connecting to ndb_mgmd.
Syntax: "[nodeid=id;]
[host=]hostname[:port]".
Overrides entries in
NDB_CONNECTSTRING and
my.cnf
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-mgmd-
host=connection_string,
-c connection_string
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-nodeid=#
Set node ID for this node,
overriding any ID set by --ndb-
connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-optimized-node-
selection
Enable optimizations for selection
of nodes for transactions. Enabled
by default; use --skip-ndb-
optimized-node-selection to
disable
(Supported in all NDB releases
based on MySQL 5.6)
--no-defaults
Do not read default options from
any option file other than login file
(Supported in all NDB releases
based on MySQL 5.6)

Format
Description
Added, Deprecated, or
Removed
--nodata
Do not print table column data
(Supported in all NDB releases
based on MySQL 5.6)
--order=index,
-o index
Sort resultset according to index
having this name
(Supported in all NDB releases
based on MySQL 5.6)
--parallelism=#,
-p #
Degree of parallelism
(Supported in all NDB releases
based on MySQL 5.6)
--print-defaults
Print program argument list and
exit
(Supported in all NDB releases
based on MySQL 5.6)
--rowid
Print row ID
(Supported in all NDB releases
based on MySQL 5.6)
--tupscan,
-t
Scan in tup order
(Supported in all NDB releases
based on MySQL 5.6)
--usage,
-?
Display help text and exit; same
as --help
(Supported in all NDB releases
based on MySQL 5.6)
--useHexFormat,
-x
Output numbers in hexadecimal
format
(Supported in all NDB releases
based on MySQL 5.6)
--version,
-V
Display version information and
exit
(Supported in all NDB releases
based on MySQL 5.6)
• --character-sets-dir
Command-Line Format
--character-sets-dir=path
Directory containing character sets.
• --connect-retries
Command-Line Format
--connect-retries=#
Introduced
5.6.28-ndb-7.4.9
Type
Integer
Default Value
12
Minimum Value
0
Maximum Value
12
Number of times to retry connection before giving up.
• --connect-retry-delay
Command-Line Format
--connect-retry-delay=#
Introduced
5.6.28-ndb-7.4.9

Default Value
5
Minimum Value
0
Maximum Value
5
Number of seconds to wait between attempts to contact management server.
• --connect-string
Command-Line Format
--connect-string=connection_string
Type
String
Default Value
[none]
Same as --ndb-connectstring.
• --core-file
Command-Line Format
--core-file
Write core file on error; used in debugging.
• --database=dbname, -d dbname
Name of the database in which the table is found. The default value is TEST_DB.
• --descending, -z
Sorts the output in descending order. This option can be used only in conjunction with the -o (--order)
option.
• --defaults-extra-file
Command-Line Format
--defaults-extra-file=path
Type
String
Default Value
[none]
Read given file after global files are read.
• --defaults-file
Command-Line Format
--defaults-file=path
Type
String
Default Value
[none]
Read default options from given file only.
• --defaults-group-suffix
Command-Line Format
--defaults-group-suffix=string
Type
String
Default Value
[none]
Also read groups with concat(group, suffix).

• --delimiter=character, -D character
Causes the character to be used as a column delimiter. Only table data columns are separated by this
delimiter.
The default delimiter is the tab character.
• --disk
Adds a disk reference column to the output. The column is nonempty only for Disk Data tables having
nonindexed columns.
• --gci
Adds a GCI column to the output showing the global checkpoint at which each row was last updated.
See Section 18.2, “NDB Cluster Overview”, and Section 18.6.3.2, “NDB Cluster Log Events”, for more
information about checkpoints.
• --gci64
Adds a ROW$GCI64 column to the output showing the global checkpoint at which each row was last
updated, as well as the number of the epoch in which this update occurred.
• --help
Command-Line Format
--help
Display help text and exit.
• --lock=lock_type, -l lock_type
Employs a lock when reading the table. Possible values for lock_type are:
• 0: Read lock
• 1: Read lock with hold
• 2: Exclusive read lock
There is no default value for this option.
• --login-path
Command-Line Format
--login-path=path
Type
String
Default Value
[none]
Read given path from login file.
• --header=FALSE
Excludes column headers from the output.
• --nodata
Causes any table data to be omitted.
• --ndb-connectstring

Command-Line Format
--ndb-connectstring=connection_string
Type
String
Default Value
[none]
Set connect string for connecting to ndb_mgmd. Syntax: "[nodeid=id;][host=]hostname[:port]". Overrides
entries in NDB_CONNECTSTRING and my.cnf.
• --ndb-mgmd-host
Command-Line Format
--ndb-mgmd-host=connection_string
Type
String
Default Value
[none]
Same as --ndb-connectstring.
• --ndb-nodeid
Command-Line Format
--ndb-nodeid=#
Type
Integer
Default Value
[none]
Set node ID for this node, overriding any ID set by --ndb-connectstring.
• --ndb-optimized-node-selection
Command-Line Format
--ndb-optimized-node-selection
Enable optimizations for selection of nodes for transactions. Enabled by default; use --skip-ndb-
optimized-node-selection to disable.
• --no-defaults
Command-Line Format
--no-defaults
Do not read default options from any option file other than login file.
• --order=index_name, -o index_name
Orders the output according to the index named index_name.
Note
This is the name of an index, not of a column; the index must have been explicitly
named when created.
• parallelism=#, -p #
Specifies the degree of parallelism.

• --print-defaults
Command-Line Format
--print-defaults
Print program argument list and exit.
• --rowid
Adds a ROWID column providing information about the fragments in which rows are stored.
• --tupscan, -t
Scan the table in the order of the tuples.
• --usage
Command-Line Format
--usage
Display help text and exit; same as --help.
• --useHexFormat -x
Causes all numeric values to be displayed in hexadecimal format. This does not affect the output of
numerals contained in strings or datetime values.
• --version
Command-Line Format
--version
Display version information and exit.
Sample Output
Output from a MySQL SELECT statement:
mysql> SELECT * FROM ctest1.fish;
+----+-----------+
| id | name      |
+----+-----------+
|  3 | shark     |
|  6 | puffer    |
|  2 | tuna      |
|  4 | manta ray |
|  5 | grouper   |
|  1 | guppy     |
+----+-----------+
6 rows in set (0.04 sec)
Output from the equivalent invocation of ndb_select_all:
$> ./ndb_select_all -c localhost fish -d ctest1
id      name
3       [shark]
6       [puffer]
2       [tuna]
4       [manta ray]
5       [grouper]
1       [guppy]
6 rows returned
NDBT_ProgramExit: 0 - OK

All string values are enclosed by square brackets ([...]) in the output of ndb_select_all. Now consider
the table created and populated as shown here:
CREATE TABLE dogs (
    id INT(11) NOT NULL AUTO_INCREMENT,
    name VARCHAR(25) NOT NULL,
    breed VARCHAR(50) NOT NULL,
    PRIMARY KEY pk (id),
    KEY ix (name)
)
TABLESPACE ts STORAGE DISK
ENGINE=NDBCLUSTER;
INSERT INTO dogs VALUES
    ('', 'Lassie', 'collie'),
    ('', 'Scooby-Doo', 'Great Dane'),
    ('', 'Rin-Tin-Tin', 'Alsatian'),
    ('', 'Rosscoe', 'Mutt');
This demonstrates the use of several additional ndb_select_all options:
$> ./ndb_select_all -d ctest1 dogs -o ix -z --gci --disk
GCI     id name          breed        DISK_REF
834461  2  [Scooby-Doo]  [Great Dane] [ m_file_no: 0 m_page: 98 m_page_idx: 0 ]
834878  4  [Rosscoe]     [Mutt]       [ m_file_no: 0 m_page: 98 m_page_idx: 16 ]
834463  3  [Rin-Tin-Tin] [Alsatian]   [ m_file_no: 0 m_page: 34 m_page_idx: 0 ]
835657  1  [Lassie]      [Collie]     [ m_file_no: 0 m_page: 66 m_page_idx: 0 ]
4 rows returned
NDBT_ProgramExit: 0 - OK

### 18.5.24 ndb_select_count — Print Row Counts for NDB Tables

ndb_select_count prints the number of rows in one or more NDB tables. With a single table, the result is
equivalent to that obtained by using the MySQL statement SELECT COUNT(*) FROM tbl_name.
Usage
ndb_select_count [-c connection_string] -ddb_name tbl_name[, tbl_name2[, ...]]
Options that can be used with ndb_select_count are shown in the following table. Additional
descriptions follow the table.
Table 18.35 Command-line options used with the program ndb_select_count
Format
Description
Added, Deprecated, or
Removed
--character-sets-dir=path
Directory containing character
sets
(Supported in all NDB releases
based on MySQL 5.6)
--connect-retries=#
Number of times to retry
connection before giving up
ADDED: NDB 7.4.9
--connect-retry-delay=#
Number of seconds to wait
between attempts to contact
management server
ADDED: NDB 7.4.9
--connect-
string=connection_string,
-c connection_string
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--core-file
Write core file on error; used in
debugging
(Supported in all NDB releases
based on MySQL 5.6)

Format
Description
Added, Deprecated, or
Removed
--database=name,
-d name
Name of database in which table
is found
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-extra-
file=path
Read given file after global files
are read
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-file=path
Read default options from given
file only
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-group-
suffix=string
Also read groups with
concat(group, suffix)
(Supported in all NDB releases
based on MySQL 5.6)
--help,
-?
Display help text and exit
(Supported in all NDB releases
based on MySQL 5.6)
--lock=#,
-l #
Lock type
(Supported in all NDB releases
based on MySQL 5.6)
--login-path=path
Read given path from login file
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-
connectstring=connection_string,
-c connection_string
Set connect string for
connecting to ndb_mgmd.
Syntax: "[nodeid=id;]
[host=]hostname[:port]".
Overrides entries in
NDB_CONNECTSTRING and
my.cnf
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-mgmd-
host=connection_string,
-c connection_string
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-nodeid=#
Set node ID for this node,
overriding any ID set by --ndb-
connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-optimized-node-
selection
Enable optimizations for selection
of nodes for transactions. Enabled
by default; use --skip-ndb-
optimized-node-selection to
disable
(Supported in all NDB releases
based on MySQL 5.6)
--no-defaults
Do not read default options from
any option file other than login file
(Supported in all NDB releases
based on MySQL 5.6)
--parallelism=#,
-p #
Degree of parallelism
(Supported in all NDB releases
based on MySQL 5.6)
--print-defaults
Print program argument list and
exit
(Supported in all NDB releases
based on MySQL 5.6)
--usage,
-?
Display help text and exit; same
as --help
(Supported in all NDB releases
based on MySQL 5.6)

Format
Description
Added, Deprecated, or
Removed
--version,
-V
Display version information and
exit
(Supported in all NDB releases
based on MySQL 5.6)
• --character-sets-dir
Command-Line Format
--character-sets-dir=path
Directory containing character sets.
• --connect-retries
Command-Line Format
--connect-retries=#
Introduced
5.6.28-ndb-7.4.9
Type
Integer
Default Value
12
Minimum Value
0
Maximum Value
12
Number of times to retry connection before giving up.
• --connect-retry-delay
Command-Line Format
--connect-retry-delay=#
Introduced
5.6.28-ndb-7.4.9
Type
Integer
Default Value
5
Minimum Value
0
Maximum Value
5
Number of seconds to wait between attempts to contact management server.
• --connect-string
Command-Line Format
--connect-string=connection_string
Type
String
Default Value
[none]
Same as --ndb-connectstring.
• --core-file
Command-Line Format
--core-file

• --defaults-file
Command-Line Format
--defaults-file=path
Type
String
Default Value
[none]
Read default options from given file only.
• --defaults-extra-file
Command-Line Format
--defaults-extra-file=path
Type
String
Default Value
[none]
Read given file after global files are read.
• --defaults-group-suffix
Command-Line Format
--defaults-group-suffix=string
Type
String
Default Value
[none]
Also read groups with concat(group, suffix).
• --login-path
Command-Line Format
--login-path=path
Type
String
Default Value
[none]
Read given path from login file.
• --help
Command-Line Format
--help
Display help text and exit.
• --ndb-connectstring
Command-Line Format
--ndb-connectstring=connection_string
Type
String
Default Value
[none]
Set connect string for connecting to ndb_mgmd. Syntax: "[nodeid=id;][host=]hostname[:port]". Overrides
entries in NDB_CONNECTSTRING and my.cnf.
• --ndb-mgmd-host
Command-Line Format
--ndb-mgmd-host=connection_string
Type
String

Default Value
[none]
Same as --ndb-connectstring.
• --ndb-optimized-node-selection
Command-Line Format
--ndb-optimized-node-selection
Enable optimizations for selection of nodes for transactions. Enabled by default; use --skip-ndb-
optimized-node-selection to disable.
• --ndb-nodeid
Command-Line Format
--ndb-nodeid=#
Type
Integer
Default Value
[none]
Set node ID for this node, overriding any ID set by --ndb-connectstring.
• --no-defaults
Command-Line Format
--no-defaults
Do not read default options from any option file other than login file.
• --print-defaults
Command-Line Format
--print-defaults
Print program argument list and exit.
• --usage
Command-Line Format
--usage
Display help text and exit; same as --help.
• --version
Command-Line Format
--version
Display version information and exit.
You can obtain row counts from multiple tables in the same database by listing the table names separated
by spaces when invoking this command, as shown under Sample Output.
Sample Output
$> ./ndb_select_count -c localhost -d ctest1 fish dogs
6 records in table fish
4 records in table dogs
NDBT_ProgramExit: 0 - OK

### 18.5.25 ndb_show_tables — Display List of NDB Tables

ndb_show_tables displays a list of all NDB database objects in the cluster. By default, this includes not
only both user-created tables and NDB system tables, but NDB-specific indexes, internal triggers, and NDB
Cluster Disk Data objects as well.
Options that can be used with ndb_show_tables are shown in the following table. Additional descriptions
follow the table.
Table 18.36 Command-line options used with the program ndb_show_tables
Format
Description
Added, Deprecated, or
Removed
--character-sets-dir=path
Directory containing character
sets
(Supported in all NDB releases
based on MySQL 5.6)
--connect-retries=#
Number of times to retry
connection before giving up
ADDED: NDB 7.4.9
--connect-retry-delay=#
Number of seconds to wait
between attempts to contact
management server
ADDED: NDB 7.4.9
--connect-
string=connection_string,
-c connection_string
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--core-file
Write core file on error; used in
debugging
(Supported in all NDB releases
based on MySQL 5.6)
--database=name,
-d name
Specifies database in which table
is found; database name must be
followed by table name
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-extra-
file=path
Read given file after global files
are read
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-file=path
Read default options from given
file only
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-group-
suffix=string
Also read groups with
concat(group, suffix)
(Supported in all NDB releases
based on MySQL 5.6)
--login-path=path
Read given path from login file
(Supported in all NDB releases
based on MySQL 5.6)
--loops=#,
-l #
Number of times to repeat output
(Supported in all NDB releases
based on MySQL 5.6)
--help,
-?
Display help text and exit
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-
connectstring=connection_string,
-c connection_string
Set connect string for
connecting to ndb_mgmd.
Syntax: "[nodeid=id;]
[host=]hostname[:port]".
Overrides entries in
NDB_CONNECTSTRING and
my.cnf
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-mgmd-
host=connection_string,
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)

Format
Description
Added, Deprecated, or
Removed
-c connection_string
--ndb-nodeid=#
Set node ID for this node,
overriding any ID set by --ndb-
connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-optimized-node-
selection
Enable optimizations for selection
of nodes for transactions. Enabled
by default; use --skip-ndb-
optimized-node-selection to
disable
(Supported in all NDB releases
based on MySQL 5.6)
--no-defaults
Do not read default options from
any option file other than login file
(Supported in all NDB releases
based on MySQL 5.6)
--parsable,
-p
Return output suitable for MySQL
LOAD DATA statement
(Supported in all NDB releases
based on MySQL 5.6)
--print-defaults
Print program argument list and
exit
(Supported in all NDB releases
based on MySQL 5.6)
--show-temp-status
Show table temporary flag
(Supported in all NDB releases
based on MySQL 5.6)
--type=#,
-t #
Limit output to objects of this type
(Supported in all NDB releases
based on MySQL 5.6)
--unqualified,
-u
Do not qualify table names
(Supported in all NDB releases
based on MySQL 5.6)
--usage,
-?
Display help text and exit; same
as --help
(Supported in all NDB releases
based on MySQL 5.6)
--version,
-V
Display version information and
exit
(Supported in all NDB releases
based on MySQL 5.6)
Usage
ndb_show_tables [-c connection_string]
• --character-sets-dir
Command-Line Format
--character-sets-dir=path
Directory containing character sets.
• --connect-retries
Command-Line Format
--connect-retries=#
Introduced
5.6.28-ndb-7.4.9
Type
Integer
Default Value
12
Minimum Value
0

Maximum Value
12
Number of times to retry connection before giving up.
• --connect-retry-delay
Command-Line Format
--connect-retry-delay=#
Introduced
5.6.28-ndb-7.4.9
Type
Integer
Default Value
5
Minimum Value
0
Maximum Value
5
Number of seconds to wait between attempts to contact management server.
• --connect-string
Command-Line Format
--connect-string=connection_string
Type
String
Default Value
[none]
Same as --ndb-connectstring.
• --core-file
Command-Line Format
--core-file
Write core file on error; used in debugging.
• --database, -d
Specifies the name of the database in which the desired table is found. If this option is given, the name
of a table must follow the database name.
If this option has not been specified, and no tables are found in the TEST_DB database,
ndb_show_tables issues a warning.
• --defaults-extra-file
Command-Line Format
--defaults-extra-file=path
Type
String
Default Value
[none]
Read given file after global files are read.
• --defaults-file

Default Value
[none]
Read default options from given file only.
• --defaults-group-suffix
Command-Line Format
--defaults-group-suffix=string
Type
String
Default Value
[none]
Also read groups with concat(group, suffix).
• --help
Command-Line Format
--help
Display help text and exit.
• --login-path
Command-Line Format
--login-path=path
Type
String
Default Value
[none]
Read given path from login file.
• --loops, -l
Specifies the number of times the utility should execute. This is 1 when this option is not specified, but if
you do use the option, you must supply an integer argument for it.
• --ndb-connectstring
Command-Line Format
--ndb-connectstring=connection_string
Type
String
Default Value
[none]
Set connect string for connecting to ndb_mgmd. Syntax: "[nodeid=id;][host=]hostname[:port]". Overrides
entries in NDB_CONNECTSTRING and my.cnf.
• --ndb-mgmd-host
Command-Line Format
--ndb-mgmd-host=connection_string
Type
String
Default Value
[none]
Same as --ndb-connectstring.
• --ndb-nodeid
Command-Line Format
--ndb-nodeid=#
Type
Integer

Default Value
[none]
Set node ID for this node, overriding any ID set by --ndb-connectstring.
• --ndb-optimized-node-selection
Command-Line Format
--ndb-optimized-node-selection
Enable optimizations for selection of nodes for transactions. Enabled by default; use --skip-ndb-
optimized-node-selection to disable.
• --no-defaults
Command-Line Format
--no-defaults
Do not read default options from any option file other than login file.
• --parsable, -p
Using this option causes the output to be in a format suitable for use with LOAD DATA.
• --print-defaults
Command-Line Format
--print-defaults
Print program argument list and exit.
• --show-temp-status
If specified, this causes temporary tables to be displayed.
• --type, -t
Can be used to restrict the output to one type of object, specified by an integer type code as shown here:
• 1: System table
• 2: User-created table
• 3: Unique hash index
Any other value causes all NDB database objects to be listed (the default).
• --unqualified, -u
If specified, this causes unqualified object names to be displayed.
• --usage
Command-Line Format
--usage
Display help text and exit; same as --help.

• --version
Command-Line Format
--version
Display version information and exit.
Note
Only user-created NDB Cluster tables may be accessed from MySQL; system
tables such as SYSTAB_0 are not visible to mysqld. However, you can
examine the contents of system tables using NDB API applications such as
ndb_select_all (see Section 18.5.23, “ndb_select_all — Print Rows from an
NDB Table”).
Prior to NDB 7.4.28, this program printed NDBT_ProgramExit - status upon completion of its run, due
to an unnecessary dependency on the NDBT testing library. This dependency is has now been removed,
eliminating the extraneous output.

### 18.5.26 ndb_size.pl — NDBCLUSTER Size Requirement Estimator

This is a Perl script that can be used to estimate the amount of space that would be required by a MySQL
database if it were converted to use the NDBCLUSTER storage engine. Unlike the other utilities discussed
in this section, it does not require access to an NDB Cluster (in fact, there is no reason for it to do so).
However, it does need to access the MySQL server on which the database to be tested resides.
Requirements
• A running MySQL server. The server instance does not have to provide support for NDB Cluster.
• A working installation of Perl.
• The DBI module, which can be obtained from CPAN if it is not already part of your Perl installation.
(Many Linux and other operating system distributions provide their own packages for this library.)
• A MySQL user account having the necessary privileges. If you do not wish to use an existing account,
then creating one using GRANT USAGE ON db_name.*—where db_name is the name of the database
to be examined—is sufficient for this purpose.
ndb_size.pl can also be found in the MySQL sources in storage/ndb/tools.
Options that can be used with ndb_size.pl are shown in the following table. Additional descriptions
follow the table.
Table 18.37 Command-line options used with the program ndb_size.pl
Format
Description
Added, Deprecated, or
Removed
--database=string
Database or databases to
examine; a comma-delimited list;
default is ALL (use all databases
found on server)
(Supported in all NDB releases
based on MySQL 5.6)
--hostname=string
Specify host and optional port in
host[:port] format
(Supported in all NDB releases
based on MySQL 5.6)

Format
Description
Added, Deprecated, or
Removed
--socket=path
Specify socket to connect to
(Supported in all NDB releases
based on MySQL 5.6)
--user=string
Specify MySQL user name
(Supported in all NDB releases
based on MySQL 5.6)
--password=password
Specify MySQL user password
(Supported in all NDB releases
based on MySQL 5.6)
--format=string
Set output format (text or HTML)
(Supported in all NDB releases
based on MySQL 5.6)
--excludetables=list
Skip any tables in comma-
separated list
(Supported in all NDB releases
based on MySQL 5.6)
--excludedbs=list
Skip any databases in comma-
separated list
(Supported in all NDB releases
based on MySQL 5.6)
--savequeries=path
Saves all queries on database into
file specified
(Supported in all NDB releases
based on MySQL 5.6)
--loadqueries=path
Loads all queries from file
specified; does not connect to
database
(Supported in all NDB releases
based on MySQL 5.6)
--real_table_name=string
Designates table to handle unique
index size calculations
(Supported in all NDB releases
based on MySQL 5.6)
Usage
perl ndb_size.pl [--database={db_name|ALL}] [--hostname=host[:port]] [--socket=socket] \
      [--user=user] [--password=password]  \
      [--help|-h] [--format={html|text}] \
      [--loadqueries=file_name] [--savequeries=file_name]
By default, this utility attempts to analyze all databases on the server. You can specify a single database
using the --database option; the default behavior can be made explicit by using ALL for the name
of the database. You can also exclude one or more databases by using the --excludedbs option
with a comma-separated list of the names of the databases to be skipped. Similarly, you can cause
specific tables to be skipped by listing their names, separated by commas, following the optional --
excludetables option. A host name can be specified using --hostname; the default is localhost.
You can specify a port in addition to the host using host:port format for the value of --hostname.
The default port number is 3306. If necessary, you can also specify a socket; the default is /var/lib/
mysql.sock. A MySQL user name and password can be specified the corresponding options shown.
It also possible to control the format of the output using the --format option; this can take either of the
values html or text, with text being the default. An example of the text output is shown here:
$> ndb_size.pl --database=test --socket=/tmp/mysql.sock
ndb_size.pl report for database: 'test' (1 tables)
--------------------------------------------------
Connected to: DBI:mysql:host=localhost;mysql_socket=/tmp/mysql.sock
Including information for versions: 4.1, 5.0, 5.1
test.t1
-------
DataMemory for Columns (* means varsized DataMemory):
         Column Name            Type  Varsized   Key  4.1  5.0   5.1
     HIDDEN_NDB_PKEY          bigint             PRI    8    8     8
                  c2     varchar(50)         Y         52   52    4*

c1         int(11)                    4    4     4
                                                       --   --    --
Fixed Size Columns DM/Row                              64   64    12
   Varsize Columns DM/Row                               0    0     4
DataMemory for Indexes:
   Index Name                 Type        4.1        5.0        5.1
      PRIMARY                BTREE         16         16         16
                                           --         --         --
       Total Index DM/Row                  16         16         16
IndexMemory for Indexes:
               Index Name        4.1        5.0        5.1
                  PRIMARY         33         16         16
                                  --         --         --
           Indexes IM/Row         33         16         16
Summary (for THIS table):
                                 4.1        5.0        5.1
    Fixed Overhead DM/Row         12         12         16
           NULL Bytes/Row          4          4          4
           DataMemory/Row         96         96         48
                    (Includes overhead, bitmap and indexes)
  Varsize Overhead DM/Row          0          0          8
   Varsize NULL Bytes/Row          0          0          4
       Avg Varside DM/Row          0          0         16
                 No. Rows          0          0          0
        Rows/32kb DM Page        340        340        680
Fixedsize DataMemory (KB)          0          0          0
Rows/32kb Varsize DM Page          0          0       2040
  Varsize DataMemory (KB)          0          0          0
         Rows/8kb IM Page        248        512        512
         IndexMemory (KB)          0          0          0
Parameter Minimum Requirements
------------------------------
* indicates greater than default
                Parameter     Default        4.1         5.0         5.1
          DataMemory (KB)       81920          0           0           0
       NoOfOrderedIndexes         128          1           1           1
               NoOfTables         128          1           1           1
         IndexMemory (KB)       18432          0           0           0
    NoOfUniqueHashIndexes          64          0           0           0
           NoOfAttributes        1000          3           3           3
             NoOfTriggers         768          5           5           5
For debugging purposes, the Perl arrays containing the queries run by this script can be read from the
file specified using can be saved to a file using --savequeries; a file containing such arrays to be read
during script execution can be specified using --loadqueries. Neither of these options has a default
value.
To produce output in HTML format, use the --format option and redirect the output to a file, as shown
here:
$> ndb_size.pl --database=test --socket=/tmp/mysql.sock --format=html > ndb_size.html
(Without the redirection, the output is sent to stdout.)
The output from this script includes the following information:

• Minimum values for the DataMemory, IndexMemory, MaxNoOfTables, MaxNoOfAttributes,
MaxNoOfOrderedIndexes, MaxNoOfUniqueHashIndexes, and MaxNoOfTriggers configuration
parameters required to accommodate the tables analyzed.
• Memory requirements for all of the tables, attributes, ordered indexes, and unique hash indexes defined
in the database.
• The IndexMemory and DataMemory required per table and table row.

### 18.5.27 ndb_waiter — Wait for NDB Cluster to Reach a Given Status

ndb_waiter repeatedly (each 100 milliseconds) prints out the status of all cluster data nodes until either
the cluster reaches a given status or the --timeout limit is exceeded, then exits. By default, it waits for
the cluster to achieve STARTED status, in which all nodes have started and connected to the cluster. This
can be overridden using the --no-contact and --not-started options.
The node states reported by this utility are as follows:
• NO_CONTACT: The node cannot be contacted.
• UNKNOWN: The node can be contacted, but its status is not yet known. Usually, this means that the node
has received a START or RESTART command from the management server, but has not yet acted on it.
• NOT_STARTED: The node has stopped, but remains in contact with the cluster. This is seen when
restarting the node using the management client's RESTART command.
• STARTING: The node's ndbd process has started, but the node has not yet joined the cluster.
• STARTED: The node is operational, and has joined the cluster.
• SHUTTING_DOWN: The node is shutting down.
• SINGLE USER MODE: This is shown for all cluster data nodes when the cluster is in single user mode.
Options that can be used with ndb_waiter are shown in the following table. Additional descriptions follow
the table.
Table 18.38 Command-line options used with the program ndb_waiter
Format
Description
Added, Deprecated, or
Removed
--character-sets-dir=path
Directory containing character
sets
(Supported in all NDB releases
based on MySQL 5.6)
--connect-retries=#
Number of times to retry
connection before giving up
ADDED: NDB 7.4.9
--connect-retry-delay=#
Number of seconds to wait
between attempts to contact
management server
ADDED: NDB 7.4.9
--connect-
string=connection_string,
-c connection_string
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--core-file
Write core file on error; used in
debugging
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-extra-
file=path
Read given file after global files
are read
(Supported in all NDB releases
based on MySQL 5.6)

Format
Description
Added, Deprecated, or
Removed
--defaults-file=path
Read default options from given
file only
(Supported in all NDB releases
based on MySQL 5.6)
--defaults-group-
suffix=string
Also read groups with
concat(group, suffix)
(Supported in all NDB releases
based on MySQL 5.6)
--help,
-?
Display help text and exit
(Supported in all NDB releases
based on MySQL 5.6)
--login-path=path
Read given path from login file
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-
connectstring=connection_string,
-c connection_string
Set connect string for
connecting to ndb_mgmd.
Syntax: "[nodeid=id;]
[host=]hostname[:port]".
Overrides entries in
NDB_CONNECTSTRING and
my.cnf
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-mgmd-
host=connection_string,
-c connection_string
Same as --ndb-connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-nodeid=#
Set node ID for this node,
overriding any ID set by --ndb-
connectstring
(Supported in all NDB releases
based on MySQL 5.6)
--ndb-optimized-node-
selection
Enable optimizations for selection
of nodes for transactions. Enabled
by default; use --skip-ndb-
optimized-node-selection to
disable
(Supported in all NDB releases
based on MySQL 5.6)
--no-contact,
-n
Wait for cluster to reach NO
CONTACT state
(Supported in all NDB releases
based on MySQL 5.6)
--no-defaults
Do not read default options from
any option file other than login file
(Supported in all NDB releases
based on MySQL 5.6)
--not-started
Wait for cluster to reach NOT
STARTED state
(Supported in all NDB releases
based on MySQL 5.6)
--nowait-nodes=list
List of nodes not to be waited for
(Supported in all NDB releases
based on MySQL 5.6)
--print-defaults
Print program argument list and
exit
(Supported in all NDB releases
based on MySQL 5.6)
--single-user
Wait for cluster to enter single
user mode
(Supported in all NDB releases
based on MySQL 5.6)
--timeout=#,
-t #
Wait this many seconds, then
exit whether or not cluster has
reached desired state
(Supported in all NDB releases
based on MySQL 5.6)
--usage,
Display help text and exit; same
as --help
(Supported in all NDB releases
based on MySQL 5.6)

Format
Description
Added, Deprecated, or
Removed
-?
--version,
-V
Display version information and
exit
(Supported in all NDB releases
based on MySQL 5.6)
--wait-nodes=list,
-w list
List of nodes to be waited for
(Supported in all NDB releases
based on MySQL 5.6)
Usage
ndb_waiter [-c connection_string]
Additional Options
• --character-sets-dir
Command-Line Format
--character-sets-dir=path
Directory containing character sets.
• --connect-retries
Command-Line Format
--connect-retries=#
Introduced
5.6.28-ndb-7.4.9
Type
Integer
Default Value
12
Minimum Value
0
Maximum Value
12
Number of times to retry connection before giving up.
• --connect-retry-delay
Command-Line Format
--connect-retry-delay=#
Introduced
5.6.28-ndb-7.4.9
Type
Integer
Default Value
5
Minimum Value
0
Maximum Value
5
Number of seconds to wait between attempts to contact management server.
• --connect-string
Command-Line Format
--connect-string=connection_string
Type
String
D f
lt V l
[
]

Same as --ndb-connectstring.
• --core-file
Command-Line Format
--core-file
Write core file on error; used in debugging.
• --defaults-extra-file
Command-Line Format
--defaults-extra-file=path
Type
String
Default Value
[none]
Read given file after global files are read.
• --defaults-file
Command-Line Format
--defaults-file=path
Type
String
Default Value
[none]
Read default options from given file only.
• --defaults-group-suffix
Command-Line Format
--defaults-group-suffix=string
Type
String
Default Value
[none]
Also read groups with concat(group, suffix).
• --login-path
Command-Line Format
--login-path=path
Type
String
Default Value
[none]
Read given path from login file.
• --help
Command-Line Format
--help
Display help text and exit.
• --ndb-connectstring
Command-Line Format
--ndb-connectstring=connection_string
Type
String
Default Value
[none]

Set connect string for connecting to ndb_mgmd. Syntax: "[nodeid=id;][host=]hostname[:port]". Overrides
entries in NDB_CONNECTSTRING and my.cnf.
• --ndb-mgmd-host
Command-Line Format
--ndb-mgmd-host=connection_string
Type
String
Default Value
[none]
Same as --ndb-connectstring.
• --ndb-nodeid
Command-Line Format
--ndb-nodeid=#
Type
Integer
Default Value
[none]
Set node ID for this node, overriding any ID set by --ndb-connectstring.
• --ndb-optimized-node-selection
Command-Line Format
--ndb-optimized-node-selection
Enable optimizations for selection of nodes for transactions. Enabled by default; use --skip-ndb-
optimized-node-selection to disable.
• --no-contact, -n
Instead of waiting for the STARTED state, ndb_waiter continues running until the cluster reaches
NO_CONTACT status before exiting.
• --no-defaults
Command-Line Format
--no-defaults
Do not read default options from any option file other than login file.
• --not-started
Instead of waiting for the STARTED state, ndb_waiter continues running until the cluster reaches
NOT_STARTED status before exiting.
• --nowait-nodes=list
When this option is used, ndb_waiter does not wait for the nodes whose IDs are listed. The list is
comma-delimited; ranges can be indicated by dashes, as shown here:
$> ndb_waiter --nowait-nodes=1,3,7-9
Important
Do not use this option together with the --wait-nodes option.
• --print-defaults

Command-Line Format
--print-defaults
Print program argument list and exit.
• --timeout=seconds, -t seconds
Time to wait. The program exits if the desired state is not achieved within this number of seconds. The
default is 120 seconds (1200 reporting cycles).
• --single-user
The program waits for the cluster to enter single user mode.
• --usage
Command-Line Format
--usage
Display help text and exit; same as --help.
• --version
Command-Line Format
--version
Display version information and exit.
• --wait-nodes=list, -w list
When this option is used, ndb_waiter waits only for the nodes whose IDs are listed. The list is comma-
delimited; ranges can be indicated by dashes, as shown here:
$> ndb_waiter --wait-nodes=2,4-6,10
Important
Do not use this option together with the --nowait-nodes option.
Sample Output.
 Shown here is the output from ndb_waiter when run against a 4-node cluster in
which two nodes have been shut down and then started again manually. Duplicate reports (indicated by
...) are omitted.
$> ./ndb_waiter -c localhost
Connecting to mgmsrv at (localhost)
State node 1 STARTED
State node 2 NO_CONTACT
State node 3 STARTED
State node 4 NO_CONTACT
Waiting for cluster enter state STARTED
...
State node 1 STARTED
State node 2 UNKNOWN
State node 3 STARTED
State node 4 NO_CONTACT
Waiting for cluster enter state STARTED
...
