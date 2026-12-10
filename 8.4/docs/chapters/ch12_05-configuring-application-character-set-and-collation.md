# 12.5 Configuring Application Character Set and Collation

> Chapter: Chapter 12 Character Sets, Collations, Unicode | Source PDF pages: 2113–2113

mysql> SET NAMES 'utf8mb4' COLLATE 'bogus';
ERROR 1273 (HY000): Unknown collation: 'bogus'
Tip
A client that wants to verify whether its requested character set was honored by the
server can execute the following statement after connecting and checking that the
result is the expected character set:
SELECT @@character_set_client;

## 12.5 Configuring Application Character Set and Collation

For applications that store data using the default MySQL character set and collation (utf8mb4,
utf8mb4_0900_ai_ci), no special configuration should be needed. If applications require data storage
using a different character set or collation, you can configure character set information several ways:
• Specify character settings per database. For example, applications that use one database might use the
default of utf8mb4, whereas applications that use another database might use sjis.
• Specify character settings at server startup. This causes the server to use the given settings for all
applications that do not make other arrangements.
• Specify character settings at configuration time, if you build MySQL from source. This causes the server
to use the given settings as the defaults for all applications, without having to specify them at server
startup.
When different applications require different character settings, the per-database technique provides a
good deal of flexibility. If most or all applications use the same character set, specifying character settings
at server startup or configuration time may be most convenient.
For the per-database or server-startup techniques, the settings control the character set for data storage.
Applications must also tell the server which character set to use for client/server communications, as
described in the following instructions.
The examples shown here assume use of the latin1 character set and latin1_swedish_ci collation
in particular contexts as an alternative to the defaults of utf8mb4 and utf8mb4_0900_ai_ci.
• Specify character settings per database.
 To create a database such that its tables use a given
default character set and collation for data storage, use a CREATE DATABASE statement like this:
CREATE DATABASE mydb
  CHARACTER SET latin1
  COLLATE latin1_swedish_ci;
Tables created in the database use latin1 and latin1_swedish_ci by default for any character
columns.
Applications that use the database should also configure their connection to the server each time they
connect. This can be done by executing a SET NAMES 'latin1' statement after connecting. The
statement can be used regardless of connection method (the mysql client, PHP scripts, and so forth).
In some cases, it may be possible to configure the connection to use the desired character set some
other way. For example, to connect using mysql, you can specify the --default-character-
set=latin1 command-line option to achieve the same effect as SET NAMES 'latin1'.
For more information about configuring client connections, see Section 12.4, “Connection Character Sets
and Collations”.
