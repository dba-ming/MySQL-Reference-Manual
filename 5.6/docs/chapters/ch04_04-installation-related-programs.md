# 4.4 Installation-Related Programs

> Chapter: Chapter 4 MySQL Programs | Source PDF pages: 350–364

user       = unix_user4
See Section 4.2.2.2, “Using Option Files”.

## 4.4 Installation-Related Programs

The programs in this section are used when installing or upgrading MySQL.

### 4.4.1 comp_err — Compile MySQL Error Message File

comp_err creates the errmsg.sys file that is used by mysqld to determine the error messages to
display for different error codes. comp_err normally is run automatically when MySQL is built. It compiles
the errmsg.sys file from the text-format error information file located at sql/share/errmsg-utf8.txt
in MySQL source distributions.
comp_err also generates the mysqld_error.h, mysqld_ername.h, and sql_state.h header files.
For more information about how error messages are defined, see the MySQL Internals Manual.
Invoke comp_err like this:
comp_err [options]
comp_err supports the following options.
• --help, -?
Display a help message and exit.
• --charset=dir_name, -C dir_name
The character set directory. The default is ../sql/share/charsets.
• --debug=debug_options, -# debug_options
Write a debugging log. A typical debug_options string is d:t:O,file_name. The default is d:t:O,/
tmp/comp_err.trace.
• --debug-info, -T
Print some debugging information when the program exits.
• --header-file=file_name, -H file_name
The name of the error header file. The default is mysqld_error.h.
• --in-file=file_name, -F file_name
The name of the input file that defines error messages. The default is ../sql/share/errmsg-
utf8.txt.
• --name-file=file_name, -N file_name
The name of the error name file. The default is mysqld_ername.h.
• --out-dir=dir_name, -D dir_name
The name of the output base directory. The default is ../sql/share/.
• --out-file=file_name, -O file_name

The name of the output file. The default is errmsg.sys.
• --state-file=file_name, -S file_name
The name for the SQLSTATE header file. The default is sql_state.h.
• --version, -V
Display version information and exit.

### 4.4.2 mysqlbug — Generate Bug Report

This program is obsolete. It is deprecated as of MySQL 5.6.19 and is removed in MySQL 5.7.
The normal way to report bugs is to visit http://bugs.mysql.com/, which is the address for our bugs
database. This database is public and can be browsed and searched by anyone. If you log in to the
system, you can enter new reports.

### 4.4.3 mysql_install_db — Initialize MySQL Data Directory

mysql_install_db initializes the MySQL data directory and creates the system tables that it contains,
if they do not exist. It also initializes the system tablespace and related data structures needed to manage
InnoDB tables. As of MySQL 5.6.8, mysql_install_db is a Perl script and can be used on any system
with Perl installed. Before 5.6.8, it is a shell script and is available only on Unix platforms.
As of MySQL 5.6.8, on Unix platforms, mysql_install_db creates a default option file named
my.cnf in the base installation directory. This file is created from a template included in the distribution
package named my-default.cnf. You can find the template in or under the base installation directory.
When started using mysqld_safe, the server uses my.cnf file by default. If my.cnf already exists,
mysql_install_db assumes it to be in use and writes a new file named my-new.cnf instead.
With one exception, the settings in the default option file are commented and have
no effect. The exception is that the file sets the sql_mode system variable to
NO_ENGINE_SUBSTITUTION,STRICT_TRANS_TABLES. This setting produces a server configuration
that results in errors rather than warnings for bad data in operations that modify transactional tables. See
Section 5.1.10, “Server SQL Modes”.
To invoke mysql_install_db, use the following syntax:
mysql_install_db [options]
Because the MySQL server, mysqld, must access the data directory when it runs later, you should either
run mysql_install_db from the same system account that is used for running mysqld, or run it as
root and specify the --user option to indicate the user name that mysqld runs as. It might be necessary
to specify other options such as --basedir or --datadir if mysql_install_db does not use the
correct locations for the installation directory or data directory. For example:
scripts/mysql_install_db --user=mysql \
    --basedir=/opt/mysql/mysql \
    --datadir=/opt/mysql/mysql/data
Note
After mysql_install_db sets up the InnoDB system tablespace, changes to
some tablespace characteristics require setting up a whole new instance. This
includes the file name of the first file in the system tablespace and the number
of undo logs. If you do not want to use the default values, make sure that the
settings for the innodb_data_file_path and innodb_log_file_size

configuration parameters are in place in the MySQL configuration file before
running mysql_install_db. Also make sure to specify as necessary other
parameters that affect the creation and location of InnoDB files, such as
innodb_data_home_dir and innodb_log_group_home_dir.
If those options are in your configuration file but that file is not in a location that
MySQL reads by default, specify the file location using the --defaults-extra-
file option when you run mysql_install_db.
Note
If you have set a custom TMPDIR environment variable when performing the
installation, and the specified directory is not accessible, mysql_install_db may
fail. If so, unset TMPDIR or set TMPDIR to point to the system temporary directory
(usually /tmp).
mysql_install_db supports the following options, which can be specified on the command line or in
the [mysql_install_db] group of an option file. (Options that are common to mysqld can also be
specified in the [mysqld] group.) Other options are passed to mysqld. For information about option files
used by MySQL programs, see Section 4.2.2.2, “Using Option Files”.
Table 4.7 mysql_install_db Options
Option Name
Description
Introduced
Deprecated
--basedir
Path to base directory
--builddir
Path to build directory
(for out-of-source builds)
--cross-bootstrap
For internal use
--datadir
Path to data directory
--defaults-extra-file
Read named option file in
addition to usual option
files
--defaults-file
Read only named option
file
--force
Run even if DNS does
not work
--help
Display help message
and exit
--keep-my-cnf
Keep existing my.cnf file,
do not create new one
5.6.20
5.6.20
--ldata
Synonym for --datadir
--no-defaults
Read no option files
--random-passwords
Generate administrative
account random
password
--rpm
For internal use
--skip-name-resolve
Use IP addresses rather
than host names in grant
tables
--srcdir
For internal use

Option Name
Description
Introduced
Deprecated
--user
Operating system user
under which to execute
mysqld
--verbose
Verbose mode
--windows
For internal use
• --help
Display a help message and exit.
• --basedir=dir_name
The path to the MySQL installation directory.
• --builddir=dir_name
For use with --srcdir and out-of-source builds. Set this to the location of the directory where the built
files reside.
• --cross-bootstrap
For internal use. This option is used for building system tables on one host intended for another.
• --datadir=dir_name
The path to the MySQL data directory. Beginning with MySQL 5.6.8, mysql_install_db is more
strict about the option value. Only the last component of the path name is created if it does not exist; the
parent directory must already exist or an error occurs.
• --defaults-extra-file=file_name
Read this option file after the global option file but (on Unix) before the user option file. If the file does
not exist or is otherwise inaccessible, an error occurs. If file_name is not an absolute path name, it is
interpreted relative to the current directory.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --defaults-file=file_name
Use only the given option file. If the file does not exist or is otherwise inaccessible, an error occurs. If
file_name is not an absolute path name, it is interpreted relative to the current directory.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --force
Cause mysql_install_db to run even if DNS does not work. Grant table entries normally created
using host names use IP addresses instead.
• --keep-my-cnf
Tell mysql_install_db to preserve any existing my.cnf file and not create a new default my.cnf file.
This option was added in MySQL 5.6.20.

• --ldata=dir_name
A synonym for --datadir.
• --no-defaults
Do not read any option files. If program startup fails due to reading unknown options from an option file,
--no-defaults can be used to prevent them from being read.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --random-passwords
On Unix platforms, this option provides for more secure MySQL installation. Invoking
mysql_install_db with --random-passwords causes it to perform the following actions in addition
to its normal operation:
• The installation process creates a random password, assigns it to the initial MySQL root accounts,
and sets the “password expired” flag for those accounts.
•  The initial random root password is written to the .mysql_secret file in the directory named by the
HOME environment variable. Depending on operating system, using a command such as sudo may
cause the value of HOME to refer to the home directory of the root system user.
If .mysql_secret already exists, the new password information is appended to it. Each password
entry includes a timestamp so that in the event of multiple install operations it is possible to determine
the password associated with each one.
.mysql_secret is created with mode 600 to be accessible only to the operating system user for
whom it is created.
• No anonymous-user MySQL accounts are created.
As a result of these actions, it is necessary after installation to start the server, connect as root using
the password written to the .mysql_secret file, and specify a new root password. Until this is done,
root cannot do anything else. This must be done for each root account you intend to use. To change
the password, you can use the SET PASSWORD statement (for example, with the mysql client). You can
also use mysqladmin or mysql_secure_installation.
New RPM install operations (not upgrades) invoke mysql_install_db with the --random-
passwords option. (Install operations using RPMs for Unbreakable Linux Network are unaffected
because they do not use mysql_install_db.)
As of MySQL 5.6.9, new Solaris PKG install operations (not upgrades) invoke mysql_install_db with
the --random-passwords option.
For install operations using a binary .tar.gz distribution or a source distribution, you can invoke
mysql_install_db with the --random-passwords option manually to make your MySQL installation
more secure. This is recommended, particularly for sites with sensitive data.
• --rpm
For internal use. This option is used during the MySQL installation process for install operations
performed using RPM packages.
• --skip-name-resolve

Use IP addresses rather than host names when creating grant table entries. This option can be useful if
your DNS does not work.
• --srcdir=dir_name
For internal use. This option specifies the directory under which mysql_install_db looks for support
files such as the error message file and the file for populating the help tables.
• --user=user_name
The system (login) user name to use for running mysqld. Files and directories created by mysqld are
owned by this user. You must be the system root user to use this option. By default, mysqld runs
using your current login name and files and directories that it creates are owned by you.
• --verbose
Verbose mode. Print more information about what the program does.
• --windows
For internal use. This option is used for creating Windows distributions.

### 4.4.4 mysql_plugin — Configure MySQL Server Plugins

The mysql_plugin utility enables MySQL administrators to manage which plugins a MySQL server
loads. It provides an alternative to manually specifying the --plugin-load option at server startup
or using the INSTALL PLUGIN and UNINSTALL PLUGIN statements at runtime. mysql_plugin is
available as of MySQL 5.6.3.
Depending on whether mysql_plugin is invoked to enable or disable plugins, it inserts or deletes rows
in the mysql.plugin table that serves as a plugin registry. (To perform this operation, mysql_plugin
invokes the MySQL server in bootstrap mode. This means that the server must not already be running.)
For normal server startups, the server loads and enables plugins listed in mysql.plugin automatically.
For additional control over plugin activation, use --plugin_name options named for specific plugins, as
described in Section 5.5.1, “Installing and Uninstalling Plugins”.
Each invocation of mysql_plugin reads a configuration file to determine how to configure the plugins
contained in a single plugin library file. To invoke mysql_plugin, use this syntax:
mysql_plugin [options] plugin {ENABLE|DISABLE}
plugin is the name of the plugin to configure. ENABLE or DISABLE (not case-sensitive) specify whether to
enable or disable components of the plugin library named in the configuration file. The order of the plugin
and ENABLE or DISABLE arguments does not matter.
For example, to configure components of a plugin library file named myplugins.so on Linux or
myplugins.dll on Windows, specify a plugin value of myplugins. Suppose that this plugin library
contains three plugins, plugin1, plugin2, and plugin3, all of which should be configured under
mysql_plugin control. By convention, configuration files have a suffix of .ini and the same base name
as the plugin library, so the default configuration file name for this plugin library is myplugins.ini. The
configuration file contents look like this:
myplugins
plugin1
plugin2
plugin3

The first line in the myplugins.ini file is the name of the library file, without any extension such as .so
or .dll. The remaining lines are the names of the components to be enabled or disabled. Each value in
the file should be on a separate line. Lines on which the first character is '#' are taken as comments and
ignored.
To enable the plugins listed in the configuration file, invoke mysql_plugin this way:
mysql_plugin myplugins ENABLE
To disable the plugins, use DISABLE rather than ENABLE.
An error occurs if mysql_plugin cannot find the configuration file or plugin library file, or if
mysql_plugin cannot start the MySQL server.
mysql_plugin supports the following options, which can be specified on the command line or in
the [mysqld] group of any option file. For options specified in a [mysqld] group, mysql_plugin
recognizes the --basedir, --datadir, and --plugin-dir options and ignores others. For information
about option files used by MySQL programs, see Section 4.2.2.2, “Using Option Files”.
Table 4.8 mysql_plugin Options
Option Name
Description
--basedir
The server base directory
--datadir
The server data directory
--help
Display help message and exit
--my-print-defaults
Path to my_print_defaults
--mysqld
Path to server
--no-defaults
Do not read configuration file
--plugin-dir
Directory where plugins are installed
--plugin-ini
The plugin configuration file
--print-defaults
Show configuration file defaults
--verbose
Verbose mode
--version
Display version information and exit
• --help, -?
Display a help message and exit.
• --basedir=dir_name, -b dir_name
The server base directory.
• --datadir=dir_name, -d dir_name
The server data directory.
• --my-print-defaults=file_name, -b file_name
The path to the my_print_defaults program.
• --mysqld=file_name, -b file_name
The path to the mysqld server.

• --no-defaults, -p
Do not read values from the configuration file. This option enables an administrator to skip reading
defaults from the configuration file.
With mysql_plugin, this option need not be given first on the command line, unlike most other MySQL
programs that support --no-defaults.
• --plugin-dir=dir_name, -p dir_name
The server plugin directory.
• --plugin-ini=file_name, -i file_name
The mysql_plugin configuration file. Relative path names are interpreted relative to the current
directory. If this option is not given, the default is plugin.ini in the plugin directory, where plugin is
the plugin argument on the command line.
• --print-defaults, -P
Display the default values from the configuration file. This option causes mysql_plugin to print the
defaults for --basedir, --datadir, and --plugin-dir if they are found in the configuration file. If
no value for a variable is found, nothing is shown.
With mysql_plugin, this option need not be given first on the command line, unlike most other MySQL
programs that support --print-defaults.
• --verbose, -v
Verbose mode. Print more information about what the program does. This option can be used multiple
times to increase the amount of information.
• --version, -V
Display version information and exit.

### 4.4.5 mysql_secure_installation — Improve MySQL Installation Security

This program enables you to improve the security of your MySQL installation in the following ways:
• You can set a password for root accounts.
• You can remove root accounts that are accessible from outside the local host.
• You can remove anonymous-user accounts.
• You can remove the test database (which by default can be accessed by all users, even anonymous
users), and privileges that permit anyone to access databases with names that start with test_.
mysql_secure_installation helps you implement security recommendations similar to those
described at Section 2.10.4, “Securing the Initial MySQL Accounts”.
Invoke mysql_secure_installation without arguments:
mysql_secure_installation
When executed, the script prompts you to determine which actions to perform.

### 4.4.6 mysql_tzinfo_to_sql — Load the Time Zone Tables

The mysql_tzinfo_to_sql program loads the time zone tables in the mysql database. It is used
on systems that have a zoneinfo database (the set of files describing time zones). Examples of such
systems are Linux, FreeBSD, Solaris, and macOS. One likely location for these files is the /usr/share/
zoneinfo directory (/usr/share/lib/zoneinfo on Solaris). If your system does not have a zoneinfo
database, you can use the downloadable package described in Section 5.1.13, “MySQL Server Time Zone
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

### 4.4.7 mysql_upgrade — Check and Upgrade MySQL Tables

Each time you upgrade MySQL, you should execute mysql_upgrade, which looks for incompatibilities
with the upgraded MySQL server:
• It upgrades the system tables in the mysql schema so that you can take advantage of new privileges or
capabilities that might have been added.
• It upgrades the Performance Schema.
• It examines user schemas.
If mysql_upgrade finds that a table has a possible incompatibility, it performs a table check and,
if problems are found, attempts a table repair. If the table cannot be repaired, see Section 2.11.10,
“Rebuilding or Repairing Tables or Indexes” for manual table repair strategies.
If you install MySQL from RPM packages on Linux, you must install the server and client RPMs.
mysql_upgrade is included in the server RPM but requires the client RPM because the latter includes
mysqlcheck. (See Section 2.5.5, “Installing MySQL on Linux Using RPM Packages from Oracle”.)
Note
On Windows, you must run mysql_upgrade with administrator privileges. You can
do this by running a Command Prompt as Administrator and running the command.
Failure to do so may result in the upgrade failing to execute correctly.

Caution
You should always back up your current MySQL installation before performing an
upgrade. See Section 7.2, “Database Backup Methods”.
Some upgrade incompatibilities may require special handling before upgrading your
MySQL installation and running mysql_upgrade. See Section 2.11, “Upgrading
MySQL”, for instructions on determining whether any such incompatibilities apply to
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
By default, mysql_upgrade runs as the MySQL root user. If the root password is expired when you
run mysql_upgrade, you should see a message that your password is expired and that mysql_upgrade
failed as a result. To correct this, reset the root password to unexpire it and run mysql_upgrade again:
$> mysql -u root -p
Enter password: ****  <- enter root password here
mysql> SET PASSWORD = PASSWORD('root-password');
mysql> quit
$> mysql_upgrade [options]
mysql_upgrade executes the following commands to check and repair tables and to upgrade the system
tables:
mysqlcheck --no-defaults --databases
 --fix-db-names --fix-table-names mysql
mysqlcheck --no-defaults --check-upgrade --databases
 --auto-repair mysql
mysql < fix_priv_tables
mysqlcheck --no-defaults --all-databases
 --skip-database=mysql --fix-db-names --fix-table-names
mysqlcheck --no-defaults --check-upgrade --all-databases
 --skip-database=mysql --auto-repair
Notes about the preceding commands:
• mysql_upgrade also adds --write-binlog or --skip-write-binlog to the mysqlcheck
commands, depending on whether the --write-binlog option was specified on the mysql_upgrade
command.

• Unless invoked with the --upgrade-system-tables option, mysql_upgrade processes all tables in
all user schemas as necessary. Table checking might take a long time to complete. Each table is locked
and therefore unavailable to other sessions while it is being processed. Check and repair operations can
be time-consuming, particularly for large tables. Table checking uses mysqlcheck with the --all-
databases and --check-upgrade option. For details about what --check-upgrade entails, see the
description of the FOR UPGRADE option of the CHECK TABLE statement in Section 13.7.2.2, “CHECK
TABLE Statement”.
• fix_priv_tables represents a script generated internally by mysql_upgrade that contains SQL
statements to upgrade the tables in the mysql database.
mysql_upgrade marks all checked and repaired tables with the current MySQL version number. This
ensures that the next time you run mysql_upgrade with the same version of the server, it can be
determined whether there is any need to check or repair a given table again.
mysql_upgrade saves the MySQL version number in a file named mysql_upgrade_info in the data
directory. This is used to quickly check whether all tables have been checked for this release so that table-
checking can be skipped. To ignore this file and perform the check regardless, use the --force option.
mysql_upgrade does not upgrade the contents of the time zone tables or help tables. For upgrade
instructions, see Section 5.1.13, “MySQL Server Time Zone Support”, and Section 5.1.14, “Server-Side
Help Support”.
mysql_upgrade supports the following options, which can be specified on the command line or in
the [mysql_upgrade] and [client] groups of an option file. Unrecognized options are passed to
mysqlcheck. For information about option files, see Section 4.2.2.2, “Using Option Files”.
Table 4.9 mysql_upgrade Options
Option Name
Description
Introduced
--basedir
Not used
--character-sets-dir
Directory where character sets are
installed
--compress
Compress all information sent
between client and server
--datadir
Not used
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
--force
Force execution even if
mysql_upgrade has already been

Option Name
Description
Introduced
executed for current MySQL
version
--help
Display help message and exit
--host
Host on which MySQL server is
located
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
--shared-memory-base-name
Shared-memory name for shared-
memory connections (Windows
only)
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
--tmpdir
Directory for temporary files

Option Name
Description
Introduced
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
5.6.12
--write-binlog
Write all statements to binary log
• --help
Display a short help message and exit.
• --basedir=dir_name
The path to the MySQL installation directory. This option is accepted for backward compatibility but
ignored. It is removed in MySQL 5.7.
• --character-sets-dir=dir_name
The directory where character sets are installed. See Section 10.15, “Character Set Configuration”.
• --compress
Compress all information sent between the client and the server if possible. See Section 4.2.6,
“Connection Compression Control”.
• --datadir=dir_name
The path to the data directory. This option is accepted for backward compatibility but ignored. It is
removed in MySQL 5.7.
• --debug[=debug_options], -# [debug_options]
Write a debugging log. A typical debug_options string is d:t:o,file_name. The default is d:t:O,/
tmp/mysql_upgrade.trace.
• --debug-check
Print some debugging information when the program exits.
• --debug-info, -T
Print debugging information and memory and CPU usage statistics when the program exits.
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
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --defaults-group-suffix=str
Read not only the usual option groups, but also groups with the usual names and a suffix of str.
For example, mysql_upgrade normally reads the [client] and [mysql_upgrade] groups. If
this option is given as --defaults-group-suffix=_other, mysql_upgrade also reads the
[client_other] and [mysql_upgrade_other] groups.
For additional information about this and other option-file options, see Section 4.2.2.3, “Command-Line
Options that Affect Option-File Handling”.
• --force
Ignore the mysql_upgrade_info file and force execution even if mysql_upgrade has already been
executed for the current version of MySQL.
• --host=host_name, -h host_name
Connect to the MySQL server on the given host.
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
If not given, mysql_upgrade prompts for one. If given, there must be no space between --password=
or -p and the password following it. If no password option is specified, the default is to send no
password.
Specifying a password on the command line should be considered insecure. To avoid giving the
password on the command line, use an option file. See Section 6.1.2.1, “End-User Guidelines for
Password Security”.
To explicitly specify that there is no password and that mysql_upgrade should not prompt for one, use
the --skip-password option.
• --pipe, -W
On Windows, connect to the server using a named pipe. This option applies only if the server was
started with the named_pipe system variable enabled to support named-pipe connections. In
addition, the user making the connection must be a member of the Windows group specified by the
named_pipe_full_access_group system variable.
• --plugin-dir=dir_name
The directory in which to look for plugins. Specify this option if the --default-auth option is used to
specify an authentication plugin but mysql_upgrade does not find it. See Section 6.2.11, “Pluggable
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
• --shared-memory-base-name=name
On Windows, the shared-memory name to use for connections made using shared memory to a local
server. The default value is MYSQL. The shared-memory name is case-sensitive.
This option applies only if the server was started with the shared_memory system variable enabled to
support shared-memory connections.
