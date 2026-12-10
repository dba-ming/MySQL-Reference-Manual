# Chapter 2 Installing and Upgrading MySQL — Overview

> Source PDF pages: 89–91

Chapter 2 Installing and Upgrading MySQL
Table of Contents
2.1 General Installation Guidance ..................................................................................................... 64
2.1.1 Supported Platforms ........................................................................................................ 64
2.1.2 Which MySQL Version and Distribution to Install ............................................................... 64
2.1.3 How to Get MySQL ......................................................................................................... 65
2.1.4 Verifying Package Integrity Using MD5 Checksums or GnuPG ........................................... 65
2.1.5 Installation Layouts .......................................................................................................... 82
2.1.6 Compiler-Specific Build Characteristics ............................................................................. 82
2.2 Installing MySQL on Unix/Linux Using Generic Binaries ................................................................ 82
2.3 Installing MySQL on Microsoft Windows ...................................................................................... 85
2.3.1 MySQL Installation Layout on Microsoft Windows .............................................................. 88
2.3.2 Choosing an Installation Package ..................................................................................... 89
2.3.3 MySQL Installer for Windows ........................................................................................... 90
2.3.4 Installing MySQL on Microsoft Windows Using a noinstall ZIP Archive ......................... 122
2.3.5 Troubleshooting a Microsoft Windows MySQL Server Installation ...................................... 130
2.3.6 Windows Postinstallation Procedures .............................................................................. 131
2.3.7 Windows Platform Restrictions ........................................................................................ 133
2.4 Installing MySQL on macOS ..................................................................................................... 135
2.4.1 General Notes on Installing MySQL on macOS ............................................................... 135
2.4.2 Installing MySQL on macOS Using Native Packages ....................................................... 136
2.4.3 Installing a MySQL Launch Daemon ............................................................................... 141
2.4.4 Installing and Using the MySQL Preference Pane ............................................................ 143
2.5 Installing MySQL on Linux ........................................................................................................ 148
2.5.1 Installing MySQL on Linux Using the MySQL Yum Repository .......................................... 149
2.5.2 Replacing a Third-Party Distribution of MySQL Using the MySQL Yum Repository ............. 153
2.5.3 Installing MySQL on Linux Using the MySQL APT Repository .......................................... 155
2.5.4 Installing MySQL on Linux Using the MySQL SLES Repository ........................................ 155
2.5.5 Installing MySQL on Linux Using RPM Packages from Oracle .......................................... 156
2.5.6 Installing MySQL on Linux Using Debian Packages from Oracle ....................................... 159
2.5.7 Installing MySQL on Linux from the Native Software Repositories ..................................... 161
2.5.8 Deploying MySQL on Linux with Docker ......................................................................... 165
2.5.9 Installing MySQL on Linux with Juju ............................................................................... 173
2.6 Installing MySQL Using Unbreakable Linux Network (ULN) ......................................................... 173
2.7 Installing MySQL on Solaris ...................................................................................................... 173
2.7.1 Installing MySQL on Solaris Using a Solaris PKG ............................................................ 174
2.8 Installing MySQL on FreeBSD ................................................................................................... 175
2.9 Installing MySQL from Source ................................................................................................... 176
2.9.1 Source Installation Methods ............................................................................................ 176
2.9.2 Source Installation Prerequisites ..................................................................................... 176
2.9.3 MySQL Layout for Source Installation ............................................................................. 178
2.9.4 Installing MySQL Using a Standard Source Distribution ................................................... 178
2.9.5 Installing MySQL Using a Development Source Tree ....................................................... 182
2.9.6 Configuring SSL Library Support ..................................................................................... 184
2.9.7 MySQL Source-Configuration Options ............................................................................. 185
2.9.8 Dealing with Problems Compiling MySQL ....................................................................... 201
2.9.9 MySQL Configuration and Third-Party Tools .................................................................... 203
2.10 Postinstallation Setup and Testing ........................................................................................... 203
2.10.1 Initializing the Data Directory ........................................................................................ 204
2.10.2 Starting the Server ....................................................................................................... 207

2.10.3 Testing the Server ....................................................................................................... 209
2.10.4 Securing the Initial MySQL Accounts ............................................................................ 211
2.10.5 Starting and Stopping MySQL Automatically .................................................................. 216
2.11 Upgrading MySQL .................................................................................................................. 217
2.11.1 Before You Begin ......................................................................................................... 217
2.11.2 Upgrade Paths ............................................................................................................. 218
2.11.3 Changes in MySQL 5.6 ................................................................................................ 218
2.11.4 Upgrading MySQL Binary or Package-based Installations on Unix/Linux .......................... 225
2.11.5 Upgrading MySQL with the MySQL Yum Repository ...................................................... 227
2.11.6 Upgrading MySQL with the MySQL APT Repository ...................................................... 229
2.11.7 Upgrading MySQL with the MySQL SLES Repository .................................................... 229
2.11.8 Upgrading MySQL on Windows .................................................................................... 229
2.11.9 Upgrade Troubleshooting .............................................................................................. 231
2.11.10 Rebuilding or Repairing Tables or Indexes .................................................................. 232
2.11.11 Copying MySQL Databases to Another Machine .......................................................... 233
2.12 Downgrading MySQL .............................................................................................................. 234
2.12.1 Before You Begin ......................................................................................................... 234
2.12.2 Downgrade Paths ......................................................................................................... 235
2.12.3 Downgrade Notes ........................................................................................................ 235
2.12.4 Downgrading Binary and Package-based Installations on Unix/Linux ............................... 237
2.12.5 Downgrade Troubleshooting ......................................................................................... 239
2.13 Perl Installation Notes ............................................................................................................. 239
2.13.1 Installing Perl on Unix .................................................................................................. 239
2.13.2 Installing ActiveState Perl on Windows .......................................................................... 240
2.13.3 Problems Using the Perl DBI/DBD Interface .................................................................. 241
This chapter describes how to obtain and install MySQL. A summary of the procedure follows and later
sections provide the details. If you plan to upgrade an existing version of MySQL to a newer version rather
than install MySQL for the first time, see Section 2.11, “Upgrading MySQL”, for information about upgrade
procedures and about issues that you should consider before upgrading.
If you are interested in migrating to MySQL from another database system, see Section A.8, “MySQL 5.6
FAQ: Migration”, which contains answers to some common questions concerning migration issues.
Installation of MySQL generally follows the steps outlined here:
1. Determine whether MySQL runs and is supported on your platform.
Please note that not all platforms are equally suitable for running MySQL, and that not all platforms
on which MySQL is known to run are officially supported by Oracle Corporation. For information about
those platforms that are officially supported, see https://www.mysql.com/support/supportedplatforms/
database.html on the MySQL website.
2. Choose which distribution to install.
Several versions of MySQL are available, and most are available in several distribution formats. You
can choose from pre-packaged distributions containing binary (precompiled) programs or source code.
When in doubt, use a binary distribution. Oracle also provides access to the MySQL source code for
those who want to see recent developments and test new code. To determine which version and type
of distribution you should use, see Section 2.1.2, “Which MySQL Version and Distribution to Install”.
3. Download the distribution that you want to install.
For instructions, see Section 2.1.3, “How to Get MySQL”. To verify the integrity of the distribution, use
the instructions in Section 2.1.4, “Verifying Package Integrity Using MD5 Checksums or GnuPG”.

4. Install the distribution.
To install MySQL from a binary distribution, use the instructions in Section 2.2, “Installing MySQL on
Unix/Linux Using Generic Binaries”.
To install MySQL from a source distribution or from the current development source tree, use the
instructions in Section 2.9, “Installing MySQL from Source”.
5. Perform any necessary postinstallation setup.
After installing MySQL, see Section 2.10, “Postinstallation Setup and Testing” for information
about making sure the MySQL server is working properly. Also refer to the information provided in
Section 2.10.4, “Securing the Initial MySQL Accounts”. This section describes how to secure the initial
MySQL user accounts, which have no passwords until you assign passwords. The section applies
whether you install MySQL using a binary or source distribution.
6. If you want to run the MySQL benchmark scripts, Perl support for MySQL must be available. See
Section 2.13, “Perl Installation Notes”.
Instructions for installing MySQL on different platforms and environments is available on a platform by
platform basis:
• Unix, Linux, FreeBSD
For instructions on installing MySQL on most Linux and Unix platforms using a generic binary (for
example, a .tar.gz package), see Section 2.2, “Installing MySQL on Unix/Linux Using Generic
Binaries”.
For information on building MySQL entirely from the source code distributions or the source code
repositories, see Section 2.9, “Installing MySQL from Source”
For specific platform help on installation, configuration, and building from source see the corresponding
platform section:
• Linux, including notes on distribution specific methods, see Section 2.5, “Installing MySQL on Linux”.
• Solaris, including PKG and IPS formats, see Section 2.7, “Installing MySQL on Solaris”.
• IBM AIX, see Section 2.7, “Installing MySQL on Solaris”.
• FreeBSD, see Section 2.8, “Installing MySQL on FreeBSD”.
• Microsoft Windows
For instructions on installing MySQL on Microsoft Windows, using either the MySQL Installer or Zipped
binary, see Section 2.3, “Installing MySQL on Microsoft Windows”.
For details and instructions on building MySQL from source code using Microsoft Visual Studio, see
Section 2.9, “Installing MySQL from Source”.
• macOS
For installation on macOS, including using both the binary package and native PKG formats, see
Section 2.4, “Installing MySQL on macOS”.
For information on making use of an macOS Launch Daemon to automatically start and stop MySQL,
see Section 2 4 3 “Installing a MySQL Launch Daemon”
