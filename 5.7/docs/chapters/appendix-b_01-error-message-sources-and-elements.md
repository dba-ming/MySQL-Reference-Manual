# B.1 Error Message Sources and Elements

> Chapter: Appendix B Error Messages and Common Problems | Source PDF pages: 4543–4544

Appendix B Error Messages and Common Problems
Table of Contents
B.1 Error Message Sources and Elements ..................................................................................... 4513
B.2 Error Information Interfaces ..................................................................................................... 4515
B.3 Problems and Common Errors ................................................................................................ 4517
B.3.1 How to Determine What Is Causing a Problem .............................................................. 4517
B.3.2 Common Errors When Using MySQL Programs ............................................................ 4518
B.3.3 Administration-Related Issues ....................................................................................... 4529
B.3.4 Query-Related Issues .................................................................................................. 4538
B.3.5 Optimizer-Related Issues ............................................................................................. 4545
B.3.6 Table Definition-Related Issues .................................................................................... 4545
B.3.7 Known Issues in MySQL .............................................................................................. 4547
This appendix describes the types of error information MySQL provides and how to obtain information
about them. The final section is for troubleshooting. It describes common problems and errors that may
occur and potential resolutions.
Additional Resources
Other error-related documentation includes:
• Information about configuring where and how the server writes the error log: Section 5.4.2, “The Error
Log”
• Information about the character set used for error messages: Section 10.6, “Error Message Character
Set”
• Information about the language used for error messages: Section 10.12, “Setting the Error Message
Language”
• Information about errors related to InnoDB: Section 14.22.4, “InnoDB Error Handling”
• Information about errors specific to NDB Cluster: NDB Cluster API Errors; see also NDB API Errors and
Error Handling, and MGM API Errors
• Descriptions of the error messages that the MySQL server and client programs generate: MySQL 5.7
Error Message Reference

## B.1 Error Message Sources and Elements

This section discusses how error messages originate within MySQL and the elements they contain.
• Error Message Sources
• Error Message Elements
Error Message Sources
Error messages can originate on the server side or the client side:
• On the server side, error messages may occur during the startup and shutdown processes, as a result of
issues that occur during SQL statement execution, and so forth.

• The MySQL server writes some error messages to its error log. These indicate issues of interest to
database administrators or that require DBA action.
• The server sends other error messages to client programs. These indicate issues pertaining only to
a particular client. The MySQL client library takes errors received from the server and makes them
available to the host client program.
• Client-side error messages are generated from within the MySQL client library, usually involving
problems communicating with the server.
Example server-side error messages written to the error log:
• This message produced during the startup process provides a status or progress indicator:
2018-09-26T14:46:06.326016Z 0 [Note] Skipping generation of SSL
certificates as options related to SSL are specified.
• This message indicates an issue that requires DBA action:
2018-10-02T03:20:39.410387Z 0 [ERROR] Plugin 'InnoDB'
registration as a STORAGE ENGINE failed.
Example server-side error message sent to client programs, as displayed by the mysql client:
mysql> SELECT * FROM no_such_table;
ERROR 1146 (42S02): Table 'test.no_such_table' doesn't exist
Example client-side error message originating from within the client library, as displayed by the mysql
client:
$> mysql -h no-such-host
ERROR 2005 (HY000): Unknown MySQL server host 'no-such-host' (0)
Whether an error originates from within the client library or is received from the server, a MySQL client
program may respond in varying ways. As just illustrated, the client may display the error message so the
user can take corrective measures. The client may instead internally attempt to resolve or retry a failed
operation, or take other action.
Error Message Elements
When an error occurs, error information includes several elements: an error code, SQLSTATE value, and
message string. These elements have the following characteristics:
• Error code: This value is numeric. It is MySQL-specific and is not portable to other database systems.
Each error number has a corresponding symbolic value. Examples:
• The symbol for server error number 1146 is ER_NO_SUCH_TABLE.
• The symbol for client error number 2005 is CR_UNKNOWN_HOST.
Error codes are stable across General Availability (GA) releases of a given MySQL series. Before a
series reaches GA status, new codes may still be under development and are subject to change.
• SQLSTATE value: This value is a five-character string (for example, '42S02'). SQLSTATE values are
taken from ANSI SQL and ODBC and are more standardized than the numeric error codes. The first two
characters of an SQLSTATE value indicate the error class:
• Class = '00' indicates success.
