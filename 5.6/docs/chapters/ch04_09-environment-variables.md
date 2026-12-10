# 4.9 Environment Variables

> Chapter: Chapter 4 MySQL Programs | Source PDF pages: 533–534

replace uses a finite state machine to match longer strings first. It can be used to swap strings. For
example, the following command swaps a and b in the given files, file1 and file2:
replace a b b a -- file1 file2 ...
The replace program is used by msql2mysql. See Section 4.7.1, “msql2mysql — Convert mSQL
Programs for Use with MySQL”.
replace supports the following options.
• -?, -I
Display a help message and exit.
• -#debug_options
Enable debugging.
• -s
Silent mode. Print less information what the program does.
• -v
Verbose mode. Print more information about what the program does.
• -V
Display version information and exit.

### 4.8.3 resolveip — Resolve Host name to IP Address or Vice Versa

The resolveip utility resolves host names to IP addresses and vice versa.
Invoke resolveip like this:
resolveip [options] {host_name|ip-addr} ...
resolveip supports the following options.
• --help, --info, -?, -I
Display a help message and exit.
• --silent, -s
Silent mode. Produce less output.
• --version, -V
Display version information and exit.

## 4.9 Environment Variables

This section lists environment variables that are used directly or indirectly by MySQL. Most of these can
also be found in other places in this manual.
Options on the command line take precedence over values specified in option files and environment
variables, and values in option files take precedence over values in environment variables. In many cases,

it is preferable to use an option file instead of environment variables to modify the behavior of MySQL. See
Section 4.2.2.2, “Using Option Files”.
Variable
Description
AUTHENTICATION_PAM_LOG
PAM authentication plugin debug logging settings.
CC
The name of your C compiler (for running CMake).
CXX
The name of your C++ compiler (for running
CMake).
CC
The name of your C compiler (for running CMake).
DBI_USER
The default user name for Perl DBI.
DBI_TRACE
Trace options for Perl DBI.
HOME
The default path for the mysql history file is
$HOME/.mysql_history.
LD_RUN_PATH
Used to specify the location of
libmysqlclient.so.
LIBMYSQL_ENABLE_CLEARTEXT_PLUGIN
Enable mysql_clear_password authentication
plugin; see Section 6.4.1.5, “Client-Side Cleartext
Pluggable Authentication”.
LIBMYSQL_PLUGIN_DIR
Directory in which to look for client plugins.
LIBMYSQL_PLUGINS
Client plugins to preload.
MYSQL_DEBUG
Debug trace options when debugging.
MYSQL_GROUP_SUFFIX
Option group suffix value (like specifying --
defaults-group-suffix).
MYSQL_HISTFILE
The path to the mysql history file. If this
variable is set, its value overrides the default for
$HOME/.mysql_history.
MYSQL_HISTIGNORE
Patterns specifying statements not to log to
$HOME/.mysql_history.
MYSQL_HOME
The path to the directory in which the server-specific
my.cnf file resides.
MYSQL_HOST
The default host name used by the mysql
command-line client.
MYSQL_OPENSSL_UDF_DH_BITS_THRESHOLD
Maximum key length for
create_dh_parameters(). See Section 6.5.2,
“MySQL Enterprise Encryption Usage and
Examples”.
MYSQL_OPENSSL_UDF_DSA_BITS_THRESHOLD
Maximum DSA key length for
create_asymmetric_priv_key(). See
Section 6.5.2, “MySQL Enterprise Encryption Usage
and Examples”.
MYSQL_OPENSSL_UDF_RSA_BITS_THRESHOLD
Maximum RSA key length for
create_asymmetric_priv_key(). See
Section 6.5.2, “MySQL Enterprise Encryption Usage
and Examples”.
MYSQL_PS1
The command prompt to use in the mysql
command-line client.
