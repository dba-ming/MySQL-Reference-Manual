# Chapter 2 Installing MySQL — Overview

> Source PDF pages: 143–144

Chapter 2 Installing MySQL
Table of Contents
2.1 General Installation Guidance .................................................................................................... 113
2.1.1 Supported Platforms ....................................................................................................... 114
2.1.2 Which MySQL Version and Distribution to Install ............................................................. 114
2.1.3 How to Get MySQL ........................................................................................................ 115
2.1.4 Verifying Package Integrity Using MD5 Checksums or GnuPG ......................................... 115
2.1.5 Installation Layouts ........................................................................................................ 134
2.1.6 Compiler-Specific Build Characteristics ........................................................................... 134
2.2 Installing MySQL on Unix/Linux Using Generic Binaries .............................................................. 134
2.3 Installing MySQL on Microsoft Windows .................................................................................... 137
2.3.1 MySQL Installation Layout on Microsoft Windows ............................................................ 140
2.3.2 Choosing an Installation Package ................................................................................... 141
2.3.3 MySQL Installer for Windows ......................................................................................... 142
2.3.4 Installing MySQL on Microsoft Windows Using a noinstall ZIP Archive ......................... 172
2.3.5 Troubleshooting a Microsoft Windows MySQL Server Installation ...................................... 180
2.3.6 Windows Postinstallation Procedures .............................................................................. 181
2.3.7 Windows Platform Restrictions ........................................................................................ 183
2.4 Installing MySQL on macOS ..................................................................................................... 185
2.4.1 General Notes on Installing MySQL on macOS ............................................................... 185
2.4.2 Installing MySQL on macOS Using Native Packages ....................................................... 186
2.4.3 Installing and Using the MySQL Launch Daemon ............................................................ 193
2.4.4 Installing and Using the MySQL Preference Pane ............................................................ 196
2.5 Installing MySQL on Linux ........................................................................................................ 201
2.5.1 Installing MySQL on Linux Using the MySQL Yum Repository .......................................... 202
2.5.2 Installing MySQL on Linux Using the MySQL APT Repository .......................................... 207
2.5.3 Installing MySQL on Linux Using the MySQL SLES Repository ........................................ 207
2.5.4 Installing MySQL on Linux Using RPM Packages from Oracle .......................................... 207
2.5.5 Installing MySQL on Linux Using Debian Packages from Oracle ....................................... 212
2.5.6 Deploying MySQL on Linux with Docker Containers ......................................................... 213
2.5.7 Installing MySQL on Linux from the Native Software Repositories ..................................... 226
2.5.8 Installing MySQL on Linux with Juju ............................................................................... 229
2.5.9 Managing MySQL Server with systemd ........................................................................... 229
2.6 Installing MySQL Using Unbreakable Linux Network (ULN) ......................................................... 234
2.7 Installing MySQL on Solaris ...................................................................................................... 235
2.7.1 Installing MySQL on Solaris Using a Solaris PKG ............................................................ 236
2.8 Installing MySQL from Source ................................................................................................... 237
2.8.1 Source Installation Methods ............................................................................................ 237
2.8.2 Source Installation Prerequisites ..................................................................................... 238
2.8.3 MySQL Layout for Source Installation ............................................................................. 240
2.8.4 Installing MySQL Using a Standard Source Distribution ................................................... 240
2.8.5 Installing MySQL Using a Development Source Tree ....................................................... 244
2.8.6 Configuring SSL Library Support ..................................................................................... 246
2.8.7 MySQL Source-Configuration Options ............................................................................. 247
2.8.8 Dealing with Problems Compiling MySQL ....................................................................... 276
2.8.9 MySQL Configuration and Third-Party Tools .................................................................... 278
2.8.10 Generating MySQL Doxygen Documentation Content .................................................... 278
2.9 Postinstallation Setup and Testing ............................................................................................. 279
2.9.1 Initializing the Data Directory .......................................................................................... 280

2.9.2 Starting the Server ......................................................................................................... 285
2.9.3 Testing the Server ......................................................................................................... 288
2.9.4 Securing the Initial MySQL Account ................................................................................ 290
2.9.5 Starting and Stopping MySQL Automatically .................................................................... 292
2.10 Perl Installation Notes ............................................................................................................. 293
2.10.1 Installing Perl on Unix .................................................................................................. 293
2.10.2 Installing ActiveState Perl on Windows .......................................................................... 294
2.10.3 Problems Using the Perl DBI/DBD Interface .................................................................. 295
This chapter describes how to obtain and install MySQL. A summary of the procedure follows and later
sections provide the details. If you plan to upgrade an existing version of MySQL to a newer version rather
than install MySQL for the first time, see Chapter 3, Upgrading MySQL, for information about upgrade
procedures and about issues that you should consider before upgrading.
If you are interested in migrating to MySQL from another database system, see Section A.8, “MySQL 8.0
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
3. Choose which track to install.
MySQL offers a bugfix track (such as MySQL 8.4), and an innovation track (today it's MySQL 9.6) and
each track addresses different use cases. Both tracks are considered production-ready and include bug
fixes, while innovation releases also include new features and potential for modified behavior.
A bugfix track upgrade includes point releases, such as MySQL 8.4.x upgrading to 8.4.y, while
innovation track releases typically only have minor releases, such as MySQL 9.6.0 upgrading to 9.8.0.
However, an innovation track does have the occasional point release.
4. Download the distribution that you want to install.
For instructions, see Section 2.1.3, “How to Get MySQL”. To verify the integrity of the distribution, use
the instructions in Section 2.1.4, “Verifying Package Integrity Using MD5 Checksums or GnuPG”.
5. Install the distribution.
To install MySQL from a binary distribution, use the instructions in Section 2.2, “Installing MySQL on
Unix/Linux Using Generic Binaries”. Alternatively, use the Secure Deployment Guide, which provides
procedures for deploying a generic binary distribution of MySQL Enterprise Edition Server with features
for managing the security of your MySQL installation.
