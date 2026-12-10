# A.17 MySQL 5.7 FAQ: InnoDB Data-at-Rest Encryption

> Chapter: Appendix A MySQL 5.7 Frequently Asked Questions | Source PDF pages: 4539–4541

Relevant data points include:
• size: The number of pages used within the change buffer. Change buffer size is equal to seg
size - (1 + free list len). The 1 + value represents the change buffer header page.
• seg size: The size of the change buffer, in pages.
For information about monitoring change buffer status, see Section 14.5.2, “Change Buffer”.
A.16.6.When does change buffer merging occur?
• When a page is read into the buffer pool, buffered changes are merged upon completion of the
read, before the page is made available.
• Change buffer merging is performed as a background task. The innodb_io_capacity
parameter sets an upper limit on the I/O activity performed by InnoDB background tasks such as
merging data from the change buffer.
• A change buffer merge is performed during crash recovery. Changes are applied from the change
buffer (in the system tablespace) to leaf pages of secondary indexes as index pages are read into
the buffer pool.
• The change buffer is fully durable and can survive a system crash. Upon restart, change buffer
merge operations resume as part of normal operations.
• A full merge of the change buffer can be forced as part of a slow server shutdown using --
innodb-fast-shutdown=0.
A.16.7.When is the change buffer flushed?
Updated pages are flushed by the same flushing mechanism that flushes the other pages that
occupy the buffer pool.
A.16.8.When should the change buffer be used?
The change buffer is a feature designed to reduce random I/O to secondary indexes as indexes
grow larger and no longer fit in the InnoDB buffer pool. Generally, the change buffer should be used
when the entire data set does not fit into the buffer pool, when there is substantial DML activity that
modifies secondary index pages, or when there are lots of secondary indexes that are regularly
changed by DML activity.
A.16.9.When should the change buffer not be used?
You might consider disabling the change buffer if the entire data set fits within the InnoDB buffer
pool, if you have relatively few secondary indexes, or if you are using solid-state storage, where
random reads are about as fast as sequential reads. Before making configuration changes, it is
recommended that you run tests using a representative workload to determine if disabling the
change buffer provides any benefit.
A.16.10.Where can I find additional information about the change buffer?
See Section 14.5.2, “Change Buffer”.

## A.17 MySQL 5.7 FAQ: InnoDB Data-at-Rest Encryption

A.17.1 Is data decrypted for users who are authorized to see it? .................................................... 4510

A.17.2 What is the overhead associated with InnoDB data-at-rest encryption? ................................ 4510
A.17.3 What are the encryption algorithms used with InnoDB data-at-rest encryption? ..................... 4510
A.17.4 Is it possible to use 3rd party encryption algorithms in place of the one provided by the
InnoDB data-at-rest encryption feature? .............................................................................. 4510
A.17.5 Can indexed columns be encrypted? .................................................................................. 4510
A.17.6 What data types and data lengths does InnoDB data-at-rest encryption support? .................. 4510
A.17.7 Does data remain encrypted on the network? ..................................................................... 4510
A.17.8 Does database memory contain cleartext or encrypted data? ............................................... 4511
A.17.9 How do I know which data to encrypt? ............................................................................... 4511
A.17.10 How is InnoDB data-at-rest encryption different from encryption functions MySQL already
provides? ............................................................................................................................ 4511
A.17.11 Does the transportable tablespaces feature work with InnoDB data-at-rest encryption? ........ 4511
A.17.12 Does compression work with InnoDB data-at-rest encryption? ........................................... 4511
A.17.13 Can I use mysqldump with encrypted tables? ................................................................... 4511
A.17.14 How do I change (rotate, re-key) the master encryption key? ............................................. 4511
A.17.15 How do I migrate data from a cleartext InnoDB tablespace to an encrypted InnoDB
tablespace? ........................................................................................................................ 4511
A.17.16 Can the InnoDB data-at-rest feature store the master encryption key in an external device
using the PKSC11 interface? .............................................................................................. 4512
A.17.1.Is data decrypted for users who are authorized to see it?
Yes. InnoDB data-at-rest encryption is designed to transparently apply encryption within the
database without impacting existing applications. Returning data in encrypted format would break
most existing applications. InnoDB data-at-rest encryption provides the benefit of encryption without
the overhead associated with traditional database encryption solutions, which would typically require
expensive and substantial changes to applications, database triggers, and views.
A.17.2.What is the overhead associated with InnoDB data-at-rest encryption?
There is no additional storage overhead. According to internal benchmarks, performance overhead
amounts to a single digit percentage difference.
A.17.3.What are the encryption algorithms used with InnoDB data-at-rest encryption?
InnoDB data-at-rest encryption supports the Advanced Encryption Standard (AES256) block-based
encryption algorithm. It uses Electronic Codebook (ECB) block encryption mode for tablespace key
encryption and Cipher Block Chaining (CBC) block encryption mode for data encryption.
A.17.4.Is it possible to use 3rd party encryption algorithms in place of the one provided by the InnoDB
data-at-rest encryption feature?
No, it is not possible to use other encryption algorithms. The provided encryption algorithm is
broadly accepted.
A.17.5.Can indexed columns be encrypted?
InnoDB data-at-rest encryption supports all indexes transparently.
A.17.6.What data types and data lengths does InnoDB data-at-rest encryption support?
InnoDB data-at-rest encryption supports all supported data types. There is no data length limitation.
A.17.7.Does data remain encrypted on the network?
Data encrypted by the InnoDB data-at-rest feature is decrypted when it is read from the tablespace
file. Thus, if the data is on the network, it is in cleartext form. However, data on the network can be

encrypted using MySQL network encryption, which encrypts data traveling to and from a database
using SSL/TLS.
A.17.8.Does database memory contain cleartext or encrypted data?
With InnoDB data-at-rest encryption, in-memory data is decrypted, which provides complete
transparency.
A.17.9.How do I know which data to encrypt?
Compliance with the PCI-DSS standard requires that credit card numbers (Primary Account
Number, or 'PAN') be stored in encrypted form. Breach Notification Laws (for example, CA SB 1386,
CA AB 1950, and similar laws in 43+ more US states) require encryption of first name, last name,
driver license number, and other PII data. In early 2008, CA AB 1298 added medical and health
insurance information to PII data. Additionally, industry specific privacy and security standards may
require encryption of certain assets. For example, assets such as pharmaceutical research results,
oil field exploration results, financial contracts, or personal data of law enforcement informants may
require encryption. In the health care industry, the privacy of patient data, health records and X-ray
images is of the highest importance.
A.17.10.How is InnoDB data-at-rest encryption different from encryption functions MySQL already provides?
There are symmetric and asymmetric encryption APIs in MySQL that can be used to manually
encrypt data within the database. However, the application must manage encryption keys and
perform required encryption and decryption operations by calling API functions. InnoDB data-at-rest
encryption requires no application changes, is transparent to end users, and provides automated,
built-in key management.
A.17.11.Does the transportable tablespaces feature work with InnoDB data-at-rest encryption?
Yes. It is supported for encrypted file-per-table tablespaces. For more information, see Exporting
Encrypted Tablespaces.
A.17.12.Does compression work with InnoDB data-at-rest encryption?
Customers using InnoDB data-at-rest encryption receive the full benefit of compression because
compression is applied before data blocks are encrypted.
A.17.13.Can I use mysqldump with encrypted tables?
Yes. Because these utilities create logical backups, the data dumped from encrypted tables is not
encrypted.
A.17.14.How do I change (rotate, re-key) the master encryption key?
InnoDB data-at-rest encryption uses a two tier key mechanism. When data-at-rest encryption is
used, individual tablespace keys are stored in the header of the underlying tablespace data file.
Tablespace keys are encrypted using the master encryption key. The master encryption key is
generated when tablespace encryption is enabled, and is stored outside the database. The master
encryption key is rotated using the ALTER INSTANCE ROTATE INNODB MASTER KEY statement,
which generates a new master encryption key, stores the key, and rotates the key into use.
A.17.15.How do I migrate data from a cleartext InnoDB tablespace to an encrypted InnoDB tablespace?
Transferring data from one tablespace to another is not required. To encrypt data in an InnoDB file-
per-table tablespace, run ALTER TABLE tbl_name ENCRYPTION = 'Y'. To encrypt a general
tablespace or the mysql tablespace, run ALTER TABLESPACE tablespace_name ENCRYPTION
