# 14.22 Internal Functions

> Chapter: Chapter 14 Functions and Operators | Source PDF pages: 2620–2620

+-----------------+
PS_THREAD_ID() may be used instead of the sys schema ps_thread_id() function, keeping in
mind this difference:
• With an argument of NULL, sys.ps_thread_id() returns the thread ID for the current connection,
whereas PS_THREAD_ID() returns NULL. To obtain the current connection thread ID, use
PS_CURRENT_THREAD_ID() instead.

## 14.22 Internal Functions

Table 14.32 Internal Functions
Name
Description
CAN_ACCESS_COLUMN()
Internal use only
CAN_ACCESS_DATABASE()
Internal use only
CAN_ACCESS_TABLE()
Internal use only
CAN_ACCESS_USER()
Internal use only
CAN_ACCESS_VIEW()
Internal use only
GET_DD_COLUMN_PRIVILEGES()
Internal use only
GET_DD_CREATE_OPTIONS()
Internal use only
GET_DD_INDEX_SUB_PART_LENGTH()
Internal use only
INTERNAL_AUTO_INCREMENT()
Internal use only
INTERNAL_AVG_ROW_LENGTH()
Internal use only
INTERNAL_CHECK_TIME()
Internal use only
INTERNAL_CHECKSUM()
Internal use only
INTERNAL_DATA_FREE()
Internal use only
INTERNAL_DATA_LENGTH()
Internal use only
INTERNAL_DD_CHAR_LENGTH()
Internal use only
INTERNAL_GET_COMMENT_OR_ERROR()
Internal use only
INTERNAL_GET_ENABLED_ROLE_JSON()
Internal use only
INTERNAL_GET_HOSTNAME()
Internal use only
INTERNAL_GET_USERNAME()
Internal use only
INTERNAL_GET_VIEW_WARNING_OR_ERROR()
Internal use only
INTERNAL_INDEX_COLUMN_CARDINALITY()
Internal use only
INTERNAL_INDEX_LENGTH()
Internal use only
INTERNAL_IS_ENABLED_ROLE()
Internal use only
INTERNAL_IS_MANDATORY_ROLE()
Internal use only
INTERNAL_KEYS_DISABLED()
Internal use only
INTERNAL_MAX_DATA_LENGTH()
Internal use only
INTERNAL_TABLE_ROWS()
Internal use only
INTERNAL_UPDATE_TIME()
Internal use only
