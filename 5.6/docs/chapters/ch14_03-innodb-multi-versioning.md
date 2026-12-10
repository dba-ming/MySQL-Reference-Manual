# 14.3 InnoDB Multi-Versioning

> Chapter: Chapter 14 The InnoDB Storage Engine | Source PDF pages: 2017–2017

• Transaction isolation levels and the SET TRANSACTION statement. See Section 14.7.2.1, “Transaction
Isolation Levels”.
• The low-level details of InnoDB locking. Details can be viewed in the INFORMATION_SCHEMA tables.
See Section 14.15.2, “InnoDB INFORMATION_SCHEMA Transaction and Locking Information”.
Durability
The durability aspect of the ACID model involves MySQL software features interacting with your particular
hardware configuration. Because of the many possibilities depending on the capabilities of your CPU,
network, and storage devices, this aspect is the most complicated to provide concrete guidelines for. (And
those guidelines might take the form of “buy new hardware”.) Related MySQL features include:
• The InnoDB doublewrite buffer. See Section 14.6.5, “Doublewrite Buffer”.
• The innodb_flush_log_at_trx_commit variable.
• The sync_binlog variable.
• The innodb_file_per_table variable.
• The write buffer in a storage device, such as a disk drive, SSD, or RAID array.
• A battery-backed cache in a storage device.
• The operating system used to run MySQL, in particular its support for the fsync() system call.
• An uninterruptible power supply (UPS) protecting the electrical power to all computer servers and
storage devices that run MySQL servers and store MySQL data.
• Your backup strategy, such as frequency and types of backups, and backup retention periods.
• For distributed or hosted data applications, the particular characteristics of the data centers where the
hardware for the MySQL servers is located, and network connections between the data centers.

## 14.3 InnoDB Multi-Versioning

InnoDB is a multi-version storage engine. It keeps information about old versions of changed rows to
support transactional features such as concurrency and rollback. This information is stored in the system
tablespace or undo tablespaces in a data structure called a rollback segment. See Section 14.6.3.3,
“Undo Tablespaces”. InnoDB uses the information in the rollback segment to perform the undo operations
needed in a transaction rollback. It also uses the information to build earlier versions of a row for a
consistent read. See Section 14.7.2.3, “Consistent Nonlocking Reads”.
Internally, InnoDB adds three fields to each row stored in the database:
• A 6-byte DB_TRX_ID field indicates the transaction identifier for the last transaction that inserted or
updated the row. Also, a deletion is treated internally as an update where a special bit in the row is set to
mark it as deleted.
• A 7-byte DB_ROLL_PTR field called the roll pointer. The roll pointer points to an undo log record written
to the rollback segment. If the row was updated, the undo log record contains the information necessary
to rebuild the content of the row before it was updated.
• A 6-byte DB_ROW_ID field contains a row ID that increases monotonically as new rows are inserted. If
InnoDB generates a clustered index automatically, the index contains row ID values. Otherwise, the
DB_ROW_ID column does not appear in any index.
