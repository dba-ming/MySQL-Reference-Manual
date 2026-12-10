# 12.15 Locking Functions

> Chapter: Chapter 12 Functions and Operators | Source PDF pages: 1599–1599

the parameters that affect password testing, check or set the system variables implemented by
validate_password. See Section 6.4.3.2, “Password Validation Plugin Options and Variables”.
The password is subjected to increasingly strict tests and the return value reflects which tests were
satisfied, as shown in the following table.
Password Test
Return Value
Length < 4
0
Length ≥ 4 and < validate_password_length
25
Satisfies policy 1 (LOW)
50
Satisfies policy 2 (MEDIUM)
75
Satisfies policy 3 (STRONG)
100

## 12.15 Locking Functions

This section describes functions used to manipulate user-level locks.
Table 12.19 Locking Functions
Name
Description
GET_LOCK()
Get a named lock
IS_FREE_LOCK()
Whether the named lock is free
IS_USED_LOCK()
Whether the named lock is in use; return connection
identifier if true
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
Important
The behavior of GET_LOCK() changes in MySQL 5.7. In consideration of
future upgrades, limit the str value to 64 characters or less and do not rely on
subsequent calls to GET_LOCK() releasing previous locks.
GET_LOCK() can be used to implement application locks or to simulate record locks. Names are locked
on a server-wide basis. If a name has been locked within one session, GET_LOCK() blocks any request
by another session for a lock with the same name. This enables clients that agree on a given lock name
to use the name to perform cooperative advisory locking. But be aware that it also enables a client that
is not among the set of cooperating clients to lock a name, either inadvertently or deliberately, and thus
