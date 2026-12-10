# 28.7 INFORMATION_SCHEMA MySQL Enterprise Firewall Tables

> Chapter: Chapter 28 INFORMATION_SCHEMA Tables | Source PDF pages: 5070–5070

## 28.7 INFORMATION_SCHEMA MySQL Enterprise Firewall Tables

The following sections describe the INFORMATION_SCHEMA tables associated with MySQL Enterprise
Firewall (see Section 8.4.7, “MySQL Enterprise Firewall”). They provide views into the firewall in-memory
data cache. These tables are available only if the appropriate firewall plugins are enabled.

### 28.7.1 INFORMATION_SCHEMA Firewall Table Reference

The following table summarizes INFORMATION_SCHEMA firewall tables. For greater detail, see the
individual table descriptions.
Table 28.9 INFORMATION_SCHEMA Firewall Tables
Table Name
Description
Deprecated
MYSQL_FIREWALL_USERS
Firewall in-memory data for
account profiles
Yes
MYSQL_FIREWALL_WHITELIST
Firewall in-memory data for
account profile allowlists
Yes

### 28.7.2 The INFORMATION_SCHEMA MYSQL_FIREWALL_USERS Table

The MYSQL_FIREWALL_USERS table provides a view into the in-memory data cache for MySQL Enterprise
Firewall. It lists names and operational modes of registered firewall account profiles. It is used in
conjunction with the mysql.firewall_users system table that provides persistent storage of firewall
data; see MySQL Enterprise Firewall Tables.
The MYSQL_FIREWALL_USERS table has these columns:
• USERHOST
The account profile name. Each account name has the format user_name@host_name.
• MODE
The current operational mode for the profile. Permitted mode values are OFF, DETECTING,
PROTECTING, RECORDING, and RESET. For details about their meanings, see Firewall Concepts.
This table is deprecated and subject to removal in a future MySQL version. See Migrating Account Profiles
to Group Profiles.

### 28.7.3 The INFORMATION_SCHEMA MYSQL_FIREWALL_WHITELIST Table

The MYSQL_FIREWALL_WHITELIST table provides a view into the in-memory data cache for MySQL
Enterprise Firewall. It lists allowlist rules of registered firewall account profiles. It is used in conjunction with
the mysql.firewall_whitelist system table that provides persistent storage of firewall data; see
MySQL Enterprise Firewall Tables.
The MYSQL_FIREWALL_WHITELIST table has these columns:
• USERHOST
The account profile name. Each account name has the format user_name@host_name.
• RULE
