# Chapter 2 Installing MySQL — Overview

> Source PDF pages: 91–92

Chapter 2 Installing MySQL
Table of Contents
2.1 General Installation Guidance ..................................................................................................... 61
2.1.1 Supported Platforms ........................................................................................................ 61
2.1.2 Which MySQL Version and Distribution to Install ............................................................... 62
2.1.3 How to Get MySQL ......................................................................................................... 62
2.1.4 Verifying Package Integrity Using MD5 Checksums or GnuPG ........................................... 63
2.1.5 Installation Layouts .......................................................................................................... 80
2.1.6 Compiler-Specific Build Characteristics ............................................................................. 80
2.2 Installing MySQL on Unix/Linux Using Generic Binaries ................................................................ 81
2.3 Installing MySQL on Microsoft Windows ...................................................................................... 84
2.3.1 Choosing an Installation Package ..................................................................................... 86
2.3.2 Configuration: Using MySQL Configurator ......................................................................... 88
2.3.3 Configuration: Manually .................................................................................................. 107
2.3.4 Troubleshooting a Microsoft Windows MySQL Server Installation ...................................... 115
2.3.5 Windows Postinstallation Procedures .............................................................................. 117
2.3.6 Windows Platform Restrictions ........................................................................................ 119
2.4 Installing MySQL on macOS ..................................................................................................... 121
2.4.1 General Notes on Installing MySQL on macOS ............................................................... 121
2.4.2 Installing MySQL on macOS Using Native Packages ....................................................... 122
2.4.3 Installing and Using the MySQL Launch Daemon ............................................................ 124
2.4.4 Installing and Using the MySQL Preference Pane ............................................................ 127
2.5 Installing MySQL on Linux ........................................................................................................ 131
2.5.1 Installing MySQL on Linux Using the MySQL Yum Repository .......................................... 132
2.5.2 Installing MySQL on Linux Using the MySQL APT Repository .......................................... 137
2.5.3 Using the MySQL SLES Repository ................................................................................ 146
2.5.4 Installing MySQL on Linux Using RPM Packages from Oracle .......................................... 152
2.5.5 Installing MySQL on Linux Using Debian Packages from Oracle ....................................... 157
2.5.6 Deploying MySQL on Linux with Docker Containers ......................................................... 158
2.5.7 Installing MySQL on Linux from the Native Software Repositories ..................................... 171
2.5.8 Installing MySQL on Linux with Juju ............................................................................... 173
2.5.9 Managing MySQL Server with systemd ........................................................................... 173
2.6 Installing MySQL Using Unbreakable Linux Network (ULN) ......................................................... 178
2.7 Installing MySQL on Solaris ...................................................................................................... 179
2.7.1 Installing MySQL on Solaris Using a Solaris PKG ............................................................ 180
2.8 Installing MySQL from Source ................................................................................................... 181
2.8.1 Source Installation Methods ............................................................................................ 181
2.8.2 Source Installation Prerequisites ..................................................................................... 182
2.8.3 MySQL Layout for Source Installation ............................................................................. 183
2.8.4 Installing MySQL Using a Standard Source Distribution ................................................... 183
2.8.5 Installing MySQL Using a Development Source Tree ....................................................... 188
2.8.6 Configuring SSL Library Support ..................................................................................... 189
2.8.7 MySQL Source-Configuration Options ............................................................................. 190
2.8.8 Dealing with Problems Compiling MySQL ....................................................................... 216
2.8.9 MySQL Configuration and Third-Party Tools .................................................................... 218
2.8.10 Generating MySQL Doxygen Documentation Content .................................................... 218
2.9 Postinstallation Setup and Testing ............................................................................................. 219
2.9.1 Initializing the Data Directory .......................................................................................... 219
2.9.2 Starting the Server ......................................................................................................... 225
2.9.3 Testing the Server ......................................................................................................... 228

2.9.4 Securing the Initial MySQL Account ................................................................................ 230
2.9.5 Starting and Stopping MySQL Automatically .................................................................... 231
2.10 Perl Installation Notes ............................................................................................................. 232
2.10.1 Installing Perl on Unix .................................................................................................. 233
2.10.2 Installing ActiveState Perl on Windows .......................................................................... 234
2.10.3 Problems Using the Perl DBI/DBD Interface .................................................................. 234
This chapter describes how to obtain and install MySQL. A summary of the procedure follows and later
sections provide the details. If you plan to upgrade an existing version of MySQL to a newer version rather
than install MySQL for the first time, see Chapter 3, Upgrading MySQL, for information about upgrade
procedures and about issues that you should consider before upgrading.
If you are interested in migrating to MySQL from another database system, see Section A.8, “MySQL 8.4
FAQ: Migration”, which contains answers to some common questions concerning migration issues.
Installation of MySQL generally follows the steps outlined here:
1. Determine whether MySQL runs and is supported on your platform.
Please note that not all platforms are equally suitable for running MySQL, and that not all platforms
on which MySQL is known to run are officially supported by Oracle Corporation. For information about
those platforms that are officially supported, see https://www.mysql.com/support/supportedplatforms/
database.html on the MySQL website.
2. Choose which track to install.
MySQL offers an LTS series, such as MySQL 8.4, and an Innovation series. They address different use
cases as described at Section 1.3, “MySQL Releases: Innovation and LTS”.
3. Choose which distribution to install.
Several versions of MySQL are available, and most are available in several distribution formats. You
can choose from pre-packaged distributions containing binary (precompiled) programs or source code.
When in doubt, use a binary distribution. Oracle also provides access to the MySQL source code for
those who want to see recent developments and test new code. To determine which version and type
of distribution you should use, see Section 2.1.2, “Which MySQL Version and Distribution to Install”.
4. Download the distribution that you want to install.
For instructions, see Section 2.1.3, “How to Get MySQL”. To verify the integrity of the distribution, use
the instructions in Section 2.1.4, “Verifying Package Integrity Using MD5 Checksums or GnuPG”.
5. Install the distribution.
To install MySQL from a binary distribution, use the instructions in Section 2.2, “Installing MySQL on
Unix/Linux Using Generic Binaries”. Alternatively, use the Secure Deployment Guide, which provides
procedures for deploying a generic binary distribution of MySQL Enterprise Edition Server with features
for managing the security of your MySQL installation.
To install MySQL from a source distribution or from the current development source tree, use the
instructions in Section 2.8, “Installing MySQL from Source”.
6. Perform any necessary postinstallation setup.
After installing MySQL, see Section 2.9, “Postinstallation Setup and Testing”, for information
about making sure the MySQL server is working properly. Also refer to the information provided in
Section 2.9.4, “Securing the Initial MySQL Account”. This section describes how to secure the initial
