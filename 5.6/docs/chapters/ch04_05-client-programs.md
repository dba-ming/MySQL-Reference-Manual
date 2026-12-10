# 4.5 Client Programs

> Chapter: Chapter 4 MySQL Programs | Source PDF pages: 365–458

• --socket=path, -S path
For connections to localhost, the Unix socket file to use, or, on Windows, the name of the named pipe
to use.
On Windows, this option applies only if the server was started with the named_pipe system variable
enabled to support named-pipe connections. In addition, the user making the connection must be a
member of the Windows group specified by the named_pipe_full_access_group system variable.
• --ssl*
Options that begin with --ssl specify whether to connect to the server using encryption and indicate
where to find SSL keys and certificates. See Command Options for Encrypted Connections.
• --tmpdir=dir_name, -t dir_name
The path name of the directory to use for creating temporary files.
• --upgrade-system-tables, -s
Upgrade only the system tables in the mysql schema, do not upgrade user schemas.
• --user=user_name, -u user_name
The user name of the MySQL account to use for connecting to the server. The default user name is
root.
• --verbose
Verbose mode. Print more information about what the program does.
• --version-check, -k
Check the version of the server to which mysql_upgrade is connecting to verify that it is the same as
the version for which mysql_upgrade was built. If not, mysql_upgrade exits. This option is enabled
by default; to disable the check, use --skip-version-check. This option was added in MySQL
5.6.12.
• --write-binlog
Cause binary logging to be enabled while mysql_upgrade runs. In MySQL 5.6.6 and earlier, this
was the default behavior. (To disable binary logging during the upgrade, it was necessary to use the
inverse of this option, by starting the program with --skip-write-binlog.) Beginning with MySQL
5.6.7, binary logging by mysql_upgrade is disabled by default (Bug #14221043). Invoke the program
explicitly with --write-binlog if you want its actions to be written to the binary log. (Also beginning
with MySQL 5.6.7, the --skip-write-binlog option effectively does nothing.)
When the server is running with global transaction identifiers (GTIDs) enabled (gtid_mode=ON), do not
enable binary logging by mysql_upgrade.

## 4.5 Client Programs

This section describes client programs that connect to the MySQL server.

### 4.5.1 mysql — The MySQL Command-Line Client

mysql is a simple SQL shell with input line editing capabilities. It supports interactive and noninteractive
use. When used interactively, query results are presented in an ASCII-table format. When used

noninteractively (for example, as a filter), the result is presented in tab-separated format. The output format
can be changed using command options.
If you have problems due to insufficient memory for large result sets, use the --quick option. This
forces mysql to retrieve results from the server a row at a time rather than retrieving the entire result
set and buffering it in memory before displaying it. This is done by returning the result set using the
mysql_use_result() C API function in the client/server library rather than mysql_store_result().
Using mysql is very easy. Invoke it from the prompt of your command interpreter as follows:
mysql db_name
Or:
mysql --user=user_name --password db_name
In this case, you'll need to enter your password in response to the prompt that mysql displays:
Enter password: your_password
Then type an SQL statement, end it with ;, \g, or \G and press Enter.
Typing Control+C causes mysql to attempt to kill the current statement. If this cannot be done, or Control
+C is typed again before the statement is killed, mysql exits.
You can execute SQL statements in a script file (batch file) like this:
mysql db_name < script.sql > output.tab
On Unix, the mysql client logs statements executed interactively to a history file. See Section 4.5.1.3,
“mysql Client Logging”.

#### 4.5.1.1 mysql Client Options

mysql supports the following options, which can be specified on the command line or in the [mysql]
and [client] groups of an option file. For information about option files used by MySQL programs, see
Section 4.2.2.2, “Using Option Files”.
Table 4.10 mysql Client Options
Option Name
Description
Introduced
--auto-rehash
Enable automatic rehashing
--auto-vertical-output
Enable automatic vertical result
set display
--batch
Do not use history file
--binary-as-hex
Display binary values in
hexadecimal notation
5.6.37
--binary-mode
Disable \r\n - to - \n translation and
treatment of \0 as end-of-query
--bind-address
Use specified network interface to
connect to MySQL Server
--character-sets-dir
Directory where character sets are
installed
--column-names
Write column names in results
--column-type-info
Display result set metadata

Option Name
Description
Introduced
--comments
Whether to retain or strip
comments in statements sent to
the server
--compress
Compress all information sent
between client and server
--connect-expired-password
Indicate to server that client can
handle expired-password sandbox
mode
5.6.12
--connect-timeout
Number of seconds before
connection timeout
--database
The database to use
--debug
Write debugging log; supported
only if MySQL was built with
debugging support
--debug-check
Print debugging information when
program exits
--debug-info
Print debugging information,
memory, and CPU statistics when
program exits
--default-auth
Authentication plugin to use
--default-character-set
Specify default character set
--defaults-extra-file
Read named option file in addition
to usual option files
--defaults-file
Read only named option file
--defaults-group-suffix
Option group suffix value
--delimiter
Set the statement delimiter
--enable-cleartext-plugin
Enable cleartext authentication
plugin
--execute
Execute the statement and quit
--force
Continue even if an SQL error
occurs
--help
Display help message and exit
--histignore
Patterns specifying which
statements to ignore for logging
--host
Host on which MySQL server is
located
--html
Produce HTML output
--ignore-spaces
Ignore spaces after function
names
--init-command
SQL statement to execute after
connecting
--line-numbers
Write line numbers for errors

Option Name
Description
Introduced
--local-infile
Enable or disable for LOCAL
capability for LOAD DATA
--login-path
Read login path options
from .mylogin.cnf
--max-allowed-packet
Maximum packet length to send to
or receive from server
--max-join-size
The automatic limit for rows in a
join when using --safe-updates
--named-commands
Enable named mysql commands
--net-buffer-length
Buffer size for TCP/IP and socket
communication
--no-auto-rehash
Disable automatic rehashing
--no-beep
Do not beep when errors occur
--no-defaults
Read no option files
--one-database
Ignore statements except those
for the default database named on
the command line
--pager
Use the given command for
paging query output
--password
Password to use when connecting
to server
--pipe
Connect to server using named
pipe (Windows only)
--plugin-dir
Directory where plugins are
installed
--port
TCP/IP port number for
connection
--print-defaults
Print default options
--prompt
Set the prompt to the specified
format
--protocol
Transport protocol to use
--quick
Do not cache each query result
--raw
Write column values without
escape conversion
--reconnect
If the connection to the server is
lost, automatically try to reconnect
--safe-updates, --i-am-a-dummy
Allow only UPDATE and DELETE
statements that specify key values
--secure-auth
Do not send passwords to server
in old (pre-4.1) format
--select-limit
The automatic limit for SELECT
statements when using --safe-
updates

Option Name
Description
Introduced
--server-public-key-path
Path name to file containing RSA
public key
--shared-memory-base-name
Shared-memory name for shared-
memory connections (Windows
only)
--show-warnings
Show warnings after each
statement if there are any
--sigint-ignore
Ignore SIGINT signals (typically
the result of typing Control+C)
--silent
Silent mode
--skip-auto-rehash
Disable automatic rehashing
--skip-column-names
Do not write column names in
results
--skip-line-numbers
Skip line numbers for errors
--skip-named-commands
Disable named mysql commands
--skip-pager
Disable paging
--skip-reconnect
Disable reconnecting
--socket
Unix socket file or Windows
named pipe to use
--ssl
Enable connection encryption
--ssl-ca
File that contains list of trusted
SSL Certificate Authorities
--ssl-capath
Directory that contains trusted
SSL Certificate Authority
certificate files
--ssl-cert
File that contains X.509 certificate
--ssl-cipher
Permissible ciphers for connection
encryption
--ssl-crl
File that contains certificate
revocation lists
--ssl-crlpath
Directory that contains certificate
revocation-list files
--ssl-key
File that contains X.509 key
--ssl-mode
Desired security state of
connection to server
5.6.30
--ssl-verify-server-cert
Verify host name against server
certificate Common Name identity
--table
Display output in tabular format
--tee
Append a copy of output to named
file
--unbuffered
Flush the buffer after each query

Option Name
Description
Introduced
--user
MySQL user name to use when
connecting to server
--verbose
Verbose mode
--version
Display version information and
exit
--vertical
Print query output rows vertically
(one line per column value)
--wait
If the connection cannot be
established, wait and retry instead
of aborting
--xml
Produce XML output
• --help, -?
Display a help message and exit.
• --auto-rehash
Enable automatic rehashing. This option is on by default, which enables database, table, and column
name completion. Use --disable-auto-rehash to disable rehashing. That causes mysql to start
faster, but you must issue the rehash command or its \# shortcut if you want to use name completion.
To complete a name, enter the first part and press Tab. If the name is unambiguous, mysql completes
it. Otherwise, you can press Tab again to see the possible names that begin with what you have typed
so far. Completion does not occur if there is no default database.
Note
This feature requires a MySQL client that is compiled with the readline library.
Typically, the readline library is not available on Windows.
• --auto-vertical-output
Cause result sets to be displayed vertically if they are too wide for the current window, and using normal
tabular format otherwise. (This applies to statements terminated by ; or \G.)
• --batch, -B
Print results using tab as the column separator, with each row on a new line. With this option, mysql
does not use the history file.
Batch mode results in nontabular output format and escaping of special characters. Escaping may be
disabled by using raw mode; see the description for the --raw option.

• --binary-as-hex
When this option is given, mysql displays binary data using hexadecimal notation (0xvalue). This
occurs whether the overall output display format is tabular, vertical, HTML, or XML.
--binary-as-hex when enabled affects display of all binary strings, including those returned by
functions such as CHAR() and UNHEX(). The following example demonistrates this using the ASCII
code for A (65 decimal, 41 hexadecimal):
• --binary-as-hex disabled:
mysql> SELECT CHAR(0x41), UNHEX('41');
+------------+-------------+
| CHAR(0x41) | UNHEX('41') |
+------------+-------------+
| A          | A           |
+------------+-------------+
• --binary-as-hex enabled:
mysql> SELECT CHAR(0x41), UNHEX('41');
+------------------------+--------------------------+
| CHAR(0x41)             | UNHEX('41')              |
+------------------------+--------------------------+
| 0x41                   | 0x41                     |
+------------------------+--------------------------+
To write a binary string expression so that it displays as a character string regardless of whether --
binary-as-hex is enabled, use these techniques:
• The CHAR() function has a USING charset clause:
mysql> SELECT CHAR(0x41 USING utf8mb4);
+--------------------------+
| CHAR(0x41 USING utf8mb4) |
+--------------------------+
| A                        |
+--------------------------+
• More generally, use CONVERT() to convert an expression to a given character set:
mysql> SELECT CONVERT(UNHEX('41') USING utf8mb4);
+------------------------------------+
| CONVERT(UNHEX('41') USING utf8mb4) |
+------------------------------------+
| A                                  |
+------------------------------------+
This option was added in MySQL 5.6.37.
• --binary-mode
This option helps when processing mysqlbinlog output that may contain BLOB values. By default,
mysql translates \r\n in statement strings to \n and interprets \0 as the statement terminator. --
binary-mode disables both features. It also disables all mysql commands except charset and
delimiter in noninteractive mode (for input piped to mysql or loaded using the source command).
• --bind-address=ip_address
On a computer having multiple network interfaces, use this option to select which interface to use for
connecting to the MySQL server.

• --character-sets-dir=dir_name
The directory where character sets are installed. See Section 10.15, “Character Set Configuration”.
• --column-names
Write column names in results.
• --column-type-info
Display result set metadata. This information corresponds to the contents of C API MYSQL_FIELD data
structures. See C API Basic Data Structures.
• --comments, -c
Whether to strip or preserve comments in statements sent to the server. The default is --skip-
comments (strip comments), enable with --comments (preserve comments).
• --compress, -C
Compress all information sent between the client and the server if possible. See Section 4.2.6,
“Connection Compression Control”.
• --connect-expired-password
Indicate to the server that the client can handle sandbox mode if the account used to connect has an
expired password. This can be useful for noninteractive invocations of mysql because normally the
server disconnects noninteractive clients that attempt to connect using an account with an expired
password. (See Section 6.2.10, “Server Handling of Expired Passwords”.) This option was added in
MySQL 5.6.12.
• --connect-timeout=value
The number of seconds before connection timeout. (Default value is 0.)
• --database=db_name, -D db_name
The database to use. This is useful primarily in an option file.
• --debug[=debug_options], -# [debug_options]
Write a debugging log. A typical debug_options string is d:t:o,file_name. The default is d:t:o,/
tmp/mysql.trace.
This option is available only if MySQL was built using WITH_DEBUG. MySQL release binaries provided
by Oracle are not built using this option.
• --debug-check
Print some debugging information when the program exits.
This option is available only if MySQL was built using WITH_DEBUG. MySQL release binaries provided
by Oracle are not built using this option.

• --debug-info, -T
Print debugging information and memory and CPU usage statistics when the program exits.
This option is available only if MySQL was built using WITH_DEBUG. MySQL release binaries provided
by Oracle are not built using this option.
• --default-auth=plugin
A hint about which client-side authentication plugin to use. See Section 6.2.11, “Pluggable
Authentication”.
• --default-character-set=charset_name
Use charset_name as the default character set for the client and connection.
This option can be useful if the operating system uses one character set and the mysql client by default
uses another. In this case, output may be formatted incorrectly. You can usually fix such issues by using
this option to force the client to use the system character set instead.
For more information, see Section 10.4, “Connection Character Sets and Collations”, and Section 10.15,
“Character Set Configuration”.
• --defaults-extra-file=file_name
Read this option file after the global option file but (on Unix) before the user option file. If the file does
not exist or is otherwise inaccessible, an error occurs. If file_name is not an absolute path name, it is
interpreted relative to the current directory.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --defaults-file=file_name
Use only the given option file. If the file does not exist or is otherwise inaccessible, an error occurs. If
file_name is not an absolute path name, it is interpreted relative to the current directory.
Exception: Even with --defaults-file, client programs read .mylogin.cnf.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --defaults-group-suffix=str
Read not only the usual option groups, but also groups with the usual names and a suffix of str. For
example, mysql normally reads the [client] and [mysql] groups. If this option is given as --
defaults-group-suffix=_other, mysql also reads the [client_other] and [mysql_other]
groups.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --delimiter=str
Set the statement delimiter. The default is the semicolon character (;).

• --disable-named-commands
Disable named commands. Use the \* form only, or use named commands only at the beginning of
a line ending with a semicolon (;). mysql starts with this option enabled by default. However, even
with this option, long-format commands still work from the first line. See Section 4.5.1.2, “mysql Client
Commands”.
• --enable-cleartext-plugin
Enable the mysql_clear_password cleartext authentication plugin. (See Section 6.4.1.5, “Client-Side
Cleartext Pluggable Authentication”.)
• --execute=statement, -e statement
Execute the statement and quit. The default output format is like that produced with --batch. See
Section 4.2.2.1, “Using Options on the Command Line”, for some examples. With this option, mysql
does not use the history file.
• --force, -f
Continue even if an SQL error occurs.
• --histignore
A list of one or more colon-separated patterns specifying statements to ignore for logging purposes.
These patterns are added to the default pattern list ("*IDENTIFIED*:*PASSWORD*"). The value
specified for this option affects logging of statements written to the history file. For more information, see
Section 4.5.1.3, “mysql Client Logging”.
• --host=host_name, -h host_name
Connect to the MySQL server on the given host.
• --html, -H
Produce HTML output.
• --ignore-spaces, -i
Ignore spaces after function names. The effect of this is described in the discussion for the
IGNORE_SPACE SQL mode (see Section 5.1.10, “Server SQL Modes”).
• --init-command=str
SQL statement to execute after connecting to the server. If auto-reconnect is enabled, the statement is
executed again after reconnection occurs.
• --line-numbers
Write line numbers for errors. Disable this with --skip-line-numbers.
• --local-infile[={0|1}]
By default, LOCAL capability for LOAD DATA is determined by the default compiled into the MySQL client
library. To enable or disable LOCAL data loading explicitly, use the --local-infile option. When

given with no value, the option enables LOCAL data loading. When given as --local-infile=0 or --
local-infile=1, the option disables or enables LOCAL data loading.
Successful use of LOCAL load operations within mysql also requires that the server permits local
loading; see Section 6.1.6, “Security Considerations for LOAD DATA LOCAL”
• --login-path=name
Read options from the named login path in the .mylogin.cnf login path file. A “login path” is an
option group containing options that specify which MySQL server to connect to and which account to
authenticate as. To create or modify a login path file, use the mysql_config_editor utility. See
Section 4.6.6, “mysql_config_editor — MySQL Configuration Utility”.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --max-allowed-packet=value
The maximum size of the buffer for client/server communication. The default is 16MB, the maximum is
1GB.
• --max-join-size=value
The automatic limit for rows in a join when using --safe-updates. (Default value is 1,000,000.)
• --named-commands, -G
Enable named mysql commands. Long-format commands are permitted, not just short-format
commands. For example, quit and \q both are recognized. Use --skip-named-commands to disable
named commands. See Section 4.5.1.2, “mysql Client Commands”.
• --net-buffer-length=value
The buffer size for TCP/IP and socket communication. (Default value is 16KB.)
• --no-auto-rehash, -A
This has the same effect as --skip-auto-rehash. See the description for --auto-rehash.
• --no-beep, -b
Do not beep when errors occur.
• --no-defaults
Do not read any option files. If program startup fails due to reading unknown options from an option file,
--no-defaults can be used to prevent them from being read.
The exception is that the .mylogin.cnf file is read in all cases, if it exists. This permits passwords to
be specified in a safer way than on the command line even when --no-defaults is used. To create
.mylogin.cnf, use the mysql_config_editor utility. See Section 4.6.6, “mysql_config_editor —
MySQL Configuration Utility”.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.

• --one-database, -o
Ignore statements except those that occur while the default database is the one named on the command
line. This option is rudimentary and should be used with care. Statement filtering is based only on USE
statements.
Initially, mysql executes statements in the input because specifying a database db_name on the
command line is equivalent to inserting USE db_name at the beginning of the input. Then, for each
USE statement encountered, mysql accepts or rejects following statements depending on whether the
database named is the one on the command line. The content of the statements is immaterial.
Suppose that mysql is invoked to process this set of statements:
DELETE FROM db2.t2;
USE db2;
DROP TABLE db1.t1;
CREATE TABLE db1.t1 (i INT);
USE db1;
INSERT INTO t1 (i) VALUES(1);
CREATE TABLE db2.t1 (j INT);
If the command line is mysql --force --one-database db1, mysql handles the input as follows:
• The DELETE statement is executed because the default database is db1, even though the statement
names a table in a different database.
• The DROP TABLE and CREATE TABLE statements are not executed because the default database is
not db1, even though the statements name a table in db1.
• The INSERT and CREATE TABLE statements are executed because the default database is db1,
even though the CREATE TABLE statement names a table in a different database.
• --pager[=command]
Use the given command for paging query output. If the command is omitted, the default pager is the
value of your PAGER environment variable. Valid pagers are less, more, cat [> filename], and
so forth. This option works only on Unix and only in interactive mode. To disable paging, use --skip-
pager. Section 4.5.1.2, “mysql Client Commands”, discusses output paging further.
• --password[=password], -p[password]
The password of the MySQL account used for connecting to the server. The password value is optional.
If not given, mysql prompts for one. If given, there must be no space between --password= or -p and
the password following it. If no password option is specified, the default is to send no password.
Specifying a password on the command line should be considered insecure. To avoid giving the
password on the command line, use an option file. See Section 6.1.2.1, “End-User Guidelines for
Password Security”.
To explicitly specify that there is no password and that mysql should not prompt for one, use the --
skip-password option.
• --pipe, -W
On Windows, connect to the server using a named pipe. This option applies only if the server was
started with the named_pipe system variable enabled to support named-pipe connections. In
addition, the user making the connection must be a member of the Windows group specified by the
d
i
f ll
s stem ariable

• --plugin-dir=dir_name
The directory in which to look for plugins. Specify this option if the --default-auth option is
used to specify an authentication plugin but mysql does not find it. See Section 6.2.11, “Pluggable
Authentication”.
• --port=port_num, -P port_num
For TCP/IP connections, the port number to use.
• --print-defaults
Print the program name and all options that it gets from option files.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --prompt=format_str
Set the prompt to the specified format. The default is mysql>. The special sequences that the prompt
can contain are described in Section 4.5.1.2, “mysql Client Commands”.
• --protocol={TCP|SOCKET|PIPE|MEMORY}
The transport protocol to use for connecting to the server. It is useful when the other connection
parameters normally result in use of a protocol other than the one you want. For details on the
permissible values, see Section 4.2.5, “Connection Transport Protocols”.
• --quick, -q
Do not cache each query result, print each row as it is received. This may slow down the server if the
output is suspended. With this option, mysql does not use the history file.
• --raw, -r
For tabular output, the “boxing” around columns enables one column value to be distinguished from
another. For nontabular output (such as is produced in batch mode or when the --batch or --silent
option is given), special characters are escaped in the output so they can be identified easily. Newline,
tab, NUL, and backslash are written as \n, \t, \0, and \\. The --raw option disables this character
escaping.
The following example demonstrates tabular versus nontabular output and the use of raw mode to
disable escaping:
% mysql
mysql> SELECT CHAR(92);
+----------+
| CHAR(92) |
+----------+
| \        |
+----------+
% mysql -s
mysql> SELECT CHAR(92);
CHAR(92)
\\
% mysql -s -r
mysql> SELECT CHAR(92);
CHAR(92)
\

• --reconnect
If the connection to the server is lost, automatically try to reconnect. A single reconnect attempt is made
each time the connection is lost. To suppress reconnection behavior, use --skip-reconnect.
• --safe-updates, --i-am-a-dummy, -U
If this option is enabled, UPDATE and DELETE statements that do not use a key in the WHERE clause or a
LIMIT clause produce an error. In addition, restrictions are placed on SELECT statements that produce
(or are estimated to produce) very large result sets. If you have set this option in an option file, you can
use --skip-safe-updates on the command line to override it. For more information about this option,
see Using Safe-Updates Mode (--safe-updates).
• --secure-auth
Do not send passwords to the server in old (pre-4.1) format. This prevents connections except for
servers that use the newer password format. This option is enabled by default; use --skip-secure-
auth to disable it.
Note
Passwords that use the pre-4.1 hashing method are less secure than passwords
that use the native password hashing method and should be avoided. Pre-4.1
passwords are deprecated; expect support for them to be removed in a future
MySQL release. For account upgrade instructions, see Section 6.4.1.3, “Migrating
Away from Pre-4.1 Password Hashing and the mysql_old_password Plugin”.
Note
This option is deprecated; expect it to be removed in a future release. As of
MySQL 5.7.5, it is always enabled and attempting to disable it produces an error.
• --select-limit=value
The automatic limit for SELECT statements when using --safe-updates. (Default value is 1,000.)
• --server-public-key-path=file_name
The path name to a file in PEM format containing a client-side copy of the public key required by the
server for RSA key pair-based password exchange. This option applies to clients that authenticate
with the sha256_password authentication plugin. This option is ignored for accounts that do not
authenticate with that plugin. It is also ignored if RSA-based password exchange is not used, as is the
case when the client connects to the server using a secure connection.
This option is available only if MySQL was built using OpenSSL.
For information about the sha256_password plugin, see Section 6.4.1.4, “SHA-256 Pluggable
Authentication”.
• --shared-memory-base-name=name
On Windows, the shared-memory name to use for connections made using shared memory to a local
server. The default value is MYSQL. The shared-memory name is case-sensitive.
This option applies only if the server was started with the shared_memory system variable enabled to
support shared-memory connections.
• --show-warnings

Cause warnings to be shown after each statement if there are any. This option applies to interactive and
batch mode.
• --sigint-ignore
Ignore SIGINT signals (typically the result of typing Control+C).
Without this option, typing Control+C interrupts the current statement if there is one, or cancels any
partial input line otherwise.
• --silent, -s
Silent mode. Produce less output. This option can be given multiple times to produce less and less
output.
This option results in nontabular output format and escaping of special characters. Escaping may be
disabled by using raw mode; see the description for the --raw option.
• --skip-column-names, -N
Do not write column names in results.
• --skip-line-numbers, -L
Do not write line numbers for errors. Useful when you want to compare result files that include error
messages.
• --socket=path, -S path
For connections to localhost, the Unix socket file to use, or, on Windows, the name of the named pipe
to use.
On Windows, this option applies only if the server was started with the named_pipe system variable
enabled to support named-pipe connections. In addition, the user making the connection must be a
member of the Windows group specified by the named_pipe_full_access_group system variable.
• --ssl*
Options that begin with --ssl specify whether to connect to the server using encryption and indicate
where to find SSL keys and certificates. See Command Options for Encrypted Connections.
• --table, -t
Display output in table format. This is the default for interactive use, but can be used to produce table
output in batch mode.
• --tee=file_name
Append a copy of output to the given file. This option works only in interactive mode. Section 4.5.1.2,
“mysql Client Commands”, discusses tee files further.
• --unbuffered, -n
Flush the buffer after each query.
• --user=user_name, -u user_name
The user name of the MySQL account to use for connecting to the server.

• --verbose, -v
Verbose mode. Produce more output about what the program does. This option can be given multiple
times to produce more and more output. (For example, -v -v -v produces table output format even in
batch mode.)
• --version, -V
Display version information and exit.
• --vertical, -E
Print query output rows vertically (one line per column value). Without this option, you can specify
vertical output for individual statements by terminating them with \G.
• --wait, -w
If the connection cannot be established, wait and retry instead of aborting.
• --xml, -X
Produce XML output.
<field name="column_name">NULL</field>
The output when --xml is used with mysql matches that of mysqldump --xml. See Section 4.5.4,
“mysqldump — A Database Backup Program”, for details.
The XML output also uses an XML namespace, as shown here:
$> mysql --xml -uroot -e "SHOW VARIABLES LIKE 'version%'"
<?xml version="1.0"?>
<resultset statement="SHOW VARIABLES LIKE 'version%'" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
<row>
<field name="Variable_name">version</field>
<field name="Value">5.0.40-debug</field>
</row>
<row>
<field name="Variable_name">version_comment</field>
<field name="Value">Source distribution</field>
</row>
<row>
<field name="Variable_name">version_compile_machine</field>
<field name="Value">i686</field>
</row>
<row>
<field name="Variable_name">version_compile_os</field>
<field name="Value">suse-linux-gnu</field>
</row>
</resultset>

#### 4.5.1.2 mysql Client Commands

mysql sends each SQL statement that you issue to the server to be executed. There is also a set of
commands that mysql itself interprets. For a list of these commands, type help or \h at the mysql>
prompt:
mysql> help

List of all MySQL commands:
Note that all text commands must be first on line and end with ';'
?         (\?) Synonym for `help'.
clear     (\c) Clear the current input statement.
connect   (\r) Reconnect to the server. Optional arguments are db and host.
delimiter (\d) Set statement delimiter.
edit      (\e) Edit command with $EDITOR.
ego       (\G) Send command to mysql server, display result vertically.
exit      (\q) Exit mysql. Same as quit.
go        (\g) Send command to mysql server.
help      (\h) Display this help.
nopager   (\n) Disable pager, print to stdout.
notee     (\t) Don't write into outfile.
pager     (\P) Set PAGER [to_pager]. Print the query results via PAGER.
print     (\p) Print current command.
prompt    (\R) Change your mysql prompt.
quit      (\q) Quit mysql.
rehash    (\#) Rebuild completion hash.
source    (\.) Execute an SQL script file. Takes a file name as an argument.
status    (\s) Get status information from the server.
system    (\!) Execute a system shell command.
tee       (\T) Set outfile [to_outfile]. Append everything into given
               outfile.
use       (\u) Use another database. Takes database name as argument.
charset   (\C) Switch to another charset. Might be needed for processing
               binlog with multi-byte charsets.
warnings  (\W) Show warnings after every statement.
nowarning (\w) Don't show warnings after every statement.
For server side help, type 'help contents'
If mysql is invoked with the --binary-mode option, all mysql commands are disabled except charset
and delimiter in noninteractive mode (for input piped to mysql or loaded using the source command).
Each command has both a long and short form. The long form is not case-sensitive; the short form is. The
long form can be followed by an optional semicolon terminator, but the short form should not.
The use of short-form commands within multiple-line /* ... */ comments is not supported.
•   help [arg], \h [arg], \? [arg], ? [arg]
Display a help message listing the available mysql commands.
If you provide an argument to the help command, mysql uses it as a search string to access server-
side help from the contents of the MySQL Reference Manual. For more information, see Section 4.5.1.4,
“mysql Client Server-Side Help”.
•   charset charset_name, \C charset_name
Change the default character set and issue a SET NAMES statement. This enables the character set to
remain synchronized on the client and server if mysql is run with auto-reconnect enabled (which is not
recommended), because the specified character set is used for reconnects.
•   clear, \c
Clear the current input. Use this if you change your mind about executing the statement that you are
entering.
•   connect [db_name [host_name]], \r [db_name [host_name]]
Reconnect to the server. The optional database name and host name arguments may be given to
specify the default database or the host where the server is running. If omitted, the current values are
used.

•   delimiter str, \d str
Change the string that mysql interprets as the separator between SQL statements. The default is the
semicolon character (;).
The delimiter string can be specified as an unquoted or quoted argument on the delimiter command
line. Quoting can be done with either single quote ('), double quote ("), or backtick (`) characters.
To include a quote within a quoted string, either quote the string with a different quote character or
escape the quote with a backslash (\) character. Backslash should be avoided outside of quoted strings
because it is the escape character for MySQL. For an unquoted argument, the delimiter is read up to the
first space or end of line. For a quoted argument, the delimiter is read up to the matching quote on the
line.
mysql interprets instances of the delimiter string as a statement delimiter anywhere it occurs, except
within quoted strings. Be careful about defining a delimiter that might occur within other words. For
example, if you define the delimiter as X, you cannot use the word INDEX in statements. mysql
interprets this as INDE followed by the delimiter X.
When the delimiter recognized by mysql is set to something other than the default of ;, instances of
that character are sent to the server without interpretation. However, the server itself still interprets ; as
a statement delimiter and processes statements accordingly. This behavior on the server side comes
into play for multiple-statement execution (see Multiple Statement Execution Support), and for parsing
the body of stored procedures and functions, triggers, and events (see Section 20.1, “Defining Stored
Programs”).
•   edit, \e
Edit the current input statement. mysql checks the values of the EDITOR and VISUAL environment
variables to determine which editor to use. The default editor is vi if neither variable is set.
The edit command works only in Unix.
•   ego, \G
Send the current statement to the server to be executed and display the result using vertical format.
•   exit, \q
Exit mysql.
•   go, \g
Send the current statement to the server to be executed.
•   nopager, \n
Disable output paging. See the description for pager.
The nopager command works only in Unix.
•   notee, \t
Disable output copying to the tee file. See the description for tee.
•   nowarning, \w

•   pager [command], \P [command]
Enable output paging. By using the --pager option when you invoke mysql, it is possible to browse or
search query results in interactive mode with Unix programs such as less, more, or any other similar
program. If you specify no value for the option, mysql checks the value of the PAGER environment
variable and sets the pager to that. Pager functionality works only in interactive mode.
Output paging can be enabled interactively with the pager command and disabled with nopager. The
command takes an optional argument; if given, the paging program is set to that. With no argument, the
pager is set to the pager that was set on the command line, or stdout if no pager was specified.
Output paging works only in Unix because it uses the popen() function, which does not exist on
Windows. For Windows, the tee option can be used instead to save query output, although it is not as
convenient as pager for browsing output in some situations.
•   print, \p
Print the current input statement without executing it.
•   prompt [str], \R [str]
Reconfigure the mysql prompt to the given string. The special character sequences that can be used in
the prompt are described later in this section.
If you specify the prompt command with no argument, mysql resets the prompt to the default of
mysql>.
•   quit, \q
Exit mysql.
•   rehash, \#
Rebuild the completion hash that enables database, table, and column name completion while you are
entering statements. (See the description for the --auto-rehash option.)
•   source file_name, \. file_name
Read the named file and executes the statements contained therein. On Windows, specify path name
separators as / or \\.
Quote characters are taken as part of the file name itself. For best results, the name should not include
space characters.
•   status, \s
Provide status information about the connection and the server you are using. If you are running with --
safe-updates enabled, status also prints the values for the mysql variables that affect your queries.
•   system command, \! command
Execute the given command using your default command interpreter.
The system command works only in Unix.
•   tee [file_name], \T [file_name]
By using the --tee option when you invoke mysql, you can log statements and their output. All the
data displayed on the screen is appended into a given file. This can be very useful for debugging

purposes also. mysql flushes results to the file after each statement, just before it prints its next prompt.
Tee functionality works only in interactive mode.
You can enable this feature interactively with the tee command. Without a parameter, the previous file is
used. The tee file can be disabled with the notee command. Executing tee again re-enables logging.
•   use db_name, \u db_name
Use db_name as the default database.
•   warnings, \W
Enable display of warnings after each statement (if there are any).
Here are a few tips about the pager command:
• You can use it to write to a file and the results go only to the file:
mysql> pager cat > /tmp/log.txt
You can also pass any options for the program that you want to use as your pager:
mysql> pager less -n -i -S
• In the preceding example, note the -S option. You may find it very useful for browsing wide query
results. Sometimes a very wide result set is difficult to read on the screen. The -S option to less can
make the result set much more readable because you can scroll it horizontally using the left-arrow and
right-arrow keys. You can also use -S interactively within less to switch the horizontal-browse mode on
and off. For more information, read the less manual page:
man less
• The -F and -X options may be used with less to cause it to exit if output fits on one screen, which is
convenient when no scrolling is necessary:
mysql> pager less -n -i -S -F -X
• You can specify very complex pager commands for handling query output:
mysql> pager cat | tee /dr1/tmp/res.txt \
          | tee /dr2/tmp/res2.txt | less -n -i -S
In this example, the command would send query results to two files in two different directories on two
different file systems mounted on /dr1 and /dr2, yet still display the results onscreen using less.
You can also combine the tee and pager functions. Have a tee file enabled and pager set to less, and
you are able to browse the results using the less program and still have everything appended into a file
the same time. The difference between the Unix tee used with the pager command and the mysql built-
in tee command is that the built-in tee works even if you do not have the Unix tee available. The built-
in tee also logs everything that is printed on the screen, whereas the Unix tee used with pager does not
log quite that much. Additionally, tee file logging can be turned on and off interactively from within mysql.
This is useful when you want to log some queries to a file, but not others.
The prompt command reconfigures the default mysql> prompt. The string for defining the prompt can
contain the following special sequences.
Option
Description
\c
A counter that increments for each statement you
issue

Option
Description
\D
The full current date
\d
The default database
\h
The server host
\l
The current delimiter
\m
Minutes of the current time
\n
A newline character
\O
The current month in three-letter format (Jan, Feb,
…)
\o
The current month in numeric format
\P
am/pm
\p
The current TCP/IP port or socket file
\R
The current time, in 24-hour military time (0–23)
\r
The current time, standard 12-hour time (1–12)
\S
Semicolon
\s
Seconds of the current time
\t
A tab character
\U
Your full user_name@host_name account name
\u
Your user name
\v
The server version
\w
The current day of the week in three-letter format
(Mon, Tue, …)
\Y
The current year, four digits
\y
The current year, two digits
\_
A space
\
A space (a space follows the backslash)
\'
Single quote
\"
Double quote
\\
A literal \ backslash character
\x
x, for any “x” not listed above
You can set the prompt in several ways:
• Use an environment variable. You can set the MYSQL_PS1 environment variable to a prompt string. For
example:
export MYSQL_PS1="(\u@\h) [\d]> "
• Use a command-line option. You can set the --prompt option on the command line to mysql. For
example:
$> mysql --prompt="(\u@\h) [\d]> "
(user@host) [database]>

• Use an option file. You can set the prompt option in the [mysql] group of any MySQL option file, such
as /etc/my.cnf or the .my.cnf file in your home directory. For example:
[mysql]
prompt=(\\u@\\h) [\\d]>\\_
In this example, note that the backslashes are doubled. If you set the prompt using the prompt option in
an option file, it is advisable to double the backslashes when using the special prompt options. There is
some overlap in the set of permissible prompt options and the set of special escape sequences that are
recognized in option files. (The rules for escape sequences in option files are listed in Section 4.2.2.2,
“Using Option Files”.) The overlap may cause you problems if you use single backslashes. For example,
\s is interpreted as a space rather than as the current seconds value. The following example shows how
to define a prompt within an option file to include the current time in hh:mm:ss> format:
[mysql]
prompt="\\r:\\m:\\s> "
• Set the prompt interactively. You can change your prompt interactively by using the prompt (or \R)
command. For example:
mysql> prompt (\u@\h) [\d]>\_
PROMPT set to '(\u@\h) [\d]>\_'
(user@host) [database]>
(user@host) [database]> prompt
Returning to default PROMPT of mysql>
mysql>

#### 4.5.1.3 mysql Client Logging

On Unix, the mysql client logs statements executed interactively to a history file. By default, this file
is named .mysql_history in your home directory. To specify a different file, set the value of the
MYSQL_HISTFILE environment variable.
• How Logging Occurs
• Controlling the History File
How Logging Occurs
Statement logging occurs as follows:
• Statements are logged only when executed interactively. Statements are noninteractive, for example,
when read from a file or a pipe. It is also possible to suppress statement logging by using the --batch
or --execute option.
• Statements are ignored and not logged if they match any pattern in the “ignore” list. This list is described
later.
• mysql logs each nonignored, nonempty statement line individually.
• If a nonignored statement spans multiple lines (not including the terminating delimiter), mysql
concatenates the lines to form the complete statement, maps newlines to spaces, and logs the result,
plus a delimiter.
Consequently, an input statement that spans multiple lines can be logged twice. Consider this input:
mysql> SELECT
    -> 'Today is'
    -> ,
    -> CURDATE()
    -> ;

In this case, mysql logs the “SELECT”, “'Today is'”, “,”, “CURDATE()”, and “;” lines as it reads them. It
also logs the complete statement, after mapping SELECT\n'Today is'\n,\nCURDATE() to SELECT
'Today is' , CURDATE(), plus a delimiter. Thus, these lines appear in logged output:
SELECT
'Today is'
,
CURDATE()
;
SELECT 'Today is' , CURDATE();
mysql ignores for logging purposes statements that match any pattern in the “ignore” list. By default, the
pattern list is "*IDENTIFIED*:*PASSWORD*", to ignore statements that refer to passwords. Pattern
matching is not case-sensitive. Within patterns, two characters are special:
• ? matches any single character.
• * matches any sequence of zero or more characters.
To specify additional patterns, use the --histignore option or set the MYSQL_HISTIGNORE
environment variable. (If both are specified, the option value takes precedence.) The value should be a list
of one or more colon-separated patterns, which are appended to the default pattern list.
Patterns specified on the command line might need to be quoted or escaped to prevent your command
interpreter from treating them specially. For example, to suppress logging for UPDATE and DELETE
statements in addition to statements that refer to passwords, invoke mysql like this:
mysql --histignore="*UPDATE*:*DELETE*"
Controlling the History File
The .mysql_history file should be protected with a restrictive access mode because sensitive
information might be written to it, such as the text of SQL statements that contain passwords. See
Section 6.1.2.1, “End-User Guidelines for Password Security”.
If you do not want to maintain a history file, first remove .mysql_history if it exists. Then use either of
the following techniques to prevent it from being created again:
• Set the MYSQL_HISTFILE environment variable to /dev/null. To cause this setting to take effect each
time you log in, put it in one of your shell's startup files.
• Create .mysql_history as a symbolic link to /dev/null; this need be done only once:
ln -s /dev/null $HOME/.mysql_history

#### 4.5.1.4 mysql Client Server-Side Help

mysql> help search_string
If you provide an argument to the help command, mysql uses it as a search string to access server-side
help from the contents of the MySQL Reference Manual. The proper operation of this command requires
that the help tables in the mysql database be initialized with help topic information (see Section 5.1.14,
“Server-Side Help Support”).
If there is no match for the search string, the search fails:
mysql> help me
Nothing found
Please try to run 'help contents' for a list of all accessible topics
Use help contents to see a list of the help categories:

mysql> help contents
You asked for help about help category: "Contents"
For more information, type 'help <item>', where <item> is one of the
following categories:
   Account Management
   Administration
   Data Definition
   Data Manipulation
   Data Types
   Functions
   Functions and Modifiers for Use with GROUP BY
   Geographic Features
   Language Structure
   Plugins
   Storage Engines
   Stored Routines
   Table Maintenance
   Transactions
   Triggers
If the search string matches multiple items, mysql shows a list of matching topics:
mysql> help logs
Many help items for your request exist.
To make a more specific request, please type 'help <item>',
where <item> is one of the following topics:
   SHOW
   SHOW BINARY LOGS
   SHOW ENGINE
   SHOW LOGS
Use a topic as the search string to see the help entry for that topic:
mysql> help show binary logs
Name: 'SHOW BINARY LOGS'
Description:
Syntax:
SHOW BINARY LOGS
SHOW MASTER LOGS
Lists the binary log files on the server. This statement is used as
part of the procedure described in [purge-binary-logs], that shows how
to determine which logs can be purged.
mysql> SHOW BINARY LOGS;
+---------------+-----------+
| Log_name      | File_size |
+---------------+-----------+
| binlog.000015 |    724935 |
| binlog.000016 |    733481 |
+---------------+-----------+
The search string can contain the wildcard characters % and _. These have the same meaning as for
pattern-matching operations performed with the LIKE operator. For example, HELP rep% returns a list of
topics that begin with rep:
mysql> HELP rep%
Many help items for your request exist.
To make a more specific request, please type 'help <item>',
where <item> is one of the following
topics:
   REPAIR TABLE
   REPEAT FUNCTION
   REPEAT LOOP
   REPLACE
   REPLACE FUNCTION

#### 4.5.1.5 Executing SQL Statements from a Text File

The mysql client typically is used interactively, like this:
mysql db_name
However, it is also possible to put your SQL statements in a file and then tell mysql to read its input from
that file. To do so, create a text file text_file that contains the statements you wish to execute. Then
invoke mysql as shown here:
mysql db_name < text_file
If you place a USE db_name statement as the first statement in the file, it is unnecessary to specify the
database name on the command line:
mysql < text_file
If you are already running mysql, you can execute an SQL script file using the source command or \.
command:
mysql> source file_name
mysql> \. file_name
Sometimes you may want your script to display progress information to the user. For this you can insert
statements like this:
SELECT '<info_to_display>' AS ' ';
The statement shown outputs <info_to_display>.
You can also invoke mysql with the --verbose option, which causes each statement to be displayed
before the result that it produces.
mysql ignores Unicode byte order mark (BOM) characters at the beginning of input files. Previously, it
read them and sent them to the server, resulting in a syntax error. Presence of a BOM does not cause
mysql to change its default character set. To do that, invoke mysql with an option such as --default-
character-set=utf8.
For more information about batch mode, see Section 3.5, “Using mysql in Batch Mode”.

#### 4.5.1.6 mysql Client Tips

This section provides information about techniques for more effective use of mysql and about mysql
operational behavior.
• Input-Line Editing
• Unicode Support on Windows
• Displaying Query Results Vertically
• Using Safe-Updates Mode (--safe-updates)
• Disabling mysql Auto-Reconnect
• mysql Client Parser Versus Server Parser
Input-Line Editing
mysql supports input-line editing, which enables you to modify the current input line in place or recall
previous input lines. For example, the left-arrow and right-arrow keys move horizontally within the current

input line, and the up-arrow and down-arrow keys move up and down through the set of previously
entered lines. Backspace deletes the character before the cursor and typing new characters enters them
at the cursor position. To enter the line, press Enter.
On Windows, the editing key sequences are the same as supported for command editing in console
windows. On Unix, the key sequences depend on the input library used to build mysql (for example, the
libedit or readline library).
Documentation for the libedit and readline libraries is available online. To change the set of key
sequences permitted by a given input library, define key bindings in the library startup file. This is a file in
your home directory: .editrc for libedit and .inputrc for readline.
For example, in libedit, Control+W deletes everything before the current cursor position and Control
+U deletes the entire line. In readline, Control+W deletes the word before the cursor and Control
+U deletes everything before the current cursor position. If mysql was built using libedit, a user who
prefers the readline behavior for these two keys can put the following lines in the .editrc file (creating
the file if necessary):
bind "^W" ed-delete-prev-word
bind "^U" vi-kill-line-prev
To see the current set of key bindings, temporarily put a line that says only bind at the end of .editrc.
mysql then shows the bindings when it starts.
Unicode Support on Windows
Windows provides APIs based on UTF-16LE for reading from and writing to the console; the mysql client
for Windows is able to use these APIs. The Windows installer creates an item in the MySQL menu named
MySQL command line client - Unicode. This item invokes the mysql client with properties set to
communicate through the console to the MySQL server using Unicode.
To take advantage of this support manually, run mysql within a console that uses a compatible Unicode
font and set the default character set to a Unicode character set that is supported for communication with
the server:
1. Open a console window.
2. Go to the console window properties, select the font tab, and choose Lucida Console or some other
compatible Unicode font. This is necessary because console windows start by default using a DOS
raster font that is inadequate for Unicode.
3. Execute mysql.exe with the --default-character-set=utf8 (or utf8mb4) option. This option
is necessary because utf16le is one of the character sets that cannot be used as the client character
set. See Impermissible Client Character Sets.
With those changes, mysql uses the Windows APIs to communicate with the console using UTF-16LE,
and communicates with the server using UTF-8. (The menu item mentioned previously sets the font and
character set as just described.)
To avoid those steps each time you run mysql, you can create a shortcut that invokes mysql.exe. The
shortcut should set the console font to Lucida Console or some other compatible Unicode font, and pass
the --default-character-set=utf8 (or utf8mb4) option to mysql.exe.
Alternatively, create a shortcut that only sets the console font, and set the character set in the [mysql]
group of your my.ini file:
[mysql]
default-character-set=utf8

Displaying Query Results Vertically
Some query results are much more readable when displayed vertically, instead of in the usual horizontal
table format. Queries can be displayed vertically by terminating the query with \G instead of a semicolon.
For example, longer text values that include newlines often are much easier to read with vertical output:
mysql> SELECT * FROM mails WHERE LENGTH(txt) < 300 LIMIT 300,1\G
*************************** 1. row ***************************
  msg_nro: 3068
     date: 2000-03-01 23:29:50
time_zone: +0200
mail_from: Jones
    reply: jones@example.com
  mail_to: "John Smith" <smith@example.com>
      sbj: UTF-8
      txt: >>>>> "John" == John Smith writes:
John> Hi.  I think this is a good idea.  Is anyone familiar
John> with UTF-8 or Unicode? Otherwise, I'll put this on my
John> TODO list and see what happens.
Yes, please do that.
Regards,
Jones
     file: inbox-jani-1
     hash: 190402944
1 row in set (0.09 sec)
Using Safe-Updates Mode (--safe-updates)
For beginners, a useful startup option is --safe-updates (or --i-am-a-dummy, which has the same
effect). Safe-updates mode is helpful for cases when you might have issued an UPDATE or DELETE
statement but forgotten the WHERE clause indicating which rows to modify. Normally, such statements
update or delete all rows in the table. With --safe-updates, you can modify rows only by specifying
the key values that identify them, or a LIMIT clause, or both. This helps prevent accidents. Safe-updates
mode also restricts SELECT statements that produce (or are estimated to produce) very large result sets.
The --safe-updates option causes mysql to execute the following statement when it connects to
the MySQL server, to set the session values of the sql_safe_updates, sql_select_limit, and
max_join_size system variables:
SET sql_safe_updates=1, sql_select_limit=1000, max_join_size=1000000;
The SET statement affects statement processing as follows:
• Enabling sql_safe_updates causes UPDATE and DELETE statements to produce an error if they do
not specify a key constraint in the WHERE clause, or provide a LIMIT clause, or both. For example:
UPDATE tbl_name SET not_key_column=val WHERE key_column=val;
UPDATE tbl_name SET not_key_column=val LIMIT 1;
• Setting sql_select_limit to 1,000 causes the server to limit all SELECT result sets to 1,000 rows
unless the statement includes a LIMIT clause.
• Setting max_join_size to 1,000,000 causes multiple-table SELECT statements to produce an error if
the server estimates it must examine more than 1,000,000 row combinations.
To specify result set limits different from 1,000 and 1,000,000, you can override the defaults by using the
--select-limit and --max-join-size options when you invoke mysql:

mysql --safe-updates --select-limit=500 --max-join-size=10000
It is possible for UPDATE and DELETE statements to produce an error in safe-updates mode even with a
key specified in the WHERE clause, if the optimizer decides not to use the index on the key column. For
example, if key comparisons require type conversion, the index may not be used (see Section 8.3.1, “How
MySQL Uses Indexes”). Suppose that an indexed string column c1 is compared to a numeric value using
WHERE c1 = 2222. For such comparisons, the string value is converted to a number and the operands
are compared numerically (see Section 12.3, “Type Conversion in Expression Evaluation”), preventing use
of the index. If safe-updates mode is enabled, an error occurs.
Disabling mysql Auto-Reconnect
If the mysql client loses its connection to the server while sending a statement, it immediately and
automatically tries to reconnect once to the server and send the statement again. However, even if mysql
succeeds in reconnecting, your first connection has ended and all your previous session objects and
settings are lost: temporary tables, the autocommit mode, and user-defined and session variables. Also,
any current transaction rolls back. This behavior may be dangerous for you, as in the following example
where the server was shut down and restarted between the first and second statements without you
knowing it:
mysql> SET @a=1;
Query OK, 0 rows affected (0.05 sec)
mysql> INSERT INTO t VALUES(@a);
ERROR 2006: MySQL server has gone away
No connection. Trying to reconnect...
Connection id:    1
Current database: test
Query OK, 1 row affected (1.30 sec)
mysql> SELECT * FROM t;
+------+
| a    |
+------+
| NULL |
+------+
1 row in set (0.05 sec)
The @a user variable has been lost with the connection, and after the reconnection it is undefined. If it is
important to have mysql terminate with an error if the connection has been lost, you can start the mysql
client with the --skip-reconnect option.
For more information about auto-reconnect and its effect on state information when a reconnection occurs,
see Automatic Reconnection Control.
mysql Client Parser Versus Server Parser
The mysql client uses a parser on the client side that is not a duplicate of the complete parser used by
the mysqld server on the server side. This can lead to differences in treatment of certain constructs.
Examples:
• The server parser treats strings delimited by " characters as identifiers rather than as plain strings if the
ANSI_QUOTES SQL mode is enabled.
The mysql client parser does not take the ANSI_QUOTES SQL mode into account. It treats strings
delimited by ", ', and ` characters the same, regardless of whether ANSI_QUOTES is enabled.
• Within /*! ... */ comments, the mysql client parser interprets short-form mysql commands. The
server parser does not interpret them because these commands have no meaning on the server side.

If it is desirable for mysql not to interpret short-form commands within comments, a partial workaround
is to use the --binary-mode option, which causes all mysql commands to be disabled except \C and
\d in noninteractive mode (for input piped to mysql or loaded using the source command).

### 4.5.2 mysqladmin — A MySQL Server Administration Program

mysqladmin is a client for performing administrative operations. You can use it to check the server's
configuration and current status, to create and drop databases, and more.
Invoke mysqladmin like this:
mysqladmin [options] command [command-arg] [command [command-arg]] ...
mysqladmin supports the following commands. Some of the commands take an argument following the
command name.
• create db_name
Create a new database named db_name.
• debug
Tell the server to write debug information to the error log. The connected user must have the SUPER
privilege. Format and content of this information is subject to change.
This includes information about the Event Scheduler. See Section 20.4.5, “Event Scheduler Status”.
• drop db_name
Delete the database named db_name and all its tables.
• extended-status
Display the server status variables and their values.
• flush-hosts
Flush all information in the host cache. See Section 5.1.11.2, “DNS Lookups and the Host Cache”.
• flush-logs
Flush all logs.
• flush-privileges
Reload the grant tables (same as reload).
• flush-status
Clear status variables.
• flush-tables
Flush all tables.
• flush-threads
Flush the thread cache.

• kill id,id,...
Kill server threads. If multiple thread ID values are given, there must be no spaces in the list.
To kill threads belonging to other users, the connected user must have the SUPER privilege.
• old-password new_password
This is like the password command but stores the password using the old (pre-4.1) password-hashing
format. (See Section 6.1.2.4, “Password Hashing in MySQL”.)
• password new_password
Set a new password. This changes the password to new_password for the account that you use with
mysqladmin for connecting to the server. Thus, the next time you invoke mysqladmin (or any other
client program) using the same account, you must specify the new password.
Warning
Setting a password using mysqladmin should be considered insecure. On some
systems, your password becomes visible to system status programs such as ps
that may be invoked by other users to display command lines. MySQL clients
typically overwrite the command-line password argument with zeros during their
initialization sequence. However, there is still a brief interval during which the
value is visible. Also, on some systems this overwriting strategy is ineffective and
the password remains visible to ps. (SystemV Unix systems and perhaps others
are subject to this problem.)
If the new_password value contains spaces or other characters that are special to your command
interpreter, you need to enclose it within quotation marks. On Windows, be sure to use double quotation
marks rather than single quotation marks; single quotation marks are not stripped from the password, but
rather are interpreted as part of the password. For example:
mysqladmin password "my new password"
The new password can be omitted following the password command. In this case, mysqladmin
prompts for the password value, which enables you to avoid specifying the password on the command
line. Omitting the password value should be done only if password is the final command on the
mysqladmin command line. Otherwise, the next argument is taken as the password.
Caution
Do not use this command used if the server was started with the --skip-
grant-tables option. No password change is applied. This is true even if
you precede the password command with flush-privileges on the same
command line to re-enable the grant tables because the flush operation occurs
after you connect. However, you can use mysqladmin flush-privileges
to re-enable the grant table and then use a separate mysqladmin password
command to change the password.
• ping
Check whether the server is available. The return status from mysqladmin is 0 if the server is running,
1 if it is not. This is 0 even in case of an error such as Access denied, because this means that the
server is running but refused the connection, which is different from the server not running.
• processlist

Show a list of active server threads. This is like the output of the SHOW PROCESSLIST statement.
If the --verbose option is given, the output is like that of SHOW FULL PROCESSLIST. (See
Section 13.7.5.30, “SHOW PROCESSLIST Statement”.)
• reload
Reload the grant tables.
• refresh
Flush all tables and close and open log files.
• shutdown
Stop the server.
• start-slave
Start replication on a replica server.
• status
Display a short server status message.
• stop-slave
Stop replication on a replica server.
• variables
Display the server system variables and their values.
• version
Display version information from the server.
All commands can be shortened to any unique prefix. For example:
$> mysqladmin proc stat
+----+-------+-----------+----+---------+------+-------+------------------+
| Id | User  | Host      | db | Command | Time | State | Info             |
+----+-------+-----------+----+---------+------+-------+------------------+
| 51 | jones | localhost |    | Query   | 0    |       | show processlist |
+----+-------+-----------+----+---------+------+-------+------------------+
Uptime: 1473624  Threads: 1  Questions: 39487
Slow queries: 0  Opens: 541  Flush tables: 1
Open tables: 19  Queries per second avg: 0.0268
The mysqladmin status command result displays the following values:
•  Uptime
The number of seconds the MySQL server has been running.
•  Threads
The number of active threads (clients).
•  Questions

The number of questions (queries) from clients since the server was started.
•  Slow queries
The number of queries that have taken more than long_query_time seconds. See Section 5.4.5, “The
Slow Query Log”.
•  Opens
The number of tables the server has opened.
•   Flush tables
The number of flush-*, refresh, and reload commands the server has executed.
•  Open tables
The number of tables that currently are open.
If you execute mysqladmin shutdown when connecting to a local server using a Unix socket file,
mysqladmin waits until the server's process ID file has been removed, to ensure that the server has
stopped properly.
mysqladmin supports the following options, which can be specified on the command line or in the
[mysqladmin] and [client] groups of an option file. For information about option files used by MySQL
programs, see Section 4.2.2.2, “Using Option Files”.
Table 4.11 mysqladmin Options
Option Name
Description
Introduced
--bind-address
Use specified network interface to
connect to MySQL Server
--compress
Compress all information sent
between client and server
--connect-timeout
Number of seconds before
connection timeout
--count
Number of iterations to make for
repeated command execution
--debug
Write debugging log
--debug-check
Print debugging information when
program exits
--debug-info
Print debugging information,
memory, and CPU statistics when
program exits
--default-auth
Authentication plugin to use
--default-character-set
Specify default character set
--defaults-extra-file
Read named option file in addition
to usual option files
--defaults-file
Read only named option file
--defaults-group-suffix
Option group suffix value

Option Name
Description
Introduced
--enable-cleartext-plugin
Enable cleartext authentication
plugin
--force
Continue even if an SQL error
occurs
--help
Display help message and exit
--host
Host on which MySQL server is
located
--login-path
Read login path options
from .mylogin.cnf
--no-beep
Do not beep when errors occur
--no-defaults
Read no option files
--password
Password to use when connecting
to server
--pipe
Connect to server using named
pipe (Windows only)
--plugin-dir
Directory where plugins are
installed
--port
TCP/IP port number for
connection
--print-defaults
Print default options
--protocol
Transport protocol to use
--relative
Show the difference between the
current and previous values when
used with the --sleep option
--secure-auth
Do not send passwords to server
in old (pre-4.1) format
5.6.17
--shared-memory-base-name
Shared-memory name for shared-
memory connections (Windows
only)
--shutdown-timeout
The maximum number of seconds
to wait for server shutdown
--silent
Silent mode
--sleep
Execute commands repeatedly,
sleeping for delay seconds in
between
--socket
Unix socket file or Windows
named pipe to use
--ssl
Enable connection encryption
--ssl-ca
File that contains list of trusted
SSL Certificate Authorities
--ssl-capath
Directory that contains trusted
SSL Certificate Authority
certificate files

Option Name
Description
Introduced
--ssl-cert
File that contains X.509 certificate
--ssl-cipher
Permissible ciphers for connection
encryption
--ssl-crl
File that contains certificate
revocation lists
--ssl-crlpath
Directory that contains certificate
revocation-list files
--ssl-key
File that contains X.509 key
--ssl-mode
Desired security state of
connection to server
5.6.30
--ssl-verify-server-cert
Verify host name against server
certificate Common Name identity
--user
MySQL user name to use when
connecting to server
--verbose
Verbose mode
--version
Display version information and
exit
--vertical
Print query output rows vertically
(one line per column value)
--wait
If the connection cannot be
established, wait and retry instead
of aborting
• --help, -?
Display a help message and exit.
• --bind-address=ip_address
On a computer having multiple network interfaces, use this option to select which interface to use for
connecting to the MySQL server.
• --character-sets-dir=dir_name
The directory where character sets are installed. See Section 10.15, “Character Set Configuration”.
• --compress, -C
Compress all information sent between the client and the server if possible. See Section 4.2.6,
“Connection Compression Control”.
• --connect-timeout=value
The maximum number of seconds before connection timeout. The default value is 43200 (12 hours).
• --count=N, -c N
The number of iterations to make for repeated command execution if the --sleep option is given.

• --debug[=debug_options], -# [debug_options]
Write a debugging log. A typical debug_options string is d:t:o,file_name. The default is d:t:o,/
tmp/mysqladmin.trace.
This option is available only if MySQL was built using WITH_DEBUG. MySQL release binaries provided
by Oracle are not built using this option.
• --debug-check
Print some debugging information when the program exits.
This option is available only if MySQL was built using WITH_DEBUG. MySQL release binaries provided
by Oracle are not built using this option.
• --debug-info
Print debugging information and memory and CPU usage statistics when the program exits.
This option is available only if MySQL was built using WITH_DEBUG. MySQL release binaries provided
by Oracle are not built using this option.
• --default-auth=plugin
A hint about which client-side authentication plugin to use. See Section 6.2.11, “Pluggable
Authentication”.
• --default-character-set=charset_name
Use charset_name as the default character set. See Section 10.15, “Character Set Configuration”.
• --defaults-extra-file=file_name
Read this option file after the global option file but (on Unix) before the user option file. If the file does
not exist or is otherwise inaccessible, an error occurs. If file_name is not an absolute path name, it is
interpreted relative to the current directory.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --defaults-file=file_name
Use only the given option file. If the file does not exist or is otherwise inaccessible, an error occurs. If
file_name is not an absolute path name, it is interpreted relative to the current directory.
Exception: Even with --defaults-file, client programs read .mylogin.cnf.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --defaults-group-suffix=str
Read not only the usual option groups, but also groups with the usual names and a suffix of str. For
example, mysqladmin normally reads the [client] and [mysqladmin] groups. If this option is

given as --defaults-group-suffix=_other, mysqladmin also reads the [client_other] and
[mysqladmin_other] groups.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --enable-cleartext-plugin
Enable the mysql_clear_password cleartext authentication plugin. (See Section 6.4.1.5, “Client-Side
Cleartext Pluggable Authentication”.)
• --force, -f
Do not ask for confirmation for the drop db_name command. With multiple commands, continue even if
an error occurs.
• --host=host_name, -h host_name
Connect to the MySQL server on the given host.
• --login-path=name
Read options from the named login path in the .mylogin.cnf login path file. A “login path” is an
option group containing options that specify which MySQL server to connect to and which account to
authenticate as. To create or modify a login path file, use the mysql_config_editor utility. See
Section 4.6.6, “mysql_config_editor — MySQL Configuration Utility”.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --no-beep, -b
Suppress the warning beep that is emitted by default for errors such as a failure to connect to the server.
• --no-defaults
Do not read any option files. If program startup fails due to reading unknown options from an option file,
--no-defaults can be used to prevent them from being read.
The exception is that the .mylogin.cnf file is read in all cases, if it exists. This permits passwords to
be specified in a safer way than on the command line even when --no-defaults is used. To create
.mylogin.cnf, use the mysql_config_editor utility. See Section 4.6.6, “mysql_config_editor —
MySQL Configuration Utility”.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.

• --password[=password], -p[password]
The password of the MySQL account used for connecting to the server. The password value is optional.
If not given, mysqladmin prompts for one. If given, there must be no space between --password= or
-p and the password following it. If no password option is specified, the default is to send no password.
Specifying a password on the command line should be considered insecure. To avoid giving the
password on the command line, use an option file. See Section 6.1.2.1, “End-User Guidelines for
Password Security”.
To explicitly specify that there is no password and that mysqladmin should not prompt for one, use the
--skip-password option.
• --pipe, -W
On Windows, connect to the server using a named pipe. This option applies only if the server was
started with the named_pipe system variable enabled to support named-pipe connections. In
addition, the user making the connection must be a member of the Windows group specified by the
named_pipe_full_access_group system variable.
• --plugin-dir=dir_name
The directory in which to look for plugins. Specify this option if the --default-auth option is used
to specify an authentication plugin but mysqladmin does not find it. See Section 6.2.11, “Pluggable
Authentication”.
• --port=port_num, -P port_num
For TCP/IP connections, the port number to use.
• --print-defaults
Print the program name and all options that it gets from option files.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --protocol={TCP|SOCKET|PIPE|MEMORY}
The transport protocol to use for connecting to the server. It is useful when the other connection
parameters normally result in use of a protocol other than the one you want. For details on the
permissible values, see Section 4.2.5, “Connection Transport Protocols”.
• --relative, -r
Show the difference between the current and previous values when used with the --sleep option. This
option works only with the extended-status command.
• --secure-auth
Do not send passwords to the server in old (pre-4.1) format. This prevents connections except for
servers that use the newer password format. This option is enabled by default; use --skip-secure-
auth to disable it. This option was added in MySQL 5.6.17.
Note
Passwords that use the pre-4.1 hashing method are less secure than passwords
that use the native password hashing method and should be avoided. Pre-4.1

passwords are deprecated; expect support for them to be removed in a future
MySQL release. For account upgrade instructions, see Section 6.4.1.3, “Migrating
Away from Pre-4.1 Password Hashing and the mysql_old_password Plugin”.
Note
This option is deprecated; expect it to be removed in a future release. As of
MySQL 5.7.5, it is always enabled and attempting to disable it produces an error.
• --shared-memory-base-name=name
On Windows, the shared-memory name to use for connections made using shared memory to a local
server. The default value is MYSQL. The shared-memory name is case-sensitive.
This option applies only if the server was started with the shared_memory system variable enabled to
support shared-memory connections.
• --shutdown-timeout=value
The maximum number of seconds to wait for server shutdown. The default value is 3600 (1 hour).
• --silent, -s
Exit silently if a connection to the server cannot be established.
• --sleep=delay, -i delay
Execute commands repeatedly, sleeping for delay seconds in between. The --count option
determines the number of iterations. If --count is not given, mysqladmin executes commands
indefinitely until interrupted.
• --socket=path, -S path
For connections to localhost, the Unix socket file to use, or, on Windows, the name of the named pipe
to use.
On Windows, this option applies only if the server was started with the named_pipe system variable
enabled to support named-pipe connections. In addition, the user making the connection must be a
member of the Windows group specified by the named_pipe_full_access_group system variable.
• --ssl*
Options that begin with --ssl specify whether to connect to the server using encryption and indicate
where to find SSL keys and certificates. See Command Options for Encrypted Connections.
• --user=user_name, -u user_name
The user name of the MySQL account to use for connecting to the server.
• --verbose, -v
Verbose mode. Print more information about what the program does.
• --version, -V
Display version information and exit.
• --vertical, -E

Print output vertically. This is similar to --relative, but prints output vertically.
• --wait[=count], -w[count]
If the connection cannot be established, wait and retry instead of aborting. If a count value is given, it
indicates the number of times to retry. The default is one time.

### 4.5.3 mysqlcheck — A Table Maintenance Program

The mysqlcheck client performs table maintenance: It checks, repairs, optimizes, or analyzes tables.
Each table is locked and therefore unavailable to other sessions while it is being processed, although
for check operations, the table is locked with a READ lock only (see Section 13.3.5, “LOCK TABLES and
UNLOCK TABLES Statements”, for more information about READ and WRITE locks). Table maintenance
operations can be time-consuming, particularly for large tables. If you use the --databases or --all-
databases option to process all tables in one or more databases, an invocation of mysqlcheck might
take a long time. (This is also true for the MySQL upgrade procedure if it determines that table checking is
needed because it processes tables the same way.)
mysqlcheck is similar in function to myisamchk, but works differently. The main operational difference is
that mysqlcheck must be used when the mysqld server is running, whereas myisamchk should be used
when it is not. The benefit of using mysqlcheck is that you do not have to stop the server to perform table
maintenance.
mysqlcheck uses the SQL statements CHECK TABLE, REPAIR TABLE, ANALYZE TABLE, and
OPTIMIZE TABLE in a convenient way for the user. It determines which statements to use for the
operation you want to perform, and then sends the statements to the server to be executed. For details
about which storage engines each statement works with, see the descriptions for those statements in
Section 13.7.2, “Table Maintenance Statements”.
The MyISAM storage engine supports all four maintenance operations, so mysqlcheck can be used to
perform any of them on MyISAM tables. Other storage engines do not necessarily support all operations. In
such cases, an error message is displayed. For example, if test.t is a MEMORY table, an attempt to check
it produces this result:
$> mysqlcheck test t
test.t
note     : The storage engine for the table doesn't support check
If mysqlcheck is unable to repair a table, see Section 2.11.10, “Rebuilding or Repairing Tables or
Indexes” for manual table repair strategies. This is the case, for example, for InnoDB tables, which can be
checked with CHECK TABLE, but not repaired with REPAIR TABLE.
Caution
It is best to make a backup of a table before performing a table repair operation;
under some circumstances the operation might cause data loss. Possible causes
include but are not limited to file system errors.
There are three general ways to invoke mysqlcheck:
mysqlcheck [options] db_name [tbl_name ...]
mysqlcheck [options] --databases db_name ...
mysqlcheck [options] --all-databases
If you do not name any tables following db_name or if you use the --databases or --all-databases
option, entire databases are checked.

mysqlcheck has a special feature compared to other client programs. The default behavior of checking
tables (--check) can be changed by renaming the binary. If you want to have a tool that repairs tables by
default, you should just make a copy of mysqlcheck named mysqlrepair, or make a symbolic link to
mysqlcheck named mysqlrepair. If you invoke mysqlrepair, it repairs tables.
The names shown in the following table can be used to change mysqlcheck default behavior.
Command
Meaning
mysqlrepair
The default option is --repair
mysqlanalyze
The default option is --analyze
mysqloptimize
The default option is --optimize
mysqlcheck supports the following options, which can be specified on the command line or in the
[mysqlcheck] and [client] groups of an option file. For information about option files used by MySQL
programs, see Section 4.2.2.2, “Using Option Files”.
Table 4.12 mysqlcheck Options
Option Name
Description
Introduced
--all-databases
Check all tables in all databases
--all-in-1
Execute a single statement for
each database that names all the
tables from that database
--analyze
Analyze the tables
--auto-repair
If a checked table is corrupted,
automatically fix it
--bind-address
Use specified network interface to
connect to MySQL Server
--character-sets-dir
Directory where character sets are
installed
--check
Check the tables for errors
--check-only-changed
Check only tables that have
changed since the last check
--check-upgrade
Invoke CHECK TABLE with the
FOR UPGRADE option
--compress
Compress all information sent
between client and server
--databases
Interpret all arguments as
database names
--debug
Write debugging log
--debug-check
Print debugging information when
program exits
--debug-info
Print debugging information,
memory, and CPU statistics when
program exits
--default-auth
Authentication plugin to use
--default-character-set
Specify default character set

Option Name
Description
Introduced
--defaults-extra-file
Read named option file in addition
to usual option files
--defaults-file
Read only named option file
--defaults-group-suffix
Option group suffix value
--enable-cleartext-plugin
Enable cleartext authentication
plugin
5.6.28
--extended
Check and repair tables
--fast
Check only tables that have not
been closed properly
--fix-db-names
Convert database names to 5.1
format
--fix-table-names
Convert table names to 5.1 format
--force
Continue even if an SQL error
occurs
--help
Display help message and exit
--host
Host on which MySQL server is
located
--login-path
Read login path options
from .mylogin.cnf
--medium-check
Do a check that is faster than an --
extended operation
--no-defaults
Read no option files
--optimize
Optimize the tables
--password
Password to use when connecting
to server
--pipe
Connect to server using named
pipe (Windows only)
--plugin-dir
Directory where plugins are
installed
--port
TCP/IP port number for
connection
--print-defaults
Print default options
--protocol
Transport protocol to use
--quick
The fastest method of checking
--repair
Perform a repair that can fix
almost anything except unique
keys that are not unique
--secure-auth
Do not send passwords to server
in old (pre-4.1) format
5.6.17
--shared-memory-base-name
Shared-memory name for shared-
memory connections (Windows
only)

Option Name
Description
Introduced
--silent
Silent mode
--skip-database
Omit this database from
performed operations
5.6.11
--socket
Unix socket file or Windows
named pipe to use
--ssl
Enable connection encryption
--ssl-ca
File that contains list of trusted
SSL Certificate Authorities
--ssl-capath
Directory that contains trusted
SSL Certificate Authority
certificate files
--ssl-cert
File that contains X.509 certificate
--ssl-cipher
Permissible ciphers for connection
encryption
--ssl-crl
File that contains certificate
revocation lists
--ssl-crlpath
Directory that contains certificate
revocation-list files
--ssl-key
File that contains X.509 key
--ssl-mode
Desired security state of
connection to server
5.6.30
--ssl-verify-server-cert
Verify host name against server
certificate Common Name identity
--tables
Overrides the --databases or -B
option
--use-frm
For repair operations on MyISAM
tables
--user
MySQL user name to use when
connecting to server
--verbose
Verbose mode
--version
Display version information and
exit
--write-binlog
Log ANALYZE, OPTIMIZE,
REPAIR statements to binary
log. --skip-write-binlog adds
NO_WRITE_TO_BINLOG to
these statements
• --help, -?
Display a help message and exit.
• --all-databases, -A
Check all tables in all databases. This is the same as using the --databases option and naming all the
databases on the command line, except that the INFORMATION_SCHEMA and performance_schema

databases are not checked. They can be checked by explicitly naming them with the --databases
option.
• --all-in-1, -1
Instead of issuing a statement for each table, execute a single statement for each database that names
all the tables from that database to be processed.
• --analyze, -a
Analyze the tables.
• --auto-repair
If a checked table is corrupted, automatically fix it. Any necessary repairs are done after all tables have
been checked.
• --bind-address=ip_address
On a computer having multiple network interfaces, use this option to select which interface to use for
connecting to the MySQL server.
• --character-sets-dir=dir_name
The directory where character sets are installed. See Section 10.15, “Character Set Configuration”.
• --check, -c
Check the tables for errors. This is the default operation.
• --check-only-changed, -C
Check only tables that have changed since the last check or that have not been closed properly.
• --check-upgrade, -g
Invoke CHECK TABLE with the FOR UPGRADE option to check tables for incompatibilities with the current
version of the server. This option automatically enables the --fix-db-names and --fix-table-
names options.
• --compress
Compress all information sent between the client and the server if possible. See Section 4.2.6,
“Connection Compression Control”.
• --databases, -B
Process all tables in the named databases. Normally, mysqlcheck treats the first name argument on
the command line as a database name and any following names as table names. With this option, it
treats all name arguments as database names.
• --debug[=debug_options], -# [debug_options]
Write a debugging log. A typical debug_options string is d:t:o,file_name. The default is d:t:o.
This option is available only if MySQL was built using WITH_DEBUG. MySQL release binaries provided
by Oracle are not built using this option.
• --debug-check

Print some debugging information when the program exits.
This option is available only if MySQL was built using WITH_DEBUG. MySQL release binaries provided
by Oracle are not built using this option.
• --debug-info
Print debugging information and memory and CPU usage statistics when the program exits.
This option is available only if MySQL was built using WITH_DEBUG. MySQL release binaries provided
by Oracle are not built using this option.
• --default-character-set=charset_name
Use charset_name as the default character set. See Section 10.15, “Character Set Configuration”.
• --defaults-extra-file=file_name
Read this option file after the global option file but (on Unix) before the user option file. If the file does
not exist or is otherwise inaccessible, an error occurs. If file_name is not an absolute path name, it is
interpreted relative to the current directory.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --defaults-file=file_name
Use only the given option file. If the file does not exist or is otherwise inaccessible, an error occurs. If
file_name is not an absolute path name, it is interpreted relative to the current directory.
Exception: Even with --defaults-file, client programs read .mylogin.cnf.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --defaults-group-suffix=str
Read not only the usual option groups, but also groups with the usual names and a suffix of str. For
example, mysqlcheck normally reads the [client] and [mysqlcheck] groups. If this option is
given as --defaults-group-suffix=_other, mysqlcheck also reads the [client_other] and
[mysqlcheck_other] groups.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --extended, -e
If you are using this option to check tables, it ensures that they are 100% consistent but takes a long
time.
If you are using this option to repair tables, it runs an extended repair that may not only take a long time
to execute, but may produce a lot of garbage rows also!
• --default-auth=plugin
A hint about which client-side authentication plugin to use. See Section 6.2.11, “Pluggable
Authentication”.

• --enable-cleartext-plugin
Enable the mysql_clear_password cleartext authentication plugin. (See Section 6.4.1.5, “Client-Side
Cleartext Pluggable Authentication”.)
This option was added in MySQL 5.6.28.
• --fast, -F
Check only tables that have not been closed properly.
• --fix-db-names
Convert database names to 5.1 format. Only database names that contain special characters are
affected.
• --fix-table-names
Convert table names to 5.1 format. Only table names that contain special characters are affected. This
option also applies to views.
• --force, -f
Continue even if an SQL error occurs.
• --host=host_name, -h host_name
Connect to the MySQL server on the given host.
• --login-path=name
Read options from the named login path in the .mylogin.cnf login path file. A “login path” is an
option group containing options that specify which MySQL server to connect to and which account to
authenticate as. To create or modify a login path file, use the mysql_config_editor utility. See
Section 4.6.6, “mysql_config_editor — MySQL Configuration Utility”.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --medium-check, -m
Do a check that is faster than an --extended operation. This finds only 99.99% of all errors, which
should be good enough in most cases.
• --no-defaults
Do not read any option files. If program startup fails due to reading unknown options from an option file,
--no-defaults can be used to prevent them from being read.
The exception is that the .mylogin.cnf file is read in all cases, if it exists. This permits passwords to
be specified in a safer way than on the command line even when --no-defaults is used. To create
.mylogin.cnf, use the mysql_config_editor utility. See Section 4.6.6, “mysql_config_editor —
MySQL Configuration Utility”.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --optimize, -o

Optimize the tables.
• --password[=password], -p[password]
The password of the MySQL account used for connecting to the server. The password value is optional.
If not given, mysqlcheck prompts for one. If given, there must be no space between --password= or
-p and the password following it. If no password option is specified, the default is to send no password.
Specifying a password on the command line should be considered insecure. To avoid giving the
password on the command line, use an option file. See Section 6.1.2.1, “End-User Guidelines for
Password Security”.
To explicitly specify that there is no password and that mysqlcheck should not prompt for one, use the
--skip-password option.
• --pipe, -W
On Windows, connect to the server using a named pipe. This option applies only if the server was
started with the named_pipe system variable enabled to support named-pipe connections. In
addition, the user making the connection must be a member of the Windows group specified by the
named_pipe_full_access_group system variable.
• --plugin-dir=dir_name
The directory in which to look for plugins. Specify this option if the --default-auth option is used
to specify an authentication plugin but mysqlcheck does not find it. See Section 6.2.11, “Pluggable
Authentication”.
• --port=port_num, -P port_num
For TCP/IP connections, the port number to use.
• --print-defaults
Print the program name and all options that it gets from option files.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --protocol={TCP|SOCKET|PIPE|MEMORY}
The transport protocol to use for connecting to the server. It is useful when the other connection
parameters normally result in use of a protocol other than the one you want. For details on the
permissible values, see Section 4.2.5, “Connection Transport Protocols”.
• --quick, -q
If you are using this option to check tables, it prevents the check from scanning the rows to check for
incorrect links. This is the fastest check method.
If you are using this option to repair tables, it tries to repair only the index tree. This is the fastest repair
method.
• --repair, -r
Perform a repair that can fix almost anything except unique keys that are not unique.
• --secure-auth

Do not send passwords to the server in old (pre-4.1) format. This prevents connections except for
servers that use the newer password format. This option is enabled by default; use --skip-secure-
auth to disable it. This option was added in MySQL 5.6.17.
Note
Passwords that use the pre-4.1 hashing method are less secure than passwords
that use the native password hashing method and should be avoided. Pre-4.1
passwords are deprecated; expect support for them to be removed in a future
MySQL release. For account upgrade instructions, see Section 6.4.1.3, “Migrating
Away from Pre-4.1 Password Hashing and the mysql_old_password Plugin”.
Note
This option is deprecated; expect support for it to be removed in a future release.
As of MySQL 5.7.5, it is always enabled and attempting to disable it produces an
error.
• --shared-memory-base-name=name
On Windows, the shared-memory name to use for connections made using shared memory to a local
server. The default value is MYSQL. The shared-memory name is case-sensitive.
This option applies only if the server was started with the shared_memory system variable enabled to
support shared-memory connections.
• --silent, -s
Silent mode. Print only error messages.
• --skip-database=db_name
Do not include the named database (case-sensitive) in the operations performed by mysqlcheck. This
option was added in MySQL 5.6.11.
• --socket=path, -S path
For connections to localhost, the Unix socket file to use, or, on Windows, the name of the named pipe
to use.
On Windows, this option applies only if the server was started with the named_pipe system variable
enabled to support named-pipe connections. In addition, the user making the connection must be a
member of the Windows group specified by the named_pipe_full_access_group system variable.
• --ssl*
Options that begin with --ssl specify whether to connect to the server using encryption and indicate
where to find SSL keys and certificates. See Command Options for Encrypted Connections.
• --tables
Override the --databases or -B option. All name arguments following the option are regarded as table
names.

• --use-frm
For repair operations on MyISAM tables, get the table structure from the .frm file so that the table can
be repaired even if the .MYI header is corrupted.
• --user=user_name, -u user_name
The user name of the MySQL account to use for connecting to the server.
• --verbose, -v
Verbose mode. Print information about the various stages of program operation.
• --version, -V
Display version information and exit.
• --write-binlog
This option is enabled by default, so that ANALYZE TABLE, OPTIMIZE TABLE, and REPAIR TABLE
statements generated by mysqlcheck are written to the binary log. Use --skip-write-binlog to
cause NO_WRITE_TO_BINLOG to be added to the statements so that they are not logged. Use the --
skip-write-binlog when these statements should not be sent to replicas or run when using the
binary logs for recovery from backup.

### 4.5.4 mysqldump — A Database Backup Program

The mysqldump client utility performs logical backups, producing a set of SQL statements that can be
executed to reproduce the original database object definitions and table data. It dumps one or more
MySQL databases for backup or transfer to another SQL server. The mysqldump command can also
generate output in CSV, other delimited text, or XML format.
• Performance and Scalability Considerations
• Invocation Syntax
• Option Syntax - Alphabetical Summary
• Connection Options
• Option-File Options
• DDL Options
• Debug Options
• Help Options
• Internationalization Options
• Replication Options
• Format Options
• Filtering Options
• Performance Options
• Transactional Options
• Option Groups

• Examples
• Restrictions
mysqldump requires at least the SELECT privilege for dumped tables, SHOW VIEW for dumped views,
TRIGGER for dumped triggers, LOCK TABLES if the --single-transaction option is not used, and (as
of MySQL 5.6.49) PROCESS if the --no-tablespaces option is not used. Certain options might require
other privileges as noted in the option descriptions.
To reload a dump file, you must have the privileges required to execute the statements that it contains,
such as the appropriate CREATE privileges for objects created by those statements.
mysqldump output can include ALTER DATABASE statements that change the database collation. These
may be used when dumping stored programs to preserve their character encodings. To reload a dump file
containing such statements, the ALTER privilege for the affected database is required.
Note
A dump made using PowerShell on Windows with output redirection creates a file
that has UTF-16 encoding:
mysqldump [options] > dump.sql
However, UTF-16 is not permitted as a connection character set (see Impermissible
Client Character Sets), so the dump file cannot be loaded correctly. To work around
this issue, use the --result-file option, which creates the output in ASCII
format:
mysqldump [options] --result-file=dump.sql
Performance and Scalability Considerations
mysqldump advantages include the convenience and flexibility of viewing or even editing the output before
restoring. You can clone databases for development and DBA work, or produce slight variations of an
existing database for testing. It is not intended as a fast or scalable solution for backing up substantial
amounts of data. With large data sizes, even if the backup step takes a reasonable time, restoring the data
can be very slow because replaying the SQL statements involves disk I/O for insertion, index creation, and
so on.
For large-scale backup and restore, a physical backup is more appropriate, to copy the data files in their
original format that can be restored quickly:
• If your tables are primarily InnoDB tables, or if you have a mix of InnoDB and MyISAM tables, consider
using the mysqlbackup command of the MySQL Enterprise Backup product. (Available as part of the
Enterprise subscription.) It provides the best performance for InnoDB backups with minimal disruption; it
can also back up tables from MyISAM and other storage engines; and it provides a number of convenient
options to accommodate different backup scenarios. See Section 24.2, “MySQL Enterprise Backup
Overview”.
• If your tables are primarily MyISAM tables, consider using the mysqlhotcopy instead, for better
performance than mysqldump of backup and restore operations. See Section 4.6.10, “mysqlhotcopy —
A Database Backup Program”.
mysqldump can retrieve and dump table contents row by row, or it can retrieve the entire content from a
table and buffer it in memory before dumping it. Buffering in memory can be a problem if you are dumping
large tables. To dump tables row by row, use the --quick option (or --opt, which enables --quick).
The --opt option (and hence --quick) is enabled by default, so to enable memory buffering, use --
skip-quick.

If you are using a recent version of mysqldump to generate a dump to be reloaded into a very old MySQL
server, use the --skip-opt option instead of the --opt or --extended-insert option.
For additional information about mysqldump, see Section 7.4, “Using mysqldump for Backups”.
Invocation Syntax
There are in general three ways to use mysqldump—in order to dump a set of one or more tables, a set of
one or more complete databases, or an entire MySQL server—as shown here:
mysqldump [options] db_name [tbl_name ...]
mysqldump [options] --databases db_name ...
mysqldump [options] --all-databases
To dump entire databases, do not name any tables following db_name, or use the --databases or --
all-databases option.
To see a list of the options your version of mysqldump supports, issue the command mysqldump --
help.
Option Syntax - Alphabetical Summary
mysqldump supports the following options, which can be specified on the command line or in the
[mysqldump] and [client] groups of an option file. For information about option files used by MySQL
programs, see Section 4.2.2.2, “Using Option Files”.
Table 4.13 mysqldump Options
Option Name
Description
Introduced
--add-drop-database
Add DROP DATABASE statement
before each CREATE DATABASE
statement
--add-drop-table
Add DROP TABLE statement
before each CREATE TABLE
statement
--add-drop-trigger
Add DROP TRIGGER statement
before each CREATE TRIGGER
statement
--add-locks
Surround each table dump with
LOCK TABLES and UNLOCK
TABLES statements
--all-databases
Dump all tables in all databases
--allow-keywords
Allow creation of column names
that are keywords
--apply-slave-statements
Include STOP SLAVE prior to
CHANGE MASTER statement and
START SLAVE at end of output
--bind-address
Use specified network interface to
connect to MySQL Server
--character-sets-dir
Directory where character sets are
installed
--comments
Add comments to dump file
--compact
Produce more compact output

Option Name
Description
Introduced
--compatible
Produce output that is more
compatible with other database
systems or with older MySQL
servers
--complete-insert
Use complete INSERT statements
that include column names
--compress
Compress all information sent
between client and server
--create-options
Include all MySQL-specific table
options in CREATE TABLE
statements
--databases
Interpret all name arguments as
database names
--debug
Write debugging log
--debug-check
Print debugging information when
program exits
--debug-info
Print debugging information,
memory, and CPU statistics when
program exits
--default-auth
Authentication plugin to use
--default-character-set
Specify default character set
--defaults-extra-file
Read named option file in addition
to usual option files
--defaults-file
Read only named option file
--defaults-group-suffix
Option group suffix value
--delayed-insert
Write INSERT DELAYED
statements rather than INSERT
statements
--delete-master-logs
On a replication source server,
delete the binary logs after
performing the dump operation
--disable-keys
For each table, surround INSERT
statements with statements to
disable and enable keys
--dump-date
Include dump date as "Dump
completed on" comment if --
comments is given
--dump-slave
Include CHANGE MASTER
statement that lists binary log
coordinates of replica's source
--enable-cleartext-plugin
Enable cleartext authentication
plugin
5.6.28
--events
Dump events from dumped
databases

Option Name
Description
Introduced
--extended-insert
Use multiple-row INSERT syntax
--fields-enclosed-by
This option is used with the --tab
option and has the same meaning
as the corresponding clause for
LOAD DATA
--fields-escaped-by
This option is used with the --tab
option and has the same meaning
as the corresponding clause for
LOAD DATA
--fields-optionally-enclosed-by
This option is used with the --tab
option and has the same meaning
as the corresponding clause for
LOAD DATA
--fields-terminated-by
This option is used with the --tab
option and has the same meaning
as the corresponding clause for
LOAD DATA
--flush-logs
Flush MySQL server log files
before starting dump
--flush-privileges
Emit a FLUSH PRIVILEGES
statement after dumping mysql
database
--force
Continue even if an SQL error
occurs during a table dump
--help
Display help message and exit
--hex-blob
Dump binary columns using
hexadecimal notation
--host
Host on which MySQL server is
located
--ignore-table
Do not dump given table
--include-master-host-port
Include MASTER_HOST/
MASTER_PORT options in
CHANGE MASTER statement
produced with --dump-slave
--insert-ignore
Write INSERT IGNORE rather
than INSERT statements
--lines-terminated-by
This option is used with the --tab
option and has the same meaning
as the corresponding clause for
LOAD DATA
--lock-all-tables
Lock all tables across all
databases
--lock-tables
Lock all tables before dumping
them

Option Name
Description
Introduced
--log-error
Append warnings and errors to
named file
--login-path
Read login path options
from .mylogin.cnf
--master-data
Write the binary log file name and
position to the output
--max-allowed-packet
Maximum packet length to send to
or receive from server
--net-buffer-length
Buffer size for TCP/IP and socket
communication
--no-autocommit
Enclose the INSERT statements
for each dumped table within SET
autocommit = 0 and COMMIT
statements
--no-create-db
Do not write CREATE DATABASE
statements
--no-create-info
Do not write CREATE TABLE
statements that re-create each
dumped table
--no-data
Do not dump table contents
--no-defaults
Read no option files
--no-set-names
Same as --skip-set-charset
--no-tablespaces
Do not write any CREATE
LOGFILE GROUP or CREATE
TABLESPACE statements in
output
--opt
Shorthand for --add-drop-table
--add-locks --create-options --
disable-keys --extended-insert --
lock-tables --quick --set-charset
--order-by-primary
Dump each table's rows sorted
by its primary key, or by its first
unique index
--password
Password to use when connecting
to server
--pipe
Connect to server using named
pipe (Windows only)
--plugin-dir
Directory where plugins are
installed
--port
TCP/IP port number for
connection
--print-defaults
Print default options
--protocol
Transport protocol to use

Option Name
Description
Introduced
--quick
Retrieve rows for a table from the
server a row at a time
--quote-names
Quote identifiers within backtick
characters
--replace
Write REPLACE statements rather
than INSERT statements
--result-file
Direct output to a given file
--routines
Dump stored routines (procedures
and functions) from dumped
databases
--secure-auth
Do not send passwords to server
in old (pre-4.1) format
5.6.17
--set-charset
Add SET NAMES
default_character_set to output
--set-gtid-purged
Whether to add SET
@@GLOBAL.GTID_PURGED to
output
--shared-memory-base-name
Shared-memory name for shared-
memory connections (Windows
only)
--single-transaction
Issue a BEGIN SQL statement
before dumping data from server
--skip-add-drop-table
Do not add a DROP TABLE
statement before each CREATE
TABLE statement
--skip-add-locks
Do not add locks
--skip-comments
Do not add comments to dump file
--skip-compact
Do not produce more compact
output
--skip-disable-keys
Do not disable keys
--skip-extended-insert
Turn off extended-insert
--skip-opt
Turn off options set by --opt
--skip-quick
Do not retrieve rows for a table
from the server a row at a time
--skip-quote-names
Do not quote identifiers
--skip-set-charset
Do not write SET NAMES
statement
--skip-triggers
Do not dump triggers
--skip-tz-utc
Turn off tz-utc
--socket
Unix socket file or Windows
named pipe to use
--ssl
Enable connection encryption

Option Name
Description
Introduced
--ssl-ca
File that contains list of trusted
SSL Certificate Authorities
--ssl-capath
Directory that contains trusted
SSL Certificate Authority
certificate files
--ssl-cert
File that contains X.509 certificate
--ssl-cipher
Permissible ciphers for connection
encryption
--ssl-crl
File that contains certificate
revocation lists
--ssl-crlpath
Directory that contains certificate
revocation-list files
--ssl-key
File that contains X.509 key
--ssl-mode
Desired security state of
connection to server
5.6.30
--ssl-verify-server-cert
Verify host name against server
certificate Common Name identity
--tab
Produce tab-separated data files
--tables
Override --databases or -B option
--triggers
Dump triggers for each dumped
table
--tz-utc
Add SET TIME_ZONE='+00:00' to
dump file
--user
MySQL user name to use when
connecting to server
--verbose
Verbose mode
--version
Display version information and
exit
--where
Dump only rows selected by given
WHERE condition
--xml
Produce XML output
Connection Options
The mysqldump command logs into a MySQL server to extract information. The following options specify
how to connect to the MySQL server, either on the same machine or a remote system.
• --bind-address=ip_address
On a computer having multiple network interfaces, use this option to select which interface to use for
connecting to the MySQL server.
• --compress, -C
Compress all information sent between the client and the server if possible. See Section 4.2.6,
“Connection Compression Control”.

• --default-auth=plugin
A hint about which client-side authentication plugin to use. See Section 6.2.11, “Pluggable
Authentication”.
• --enable-cleartext-plugin
Enable the mysql_clear_password cleartext authentication plugin. (See Section 6.4.1.5, “Client-Side
Cleartext Pluggable Authentication”.)
This option was added in MySQL 5.6.28.
• --host=host_name, -h host_name
Dump data from the MySQL server on the given host. The default host is localhost.
• --login-path=name
Read options from the named login path in the .mylogin.cnf login path file. A “login path” is an
option group containing options that specify which MySQL server to connect to and which account to
authenticate as. To create or modify a login path file, use the mysql_config_editor utility. See
Section 4.6.6, “mysql_config_editor — MySQL Configuration Utility”.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --password[=password], -p[password]
The password of the MySQL account used for connecting to the server. The password value is optional.
If not given, mysqldump prompts for one. If given, there must be no space between --password= or -
p and the password following it. If no password option is specified, the default is to send no password.
Specifying a password on the command line should be considered insecure. To avoid giving the
password on the command line, use an option file. See Section 6.1.2.1, “End-User Guidelines for
Password Security”.
To explicitly specify that there is no password and that mysqldump should not prompt for one, use the
--skip-password option.
• --pipe, -W
On Windows, connect to the server using a named pipe. This option applies only if the server was
started with the named_pipe system variable enabled to support named-pipe connections. In
addition, the user making the connection must be a member of the Windows group specified by the
named_pipe_full_access_group system variable.
• --plugin-dir=dir_name
The directory in which to look for plugins. Specify this option if the --default-auth option is used
to specify an authentication plugin but mysqldump does not find it. See Section 6.2.11, “Pluggable
Authentication”.
• --port=port_num, -P port_num
For TCP/IP connections, the port number to use.

• --protocol={TCP|SOCKET|PIPE|MEMORY}
The transport protocol to use for connecting to the server. It is useful when the other connection
parameters normally result in use of a protocol other than the one you want. For details on the
permissible values, see Section 4.2.5, “Connection Transport Protocols”.
• --secure-auth
Do not send passwords to the server in old (pre-4.1) format. This prevents connections except for
servers that use the newer password format. This option is enabled by default; use --skip-secure-
auth to disable it. This option was added in MySQL 5.6.17.
Note
Passwords that use the pre-4.1 hashing method are less secure than passwords
that use the native password hashing method and should be avoided. Pre-4.1
passwords are deprecated; expect support for them to be removed in a future
MySQL release. For account upgrade instructions, see Section 6.4.1.3, “Migrating
Away from Pre-4.1 Password Hashing and the mysql_old_password Plugin”.
Note
This option is deprecated; expect it to be removed in a future release. As of
MySQL 5.7.5, it is always enabled and attempting to disable it produces an error.
• --socket=path, -S path
For connections to localhost, the Unix socket file to use, or, on Windows, the name of the named pipe
to use.
On Windows, this option applies only if the server was started with the named_pipe system variable
enabled to support named-pipe connections. In addition, the user making the connection must be a
member of the Windows group specified by the named_pipe_full_access_group system variable.
• --ssl*
Options that begin with --ssl specify whether to connect to the server using encryption and indicate
where to find SSL keys and certificates. See Command Options for Encrypted Connections.
• --user=user_name, -u user_name
The user name of the MySQL account to use for connecting to the server.
Option-File Options
These options are used to control which option files to read.
• --defaults-extra-file=file_name
Read this option file after the global option file but (on Unix) before the user option file. If the file does
not exist or is otherwise inaccessible, an error occurs. If file_name is not an absolute path name, it is
interpreted relative to the current directory.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --defaults-file=file_name

Use only the given option file. If the file does not exist or is otherwise inaccessible, an error occurs. If
file_name is not an absolute path name, it is interpreted relative to the current directory.
Exception: Even with --defaults-file, client programs read .mylogin.cnf.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --defaults-group-suffix=str
Read not only the usual option groups, but also groups with the usual names and a suffix of str.
For example, mysqldump normally reads the [client] and [mysqldump] groups. If this option is
given as --defaults-group-suffix=_other, mysqldump also reads the [client_other] and
[mysqldump_other] groups.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --no-defaults
Do not read any option files. If program startup fails due to reading unknown options from an option file,
--no-defaults can be used to prevent them from being read.
The exception is that the .mylogin.cnf file is read in all cases, if it exists. This permits passwords to
be specified in a safer way than on the command line even when --no-defaults is used. To create
.mylogin.cnf, use the mysql_config_editor utility. See Section 4.6.6, “mysql_config_editor —
MySQL Configuration Utility”.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --print-defaults
Print the program name and all options that it gets from option files.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
DDL Options
Usage scenarios for mysqldump include setting up an entire new MySQL instance (including database
tables), and replacing data inside an existing instance with existing databases and tables. The following
options let you specify which things to tear down and set up when restoring a dump, by encoding various
DDL statements within the dump file.
• --add-drop-database
Write a DROP DATABASE statement before each CREATE DATABASE statement. This option is typically
used in conjunction with the --all-databases or --databases option because no CREATE
DATABASE statements are written unless one of those options is specified.
• --add-drop-table
Write a DROP TABLE statement before each CREATE TABLE statement.
• --add-drop-trigger

Write a DROP TRIGGER statement before each CREATE TRIGGER statement.
• --all-tablespaces, -Y
Adds to a table dump all SQL statements needed to create any tablespaces used by an NDB table. This
information is not otherwise included in the output from mysqldump. This option is currently relevant
only to NDB Cluster tables.
• --no-create-db, -n
Suppress the CREATE DATABASE statements that are otherwise included in the output if the --
databases or --all-databases option is given.
• --no-create-info, -t
Do not write CREATE TABLE statements that create each dumped table.
Note
This option does not exclude statements creating log file groups or tablespaces
from mysqldump output; however, you can use the --no-tablespaces option
for this purpose.
• --no-tablespaces, -y
This option suppresses all CREATE LOGFILE GROUP and CREATE TABLESPACE statements in the
output of mysqldump.
• --replace
Write REPLACE statements rather than INSERT statements.
Debug Options
The following options print debugging information, encode debugging information in the dump file, or let the
dump operation proceed regardless of potential problems.
• --allow-keywords
Permit creation of column names that are keywords. This works by prefixing each column name with the
table name.
• --comments, -i
Write additional information in the dump file such as program version, server version, and host. This
option is enabled by default. To suppress this additional information, use --skip-comments.
• --debug[=debug_options], -# [debug_options]
Write a debugging log. A typical debug_options string is d:t:o,file_name. The default value is
d:t:o,/tmp/mysqldump.trace.
This option is available only if MySQL was built using WITH_DEBUG. MySQL release binaries provided
by Oracle are not built using this option.
• --debug-check
Print some debugging information when the program exits.

This option is available only if MySQL was built using WITH_DEBUG. MySQL release binaries provided
by Oracle are not built using this option.
• --debug-info
Print debugging information and memory and CPU usage statistics when the program exits.
This option is available only if MySQL was built using WITH_DEBUG. MySQL release binaries provided
by Oracle are not built using this option.
• --dump-date
If the --comments option is given, mysqldump produces a comment at the end of the dump of the
following form:
-- Dump completed on DATE
However, the date causes dump files taken at different times to appear to be different, even if the data
are otherwise identical. --dump-date and --skip-dump-date control whether the date is added to
the comment. The default is --dump-date (include the date in the comment). --skip-dump-date
suppresses date printing.
• --force, -f
Continue even if an SQL error occurs during a table dump.
One use for this option is to cause mysqldump to continue executing even when it encounters a view
that has become invalid because the definition refers to a table that has been dropped. Without --
force, mysqldump exits with an error message. With --force, mysqldump prints the error message,
but it also writes an SQL comment containing the view definition to the dump output and continues
executing.
• --log-error=file_name
Log warnings and errors by appending them to the named file. The default is to do no logging.
• --skip-comments
See the description for the --comments option.
• --verbose, -v
Verbose mode. Print more information about what the program does.
Help Options
The following options display information about the mysqldump command itself.
• --help, -?
Display a help message and exit.
• --version, -V
Display version information and exit.

Internationalization Options
The following options change how the mysqldump command represents character data with national
language settings.
• --character-sets-dir=dir_name
The directory where character sets are installed. See Section 10.15, “Character Set Configuration”.
• --default-character-set=charset_name
Use charset_name as the default character set. See Section 10.15, “Character Set Configuration”. If
no character set is specified, mysqldump uses utf8.
• --no-set-names, -N
Turns off the --set-charset setting, the same as specifying --skip-set-charset.
• --set-charset
Write SET NAMES default_character_set to the output. This option is enabled by default. To
suppress the SET NAMES statement, use --skip-set-charset.
Replication Options
The mysqldump command is frequently used to create an empty instance, or an instance including data,
on a replica server in a replication configuration. The following options apply to dumping and restoring data
on replication source and replica servers.
• --apply-slave-statements
For a replica dump produced with the --dump-slave option, add a STOP SLAVE statement before the
CHANGE MASTER TO statement and a START SLAVE statement at the end of the output.
• --delete-master-logs
On a source replication server, delete the binary logs by sending a PURGE BINARY LOGS statement
to the server after performing the dump operation. This option requires the RELOAD privilege as well as
privileges sufficient to execute that statement. This option automatically enables --master-data.
• --dump-slave[=value]
This option is similar to --master-data except that it is used to dump a replica server to produce a
dump file that can be used to set up another server as a replica that has the same source as the dumped
server. It causes the dump output to include a CHANGE MASTER TO statement that indicates the binary
log coordinates (file name and position) of the dumped replica's source. These are the source server
coordinates from which the replica should start replicating.
--dump-slave causes the coordinates from the source to be used rather than those of the dumped
server, as is done by the --master-data option. In addition, specifiying this option causes the --
master-data option to be overridden, if used, and effectively ignored.
The option value is handled the same way as for --master-data (setting no value or 1 causes a
CHANGE MASTER TO statement to be written to the dump, setting 2 causes the statement to be written
but encased in SQL comments) and has the same effect as --master-data in terms of enabling or
disabling other options and in how locking is handled.
This option causes mysqldump to stop the replica SQL thread before the dump and restart it again after.

--dump-slave sends a SHOW SLAVE STATUS statement to the server to obtain information, so it
requires privileges sufficient to execute that statement.
In conjunction with --dump-slave, the --apply-slave-statements and --include-master-
host-port options can also be used.
• --include-master-host-port
For the CHANGE MASTER TO statement in a replica dump produced with the --dump-slave option,
add MASTER_HOST and MASTER_PORT options for the host name and TCP/IP port number of the
replica's source.
• --master-data[=value]
Use this option to dump a source replication server to produce a dump file that can be used to set up
another server as a replica of the source. It causes the dump output to include a CHANGE MASTER TO
statement that indicates the binary log coordinates (file name and position) of the dumped server. These
are the source server coordinates from which the replica should start replicating after you load the dump
file into the replica.
If the option value is 2, the CHANGE MASTER TO statement is written as an SQL comment, and thus is
informative only; it has no effect when the dump file is reloaded. If the option value is 1, the statement is
not written as a comment and takes effect when the dump file is reloaded. If no option value is specified,
the default value is 1.
--master-data sends a SHOW MASTER STATUS statement to the server to obtain information, so it
requires privileges sufficient to execute that statement. This option also requires the RELOAD privilege
and the binary log must be enabled.
The --master-data option automatically turns off --lock-tables. It also turns on --lock-
all-tables, unless --single-transaction also is specified, in which case, a global read lock
is acquired only for a short time at the beginning of the dump (see the description for --single-
transaction). In all cases, any action on logs happens at the exact moment of the dump.
It is also possible to set up a replica by dumping an existing replica of the source, using the --dump-
slave option, which overrides --master-data and causes it to be ignored if both options are used.
• --set-gtid-purged=value
This option enables control over global transaction ID (GTID) information written to the dump file, by
indicating whether to add a SET @@GLOBAL.gtid_purged statement to the output. This option may
also cause a statement to be written to the output that disables binary logging while the dump file is
being reloaded.
The following table shows the permitted option values. The default value is AUTO.
Value
Meaning
OFF
Add no SET statement to the output.
ON
Add a SET statement to the output. An error occurs
if GTIDs are not enabled on the server.

Value
Meaning
AUTO
Add a SET statement to the output if GTIDs are
enabled on the server.
The --set-gtid-purged option has the following effect on binary logging when the dump file is
reloaded:
• --set-gtid-purged=OFF: SET @@SESSION.SQL_LOG_BIN=0; is not added to the output.
• --set-gtid-purged=ON: SET @@SESSION.SQL_LOG_BIN=0; is added to the output.
• --set-gtid-purged=AUTO: SET @@SESSION.SQL_LOG_BIN=0; is added to the output if GTIDs
are enabled on the server you are backing up (that is, if AUTO evaluates to ON).
Using this option with the --single-transaction option can lead to inconsistencies in the output. If
--set-gtid-purged=ON is required, it can be used with --lock-all-tables, but this can prevent
parallel queries while mysqldump is being run.
It is not recommended to load a dump file when GTIDs are enabled on the server (gtid_mode=ON), if
your dump file includes system tables. mysqldump issues DML instructions for the system tables which
use the non-transactional MyISAM storage engine, and this combination is not permitted when GTIDs
are enabled. Also be aware that loading a dump file from a server with GTIDs enabled, into another
server with GTIDs enabled, causes different transaction identifiers to be generated.
Format Options
The following options specify how to represent the entire dump file or certain kinds of data in the dump file.
They also control whether certain optional information is written to the dump file.
• --compact
Produce more compact output. This option enables the --skip-add-drop-table, --skip-add-
locks, --skip-comments, --skip-disable-keys, and --skip-set-charset options.
• --compatible=name
Produce output that is more compatible with other database systems or with older MySQL servers.
The value of name can be ansi, mysql323, mysql40, postgresql, oracle, mssql, db2, maxdb,
no_key_options, no_table_options, or no_field_options. To use several values, separate
them by commas. These values have the same meaning as the corresponding options for setting the
server SQL mode. See Section 5.1.10, “Server SQL Modes”.
This option does not guarantee compatibility with other servers. It only enables those SQL mode
values that are currently available for making dump output more compatible. For example, --
compatible=oracle does not map data types to Oracle types or use Oracle comment syntax.
• --complete-insert, -c
Use complete INSERT statements that include column names.
• --create-options
Include all MySQL-specific table options in the CREATE TABLE statements.
• --fields-terminated-by=..., --fields-enclosed-by=..., --fields-optionally-
enclosed-by=..., --fields-escaped-by=...

These options are used with the --tab option and have the same meaning as the corresponding
FIELDS clauses for LOAD DATA. See Section 13.2.6, “LOAD DATA Statement”.
• --hex-blob
Dump binary columns using hexadecimal notation (for example, 'abc' becomes 0x616263). The
affected data types are BINARY, VARBINARY, BLOB types, BIT, all spatial data types, and other non-
binary data types when used with the binary character set.
• --lines-terminated-by=...
This option is used with the --tab option and has the same meaning as the corresponding LINES
clause for LOAD DATA. See Section 13.2.6, “LOAD DATA Statement”.
• --quote-names, -Q
Quote identifiers (such as database, table, and column names) within ` characters. If the ANSI_QUOTES
SQL mode is enabled, identifiers are quoted within " characters. This option is enabled by default. It can
be disabled with --skip-quote-names, but this option should be given after any option such as --
compatible that may enable --quote-names.
• --result-file=file_name, -r file_name
Direct output to the named file. The result file is created and its previous contents overwritten, even if an
error occurs while generating the dump.
This option should be used on Windows to prevent newline \n characters from being converted to \r\n
carriage return/newline sequences.
• --tab=dir_name, -T dir_name
Produce tab-separated text-format data files. For each dumped table, mysqldump creates a
tbl_name.sql file that contains the CREATE TABLE statement that creates the table, and the server
writes a tbl_name.txt file that contains its data. The option value is the directory in which to write the
files.
Note
This option should be used only when mysqldump is run on the same machine
as the mysqld server. Because the server creates *.txt files in the directory
that you specify, the directory must be writable by the server and the MySQL
account that you use must have the FILE privilege. Because mysqldump creates
*.sql in the same directory, it must be writable by your system login account.
By default, the .txt data files are formatted using tab characters between column values and a newline
at the end of each line. The format can be specified explicitly using the --fields-xxx and --lines-
terminated-by options.
Column values are converted to the character set specified by the --default-character-set
option.
• --tz-utc
This option enables TIMESTAMP columns to be dumped and reloaded between servers in different time
zones. mysqldump sets its connection time zone to UTC and adds SET TIME_ZONE='+00:00' to the
dump file. Without this option, TIMESTAMP columns are dumped and reloaded in the time zones local to
the source and destination servers, which can cause the values to change if the servers are in different

time zones. --tz-utc also protects against changes due to daylight saving time. --tz-utc is enabled
by default. To disable it, use --skip-tz-utc.
• --xml, -X
Write dump output as well-formed XML.
NULL, 'NULL', and Empty Values: For a column named column_name, the NULL value, an empty
string, and the string value 'NULL' are distinguished from one another in the output generated by this
option as follows.
Value:
XML Representation:
NULL (unknown value)
<field name="column_name"
xsi:nil="true" />
'' (empty string)
<field name="column_name"></field>
'NULL' (string value)
<field name="column_name">NULL</
field>
The output from the mysql client when run using the --xml option also follows the preceding rules.
(See Section 4.5.1.1, “mysql Client Options”.)
XML output from mysqldump includes the XML namespace, as shown here:
$> mysqldump --xml -u root world City
<?xml version="1.0"?>
<mysqldump xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
<database name="world">
<table_structure name="City">
<field Field="ID" Type="int(11)" Null="NO" Key="PRI" Extra="auto_increment" />
<field Field="Name" Type="char(35)" Null="NO" Key="" Default="" Extra="" />
<field Field="CountryCode" Type="char(3)" Null="NO" Key="" Default="" Extra="" />
<field Field="District" Type="char(20)" Null="NO" Key="" Default="" Extra="" />
<field Field="Population" Type="int(11)" Null="NO" Key="" Default="0" Extra="" />
<key Table="City" Non_unique="0" Key_name="PRIMARY" Seq_in_index="1" Column_name="ID"
Collation="A" Cardinality="4079" Null="" Index_type="BTREE" Comment="" />
<options Name="City" Engine="MyISAM" Version="10" Row_format="Fixed" Rows="4079"
Avg_row_length="67" Data_length="273293" Max_data_length="18858823439613951"
Index_length="43008" Data_free="0" Auto_increment="4080"
Create_time="2007-03-31 01:47:01" Update_time="2007-03-31 01:47:02"
Collation="latin1_swedish_ci" Create_options="" Comment="" />
</table_structure>
<table_data name="City">
<row>
<field name="ID">1</field>
<field name="Name">Kabul</field>
<field name="CountryCode">AFG</field>
<field name="District">Kabol</field>
<field name="Population">1780000</field>
</row>
...
<row>
<field name="ID">4079</field>
<field name="Name">Rafah</field>
<field name="CountryCode">PSE</field>
<field name="District">Rafah</field>
<field name="Population">92020</field>
</row>
</table_data>
</database>

</mysqldump>
Filtering Options
The following options control which kinds of schema objects are written to the dump file: by category,
such as triggers or events; by name, for example, choosing which databases and tables to dump; or even
filtering rows from the table data using a WHERE clause.
• --all-databases, -A
Dump all tables in all databases. This is the same as using the --databases option and naming all the
databases on the command line.
• --databases, -B
Dump several databases. Normally, mysqldump treats the first name argument on the command line as
a database name and following names as table names. With this option, it treats all name arguments as
database names. CREATE DATABASE and USE statements are included in the output before each new
database.
This option may be used to dump the INFORMATION_SCHEMA and performance_schema databases,
which normally are not dumped even with the --all-databases option. (Also use the --skip-lock-
tables option.)
• --events, -E
Include Event Scheduler events for the dumped databases in the output. This option requires the EVENT
privileges for those databases.
The output generated by using --events contains CREATE EVENT statements to create the events.
However, these statements do not include attributes such as the event creation and modification
timestamps, so when the events are reloaded, they are created with timestamps equal to the reload
time.
If you require events to be created with their original timestamp attributes, do not use --events.
Instead, dump and reload the contents of the mysql.event table directly, using a MySQL account that
has appropriate privileges for the mysql database.
• --ignore-table=db_name.tbl_name
Do not dump the given table, which must be specified using both the database and table names. To
ignore multiple tables, use this option multiple times. This option also can be used to ignore views.
• --no-data, -d
Do not write any table row information (that is, do not dump table contents). This is useful if you want to
dump only the CREATE TABLE statement for the table (for example, to create an empty copy of the table
by loading the dump file).
• --routines, -R
Include stored routines (procedures and functions) for the dumped databases in the output. This option
requires the SELECT privilege for the mysql.proc table.
The output generated by using --routines contains CREATE PROCEDURE and CREATE FUNCTION
statements to create the routines. However, these statements do not include attributes such as the
routine creation and modification timestamps, so when the routines are reloaded, they are created with
timestamps equal to the reload time.

If you require routines to be created with their original timestamp attributes, do not use --routines.
Instead, dump and reload the contents of the mysql.proc table directly, using a MySQL account that
has appropriate privileges for the mysql database.
• --tables
Override the --databases or -B option. mysqldump regards all name arguments following the option
as table names.
• --triggers
Include triggers for each dumped table in the output. This option is enabled by default; disable it with --
skip-triggers.
To be able to dump a table's triggers, you must have the TRIGGER privilege for the table.
• --where='where_condition', -w 'where_condition'
Dump only rows selected by the given WHERE condition. Quotes around the condition are mandatory if it
contains spaces or other characters that are special to your command interpreter.
Examples:
--where="user='jimf'"
-w"userid>1"
-w"userid<1"
Performance Options
The following options are the most relevant for the performance particularly of the restore operations. For
large data sets, restore operation (processing the INSERT statements in the dump file) is the most time-
consuming part. When it is urgent to restore data quickly, plan and test the performance of this stage in
advance. For restore times measured in hours, you might prefer an alternative backup and restore solution,
such as MySQL Enterprise Backup for InnoDB-only and mixed-use databases, or mysqlhotcopy for
MyISAM-only databases.
Performance is also affected by the transactional options, primarily for the dump operation.
• --delayed-insert
For those nontransactional tables that support the INSERT DELAYED syntax, use that statement rather
than regular INSERT statements.
As of MySQL 5.6.6, DELAYED inserts are deprecated; expect this option to be removed in a future
release.
• --disable-keys, -K
For each table, surround the INSERT statements with /*!40000 ALTER TABLE tbl_name DISABLE
KEYS */; and /*!40000 ALTER TABLE tbl_name ENABLE KEYS */; statements. This makes
loading the dump file faster because the indexes are created after all rows are inserted. This option is
effective only for nonunique indexes of MyISAM tables.
• --extended-insert, -e
Write INSERT statements using multiple-row syntax that includes several VALUES lists. This results in a
smaller dump file and speeds up inserts when the file is reloaded.

• --insert-ignore
Write INSERT IGNORE statements rather than INSERT statements.
• --max-allowed-packet=value
The maximum size of the buffer for client/server communication. The default is 24MB, the maximum is
1GB.
Note
The value of this option is specific to mysqldump and should not be confused
with the MySQL server's max_allowed_packet system variable; the server
value cannot be exceeded by a single packet from mysqldump, regardless of any
setting for the mysqldump option, even if the latter is larger.
• --net-buffer-length=value
The initial size of the buffer for client/server communication. When creating multiple-row INSERT
statements (as with the --extended-insert or --opt option), mysqldump creates rows up to
--net-buffer-length bytes long. If you increase this variable, ensure that the MySQL server
net_buffer_length system variable has a value at least this large.
• --opt
This option, enabled by default, is shorthand for the combination of --add-drop-table --add-locks
--create-options --disable-keys --extended-insert --lock-tables --quick --set-
charset. It gives a fast dump operation and produces a dump file that can be reloaded into a MySQL
server quickly.
Because the --opt option is enabled by default, you only specify its converse, the --skip-opt to
turn off several default settings. See the discussion of mysqldump option groups for information about
selectively enabling or disabling a subset of the options affected by --opt.
• --quick, -q
This option is useful for dumping large tables. It forces mysqldump to retrieve rows for a table from the
server a row at a time rather than retrieving the entire row set and buffering it in memory before writing it
out.
• --skip-opt
See the description for the --opt option.
Transactional Options
The following options trade off the performance of the dump operation, against the reliability and
consistency of the exported data.
• --add-locks
Surround each table dump with LOCK TABLES and UNLOCK TABLES statements. This results in faster
inserts when the dump file is reloaded. See Section 8.2.4.1, “Optimizing INSERT Statements”.
• --flush-logs, -F
Flush the MySQL server log files before starting the dump. This option requires the RELOAD privilege.
If you use this option in combination with the --all-databases option, the logs are flushed for each

database dumped. The exception is when using --lock-all-tables, --master-data, or --
single-transaction: In this case, the logs are flushed only once, corresponding to the moment that
all tables are locked by FLUSH TABLES WITH READ LOCK. If you want your dump and the log flush
to happen at exactly the same moment, you should use --flush-logs together with --lock-all-
tables, --master-data, or --single-transaction.
• --flush-privileges
Add a FLUSH PRIVILEGES statement to the dump output after dumping the mysql database. This
option should be used any time the dump contains the mysql database and any other database that
depends on the data in the mysql database for proper restoration.
Because the dump file contains a FLUSH PRIVILEGES statement, reloading the file requires privileges
sufficient to execute that statement.
• --lock-all-tables, -x
Lock all tables across all databases. This is achieved by acquiring a global read lock for the duration of
the whole dump. This option automatically turns off --single-transaction and --lock-tables.
• --lock-tables, -l
For each dumped database, lock all tables to be dumped before dumping them. The tables are locked
with READ LOCAL to permit concurrent inserts in the case of MyISAM tables. For transactional tables
such as InnoDB, --single-transaction is a much better option than --lock-tables because it
does not need to lock the tables at all.
Because --lock-tables locks tables for each database separately, this option does not guarantee
that the tables in the dump file are logically consistent between databases. Tables in different databases
may be dumped in completely different states.
Some options, such as --opt, automatically enable --lock-tables. If you want to override this, use
--skip-lock-tables at the end of the option list.
• --no-autocommit
Enclose the INSERT statements for each dumped table within SET autocommit = 0 and COMMIT
statements.
• --order-by-primary
Dump each table's rows sorted by its primary key, or by its first unique index, if such an index exists.
This is useful when dumping a MyISAM table to be loaded into an InnoDB table, but makes the dump
operation take considerably longer.
• --shared-memory-base-name=name
On Windows, the shared-memory name to use for connections made using shared memory to a local
server. The default value is MYSQL. The shared-memory name is case-sensitive.
This option applies only if the server was started with the shared_memory system variable enabled to
support shared-memory connections.
• --single-transaction
This option sets the transaction isolation mode to REPEATABLE READ and sends a START
TRANSACTION SQL statement to the server before dumping data. It is useful only with transactional

tables such as InnoDB, because then it dumps the consistent state of the database at the time when
START TRANSACTION was issued without blocking any applications.
When using this option, you should keep in mind that only InnoDB tables are dumped in a consistent
state. For example, any MyISAM or MEMORY tables dumped while using this option may still change
state.
While a --single-transaction dump is in process, to ensure a valid dump file (correct table
contents and binary log coordinates), no other connection should use the following statements: ALTER
TABLE, CREATE TABLE, DROP TABLE, RENAME TABLE, TRUNCATE TABLE. A consistent read is not
isolated from those statements, so use of them on a table to be dumped can cause the SELECT that is
performed by mysqldump to retrieve the table contents to obtain incorrect contents or fail.
The --single-transaction option and the --lock-tables option are mutually exclusive because
LOCK TABLES causes any pending transactions to be committed implicitly.
Using --single-transaction together with the --set-gtid-purged option is not recommended;
doing so can lead to inconsistencies in the output of mysqldump.
To dump large tables, combine the --single-transaction option with the --quick option.
Option Groups
• The --opt option turns on several settings that work together to perform a fast dump operation. All of
these settings are on by default, because --opt is on by default. Thus you rarely if ever specify --opt.
Instead, you can turn these settings off as a group by specifying --skip-opt, then optionally re-enable
certain settings by specifying the associated options later on the command line.
• The --compact option turns off several settings that control whether optional statements and comments
appear in the output. Again, you can follow this option with other options that re-enable certain settings,
or turn all the settings on by using the --skip-compact form.
When you selectively enable or disable the effect of a group option, order is important because options are
processed first to last. For example, --disable-keys --lock-tables --skip-opt would not have
the intended effect; it is the same as --skip-opt by itself.
Examples
To make a backup of an entire database:
mysqldump db_name > backup-file.sql
To load the dump file back into the server:
mysql db_name < backup-file.sql
Another way to reload the dump file:
mysql -e "source /path-to-backup/backup-file.sql" db_name
mysqldump is also very useful for populating databases by copying data from one MySQL server to
another:
mysqldump --opt db_name | mysql --host=remote_host -C db_name
You can dump several databases with one command:
mysqldump --databases db_name1 [db_name2 ...] > my_databases.sql
To dump all databases, use the --all-databases option:

mysqldump --all-databases > all_databases.sql
For InnoDB tables, mysqldump provides a way of making an online backup:
mysqldump --all-databases --master-data --single-transaction > all_databases.sql
This backup acquires a global read lock on all tables (using FLUSH TABLES WITH READ LOCK) at the
beginning of the dump. As soon as this lock has been acquired, the binary log coordinates are read and
the lock is released. If long updating statements are running when the FLUSH statement is issued, the
MySQL server may get stalled until those statements finish. After that, the dump becomes lock free and
does not disturb reads and writes on the tables. If the update statements that the MySQL server receives
are short (in terms of execution time), the initial lock period should not be noticeable, even with many
updates.
For point-in-time recovery (also known as “roll-forward,” when you need to restore an old backup
and replay the changes that happened since that backup), it is often useful to rotate the binary log
(see Section 5.4.4, “The Binary Log”) or at least know the binary log coordinates to which the dump
corresponds:
mysqldump --all-databases --master-data=2 > all_databases.sql
Or:
mysqldump --all-databases --flush-logs --master-data=2 > all_databases.sql
The --master-data and --single-transaction options can be used simultaneously, which provides
a convenient way to make an online backup suitable for use prior to point-in-time recovery if tables are
stored using the InnoDB storage engine.
For more information on making backups, see Section 7.2, “Database Backup Methods”, and Section 7.3,
“Example Backup and Recovery Strategy”.
• To select the effect of --opt except for some features, use the --skip option for each feature. To
disable extended inserts and memory buffering, use --opt --skip-extended-insert --skip-
quick. (Actually, --skip-extended-insert --skip-quick is sufficient because --opt is on by
default.)
• To reverse --opt for all features except index disabling and table locking, use --skip-opt --
disable-keys --lock-tables.
Restrictions
mysqldump does not dump the INFORMATION_SCHEMA or performance_schema database by default.
To dump either of these, name it explicitly on the command line. You can also name it with the --
databases option. Also, use the --skip-lock-tables option.
mysqldump does not dump the NDB Cluster ndbinfo information database.
If you encounter problems backing up views due to insufficient privileges, see Section 20.9, “Restrictions
on Views” for a workaround.

### 4.5.5 mysqlimport — A Data Import Program

The mysqlimport client provides a command-line interface to the LOAD DATA SQL statement. Most
options to mysqlimport correspond directly to clauses of LOAD DATA syntax. See Section 13.2.6, “LOAD
DATA Statement”.
Invoke mysqlimport like this:
mysqlimport [options] db_name textfile1 [textfile2 ...]

For each text file named on the command line, mysqlimport strips any extension from the file name and
uses the result to determine the name of the table into which to import the file's contents. For example, files
named patient.txt, patient.text, and patient all would be imported into a table named patient.
mysqlimport supports the following options, which can be specified on the command line or in the
[mysqlimport] and [client] groups of an option file. For information about option files used by
MySQL programs, see Section 4.2.2.2, “Using Option Files”.
Table 4.14 mysqlimport Options
Option Name
Description
Introduced
--bind-address
Use specified network interface to
connect to MySQL Server
--columns
This option takes a comma-
separated list of column names as
its value
--compress
Compress all information sent
between client and server
--debug
Write debugging log
--debug-check
Print debugging information when
program exits
--debug-info
Print debugging information,
memory, and CPU statistics when
program exits
--default-auth
Authentication plugin to use
--default-character-set
Specify default character set
--defaults-extra-file
Read named option file in addition
to usual option files
--defaults-file
Read only named option file
--defaults-group-suffix
Option group suffix value
--delete
Empty the table before importing
the text file
--enable-cleartext-plugin
Enable cleartext authentication
plugin
5.6.28
--fields-enclosed-by
This option has the same meaning
as the corresponding clause for
LOAD DATA
--fields-escaped-by
This option has the same meaning
as the corresponding clause for
LOAD DATA
--fields-optionally-enclosed-by
This option has the same meaning
as the corresponding clause for
LOAD DATA
--fields-terminated-by
This option has the same meaning
as the corresponding clause for
LOAD DATA
--force
Continue even if an SQL error
occurs

Option Name
Description
Introduced
--help
Display help message and exit
--host
Host on which MySQL server is
located
--ignore
See the description for the --
replace option
--ignore-lines
Ignore the first N lines of the data
file
--lines-terminated-by
This option has the same meaning
as the corresponding clause for
LOAD DATA
--local
Read input files locally from the
client host
--lock-tables
Lock all tables for writing before
processing any text files
--login-path
Read login path options
from .mylogin.cnf
--low-priority
Use LOW_PRIORITY when
loading the table
--no-defaults
Read no option files
--password
Password to use when connecting
to server
--pipe
Connect to server using named
pipe (Windows only)
--plugin-dir
Directory where plugins are
installed
--port
TCP/IP port number for
connection
--print-defaults
Print default options
--protocol
Transport protocol to use
--replace
The --replace and --ignore options
control handling of input rows that
duplicate existing rows on unique
key values
--secure-auth
Do not send passwords to server
in old (pre-4.1) format
5.6.17
--shared-memory-base-name
Shared-memory name for shared-
memory connections (Windows
only)
--silent
Produce output only when errors
occur
--socket
Unix socket file or Windows
named pipe to use
--ssl
Enable connection encryption

Option Name
Description
Introduced
--ssl-ca
File that contains list of trusted
SSL Certificate Authorities
--ssl-capath
Directory that contains trusted
SSL Certificate Authority
certificate files
--ssl-cert
File that contains X.509 certificate
--ssl-cipher
Permissible ciphers for connection
encryption
--ssl-crl
File that contains certificate
revocation lists
--ssl-crlpath
Directory that contains certificate
revocation-list files
--ssl-key
File that contains X.509 key
--ssl-mode
Desired security state of
connection to server
5.6.30
--ssl-verify-server-cert
Verify host name against server
certificate Common Name identity
--use-threads
Number of threads for parallel file-
loading
--user
MySQL user name to use when
connecting to server
--verbose
Verbose mode
--version
Display version information and
exit
• --help, -?
Display a help message and exit.
• --bind-address=ip_address
On a computer having multiple network interfaces, use this option to select which interface to use for
connecting to the MySQL server.
• --character-sets-dir=dir_name
The directory where character sets are installed. See Section 10.15, “Character Set Configuration”.
• --columns=column_list, -c column_list
This option takes a list of comma-separated column names as its value. The order of the column names
indicates how to match data file columns with table columns.
• --compress, -C
Compress all information sent between the client and the server if possible. See Section 4.2.6,
“Connection Compression Control”.

• --debug[=debug_options], -# [debug_options]
Write a debugging log. A typical debug_options string is d:t:o,file_name. The default is d:t:o.
This option is available only if MySQL was built using WITH_DEBUG. MySQL release binaries provided
by Oracle are not built using this option.
• --debug-check
Print some debugging information when the program exits.
This option is available only if MySQL was built using WITH_DEBUG. MySQL release binaries provided
by Oracle are not built using this option.
• --debug-info
Print debugging information and memory and CPU usage statistics when the program exits.
This option is available only if MySQL was built using WITH_DEBUG. MySQL release binaries provided
by Oracle are not built using this option.
• --default-character-set=charset_name
Use charset_name as the default character set. See Section 10.15, “Character Set Configuration”.
• --default-auth=plugin
A hint about which client-side authentication plugin to use. See Section 6.2.11, “Pluggable
Authentication”.
• --defaults-extra-file=file_name
Read this option file after the global option file but (on Unix) before the user option file. If the file does
not exist or is otherwise inaccessible, an error occurs. If file_name is not an absolute path name, it is
interpreted relative to the current directory.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --defaults-file=file_name
Use only the given option file. If the file does not exist or is otherwise inaccessible, an error occurs. If
file_name is not an absolute path name, it is interpreted relative to the current directory.
Exception: Even with --defaults-file, client programs read .mylogin.cnf.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --defaults-group-suffix=str
Read not only the usual option groups, but also groups with the usual names and a suffix of str. For
example, mysqlimport normally reads the [client] and [mysqlimport] groups. If this option is
given as --defaults-group-suffix=_other, mysqlimport also reads the [client_other] and
[mysqlimport_other] groups.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.

• --delete, -D
Empty the table before importing the text file.
• --enable-cleartext-plugin
Enable the mysql_clear_password cleartext authentication plugin. (See Section 6.4.1.5, “Client-Side
Cleartext Pluggable Authentication”.)
This option was added in MySQL 5.6.28.
• --fields-terminated-by=..., --fields-enclosed-by=..., --fields-optionally-
enclosed-by=..., --fields-escaped-by=...
These options have the same meaning as the corresponding clauses for LOAD DATA. See
Section 13.2.6, “LOAD DATA Statement”.
• --force, -f
Ignore errors. For example, if a table for a text file does not exist, continue processing any remaining
files. Without --force, mysqlimport exits if a table does not exist.
• --host=host_name, -h host_name
Import data to the MySQL server on the given host. The default host is localhost.
• --ignore, -i
See the description for the --replace option.
• --ignore-lines=N
Ignore the first N lines of the data file.
• --lines-terminated-by=...
This option has the same meaning as the corresponding clause for LOAD DATA. For example, to
import Windows files that have lines terminated with carriage return/linefeed pairs, use --lines-
terminated-by="\r\n". (You might have to double the backslashes, depending on the escaping
conventions of your command interpreter.) See Section 13.2.6, “LOAD DATA Statement”.
• --local, -L
By default, files are read by the server on the server host. With this option, mysqlimport reads input
files locally on the client host.
Successful use of LOCAL load operations within mysqlimport also requires that the server permits
local loading; see Section 6.1.6, “Security Considerations for LOAD DATA LOCAL”
• --lock-tables, -l
Lock all tables for writing before processing any text files. This ensures that all tables are synchronized
on the server.
• --login-path=name
Read options from the named login path in the .mylogin.cnf login path file. A “login path” is an
option group containing options that specify which MySQL server to connect to and which account to

authenticate as. To create or modify a login path file, use the mysql_config_editor utility. See
Section 4.6.6, “mysql_config_editor — MySQL Configuration Utility”.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --low-priority
Use LOW_PRIORITY when loading the table. This affects only storage engines that use only table-level
locking (such as MyISAM, MEMORY, and MERGE).
• --no-defaults
Do not read any option files. If program startup fails due to reading unknown options from an option file,
--no-defaults can be used to prevent them from being read.
The exception is that the .mylogin.cnf file is read in all cases, if it exists. This permits passwords to
be specified in a safer way than on the command line even when --no-defaults is used. To create
.mylogin.cnf, use the mysql_config_editor utility. See Section 4.6.6, “mysql_config_editor —
MySQL Configuration Utility”.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --password[=password], -p[password]
The password of the MySQL account used for connecting to the server. The password value is optional.
If not given, mysqlimport prompts for one. If given, there must be no space between --password= or
-p and the password following it. If no password option is specified, the default is to send no password.
Specifying a password on the command line should be considered insecure. To avoid giving the
password on the command line, use an option file. See Section 6.1.2.1, “End-User Guidelines for
Password Security”.
To explicitly specify that there is no password and that mysqlimport should not prompt for one, use the
--skip-password option.
• --pipe, -W
On Windows, connect to the server using a named pipe. This option applies only if the server was
started with the named_pipe system variable enabled to support named-pipe connections. In
addition, the user making the connection must be a member of the Windows group specified by the
named_pipe_full_access_group system variable.
• --plugin-dir=dir_name
The directory in which to look for plugins. Specify this option if the --default-auth option is used
to specify an authentication plugin but mysqlimport does not find it. See Section 6.2.11, “Pluggable
Authentication”.
• --port=port_num, -P port_num
For TCP/IP connections, the port number to use.

• --print-defaults
Print the program name and all options that it gets from option files.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --protocol={TCP|SOCKET|PIPE|MEMORY}
The transport protocol to use for connecting to the server. It is useful when the other connection
parameters normally result in use of a protocol other than the one you want. For details on the
permissible values, see Section 4.2.5, “Connection Transport Protocols”.
• --replace, -r
The --replace and --ignore options control handling of input rows that duplicate existing rows
on unique key values. If you specify --replace, new rows replace existing rows that have the same
unique key value. If you specify --ignore, input rows that duplicate an existing row on a unique key
value are skipped. If you do not specify either option, an error occurs when a duplicate key value is
found, and the rest of the text file is ignored.
• --secure-auth
Do not send passwords to the server in old (pre-4.1) format. This prevents connections except for
servers that use the newer password format. This option is enabled by default; use --skip-secure-
auth to disable it. This option was added in MySQL 5.6.17.
Note
Passwords that use the pre-4.1 hashing method are less secure than passwords
that use the native password hashing method and should be avoided. Pre-4.1
passwords are deprecated; expect support for them to be removed in a future
MySQL release. For account upgrade instructions, see Section 6.4.1.3, “Migrating
Away from Pre-4.1 Password Hashing and the mysql_old_password Plugin”.
Note
This option is deprecated; expect it to be removed in a future release. As of
MySQL 5.7.5, it is always enabled and attempting to disable it produces an error.
• --shared-memory-base-name=name
On Windows, the shared-memory name to use for connections made using shared memory to a local
server. The default value is MYSQL. The shared-memory name is case-sensitive.
This option applies only if the server was started with the shared_memory system variable enabled to
support shared-memory connections.
• --silent, -s
Silent mode. Produce output only when errors occur.

• --socket=path, -S path
For connections to localhost, the Unix socket file to use, or, on Windows, the name of the named pipe
to use.
On Windows, this option applies only if the server was started with the named_pipe system variable
enabled to support named-pipe connections. In addition, the user making the connection must be a
member of the Windows group specified by the named_pipe_full_access_group system variable.
• --ssl*
Options that begin with --ssl specify whether to connect to the server using encryption and indicate
where to find SSL keys and certificates. See Command Options for Encrypted Connections.
• --user=user_name, -u user_name
The user name of the MySQL account to use for connecting to the server.
• --use-threads=N
Load files in parallel using N threads.
• --verbose, -v
Verbose mode. Print more information about what the program does.
• --version, -V
Display version information and exit.
Here is a sample session that demonstrates use of mysqlimport:
$> mysql -e 'CREATE TABLE imptest(id INT, n VARCHAR(30))' test
$> ed
a
100     Max Sydow
101     Count Dracula
.
w imptest.txt
32
q
$> od -c imptest.txt
0000000   1   0   0  \t   M   a   x       S   y   d   o   w  \n   1   0
0000020   1  \t   C   o   u   n   t       D   r   a   c   u   l   a  \n
0000040
$> mysqlimport --local test imptest.txt
test.imptest: Records: 2  Deleted: 0  Skipped: 0  Warnings: 0
$> mysql -e 'SELECT * FROM imptest' test
+------+---------------+
| id   | n             |
+------+---------------+
|  100 | Max Sydow     |
|  101 | Count Dracula |
+------+---------------+

### 4.5.6 mysqlshow — Display Database, Table, and Column Information

The mysqlshow client can be used to quickly see which databases exist, their tables, or a table's columns
or indexes.

mysqlshow provides a command-line interface to several SQL SHOW statements. See Section 13.7.5,
“SHOW Statements”. The same information can be obtained by using those statements directly. For
example, you can issue them from the mysql client program.
Invoke mysqlshow like this:
mysqlshow [options] [db_name [tbl_name [col_name]]]
• If no database is given, a list of database names is shown.
• If no table is given, all matching tables in the database are shown.
• If no column is given, all matching columns and column types in the table are shown.
The output displays only the names of those databases, tables, or columns for which you have some
privileges.
If the last argument contains shell or SQL wildcard characters (*, ?, %, or _), only those names that are
matched by the wildcard are shown. If a database name contains any underscores, those should be
escaped with a backslash (some Unix shells require two) to get a list of the proper tables or columns. *
and ? characters are converted into SQL % and _ wildcard characters. This might cause some confusion
when you try to display the columns for a table with a _ in the name, because in this case, mysqlshow
shows you only the table names that match the pattern. This is easily fixed by adding an extra % last on the
command line as a separate argument.
mysqlshow supports the following options, which can be specified on the command line or in the
[mysqlshow] and [client] groups of an option file. For information about option files used by MySQL
programs, see Section 4.2.2.2, “Using Option Files”.
Table 4.15 mysqlshow Options
Option Name
Description
Introduced
--bind-address
Use specified network interface to
connect to MySQL Server
--compress
Compress all information sent
between client and server
--count
Show the number of rows per
table
--debug
Write debugging log
--debug-check
Print debugging information when
program exits
--debug-info
Print debugging information,
memory, and CPU statistics when
program exits
--default-auth
Authentication plugin to use
--default-character-set
Specify default character set
--defaults-extra-file
Read named option file in addition
to usual option files
--defaults-file
Read only named option file
--defaults-group-suffix
Option group suffix value
--enable-cleartext-plugin
Enable cleartext authentication
plugin
5.6.28

Option Name
Description
Introduced
--help
Display help message and exit
--host
Host on which MySQL server is
located
--keys
Show table indexes
--login-path
Read login path options
from .mylogin.cnf
--no-defaults
Read no option files
--password
Password to use when connecting
to server
--pipe
Connect to server using named
pipe (Windows only)
--plugin-dir
Directory where plugins are
installed
--port
TCP/IP port number for
connection
--print-defaults
Print default options
--protocol
Transport protocol to use
--secure-auth
Do not send passwords to server
in old (pre-4.1) format
5.6.17
--shared-memory-base-name
Shared-memory name for shared-
memory connections (Windows
only)
--show-table-type
Show a column indicating the
table type
--socket
Unix socket file or Windows
named pipe to use
--ssl
Enable connection encryption
--ssl-ca
File that contains list of trusted
SSL Certificate Authorities
--ssl-capath
Directory that contains trusted
SSL Certificate Authority
certificate files
--ssl-cert
File that contains X.509 certificate
--ssl-cipher
Permissible ciphers for connection
encryption
--ssl-crl
File that contains certificate
revocation lists
--ssl-crlpath
Directory that contains certificate
revocation-list files
--ssl-key
File that contains X.509 key
--ssl-mode
Desired security state of
connection to server
5.6.30

Option Name
Description
Introduced
--ssl-verify-server-cert
Verify host name against server
certificate Common Name identity
--status
Display extra information about
each table
--user
MySQL user name to use when
connecting to server
--verbose
Verbose mode
--version
Display version information and
exit
• --help, -?
Display a help message and exit.
• --bind-address=ip_address
On a computer having multiple network interfaces, use this option to select which interface to use for
connecting to the MySQL server.
• --character-sets-dir=dir_name
The directory where character sets are installed. See Section 10.15, “Character Set Configuration”.
• --compress, -C
Compress all information sent between the client and the server if possible. See Section 4.2.6,
“Connection Compression Control”.
• --count
Show the number of rows per table. This can be slow for non-MyISAM tables.
• --debug[=debug_options], -# [debug_options]
Write a debugging log. A typical debug_options string is d:t:o,file_name. The default is d:t:o.
This option is available only if MySQL was built using WITH_DEBUG. MySQL release binaries provided
by Oracle are not built using this option.
• --debug-check
Print some debugging information when the program exits.
This option is available only if MySQL was built using WITH_DEBUG. MySQL release binaries provided
by Oracle are not built using this option.
• --debug-info
Print debugging information and memory and CPU usage statistics when the program exits.
This option is available only if MySQL was built using WITH_DEBUG. MySQL release binaries provided
by Oracle are not built using this option.

• --default-character-set=charset_name
Use charset_name as the default character set. See Section 10.15, “Character Set Configuration”.
• --default-auth=plugin
A hint about which client-side authentication plugin to use. See Section 6.2.11, “Pluggable
Authentication”.
• --defaults-extra-file=file_name
Read this option file after the global option file but (on Unix) before the user option file. If the file does
not exist or is otherwise inaccessible, an error occurs. If file_name is not an absolute path name, it is
interpreted relative to the current directory.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --defaults-file=file_name
Use only the given option file. If the file does not exist or is otherwise inaccessible, an error occurs. If
file_name is not an absolute path name, it is interpreted relative to the current directory.
Exception: Even with --defaults-file, client programs read .mylogin.cnf.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --defaults-group-suffix=str
Read not only the usual option groups, but also groups with the usual names and a suffix of str. For
example, mysqlshow normally reads the [client] and [mysqlshow] groups. If the --defaults-
group-suffix=_other, mysqlshow also reads the [client_other] and [mysqlshow_other]
groups.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --enable-cleartext-plugin
Enable the mysql_clear_password cleartext authentication plugin. (See Section 6.4.1.5, “Client-Side
Cleartext Pluggable Authentication”.)
This option was added in MySQL 5.6.28.
• --host=host_name, -h host_name
Connect to the MySQL server on the given host.
• --keys, -k
Show table indexes.
• --login-path=name
Read options from the named login path in the .mylogin.cnf login path file. A “login path” is an
option group containing options that specify which MySQL server to connect to and which account to
authenticate as. To create or modify a login path file, use the mysql_config_editor utility. See
Section 4.6.6, “mysql_config_editor — MySQL Configuration Utility”.

For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --no-defaults
Do not read any option files. If program startup fails due to reading unknown options from an option file,
--no-defaults can be used to prevent them from being read.
The exception is that the .mylogin.cnf file is read in all cases, if it exists. This permits passwords to
be specified in a safer way than on the command line even when --no-defaults is used. To create
.mylogin.cnf, use the mysql_config_editor utility. See Section 4.6.6, “mysql_config_editor —
MySQL Configuration Utility”.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --password[=password], -p[password]
The password of the MySQL account used for connecting to the server. The password value is optional.
If not given, mysqlshow prompts for one. If given, there must be no space between --password= or -
p and the password following it. If no password option is specified, the default is to send no password.
Specifying a password on the command line should be considered insecure. To avoid giving the
password on the command line, use an option file. See Section 6.1.2.1, “End-User Guidelines for
Password Security”.
To explicitly specify that there is no password and that mysqlshow should not prompt for one, use the
--skip-password option.
• --pipe, -W
On Windows, connect to the server using a named pipe. This option applies only if the server was
started with the named_pipe system variable enabled to support named-pipe connections. In
addition, the user making the connection must be a member of the Windows group specified by the
named_pipe_full_access_group system variable.
• --plugin-dir=dir_name
The directory in which to look for plugins. Specify this option if the --default-auth option is used
to specify an authentication plugin but mysqlshow does not find it. See Section 6.2.11, “Pluggable
Authentication”.
• --port=port_num, -P port_num
For TCP/IP connections, the port number to use.
• --print-defaults
Print the program name and all options that it gets from option files.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.

• --protocol={TCP|SOCKET|PIPE|MEMORY}
The transport protocol to use for connecting to the server. It is useful when the other connection
parameters normally result in use of a protocol other than the one you want. For details on the
permissible values, see Section 4.2.5, “Connection Transport Protocols”.
• --secure-auth
Do not send passwords to the server in old (pre-4.1) format. This prevents connections except for
servers that use the newer password format. This option is enabled by default; use --skip-secure-
auth to disable it. This option was added in MySQL 5.6.17.
Note
Passwords that use the pre-4.1 hashing method are less secure than passwords
that use the native password hashing method and should be avoided. Pre-4.1
passwords are deprecated; expect support for them to be removed in a future
MySQL release. For account upgrade instructions, see Section 6.4.1.3, “Migrating
Away from Pre-4.1 Password Hashing and the mysql_old_password Plugin”.
Note
This option is deprecated; expect it to be removed in a future release. As of
MySQL 5.7.5, it is always enabled and attempting to disable it produces an error.
• --shared-memory-base-name=name
On Windows, the shared-memory name to use for connections made using shared memory to a local
server. The default value is MYSQL. The shared-memory name is case-sensitive.
This option applies only if the server was started with the shared_memory system variable enabled to
support shared-memory connections.
• --show-table-type, -t
Show a column indicating the table type, as in SHOW FULL TABLES. The type is BASE TABLE or VIEW.
• --socket=path, -S path
For connections to localhost, the Unix socket file to use, or, on Windows, the name of the named pipe
to use.
On Windows, this option applies only if the server was started with the named_pipe system variable
enabled to support named-pipe connections. In addition, the user making the connection must be a
member of the Windows group specified by the named_pipe_full_access_group system variable.
• --ssl*
Options that begin with --ssl specify whether to connect to the server using encryption and indicate
where to find SSL keys and certificates. See Command Options for Encrypted Connections.
• --status, -i
Display extra information about each table.
• --user=user_name, -u user_name
The user name of the MySQL account to use for connecting to the server.

• --verbose, -v
Verbose mode. Print more information about what the program does. This option can be used multiple
times to increase the amount of information.
• --version, -V
Display version information and exit.

### 4.5.7 mysqlslap — A Load Emulation Client

mysqlslap is a diagnostic program designed to emulate client load for a MySQL server and to report the
timing of each stage. It works as if multiple clients are accessing the server.
Invoke mysqlslap like this:
mysqlslap [options]
Some options such as --create or --query enable you to specify a string containing an SQL statement
or a file containing statements. If you specify a file, by default it must contain one statement per line. (That
is, the implicit statement delimiter is the newline character.) Use the --delimiter option to specify
a different delimiter, which enables you to specify statements that span multiple lines or place multiple
statements on a single line. You cannot include comments in a file; mysqlslap does not understand them.
mysqlslap runs in three stages:
1. Create schema, table, and optionally any stored programs or data to use for the test. This stage uses a
single client connection.
2. Run the load test. This stage can use many client connections.
3. Clean up (disconnect, drop table if specified). This stage uses a single client connection.
Examples:
Supply your own create and query SQL statements, with 50 clients querying and 200 selects for each
(enter the command on a single line):
mysqlslap --delimiter=";"
  --create="CREATE TABLE a (b int);INSERT INTO a VALUES (23)"
  --query="SELECT * FROM a" --concurrency=50 --iterations=200
Let mysqlslap build the query SQL statement with a table of two INT columns and three VARCHAR
columns. Use five clients querying 20 times each. Do not create the table or insert the data (that is, use the
previous test's schema and data):
mysqlslap --concurrency=5 --iterations=20
  --number-int-cols=2 --number-char-cols=3
  --auto-generate-sql
Tell the program to load the create, insert, and query SQL statements from the specified files, where the
create.sql file has multiple table creation statements delimited by ';' and multiple insert statements
delimited by ';'. The --query file has multiple queries delimited by ';'. Run all the load statements,
then run all the queries in the query file with five clients (five times each):
mysqlslap --concurrency=5
  --iterations=5 --query=query.sql --create=create.sql
  --delimiter=";"

mysqlslap supports the following options, which can be specified on the command line or in the
[mysqlslap] and [client] groups of an option file. For information about option files used by MySQL
programs, see Section 4.2.2.2, “Using Option Files”.
Table 4.16 mysqlslap Options
Option Name
Description
Introduced
--auto-generate-sql
Generate SQL statements
automatically when they are not
supplied in files or using command
options
--auto-generate-sql-add-
autoincrement
Add AUTO_INCREMENT column
to automatically generated tables
--auto-generate-sql-execute-
number
Specify how many queries to
generate automatically
--auto-generate-sql-guid-primary
Add a GUID-based primary key to
automatically generated tables
--auto-generate-sql-load-type
Specify the test load type
--auto-generate-sql-secondary-
indexes
Specify how many secondary
indexes to add to automatically
generated tables
--auto-generate-sql-unique-query-
number
How many different queries to
generate for automatic tests
--auto-generate-sql-unique-write-
number
How many different queries to
generate for --auto-generate-sql-
write-number
--auto-generate-sql-write-number
How many row inserts to perform
on each thread
--commit
How many statements to execute
before committing
--compress
Compress all information sent
between client and server
--concurrency
Number of clients to simulate
when issuing the SELECT
statement
--create
File or string containing the
statement to use for creating the
table
--create-schema
Schema in which to run the tests
--csv
Generate output in comma-
separated values format
--debug
Write debugging log
--debug-check
Print debugging information when
program exits
--debug-info
Print debugging information,
memory, and CPU statistics when
program exits

Option Name
Description
Introduced
--default-auth
Authentication plugin to use
--defaults-extra-file
Read named option file in addition
to usual option files
--defaults-file
Read only named option file
--defaults-group-suffix
Option group suffix value
--delimiter
Delimiter to use in SQL
statements
--detach
Detach (close and reopen)
each connection after each N
statements
--enable-cleartext-plugin
Enable cleartext authentication
plugin
--engine
Storage engine to use for creating
the table
--help
Display help message and exit
--host
Host on which MySQL server is
located
--iterations
Number of times to run the tests
--login-path
Read login path options
from .mylogin.cnf
--no-defaults
Read no option files
--no-drop
Do not drop any schema created
during the test run
--number-char-cols
Number of VARCHAR columns
to use if --auto-generate-sql is
specified
--number-int-cols
Number of INT columns to use if --
auto-generate-sql is specified
--number-of-queries
Limit each client to approximately
this number of queries
--only-print
Do not connect to databases.
mysqlslap only prints what it would
have done
--password
Password to use when connecting
to server
--pipe
Connect to server using named
pipe (Windows only)
--plugin-dir
Directory where plugins are
installed
--port
TCP/IP port number for
connection
--post-query
File or string containing the
statement to execute after the
tests have completed

Option Name
Description
Introduced
--post-system
String to execute using system()
after the tests have completed
--pre-query
File or string containing the
statement to execute before
running the tests
--pre-system
String to execute using system()
before running the tests
--print-defaults
Print default options
--protocol
Transport protocol to use
--query
File or string containing the
SELECT statement to use for
retrieving data
--secure-auth
Do not send passwords to server
in old (pre-4.1) format
5.6.17
--shared-memory-base-name
Shared-memory name for shared-
memory connections (Windows
only)
--silent
Silent mode
--socket
Unix socket file or Windows
named pipe to use
--ssl
Enable connection encryption
--ssl-ca
File that contains list of trusted
SSL Certificate Authorities
--ssl-capath
Directory that contains trusted
SSL Certificate Authority
certificate files
--ssl-cert
File that contains X.509 certificate
--ssl-cipher
Permissible ciphers for connection
encryption
--ssl-crl
File that contains certificate
revocation lists
--ssl-crlpath
Directory that contains certificate
revocation-list files
--ssl-key
File that contains X.509 key
--ssl-mode
Desired security state of
connection to server
5.6.30
--ssl-verify-server-cert
Verify host name against server
certificate Common Name identity
--user
MySQL user name to use when
connecting to server
--verbose
Verbose mode
--version
Display version information and
exit

• --help, -?
Display a help message and exit.
• --auto-generate-sql, -a
Generate SQL statements automatically when they are not supplied in files or using command options.
• --auto-generate-sql-add-autoincrement
Add an AUTO_INCREMENT column to automatically generated tables.
• --auto-generate-sql-execute-number=N
Specify how many queries to generate automatically.
• --auto-generate-sql-guid-primary
Add a GUID-based primary key to automatically generated tables.
• --auto-generate-sql-load-type=type
Specify the test load type. The permissible values are read (scan tables), write (insert into tables),
key (read primary keys), update (update primary keys), or mixed (half inserts, half scanning selects).
The default is mixed.
• --auto-generate-sql-secondary-indexes=N
Specify how many secondary indexes to add to automatically generated tables. By default, none are
added.
• --auto-generate-sql-unique-query-number=N
How many different queries to generate for automatic tests. For example, if you run a key test that
performs 1000 selects, you can use this option with a value of 1000 to run 1000 unique queries, or with a
value of 50 to perform 50 different selects. The default is 10.
• --auto-generate-sql-unique-write-number=N
How many different queries to generate for --auto-generate-sql-write-number. The default is
10.
• --auto-generate-sql-write-number=N
How many row inserts to perform. The default is 100.
• --commit=N
How many statements to execute before committing. The default is 0 (no commits are done).
• --compress, -C
Compress all information sent between the client and the server if possible. See Section 4.2.6,
“Connection Compression Control”.
• --concurrency=N, -c N
The number of parallel clients to simulate.
• --create=value

The file or string containing the statement to use for creating the table.
• --create-schema=value
The schema in which to run the tests.
Note
If the --auto-generate-sql option is also given, mysqlslap drops the
schema at the end of the test run. To avoid this, use the --no-drop option as
well.
• --csv[=file_name]
Generate output in comma-separated values format. The output goes to the named file, or to the
standard output if no file is given.
• --debug[=debug_options], -# [debug_options]
Write a debugging log. A typical debug_options string is d:t:o,file_name. The default is d:t:o,/
tmp/mysqlslap.trace.
This option is available only if MySQL was built using WITH_DEBUG. MySQL release binaries provided
by Oracle are not built using this option.
• --debug-check
Print some debugging information when the program exits.
This option is available only if MySQL was built using WITH_DEBUG. MySQL release binaries provided
by Oracle are not built using this option.
• --debug-info, -T
Print debugging information and memory and CPU usage statistics when the program exits.
This option is available only if MySQL was built using WITH_DEBUG. MySQL release binaries provided
by Oracle are not built using this option.
• --default-auth=plugin
A hint about which client-side authentication plugin to use. See Section 6.2.11, “Pluggable
Authentication”.
• --defaults-extra-file=file_name
Read this option file after the global option file but (on Unix) before the user option file. If the file does
not exist or is otherwise inaccessible, an error occurs. If file_name is not an absolute path name, it is
interpreted relative to the current directory.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --defaults-file=file_name
Use only the given option file. If the file does not exist or is otherwise inaccessible, an error occurs. If
file_name is not an absolute path name, it is interpreted relative to the current directory.

Exception: Even with --defaults-file, client programs read .mylogin.cnf.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --defaults-group-suffix=str
Read not only the usual option groups, but also groups with the usual names and a suffix of str.
For example, mysqlslap normally reads the [client] and [mysqlslap] groups. If this option is
given as --defaults-group-suffix=_other, mysqlslap also reads the [client_other] and
[mysqlslap_other] groups.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --delimiter=str, -F str
The delimiter to use in SQL statements supplied in files or using command options.
• --detach=N
Detach (close and reopen) each connection after each N statements. The default is 0 (connections are
not detached).
• --enable-cleartext-plugin
Enable the mysql_clear_password cleartext authentication plugin. (See Section 6.4.1.5, “Client-Side
Cleartext Pluggable Authentication”.)
• --engine=engine_name, -e engine_name
The storage engine to use for creating tables.
• --host=host_name, -h host_name
Connect to the MySQL server on the given host.
• --iterations=N, -i N
The number of times to run the tests.
• --login-path=name
Read options from the named login path in the .mylogin.cnf login path file. A “login path” is an
option group containing options that specify which MySQL server to connect to and which account to
authenticate as. To create or modify a login path file, use the mysql_config_editor utility. See
Section 4.6.6, “mysql_config_editor — MySQL Configuration Utility”.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --no-drop
Prevent mysqlslap from dropping any schema it creates during the test run.

• --no-defaults
Do not read any option files. If program startup fails due to reading unknown options from an option file,
--no-defaults can be used to prevent them from being read.
The exception is that the .mylogin.cnf file is read in all cases, if it exists. This permits passwords to
be specified in a safer way than on the command line even when --no-defaults is used. To create
.mylogin.cnf, use the mysql_config_editor utility. See Section 4.6.6, “mysql_config_editor —
MySQL Configuration Utility”.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --number-char-cols=N, -x N
The number of VARCHAR columns to use if --auto-generate-sql is specified.
• --number-int-cols=N, -y N
The number of INT columns to use if --auto-generate-sql is specified.
• --number-of-queries=N
Limit each client to approximately this many queries. Query counting takes into account the statement
delimiter. For example, if you invoke mysqlslap as follows, the ; delimiter is recognized so that each
instance of the query string counts as two queries. As a result, 5 rows (not 10) are inserted.
mysqlslap --delimiter=";" --number-of-queries=10
          --query="use test;insert into t values(null)"
• --only-print
Do not connect to databases. mysqlslap only prints what it would have done.
• --password[=password], -p[password]
The password of the MySQL account used for connecting to the server. The password value is optional.
If not given, mysqlslap prompts for one. If given, there must be no space between --password= or -
p and the password following it. If no password option is specified, the default is to send no password.
Specifying a password on the command line should be considered insecure. To avoid giving the
password on the command line, use an option file. See Section 6.1.2.1, “End-User Guidelines for
Password Security”.
To explicitly specify that there is no password and that mysqlslap should not prompt for one, use the
--skip-password option.
• --pipe, -W
On Windows, connect to the server using a named pipe. This option applies only if the server was
started with the named_pipe system variable enabled to support named-pipe connections. In
addition, the user making the connection must be a member of the Windows group specified by the
named_pipe_full_access_group system variable.

• --plugin-dir=dir_name
The directory in which to look for plugins. Specify this option if the --default-auth option is used
to specify an authentication plugin but mysqlslap does not find it. See Section 6.2.11, “Pluggable
Authentication”.
• --port=port_num, -P port_num
For TCP/IP connections, the port number to use.
• --post-query=value
The file or string containing the statement to execute after the tests have completed. This execution is
not counted for timing purposes.
• --post-system=str
The string to execute using system() after the tests have completed. This execution is not counted for
timing purposes.
• --pre-query=value
The file or string containing the statement to execute before running the tests. This execution is not
counted for timing purposes.
• --pre-system=str
The string to execute using system() before running the tests. This execution is not counted for timing
purposes.
• --print-defaults
Print the program name and all options that it gets from option files.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --protocol={TCP|SOCKET|PIPE|MEMORY}
The transport protocol to use for connecting to the server. It is useful when the other connection
parameters normally result in use of a protocol other than the one you want. For details on the
permissible values, see Section 4.2.5, “Connection Transport Protocols”.
• --query=value, -q value
The file or string containing the SELECT statement to use for retrieving data.
• --secure-auth
Do not send passwords to the server in old (pre-4.1) format. This prevents connections except for
servers that use the newer password format. This option is enabled by default; use --skip-secure-
auth to disable it. This option was added in MySQL 5.6.17.
Note
Passwords that use the pre-4.1 hashing method are less secure than passwords
that use the native password hashing method and should be avoided. Pre-4.1
passwords are deprecated; expect support for them to be removed in a future
