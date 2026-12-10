# A.3 MySQL 8.4 FAQ: Server SQL Mode

> Chapter: Appendix A MySQL 8.4 Frequently Asked Questions | Source PDF pages: 5470–5470

continues to run, but those tables cannot be modified while being backed up. See Section 32.1,
“MySQL Enterprise Backup Overview”.
A.2.6. What are the unique benefits of the ARCHIVE storage engine?
The ARCHIVE storage engine stores large amounts of data without indexes; it has a small footprint,
and performs selects using table scans. See Section 18.5, “The ARCHIVE Storage Engine”, for
details.

## A.3 MySQL 8.4 FAQ: Server SQL Mode

A.3.1 What are server SQL modes? .............................................................................................. 5438
A.3.2 How many server SQL modes are there? ............................................................................. 5438
A.3.3 How do you determine the server SQL mode? ...................................................................... 5438
A.3.4 Is the mode dependent on the database or connection? ........................................................ 5438
A.3.5 Can the rules for strict mode be extended? .......................................................................... 5438
A.3.6 Does strict mode impact performance? ................................................................................. 5438
A.3.7 What is the default server SQL mode when MySQL 8.4 is installed? ...................................... 5438
A.3.1. What are server SQL modes?
Server SQL modes define what SQL syntax MySQL should support and what kind of data validation
checks it should perform. This makes it easier to use MySQL in different environments and to use
MySQL together with other database servers. The MySQL Server apply these modes individually to
different clients. For more information, see Section 7.1.11, “Server SQL Modes”.
A.3.2. How many server SQL modes are there?
Each mode can be independently switched on and off. See Section 7.1.11, “Server SQL Modes”, for
a complete list of available modes.
A.3.3. How do you determine the server SQL mode?
You can set the default SQL mode (for mysqld startup) with the --sql-mode option. Using the
statement SET [GLOBAL|SESSION] sql_mode='modes', you can change the settings from
within a connection, either locally to the connection, or to take effect globally. You can retrieve the
current mode by issuing a SELECT @@sql_mode statement.
A.3.4. Is the mode dependent on the database or connection?
A mode is not linked to a particular database. Modes can be set locally to the session (connection),
or globally for the server. you can change these settings using SET [GLOBAL|SESSION]
sql_mode='modes'.
A.3.5. Can the rules for strict mode be extended?
When we refer to strict mode, we mean a mode where at least one of the modes TRADITIONAL,
STRICT_TRANS_TABLES, or STRICT_ALL_TABLES is enabled. Options can be combined, so you
can add restrictions to a mode. See Section 7.1.11, “Server SQL Modes”, for more information.
A.3.6. Does strict mode impact performance?
The intensive validation of input data that some settings requires more time than if the validation
is not done. While the performance impact is not that great, if you do not require such validation
(perhaps your application already handles all of this), then MySQL gives you the option of leaving
strict mode disabled. However, if you do require it, strict mode can provide such validation.
A.3.7. What is the default server SQL mode when MySQL 8.4 is installed?
