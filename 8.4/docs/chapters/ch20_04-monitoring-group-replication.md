# 20.4 Monitoring Group Replication

> Chapter: Chapter 20 Group Replication | Source PDF pages: 3887–3890

• Where possible, try and limit the size of your transactions before they are handled by Group Replication.
For example, split up files used with LOAD DATA into smaller chunks.
• Use the system variable group_replication_transaction_size_limit to specify a maximum
transaction size that the group accepts. The default maximum transaction size is 150000000 bytes
(approximately 143 MB); transactions above this size are rolled back and are not sent to Group
Replication's Group Communication System (GCS) for distribution to the group. Adjust the value of this
variable depending on the maximum message size that you need the group to tolerate, bearing in mind
that the time taken to process a transaction is proportional to its size.
• Use the system variable group_replication_compression_threshold to specify a
message size above which compression is applied. This system variable defaults to 1000000
bytes (1 MB), so large messages are automatically compressed. Compression is carried out by
Group Replication's Group Communication System (GCS) when it receives a message that was
permitted by the group_replication_transaction_size_limit setting but exceeds the
group_replication_compression_threshold setting. For more information, see Section 20.7.4,
“Message Compression”.
• Use the system variable group_replication_communication_max_message_size
to specify a message size above which messages are fragmented. This system variable
defaults to 10485760 bytes (10 MiB), so large messages are automatically fragmented. GCS
carries out fragmentation after compression if the compressed message still exceeds the
group_replication_communication_max_message_size limit. For more information, see
Section 20.7.5, “Message Fragmentation”.
The maximum transaction size, message compression, and message fragmentation can all be deactivated
by specifying a zero value for the relevant system variable. If you have deactivated all these safeguards,
the upper size limit for a message that can be handled by the applier thread on a member of a replication
group is the value of the member's replica_max_allowed_packet system variable, which has a
default and maximum value of 1073741824 bytes (1 GB). A message that exceeds this limit fails when
the receiving member attempts to handle it. The upper size limit for a message that a group member can
originate and attempt to transmit to the group is 4294967295 bytes (approximately 4 GB). This is a hard
limit on the packet size that is accepted by the group communication engine for Group Replication (XCom,
a Paxos variant), which receives messages after GCS has handled them. A message that exceeds this
limit fails when the originating member attempts to broadcast it.

## 20.4 Monitoring Group Replication

You can use the MySQL Performance Schema to monitor Group Replication. These Performance Schema
tables display information specific to Group Replication:
• replication_group_member_stats: See Section 20.4.4, “The replication_group_member_stats
Table”.
• replication_group_members: See Section 20.4.3, “The replication_group_members Table”.
• replication_group_communication_information: See Section 29.12.11.10, “The
replication_group_communication_information Table”.
These Performance Schema replication tables also show information relating to Group Replication:
• replication_connection_status shows information regarding Group Replication, such as
transactions received from the group and queued in the applier queue (relay log).
• replication_applier_status shows the states of channels and threads relating to Group
Replication. These can also be used to monitor what individual worker threads are doing.

Replication channels created by the Group Replication plugin are listed here:
• group_replication_recovery: Used for replication changes related to distributed recovery.
• group_replication_applier: Used for the incoming changes from the group, to apply transactions
coming directly from the group.
For information about system variables affecting Group Replication, see Section 20.9.1, “Group Replication
System Variables”. See Section 20.9.2, “Group Replication Status Variables”, for status variables providing
information about Group Replication.
Messages relating to Group Replication lifecycle events other than errors are classified as system
messages; these are always written to the replication group member' error log. You can use this
information to review the history of a given server's membership in a replication group.
Some lifecycle events that affect the whole group are logged on every group member, such as a new
member entering ONLINE status in the group or a primary election. Other events are logged only on
the member where they take place, such as super read only mode being enabled or disabled on the
member, or the member leaving the group. A number of lifecycle events that can indicate an issue if they
occur frequently are logged as warning messages, including a member becoming unreachable and then
reachable again, and a member starting distributed recovery by state transfer from the binary log or by a
remote cloning operation.
Note
If you are monitoring one or more secondary instances using mysqladmin, you
should be aware that a FLUSH STATUS statement executed by this utility creates a
GTID event on the local instance which may impact future group operations.

### 20.4.1 GTIDs and Group Replication

Group Replication uses GTIDs (global transaction identifiers) to track exactly which
transactions have been committed on every server instance. The settings gtid_mode=ON and
enforce_gtid_consistency=ON are required on all group members. Incoming transactions from
clients are assigned a GTID by the group member that receives them. Any replicated transactions that are
received by group members on asynchronous replication channels from source servers outside the group
retain the GTIDs that they have when they arrive on the group member.
The GTIDs that are assigned to incoming transactions from clients use the group name specified by
the group_replication_group_name system variable as the UUID part of the identifier, rather
than the server UUID of the individual group member that received the transaction. All the transactions
received directly by the group can therefore be identified and are grouped together in GTID sets,
and it does not matter which member originally received them. Each group member has a block
of consecutive GTIDs reserved for its use, and when these are consumed it reserves more. The
group_replication_gtid_assignment_block_size system variable sets the size of the blocks,
with a default of 1 million GTIDs in each block.
View change events (View_change_log_event), which are generated by the group itself when a
new member joins, are given GTIDs when they are recorded in the binary log. By default, the GTIDs
for these events also use the group name specified by the group_replication_group_name
system variable as the UUID part of the identifier. You can set the Group Replication system variable
group_replication_view_change_uuid to use an alternative UUID in the GTIDs for view change
events, so that they are easy to distinguish from transactions received by the group from clients. This
can be useful if your setup allows for failover between groups, and you need to identify and discard
transactions that were specific to the backup group. The alternative UUID must be different from the server
UUIDs of the members. It must also be different from any UUIDs in the GTIDs applied to anonymous

transactions using the ASSIGN_GTIDS_TO_ANONYMOUS_TRANSACTIONS option of the CHANGE
REPLICATION SOURCE TO statement.
GTID_ONLY=1, REQUIRE_ROW_FORMAT = 1, and SOURCE_AUTO_POSITION = 1 are applied for the
Group Replication channels group_replication_applier and group_replication_recovery.
The settings are made automatically on the Group Replication channels when they are created, or when
a member server in a replication group is upgraded. These options are normally set using a CHANGE
REPLICATION SOURCE TO statement, but note that you cannot disable them for a Group Replication
channel. With these options set, the group member does not persist file names and file positions in the
replication metadata repositories for these channels. GTID auto-positioning and GTID auto-skip are used
to locate the correct receiver and applier positions when necessary.
Extra Transactions
If a joining member has transactions in its GTID set that are not present on the existing members of
the group, it is not allowed to complete the distributed recovery process, and cannot join the group. If a
remote cloning operation was carried out, these transactions would be deleted and lost, because the data
directory on the joining member is erased. If state transfer from a donor's binary log was carried out, these
transactions could conflict with the group's transactions.
Extra transactions might be present on a member if an administrative transaction is carried out on the
instance while Group Replication is stopped. To avoid introducing new transactions in that way, always set
the value of the sql_log_bin system variable to OFF before issuing administrative statements, and back
to ON afterwards:
SET SQL_LOG_BIN=0;
<administrator action>
SET SQL_LOG_BIN=1;
Setting this system variable to OFF means that the transactions that occur from that point until you set it
back to ON are not written to the binary log and do not have GTIDs assigned to them.
If an extra transaction is present on a joining member, check the binary log for the affected server to see
what the extra transaction actually contains. The safest method to reconcile the joining member’s data and
GTID set with the members currently in the group is to use MySQL's cloning functionality to transfer the
content from a server in the group to the affected server. For instructions to do this, see Section 7.6.7.3,
“Cloning Remote Data”. If the transaction is required, rerun it after the member has successfully rejoined.

### 20.4.2 Group Replication Server States

The state of a Group Replication group member shows its current role in the group. The Performance
Schema table replication_group_members shows the state for each member in a group. If the group
is fully functional and all members are communicating properly, all members report the same state for all
other members. However, a member that has left the group or is part of a network partition cannot report
accurate information on the other servers. In this situation, the member does not attempt to guess the
status of the other servers, and instead reports them as unreachable.
A group member can be in the following states:
ONLINE
The server is an active member of a group and in a fully functioning
state. Other group members can connect to it, as can clients if
applicable. A member is only fully synchronized with the group, and
participating in it, when it is in the ONLINE state.
RECOVERING
The server has joined a group and is in the process of becoming an
active member. Distributed recovery is currently taking place, where the

member is receiving state transfer from a donor using a remote cloning
operation or the donor's binary log. This state is
For more information, see Section 20.5.4, “Distributed Recovery”.
OFFLINE
The Group Replication plugin is loaded but the member does not belong
to any group. This status may briefly occur while a member is joining or
rejoining a group.
ERROR
The member is in an error state and is not functioning correctly as a
group member. A member can enter error state either while applying
transactions or during the recovery phase. A member in this state does
not participate in the group's transactions. For more information on
possible reasons for error states, see Section 20.7.7, “Responses to
Failure Detection and Network Partitioning”.
Depending on the exit action set by
group_replication_exit_state_action, the member is in read-
only mode (super_read_only=ON) and could also be in offline mode
(offline_mode=ON). Note that a server in offline mode following
the OFFLINE_MODE exit action is displayed with ERROR status, not
OFFLINE. A server with the exit action ABORT_SERVER shuts down
and is removed from the view of the group. For more information, see
Section 20.7.7.4, “Exit Action”.
While a member is joining or rejoining a replication group, its status can
be displayed as ERROR before the group completes the compatibility
checks and accepts it as a member.
UNREACHABLE
The local failure detector suspects that the member cannot be
contacted, because the group's messages are timing out. This can
happen if a member is disconnected involuntarily, for example. If you
see this status for other servers, it can also mean that the member
where you query this table is part of a partition, where a subset of
the group's servers can contact each other but cannot contact the
other servers in the group. For more information, see Section 20.7.8,
“Handling a Network Partition and Loss of Quorum”.
See Section 20.4.3, “The replication_group_members Table” for an example of the Performance Schema
table contents.

### 20.4.3 The replication_group_members Table

The performance_schema.replication_group_members table is used for monitoring the status
of the different server instances that are members of the group. The information in the table is updated
whenever there is a view change, for example when the configuration of the group is dynamically changed
when a new member joins. At that point, servers exchange some of their metadata to synchronize
themselves and continue to cooperate together. The information is shared between all the server instances
that are members of the replication group, so information on all the group members can be queried from
any member. This table can be used to get a high level view of the state of a replication group, for example
by issuing:
SELECT * FROM performance_schema.replication_group_members;
+---------------------------+--------------------------------------+-------------+-------------+--------------
| CHANNEL_NAME              | MEMBER_ID                            | MEMBER_HOST | MEMBER_PORT | MEMBER_STATE
+---------------------------+--------------------------------------+-------------+-------------+--------------
