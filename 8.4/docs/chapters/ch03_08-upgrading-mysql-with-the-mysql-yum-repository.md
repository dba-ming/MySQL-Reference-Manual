# 3.8 Upgrading MySQL with the MySQL Yum Repository

> Chapter: Chapter 3 Upgrading MySQL | Source PDF pages: 285–286

mysqld_safe --user=mysql --datadir=/path/to/8.4-datadir --upgrade=FORCE &
Upon restart with --upgrade=FORCE, the server makes any changes required in the mysql system
schema between MySQL 8.3 and MySQL 8.4, so that you can take advantage of new privileges or
capabilities. It also brings the Performance Schema, INFORMATION_SCHEMA, and sys schema up to
date for MySQL 8.4, and examines all user schemas for incompatibilities with the current version of
MySQL.
Note
The upgrade process does not upgrade the contents of the time zone tables. For
upgrade instructions, see Section 7.1.15, “MySQL Server Time Zone Support”.
MySQL Cluster Upgrade
The information in this section is an adjunct to the in-place upgrade procedure described in In-Place
Upgrade, for use if you are upgrading MySQL Cluster.
A MySQL Cluster upgrade can be performed as a regular rolling upgrade, following the usual three ordered
steps:
1. Upgrade MGM nodes.
2. Upgrade data nodes one at a time.
3. Upgrade API nodes one at a time (including MySQL servers).
There are two steps to upgrading each individual mysqld:
1. Import the data dictionary.
Start the new server with the --upgrade=MINIMAL option to upgrade the data dictionary but not the
system tables.
The MySQL server must be connected to NDB for this phase to complete. If any NDB or NDBINFO tables
exist, and the server cannot connect to the cluster, it exits with an error message:
Failed to Populate DD tables.
2. Upgrade the system tables by restarting each individual mysqld without the --upgrade=MINIMAL
option.

## 3.8 Upgrading MySQL with the MySQL Yum Repository

For supported Yum-based platforms (see Section 2.5.1, “Installing MySQL on Linux Using the MySQL Yum
Repository”, for a list), you can perform an in-place upgrade for MySQL (that is, replacing the old version
and then running the new version using the old data files) with the MySQL Yum repository.
Notes
• An innovation series, such as MySQL 26.7, is in a separate track than an LTS
series, such as MySQL 8.4. The LTS series is active by default.
• Before performing any update to MySQL, follow carefully the instructions in
Chapter 3, Upgrading MySQL. Among other instructions discussed there, it is
especially important to back up your database before the update.

• The following instructions assume you have installed MySQL with the MySQL
Yum repository or with an RPM package directly downloaded from MySQL
Developer Zone's MySQL Download page; if that is not the case, following the
instructions in Replacing a Native Third-Party Distribution of MySQL.
1.
Selecting a Target Series
By default, the MySQL Yum repository updates MySQL to the latest version in the release track you
have chosen during installation (see Selecting a Release Series for details), which means, for example,
a 8.0.x installation is not updated to a 8.4.x release automatically. To update to another release series,
you must first disable the subrepository for the series that has been selected (by default, or by yourself)
and enable the subrepository for your target series. To do that, see the general instructions given in
Selecting a Release Series for editing the subrepository entries in the /etc/yum.repos.d/mysql-
community.repo file.
As a general rule, to upgrade from one bugfix series to another, go to the next bugfix series rather than
skipping a bugfix series. For example, if you are currently running MySQL 5.7 and wish to upgrade to
MySQL 8.4, upgrade to MySQL 8.0 first before upgrading to MySQL 8.4. For additional details, see
Section 3.5, “Changes in MySQL 8.4”.
• For important information about upgrading from MySQL 5.7 to 8.0, see Upgrading from MySQL 5.7 to
8.0.
• For important information about upgrading from MySQL 8.0 to 8.4, see Upgrading from MySQL 8.0 to
8.4.
• In-place downgrading of MySQL is not supported by the MySQL Yum repository. Follow the
instructions in Chapter 4, Downgrading MySQL.
2.
Upgrading MySQL
Upgrade MySQL components using standard yum (or dnf) commands, such as MySQL Server:
sudo yum update mysql-server
For platforms that are dnf-enabled:
sudo dnf upgrade mysql-server
Alternatively, you can update MySQL by telling Yum to update everything on your system, which might
take considerably more time. For platforms that are not dnf-enabled:
sudo yum update
For platforms that are dnf-enabled:
sudo dnf upgrade
Note
The MySQL server always restarts after an update by Yum.
You can also update only a specific component. Use the following command to list all the installed
packages for the MySQL components (for dnf-enabled systems, replace yum in the command with dnf):
sudo yum list installed | grep "^mysql"
