# 17.22 InnoDB Restrictions and Limitations

> Chapter: Chapter 17 The InnoDB Storage Engine | Source PDF pages: 3550–3552

ERROR 1070 (42000): Too many key parts specified; max 16 parts allowed
• The maximum row size, excluding any variable-length columns that are stored off-page, is slightly less
than half of a page for 4KB, 8KB, 16KB, and 32KB page sizes. For example, the maximum row size for
the default innodb_page_size of 16KB is about 8000 bytes. However, for an InnoDB page size of
64KB, the maximum row size is approximately 16000 bytes. LONGBLOB and LONGTEXT columns must be
less than 4GB, and the total row size, including BLOB and TEXT columns, must be less than 4GB.
If a row is less than half a page long, all of it is stored locally within the page. If it exceeds half a page,
variable-length columns are chosen for external off-page storage until the row fits within half a page, as
described in Section 17.11.2, “File Space Management”.
• Although InnoDB supports row sizes larger than 65,535 bytes internally, MySQL itself imposes a row-
size limit of 65,535 for the combined size of all columns. See Section 10.4.7, “Limits on Table Column
Count and Row Size”.
• The maximum table or tablespace size is impacted by the server's file system, which can impose a
maximum file size that is smaller than the internal 64 TiB size limit defined by InnoDB. For example, the
ext4 file system on Linux has a maximum file size of 16 TiB, so the maximum table or tablespace size
becomes 16 TiB instead of 64 TiB. Another example is the FAT32 file system, which has a maximum file
size of 4 GB.
If you require a larger system tablespace, configure it using several smaller data files rather than one
large data file, or distribute table data across file-per-table and general tablespace data files.
• The combined maximum size for InnoDB log files is 512GB.
• The minimum tablespace size is slightly larger than 10MB. The maximum tablespace size depends on
the InnoDB page size.
Table 17.26 InnoDB Maximum Tablespace Size
InnoDB Page Size
Maximum Tablespace Size
4KB
16TB
8KB
32TB
16KB
64TB
32KB
128TB
64KB
256TB
The maximum tablespace size is also the maximum size for a table.
• An InnoDB instance supports up to 2^32 (4294967296) tablespaces, with a small number of those
tablespaces reserved for undo and temporary tables.
• Shared tablespaces support up to 2^32 (4294967296) tables.
• The path of a tablespace file, including the file name, cannot exceed the MAX_PATH limit on Windows.
Prior to Windows 10, the MAX_PATH limit is 260 characters. As of Windows 10, version 1607, MAX_PATH
limitations are removed from common Win32 file and directory functions, but you must enable the new
behavior.
• For limits associated with concurrent read-write transactions, see Section 17.6.6, “Undo Logs”.

## 17.22 InnoDB Restrictions and Limitations

This section describes restrictions and limitations of the InnoDB storage engine.
• You cannot create a table with a column name that matches the name of an internal InnoDB column
(including DB_ROW_ID, DB_TRX_ID, and DB_ROLL_PTR. This restriction applies to use of the names in
any lettercase.
mysql> CREATE TABLE t1 (c1 INT, db_row_id INT) ENGINE=INNODB;
ERROR 1166 (42000): Incorrect column name 'db_row_id'
• SHOW TABLE STATUS does not provide accurate statistics for InnoDB tables except for the physical
size reserved by the table. The row count is only a rough estimate used in SQL optimization.
• InnoDB does not keep an internal count of rows in a table because concurrent transactions might “see”
different numbers of rows at the same time. Consequently, SELECT COUNT(*) statements only count
rows visible to the current transaction.
For information about how InnoDB processes SELECT COUNT(*) statements, refer to the COUNT()
description in Section 14.19.1, “Aggregate Function Descriptions”.
• ROW_FORMAT=COMPRESSED is unsupported for page sizes greater than 16KB.
• A MySQL instance using a particular InnoDB page size (innodb_page_size) cannot use data files or
log files from an instance that uses a different page size.
• For limitations associated with importing tables using the Transportable Tablespaces feature, see Table
Import Limitations.
• For limitations associated with online DDL, see Section 17.12.8, “Online DDL Limitations”.
• For limitations associated with general tablespaces, see General Tablespace Limitations.
• For limitations associated with data-at-rest encryption, see Encryption Limitations.
