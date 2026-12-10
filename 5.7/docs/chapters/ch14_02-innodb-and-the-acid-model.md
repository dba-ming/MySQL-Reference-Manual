# 14.2 InnoDB and the ACID Model

> Chapter: Chapter 14 The InnoDB Storage Engine | Source PDF pages: 2557–2557

### 14.1.5 Turning Off InnoDB

Oracle recommends InnoDB as the preferred storage engine for typical database applications, from single-
user wikis and blogs running on a local system, to high-end applications pushing the limits of performance.
In MySQL 5.7, InnoDB is the default storage engine for new tables.
Important
InnoDB cannot be disabled. The --skip-innodb option is deprecated and has no
effect, and its use results in a warning. Expect it to be removed in a future MySQL
release. This also applies to its synonyms (--innodb=OFF, --disable-innodb,
and so forth).

## 14.2 InnoDB and the ACID Model

The ACID model is a set of database design principles that emphasize aspects of reliability that are
important for business data and mission-critical applications. MySQL includes components such as the
InnoDB storage engine that adhere closely to the ACID model so that data is not corrupted and results are
not distorted by exceptional conditions such as software crashes and hardware malfunctions. When you
rely on ACID-compliant features, you do not need to reinvent the wheel of consistency checking and crash
recovery mechanisms. In cases where you have additional software safeguards, ultra-reliable hardware,
or an application that can tolerate a small amount of data loss or inconsistency, you can adjust MySQL
settings to trade some of the ACID reliability for greater performance or throughput.
The following sections discuss how MySQL features, in particular the InnoDB storage engine, interact with
the categories of the ACID model:
• A: atomicity.
• C: consistency.
• I:: isolation.
• D: durability.
Atomicity
The atomicity aspect of the ACID model mainly involves InnoDB transactions. Related MySQL features
include:
• The autocommit setting.
• The COMMIT statement.
• The ROLLBACK statement.
Consistency
The consistency aspect of the ACID model mainly involves internal InnoDB processing to protect data
from crashes. Related MySQL features include:
• The InnoDB doublewrite buffer. See Section 14.6.5, “Doublewrite Buffer”.
• InnoDB crash recovery. See InnoDB Crash Recovery.
