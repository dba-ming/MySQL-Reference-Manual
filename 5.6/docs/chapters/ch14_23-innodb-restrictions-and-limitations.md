# 14.23 InnoDB Restrictions and Limitations

> Chapter: Chapter 14 The InnoDB Storage Engine | Source PDF pages: 2332–2334

MySQL instance, the maximum row size is 4000 bytes for 8KB pages, or 2000 bytes for 4KB pages.
LONGBLOB and LONGTEXT columns must be less than 4GB, and the total row size, including BLOB and
TEXT columns must be less than 4GB.
If a row is less than half a page long, all of it is stored locally within the page. If it exceeds half a page,
variable-length columns are chosen for external off-page storage until the row fits within half a page, as
described in Section 14.12.2, “File Space Management”.
• Although InnoDB supports row sizes larger than 65,535 bytes internally, MySQL itself imposes a row-
size limit of 65,535 for the combined size of all columns. See Section 8.4.7, “Limits on Table Column
Count and Row Size”.
• On some older operating systems, files must be less than 2GB. This is not an InnoDB limitation. If you
require a large system tablespace, configure it using several smaller data files rather than one large data
file, or distribute table data across file-per-table data files.
• The combined maximum size for InnoDB log files is 512GB.
• The minimum tablespace size is slightly larger than 10MB. The maximum tablespace size depends on
the InnoDB page size.
Table 14.20 InnoDB Maximum Tablespace Size
InnoDB Page Size
Maximum Tablespace Size
4KB
16TB
8KB
32TB
16KB
64TB
The maximum tablespace size is also the maximum size for a table.
• Tablespace files cannot exceed 4GB on Windows 32-bit systems (Bug #80149).
• An InnoDB instance supports up to 2^32 (4294967296) tablespaces, with a small number of those
tablespaces reserved for undo and temporary tables.
• Shared tablespaces support up to 2^32 (4294967296) tables.
• The path of a tablespace file, including the file name, cannot exceed the MAX_PATH limit on Windows.
Prior to Windows 10, the MAX_PATH limit is 260 characters. As of Windows 10, version 1607, MAX_PATH
limitations are removed from common Win32 file and directory functions, but you must enable the new
behavior.
• For limits associated with concurrent read-write transactions, see Section 14.6.7, “Undo Logs”.

## 14.23 InnoDB Restrictions and Limitations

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
description in Section 12.19.1, “Aggregate Function Descriptions”.
• There is no guarantee that InnoDB functions normally with a page size greater than 16KB. Problems
compiling or running InnoDB may occur. In particular, ROW_FORMAT=COMPRESSED in the Barracuda file
format assumes that the page size is at most 16KB and uses 14-bit pointers.
• A MySQL instance using a particular InnoDB page size (innodb_page_size) cannot use data files or
log files from an instance that uses a different page size.
• InnoDB does not support indexes on spatial data type columns.
• For limitations associated with importing tables using the Transportable Tablespaces feature, see Table
Import Limitations.
• For limitations associated with online DDL, see Section 14.13.6, “Online DDL Limitations”.
