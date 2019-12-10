# Overview
This is a Microsoft SQL Server Development Standards guide.

# Background
The document covers Structured Query Language (SQL) guidelines and some industry standard best practices. The aim is to utilise these conventions, best practices in all the development products for SQL Server. 

The document covers a wide range of objects used in day to day SQL Development life cycle and provides standards that must be adhered to. 

> The sign of a good coding team is if one cannot tell who wrote what piece of code.

The main purpose of defining these standards is consistency and utilisation of industry best practice that would lay basic foundation for each data project within the department.

[[_TOC_]]

*** 
# Conventions
- Upper Case
    - This convention is used for SQL Keywords. *e.g. `SELECT`, `FROM`, `WHERE`, `ORDER BY`*
- Pascal Casing
    - This convention capitalises the very first character of each word. *e.g. RiskScore, UserName, FirstName*
- Camel Casing
    - Camel case is the practice of writing compound words or phrases such that each word or abbreviation in the middle of the phrase begins with a capital letter, with no intervening spaces or punctuation. *e.g. riskScores, username, firstName*

***

# SQL Objects Naming Conventions Summary
The table below enlists some basic SQL Objects along with the convention to be followed, illustrated with an example.  

Object Type | Convention | Example
| --- | --- | --- |
**Schema** | Pascal Case | Staging 
**Table** | Pascal Case | [*<schema_name>*].Customer
**View** | Pascal Case | [*<schema_name>*].vw_CustomerDetails
**Stored Procedure** | Pascal Case | [*<schema_name>*].spr_InsertCustomerDetails
**Function** | Pascal Case | [*<schema_name>*].fn_SplitString
**Trigger** | Pascal Case | Prefix the name with trg_
**Primary Key/Index** | Pascal Case | Prefix the name with PK_
**Index** | Pascal Case | Prefix the name with IX_
**Unique Key/Index** | Pascal Case | Prefix the name with UK_
**Foreign Key** | Pascal Case | Prefix the name with FK_
**Default Constraint** | Pascal Case | Prefix the name with DF_
**Check Constraint** | Pascal Case | Prefix the name with CK_
**User Defined Type** | Pascal Case | Prefix the name with udt_
**Columns** | Pascal Case | *e.g. FirstName, LastName, Salary*
**Variables** | Pascal Case| Prefix the name with @CustomerId
**Parameter** | Camel Case | This makes it different to variable *e.g. customerId*
**SQL Keywords** | Upper Case | Always upper case *e.g. SELECT, FROM, HAVING, GROUP BY*

# SQL Objects Naming Conventions Detail
## SQL Schema Naming
-	Try to name it so that it describes the purpose
-	Try not to use SQL keywords as table names e.g. YEAR
-	Try to use Pascal casing or Upper casing
-	Try not to use abbreviations e.g. Cust.
-	Try not to use underscores instead use Pascal casing

## SQL Table Naming 
-	Try not to use SQL keywords as table names e.g. dbo.Year
-	Try to use Pascal casing
-	Try not to use abbreviations e.g. dbo.Sal, dbo.Cust
-	Try not to use underscores instead use Pascal casing
-	Try not to use spaces in the name e.g. dbo.[This is Customer Table]

## SQL View Naming 
-	Try to use Pascal casing
-	Try not to use abbreviations e.g. dbo.vwSalDet, dbo.vwCustDtl
-	Try not to use underscores instead use Pascal casing
-	Try not to use spaces in the name
-	Try to include comment block describing the view
	
## SQL Stored Procedure Naming
-	Try not to use sp_ in the name of the procedure
-	Try to use Pascal casing
-	Try not to use abbreviations e.g. dbo.uspSalDet, dbo.uspCustDtl
-	Try not to use underscores instead use Pascal casing
-	Try not to use spaces in the name
-	Try to include comment block describing the Stored Procedure
-	Try to keep code logic simple in each stored procedure. Split the code into multiple procedures if need be
-	Use `NOCOUNT ON` always. Sometimes even the simplest things can make a difference. 
    - One of these simple items that should be part of every stored procedure is `SET NOCOUNT ON`. This one line of code, put at the top of a stored procedure turns off the messages that SQL Server sends back to the client after each T-SQL statement is executed. 
    - This is performed for all `SELECT`, `INSERT`, `UPDATE`, and `DELETE` statements. Having this information is handy when you run a T-SQL statement in a query window, but when stored procedures are run there is no need for this information to be passed back to the client.
    - By removing this extra overhead from the network it can greatly improve overall performance for your database and application.

If you still need to get the number of rows affected by the T-SQL statement that is executing you can still use the `@@ROWCOUNT` option. By issuing a `SET NOCOUNT` ON this function (`@@ROWCOUNT`) still works and can still be used in your stored procedures to identify how many rows were affected by the statement.

## SQL Function Naming
-	Try to use Pascal casing
-	Try not to use abbreviations e.g. dbo.fnSalDet, dbo.fnCustDtl
-	Try not to use underscores instead use Pascal casing
-	Try not to use spaces in the name
-	Try to include comment block describing the function

## SQL Trigger Naming
A trigger is a special kind of stored procedure that automatically executes when an event occurs in the database server. DML triggers execute when a user tries to modify data through a data manipulation language (DML) event. DML events are INSERT, UPDATE, or DELETE statements on a table or view. These triggers fire when any valid event is fired, regardless of whether or not any table rows are affected
-	Try to use Pascal casing
-	Try not to use abbreviations
-	Try not to use underscores instead use Pascal casing
-	Try not to use spaces in the name

## SQL Primary Key/Unique Key/Default/Check Constraint/Index Naming
-	Try to use Pascal casing
-	Try to prefix primary indices with PK_ 
-	Try to prefix non-primary indices with IX_
-	Try to prefix unique non primary indices with UK_
-	Try to prefix default constraints with DF_
-	Try to prefix check constraints with CK_
-	Try to name indices after the columns that are used
-	Try not to use spaces in the name

## SQL Foreign Keys Naming
-	Try to use Pascal casing
-	Try to prefix foreign keys with FK_
-	Try to name the foreign keys including the table and column name used
-	Try not to use spaces in the name
-	Try not to use abbreviations

## SQL User Defined Type Naming
You can access user-defined type (UDT) functionality in Microsoft SQL Server from the Transact-SQL language by using regular query syntax. UDTs can be used in the definition of database objects, as variables in Transact-SQL batches, in functions and stored procedures, and as arguments in functions and stored procedures.
-	Try to use Pascal casing
-	Try not to use spaces in the name
-	Try not to use abbreviations

## SQL Columns Naming
-	Try to use Pascal casing
-	Try not to use spaces in the name
-	Try not to use abbreviations
-	Try not to use under scores
-	Try not to use SQL Keywords e.g. Year, Count 

## SQL Variables Naming
-	Try to use Pascal casing
-	Try not to use spaces in the name
-	Try not to use abbreviations
-	Try not to use under scores

## SQL Parameter Naming
-	Try to use Pascal casing or camel casing
-	Try not to use spaces in the name
-	Try not to use abbreviations
-	Try not to use under scores

***

# SQL Reserved Keywords
A list of all the special SQL keywords which should never be used to name columns, parameters nor objects can be found on the Microsoft website at this [link](https://docs.microsoft.com/en-us/sql/t-sql/language-elements/reserved-keywords-transact-sql?view=sql-server-2017).