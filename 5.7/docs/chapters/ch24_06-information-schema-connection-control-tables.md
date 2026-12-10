# 24.6 INFORMATION_SCHEMA Connection Control Tables

> Chapter: Chapter 24 INFORMATION_SCHEMA Tables | Source PDF pages: 4199–4199

• PROCESS_COUNT
The 10ms interval in which the statement that uses this thread is currently executing. 0 means no
statement is executing, 1 means it is in the first 10ms, and so forth.
• WAIT_TYPE
The type of wait for the thread. NULL means the thread is not blocked. Otherwise, the thread is blocked
by a call to thd_wait_begin() and the value specifies the type of wait. The xxx_WAIT columns of the
TP_THREAD_GROUP_STATS table accumulate counts for each wait type.
The WAIT_TYPE value is a string that describes the type of wait, as shown in the following table.
Table 24.8 TP_THREAD_STATE Table WAIT_TYPE Values
Wait Type
Meaning
THD_WAIT_SLEEP
Waiting for sleep
THD_WAIT_DISKIO
Waiting for Disk IO
THD_WAIT_ROW_LOCK
Waiting for row lock
THD_WAIT_GLOBAL_LOCK
Waiting for global lock
THD_WAIT_META_DATA_LOCK
Waiting for metadata lock
THD_WAIT_TABLE_LOCK
Waiting for table lock
THD_WAIT_USER_LOCK
Waiting for user lock
THD_WAIT_BINLOG
Waiting for binlog
THD_WAIT_GROUP_COMMIT
Waiting for group commit
THD_WAIT_SYNC
Waiting for fsync

## 24.6 INFORMATION_SCHEMA Connection Control Tables

The following sections describe the INFORMATION_SCHEMA tables associated with the
connection_control plugin.

### 24.6.1 INFORMATION_SCHEMA Connection Control Table Reference

The following table summarizes INFORMATION_SCHEMA connection control tables. For greater detail, see
the individual table descriptions.
Table 24.9 INFORMATION_SCHEMA Connection Control Tables
Table Name
Description
CONNECTION_CONTROL_FAILED_LOGIN_ATTEMPTSCurrent number of consecutive failed connection
attempts per account
24.6.2 The INFORMATION_SCHEMA
CONNECTION_CONTROL_FAILED_LOGIN_ATTEMPTS Table
This table provides information about the current number of consecutive failed connection attempts per
account (user/host combination). The table was added in MySQL 5.7.17.
CONNECTION_CONTROL_FAILED_LOGIN_ATTEMPTS has these columns:
