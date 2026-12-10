# 17.4 Monitoring Group Replication

> Chapter: Chapter 17 Group Replication | Source PDF pages: 3194–3196

Limits on Transaction Size
If an individual transaction results in message contents which are large enough that the message cannot
be copied between group members over the network within a 5-second window, members can be
suspected of having failed, and then expelled, just because they are busy processing the transaction.
Large transactions can also cause the system to slow due to problems with memory allocation. To avoid
these issues use the following mitigations:
• Where possible, try and limit the size of your transactions. For example, split up files used with LOAD
DATA into smaller chunks.
• Use the system variable group_replication_transaction_size_limit to specify the maximum
transaction size that the group accepts. In releases up to and including MySQL 5.7.37, this system
variable defaults to zero, but from MySQL 5.7.38, and in MySQL 8.0, it defaults to a maximum
transaction size of 150000000 bytes (approximately 143 MB). Transactions above this limit are rolled
back and are not sent to Group Replication's Group Communication System (GCS) for distribution to
the group. Adjust the value of this variable depending on the maximum message size that you need the
group to tolerate, bearing in mind that the time taken to process a transaction is proportional to its size.
Note
When you upgrade from MySQL 5.7.37 or earlier to MySQL 5.7.38
or later, if your Group Replication servers previously accepted
transactions larger than the new default limit, and you were allowing
group_replication_transaction_size_limit to default to the old zero
limit, those transactions will start to fail after the upgrade to the new default. You
must either specify an appropriate size limit that allows the maximum message
size you need the group to tolerate (which is the recommended solution), or
specify a zero setting to restore the previous behavior.
• Use the system variable group_replication_compression_threshold to specify a
message size above which compression is applied. This system variable defaults to 1000000
bytes (1 MB), so large messages are automatically compressed. Compression is carried out by
Group Replication's Group Communication System (GCS) when it receives a message that was
permitted by the group_replication_transaction_size_limit setting but exceeds the
group_replication_compression_threshold setting. If you set the system variable value to
zero, compression is deactivated. For more information, see Section 17.9.7.2, “Message Compression”.
If you have deactivated message compression and do not specify a maximum transaction size, the upper
size limit for a message that can be handled by the applier thread on a member of a replication group
is the value of the member's slave_max_allowed_packet system variable, which has a default and
maximum value of 1073741824 bytes (1 GB). A message that exceeds this limit fails when the receiving
member attempts to handle it. The upper size limit for a message that a group member can originate and
attempt to transmit to the group is 4294967295 bytes (approximately 4 GB). This is a hard limit on the
packet size that is accepted by the group communication engine for Group Replication (XCom, a Paxos
variant), which receives messages after GCS has handled them. A message that exceeds this limit fails
when the originating member attempts to broadcast it.

## 17.4 Monitoring Group Replication

You can use the MySQL Performance Schema to monitor Group Replication. These Performance Schema
tables display information specific to Group Replication:
• replication_group_member_stats: See Section 17.4.3, “The replication_group_member_stats
Table”.

• replication_group_members: See Section 17.4.2, “The replication_group_members Table”.
These Performance Schema replication tables also show information relating to Group Replication:
• replication_connection_status shows information regarding Group Replication, such as
transactions received from the group and queued in the applier queue (relay log).
• replication_applier_status shows the states of channels and threads relating to Group
Replication. These can also be used to monitor what individual worker threads are doing.
Replication channels created by the Group Replication plugin are listed here:
• group_replication_recovery: Used for replication changes related to distributed recovery.
• group_replication_applier: Used for the incoming changes from the group, to apply transactions
coming directly from the group.
For information about system variables affecting Group Replication, see Section 17.7.1, “Group Replication
System Variables”. See Section 17.7.2, “Group Replication Status Variables”, for status variables providing
information about Group Replication.
Note
If you are monitoring one or more secondary instances using mysqladmin, you
should be aware that a FLUSH STATUS statement executed by this utility creates a
GTID event on the local instance which may impact future group operations.

### 17.4.1 Group Replication Server States

There are various states that a server instance can be in. If servers are communicating properly, all report
the same states for all servers. However, if there is a network partition, or a server leaves the group,
then different information could be reported, depending on which server is queried. If the server has left
the group then it cannot report updated information about the other servers' states. If there is a partition,
such that quorum is lost, servers are not able to coordinate between themselves. As a consequence, they
cannot guess what the status of different servers is. Therefore, instead of guessing their state they report
that some servers are unreachable.
Table 17.1 Server State
Field
Description
Group Synchronized
ONLINE
The member is ready to serve as
a fully functional group member,
meaning that the client can
connect and start executing
transactions.
Yes
RECOVERING
The member is in the process of
becoming an active member of
the group and is currently going
through the recovery process,
receiving state information from a
donor.
No
OFFLINE
The plugin is loaded but the
member does not belong to any
group.
No

Field
Description
Group Synchronized
ERROR
The state of the member.
Whenever there is an error on the
recovery phase or while applying
changes, the server enters this
state.
No
UNREACHABLE
Whenever the local failure
detector suspects that a given
server is not reachable, because
for example it was disconnected
involuntarily, it shows that server's
state as UNREACHABLE.
No
Important
Once an instance enters ERROR state, the super_read_only option is set to
ON. To leave the ERROR state you must manually configure the instance with
super_read_only=OFF.
Note that Group Replication is not synchronous, but eventually synchronous. More precisely, transactions
are delivered to all group members in the same order, but their execution is not synchronized, meaning
that after a transaction is accepted to be committed, each member commits at its own pace.

### 17.4.2 The replication_group_members Table

The performance_schema.replication_group_members table is used for monitoring the status
of the different server instances that are members of the group. The information in the table is updated
whenever there is a view change, for example when the configuration of the group is dynamically changed
when a new member joins. At that point, servers exchange some of their metadata to synchronize
themselves and continue to cooperate together. The information is shared between all the server instances
that are members of the replication group, so information on all the group members can be queried from
any member. This table can be used to get a high level view of the state of a replication group, for example
by issuing:
SELECT * FROM performance_schema.replication_group_members;
+---------------------------+--------------------------------------+--------------+-------------+-------------
| CHANNEL_NAME              | MEMBER_ID                            | MEMBER_HOST  | MEMBER_PORT | MEMBER_STATE
+---------------------------+--------------------------------------+--------------+-------------+-------------
| group_replication_applier | 041f26d8-f3f3-11e8-adff-080027337932 | example1     |      3306   | ONLINE
| group_replication_applier | f60a3e10-f3f2-11e8-8258-080027337932 | example2     |      3306   | ONLINE
| group_replication_applier | fc890014-f3f2-11e8-a9fd-080027337932 | example3     |      3306   | ONLINE
+---------------------------+--------------------------------------+--------------+-------------+-------------
Based on this result we can see that the group consists of three members, each member's host and
port number which clients use to connect to the member, and the server_uuid of the member. The
MEMBER_STATE column shows one of the Section 17.4.1, “Group Replication Server States”, in this case
it shows that all three members in this group are ONLINE, and the MEMBER_ROLE column shows that
there are two secondaries, and a single primary. Therefore this group must be running in single-primary
mode. The MEMBER_VERSION column can be useful when you are upgrading a group and are combining
members running different MySQL versions. See Section 17.4.1, “Group Replication Server States” for
more information.
For more information about the Member_host value and its impact on the distributed recovery process,
see Section 17.2.1.3, “User Credentials”.

### 17.4.3 The replication_group_member_stats Table
