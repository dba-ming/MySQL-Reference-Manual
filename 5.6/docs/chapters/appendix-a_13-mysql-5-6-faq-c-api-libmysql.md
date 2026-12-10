# A.13 MySQL 5.6 FAQ: C API, libmysql

> Chapter: Appendix A MySQL 5.6 Frequently Asked Questions | Source PDF pages: 3570–3570

• Connector/ODBC Notes and Tips
• Connector/NET Programming
• MySQL Connector/J 8.0 Developer Guide

## A.13 MySQL 5.6 FAQ: C API, libmysql

Frequently asked questions about MySQL C API and libmysql.
A.13.1 What is “MySQL Native C API”? What are typical benefits and use cases? ........................... 3542
A.13.2 Which version of libmysql should I use? ............................................................................. 3542
A.13.3 What if I want to use the “NoSQL” X DevAPI? .................................................................... 3542
A.13.4 How to I download libmysql? .............................................................................................. 3542
A.13.5 Where is the documentation? ............................................................................................. 3542
A.13.6 How do I report bugs? ....................................................................................................... 3542
A.13.7 Is it possible to compile the library myself? ......................................................................... 3542
A.13.1.What is “MySQL Native C API”? What are typical benefits and use cases?
libmysql is a C-based API that you can use in C applications to connect with the MySQL database
server. It is also itself used as the foundation for drivers for standard database APIs like ODBC,
Perl's DBI, and Python's DB API.
A.13.2.Which version of libmysql should I use?
For MySQL 8.0, 5.7, 5.6, and 5.5, we recommend libmysql 8.0.
A.13.3.What if I want to use the “NoSQL” X DevAPI?
For C-language and X DevApi Document Store for MySQL 8.0, we recommend MySQL Connector/
C++. Connector/C++ 8.0 has compatible C headers. (This is not applicable to MySQL 5.7 or before.)
A.13.4.How to I download libmysql?
• Linux: The Client Utilities Package is available from the MySQL Community Server download
page.
• Repos: The Client Utilities Package is available from the Yum, APT, SuSE repositories.
• Windows: The Client Utilities Package is available from Windows Installer.
A.13.5.Where is the documentation?
See MySQL 5.6 C API Developer Guide.
A.13.6.How do I report bugs?
Please report any bugs or inconsistencies you observe to our Bugs Database. Select the C API
Client as shown.
A.13.7.Is it possible to compile the library myself?
Compiling MySQL Server also compiles libmysqlclient; there is not a way to only compile
libmysqlclient. For related information, see MySQL C API Implementations.

## A.14 MySQL 5.6 FAQ: Replication
