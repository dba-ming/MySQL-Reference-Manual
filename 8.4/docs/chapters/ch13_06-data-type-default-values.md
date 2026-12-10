# 13.6 Data Type Default Values

> Chapter: Chapter 13 Data Types | Source PDF pages: 2246–2248

other type
CAST(other type AS JSON)
CAST(JSON AS other type)
NULL
Results in a NULL value of type
JSON.
Not applicable.
Geometry types
The geometry value is converted
into a JSON document by calling
ST_AsGeoJSON().
Illegal operation. Workaround:
Pass the result of
CAST(json_val AS CHAR) to
ST_GeomFromGeoJSON().
All other types
Results in a JSON document
consisting of a single scalar value.
Succeeds if the JSON document
consists of a single scalar value
of the target type and that scalar
value can be cast to the target
type. Otherwise, returns NULL and
produces a warning.
ORDER BY and GROUP BY for JSON values works according to these principles:
• Ordering of scalar JSON values uses the same rules as in the preceding discussion.
• For ascending sorts, SQL NULL orders before all JSON values, including the JSON null literal; for
descending sorts, SQL NULL orders after all JSON values, including the JSON null literal.
• Sort keys for JSON values are bound by the value of the max_sort_length system variable, so keys
that differ only after the first max_sort_length bytes compare as equal.
• Sorting of nonscalar values is not currently supported and a warning occurs.
For sorting, it can be beneficial to cast a JSON scalar to some other native MySQL type. For example, if a
column named jdoc contains JSON objects having a member consisting of an id key and a nonnegative
value, use this expression to sort by id values:
ORDER BY CAST(JSON_EXTRACT(jdoc, '$.id') AS UNSIGNED)
If there happens to be a generated column defined to use the same expression as in the ORDER BY,
the MySQL optimizer recognizes that and considers using the index for the query execution plan. See
Section 10.3.11, “Optimizer Use of Generated Column Indexes”.
Aggregation of JSON Values
For aggregation of JSON values, SQL NULL values are ignored as for other data types. Non-NULL values
are converted to a numeric type and aggregated, except for MIN(), MAX(), and GROUP_CONCAT().
The conversion to number should produce a meaningful result for JSON values that are numeric scalars,
although (depending on the values) truncation and loss of precision may occur. Conversion to number of
other JSON values may not produce a meaningful result.

## 13.6 Data Type Default Values

Data type specifications can have explicit or implicit default values.
A DEFAULT value clause in a data type specification explicitly indicates a default value for a column.
Examples:
CREATE TABLE t1 (
  i     INT DEFAULT -1,
  c     VARCHAR(10) DEFAULT '',

price DOUBLE(16,2) DEFAULT 0.00
);
SERIAL DEFAULT VALUE is a special case. In the definition of an integer column, it is an alias for NOT
NULL AUTO_INCREMENT UNIQUE.
Some aspects of explicit DEFAULT clause handling are version dependent, as described following.
• Explicit Default Handling
• Implicit Default Handling
Explicit Default Handling
The default value specified in a DEFAULT clause can be a literal constant or an expression. With one
exception, enclose expression default values within parentheses to distinguish them from literal constant
default values. Examples:
CREATE TABLE t1 (
  -- literal defaults
  i INT         DEFAULT 0,
  c VARCHAR(10) DEFAULT '',
  -- expression defaults
  f FLOAT       DEFAULT (RAND() * RAND()),
  b BINARY(16)  DEFAULT (UUID_TO_BIN(UUID())),
  d DATE        DEFAULT (CURRENT_DATE + INTERVAL 1 YEAR),
  p POINT       DEFAULT (Point(0,0)),
  j JSON        DEFAULT (JSON_ARRAY())
);
The exception is that, for TIMESTAMP and DATETIME columns, you can specify the CURRENT_TIMESTAMP
function as the default, without enclosing parentheses. See Section 13.2.5, “Automatic Initialization and
Updating for TIMESTAMP and DATETIME”.
The BLOB, TEXT, GEOMETRY, and JSON data types can be assigned a default value only if the value is
written as an expression, even if the expression value is a literal:
• This is permitted (literal default specified as expression):
CREATE TABLE t2 (b BLOB DEFAULT ('abc'));
• This produces an error (literal default not specified as expression):
CREATE TABLE t2 (b BLOB DEFAULT 'abc');
Expression default values must adhere to the following rules. An error occurs if an expression contains
disallowed constructs.
• Literals, built-in functions (both deterministic and nondeterministic), and operators are permitted.
Note
The NDBCLUSTER storage engine supports default literal values, but not default
expression values. See Section 25.2.7.1, “Noncompliance with SQL Syntax in
NDB Cluster”, for more information.
• Subqueries, parameters, variables, stored functions, and loadable functions are not permitted.
• An expression default value cannot depend on a column that has the AUTO_INCREMENT attribute.

• An expression default value for one column can refer to other table columns, with the exception that
references to generated columns or columns with expression default values must be to columns that
occur earlier in the table definition. That is, expression default values cannot contain forward references
to generated columns or columns with expression default values.
The ordering constraint also applies to the use of ALTER TABLE to reorder table columns. If the resulting
table would have an expression default value that contains a forward reference to a generated column or
column with an expression default value, the statement fails.
Note
If any component of an expression default value depends on the SQL mode,
different results may occur for different uses of the table unless the SQL mode is
the same during all uses.
For CREATE TABLE ... LIKE and CREATE TABLE ... SELECT, the destination table preserves
expression default values from the original table.
If an expression default value refers to a nondeterministic function, any statement that causes the
expression to be evaluated is unsafe for statement-based replication. This includes statements such
as INSERT and UPDATE. In this situation, if binary logging is disabled, the statement is executed as
normal. If binary logging is enabled and binlog_format is set to STATEMENT, the statement is logged
and executed but a warning message is written to the error log, because replicas might diverge. When
binlog_format is set to MIXED or ROW, the statement is executed as normal.
When inserting a new row, the default value for a column with an expression default can be inserted either
by omitting the column name or by specifying the column as DEFAULT (just as for columns with literal
defaults):
mysql> CREATE TABLE t4 (uid BINARY(16) DEFAULT (UUID_TO_BIN(UUID())));
mysql> INSERT INTO t4 () VALUES();
mysql> INSERT INTO t4 () VALUES(DEFAULT);
mysql> SELECT BIN_TO_UUID(uid) AS uid FROM t4;
+--------------------------------------+
| uid                                  |
+--------------------------------------+
| f1109174-94c9-11e8-971d-3bf1095aa633 |
| f110cf9a-94c9-11e8-971d-3bf1095aa633 |
+--------------------------------------+
However, the use of DEFAULT(col_name) to specify the default value for a named column is permitted
only for columns that have a literal default value, not for columns that have an expression default value.
Not all storage engines permit expression default values. For those that do not, an
ER_UNSUPPORTED_ACTION_ON_DEFAULT_VAL_GENERATED error occurs.
If a default value evaluates to a data type that differs from the declared column type, implicit coercion to
the declared type occurs according to the usual MySQL type-conversion rules. See Section 14.3, “Type
Conversion in Expression Evaluation”.
Implicit Default Handling
If a data type specification includes no explicit DEFAULT value, MySQL determines the default value as
follows:
If the column can take NULL as a value, the column is defined with an explicit DEFAULT NULL clause.
If the column cannot take NULL as a value, MySQL defines the column with no explicit DEFAULT clause.
