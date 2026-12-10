# 1.3 MySQL Releases: Innovation and LTS

> Chapter: Chapter 1 General Information | Source PDF pages: 41–42

Clients and Tools
• MySQL includes several client and utility programs. These include both command-line programs such as
mysqldump and mysqladmin, and graphical programs such as MySQL Workbench.
• MySQL Server has built-in support for SQL statements to check, optimize, and repair tables. These
statements are available from the command line through the mysqlcheck client. MySQL also includes
myisamchk, a very fast command-line utility for performing these operations on MyISAM tables. See
Chapter 6, MySQL Programs.
• MySQL programs can be invoked with the --help or -? option to obtain online assistance.

### 1.2.3 History of MySQL

We started out with the intention of using the mSQL database system to connect to our tables using our
own fast low-level (ISAM) routines. However, after some testing, we came to the conclusion that mSQL was
not fast enough or flexible enough for our needs. This resulted in a new SQL interface to our database but
with almost the same API interface as mSQL. This API was designed to enable third-party code that was
written for use with mSQL to be ported easily for use with MySQL.
MySQL is named after co-founder Monty Widenius's daughter, My.
The name of the MySQL Dolphin (our logo) is “Sakila,” which was chosen from a huge list of names
suggested by users in our “Name the Dolphin” contest. The winning name was submitted by Ambrose
Twebaze, an Open Source software developer from Eswatini (formerly Swaziland), Africa. According to
Ambrose, the feminine name Sakila has its roots in SiSwati, the local language of Eswatini. Sakila is also
the name of a town in Arusha, Tanzania, near Ambrose's country of origin, Uganda.

## 1.3 MySQL Releases: Innovation and LTS

The MySQL release model is divided into two main tracks: LTS (Long-Term Support) and Innovation. All
LTS and Innovation releases include bug and security fixes, and are considered production-grade quality.
• MySQL Version Numbers
• MySQL LTS Releases
• MySQL Innovation Releases
• MySQL Portfolio
• Installing, Upgrading, and Downgrading
MySQL Version Numbers
As of 8.4.13, 4-part versioning is introduced in the Major.Minor.Patch.Update format:
• Major: the major version number.
• Minor: the minor version number.
• Patch: the patch or maintenance release number, starting at 0.
• Update: distinguishes separately delivered updates on the same patch line. For example, 8.4.13.0
identifies the original 8.4.13.0 release, and 8.4.13.1 identifies its first update.
The update component is descriptive and does not change upgrade, downgrade, replication, data
dictionary, plugin-interface, or Group Replication compatibility.

See mysql_upgrade_history File.
MySQL LTS Releases
• Audience: If your environment requires a stable set of features and a longer support period.
• Behavior: These releases only contain necessary fixes to reduce the risks associated with changes
in the database software's behavior. There are no removals within an LTS release. Features can be
removed (and added) only in the first LTS release (such as 8.4.0 LTS) but not later.
• Support: An LTS series follows the Oracle Lifetime Support Policy, which includes 5 years of premier
support and 3 years of extended support.
MySQL Innovation Releases
• Audience: If you want access to the latest features, improvements, and changes. These releases are
ideal for developers and DBAs working in fast-paced development environments with high levels of
automated tests and modern continuous integration techniques for faster upgrade cycles.
• Behavior: Apart from new features in innovation releases, behavior changes are also expected as code
is refactored, deprecated functionality is removed, and when MySQL is modified to behave more in line
with SQL Standards. This will not happen within an LTS release.
Behavior changes can have a big impact, especially when dealing with anything application-related, such
as SQL syntax, new reserved words, query execution, and query performance. Behavior changes might
require application changes which can involve considerable effort to migrate. We intend to provide the
necessary tools and configuration settings to make these transitions easier.
• Support: Innovation releases are supported until the next Innovation release.
MySQL Portfolio
MySQL Server and MySQL NDB Cluster have both Innovation and LTS releases.
MySQL Connectors, MySQL Shell, MySQL Router, MySQL Operator for Kubernetes, have one release
using the latest version number but remain compatible with all supported MySQL Server versions. For
example, MySQL Connector/Python 9.7.0 is compatible with supported MySQL Server 8.0, 8.4, and 9.x
releases.
When a major version line advances (for example, 26.7), these products will follow the new major version
while continuing to support the then-current Innovation and LTS releases of MySQL Server and MySQL
NDB Cluster.
Installing, Upgrading, and Downgrading
Having two tracks affects how MySQL is installed, upgraded, and downgraded. Typically you choose one
particular track and all upgrades progress accordingly.
When using the official MySQL repository, the desired track is defined in the repository configuration. For
example, with Yum choose mysql-innovation-community to install and upgrade Innovation releases
or mysql-8.4-lts-community to install and upgrade MySQL 8.4.x releases.
LTS Notes
Functionality remains the same and data format does not change in an LTS series, therefore in-place
upgrades and downgrades are possible within the LTS series. For example, MySQL 8.4.0 can be upgraded
