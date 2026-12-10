# B.2 Error Information Interfaces

> Chapter: Appendix B Error Messages and Common Problems | Source PDF pages: 3581–3581

• Class = '00' indicates success.
• Class = '01' indicates a warning.
• Class = '02' indicates “not found.” This is relevant within the context of cursors and is used to
control what happens when a cursor reaches the end of a data set. This condition also occurs for
SELECT ... INTO var_list statements that retrieve no rows.
• Class > '02' indicates an exception.
For server-side errors, not all MySQL error numbers have corresponding SQLSTATE values. In these
cases, 'HY000' (general error) is used.
For client-side errors, the SQLSTATE value is always 'HY000' (general error), so it is not meaningful
for distinguishing one client error from another.
• Message string: This string provides a textual description of the error.

## B.2 Error Information Interfaces

Error messages can originate on the server side or the client side, and each error message includes an
error code, SQLSTATE value, and message string, as described in Section B.1, “Error Message Sources
and Elements”. For lists of server-side, client-side, and global (shared between server and clients) errors,
see MySQL 5.6 Error Message Reference.
For error checking from within programs, use error code numbers or symbols, not error message strings.
Message strings do not change often, but it is possible. Also, if the database administrator changes the
language setting, that affects the language of message strings; see Section 10.12, “Setting the Error
Message Language”.
Error information in MySQL is available in the server error log, at the SQL level, from within client
programs, and at the command line.
• Error Log
• SQL Error Message Interface
• Client Error Message Interface
• Command-Line Error Message Interface
Error Log
On the server side, some messages are intended for the error log. For information about configuring where
and how the server writes the log, see Section 5.4.2, “The Error Log”.
Other server error messages are intended to be sent to client programs and are available as described in
Client Error Message Interface.
SQL Error Message Interface
At the SQL level, there are several sources of error information in MySQL:
• SQL statement warning and error information is available through the SHOW WARNINGS and SHOW
ERRORS statements. The warning_count system variable indicates the number of errors, warnings,
