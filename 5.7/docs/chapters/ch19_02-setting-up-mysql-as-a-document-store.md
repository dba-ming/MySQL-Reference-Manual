# 19.2 Setting Up MySQL as a Document Store

> Chapter: Chapter 19 Using MySQL as a Document Store | Source PDF pages: 3261–3266

• Create a new entry (insertion or addition)
• Read entries (queries)
• Update entries
• Delete entries
X Plugin
The MySQL Server plugin which enables communication using X Protocol. Supports clients that implement
X DevAPI and enables you to use MySQL as a document store.
X Protocol
A protocol to communicate with a MySQL Server running X Plugin. X Protocol supports both CRUD and
SQL operations, authentication via SASL, allows streaming (pipelining) of commands and is extensible on
the protocol and the message layer.

## 19.2 Setting Up MySQL as a Document Store

To use MySQL 5.7 as a document store, the X Plugin needs to be installed. Then you can use X Protocol
to communicate with the server. Without the X Plugin running, X Protocol clients cannot connect to the
server. The X Plugin is supplied with MySQL (5.7.12 or higher) — installing it does not involve a separate
download. This section describes how to install X Plugin.
Follow the steps outlined here:
1. Install or upgrade to MySQL 5.7.12 or higher.
When the installation or upgrade is done, start the server. For server startup instructions, see
Section 2.9.2, “Starting the Server”.
Note
MySQL Installer enables you to perform this and the next step (Install the X
Plugin) at the same time for new installations on Microsoft Windows. In the
Plugin and Extensions screen, check mark the Enable X Protocol/MySQL as
a Document Store check box. After the installation, verify that the X Plugin has
been installed.
2. Install the X Plugin. A non-root account can be used to install the plugin as long as the account has
INSERT privilege for the mysql.plugin table.
Always save your existing configuration settings before reconfiguring the server.
To install the built-in X Plugin, do one of the following:
• Using MySQL Installer for Windows:
a. Launch MySQL Installer for Windows. MySQL Installer dashboard opens.
b. Click the Reconfigure quick action for MySQL Server. Use Next and Back to configure the
following items:
• In Accounts and Roles, confirm the current root account password.

• In Plugin and Extensions, check mark the Enable X Protocol/MySQL as a Document Store
check box. MySQL Installer provides a default port number and opens the firewall port for
network access.
• In Apply Server Configuration, click Execute.
• Click Finish to close MySQL Installer.
c.
Install MySQL Shell.
• Using MySQL Shell:
a. Install MySQL Shell.
b. Open a terminal window (command prompt on Windows) and navigate to the MySQL binaries
location (for example, /usr/bin/ on Linux).
c.
Run the following command:
mysqlsh -u user -h localhost --classic --dba enableXProtocol
• Using the MySQL Client program:
a. Open a terminal window (command prompt on Windows) and navigate to the MySQL binaries
location (for example, /usr/bin/ on Linux).
b. Invoke the mysql command-line client:
mysql -u user -p
c.
Issue the following statement:
mysql> INSTALL PLUGIN mysqlx SONAME 'mysqlx.so';
Replace mysqlx.so with mysqlx.dll for Windows.
Important
The mysql.session user must exist before you can load X Plugin.
mysql.session was added in MySQL version 5.7.19. If your data
dictionary was initialized using an earlier version you must run the
mysql_upgrade procedure. If the upgrade is not run, X Plugin fails to
start with the error message There was an error when trying to
access the server with user: mysql.session@localhost.
Make sure the user is present in the server and that
mysql_upgrade was ran after a server update..
d. Install MySQL Shell.

3. Verify that the X Plugin has been installed.
When the X Plugin is installed properly, it shows up in the list when you query for active plugins on the
server with one of the following commands:
• MySQL Shell command:
mysqlsh -u user --sqlc -e "show plugins"
• MySQL Client program command:
mysql -u user -p -e "show plugins"
If you encounter problems with the X Plugin installation, or if you want to learn about alternative ways
of installing, configuring, or uninstalling server plugins, see Section 5.5.1, “Installing and Uninstalling
Plugins”.
mysqlxsys@localhost User Account
Installing the X Plugin creates a mysqlxsys@localhost user account. If, for some reason,
creating the user account fails, the X Plugin installation fails, too. Here is an explanation on what the
mysqlxsys@localhost user account is for and what to do when its creation fails.
The X Plugin installation process uses the MySQL root user to create an internal account for the
mysqlxsys@localhost user. The mysqlxsys@localhost account is used by the X Plugin for
authentication of external users against the MySQL account system and for killing sessions when
requested by a privileged user. The mysqlxsys@localhost account is created as locked, so it cannot be
used to log in by external users. If for some reason the MySQL root account is not available, before you
start the X Plugin installation you must manually create the mysqlxsys@localhost user by issuing the
following statements in the mysql command-line client:
CREATE USER IF NOT EXISTS mysqlxsys@localhost IDENTIFIED WITH
mysql_native_password AS 'password' ACCOUNT LOCK;
GRANT SELECT ON mysql.user TO mysqlxsys@localhost;
GRANT SUPER ON *.* TO mysqlxsys@localhost;
Uninstalling the X Plugin
If you ever want to uninstall (deactivate) the X Plugin, issue the following statement in the mysql
command-line client:
UNINSTALL PLUGIN mysqlx;
Do not use MySQL Shell to issue the previous statement. It works from MySQL Shell, but you get an error
(code 1130). Also, uninstalling the plugin removes the mysqlxsys user.

### 19.2.1 Installing MySQL Shell

This section describes how to download, install, and start MySQL Shell, which is an interactive JavaScript,
Python, or SQL interface supporting development and administration for the MySQL Server. MySQL Shell
is a component that you can install separately.
Requirements
MySQL Shell is available on Microsoft Windows, Linux, and macOS for 64-bit platforms. MySQL Shell
requires that the built-in X Plugin be active. You can install the server plugin before or after you install
MySQL Shell. For instructions, see Installing the X Plugin.

#### 19.2.1.1 Installing MySQL Shell on Microsoft Windows

Important
The Community version of MySQL Shell requires the Visual C++ Redistributable for
Visual Studio 2013 (available at the Microsoft Download Center) to work; make sure
that is installed on your Windows system before installing MySQL Shell.
Note
MySQL Shell is currently not supplied with an MSI Installer. See Installing MySQL
Shell Binaries for the manual install procedure.
To install MySQL Shell on Microsoft Windows using the MSI Installer, do the following:
1. Download the Windows (x86, 64-bit), MSI Installer package from http://dev.mysql.com/downloads/
shell/.
2. When prompted, click Run.
3. Follow the steps in the Setup Wizard.
Figure 19.1 Installation of MySQL Shell on Windows
If you have installed MySQL without enabling the X Plugin, then later on decide you want to install the X
Plugin, or if you are installing MySQL without using MySQL Installer, see Installing the X Plugin.
Installing MySQL Shell Binaries
To install MySQL Shell binaries:
1. Unzip the content of the Zip file to the MySQL products directory, for example C:\Program Files
\MySQL\.
2. To be able to start MySQL Shell from a command prompt add the bin directory C:\Program Files
\MySQL\mysql-shell-1.0.8-rc-windows-x86-64bit\bin to the PATH system variable.

#### 19.2.1.2 Installing MySQL Shell on Linux

Note
Installation packages for MySQL Shell are available only for a limited number of
Linux distributions, and only for 64-bit systems.
For supported Linux distributions, the easiest way to install MySQL Shell on Linux is to use the MySQL
APT repository or MySQL Yum repository. For systems not using the MySQL repositories, MySQL Shell
can also be downloaded and installed directly.
Installing MySQL Shell with the MySQL APT Repository
For Linux distributions supported by the MySQL APT repository, follow one of the paths below:
• If you do not yet have the MySQL APT repository as a software repository on your system, do the
following:
• Follow the steps given in Adding the MySQL APT Repository, paying special attention to the following:
• During the installation of the configuration package, when asked in the dialogue box to configure the
repository, make sure you choose MySQL 5.7 (which is the default option) as the release series you
want, and enable the MySQL Preview Packages component.
• Make sure you do not skip the step for updating package information for the MySQL APT repository:
sudo apt-get update
• Install MySQL Shell with this command:
sudo apt-get install mysql-shell
• If you already have the MySQL APT repository as a software repository on your system, do the following:
• Update package information for the MySQL APT repository:
sudo apt-get update
• Update the MySQL APT repository configuration package with the following command:
sudo apt-get install mysql-apt-config
When asked in the dialogue box to configure the repository, make sure you choose MySQL 5.7 (which
is the default option) as the release series you want, and enable the MySQL Preview Packages
component.
• Install MySQL Shell with this command:
sudo apt-get install mysql-shell
Installing MySQL Shell with the MySQL Yum Repository
For Linux distributions supported by the MySQL Yum repository, follow these steps to install MySQL Shell:
• Do one of the following:
• If you already have the MySQL Yum repository as a software repository on your system and the
repository was configured with the new release package mysql57-community-release, skip to the
next step (“Enable the MySQL Tools Preview subrepository...”).

• If you already have the MySQL Yum repository as a software repository on your system but have
configured the repository with the old release package mysql-community-release, it is easiest
to install MySQL Shell by first reconfiguring the MySQL Yum repository with the new mysql57-
community-release package. To do so, you need to remove your old release package first, with
the following command :
sudo yum remove mysql-community-release
For dnf-enabled systems, do this instead:
sudo dnf erase mysql-community-release
Then, follow the steps given in Adding the MySQL Yum Repository to install the new release package,
mysql57-community-release.
• If you do not yet have the MySQL Yum repository as a software repository on your system, follow the
steps given in Adding the MySQL Yum Repository.
• Enable the MySQL Tools Preview subrepository. You can do that by editing manually the /etc/
yum.repos.d/mysql-community.repo file. This is an example of the subrepository's default entry in
the file (the baseurl entry in your file might look different, depending on your Linux distribution):
[mysql-tools-preview]
name=MySQL Tools Preview
baseurl=http://repo.mysql.com/yum/mysql-tools-preview/el/6/$basearch/
enabled=0
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql
Change the entry enabled=0 to enabled=1 to enable the subrepository.
• Install MySQL Shell with this command:
sudo yum install mysql-shell
For dnf-enabled systems, do this instead:
sudo dnf install mysql-shell
Installing MySQL Shell from Direct Downloads from the MySQL Developer Zone
RPM, Debian, and source packages for installing MySQL Shell are also available for download at
Download MySQL Shell.

#### 19.2.1.3 Installing MySQL Shell on macOS

To install MySQL Shell on macOS, do the following:
1. Download the package from http://dev.mysql.com/downloads/shell/.
2. Double-click the downloaded DMG to mount it. Finder opens.
3. Double-click the .pkg file shown in the Finder window.
4. Follow the steps in the installation wizard.
