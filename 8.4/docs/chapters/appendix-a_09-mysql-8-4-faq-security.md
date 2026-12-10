# A.9 MySQL 8.4 FAQ: Security

> Chapter: Appendix A MySQL 8.4 Frequently Asked Questions | Source PDF pages: 5478–5480

A.7.3 Where can I find the ANSI SQL 2003 specification for INFORMATION_SCHEMA? ..................... 5446
A.7.4 What is the difference between the Oracle Data Dictionary and MySQL
INFORMATION_SCHEMA? .................................................................................................... 5446
A.7.5 Can I add to or otherwise modify the tables found in the INFORMATION_SCHEMA database? .... 5446
A.7.1. Where can I find documentation for the MySQL INFORMATION_SCHEMA database?
See Chapter 28, INFORMATION_SCHEMA Tables.
You may also find the MySQL User Forums to be helpful.
A.7.2. Is there a discussion forum for INFORMATION_SCHEMA?
See the MySQL User Forums.
A.7.3. Where can I find the ANSI SQL 2003 specification for INFORMATION_SCHEMA?
Unfortunately, the official specifications are not freely available. (ANSI makes them available
for purchase.) However, there are books available, such as SQL-99 Complete, Really by Peter
Gulutzan and Trudy Pelzer, that provide a comprehensive overview of the standard, including
INFORMATION_SCHEMA.
A.7.4. What is the difference between the Oracle Data Dictionary and MySQL INFORMATION_SCHEMA?
Both Oracle and MySQL provide metadata in tables. However, Oracle and MySQL use different
table names and column names. The MySQL implementation is more similar to those found in DB2
and SQL Server, which also support INFORMATION_SCHEMA as defined in the SQL standard.
A.7.5. Can I add to or otherwise modify the tables found in the INFORMATION_SCHEMA database?
No. Since applications may rely on a certain standard structure, this should not be modified.
For this reason, we cannot support bugs or other issues which result from modifying
INFORMATION_SCHEMA tables or data.

## A.8 MySQL 8.4 FAQ: Migration

A.8.1 Where can I find information on how to upgrade or downgrade MySQL? ................................. 5446
A.8.1. Where can I find information on how to upgrade or downgrade MySQL?
For detailed upgrade information, see Chapter 3, Upgrading MySQL. Do not skip a major version
when upgrading, but rather complete the process in steps, upgrading from one major version to the
next in each step. This may seem more complicated, but ultimately saves time and trouble. If you
encounter problems during the upgrade, their origin is easier to identify, either by you or, if you have
a MySQL Enterprise subscription, by MySQL support.

## A.9 MySQL 8.4 FAQ: Security

A.9.1 Where can I find documentation that addresses security issues for MySQL? ........................... 5446
A.9.2 What is the default authentication plugin in MySQL 8.4? ........................................................ 5447
A.9.3 Does MySQL have native support for SSL? .......................................................................... 5447
A.9.4 Is SSL support built into MySQL binaries, or must I recompile the binary myself to enable it? .... 5447
A.9.5 Does MySQL have built-in authentication against LDAP directories? ....................................... 5447
A.9.6 Does MySQL include support for Roles Based Access Control (RBAC)? ................................. 5447
A.9.7 Does MySQL support TLS 1.0 and 1.1? ............................................................................... 5448
A.9.1. Where can I find documentation that addresses security issues for MySQL?

The best place to start is Chapter 8, Security.
Other portions of the MySQL Documentation which you may find useful with regard to specific
security concerns include the following:
• Section 8.1.1, “Security Guidelines”.
• Section 8.1.3, “Making MySQL Secure Against Attackers”.
• Section B.3.3.2, “How to Reset the Root Password”.
• Section 8.1.5, “How to Run MySQL as a Normal User”.
• Section 8.1.4, “Security-Related mysqld Options and Variables”.
• Section 8.1.6, “Security Considerations for LOAD DATA LOCAL”.
• Section 2.9, “Postinstallation Setup and Testing”.
• Section 8.3, “Using Encrypted Connections”.
• Loadable Function Security Precautions.
There is also the Secure Deployment Guide, which provides procedures for deploying a generic
binary distribution of MySQL Enterprise Edition Server with features for managing the security of
your MySQL installation.
A.9.2. What is the default authentication plugin in MySQL 8.4?
The default authentication plugin as of MySQL 8.0 is caching_sha2_password. For information
about this plugin, see Section 8.4.1.2, “Caching SHA-2 Pluggable Authentication”.
The caching_sha2_password plugin provides more secure password encryption than the
deprecated mysql_native_password plugin (the default plugin in MySQL versions before
MySQL 8.0).
For general information about pluggable authentication and other available authentication plugins,
see Section 8.2.17, “Pluggable Authentication”, and Section 8.4.1, “Authentication Plugins”.
A.9.3. Does MySQL have native support for SSL?
Yes, the binaries have support for SSL connections between the client and server. See Section 8.3,
“Using Encrypted Connections”.
You can also tunnel a connection using SSH, if (for example) the client application does not support
SSL connections. For an example, see Section 8.3.4, “Connecting to MySQL Remotely from
Windows with SSH”.
A.9.4. Is SSL support built into MySQL binaries, or must I recompile the binary myself to enable it?
Yes, the binaries have SSL enabled for client/server connections that are secured, authenticated, or
both. See Section 8.3, “Using Encrypted Connections”.
A.9.5. Does MySQL have built-in authentication against LDAP directories?
The Enterprise edition includes a PAM Authentication Plugin that supports authentication against an
LDAP directory.
A.9.6. Does MySQL include support for Roles Based Access Control (RBAC)?

Not at this time.
A.9.7. Does MySQL support TLS 1.0 and 1.1?
Support for the TLSv1 and TLSv1.1 connection protocols is removed as of MySQL 8.0.28. The
protocols were deprecated from MySQL 8.0.26. For the consequences of that removal, see
Removal of Support for the TLSv1 and TLSv1.1 Protocols.
Support for TLS versions 1.0 and 1.1 is removed because those protocol versions are old, released
in 1996 and 2006, respectively. The algorithms used are weak and outdated.
Unless you are using very old versions of MySQL Server or connectors, you are unlikely to have
connections using TLS 1.0 or 1.1. MySQL connectors and clients select the highest TLS version
available by default.
When was support for TLS 1.2 added to MySQL Server? MySQL Community Server added TLS 1.2
support when the community server switched to OpenSSL for MySQL 5.6, 5.7, and 8.0 in 2019. For
MySQL Enterprise Edition, OpenSSL added TLS 1.2 support in 2015, in MySQL Server 5.7.10.
How can one view which TLS versions are in active use? For MySQL 5.7 or 8.0, review whether
TLS 1.0 or 1.1 is in use by running this query:

SELECT
  `session_ssl_status`.`thread_id`, `session_ssl_status`.`ssl_version`,
  `session_ssl_status`.`ssl_cipher`, `session_ssl_status`.`ssl_sessions_reused`
FROM `sys`.`session_ssl_status`
WHERE ssl_version NOT IN ('TLSv1.3','TLSv1.2');
If a thread using TLSv1.0 or TLSv1.1 is listed, you can determine where this connection is coming
from by running this query:

SELECT thd_id,conn_id, user, db, current_statement, program_name
FROM sys.processlist
WHERE thd_id IN (
                  SELECT `session_ssl_status`.`thread_id`
                  FROM `sys`.`session_ssl_status`
                  WHERE ssl_version NOT IN ('TLSv1.3','TLSv1.2')
                );
Alternatively, you can run this query:
SELECT *
FROM sys.session
WHERE thd_id IN (
                  SELECT `session_ssl_status`.`thread_id`
                  FROM `sys`.`session_ssl_status`
                  WHERE ssl_version NOT IN ('TLSv1.3','TLSv1.2')
                );
These queries provide details needed to determine which application is not supporting TLS 1.2 or
1.3, and target upgrades for those.
Are there other options for testing for TLS 1.0 or 1.1? Yes, you can disable those versions prior
to upgrading your server to a newer version. Explicitly specify which version to use, either in
mysql.cnf (or mysql.ini) or by using SET PERSIST, for example: --tls-version=TLSv12.
Do all MySQL Connectors (5.7 and 8.0) support TLS 1.2 and higher? What about C and C++
applications using libmysql? For C and C++ applications using the community libmysqlclient
