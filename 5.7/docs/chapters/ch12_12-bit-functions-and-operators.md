# 12.12 Bit Functions and Operators

> Chapter: Chapter 12 Functions and Operators | Source PDF pages: 2027–2029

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

## 12.12 Bit Functions and Operators

Table 12.17 Bit Functions and Operators
Name
Description
&
Bitwise AND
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
Shifts a longlong (BIGINT) number to the right.
The result is an unsigned 64-bit integer. The value is truncated to 64 bits. In particular, if the shift count is
greater or equal to the width of an unsigned 64-bit number, the result is zero.
mysql> SELECT 4 >> 2;
        -> 1
• ~
Invert all bits.
The result is an unsigned 64-bit integer.
mysql> SELECT 5 & ~1;
        -> 4
• BIT_COUNT(N)
Returns the number of bits that are set in the argument N as an unsigned 64-bit integer, or NULL if the
argument is NULL.
mysql> SELECT BIT_COUNT(29), BIT_COUNT(b'101010');
        -> 4, 3
Bit functions and operators comprise BIT_COUNT(), BIT_AND(), BIT_OR(), BIT_XOR(), &, |, ^, ~,
<<, and >>. (The BIT_AND(), BIT_OR(), and BIT_XOR() functions are aggregate functions described
at Section 12.19.1, “Aggregate Function Descriptions”.) Currently, bit functions and operators require

BIGINT (64-bit integer) arguments and return BIGINT values, so they have a maximum range of 64 bits.
Arguments of other types are converted to BIGINT and truncation might occur.
An extension for MySQL 8.0 changes this cast-to-BIGINT behavior: Bit functions and operators permit
binary string type arguments (BINARY, VARBINARY, and the BLOB types), enabling them to take
arguments and produce return values larger than 64 bits. Consequently, bit operations on binary
arguments in MySQL 5.7 might produce different results in MySQL 8.0. To provide advance notice about
this potential change in behavior, the server produces warnings as of MySQL 5.7.11 for bit operations for
which binary arguments are not converted to integer in MySQL 8.0. These warnings afford an opportunity
to rewrite affected statements. To produce MySQL 5.7 behavior explicitly in a way that does not change
after an upgrade to 8.0, cast bit-operation binary arguments to convert them to integer.
The five problematic expression types to watch out for are:
nonliteral_binary { & | ^ } binary
binary  { & | ^ } nonliteral_binary
nonliteral_binary { << >> } anything
~ nonliteral_binary
AGGR_BIT_FUNC(nonliteral_binary)
Those expressions return BIGINT in MySQL 5.7, binary string in 8.0.
Explanation of notation:
• { op1 op2 ... }: List of operators that apply to the given expression type.
• binary: Any kind of binary string argument, including a hexadecimal literal, bit literal, or NULL literal.
• nonliteral_binary: An argument that is a binary string value other than a hexadecimal literal, bit
literal, or NULL literal.
• AGGR_BIT_FUNC: An aggregate function that takes bit-value arguments: BIT_AND(), BIT_OR(),
BIT_XOR().
The server produces a single warning for each problematic expression in a statement, not a warning for
each row processed. Suppose that a statement containing two problematic expressions selects three
rows from a table. The number of warnings per statement execution is two, not six. The following example
illustrates this.
mysql> CREATE TABLE t(vbin1 VARBINARY(32), vbin2 VARBINARY(32));
Query OK, 0 rows affected (0.03 sec)
mysql> INSERT INTO t VALUES (3,1), (3,2), (3,3);
Query OK, 3 rows affected (0.01 sec)
Records: 3  Duplicates: 0  Warnings: 0
mysql> SELECT HEX(vbin1 & vbin2) AS op1,
    -> HEX(vbin1 | vbin2) AS op2
    -> FROM t;
+------+------+
| op1  | op2  |
+------+------+
| 1    | 3    |
| 2    | 3    |
| 3    | 3    |
+------+------+
3 rows in set, 2 warnings (0.00 sec)
mysql> SHOW WARNINGS\G
*************************** 1. row ***************************
  Level: Warning
