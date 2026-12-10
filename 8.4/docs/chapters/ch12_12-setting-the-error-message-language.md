# 12.12 Setting the Error Message Language

> Chapter: Chapter 12 Character Sets, Collations, Unicode | Source PDF pages: 2152–2152

CONVERT(expr USING BINARY)
If a value is a character string literal, the _binary introducer may be used to designate it as a binary
string. For example:
_binary 'a'
The _binary introducer is permitted for hexadecimal literals and bit-value literals as well, but
unnecessary; such literals are binary strings by default.
For more information about introducers, see Section 12.3.8, “Character Set Introducers”.
Note
Within the mysql client, binary strings display using hexadecimal notation,
depending on the value of the --binary-as-hex. For more information about that
option, see Section 6.5.1, “mysql — The MySQL Command-Line Client”.

## 12.11 Restrictions on Character Sets

• Identifiers are stored in mysql database tables (user, db, and so forth) using utf8mb3, but identifiers
can contain only characters in the Basic Multilingual Plane (BMP). Supplementary characters are not
permitted in identifiers.
• The ucs2, utf16, utf16le, and utf32 character sets have the following restrictions:
• None of them can be used as the client character set. See Impermissible Client Character Sets.
• It is currently not possible to use LOAD DATA to load data files that use these character sets.
• FULLTEXT indexes cannot be created on a column that uses any of these character sets. However,
you can perform IN BOOLEAN MODE searches on the column without an index.
• The REGEXP and RLIKE operators work in byte-wise fashion, so they are not multibyte safe and
may produce unexpected results with multibyte character sets. In addition, these operators compare
characters by their byte values and accented characters may not compare as equal even if a given
collation treats them as equal.

## 12.12 Setting the Error Message Language

By default, mysqld produces error messages in English, but they can be displayed instead in any of
several other languages: Czech, Danish, Dutch, Estonian, French, German, Greek, Hungarian, Italian,
Japanese, Korean, Norwegian, Norwegian-ny, Polish, Portuguese, Romanian, Russian, Slovak, Spanish,
or Swedish. This applies to messages the server writes to the error log and sends to clients.
To select the language in which the server writes error messages, follow the instructions in this section.
For information about changing the character set for error messages (rather than the language), see
Section 12.6, “Error Message Character Set”. For general information about configuring error logging, see
Section 7.4.2, “The Error Log”.
The server searches for the error message file using these rules:
• It looks for the file in a directory constructed from two system variable values, lc_messages_dir and
lc_messages, with the latter converted to a language name. Suppose that you start the server using
this command:
mysqld --lc_messages_dir=/usr/share/mysql --lc_messages=fr_FR
