# A.16 MySQL 5.7 FAQ: InnoDB Change Buffer

> Chapter: Appendix A MySQL 5.7 Frequently Asked Questions | Source PDF pages: 4538–4538

The Thread Pool has a number of user case driven configuration parameters that affect its
performance. To learn about these and tips on tuning, see Section 5.5.3.4, “Thread Pool Tuning”.

## A.16 MySQL 5.7 FAQ: InnoDB Change Buffer

A.16.1 What types of operations modify secondary indexes and result in change buffering? .............. 4508
A.16.2 What is the benefit of the InnoDB change buffer? ............................................................... 4508
A.16.3 Does the change buffer support other types of indexes? ...................................................... 4508
A.16.4 How much space does InnoDB use for the change buffer? ................................................. 4508
A.16.5 How do I determine the current size of the change buffer? ................................................... 4508
A.16.6 When does change buffer merging occur? .......................................................................... 4509
A.16.7 When is the change buffer flushed? ................................................................................... 4509
A.16.8 When should the change buffer be used? ........................................................................... 4509
A.16.9 When should the change buffer not be used? ..................................................................... 4509
A.16.10 Where can I find additional information about the change buffer? ........................................ 4509
A.16.1.What types of operations modify secondary indexes and result in change buffering?
INSERT, UPDATE, and DELETE operations can modify secondary indexes. If an affected index page
is not in the buffer pool, the changes can be buffered in the change buffer.
A.16.2.What is the benefit of the InnoDB change buffer?
Buffering secondary index changes when secondary index pages are not in the buffer pool avoids
expensive random access I/O operations that would be required to immediately read in affected
index pages from disk. Buffered changes can be applied later, in batches, as pages are read into
the buffer pool by other read operations.
A.16.3.Does the change buffer support other types of indexes?
No. The change buffer only supports secondary indexes. Clustered indexes, full-text indexes, and
spatial indexes are not supported. Full-text indexes have their own caching mechanism.
A.16.4.How much space does InnoDB use for the change buffer?
Prior to the introduction of the innodb_change_buffer_max_size configuration option in
MySQL 5.6, the maximum size of the on-disk change buffer in the system tablespace was 1/3 of the
InnoDB buffer pool size.
In MySQL 5.6 and later, the innodb_change_buffer_max_size configuration option defines
the maximum size of the change buffer as a percentage of the total buffer pool size. By default,
innodb_change_buffer_max_size is set to 25. The maximum setting is 50.
InnoDB does not buffer an operation if it would cause the on-disk change buffer to exceed the
defined limit.
Change buffer pages are not required to persist in the buffer pool and may be evicted by LRU
operations.
A.16.5.How do I determine the current size of the change buffer?
The current size of the change buffer is reported by SHOW ENGINE INNODB STATUS \G, under
the INSERT BUFFER AND ADAPTIVE HASH INDEX heading. For example:
-------------------------------------
INSERT BUFFER AND ADAPTIVE HASH INDEX
-------------------------------------
Ibuf: size 1, free list len 0, seg size 2, 0 merges
