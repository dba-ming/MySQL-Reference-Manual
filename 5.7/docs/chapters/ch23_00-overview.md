# Chapter 23 Stored Objects — Overview

> Source PDF pages: 4057–4057

Chapter 23 Stored Objects
Table of Contents
23.1 Defining Stored Programs ..................................................................................................... 4028
23.2 Using Stored Routines .......................................................................................................... 4029
23.2.1 Stored Routine Syntax ................................................................................................ 4030
23.2.2 Stored Routines and MySQL Privileges ....................................................................... 4031
23.2.3 Stored Routine Metadata ............................................................................................ 4031
23.2.4 Stored Procedures, Functions, Triggers, and LAST_INSERT_ID() ................................. 4031
23.3 Using Triggers ...................................................................................................................... 4032
23.3.1 Trigger Syntax and Examples ..................................................................................... 4032
23.3.2 Trigger Metadata ........................................................................................................ 4036
23.4 Using the Event Scheduler .................................................................................................... 4037
23.4.1 Event Scheduler Overview .......................................................................................... 4037
23.4.2 Event Scheduler Configuration .................................................................................... 4038
23.4.3 Event Syntax .............................................................................................................. 4040
23.4.4 Event Metadata .......................................................................................................... 4040
23.4.5 Event Scheduler Status .............................................................................................. 4041
23.4.6 The Event Scheduler and MySQL Privileges ................................................................ 4042
23.5 Using Views .......................................................................................................................... 4045
23.5.1 View Syntax ............................................................................................................... 4045
23.5.2 View Processing Algorithms ........................................................................................ 4045
23.5.3 Updatable and Insertable Views .................................................................................. 4047
23.5.4 The View WITH CHECK OPTION Clause .................................................................... 4049
23.5.5 View Metadata ........................................................................................................... 4050
23.6 Stored Object Access Control ................................................................................................ 4051
23.7 Stored Program Binary Logging ............................................................................................. 4054
23.8 Restrictions on Stored Programs ........................................................................................... 4060
23.9 Restrictions on Views ............................................................................................................ 4064
This chapter discusses stored database objects that are defined in terms of SQL code that is stored on the
server for later execution.
Stored objects include these object types:
• Stored procedure: An object created with CREATE PROCEDURE and invoked using the CALL statement.
A procedure does not have a return value but can modify its parameters for later inspection by the caller.
It can also generate result sets to be returned to the client program.
• Stored function: An object created with CREATE FUNCTION and used much like a built-in function. You
invoke it in an expression and it returns a value during expression evaluation.
• Trigger: An object created with CREATE TRIGGER that is associated with a table. A trigger is activated
when a particular event occurs for the table, such as an insert or update.
• Event: An object created with CREATE EVENT and invoked by the server according to schedule.
• View: An object created with CREATE VIEW that when referenced produces a result set. A view acts as
a virtual table.
Terminology used in this document reflects the stored object hierarchy:
