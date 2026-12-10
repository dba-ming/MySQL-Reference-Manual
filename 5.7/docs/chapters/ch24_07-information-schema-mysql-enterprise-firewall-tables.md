# 24.7 INFORMATION_SCHEMA MySQL Enterprise Firewall Tables

> Chapter: Chapter 24 INFORMATION_SCHEMA Tables | Source PDF pages: 4200–4200

• USERHOST
The user/host combination indicating an account that has failed connection attempts, in
'user_name'@'host_name' format.
• FAILED_ATTEMPTS
The current number of consecutive failed connection attempts for the USERHOST value. This counts
all failed attempts, regardless of whether they were delayed. The number of attempts for which the
server added a delay to its response is the difference between the FAILED_ATTEMPTS value and the
connection_control_failed_connections_threshold system variable value.
Notes
• The CONNECTION_CONTROL_FAILED_LOGIN_ATTEMPTS plugin must be activated for this table to be
available, and the CONNECTION_CONTROL plugin must be activated or the table contents are always
empty. See Section 6.4.2, “Connection Control Plugins”.
• The table contains rows only for accounts that have had one or more consecutive failed connection
attempts without a subsequent successful attempt. When an account connects successfully, its failed-
connection count is reset to zero and the server removes any row corresponding to the account.
• Assigning a value to the connection_control_failed_connections_threshold system variable
at runtime resets all accumulated failed-connection counters to zero, which causes the table to become
empty.

## 24.7 INFORMATION_SCHEMA MySQL Enterprise Firewall Tables

The following sections describe the INFORMATION_SCHEMA tables associated with MySQL Enterprise
Firewall (see Section 6.4.6, “MySQL Enterprise Firewall”). They provide views into the firewall in-memory
data cache. These tables are available only if the appropriate firewall plugins are enabled.

### 24.7.1 INFORMATION_SCHEMA Firewall Table Reference

The following table summarizes INFORMATION_SCHEMA firewall tables. For greater detail, see the
individual table descriptions.
Table 24.10 INFORMATION_SCHEMA Firewall Tables
Table Name
Description
MYSQL_FIREWALL_USERS
Firewall in-memory data for account profiles
MYSQL_FIREWALL_WHITELIST
Firewall in-memory data for account profile allowlists

### 24.7.2 The INFORMATION_SCHEMA MYSQL_FIREWALL_USERS Table

The MYSQL_FIREWALL_USERS table provides a view into the in-memory data cache for MySQL Enterprise
Firewall. It lists names and operational modes of registered firewall account profiles. It is used in
conjunction with the mysql.firewall_users system table that provides persistent storage of firewall
data; see MySQL Enterprise Firewall Tables.
The MYSQL_FIREWALL_USERS table has these columns:
• USERHOST
The account profile name. Each account name has the format user_name@host_name.
