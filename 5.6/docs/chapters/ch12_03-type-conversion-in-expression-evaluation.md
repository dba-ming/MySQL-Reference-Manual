# 12.3 Type Conversion in Expression Evaluation

> Chapter: Chapter 12 Functions and Operators | Source PDF pages: 1470–1472

Name
Description
Introduced
Deprecated
YEAR()
Return the year
YEARWEEK()
Return the year and
week
|
Bitwise OR
~
Bitwise inversion

## 12.2 Loadable Function Reference

The following table lists each function that is loadable at runtime and provides a short description of each
one. For a table listing built-in functions and operators, see Section 12.1, “Built-In Function and Operator
Reference”
For general information about loadable functions, see Section 5.6, “MySQL Server Loadable Functions”.
Table 12.2 Loadable Functions
Name
Description
Introduced
asymmetric_decrypt()
Decrypt ciphertext using private or
public key
5.6.21
asymmetric_derive()
Derive symmetric key from
asymmetric keys
5.6.21
asymmetric_encrypt()
Encrypt cleartext using private or
public key
5.6.21
asymmetric_sign()
Generate signature from digest
5.6.21
asymmetric_verify()
Verify that signature matches
digest
5.6.21
create_asymmetric_priv_key()
Create private key
5.6.21
create_asymmetric_pub_key()Create public key
5.6.21
create_dh_parameters()
Generate shared DH secret
5.6.21
create_digest()
Generate digest from string
5.6.21
mysql_firewall_flush_status()
Reset firewall status variables
normalize_statement()
Normalize SQL statement to
digest form
read_firewall_users()
Update firewall account profile
cache
read_firewall_whitelist()
Update firewall account profile
recorded-statement cache
set_firewall_mode()
Establish firewall account profile
operational mode

## 12.3 Type Conversion in Expression Evaluation

When an operator is used with operands of different types, type conversion occurs to make the operands
compatible. Some conversions occur implicitly. For example, MySQL automatically converts strings to
numbers as necessary, and vice versa.

mysql> SELECT 1+'1';
        -> 2
mysql> SELECT CONCAT(2,' test');
        -> '2 test'
It is also possible to convert a number to a string explicitly using the CAST() function. Conversion occurs
implicitly with the CONCAT() function because it expects string arguments.
mysql> SELECT 38.8, CAST(38.8 AS CHAR);
        -> 38.8, '38.8'
mysql> SELECT 38.8, CONCAT(38.8);
        -> 38.8, '38.8'
See later in this section for information about the character set of implicit number-to-string conversions,
and for modified rules that apply to CREATE TABLE ... SELECT statements.
The following rules describe how conversion occurs for comparison operations:
• If one or both arguments are NULL, the result of the comparison is NULL, except for the NULL-safe <=>
equality comparison operator. For NULL <=> NULL, the result is true. No conversion is needed.
• If both arguments in a comparison operation are strings, they are compared as strings.
• If both arguments are integers, they are compared as integers.
• Hexadecimal values are treated as binary strings if not compared to a number.
• If one of the arguments is a TIMESTAMP or DATETIME column and the other argument is a constant,
the constant is converted to a timestamp before the comparison is performed. This is done to be
more ODBC-friendly. This is not done for the arguments to IN(). To be safe, always use complete
datetime, date, or time strings when doing comparisons. For example, to achieve best results when
using BETWEEN with date or time values, use CAST() to explicitly convert the values to the desired data
type.
A single-row subquery from a table or tables is not considered a constant. For example, if a subquery
returns an integer to be compared to a DATETIME value, the comparison is done as two integers.
The integer is not converted to a temporal value. To compare the operands as DATETIME values, use
CAST() to explicitly convert the subquery value to DATETIME.
• If one of the arguments is a decimal value, comparison depends on the other argument. The arguments
are compared as decimal values if the other argument is a decimal or integer value, or as floating-point
values if the other argument is a floating-point value.
• In all other cases, the arguments are compared as floating-point (double-precision) numbers. For
example, a comparison of string and numeric operands takes place as a comparison of floating-point
numbers.
For information about conversion of values from one temporal type to another, see Section 11.2.8,
“Conversion Between Date and Time Types”.
The following examples illustrate conversion of strings to numbers for comparison operations:
mysql> SELECT 1 > '6x';
        -> 0
mysql> SELECT 7 > '6x';
        -> 1
mysql> SELECT 0 > 'x6';
        -> 0
mysql> SELECT 0 = 'x6';
        -> 1

For comparisons of a string column with a number, MySQL cannot use an index on the column to look up
the value quickly. If str_col is an indexed string column, the index cannot be used when performing the
lookup in the following statement:
SELECT * FROM tbl_name WHERE str_col=1;
The reason for this is that there are many different strings that may convert to the value 1, such as '1', '
1', or '1a'.
Comparisons between floating-point numbers and large values of INTEGER type are approximate because
the integer is converted to double-precision floating point before comparison, which is not capable of
representing all 64-bit integers exactly. For example, the integer value 253 + 1 is not representable as a
float, and is rounded to 253 or 253 + 2 before a float comparison, depending on the platform.
To illustrate, only the first of the following comparisons compares equal values, but both comparisons
return true (1):
mysql> SELECT '9223372036854775807' = 9223372036854775807;
        -> 1
mysql> SELECT '9223372036854775807' = 9223372036854775806;
        -> 1
When conversions from string to floating-point and from integer to floating-point occur, they do not
necessarily occur the same way. The integer may be converted to floating-point by the CPU, whereas the
string is converted digit by digit in an operation that involves floating-point multiplications. Also, results can
be affected by factors such as computer architecture or the compiler version or optimization level. One way
to avoid such problems is to use CAST() so that a value is not converted implicitly to a float-point number:
mysql> SELECT CAST('9223372036854775807' AS UNSIGNED) = 9223372036854775806;
        -> 0
For more information about floating-point comparisons, see Section B.3.4.8, “Problems with Floating-Point
Values”.
The server includes dtoa, a conversion library that provides the basis for improved conversion between
string or DECIMAL values and approximate-value (FLOAT/DOUBLE) numbers:
• Consistent conversion results across platforms, which eliminates, for example, Unix versus Windows
conversion differences.
• Accurate representation of values in cases where results previously did not provide sufficient precision,
such as for values close to IEEE limits.
• Conversion of numbers to string format with the best possible precision. The precision of dtoa is always
the same or better than that of the standard C library functions.
Because the conversions produced by this library differ in some cases from non-dtoa results, the potential
exists for incompatibilities in applications that rely on previous results. For example, applications that
depend on a specific exact result from previous conversions might need adjustment to accommodate
additional precision.
The dtoa library provides conversions with the following properties. D represents a value with a DECIMAL
or string representation, and F represents a floating-point number in native binary (IEEE) format.
• F -> D conversion is done with the best possible precision, returning D as the shortest string that yields F
when read back in and rounded to the nearest value in native binary format as specified by IEEE.
• D -> F conversion is done such that F is the nearest native binary number to the input decimal string D.
