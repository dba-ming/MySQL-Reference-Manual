# A.9 MySQL 5.7 FAQ: Security

> Chapter: Appendix A MySQL 5.7 Frequently Asked Questions | Source PDF pages: 4503–4504

Storage engine support has changed as follows:
• Support for ISAM tables was removed in MySQL 5.0 and you should now use the MyISAM storage
engine in place of ISAM. To convert a table tblname from ISAM to MyISAM, simply issue a
statement such as this one:
ALTER TABLE tblname ENGINE=MYISAM;
• Internal RAID for MyISAM tables was also removed in MySQL 5.0. This was formerly used to
allow large tables in file systems that did not support file sizes greater than 2GB. All modern file
systems allow for larger tables; in addition, there are now other solutions such as MERGE tables
and views.
• The VARCHAR column type now retains trailing spaces in all storage engines.
• MEMORY tables (formerly known as HEAP tables) can also contain VARCHAR columns.

## A.9 MySQL 5.7 FAQ: Security

A.9.1 Where can I find documentation that addresses security issues for MySQL? ........................... 4473
A.9.2 What is the default authentication plugin in MySQL 5.7? ........................................................ 4473
A.9.3 Does MySQL have native support for SSL? .......................................................................... 4474
A.9.4 Is SSL support built into MySQL binaries, or must I recompile the binary myself to enable it? .... 4474
A.9.5 Does MySQL have built-in authentication against LDAP directories? ....................................... 4474
A.9.6 Does MySQL include support for Roles Based Access Control (RBAC)? ................................. 4474
A.9.7 Does MySQL support TLS 1.0 and 1.1? ............................................................................... 4474
A.9.1. Where can I find documentation that addresses security issues for MySQL?
The best place to start is Chapter 6, Security.
Other portions of the MySQL Documentation which you may find useful with regard to specific
security concerns include the following:
• Section 6.1.1, “Security Guidelines”.
• Section 6.1.3, “Making MySQL Secure Against Attackers”.
• Section B.3.3.2, “How to Reset the Root Password”.
• Section 6.1.5, “How to Run MySQL as a Normal User”.
• Section 6.1.4, “Security-Related mysqld Options and Variables”.
• Section 6.1.6, “Security Considerations for LOAD DATA LOCAL”.
• Section 2.9, “Postinstallation Setup and Testing”.
• Section 6.3, “Using Encrypted Connections”.
• Loadable Function Security Precautions.
There is also the Secure Deployment Guide, which provides procedures for deploying a generic
binary distribution of MySQL Enterprise Edition Server with features for managing the security of
your MySQL installation.
A.9.2. What is the default authentication plugin in MySQL 5.7?

The default authentication plugin in MySQL 5.7 is mysql_native_password. For information
about this plugin, see Section 6.4.1.1, “Native Pluggable Authentication”. For general information
about pluggable authentication and other available authentication plugins, see Section 6.2.13,
“Pluggable Authentication”, and Section 6.4.1, “Authentication Plugins”.
A.9.3. Does MySQL have native support for SSL?
Yes, the binaries have support for SSL connections between the client and server. See Section 6.3,
“Using Encrypted Connections”.
You can also tunnel a connection using SSH, if (for example) the client application does not support
SSL connections. For an example, see Section 6.3.5, “Connecting to MySQL Remotely from
Windows with SSH”.
A.9.4. Is SSL support built into MySQL binaries, or must I recompile the binary myself to enable it?
Yes, the binaries have SSL enabled for client/server connections that are secured, authenticated, or
both. See Section 6.3, “Using Encrypted Connections”.
A.9.5. Does MySQL have built-in authentication against LDAP directories?
The Enterprise edition includes a PAM Authentication Plugin that supports authentication against an
LDAP directory.
A.9.6. Does MySQL include support for Roles Based Access Control (RBAC)?
Not at this time.
A.9.7. Does MySQL support TLS 1.0 and 1.1?
Support for the TLSv1 and TLSv1.1 connection protocols is removed as of MySQL 8.0.28. The
protocols were deprecated from MySQL 8.0.26. For the consequences of that removal, see
Deprecated TLS Protocols.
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
