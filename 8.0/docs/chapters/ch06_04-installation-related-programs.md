# 6.4 Installation-Related Programs

> Chapter: Chapter 6 MySQL Programs | Source PDF pages: 480–505

The following example shows how you might set up an option file for use with mysqld_multi. The order
in which the mysqld programs are started or stopped depends on the order in which they appear in the
option file. Group numbers need not form an unbroken sequence. The first and fifth [mysqldN] groups
were intentionally omitted from the example to illustrate that you can have “gaps” in the option file. This
gives you more flexibility.
# This is an example of a my.cnf file for mysqld_multi.
# Usually this file is located in home dir ~/.my.cnf or /etc/my.cnf
[mysqld_multi]
mysqld     = /usr/local/mysql/bin/mysqld_safe
mysqladmin = /usr/local/mysql/bin/mysqladmin
user       = multi_admin
password   = my_password
[mysqld2]
socket     = /tmp/mysql.sock2
port       = 3307
pid-file   = /usr/local/mysql/data2/hostname.pid2
datadir    = /usr/local/mysql/data2
language   = /usr/local/mysql/share/mysql/english
user       = unix_user1
[mysqld3]
mysqld     = /path/to/mysqld_safe
ledir      = /path/to/mysqld-binary/
mysqladmin = /path/to/mysqladmin
socket     = /tmp/mysql.sock3
port       = 3308
pid-file   = /usr/local/mysql/data3/hostname.pid3
datadir    = /usr/local/mysql/data3
language   = /usr/local/mysql/share/mysql/swedish
user       = unix_user2
[mysqld4]
socket     = /tmp/mysql.sock4
port       = 3309
pid-file   = /usr/local/mysql/data4/hostname.pid4
datadir    = /usr/local/mysql/data4
language   = /usr/local/mysql/share/mysql/estonia
user       = unix_user3
[mysqld6]
socket     = /tmp/mysql.sock6
port       = 3311
pid-file   = /usr/local/mysql/data6/hostname.pid6
datadir    = /usr/local/mysql/data6
language   = /usr/local/mysql/share/mysql/japanese
user       = unix_user4
See Section 6.2.2.2, “Using Option Files”.

## 6.4 Installation-Related Programs

The programs in this section are used when installing or upgrading MySQL.

### 6.4.1 comp_err — Compile MySQL Error Message File

comp_err creates the errmsg.sys file that is used by mysqld to determine the error messages to
display for different error codes. comp_err normally is run automatically when MySQL is built. It compiles
the errmsg.sys file from text-format error information in MySQL source distributions:

• As of MySQL 8.0.19, the error information comes from the messages_to_error_log.txt and
messages_to_clients.txt files in the share directory.
For more information about defining error messages, see the comments within those files, along with the
errmsg_readme.txt file.
• Prior to MySQL 8.0.19, the error information comes from the errmsg-utf8.txt file in the sql/share
directory.
comp_err also generates the mysqld_error.h, mysqld_ername.h, and mysqld_errmsg.h header
files.
Invoke comp_err like this:
comp_err [options]
comp_err supports the following options.
• --help, -?
Command-Line Format
--help
Type
Boolean
Default Value
false
Display a help message and exit.
• --charset=dir_name, -C dir_name
Command-Line Format
--charset
Type
String
Default Value
../share/charsets
The character set directory. The default is ../sql/share/charsets.
• --debug=debug_options, -# debug_options
Command-Line Format
--debug=options
Type
String
Default Value
d:t:O,/tmp/comp_err.trace
Write a debugging log. A typical debug_options string is d:t:O,file_name. The default is d:t:O,/
tmp/comp_err.trace.
• --debug-info, -T
Command-Line Format
--debug-info
Type
Boolean
Default Value
false
Print some debugging information when the program exits.

• --errmsg-file=file_name, -H file_name
Command-Line Format
--errmsg-file=name
Type
File name
Default Value
mysqld_errmsg.h
The name of the error message file. The default is mysqld_errmsg.h. This option was added in
MySQL 8.0.18.
• --header-file=file_name, -H file_name
Command-Line Format
--header-file=name
Type
File name
Default Value
mysqld_error.h
The name of the error header file. The default is mysqld_error.h.
• --in-file=file_name, -F file_name
Command-Line Format
--in-file=path
Type
File name
Default Value
[none]
The name of the input file. The default is ../share/errmsg-utf8.txt.
This option was removed in MySQL 8.0.19 and replaced by the --in-file-errlog and --in-file-
toclient options.
• --in-file-errlog=file_name, -e file_name
Command-Line Format
--in-file-errlog
Type
File name
Default Value
../share/messages_to_error_log.txt
The name of the input file that defines error messages intended to be written to the error log. The default
is ../share/messages_to_error_log.txt.
This option was added in MySQL 8.0.19.
• --in-file-toclient=file_name, -c file_name
Command-Line Format
--in-file-toclient=path
Type
File name
Default Value
../share/messages_to_clients.txt
The name of the input file that defines error messages intended to be written to clients. The default is
../share/messages_to_clients.txt.

This option was added in MySQL 8.0.19.
• --name-file=file_name, -N file_name
Command-Line Format
--name-file=name
Type
File name
Default Value
mysqld_ername.h
The name of the error name file. The default is mysqld_ername.h.
• --out-dir=dir_name, -D dir_name
Command-Line Format
--out-dir=path
Type
String
Default Value
../share/
The name of the output base directory. The default is ../sql/share/.
• --out-file=file_name, -O file_name
Command-Line Format
--out-file=name
Type
File name
Default Value
errmsg.sys
The name of the output file. The default is errmsg.sys.
• --version, -V
Command-Line Format
--version
Type
Boolean
Default Value
false
Display version information and exit.

### 6.4.2 mysql_secure_installation — Improve MySQL Installation Security

This program enables you to improve the security of your MySQL installation in the following ways:
• You can set a password for root accounts.
• You can remove root accounts that are accessible from outside the local host.
• You can remove anonymous-user accounts.
• You can remove the test database (which by default can be accessed by all users, even anonymous
users), and privileges that permit anyone to access databases with names that start with test_.
mysql_secure_installation helps you implement security recommendations similar to those
described at Section 2.9.4, “Securing the Initial MySQL Account”.

Normal usage is to connect to the local MySQL server; invoke mysql_secure_installation without
arguments:
mysql_secure_installation
When executed, mysql_secure_installation prompts you to determine which actions to perform.
The validate_password component can be used for password strength checking. If the plugin is not
installed, mysql_secure_installation prompts the user whether to install it. Any passwords entered
later are checked using the plugin if it is enabled.
Most of the usual MySQL client options such as --host and --port can be used on the command
line and in option files. For example, to connect to the local server over IPv6 using port 3307, use this
command:
mysql_secure_installation --host=::1 --port=3307
mysql_secure_installation supports the following options, which can be specified on the command
line or in the [mysql_secure_installation] and [client] groups of an option file. For information
about option files used by MySQL programs, see Section 6.2.2.2, “Using Option Files”.
Table 6.9 mysql_secure_installation Options
Option Name
Description
Deprecated
--defaults-extra-file
Read named option file in addition
to usual option files
--defaults-file
Read only named option file
--defaults-group-suffix
Option group suffix value
--help
Display help message and exit
--host
Host on which MySQL server is
located
--no-defaults
Read no option files
--password
Accepted but always
ignored. Whenever
mysql_secure_installation is
invoked, the user is prompted for
a password, regardless
--port
TCP/IP port number for
connection
--print-defaults
Print default options
--protocol
Transport protocol to use
--socket
Unix socket file or Windows
named pipe to use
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

Option Name
Description
Deprecated
--ssl-crl
File that contains certificate
revocation lists
--ssl-crlpath
Directory that contains certificate
revocation-list files
--ssl-fips-mode
Whether to enable FIPS mode on
client side
Yes
--ssl-key
File that contains X.509 key
--ssl-mode
Desired security state of
connection to server
--ssl-session-data
File that contains SSL session
data
--ssl-session-data-continue-on-
failed-reuse
Whether to establish connections
if session reuse fails
--tls-ciphersuites
Permissible TLSv1.3 ciphersuites
for encrypted connections
--tls-version
Permissible TLS protocols for
encrypted connections
--use-default
Execute with no user interactivity
--user
MySQL user name to use when
connecting to server
• --help, -?
Command-Line Format
--help
Display a help message and exit.
• --defaults-extra-file=file_name
Command-Line Format
--defaults-extra-file=file_name
Type
File name
Read this option file after the global option file but (on Unix) before the user option file. If the file does
not exist or is otherwise inaccessible, an error occurs. If file_name is not an absolute path name, it is
interpreted relative to the current directory.
For additional information about this and other option-file options, see Section 6.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --defaults-file=file_name
Command-Line Format
--defaults-file=file_name
Type
File name
Use only the given option file. If the file does not exist or is otherwise inaccessible, an error occurs. If
file_name is not an absolute path name, it is interpreted relative to the current directory.

For additional information about this and other option-file options, see Section 6.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --defaults-group-suffix=str
Command-Line Format
--defaults-group-suffix=str
Type
String
Read not only the usual option groups, but also groups with the usual names and a suffix
of str. For example, mysql_secure_installation normally reads the [client] and
[mysql_secure_installation] groups. If this option is given as --defaults-group-
suffix=_other, mysql_secure_installation also reads the [client_other] and
[mysql_secure_installation_other] groups.
For additional information about this and other option-file options, see Section 6.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --host=host_name, -h host_name
Command-Line Format
--host
Connect to the MySQL server on the given host.
• --no-defaults
Command-Line Format
--no-defaults
Do not read any option files. If program startup fails due to reading unknown options from an option file,
--no-defaults can be used to prevent them from being read.
The exception is that the .mylogin.cnf file is read in all cases, if it exists. This permits passwords to
be specified in a safer way than on the command line even when --no-defaults is used. To create
.mylogin.cnf, use the mysql_config_editor utility. See Section 6.6.7, “mysql_config_editor —
MySQL Configuration Utility”.
For additional information about this and other option-file options, see Section 6.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --password=password, -p password
Command-Line Format
--password=password
Type
String
Default Value
[none]
This option is accepted but ignored. Whether or not this option is used,
mysql_secure_installation always prompts the user for a password.
• --port=port_num, -P port_num
Command-Line Format
--port=port_num

Type
Numeric
Default Value
3306
For TCP/IP connections, the port number to use.
• --print-defaults
Command-Line Format
--print-defaults
Print the program name and all options that it gets from option files.
For additional information about this and other option-file options, see Section 6.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --protocol={TCP|SOCKET|PIPE|MEMORY}
Command-Line Format
--protocol=type
Type
String
Default Value
[see text]
Valid Values
TCP
SOCKET
PIPE
MEMORY
The transport protocol to use for connecting to the server. It is useful when the other connection
parameters normally result in use of a protocol other than the one you want. For details on the
permissible values, see Section 6.2.7, “Connection Transport Protocols”.
• --socket=path, -S path
Command-Line Format
--socket={file_name|pipe_name}
Type
String
For connections to localhost, the Unix socket file to use, or, on Windows, the name of the named pipe
to use.
On Windows, this option applies only if the server was started with the named_pipe system variable
enabled to support named-pipe connections. In addition, the connection must be a member of the
Windows group specified by the named_pipe_full_access_group system variable.
• --ssl*

• --ssl-fips-mode={OFF|ON|STRICT}
Command-Line Format
--ssl-fips-mode={OFF|ON|STRICT}
Deprecated
Yes
Type
Enumeration
Default Value
OFF
Valid Values
OFF
ON
STRICT
Controls whether to enable FIPS mode on the client side. The --ssl-fips-mode option differs from
other --ssl-xxx options in that it is not used to establish encrypted connections, but rather to affect
which cryptographic operations to permit. See Section 8.8, “FIPS Support”.
These --ssl-fips-mode values are permitted:
• OFF: Disable FIPS mode.
• ON: Enable FIPS mode.
• STRICT: Enable “strict” FIPS mode.
Note
If the OpenSSL FIPS Object Module is not available, the only permitted value for
--ssl-fips-mode is OFF. In this case, setting --ssl-fips-mode to ON or
STRICT causes the client to produce a warning at startup and to operate in non-
FIPS mode.
As of MySQL 8.0.34, this option is deprecated. Expect it to be removed in a future version of MySQL.
• --tls-ciphersuites=ciphersuite_list
Command-Line Format
--tls-ciphersuites=ciphersuite_list
Type
String
The permissible ciphersuites for encrypted connections that use TLSv1.3. The value is a list of one or
more colon-separated ciphersuite names. The ciphersuites that can be named for this option depend
on the SSL library used to compile MySQL. For details, see Section 8.3.2, “Encrypted Connection TLS
Protocols and Ciphers”.
This option was added in MySQL 8.0.16.
• --tls-version=protocol_list
Command-Line Format
--tls-version=protocol_list

TLSv1,TLSv1.1,TLSv1.2 (otherwise)
The permissible TLS protocols for encrypted connections. The value is a list of one or more comma-
separated protocol names. The protocols that can be named for this option depend on the SSL library
used to compile MySQL. For details, see Section 8.3.2, “Encrypted Connection TLS Protocols and
Ciphers”.
• --use-default
Command-Line Format
--use-default
Type
Boolean
Execute noninteractively. This option can be used for unattended installation operations.
• --user=user_name, -u user_name
Command-Line Format
--user=user_name
Type
String
The user name of the MySQL account to use for connecting to the server.

### 6.4.3 mysql_ssl_rsa_setup — Create SSL/RSA Files

Note
mysql_ssl_rsa_setup is deprecated as of MySQL 8.0.34. Instead, consider
using MySQL server to generate missing SSL and RSA files automatically at startup
(see Automatic SSL and RSA File Generation).
This program creates the SSL certificate and key files and RSA key-pair files required to support secure
connections using SSL and secure password exchange using RSA over unencrypted connections, if those
files are missing. mysql_ssl_rsa_setup can also be used to create new SSL files if the existing ones
have expired.
Note
mysql_ssl_rsa_setup uses the openssl command, so its use is contingent on
having OpenSSL installed on your machine.
Another way to generate SSL and RSA files, for MySQL distributions compiled
using OpenSSL, is to have the server generate them automatically. See
Section 8.3.3.1, “Creating SSL and RSA Certificates and Keys using MySQL”.
Important
mysql_ssl_rsa_setup helps lower the barrier to using SSL by making
it easier to generate the required files. However, certificates generated by
mysql_ssl_rsa_setup are self-signed, which is not very secure. After you gain
experience using the files created by mysql_ssl_rsa_setup, consider obtaining
a CA certificate from a registered certificate authority.
Invoke mysql_ssl_rsa_setup like this:

mysql_ssl_rsa_setup [options]
Typical options are --datadir to specify where to create the files, and --verbose to see the openssl
commands that mysql_ssl_rsa_setup executes.
mysql_ssl_rsa_setup attempts to create SSL and RSA files using a default set of file names. It works
as follows:
1. mysql_ssl_rsa_setup checks for the openssl binary at the locations specified by the PATH
environment variable. If openssl is not found, mysql_ssl_rsa_setup does nothing. If openssl
is present, mysql_ssl_rsa_setup looks for default SSL and RSA files in the MySQL data directory
specified by the --datadir option, or the compiled-in data directory if the --datadir option is not
given.
2. mysql_ssl_rsa_setup checks the data directory for SSL files with the following names:
ca.pem
server-cert.pem
server-key.pem
3. If any of those files are present, mysql_ssl_rsa_setup creates no SSL files. Otherwise, it invokes
openssl to create them, plus some additional files:
ca.pem               Self-signed CA certificate
ca-key.pem           CA private key
server-cert.pem      Server certificate
server-key.pem       Server private key
client-cert.pem      Client certificate
client-key.pem       Client private key
These files enable secure client connections using SSL; see Section 8.3.1, “Configuring MySQL to Use
Encrypted Connections”.
4. mysql_ssl_rsa_setup checks the data directory for RSA files with the following names:
private_key.pem      Private member of private/public key pair
public_key.pem       Public member of private/public key pair
5. If any of these files are present, mysql_ssl_rsa_setup creates no RSA files. Otherwise, it invokes
openssl to create them. These files enable secure password exchange using RSA over unencrypted
connections for accounts authenticated by the sha256_password or caching_sha2_password
plugin; see Section 8.4.1.3, “SHA-256 Pluggable Authentication”, and Section 8.4.1.2, “Caching SHA-2
Pluggable Authentication”.
For information about the characteristics of files created by mysql_ssl_rsa_setup, see Section 8.3.3.1,
“Creating SSL and RSA Certificates and Keys using MySQL”.
At startup, the MySQL server automatically uses the SSL files created by mysql_ssl_rsa_setup to
enable SSL if no explicit SSL options are given other than --ssl (possibly along with ssl_cipher).
If you prefer to designate the files explicitly, invoke clients with the --ssl-ca, --ssl-cert, and --
ssl-key options at startup to name the ca.pem, server-cert.pem, and server-key.pem files,
respectively.
The server also automatically uses the RSA files created by mysql_ssl_rsa_setup to enable RSA if no
explicit RSA options are given.
If the server is SSL-enabled, clients use SSL by default for the connection. To specify certificate and key
files explicitly, use the --ssl-ca, --ssl-cert, and --ssl-key options to name the ca.pem, client-
cert.pem, and client-key.pem files, respectively. However, some additional client setup may be

required first because mysql_ssl_rsa_setup by default creates those files in the data directory. The
permissions for the data directory normally enable access only to the system account that runs the MySQL
server, so client programs cannot use files located there. To make the files available, copy them to a
directory that is readable (but not writable) by clients:
• For local clients, the MySQL installation directory can be used. For example, if the data directory is a
subdirectory of the installation directory and your current location is the data directory, you can copy the
files like this:
cp ca.pem client-cert.pem client-key.pem ..
• For remote clients, distribute the files using a secure channel to ensure they are not tampered with
during transit.
If the SSL files used for a MySQL installation have expired, you can use mysql_ssl_rsa_setup to
create new ones:
1. Stop the server.
2. Rename or remove the existing SSL files. You may wish to make a backup of them first. (The RSA files
do not expire, so you need not remove them. mysql_ssl_rsa_setup can see that they exist and
does not overwrite them.)
3. Run mysql_ssl_rsa_setup with the --datadir option to specify where to create the new files.
4. Restart the server.
mysql_ssl_rsa_setup supports the following command-line options, which can be specified on
the command line or in the [mysql_ssl_rsa_setup] and [mysqld] groups of an option file. For
information about option files used by MySQL programs, see Section 6.2.2.2, “Using Option Files”.
Table 6.10 mysql_ssl_rsa_setup Options
Option Name
Description
--datadir
Path to data directory
--help
Display help message and exit
--suffix
Suffix for X.509 certificate Common Name attribute
--uid
Name of effective user to use for file permissions
--verbose
Verbose mode
--version
Display version information and exit
• --help, ?
Command-Line Format
--help
Display a help message and exit.
• --datadir=dir_name
Command-Line Format
--datadir=dir_name
Type
Directory name

The path to the directory that mysql_ssl_rsa_setup should check for default SSL and RSA files and
in which it should create files if they are missing. The default is the compiled-in data directory.
• --suffix=str
Command-Line Format
--suffix=str
Type
String
The suffix for the Common Name attribute in X.509 certificates. The suffix value is limited to 17
characters. The default is based on the MySQL version number.
• --uid=name, -v
Command-Line Format
--uid=name
The name of the user who should be the owner of any created files. The value is a user name, not a
numeric user ID. In the absence of this option, files created by mysql_ssl_rsa_setup are owned by
the user who executes it. This option is valid only if you execute the program as root on a system that
supports the chown() system call.
• --verbose, -v
Command-Line Format
--verbose
Verbose mode. Produce more output about what the program does. For example, the program shows
the openssl commands it runs, and produces output to indicate whether it skips SSL or RSA file
creation because some default file already exists.
• --version, -V
Command-Line Format
--version
Display version information and exit.

### 6.4.4 mysql_tzinfo_to_sql — Load the Time Zone Tables

The mysql_tzinfo_to_sql program loads the time zone tables in the mysql database. It is used
on systems that have a zoneinfo database (the set of files describing time zones). Examples of such
systems are Linux, FreeBSD, Solaris, and macOS. One likely location for these files is the /usr/share/
zoneinfo directory (/usr/share/lib/zoneinfo on Solaris). If your system does not have a zoneinfo
database, you can use the downloadable package described in Section 7.1.15, “MySQL Server Time Zone
Support”.
mysql_tzinfo_to_sql can be invoked several ways:
mysql_tzinfo_to_sql tz_dir
mysql_tzinfo_to_sql tz_file tz_name
mysql_tzinfo_to_sql --leap tz_file
For the first invocation syntax, pass the zoneinfo directory path name to mysql_tzinfo_to_sql and
send the output into the mysql program. For example:

mysql_tzinfo_to_sql /usr/share/zoneinfo | mysql -u root mysql
mysql_tzinfo_to_sql reads your system's time zone files and generates SQL statements from them.
mysql processes those statements to load the time zone tables.
The second syntax causes mysql_tzinfo_to_sql to load a single time zone file tz_file that
corresponds to a time zone name tz_name:
mysql_tzinfo_to_sql tz_file tz_name | mysql -u root mysql
If your time zone needs to account for leap seconds, invoke mysql_tzinfo_to_sql using the third
syntax, which initializes the leap second information. tz_file is the name of your time zone file:
mysql_tzinfo_to_sql --leap tz_file | mysql -u root mysql
After running mysql_tzinfo_to_sql, it is best to restart the server so that it does not continue to use
any previously cached time zone data.

### 6.4.5 mysql_upgrade — Check and Upgrade MySQL Tables

Note
As of MySQL 8.0.16, the MySQL server performs the upgrade tasks previously
handled by mysql_upgrade (for details, see Section 3.4, “What the MySQL
Upgrade Process Upgrades”). Consequently, mysql_upgrade is unneeded and is
deprecated as of that version; expect it to be removed in a future version of MySQL.
Because mysql_upgrade no longer performs upgrade tasks, it exits with status 0
unconditionally.
Each time you upgrade MySQL, you should execute mysql_upgrade, which looks for incompatibilities
with the upgraded MySQL server:
• It upgrades the system tables in the mysql schema so that you can take advantage of new privileges or
capabilities that might have been added.
• It upgrades the Performance Schema, INFORMATION_SCHEMA, and sys schema.
• It examines user schemas.
If mysql_upgrade finds that a table has a possible incompatibility, it performs a table check and, if
problems are found, attempts a table repair. If the table cannot be repaired, see Section 3.14, “Rebuilding
or Repairing Tables or Indexes” for manual table repair strategies.
mysql_upgrade communicates directly with the MySQL server, sending it the SQL statements required to
perform an upgrade.
Caution
You should always back up your current MySQL installation before performing an
upgrade. See Section 9.2, “Database Backup Methods”.
Some upgrade incompatibilities may require special handling before upgrading
your MySQL installation and running mysql_upgrade. See Chapter 3, Upgrading
MySQL, for instructions on determining whether any such incompatibilities apply to
your installation and how to handle them.
Use mysql_upgrade like this:

1. Ensure that the server is running.
2. Invoke mysql_upgrade to upgrade the system tables in the mysql schema and check and repair
tables in other schemas:
mysql_upgrade [options]
3. Stop the server and restart it so that any system table changes take effect.
If you have multiple MySQL server instances to upgrade, invoke mysql_upgrade with connection
parameters appropriate for connecting to each of the desired servers. For example, with servers running
on the local host on parts 3306 through 3308, upgrade each of them by connecting to the appropriate port:
mysql_upgrade --protocol=tcp -P 3306 [other_options]
mysql_upgrade --protocol=tcp -P 3307 [other_options]
mysql_upgrade --protocol=tcp -P 3308 [other_options]
For local host connections on Unix, the --protocol=tcp option forces a connection using TCP/IP rather
than the Unix socket file.
By default, mysql_upgrade runs as the MySQL root user. If the root password is expired when you run
mysql_upgrade, it displays a message that your password is expired and that mysql_upgrade failed
as a result. To correct this, reset the root password to unexpire it and run mysql_upgrade again. First,
connect to the server as root:
$> mysql -u root -p
Enter password: ****  <- enter root password here
Reset the password using ALTER USER:
mysql> ALTER USER USER() IDENTIFIED BY 'root-password';
Then exit mysql and run mysql_upgrade again:
$> mysql_upgrade [options]
Note
If you run the server with the disabled_storage_engines system variable set
to disable certain storage engines (for example, MyISAM), mysql_upgrade might
fail with an error like this:
mysql_upgrade: [ERROR] 3161: Storage engine MyISAM is disabled
(Table creation is disallowed).
To handle this, restart the server with disabled_storage_engines disabled.
Then you should be able to run mysql_upgrade successfully. After that, restart
the server with disabled_storage_engines set to its original value.
Unless invoked with the --upgrade-system-tables option, mysql_upgrade processes all tables in
all user schemas as necessary. Table checking might take a long time to complete. Each table is locked
and therefore unavailable to other sessions while it is being processed. Check and repair operations can
be time-consuming, particularly for large tables. Table checking uses the FOR UPGRADE option of the
CHECK TABLE statement. For details about what this option entails, see Section 15.7.3.2, “CHECK TABLE
Statement”.
mysql_upgrade marks all checked and repaired tables with the current MySQL version number. This
ensures that the next time you run mysql_upgrade with the same version of the server, it can be
determined whether there is any need to check or repair a given table again.

mysql_upgrade saves the MySQL version number in a file named mysql_upgrade_info in the data
directory. This is used to quickly check whether all tables have been checked for this release so that table-
checking can be skipped. To ignore this file and perform the check regardless, use the --force option.
Note
The mysql_upgrade_info file is deprecated; expect it to be removed in a future
version of MySQL.
mysql_upgrade checks mysql.user system table rows and, for any row with an empty plugin column,
sets that column to 'mysql_native_password' if the credentials use a hash format compatible with
that plugin. Rows with a pre-4.1 password hash must be upgraded manually.
mysql_upgrade does not upgrade the contents of the time zone tables or help tables. For upgrade
instructions, see Section 7.1.15, “MySQL Server Time Zone Support”, and Section 7.1.17, “Server-Side
Help Support”.
Unless invoked with the --skip-sys-schema option, mysql_upgrade installs the sys schema if it is
not installed, and upgrades it to the current version otherwise. An error occurs if a sys schema exists but
has no version view, on the assumption that its absence indicates a user-created schema:
A sys schema exists with no sys.version view. If
you have a user created sys schema, this must be renamed for the
upgrade to succeed.
To upgrade in this case, remove or rename the existing sys schema first.
mysql_upgrade supports the following options, which can be specified on the command line or in the
[mysql_upgrade] and [client] groups of an option file. For information about option files used by
MySQL programs, see Section 6.2.2.2, “Using Option Files”.
Table 6.11 mysql_upgrade Options
Option Name
Description
Deprecated
--bind-address
Use specified network interface to
connect to MySQL Server
--character-sets-dir
Directory where character sets are
installed
--compress
Compress all information sent
between client and server
Yes
--compression-algorithms
Permitted compression algorithms
for connections to server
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
Deprecated
--defaults-extra-file
Read named option file in addition
to usual option files
--defaults-file
Read only named option file
--defaults-group-suffix
Option group suffix value
--force
Force execution even if
mysql_upgrade has already been
executed for current MySQL
version
--get-server-public-key
Request RSA public key from
server
--help
Display help message and exit
--host
Host on which MySQL server is
located
--login-path
Read login path options
from .mylogin.cnf
--max-allowed-packet
Maximum packet length to send to
or receive from server
--net-buffer-length
Buffer size for TCP/IP and socket
communication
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
--server-public-key-path
Path name to file containing RSA
public key
--shared-memory-base-name
Shared-memory name for shared-
memory connections (Windows
only)
--skip-sys-schema
Do not install or upgrade sys
schema
--socket
Unix socket file or Windows
named pipe to use
--ssl-ca
File that contains list of trusted
SSL Certificate Authorities
--ssl-capath
Directory that contains trusted
SSL Certificate Authority
certificate files

Option Name
Description
Deprecated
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
--ssl-fips-mode
Whether to enable FIPS mode on
client side
Yes
--ssl-key
File that contains X.509 key
--ssl-mode
Desired security state of
connection to server
--ssl-session-data
File that contains SSL session
data
--ssl-session-data-continue-on-
failed-reuse
Whether to establish connections
if session reuse fails
--tls-ciphersuites
Permissible TLSv1.3 ciphersuites
for encrypted connections
--tls-version
Permissible TLS protocols for
encrypted connections
--upgrade-system-tables
Update only system tables, not
user schemas
--user
MySQL user name to use when
connecting to server
--verbose
Verbose mode
--version-check
Check for proper server version
--write-binlog
Write all statements to binary log
--zstd-compression-level
Compression level for connections
to server that use zstd
compression
• --help
Command-Line Format
--help
Display a short help message and exit.
• --bind-address=ip_address
Command-Line Format
--bind-address=ip_address
On a computer having multiple network interfaces, use this option to select which interface to use for
connecting to the MySQL server.
• --character-sets-dir=dir_name

Command-Line Format
--character-sets-dir=dir_name
Type
Directory name
The directory where character sets are installed. See Section 12.15, “Character Set Configuration”.
• --compress, -C
Command-Line Format
--compress[={OFF|ON}]
Deprecated
Yes
Type
Boolean
Default Value
OFF
Compress all information sent between the client and the server if possible. See Section 6.2.8,
“Connection Compression Control”.
As of MySQL 8.0.18, this option is deprecated. Expect it to be removed in a future version of MySQL.
See Configuring Legacy Connection Compression.
• --compression-algorithms=value
Command-Line Format
--compression-algorithms=value
Type
Set
Default Value
uncompressed
Valid Values
zlib
zstd
uncompressed
The permitted compression algorithms for connections to the server. The available algorithms are
the same as for the protocol_compression_algorithms system variable. The default value is
uncompressed.
For more information, see Section 6.2.8, “Connection Compression Control”.
This option was added in MySQL 8.0.18.
• --debug[=debug_options], -# [debug_options]
Command-Line Format
--debug[=#]
Type
String
Default Value
d:t:O,/tmp/mysql_upgrade.trace

• --debug-check
Command-Line Format
--debug-check
Type
Boolean
Print some debugging information when the program exits.
• --debug-info, -T
Command-Line Format
--debug-info
Type
Boolean
Default Value
FALSE
Print debugging information and memory and CPU usage statistics when the program exits.
• --default-auth=plugin
Command-Line Format
--default-auth=plugin
Type
String
A hint about which client-side authentication plugin to use. See Section 8.2.17, “Pluggable
Authentication”.
• --default-character-set=charset_name
Command-Line Format
--default-character-set=name
Type
String
Use charset_name as the default character set. See Section 12.15, “Character Set Configuration”.
• --defaults-extra-file=file_name
Command-Line Format
--defaults-extra-file=file_name
Type
File name
Read this option file after the global option file but (on Unix) before the user option file. If the file does
not exist or is otherwise inaccessible, an error occurs. If file_name is not an absolute path name, it is
interpreted relative to the current directory.
For additional information about this and other option-file options, see Section 6.2.2.3, “Command-Line

Type
File name
Use only the given option file. If the file does not exist or is otherwise inaccessible, an error occurs. If
file_name is not an absolute path name, it is interpreted relative to the current directory.
For additional information about this and other option-file options, see Section 6.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --defaults-group-suffix=str
Command-Line Format
--defaults-group-suffix=str
Type
String
Read not only the usual option groups, but also groups with the usual names and a suffix of str.
For example, mysql_upgrade normally reads the [client] and [mysql_upgrade] groups. If
this option is given as --defaults-group-suffix=_other, mysql_upgrade also reads the
[client_other] and [mysql_upgrade_other] groups.
For additional information about this and other option-file options, see Section 6.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --force
Command-Line Format
--force
Type
Boolean
Ignore the mysql_upgrade_info file and force execution even if mysql_upgrade has already been
executed for the current version of MySQL.
• --get-server-public-key
Command-Line Format
--get-server-public-key
Type
Boolean
Request from the server the public key required for RSA key pair-based password exchange. This option
applies to clients that authenticate with the caching_sha2_password authentication plugin. For that
plugin, the server does not send the public key unless requested. This option is ignored for accounts that
do not authenticate with that plugin. It is also ignored if RSA-based password exchange is not used, as is
the case when the client connects to the server using a secure connection.
If --server-public-key-path=file_name is given and specifies a valid public key file, it takes
precedence over --get-server-public-key.
For information about the caching_sha2_password plugin, see Section 8.4.1.2, “Caching SHA-2
Pluggable Authentication”.
• --host=host_name, -h host_name
Command-Line Format
--host=name
Type
String

Connect to the MySQL server on the given host.
• --login-path=name
Command-Line Format
--login-path=name
Type
String
Read options from the named login path in the .mylogin.cnf login path file. A “login path” is an
option group containing options that specify which MySQL server to connect to and which account to
authenticate as. To create or modify a login path file, use the mysql_config_editor utility. See
Section 6.6.7, “mysql_config_editor — MySQL Configuration Utility”.
For additional information about this and other option-file options, see Section 6.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --max-allowed-packet=value
Command-Line Format
--max-allowed-packet=value
Type
Integer
Default Value
25165824
Minimum Value
4096
Maximum Value
2147483648
The maximum size of the buffer for client/server communication. The default value is 24MB. The
minimum and maximum values are 4KB and 2GB.
• --net-buffer-length=value
Command-Line Format
--net-buffer-length=value
Type
Integer
Default Value
1047552
Minimum Value
4096
Maximum Value
16777216
The initial size of the buffer for client/server communication. The default value is 1MB − 1KB. The
minimum and maximum values are 4KB and 16MB.
• --no-defaults
Command-Line Format
--no-defaults

.mylogin.cnf, use the mysql_config_editor utility. See Section 6.6.7, “mysql_config_editor —
MySQL Configuration Utility”.
For additional information about this and other option-file options, see Section 6.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --password[=password], -p[password]
Command-Line Format
--password[=name]
Type
String
The password of the MySQL account used for connecting to the server. The password value is optional.
If not given, mysql_upgrade prompts for one. If given, there must be no space between --password=
or -p and the password following it. If no password option is specified, the default is to send no
password.
Specifying a password on the command line should be considered insecure. To avoid giving the
password on the command line, use an option file. See Section 8.1.2.1, “End-User Guidelines for
Password Security”.
To explicitly specify that there is no password and that mysql_upgrade should not prompt for one, use
the --skip-password option.
• --pipe, -W
Command-Line Format
--pipe
Type
String
On Windows, connect to the server using a named pipe. This option applies only if the server was
started with the named_pipe system variable enabled to support named-pipe connections. In
addition, the user making the connection must be a member of the Windows group specified by the
named_pipe_full_access_group system variable.
• --plugin-dir=dir_name
Command-Line Format
--plugin-dir=dir_name
Type
Directory name
The directory in which to look for plugins. Specify this option if the --default-auth option is used to
specify an authentication plugin but mysql_upgrade does not find it. See Section 8.2.17, “Pluggable
Authentication”.
• --port=port_num, -P port_num
Command-Line Format
--port=#

• --print-defaults
Command-Line Format
--print-defaults
Print the program name and all options that it gets from option files.
• --protocol={TCP|SOCKET|PIPE|MEMORY}
Command-Line Format
--protocol=name
Type
String
The transport protocol to use for connecting to the server. It is useful when the other connection
parameters normally result in use of a protocol other than the one you want. For details on the
permissible values, see Section 6.2.7, “Connection Transport Protocols”.
• --server-public-key-path=file_name
Command-Line Format
--server-public-key-path=file_name
Type
File name
The path name to a file in PEM format containing a client-side copy of the public key required by the
server for RSA key pair-based password exchange. This option applies to clients that authenticate with
the sha256_password or caching_sha2_password authentication plugin. This option is ignored for
accounts that do not authenticate with one of those plugins. It is also ignored if RSA-based password
exchange is not used, as is the case when the client connects to the server using a secure connection.
If --server-public-key-path=file_name is given and specifies a valid public key file, it takes
precedence over --get-server-public-key.
For sha256_password, this option applies only if MySQL was built using OpenSSL.
For information about the sha256_password and caching_sha2_password plugins, see
Section 8.4.1.3, “SHA-256 Pluggable Authentication”, and Section 8.4.1.2, “Caching SHA-2 Pluggable
Authentication”.
• --shared-memory-base-name=name
Command-Line Format
--shared-memory-base-name=name
Platform Specific
Windows
On Windows, the shared-memory name to use for connections made using shared memory to a local
server. The default value is MYSQL. The shared-memory name is case-sensitive.
This option applies only if the server was started with the shared memory system variable enabled to

Default Value
FALSE
By default, mysql_upgrade installs the sys schema if it is not installed, and upgrades it to the current
version otherwise. The --skip-sys-schema option suppresses this behavior.
• --socket=path, -S path
Command-Line Format
--socket={file_name|pipe_name}
Type
String
For connections to localhost, the Unix socket file to use, or, on Windows, the name of the named pipe
to use.
On Windows, this option applies only if the server was started with the named_pipe system variable
enabled to support named-pipe connections. In addition, the user making the connection must be a
member of the Windows group specified by the named_pipe_full_access_group system variable.
• --ssl*
Options that begin with --ssl specify whether to connect to the server using encryption and indicate
where to find SSL keys and certificates. See Command Options for Encrypted Connections.
• --ssl-fips-mode={OFF|ON|STRICT}
Command-Line Format
--ssl-fips-mode={OFF|ON|STRICT}
Deprecated
Yes
Type
Enumeration
Default Value
OFF
Valid Values
OFF
ON
STRICT
Controls whether to enable FIPS mode on the client side. The --ssl-fips-mode option differs from
other --ssl-xxx options in that it is not used to establish encrypted connections, but rather to affect
which cryptographic operations to permit. See Section 8.8, “FIPS Support”.
These --ssl-fips-mode values are permitted:
• OFF: Disable FIPS mode.
• ON: Enable FIPS mode.
• STRICT: Enable “strict” FIPS mode.
Note
If the OpenSSL FIPS Object Module is not available, the only permitted value for
--ssl-fips-mode is OFF. In this case, setting --ssl-fips-mode to ON or
STRICT causes the client to produce a warning at startup and to operate in non-
FIPS mode.

As of MySQL 8.0.34, this option is deprecated. Expect it to be removed in a future version of MySQL.
• --tls-ciphersuites=ciphersuite_list
Command-Line Format
--tls-ciphersuites=ciphersuite_list
Type
String
The permissible ciphersuites for encrypted connections that use TLSv1.3. The value is a list of one or
more colon-separated ciphersuite names. The ciphersuites that can be named for this option depend
on the SSL library used to compile MySQL. For details, see Section 8.3.2, “Encrypted Connection TLS
Protocols and Ciphers”.
This option was added in MySQL 8.0.16.
• --tls-version=protocol_list
Command-Line Format
--tls-version=protocol_list
Type
String
Default Value
TLSv1,TLSv1.1,TLSv1.2,TLSv1.3 (OpenSSL
1.1.1 or higher)
TLSv1,TLSv1.1,TLSv1.2 (otherwise)
The permissible TLS protocols for encrypted connections. The value is a list of one or more comma-
separated protocol names. The protocols that can be named for this option depend on the SSL library
used to compile MySQL. For details, see Section 8.3.2, “Encrypted Connection TLS Protocols and
Ciphers”.
• --upgrade-system-tables, -s
Command-Line Format
--upgrade-system-tables
Type
Boolean
Upgrade only the system tables in the mysql schema, do not upgrade user schemas.
• --user=user_name, -u user_name
Command-Line Format
--user=name
Type
String
The user name of the MySQL account to use for connecting to the server. The default user name is
root.
