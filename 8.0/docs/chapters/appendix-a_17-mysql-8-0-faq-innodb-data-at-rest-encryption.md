# A.17 MySQL 8.0 FAQ: InnoDB Data-at-Rest Encryption

> Chapter: Appendix A MySQL 8.0 Frequently Asked Questions | Source PDF pages: 5821–5822

Relevant data points include:
• size: The number of pages used within the change buffer. Change buffer size is equal to seg
size - (1 + free list len). The 1 + value represents the change buffer header page.
• seg size: The size of the change buffer, in pages.
For information about monitoring change buffer status, see Section 17.5.2, “Change Buffer”.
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
See Section 17.5.2, “Change Buffer”.

## A.17 MySQL 8.0 FAQ: InnoDB Data-at-Rest Encryption

A.17.1 Is data decrypted for users who are authorized to see it? .................................................... 5790
A.17.2 What is the overhead associated with InnoDB data-at-rest encryption? ................................ 5790

A.17.3 What are the encryption algorithms used with InnoDB data-at-rest encryption? ..................... 5790
A.17.4 Is it possible to use 3rd party encryption algorithms in place of the one provided by the
InnoDB data-at-rest encryption feature? .............................................................................. 5790
A.17.5 Can indexed columns be encrypted? .................................................................................. 5790
A.17.6 What data types and data lengths does InnoDB data-at-rest encryption support? .................. 5790
A.17.7 Does data remain encrypted on the network? ..................................................................... 5790
A.17.8 Does database memory contain cleartext or encrypted data? ............................................... 5790
A.17.9 How do I know which data to encrypt? ............................................................................... 5791
A.17.10 How is InnoDB data-at-rest encryption different from encryption functions MySQL already
provides? ............................................................................................................................ 5791
A.17.11 Does the transportable tablespaces feature work with InnoDB data-at-rest encryption? ........ 5791
A.17.12 Does compression work with InnoDB data-at-rest encryption? ........................................... 5791
A.17.13 Can I use mysqldump with encrypted tables? ................................................................... 5791
A.17.14 How do I change (rotate, re-key) the master encryption key? ............................................. 5791
A.17.15 How do I migrate data from a cleartext InnoDB tablespace to an encrypted InnoDB
tablespace? ........................................................................................................................ 5791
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
