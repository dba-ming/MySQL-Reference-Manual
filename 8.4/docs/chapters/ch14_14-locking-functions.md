# 14.14 Locking Functions

> Chapter: Chapter 14 Functions and Operators | Source PDF pages: 2440–2442

-> 'any string'
mysql> SELECT UNCOMPRESS('any string');
        -> NULL
• UNCOMPRESSED_LENGTH(compressed_string)
Returns the length that the compressed string had before being compressed. Returns NULL if
compressed_string is NULL.
mysql> SELECT UNCOMPRESSED_LENGTH(COMPRESS(REPEAT('a',30)));
        -> 30
• VALIDATE_PASSWORD_STRENGTH(str)
Given an argument representing a plaintext password, this function returns an integer to indicate how
strong the password is, or NULL if the argument is NULL. The return value ranges from 0 (weak) to 100
(strong).
Password assessment by VALIDATE_PASSWORD_STRENGTH() is done by the validate_password
component. If that component is not installed, the function always returns 0. For information about
installing validate_password, see Section 8.4.3, “The Password Validation Component”. To examine
or configure the parameters that affect password testing, check or set the system variables implemented
by validate_password. See Section 8.4.3.2, “Password Validation Options and Variables”.
The password is subjected to increasingly strict tests and the return value reflects
which tests were satisfied, as shown in the following table. In addition, if the
validate_password.check_user_name system variable is enabled and the password
matches the user name, VALIDATE_PASSWORD_STRENGTH() returns 0 regardless of how other
validate_password system variables are set.
Password Test
Return Value
Length < 4
0
Length ≥ 4 and < validate_password.length
25
Satisfies policy 1 (LOW)
50
Satisfies policy 2 (MEDIUM)
75
Satisfies policy 3 (STRONG)
100

## 14.14 Locking Functions

This section describes functions used to manipulate user-level locks.
Table 14.19 Locking Functions
Name
Description
GET_LOCK()
Get a named lock
IS_FREE_LOCK()
Whether the named lock is free
IS_USED_LOCK()
Whether the named lock is in use; return connection
identifier if true
RELEASE_ALL_LOCKS()
Release all current named locks
RELEASE_LOCK()
Release the named lock
• GET_LOCK(str,timeout)

Tries to obtain a lock with a name given by the string str, using a timeout of timeout seconds. A
negative timeout value means infinite timeout. The lock is exclusive. While held by one session, other
sessions cannot obtain a lock of the same name.
Returns 1 if the lock was obtained successfully, 0 if the attempt timed out (for example, because another
client has previously locked the name), or NULL if an error occurred (such as running out of memory or
the thread was killed with mysqladmin kill).
A lock obtained with GET_LOCK() is released explicitly by executing RELEASE_LOCK() or implicitly
when your session terminates (either normally or abnormally). Locks obtained with GET_LOCK() are not
released when transactions commit or roll back.
GET_LOCK() is implemented using the metadata locking (MDL) subsystem. Multiple simultaneous locks
can be acquired and GET_LOCK() does not release any existing locks. For example, suppose that you
execute these statements:
SELECT GET_LOCK('lock1',10);
SELECT GET_LOCK('lock2',10);
SELECT RELEASE_LOCK('lock2');
SELECT RELEASE_LOCK('lock1');
The second GET_LOCK() acquires a second lock and both RELEASE_LOCK() calls return 1 (success).
It is even possible for a given session to acquire multiple locks for the same name. Other sessions
cannot acquire a lock with that name until the acquiring session releases all its locks for the name.
Uniquely named locks acquired with GET_LOCK() appear in the Performance Schema
metadata_locks table. The OBJECT_TYPE column says USER LEVEL LOCK and the OBJECT_NAME
column indicates the lock name. In the case that multiple locks are acquired for the same name, only the
first lock for the name registers a row in the metadata_locks table. Subsequent locks for the name
increment a counter in the lock but do not acquire additional metadata locks. The metadata_locks row
for the lock is deleted when the last lock instance on the name is released.
The capability of acquiring multiple locks means there is the possibility of deadlock among clients.
When this happens, the server chooses a caller and terminates its lock-acquisition request with an
ER_USER_LOCK_DEADLOCK error. This error does not cause transactions to roll back.
MySQL enforces a maximum length on lock names of 64 characters.
GET_LOCK() can be used to implement application locks or to simulate record locks. Names are locked
on a server-wide basis. If a name has been locked within one session, GET_LOCK() blocks any request
by another session for a lock with the same name. This enables clients that agree on a given lock name
to use the name to perform cooperative advisory locking. But be aware that it also enables a client that
is not among the set of cooperating clients to lock a name, either inadvertently or deliberately, and thus
prevent any of the cooperating clients from locking that name. One way to reduce the likelihood of this is

to use lock names that are database-specific or application-specific. For example, use lock names of the
form db_name.str or app_name.str.
If multiple clients are waiting for a lock, the order in which they acquire it is undefined. Applications
should not assume that clients acquire the lock in the same order that they issued the lock requests.
GET_LOCK() is unsafe for statement-based replication. A warning is logged if you use this function
when binlog_format is set to STATEMENT.
Since GET_LOCK() establishes a lock only on a single mysqld, it is not suitable for use with
NDB Cluster, which has no way of enforcing an SQL lock across multiple MySQL servers. See
Section 25.2.7.10, “Limitations Relating to Multiple NDB Cluster Nodes”, for more information.
Caution
With the capability of acquiring multiple named locks, it is possible for a single
statement to acquire a large number of locks. For example:
INSERT INTO ... SELECT GET_LOCK(t1.col_name) FROM t1;
These types of statements may have certain adverse effects. For example, if the
statement fails part way through and rolls back, locks acquired up to the point of
failure still exist. If the intent is for there to be a correspondence between rows
inserted and locks acquired, that intent is not satisfied. Also, if it is important that
locks are granted in a certain order, be aware that result set order may differ
depending on which execution plan the optimizer chooses. For these reasons, it
may be best to limit applications to a single lock-acquisition call per statement.
A different locking interface is available as either a plugin service or a set of loadable functions. This
interface provides lock namespaces and distinct read and write locks, unlike the interface provided by
GET_LOCK() and related functions. For details, see Section 7.6.9.1, “The Locking Service”.
• IS_FREE_LOCK(str)
Checks whether the lock named str is free to use (that is, not locked). Returns 1 if the lock is free (no
one is using the lock), 0 if the lock is in use, and NULL if an error occurs (such as an incorrect argument).
This function is unsafe for statement-based replication. A warning is logged if you use this function when
binlog_format is set to STATEMENT.
• IS_USED_LOCK(str)
Checks whether the lock named str is in use (that is, locked). If so, it returns the connection identifier of
the client session that holds the lock. Otherwise, it returns NULL.
This function is unsafe for statement-based replication. A warning is logged if you use this function when
binlog_format is set to STATEMENT.
• RELEASE_ALL_LOCKS()
Releases all named locks held by the current session and returns the number of locks released (0 if
there were none)
This function is unsafe for statement-based replication. A warning is logged if you use this function when
binlog_format is set to STATEMENT.
