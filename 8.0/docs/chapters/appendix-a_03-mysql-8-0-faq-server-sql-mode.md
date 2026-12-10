# A.3 MySQL 8.0 FAQ: Server SQL Mode

> Chapter: Appendix A MySQL 8.0 Frequently Asked Questions | Source PDF pages: 5778–5778

Yes. The disabled_storage_engines configuration option defines which storage engines
cannot be used to create tables or tablespaces. By default, disabled_storage_engines is
empty (no engines disabled), but it can be set to a comma-separated list of one or more engines.
A.2.5. Is there an advantage to using the InnoDB storage engine exclusively, as opposed to a combination
of InnoDB and non-InnoDB storage engines?
Yes. Using InnoDB tables exclusively can simplify backup and recovery operations. MySQL
Enterprise Backup does a hot backup of all tables that use the InnoDB storage engine. For tables
using MyISAM or other non-InnoDB storage engines, it does a “warm” backup, where the database
continues to run, but those tables cannot be modified while being backed up. See Section 32.1,
“MySQL Enterprise Backup Overview”.
A.2.6. What are the unique benefits of the ARCHIVE storage engine?
The ARCHIVE storage engine stores large amounts of data without indexes; it has a small footprint,
and performs selects using table scans. See Section 18.5, “The ARCHIVE Storage Engine”, for
details.

## A.3 MySQL 8.0 FAQ: Server SQL Mode

A.3.1 What are server SQL modes? .............................................................................................. 5746
A.3.2 How many server SQL modes are there? ............................................................................. 5746
A.3.3 How do you determine the server SQL mode? ...................................................................... 5746
A.3.4 Is the mode dependent on the database or connection? ........................................................ 5746
A.3.5 Can the rules for strict mode be extended? .......................................................................... 5746
A.3.6 Does strict mode impact performance? ................................................................................. 5747
A.3.7 What is the default server SQL mode when MySQL 8.0 is installed? ...................................... 5747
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
