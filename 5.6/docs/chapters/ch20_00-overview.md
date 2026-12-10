# Chapter 20 Stored Objects — Overview

> Source PDF pages: 3251–3251

Chapter 20 Stored Objects
Table of Contents
20.1 Defining Stored Programs ..................................................................................................... 3224
20.2 Using Stored Routines .......................................................................................................... 3225
20.2.1 Stored Routine Syntax ................................................................................................ 3226
20.2.2 Stored Routines and MySQL Privileges ....................................................................... 3227
20.2.3 Stored Routine Metadata ............................................................................................ 3227
20.2.4 Stored Procedures, Functions, Triggers, and LAST_INSERT_ID() ................................. 3227
20.3 Using Triggers ...................................................................................................................... 3227
20.3.1 Trigger Syntax and Examples ..................................................................................... 3228
20.3.2 Trigger Metadata ........................................................................................................ 3232
20.4 Using the Event Scheduler .................................................................................................... 3232
20.4.1 Event Scheduler Overview .......................................................................................... 3233
20.4.2 Event Scheduler Configuration .................................................................................... 3234
20.4.3 Event Syntax .............................................................................................................. 3236
20.4.4 Event Metadata .......................................................................................................... 3236
20.4.5 Event Scheduler Status .............................................................................................. 3237
20.4.6 The Event Scheduler and MySQL Privileges ................................................................ 3237
20.5 Using Views .......................................................................................................................... 3240
20.5.1 View Syntax ............................................................................................................... 3240
20.5.2 View Processing Algorithms ........................................................................................ 3241
20.5.3 Updatable and Insertable Views .................................................................................. 3242
20.5.4 The View WITH CHECK OPTION Clause .................................................................... 3244
20.5.5 View Metadata ........................................................................................................... 3244
20.6 Stored Object Access Control ................................................................................................ 3245
20.7 Stored Program Binary Logging ............................................................................................. 3248
20.8 Restrictions on Stored Programs ........................................................................................... 3254
20.9 Restrictions on Views ............................................................................................................ 3258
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
• Stored routines include stored procedures and functions.
