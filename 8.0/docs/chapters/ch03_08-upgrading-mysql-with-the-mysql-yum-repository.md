# 3.8 Upgrading MySQL with the MySQL Yum Repository

> Chapter: Chapter 3 Upgrading MySQL | Source PDF pages: 364–365

DROP TABLE mysql.event;
DROP TABLE mysql.proc;
MySQL Cluster Upgrade
The information in this section is an adjunct to the in-place upgrade procedure described in In-Place
Upgrade, for use if you are upgrading MySQL Cluster.
As of MySQL 8.0.16, a MySQL Cluster upgrade can be performed as a regular rolling upgrade, following
the usual three ordered steps:
1. Upgrade MGM nodes.
2. Upgrade data nodes one at a time.
3. Upgrade API nodes one at a time (including MySQL servers).
The way to upgrade each of the nodes remains almost the same as prior to MySQL 8.0.16 because there
is a separation between upgrading the data dictionary and upgrading the system tables. There are two
steps to upgrading each individual mysqld:
1. Import the data dictionary.
Start the new server with the --upgrade=MINIMAL option to upgrade the data dictionary but not the
system tables. This is essentially the same as the pre-MySQL 8.0.16 action of starting the server and
not invoking mysql_upgrade.
The MySQL server must be connected to NDB for this phase to complete. If any NDB or NDBINFO tables
exist, and the server cannot connect to the cluster, it exits with an error message:
Failed to Populate DD tables.
2. Upgrade the system tables.
Prior to MySQL 8.0.16, the DBA invokes the mysql_upgrade client to upgrade the system tables. As
of MySQL 8.0.16, the server performs this action: To upgrade the system tables, restart each individual
mysqld without the --upgrade=MINIMAL option.

## 3.8 Upgrading MySQL with the MySQL Yum Repository

For supported Yum-based platforms (see Section 2.5.1, “Installing MySQL on Linux Using the MySQL Yum
Repository”, for a list), you can perform an in-place upgrade for MySQL (that is, replacing the old version
and then running the new version using the old data files) with the MySQL Yum repository.
Notes
• Before performing any update to MySQL, follow carefully the instructions in
Chapter 3, Upgrading MySQL. Among other instructions discussed there, it is
especially important to back up your database before the update.
• The following instructions assume you have installed MySQL with the MySQL
Yum repository or with an RPM package directly downloaded from MySQL
Developer Zone's MySQL Download page; if that is not the case, following the
instructions in Replacing a Third-Party Distribution of MySQL Using the MySQL
Yum Repository.

1.
Selecting a Target Series
By default, the MySQL Yum repository updates MySQL to the latest version in the release series you
have chosen during installation (see Selecting a Release Series for details), which means, for example,
a 5.7.x installation is not updated to a 8.0.x release automatically. To update to another release series,
you must first disable the subrepository for the series that has been selected (by default, or by yourself)
and enable the subrepository for your target series. To do that, see the general instructions given in
Selecting a Release Series. For upgrading from MySQL 5.7 to 8.0, perform the reverse of the steps
illustrated in Selecting a Release Series, disabling the subrepository for the MySQL 5.7 series and
enabling that for the MySQL 8.0 series.
As a general rule, to upgrade from one release series to another, go to the next series rather than
skipping a series. For example, if you are currently running MySQL 5.6 and wish to upgrade to 8.0,
upgrade to MySQL 5.7 first before upgrading to 8.0.
Important
For important information about upgrading from MySQL 5.7 to 8.0, see
Upgrading from MySQL 5.7 to 8.0.
2.
Upgrading MySQL
Upgrade MySQL and its components by the following command, for platforms that are not dnf-enabled:
sudo yum update mysql-server
For platforms that are dnf-enabled:
sudo dnf upgrade mysql-server
Alternatively, you can update MySQL by telling Yum to update everything on your system, which might
take considerably more time. For platforms that are not dnf-enabled:
sudo yum update
For platforms that are dnf-enabled:
sudo dnf upgrade
3.
Restarting MySQL
The MySQL server always restarts after an update by Yum. Prior to MySQL 8.0.16, run
mysql_upgrade after the server restarts to check and possibly resolve any incompatibilities between
the old data and the upgraded software. mysql_upgrade also performs other functions; for details,
see Section 6.4.5, “mysql_upgrade — Check and Upgrade MySQL Tables”. As of MySQL 8.0.16, this
step is not required, as the server performs all tasks previously handled by mysql_upgrade.
You can also update only a specific component. Use the following command to list all the installed
packages for the MySQL components (for dnf-enabled systems, replace yum in the command with dnf):
sudo yum list installed | grep "^mysql"
After identifying the package name of the component of your choice, update the package with the following
command, replacing package-name with the name of the package. For platforms that are not dnf-
enabled:
sudo yum update package-name
