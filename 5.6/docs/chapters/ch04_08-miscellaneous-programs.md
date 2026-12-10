# 4.8 Miscellaneous Programs

> Chapter: Chapter 4 MySQL Programs | Source PDF pages: 531–532

• --show, -s
As of MySQL 5.6.25, my_print_defaults masks passwords by default. Use this option to display
passwords in cleartext.
• --verbose, -v
Verbose mode. Print more information about what the program does.
• --version, -V
Display version information and exit.

### 4.7.4 resolve_stack_dump — Resolve Numeric Stack Trace Dump to Symbols

resolve_stack_dump resolves a numeric stack dump to symbols.
Invoke resolve_stack_dump like this:
resolve_stack_dump [options] symbols_file [numeric_dump_file]
The symbols file should include the output from the nm --numeric-sort mysqld command. The
numeric dump file should contain a numeric stack track from mysqld. If no numeric dump file is named on
the command line, the stack trace is read from the standard input.
resolve_stack_dump supports the following options.
• --help, -h
Display a help message and exit.
• --numeric-dump-file=file_name, -n file_name
Read the stack trace from the given file.
• --symbols-file=file_name, -s file_name
Use the given symbols file.
• --version, -V
Display version information and exit.
For more information, see Section 5.8.1.5, “Using a Stack Trace”.

## 4.8 Miscellaneous Programs

### 4.8.1 perror — Display MySQL Error Message Information

For most system errors, MySQL displays, in addition to an internal text message, the system error code in
one of the following styles:
message ... (errno: #)
message ... (Errcode: #)
You can find out what the error code means by examining the documentation for your system or by using
the perror utility.
perror prints a description for a system error code or for a storage engine (table handler) error code.

Invoke perror like this:
perror [options] errorcode ...
Examples:
$> perror 1231
MySQL error code 1231 (ER_WRONG_VALUE_FOR_VAR): Variable '%-.64s' can't
be set to the value of '%-.200s'
$> perror 13 64
OS error code  13:  Permission denied
OS error code  64:  Machine is not on the network
To obtain the error message for an NDB Cluster error code, invoke perror with the --ndb option:
perror --ndb errorcode
The meaning of system error messages may be dependent on your operating system. A given error code
may mean different things on different operating systems.
perror supports the following options.
• --help, --info, -I, -?
Display a help message and exit.
• --ndb
Print the error message for an NDB Cluster error code.
• --silent, -s
Silent mode. Print only the error message.
• --verbose, -v
Verbose mode. Print error code and message. This is the default behavior.
• --version, -V
Display version information and exit.

### 4.8.2 replace — A String-Replacement Utility

The replace utility program changes strings in place in files or on the standard input.
Invoke replace in one of the following ways:
replace from to [from to] ... -- file_name [file_name] ...
replace from to [from to] ... < file_name
from represents a string to look for and to represents its replacement. There can be one or more pairs of
strings.
Use the -- option to indicate where the string-replacement list ends and the file names begin. In this case,
any file named on the command line is modified in place, so you may want to make a copy of the original
before converting it. replace prints a message indicating which of the input files it actually modifies.
If the -- option is not given, replace reads the standard input and writes to the standard output.
