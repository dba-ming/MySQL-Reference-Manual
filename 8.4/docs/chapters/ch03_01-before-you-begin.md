# 3.1 Before You Begin

> Chapter: Chapter 3 Upgrading MySQL | Source PDF pages: 269–270

Chapter 3 Upgrading MySQL
Table of Contents
3.1 Before You Begin ..................................................................................................................... 237
3.2 Upgrade Paths ......................................................................................................................... 239
3.3 Upgrade Best Practices ............................................................................................................ 239
3.4 What the MySQL Upgrade Process Upgrades ............................................................................ 242
3.5 Changes in MySQL 8.4 ............................................................................................................. 244
3.6 Preparing Your Installation for Upgrade ..................................................................................... 246
3.7 Upgrading MySQL Binary or Package-based Installations on Unix/Linux ...................................... 249
3.8 Upgrading MySQL with the MySQL Yum Repository .................................................................. 253
3.9 Upgrading MySQL with the MySQL APT Repository ................................................................... 255
3.10 Upgrading MySQL with the MySQL SLES Repository ............................................................... 255
3.11 Upgrading MySQL on Windows ............................................................................................... 255
3.12 Upgrading a Docker Installation of MySQL ............................................................................... 256
3.13 Upgrade Troubleshooting ........................................................................................................ 256
3.14 Rebuilding or Repairing Tables or Indexes ............................................................................... 257
3.15 Copying MySQL Databases to Another Machine ...................................................................... 258
This chapter describes the steps to upgrade a MySQL installation.
Upgrading is a common procedure, as you pick up bug fixes within the same MySQL release series or
significant features between major MySQL releases. You perform this procedure first on some test systems
to make sure everything works smoothly, and then on the production systems.
Note
In the following discussion, MySQL commands that must be run using a MySQL
account with administrative privileges include -u root  on the command line to
specify the MySQL root user. Commands that require a password for root also
include a -p option. Because -p is followed by no option value, such commands
prompt for the password. Type the password when prompted and press Enter.
SQL statements can be executed using the mysql command-line client (connect as
root to ensure that you have the necessary privileges).

## 3.1 Before You Begin

Review the information in this section before upgrading. Perform any recommended actions.
• Understand what may occur during an upgrade. See Section 3.4, “What the MySQL Upgrade Process
Upgrades”.
• Protect your data by creating a backup. The backup should include the mysql system database, which
contains the MySQL data dictionary tables and system tables. See Section 9.2, “Database Backup
Methods”.
Important
Downgrade from MySQL 8.4 to MySQL 8.3, or from a MySQL 8.4 release to a
previous MySQL 8.4 release, is not supported. The only supported alternative
is to restore a backup taken before upgrading. It is therefore imperative that you
back up your data before starting the upgrade process.

• Review Section 3.2, “Upgrade Paths” to ensure that your intended upgrade path is supported.
• Review Section 3.5, “Changes in MySQL 8.4” for changes that you should be aware of before upgrading.
Some changes may require action.
• Review Section 1.4, “What Is New in MySQL 8.4 since MySQL 8.0” for deprecated and removed
features. An upgrade may require changes with respect to those features if you use any of them.
• Review Section 1.5, “Server and Status Variables and Options Added, Deprecated, or Removed
in MySQL 8.4 since 8.0”. If you use deprecated or removed variables, an upgrade may require
configuration changes.
• Review the Release Notes for information about fixes, changes, and new features.
• If you use replication, review Section 19.5.3, “Upgrading or Downgrading a Replication Topology”.
• Review Section 3.3, “Upgrade Best Practices” and plan accordingly.
• Upgrade procedures vary by platform and how the initial installation was performed. Use the procedure
that applies to your current MySQL installation:
• For binary and package-based installations on non-Windows platforms, refer to Section 3.7,
“Upgrading MySQL Binary or Package-based Installations on Unix/Linux”.
Note
For supported Linux distributions, the preferred method for upgrading package-
based installations is to use the MySQL software repositories (MySQL Yum
Repository, MySQL APT Repository, and MySQL SLES Repository).
• For installations on an Enterprise Linux platform or Fedora using the MySQL Yum Repository, refer to
Section 3.8, “Upgrading MySQL with the MySQL Yum Repository”.
• For installations on Ubuntu using the MySQL APT repository, refer to Section 3.9, “Upgrading MySQL
with the MySQL APT Repository”.
• For installations on SLES using the MySQL SLES repository, refer to Section 3.10, “Upgrading MySQL
with the MySQL SLES Repository”.
• For installations performed using Docker, refer to Section 3.12, “Upgrading a Docker Installation of
MySQL”.
• For installations on Windows, refer to Section 3.11, “Upgrading MySQL on Windows”.
• If your MySQL installation contains a large amount of data that might take a long time to convert after
an in-place upgrade, it may be useful to create a test instance for assessing the conversions that are
required and the work involved to perform them. To create a test instance, make a copy of your MySQL
instance that contains the mysql database and other databases without the data. Run the upgrade
procedure on the test instance to assess the work involved to perform the actual data conversion.
• Rebuilding and reinstalling MySQL language interfaces is recommended when you install or upgrade to
a new release of MySQL. This applies to MySQL interfaces such as PHP mysql extensions and the Perl
DBD::mysql module.
