# A.12 MySQL 8.4 FAQ: Connectors & APIs

> Chapter: Appendix A MySQL 8.4 Frequently Asked Questions | Source PDF pages: 5505–5505

The Japanese translation of the MySQL 5.6 manual can be downloaded from https://dev.mysql.com/
doc/.
A.11.19.Where can I get help with CJK and related issues in MySQL?
The following resources are available:
• A listing of MySQL user groups can be found at https://wikis.oracle.com/display/mysql/List+of
+MySQL+User+Groups.
• View feature requests relating to character set issues at http://tinyurl.com/y6xcuf.
• Visit the MySQL Character Sets, Collation, Unicode Forum. http://forums.mysql.com/ also
provides foreign-language forums.

## A.12 MySQL 8.4 FAQ: Connectors & APIs

For common questions, issues, and answers relating to the MySQL Connectors and other APIs, see the
following areas of the Manual:
• Using C API Features
• Connector/ODBC Notes and Tips
• Connector/NET Programming
• MySQL Connector/J Developer Guide

## A.13 MySQL 8.4 FAQ: C API, libmysql

Frequently asked questions about MySQL C API and libmysql.
A.13.1 What is “MySQL Native C API”? What are typical benefits and use cases? ........................... 5473
A.13.2 Which version of libmysql should I use? ............................................................................. 5473
A.13.3 What if I want to use the “NoSQL” X DevAPI? .................................................................... 5473
A.13.4 How to I download libmysql? .............................................................................................. 5473
A.13.5 Where is the documentation? ............................................................................................. 5474
A.13.6 How do I report bugs? ....................................................................................................... 5474
A.13.7 Is it possible to compile the library myself? ......................................................................... 5474
A.13.1.What is “MySQL Native C API”? What are typical benefits and use cases?
libmysql is a C-based API that you can use in C applications to connect with the MySQL database
server. It is also itself used as the foundation for drivers for standard database APIs like ODBC,
Perl's DBI, and Python's DB API.
A.13.2.Which version of libmysql should I use?
For MySQL 8.4 we recommend libmysql 8.4.
A.13.3.What if I want to use the “NoSQL” X DevAPI?
For C-language and X DevApi Document Store for MySQL, we recommend MySQL Connector/C++.
Connector/C++ has compatible C headers. (This is not applicable to MySQL 5.7 or before.)
A.13.4.How to I download libmysql?
• Linux: The Client Utilities Package is available from the MySQL Community Server download
page.
