# A.9 MySQL 8.0 FAQ: Security

> Chapter: Appendix A MySQL 8.0 Frequently Asked Questions | Source PDF pages: 5787–5788

next in each step. This may seem more complicated, but ultimately saves time and trouble. If you
encounter problems during the upgrade, their origin is easier to identify, either by you or, if you have
a MySQL Enterprise subscription, by MySQL support.

## A.9 MySQL 8.0 FAQ: Security

A.9.1 Where can I find documentation that addresses security issues for MySQL? ........................... 5755
A.9.2 What is the default authentication plugin in MySQL 8.0? ........................................................ 5755
A.9.3 Does MySQL have native support for SSL? .......................................................................... 5756
A.9.4 Is SSL support built into MySQL binaries, or must I recompile the binary myself to enable it? .... 5756
A.9.5 Does MySQL have built-in authentication against LDAP directories? ....................................... 5756
A.9.6 Does MySQL include support for Roles Based Access Control (RBAC)? ................................. 5756
A.9.7 Does MySQL support TLS 1.0 and 1.1? ............................................................................... 5756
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
A.9.2. What is the default authentication plugin in MySQL 8.0?
The default authentication plugin as of MySQL 8.0 is caching_sha2_password. For information
about this plugin, see Section 8.4.1.2, “Caching SHA-2 Pluggable Authentication”.
The caching_sha2_password plugin provides more secure password encryption than the
deprecated mysql_native_password plugin (the default plugin in MySQL versions before
MySQL 8.0). For information about the implications of this change of default plugin for server
operation and compatibility of the server with clients and connectors, see caching_sha2_password
as the Preferred Authentication Plugin.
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
