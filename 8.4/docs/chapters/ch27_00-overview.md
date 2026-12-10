# Chapter 27 Stored Objects — Overview

> Source PDF pages: 4913–4913

Chapter 27 Stored Objects
Table of Contents
27.1 Defining Stored Programs ..................................................................................................... 4882
27.2 Using Stored Routines .......................................................................................................... 4883
27.2.1 Stored Routine Syntax ................................................................................................ 4884
27.2.2 Stored Routines and MySQL Privileges ....................................................................... 4884
27.2.3 Stored Routine Metadata ............................................................................................ 4885
27.2.4 Stored Procedures, Functions, Triggers, and LAST_INSERT_ID() ................................. 4885
27.3 Using Triggers ...................................................................................................................... 4886
27.3.1 Trigger Syntax and Examples ..................................................................................... 4886
27.3.2 Trigger Metadata ........................................................................................................ 4890
27.4 Using the Event Scheduler .................................................................................................... 4891
27.4.1 Event Scheduler Overview .......................................................................................... 4891
27.4.2 Event Scheduler Configuration .................................................................................... 4892
27.4.3 Event Syntax .............................................................................................................. 4894
27.4.4 Event Metadata .......................................................................................................... 4895
27.4.5 Event Scheduler Status .............................................................................................. 4895
27.4.6 The Event Scheduler and MySQL Privileges ................................................................ 4896
27.5 Using Views .......................................................................................................................... 4898
27.5.1 View Syntax ............................................................................................................... 4899
27.5.2 View Processing Algorithms ........................................................................................ 4899
27.5.3 Updatable and Insertable Views .................................................................................. 4901
27.5.4 The View WITH CHECK OPTION Clause .................................................................... 4903
27.5.5 View Metadata ........................................................................................................... 4904
27.6 Stored Object Access Control ................................................................................................ 4904
27.7 Stored Program Binary Logging ............................................................................................. 4908
27.8 Restrictions on Stored Programs ........................................................................................... 4915
27.9 Restrictions on Views ............................................................................................................ 4919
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
