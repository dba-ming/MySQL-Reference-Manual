# Chapter 27 Stored Objects — Overview

> Source PDF pages: 5261–5261

Chapter 27 Stored Objects
Table of Contents
27.1 Defining Stored Programs ..................................................................................................... 5230
27.2 Using Stored Routines .......................................................................................................... 5231
27.2.1 Stored Routine Syntax ................................................................................................ 5232
27.2.2 Stored Routines and MySQL Privileges ....................................................................... 5232
27.2.3 Stored Routine Metadata ............................................................................................ 5233
27.2.4 Stored Procedures, Functions, Triggers, and LAST_INSERT_ID() ................................. 5233
27.3 Using Triggers ...................................................................................................................... 5234
27.3.1 Trigger Syntax and Examples ..................................................................................... 5234
27.3.2 Trigger Metadata ........................................................................................................ 5238
27.4 Using the Event Scheduler .................................................................................................... 5239
27.4.1 Event Scheduler Overview .......................................................................................... 5239
27.4.2 Event Scheduler Configuration .................................................................................... 5240
27.4.3 Event Syntax .............................................................................................................. 5242
27.4.4 Event Metadata .......................................................................................................... 5243
27.4.5 Event Scheduler Status .............................................................................................. 5243
27.4.6 The Event Scheduler and MySQL Privileges ................................................................ 5244
27.5 Using Views .......................................................................................................................... 5247
27.5.1 View Syntax ............................................................................................................... 5247
27.5.2 View Processing Algorithms ........................................................................................ 5247
27.5.3 Updatable and Insertable Views .................................................................................. 5249
27.5.4 The View WITH CHECK OPTION Clause .................................................................... 5251
27.5.5 View Metadata ........................................................................................................... 5252
27.6 Stored Object Access Control ................................................................................................ 5252
27.7 Stored Program Binary Logging ............................................................................................. 5256
27.8 Restrictions on Stored Programs ........................................................................................... 5263
27.9 Restrictions on Views ............................................................................................................ 5267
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
