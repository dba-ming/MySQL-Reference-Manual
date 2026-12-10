# 12.13 Bit Functions and Operators

> Chapter: Chapter 12 Functions and Operators | Source PDF pages: 1587–1588

• Test numeric data for out of range values; truncate, round, or reject values that are out of range. Test
strings for illegal characters and either strip them out or reject input containing them.
• Do not output explicit error messages that might provide an unauthorized user with clues that could be
used to compromise the system; log these to a file or database table instead.
Just as SQL injection attacks can be used to obtain information about database schemas, so can XPath
injection be used to traverse XML files to uncover their structure, as discussed in Amit Klein's paper Blind
XPath Injection (PDF file, 46KB).
It is also important to check the output being sent back to the client. Consider what can happen when we
use the MySQL ExtractValue() function:
mysql> SELECT ExtractValue(
    ->     LOAD_FILE('users.xml'),
    ->     '//user[login/text()="" or 1=1 and password/text()="" or 1=1]/attribute::id'
    -> ) AS id;
+-------------------------------+
| id                            |
+-------------------------------+
| 00327 13579 02403 42354 28570 |
+-------------------------------+
1 row in set (0.01 sec)
Because ExtractValue() returns multiple matches as a single space-delimited string, this injection
attack provides every valid ID contained within users.xml to the user as a single row of output. As an
extra safeguard, you should also test output before returning it to the user. Here is a simple example:
mysql> SELECT @id = ExtractValue(
    ->     LOAD_FILE('users.xml'),
    ->     '//user[login/text()="" or 1=1 and password/text()="" or 1=1]/attribute::id'
    -> );
Query OK, 0 rows affected (0.00 sec)
mysql> SELECT IF(
    ->     INSTR(@id, ' ') = 0,
    ->     @id,
    ->     'Unable to retrieve user ID')
    -> AS singleID;
+----------------------------+
| singleID                   |
+----------------------------+
| Unable to retrieve user ID |
+----------------------------+
1 row in set (0.00 sec)
In general, the guidelines for returning data to users securely are the same as for accepting user input.
These can be summed up as:
• Always test outgoing data for type and permissible values.
• Never permit unauthorized users to view error messages that might provide information about the
application that could be used to exploit it.

## 12.13 Bit Functions and Operators

Table 12.17 Bit Functions and Operators
Name
Description
&
Bitwise AND

Name
Description
>>
Right shift
<<
Left shift
^
Bitwise XOR
BIT_COUNT()
Return the number of bits that are set
|
Bitwise OR
~
Bitwise inversion
Bit functions and operators comprise BIT_COUNT(), BIT_AND(), BIT_OR(), BIT_XOR(), &, |, ^, ~, <<,
and >>. (BIT_AND(), BIT_OR(), and BIT_XOR() are aggregate functions described at Section 12.19.1,
“Aggregate Function Descriptions”.) Bit functions and operators require BIGINT (64-bit integer) arguments
and return BIGINT values, so they have a maximum range of 64 bits. Arguments of other types (such as
the BINARY and VARBINARY binary string types) are converted to BIGINT and truncation might occur.
The following list describes available bit functions and operators:
• |
Bitwise OR.
The result is an unsigned 64-bit integer.
mysql> SELECT 29 | 15;
        -> 31
• &
Bitwise AND.
The result is an unsigned 64-bit integer.
mysql> SELECT 29 & 15;
        -> 13
• ^
Bitwise XOR.
The result is an unsigned 64-bit integer.
mysql> SELECT 1 ^ 1;
        -> 0
mysql> SELECT 1 ^ 0;
        -> 1
mysql> SELECT 11 ^ 3;
        -> 8
• <<
Shifts a longlong (BIGINT) number to the left.
The result is an unsigned 64-bit integer. The value is truncated to 64 bits. In particular, if the shift count is
greater or equal to the width of an unsigned 64-bit number, the result is zero.
mysql> SELECT 1 << 2;
        -> 4
• >>
