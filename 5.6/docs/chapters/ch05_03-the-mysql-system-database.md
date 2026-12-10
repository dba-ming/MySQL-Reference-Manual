# 5.3 The mysql System Database

> Chapter: Chapter 5 MySQL Server Administration | Source PDF pages: 791–792

Note
INFORMATION_SCHEMA is a standard database, but its implementation uses no
corresponding database directory.
• Log files written by the server. See Section 5.4, “MySQL Server Logs”.
• InnoDB tablespace and log files. See Chapter 14, The InnoDB Storage Engine.
• The server process ID file (while the server is running).
Some items in the preceding list can be relocated elsewhere by reconfiguring the server. In addition, the
--datadir option enables the location of the data directory itself to be changed. For a given MySQL
installation, check the server configuration to determine whether items have been moved.

## 5.3 The mysql System Database

The mysql database is the system database. It contains tables that store information required by the
MySQL server as it runs.
Tables in the mysql database fall into these categories:
• Grant System Tables
• Object Information System Tables
• Log System Tables
• Server-Side Help System Tables
• Time Zone System Tables
• Replication System Tables
• Optimizer System Tables
• Miscellaneous System Tables
The remainder of this section enumerates the tables in each category, with cross references for additional
information. System tables use the MyISAM storage engine unless otherwise indicated.
Warning
Do not convert MySQL system tables in the mysql database from MyISAM to
InnoDB tables. This is an unsupported operation. If you do this, MySQL does not
restart until you restore the old system tables from a backup or regenerate them by
reinitializing the data directory (see Section 2.10.1, “Initializing the Data Directory”).
Grant System Tables
These system tables contain grant information about user accounts and the privileges held by them:
• user: User accounts, global privileges, and other nonprivilege columns.
• db: Database-level privileges.
• host: Obsolete. MySQL install operations do not create this table as of MySQL 5.6.7.

• tables_priv: Table-level privileges.
• columns_priv: Column-level privileges.
• procs_priv: Stored procedure and function privileges.
• proxies_priv: Proxy-user privileges.
For more information about the structure, contents, and purpose of the grant tables, see Section 6.2.3,
“Grant Tables”.
Object Information System Tables
These system tables contain information about stored programs, loadable functions, and server-side
plugins:
• event: The registry for Event Scheduler events installed using CREATE EVENT. If the server is started
with the --skip-grant-tables option, the event scheduler is disabled and events registered in the
table do not run. See Section 20.4.2, “Event Scheduler Configuration”.
• func: The registry for loadable functions installed using CREATE FUNCTION. During the normal startup
sequence, the server loads functions registered in this table. If the server is started with the --skip-
grant-tables option, functions registered in the table are not loaded and are unavailable. See
Section 5.6.1, “Installing and Uninstalling Loadable Functions”.
• plugin: The registry for server-side plugins installed using INSTALL PLUGIN. During the normal
startup sequence, the server loads plugins registered in this table. If the server is started with the --
skip-grant-tables option, plugins registered in the table are not loaded and are unavailable. See
Section 5.5.1, “Installing and Uninstalling Plugins”.
• proc: Information about stored procedures and functions. See Section 20.2, “Using Stored Routines”.
Log System Tables
The server uses these system tables for logging:
•   general_log: The general query log table.
•   slow_log: The slow query log table.
Log tables use the CSV storage engine.
For more information, see Section 5.4, “MySQL Server Logs”.
Server-Side Help System Tables
These system tables contain server-side help information:
•   help_category: Information about help categories.
•   help_keyword: Keywords associated with help topics.
•   help_relation: Mappings between help keywords and topics.
•   help_topic: Help topic contents.
For more information, see Section 5.1.14, “Server-Side Help Support”.
