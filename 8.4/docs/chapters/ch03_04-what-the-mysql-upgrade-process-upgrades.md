# 3.4 What the MySQL Upgrade Process Upgrades

> Chapter: Chapter 3 Upgrading MySQL | Source PDF pages: 274–275

Upgrade Production Server
You are ready to complete the upgrade.
Enterprise Support
If you're a MySQL Enterprise Edition customer, you can also contact the MySQL Support Team experts
with any questions you may have.

## 3.4 What the MySQL Upgrade Process Upgrades

Installing a new version of MySQL may require upgrading these parts of the existing installation:
• The mysql system schema, which contains tables that store information required by the MySQL server
as it runs (see Section 7.3, “The mysql System Schema”). mysql schema tables fall into two broad
categories:
• Data dictionary tables, which store database object metadata.
• System tables (that is, the remaining non-data dictionary tables), which are used for other operational
purposes.
• Other schemas, some of which are built in and may be considered “owned” by the server, and others
which are not:
• The performance_schema, INFORMATION_SCHEMA, ndbinfo, and sys schemas.
• User schemas.
Two distinct version numbers are associated with parts of the installation that may require upgrading:
• The data dictionary version. This applies to the data dictionary tables.
• The server version, also known as the MySQL version. This applies to the system tables and objects in
other schemas.
For an update-qualified release, the server version used by the upgrade process remains the three-part
MAJOR.MINOR.PATCH compatibility identity. The fourth update component is descriptive and does not
cause a data dictionary or server upgrade, alter upgrade or downgrade validation, or change replication or
Group Replication compatibility.
In both cases, the actual version applicable to the existing MySQL installation is stored in the data
dictionary, and the current expected version is compiled into the new version of MySQL. When an actual
version is lower than the current expected version, those parts of the installation associated with that
version must be upgraded to the current version. If both versions indicate an upgrade is needed, the data
dictionary upgrade must occur first.
As a reflection of the two distinct versions just mentioned, the upgrade occurs in two steps:
• Step 1: Data dictionary upgrade.
This step upgrades:
• The data dictionary tables in the mysql schema. If the actual data dictionary version is lower than the
current expected version, the server creates data dictionary tables with updated definitions, copies
persisted metadata to the new tables, atomically replaces the old tables with the new ones, and
reinitializes the data dictionary.

• The Performance Schema, INFORMATION_SCHEMA, and ndbinfo.
• Step 2: Server upgrade.
This step comprises all other upgrade tasks. If the server version of the existing MySQL installation is
lower than that of the new installed MySQL version, everything else must be upgraded:
• The system tables in the mysql schema (the remaining non-data dictionary tables).
• The sys schema.
• User schemas.
The data dictionary upgrade (step 1) is the responsibility of the server, which performs this task as
necessary at startup unless invoked with an option that prevents it from doing so. The option is --
upgrade=NONE.
If the data dictionary is out of date but the server is prevented from upgrading it, the server does not run,
and exits with an error instead. For example:
[ERROR] [MY-013381] [Server] Server shutting down because upgrade is
required, yet prohibited by the command line option '--upgrade=NONE'.
[ERROR] [MY-010334] [Server] Failed to initialize DD Storage Engine
[ERROR] [MY-010020] [Server] Data Dictionary initialization failed.
The --upgrade server option controls whether and how the server performs an automatic upgrade at
startup:
• With no option or with --upgrade=AUTO, the server upgrades anything it determines to be out of date
(steps 1 and 2).
• With --upgrade=NONE, the server upgrades nothing (skips steps 1 and 2), but also exits with an error
if the data dictionary must be upgraded. It is not possible to run the server with an out-of-date data
dictionary; the server insists on either upgrading it or exiting.
• With --upgrade=MINIMAL, the server upgrades the data dictionary, the Performance Schema, and the
INFORMATION_SCHEMA, if necessary (step 1). Note that following an upgrade with this option, Group
Replication cannot be started, because system tables on which the replication internals depend are not
updated, and reduced functionality might also be apparent in other areas.
• With --upgrade=FORCE, the server upgrades the data dictionary, the Performance Schema, and the
INFORMATION_SCHEMA, if necessary (step 1), and forces an upgrade of everything else (step 2). Expect
server startup to take longer with this option because the server checks all objects in all schemas.
FORCE is useful to force step 2 actions to be performed if the server thinks they are not necessary. One
way that FORCE differs from AUTO is that with FORCE, the server re-creates system tables such as help
tables or time zone tables if they are missing.
Additional notes about what occurs during upgrade step 2:
• Step 2 installs the sys schema if it is not installed, and upgrades it to the current version otherwise.
An error occurs if a sys schema exists but has no version view, on the assumption that its absence
indicates a user-created schema:
A sys schema exists with no sys.version view. If
you have a user created sys schema, this must be renamed for the
upgrade to succeed.
