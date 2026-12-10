# 3.5 Changes in MySQL 8.4

> Chapter: Chapter 3 Upgrading MySQL | Source PDF pages: 276–277

To upgrade in this case, remove or rename the existing sys schema first. Then perform the upgrade
procedure again. (It may be necessary to force step 2.)
To prevent the sys schema check, start the server with the --upgrade=NONE or --
upgrade=MINIMAL option.
• Step 2 upgrades the system tables to ensure that they have the current structure, and this includes
the help tables but not the time zone tables. The procedure for loading time zone tables is platform
dependent and requires decision making by the DBA, so it cannot be done automatically.
• When Step 2 is upgrading the system tables in the mysql schema, the column order in the primary
key of the mysql.db, mysql.tables_priv, mysql.columns_priv and mysql.procs_priv
tables is changed to place the host name and user name columns together. Placing the host name and
user name together means that index lookup can be used, which improves performance for CREATE
USER, DROP USER, and RENAME USER statements, and for ACL checks for multiple users with multiple
privileges. Dropping and re-creating the index is necessary and might take some time if the system has a
large number of users and privileges.
• Step 2 processes all tables in all user schemas as necessary. Table checking might take a long time to
complete. Each table is locked and therefore unavailable to other sessions while it is being processed.
Check and repair operations can be time-consuming, particularly for large tables. Table checking uses
the FOR UPGRADE option of the CHECK TABLE statement. For details about what this option entails, see
Section 15.7.3.2, “CHECK TABLE Statement”.
To prevent table checking, start the server with the --upgrade=NONE or --upgrade=MINIMAL option.
To force table checking, start the server with the --upgrade=FORCE option.
• Step 2 marks all checked and repaired tables with the current MySQL version number. This ensures that
the next time upgrade checking occurs with the same version of the server, it can be determined whether
there is any need to check or repair a given table again.

## 3.5 Changes in MySQL 8.4

Before upgrading to MySQL 8.4, review the changes described in the following sections to identify those
that apply to your current MySQL installation and applications.
• Incompatible Changes in MySQL 8.4
• Changed Server Defaults
In addition, you can consult the resources listed here:
• Section 1.4, “What Is New in MySQL 8.4 since MySQL 8.0”
• MySQL 8.4 Release Notes
Incompatible Changes in MySQL 8.4
This section contains information about incompatible changes in MySQL 8.4.
• Spatial indexes.
 When upgrading to MySQL 8.4.4 or later, it is recommended that you drop any
spatial indexes beforehand, then re-create them after the upgrade is complete. Alternatively, you can
drop and re-create such indexes immediately following the upgrade, but before making use of any of the
tables in which they occur.

For more information, see Section 13.4.10, “Creating Spatial Indexes”.
• WAIT_UNTIL_SQL_THREAD_AFTER_GTIDS() function removed.
 The
WAIT_UNTIL_SQL_THREAD_AFTER_GTIDS() SQL function, deprecated in MySQL 8.0 has been
removed; attempting to invoke it now causes a syntax error. Use WAIT_FOR_EXECUTED_GTID_SET()
instead.
• authentication_fido and authentication_fido_client no longer available on some
platforms.
 Due to upgrading the libfido2 library bundled with the server to version 1.13.0, which
requires OpenSSL 1.1.1 or higher, the authentication_fido and authentication_fido_client
authentication plugins are no longer available on Enterprise Linux 6, Enterprise Linux 7, Solaris 11, or
SUSE Enterprise Linux 12.
• NULL disallowed for command-line options.
 Setting server variables equal to SQL NULL on the
command line is not supported. In MySQL 8.4, setting any of these to NULL is specifically disallowed,
and attempting to do is rejected with an error.
The following variables are excepted from this restriction: admin_ssl_ca, admin_ssl_capath,
admin_ssl_cert, admin_ssl_cipher, admin_tls_ciphersuites, admin_ssl_key,
admin_ssl_crl, admin_ssl_crlpath, basedir, character_sets_dir, ft_stopword_file,
group_replication_recovery_tls_ciphersuites, init_file, lc_messages_dir,
plugin_dir, relay_log, relay_log_info_file, replica_load_tmpdir, ssl_ca,
ssl_capath, ssl_cert, ssl_cipher, ssl_crl, ssl_crlpath, ssl_key, socket,
tls_ciphersuites, and tmpdir.
See also Section 7.1.8, “Server System Variables”.
For additional information about changes in MySQL 8.4, see Section 1.4, “What Is New in MySQL 8.4
since MySQL 8.0”.
Changed Server Defaults
This section contains information about MySQL server system variables whose default values have
changed in MySQL 8.4 as compared to MySQL 8.0.
System Variable
Old Default
New Default
InnoDB changes
innodb_adaptive_hash_index ON
OFF
innodb_buffer_pool_in_core_file
ON
OFF
innodb_buffer_pool_instances
innodb_buffer_pool_size <
1GB: 1; otherwise: 8
innodb_buffer_pool_size <=
1GB: 1; otherwise: MIN( 0.5 *
(innodb_buffer_pool_size
/
innodb_buffer_pool_chunk_size),
0.25 * number_of_cpus)
innodb_change_buffering
all
none
innodb_doublewrite_files
innodb_buffer_pool_instances
* 2
2
innodb_doublewrite_pages
Value of
innodb_write_io_threads
128
innodb_flush_method
fsync
O_DIRECT if supported, otherwise
fsync
