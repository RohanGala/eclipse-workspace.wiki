





**)COUNT FUNCTION
If there are 91 countries in a Customer table and 21 distinct countries then
SELECT COUNT(DISTINCT Country) FROM Customers;  return 21
SELECT COUNT(ALL Country) FROM Customers; returns 91
SELECT COUNT(Country) FROM Customers; returns 91
SELECT COUNT(1) FROM Customers; returns 91
SELECT count() FROM Customers; returns 91
Basically Count(n) will return 91  where n is any number
SELECT COUNT(*) FROM Customers; returns 91
Note: Count(*) and count(1) returns the number of Rows
count(column_name) is not quite the same - it doesn't count rows with null in that column
SELECT COUNT(CustomerID), Country FROM Customers; will return only one row row of count of customerid and one country(last one as counting is done) 
COUNT(CustomerID)    Country
91    Poland
SELECT MIN(CustomerID), Country FROM Customers; will return one row of min of customerid and country corresponding to the min customerid
MIN(CustomerID)    Country
1    Germany
Note : count is used more with group by

**)DISTINCT FUNCTION
SELECT DISTINCT column1,column2 FROM table_name 
This query will return all the unique combination of rows in the table with fields
column1 , column2.
SELECT DISTINCT * FROM Student;  will not fetch the rows which are equal

**)WHERE CONDITION
SELECT * FROM Customers WHERE CustomerID=1;
SELECT * FROM Customers WHERE Country='Mexico';
SQL requires single quotes around text values 
However, numeric fields should not be enclosed in quotes:
Note:
The following operators can be used in the WHERE clause:
Operator    Description
=    Equal
<>    Not equal. Note: In some versions of SQL this operator may be written as !=
>    Greater than
<    Less than
>=    Greater than or equal
<=    Less than or equal
BETWEEN    Between an inclusive range
LIKE    Search for a pattern
IN    To specify multiple possible values for a column
AND,OR,NOT
BETWEEN,NOT BETWEEN
LIKE


**)BETWEEN
Can be used with the where clause
The BETWEEN operator selects values within a given range. The values can be numbers, text, or dates.
SELECT DISTINCT EmpName FROM Employees WHERE DOB  BETWEEN ‘01/01/1960’ AND ‘31/12/1975’;
This will give error as it will consider date as varchar therefore always convert it into date and run the query
SELECT DISTINCT EmpName FROM Employees WHERE DOB  BETWEEN TO_DATE('01/01/1960','MM/DD/YYYY') and TO_DATE('31/12/1975','MM/DD/YYYY')
The BETWEEN operator is inclusive: begin and end values are included. 
SELECT * FROM Products
WHERE Price BETWEEN 10 AND 20;
Or 
SELECT * FROM Products
WHERE Price >= 10 AND Price  <= 20;
Between is similar to value>= low and value<=high
*)NOT BETWEEN 
SELECT * FROM Products
WHERE Price NOT BETWEEN 10 AND 20;
Not between is similar to value<low or value>high

**)IN
Can be used with the where clause
The IN operator allows you to specify multiple values in a WHERE clause.
The IN operator is a shorthand for multiple OR conditions.
SELECT * FROM Customers WHERE Country IN ('Germany', 'France', 'UK');
SELECT * FROM Customers WHERE Country NOT IN ('Germany', 'France', 'UK');
The following SQL statement selects all customers that are from the same countries as the suppliers:
SELECT * FROM Customers WHERE Country IN (SELECT Country FROM Suppliers);
SELECT * FROM Products WHERE (Price BETWEEN 10 AND 20) AND NOT CategoryID IN (1,2,3);

(IN statement similar to writing OR):
Eg:
SELECT * FROM Customers WHERE Country IN ('Germany', 'France', 'UK');
Or
SELECT * FROM Customers WHERE Country ='Germany' OR Country = 'France' OR Country= 'UK';
But IN is faster then OR

**)LIKE OPERATOR
Here are some examples showing different LIKE operators with '%' and '_' wildcards:

LIKE Operator    Description
WHERE CustomerName LIKE 'a%'    Finds any values that starts with "a"
WHERE CustomerName LIKE '%a'    Finds any values that ends with "a"
WHERE CustomerName LIKE '%or%'    Finds any values that have "or" in any position
WHERE CustomerName LIKE '_r%'    Finds any values that have "r" in the second position
WHERE CustomerName LIKE 'a_%_%'    Finds any values that starts with "a" and are at least 3 characters in length
WHERE ContactName LIKE 'a%o'    Finds any values that starts with "a" and ends with "o"



NOT LIKE:
SELECT * FROM Customers
WHERE CustomerName NOT LIKE 'a%';


*)ILIKE OPERATOR
Similar to like just it ignores case
SELECT * FROM Customers
WHERE CustomerName ILIKE 'a%';

Print Abc,abc where as LIKE would have just printed abc


**)WILDCARDS 
 _ % and []
[charlist] - Defines sets and ranges of characters to match
[^charlist] or [!charlist] - Defines sets and ranges of characters NOT to match
The following SQL statement selects all customers with a City starting with "a", "b", or "c":
SELECT * FROM Customers WHERE City LIKE '[a-c]%';
The following SQL statement selects all customers with a City starting with "b", "s", or "p":
SELECT * FROM Customers WHERE City LIKE '[bsp]%';
The two following SQL statements selects all customers with a City NOT starting with "b", "s", or "p":
SELECT * FROM Customers WHERE City LIKE '[!bsp]%';  or SELECT * FROM Customers WHERE City LIKE '[^bsp]%';  (! is equal to ^)
To fetch records from Student table with ADDRESS containing total of 6 characters.
SELECT * FROM Student WHERE ADDRESS LIKE '______';



**)ORDER BY CLAUSE
by default order by is ASC we have to mention for DESC
we can select any columns which are not necessary in order by :
Eg: 
SELECT CustomerName FROM Customers ORDER BY Country DESC ; 
(basically it is recommended to have columns in select and order by)

The following SQL statement selects all customers from the "Customers" table, sorted by the "Country" and the "CustomerName" column:
SELECT * FROM Customers ORDER BY Country, CustomerName;
12    Cactus Comidas para llevar        Argentina
54    Océano Atlántico Ltda.            Argentina
64    Rancho grande                    Argentina 
SELECT * FROM Customers ORDER BY Country, CustomerName DESC;  (look at how CustomerName are sorted in desc order and country will be sorted in asc order as nothing in mentioned then by default asc )
64    Rancho grande                    Argentina
54    Océano Atlántico Ltda.            Argentina
12    Cactus Comidas para llevar        Argentina
SELECT * FROM Customers ORDER BY Country DESC, CustomerName ASC; (country is desc but names are asc)(always first term after orderby will be set asc/desc and other terms will be placed accordingly)
33    GROSELLA-Restaurante    Venezuela
35    HILARIÓN-Abastos        Venezuela
46    LILA-Supermercado        Venezuela
47    LINO-Delicateses        Venezuela
SELECT * FROM Customers ORDER BY CustomerName DESC,Country; here first customer names will be grouped by in desc order and then country in asc if there r two same CustomerName.

**)NULL VALUES
How to Test for NULL Values?
It is not possible to test for NULL values with comparison operators, such as =, <, or <>.
We will have to use the IS NULL and IS NOT NULL operators instead.
Note: It is very important to understand that a NULL value is different from a zero value or a field that contains spaces. A field with a NULL value is one that has been left blank during record creation
SELECT LastName, FirstName, Address FROM Persons WHERE Address IS NULL;
SELECT LastName, FirstName, Address FROM Persons WHERE Address IS NOT NULL;

**)UPDATE
Note: Be careful when updating records in a table! Notice the WHERE clause in the UPDATE statement. The WHERE clause specifies which record(s) that should be updated. If you omit the WHERE clause, all records in the table will be updated!
UPDATE Customers
SET ContactName = 'Alfred Schmidt', City= 'Frankfurt'
WHERE CustomerID = 1;

**)DELETE
Note: Be careful when deleting records in a table! Notice the WHERE clause in the DELETE statement. The WHERE clause specifies which record(s) that should be deleted. If you omit the WHERE clause, all records in the table will be deleted!
DELETE FROM Customers
WHERE CustomerName='Alfreds Futterkiste';

**)DIFF BETWEEN TRUNCATE AND DELETE 
if using delete * from table vs truncate use truncate as performance is better
query1: "DELETE FROM Student";
query2: "DELETE * FROM Student"; both query1 and query2 are same



TRUNCATE vs DELETE
TRUNCATE
DELETE
TRUNCATE is a DDL command
DELETE is a DML command
TRUNCATE is executed using a table lock and whole table is locked for remove all records.
DELETE is executed using a row lock, each row in the table is locked for deletion.
We cannot use Where clause with TRUNCATE.
We can use where clause with DELETE to filter & delete specific records.
TRUNCATE removes all rows from a table.
The DELETE command is used to remove rows from a table based on WHERE condition.
Minimal logging in transaction log, so it is performance wise faster.
It maintain the log, so it slower than TRUNCATE.
TRUNCATE TABLE removes the data by deallocating the data pages used to store the table data and records only the page deallocations in the transaction log.
The DELETE statement removes rows one at a time and records an entry in the transaction log for each deleted row
Identify column is reset to its seed value if table contains any identity column.
Identity of column keep DELETE retain the identity
To use Truncate on a table you need at least ALTER permission on the table.
To use Delete you need DELETE permission on the table.
Truncate uses the less transaction space than Delete statement.
Delete uses the more transaction space than Truncate statement.
Truncate cannot be used with indexed views
Delete can be used with indexed views
Drop all object’s statistics and marks like High Water Mark free extents and leave the object really empty with the first extent. zero pages are left in the table
Keeps object’s statistics and all allocated space. After a DELETE statement is executed, the table can still contain empty pages.
TRUNCATE TABLE can’t activate a trigger because the operation does not log individual row deletions. When we run truncate command to remove all rows of table then it actually doesn’t removes any row, rather it deallocates the data pages. In case of Truncate triggers will not be fired because no modification takes place, we have just deallocated the data pages not deleted any row from table.
Delete activates a trigger because the operation are logged individually. When we execute Delete command, DELETE trigger will be initiated if present. Delete is a DML command and it deletes the data on row-by-row basis from a table. Which means delete is modifying the data by deleting it from the table. Triggers are fired when a DML statement executed on a table, so trigger will be fired in case of Delete command execution.


**)WHY IS TRUNCATE DDL AND DELETE DML?
TRUNCATE does an implicit commit, and cannot be rolled back (flashback aside) - most (all?) DDL operations in Oracle do this, no DML does.(truncate is not "transactional")
That same documentation notes that DELETE generates UNDO, but TRUNCATE doesn't.
(in drop table also operation cant be rollbacked)

MIN MAX AVG SUM COUNT ARE AGGREGATE FUNCTIONS
Mostly used along with group by
**)SUM AND AVERAGE
Sum and average functions of Strings results in zero
SELECT AVG(ProductName) FROM Products; retuns 0
SELECT SUM(ProductName) FROM Products; retuns 0

**)MIN AND MAX
SELECT MAX(ProductName) AS LargestPrice FROM Products;  returns Zakir     
SELECT MIN(ProductName) AS LargestPrice FROM Products; retunrs Alice 

*)ROUND
SELECT AVG(PRICE) from payment;  returns 4.987654322
To get only upto 2 decimals
SELECT ROUND(AVG(PRICE) ,2) from payment;

**)ALIAS
The following SQL statement creates two aliases, one for the CustomerName column and one for the ContactName column. Note: It requires double quotation marks or square brackets if the alias name contains spaces:
SELECT CustomerName AS Customer, ContactName AS [Contact Person] FROM Customers;
The following SQL statement creates an alias named "Address" that combine four columns (Address, PostalCode, City and Country):
SELECT CustomerName, CONCAT(Address,', ',PostalCode,', ',City,', ',Country) AS Address FROM Customers;
CustomerName    Address
Alfreds Futterkiste     Obere Str. 57, 12209 Berlin, Germany 
Ana Trujillo      Avda. de la Constitución 2222, 05021 México D.F., Mexico 
In the below example cant use as(Alias) in (Student as s) directly use (Student s)
SELECT s.NAME,sc.COURSE_ID 
FROM Student s
FULL JOIN StudentCourse sc
ON sc.ROLL_NO = s.ROLL_NO;
Note: Alias can be used after Select and not in from table_name

**)INSERT INTO
INSERT INTO Student SELECT * FROM LateralStudent;
INSERT INTO Student(ROLL_NO,NAME,Age) SELECT ROLL_NO, NAME, Age FROM LateralStudent;  (other values filled with null)
INSERT INTO Student SELECT * FROM LateralStudent WHERE Age = 18;

INSERT INTO table_name (column1, column2, column3, ...)
VALUES (value1, value2, value3, ...);

**)SELECT TOP CLAUSE
SELECT TOP clause is used to fetch limited number of rows from a database. This clause is very useful while dealing with large databases.
SELECT column1,column2 FROM table_name WHERE ROWNUM <= value; here value: number of rows to return from top
SELECT TOP 3 * FROM Customers
WHERE Country='Germany';

*)LIMIT
Limit allows u to limit the no of rows u get back after query
It goes at the end of the query
SELECT * FROM Customers
LIMIT 3;
Or
SELECT * FROM Customers
WHERE ROWNUM <= 3;
Or
SELECT TOP 3 * FROM Customers;
All 3 queries return the same result
Note: There is no difference between top and limit 
Limit works in mysql and top doesnt work
https://stackoverflow.com/questions/5668540/difference-between-top-and-limit-keyword-in-sql 

Joins more info from udemy:
https://blog.codinghorror.com/a-visual-explanation-of-sql-joins/
http://www.sql-join.com/
https://en.wikipedia.org/wiki/Join_(SQL)















**)INNER JOINS (A and B)


https://www.geeksforgeeks.org/sql-join-set-1-inner-left-right-and-full-joins/
https://www.geeksforgeeks.org/sql-join-cartesian-join-self-join/



we can also use just JOIN instead of INNER JOIN
also called as EQUIJOIN
 (A intersection B)   (output can be zero to max of A or B)
Join on 2 tables

SELECT Orders.OrderID, Customers.CustomerName FROM Orders
INNER JOIN Customers ON Orders.CustomerID = Customers.CustomerID;
Join on  three tables:
SELECT Orders.OrderID, Customers.CustomerName, Shippers.ShipperName
FROM (
(Orders INNER JOIN Customers ON Orders.CustomerID = Customers.CustomerID)
INNER JOIN Shippers ON Orders.ShipperID = Shippers.ShipperID);

We can also order by after inner using inner join
eg:
SELECT Orders.OrderID, CustomerName
FROM Orders
INNER JOIN Customers ON Orders.CustomerID = Customers.CustomerID
order by CustomerName desc;

We can also use where clause after using inner join
eg:
SELECT Orders.OrderID, CustomerName
FROM Orders
INNER JOIN Customers ON Orders.CustomerID = Customers.CustomerID
where OrderID > 100;

Or where CustomerName like ‘a%;’

We can also use group by along with order by :
Eg:
SELECT count(Orders.OrderID), Customers.CustomerName
FROM Orders
INNER JOIN Customers ON Orders.CustomerID = Customers.CustomerID
where Orders.OrderID > 10300
group by Customers.CustomerName
order by Customers.CustomerName desc;



Note : in select statements its not necessary to write table_name.column_name we can directly write column_name if the column_name are unique but  table_name.column_name is preferred.

**)LEFT JOIN (Full A)
(LEFT JOIN is also known as LEFT OUTER JOIN)  (output can be A or max A+B)
SELECT Customers.CustomerName, Orders.OrderID
FROM Customers
LEFT JOIN Orders ON Customers.CustomerID = Orders.CustomerID
ORDER BY Customers.CustomerName;

**)LEFT JOIN WITH WHERE CLAUSE(only A)




**)RIGHT JOIN
(RIGHT JOIN is also known as RIGHT OUTER JOIN)  (output can be A or max A+B)
SELECT Customers.CustomerName, Orders.OrderID
FROM Customers
RIGHT JOIN Orders ON Customers.CustomerID = Orders.CustomerID
ORDER BY Customers.CustomerName;














**)FULL JOIN

also called as full outer join
SELECT Student.NAME,StudentCourse.COURSE_ID 
FROM Student
FULL JOIN StudentCourse 
ON StudentCourse.ROLL_NO = Student.ROLL_NO;
**)FULL JOIN WITH WHERE:


**)CARTESIAN JOINS
CARTESIAN JOIN: The CARTESIAN JOIN is also known as CROSS JOIN. In a CARTESIAN JOIN there is a join for each row of one table to every row of another table. This usually happens when the matching column or WHERE condition is not specified.
In the absence of a WHERE condition the CARTESIAN JOIN will behave like a CARTESIAN PRODUCT . i.e., the number of rows in the result-set is the product of the number of rows of the two tables.
In the presence of WHERE condition this JOIN will function like a INNER JOIN.
Generally speaking, Cross join is similar to an inner join where the join-condition will always evaluate to True
SELECT Student.NAME, Student.AGE, StudentCourse.COURSE_ID
FROM Student
CROSS JOIN StudentCourse;

the below query is also cross join
SELECT  ID, NAME, AMOUNT, DATE
   FROM CUSTOMERS, ORDERS;

**)SELF JOIN
As the name signifies, in SELF JOIN a table is joined to itself. That is, each row of the table is joined with itself and all other rows depending on some conditions. In other words we can say that it is a join between two copies of the same table
SELECT a.ROLL_NO , b.NAME
FROM Student a, Student b
WHERE a.ROLL_NO < b.ROLL_NO;

**)UNION CLAUSE
union returns A+B
The Union Clause is used to combine two separate select statements and produce the result set as a union of both the select statements.
NOTE:
The fields to be used in both the select statements must be in same order, same number and same data type.
The Union clause produces distinct values in the result set, to fetch the duplicate values too UNION ALL must be used instead of just UNION.
To fetch distinct ROLL_NO from Student and Student_Details table.
SELECT ROLL_NO FROM Student UNION SELECT ROLL_NO FROM Student_Details; 
To fetch ROLL_NO from Student and Student_Details table including duplicate values.
SELECT ROLL_NO FROM Student UNION ALL SELECT ROLL_NO FROM Student_Details; 
_To fetch ROLL_NO , NAME from Student table WHERE ROLL_NO is greater than 3 and ROLL_NO , Branch from Student_Details table WHERE ROLL_NO is less than 3 , including duplicate values and finally sorting the data by ROLL_NO.
SELECT ROLL_NO,NAME FROM Student WHERE ROLL_NO>3 
UNION ALL
SELECT ROLL_NO,Branch FROM Student_Details WHERE ROLL_NO<3
ORDER BY 1; 
Note:The column names in both the select statements can be different but the
 data type must be same.And in the result set the name of column used in the first
 select statement will appear. 
 
To sort the rows in the combined result set use order by.
We often use union to combine data from similar tables that are not perfectly normalised.

Eg:if we have 2 tables with same columns and data types but created in diff years and we want to merge the table and count all the customerID(just assume customerID as OrderId) based on customerName:

select customerName,count(CustomerID) from (SELECT * FROM Customers2019 union all select * from customers2018)
group by customerName
order by customerName desc


**)GROUP BY
The GROUP BY statement is often used with aggregate functions (COUNT, MAX, MIN, SUM, AVG,COUNT) to group the result-set by one or more columns.
Eg:
-Calculating the sum of the items
-count the number of items in the groups
SELECT column1 ,aggregate function(column2) from table_name
group by column1
Whatever column is there in the select statement should be there in group by.
But if there is column  in group by then it may or may not be in select statement.
SELECT COUNT(CustomerID), Country FROM Customers GROUP BY Country;
Or
SELECT COUNT(*), Country FROM Customers GROUP BY Country;

COUNT(CustomerID)    Country
3    Argentina
12    Austria
2    Belgium
SELECT COUNT(CustomerID), Country FROM Customers;   (returns only one record)
COUNT(CustomerID)    Country
91    Poland
SELECT COUNT(CustomerID), Country FROM Customers GROUP BY Country ORDER BY COUNT(CustomerID) DESC;
COUNT(CustomerID)    Country
13    USA
11    France
11    Germany
Eg:
select sum(loan_amount),branch_name from loan_application group by branch_name;
+------------------+-------------+
| sum(loan_amount) | branch_name |
+------------------+-------------+
|     4329000.0000 | AUTOMONY    |
|     7757000.0000 | PUNE        |
+------------------+-------------+

select sum(loan_amount),emi_rate,branch_name from loan_application group by branch_name,emi_rate;
+------------------+----------+-------------+
| sum(loan_amount) | emi_rate | branch_name |
+------------------+----------+-------------+
|      329000.0000 |   15.010 | AUTOMONY    |
|     1700000.0000 |   17.000 | AUTOMONY    |
|     1500000.0000 |   17.010 | AUTOMONY    |
|      800000.0000 |   20.060 | AUTOMONY    |
|      500000.0000 |   17.300 | PUNE        |
|      225000.0000 |   17.750 | PUNE      

select emi_rate,branch_name,count(*) from loan_application group by branch_name,emi_rate;
+----------+-------------+----------+
| emi_rate | branch_name | count(*) |
+----------+-------------+----------+
|   15.010 | AUTOMONY    |        1 |
|   17.000 | AUTOMONY    |        3 |
|   17.010 | AUTOMONY    |        1 |
|   20.060 | AUTOMONY    |        1 |
|   17.300 | PUNE        |        1 |

select loan_amount,count(*) from loan_application group by loan_amount;
+--------------+----------+
| loan_amount  | count(*) |
+--------------+----------+
|  200000.0000 |        1 |
|  225000.0000 |        1 |
|  329000.0000 |        1 |
|  440000.0000 |        1 |
|  456000.0000 |        1 |
|  500000.0000 |        1 |
|  520000.0000 |        1 |
|  700000.0000 |        1 |
|  800000.0000 |        2 |

Here order by will be based on columns of the output of group by else error will be thrown
select loan_amount,count(*) from loan_application group by loan_amount order by loan_amount;
+--------------+----------+
| loan_amount  | count(*) |
+--------------+----------+
|  200000.0000 |        1 |
|  225000.0000 |        1 |
|  329000.0000 |        1 |
|  440000.0000 |        1 |
|  456000.0000 |        1 |
|  500000.0000 |        1 |
|  520000.0000 |        1 |
|  700000.0000 |        1 |

Find the top 2 branches based on loan amount:(note that order by mein it is sum(loan_amount) and not just loan_amount)
Just remember we can add those columns in order by that are in the select statement
Select branch_name,sum(loan_amount) from loan_application group by branch_name order by sum(loan_amount) limit 2;
+-------------+------------------+
| branch_name | sum(loan_amount) |
+-------------+------------------+
| AUTOMONY    |     4329000.0000 |
| PUNE        |     7757000.0000 |
+-------------+------------------+

VVIMP (difference between having and group by):




**)HAVING
The HAVING clause was added to SQL because the WHERE keyword could not be used with aggregate functions.
That is we cant use where sum(amount) > 400
Bcaz where condition is applied before group by and by that time it wouldn't have calculated the aggregate functions,
But since having is executed after group by is executed that is having works on the output of the group by statement and thus we can apply aggregate functions over there.
Also note order by or limit statements have to be the last in the list
Even after having clause or else it will throw error.
Eg:
Select branch_name,sum(loan_amount) from loan_application group by branch_name having sum(loan_amount) > 100000 order by sum(loan_amount) desc;
+-------------+------------------+
| branch_name | sum(loan_amount) |
+-------------+------------------+
| PUNE        |     7757000.0000 |
| AUTOMONY    |     4329000.0000 |
+-------------+------------------+



Eg of having:
SELECT COUNT(CustomerID), Country
FROM Customers
GROUP BY Country
HAVING COUNT(CustomerID) > 5;

Eg of having and where:
Select rating,AVG(rental_rate) from film 
Where rating in (‘A’,’B’,’C’)
Group by rating
Having AVG(rental_rate) < 3;

In having clause we have can diff aggregate functions from the one used in the select statement.

**)HAVING VS WHERE CLAUSE?
The difference between the having and where clause in SQL is that the where clause cannot be used with aggregates(COUNT,MIN,MAX,AVG,SUM), but the having clause can.
Note:  It is not a predefined rule but  in a good number of the SQL queries, we use WHERE prior to GROUP BY and HAVING after GROUP BY. The Where clause acts as a pre filter where as Having as a post filter.
The HAVING Clause enables you to specify conditions that filter which group results appear in the results.
The WHERE clause places conditions on the selected columns, whereas the HAVING clause places conditions on groups created by the GROUP BY clause.
SELECT COUNT(CustomerID), Country
FROM Customers
GROUP BY Country
HAVING COUNT(CustomerID) > 5;

SELECT COUNT(CustomerID), Country
FROM Customers
GROUP BY Country
HAVING COUNT(CustomerID) > 5
ORDER BY COUNT(CustomerID) DESC;

**)MIXTURE QUERY
SELECT Employees.LastName, COUNT(Orders.OrderID) AS NumberOfOrders
FROM Orders
INNER JOIN Employees ON Orders.EmployeeID = Employees.EmployeeID
WHERE LastName = 'Davolio' OR LastName = 'Fuller'
GROUP BY LastName
HAVING COUNT(Orders.OrderID) > 25;

**)SUB QUERY - query inside query
To find rental rate higher then average rental rate
Select title , rental_rate from film
Where rental_rate > (select avg(rental_rate) from film);

One more eg:
Select film_id,title 
From film where film_id in
(select inventory.film_id from rental INNER JOIN on inventory.inventory_id = rental.inventory_id where return_date between ‘2005-05-29’ AND ‘2005-05-30’ )

**)EXISTS OPERATOR
The EXISTS operator is used to test for the existence of any record in a subquery.
The EXISTS operator returns true if the subquery returns one or more records.
The below query will return all the SupplierName based on the condition after exists and zero if no rows returned
SELECT SupplierName
FROM Suppliers
WHERE EXISTS (SELECT ProductName FROM Products WHERE SupplierId = Suppliers.supplierId AND Price < 20);

**)ANY and ALL OPERATORS
The ANY and ALL operators are used with a WHERE or HAVING clause.
The ANY operator returns true if any of the subquery values meet the condition.
The ALL operator returns true if all of the subquery values meet the condition.
Note: The operator must be a standard comparison operator (=, <>, !=, >, >=, <, or <=).
SELECT column_name(s)
FROM table_name
WHERE column_name operator ALL
(SELECT column_name FROM table_name WHERE condition);

SELECT column_name(s)
FROM table_name
WHERE column_name operator ANY
(SELECT column_name FROM table_name WHERE condition);

**)SELECT INTO
The SELECT INTO statement copies data from one table into a new table.
SELECT *
INTO newtable [IN externaldb]
FROM oldtable
WHERE condition;



The following SQL statement creates a backup copy of Customers:
SELECT * INTO CustomersBackup2017
FROM Customers;

**)INSERT INTO SELECT
INSERT INTO table2
SELECT * FROM table1
WHERE condition;

INSERT INTO table2 (column1, column2, column3, ...)
SELECT column1, column2, column3, ...
FROM table1
WHERE condition;

**)IFNULL(), ISNULL(), COALESCE(), and NVL()
SELECT ProductName, UnitPrice * (UnitsInStock + UnitsOnOrder) FROM Products; In the example if any of the "UnitsOnOrder" values are NULL, the result will be NULL.
SELECT ProductName, UnitPrice * (UnitsInStock + IFNULL(UnitsOnOrder, 0)) FROM Products
SELECT ProductName, UnitPrice * (UnitsInStock + COALESCE(UnitsOnOrder, 0)) FROM Products
SELECT ProductName, UnitPrice * (UnitsInStock + ISNULL(UnitsOnOrder, 0)) FROM Products
The Oracle NVL() function achieves the same result:
SELECT ProductName, UnitPrice * (UnitsInStock + NVL(UnitsOnOrder, 0)) FROM Products

**)SQL COMMENTS
--Select all:
SELECT * FROM Customers;
Multi line comments
/*Select all the columns
of all the records
in the Customers table:*/
SELECT * FROM Customers

**)GETDATE FUNCTION
Select GetDate() from Dual;
(here in Oracle DB always Select GetDate() will not work it always require a from statement hence we add from dual)
SQL constraints are used to specify rules for data in a table.
 
Difference between primary key and unique constraint?

The key thing to remember is that they help to keep data integrity in check. Unique key ensures that no duplicate values are inserted in the database, while a primary and foreign key is responsible for maintaining referential integrity.
1) Unique key in a table can be null, at-least one but the primary key cannot be null in any table in a relational database like MySQL, Oracle etc.
2) The primary key can be a combination of more than one unique keys in the same table.
3) There can be only one primary key per table in relation database e.g. MySQL, Oracle or Sybase but there can be more than one unique key per table.
4) The unique key is represented using unique constraint while a primary key is created using primary key constraint in any table and it's automatically got unique constraint
5) Many database engines automatically put clustered index on the primary key and since you can only have one clustered index per table, it's not available to any other unique key at same time


**)NOT NULL CONSTRAINTS
to modify a column as not null:
ALTER TABLE CUSTOMERS
   MODIFY SALARY  DECIMAL (18, 2) NOT NULL;

**)DEFAULT CONSTRAINTS
The DEFAULT constraint provides a default value to a column when the INSERT INTO statement does not provide a specific value.
CREATE TABLE CUSTOMERS(
   ID   INT              NOT NULL,
   AGE  INT              NOT NULL,
   SALARY   DECIMAL (18, 2) DEFAULT 5000.00,       
   PRIMARY KEY (ID)
);
Modify Default Constraint
ALTER TABLE CUSTOMERS
MODIFY SALARY  DECIMAL (18, 2) DEFAULT 5000.00; 

Drop Default Constraint
ALTER TABLE CUSTOMERS
   ALTER COLUMN SALARY DROP DEFAULT;

**)UNIQUE CONSTRAINTS
The UNIQUE Constraint prevents two records from having identical values in a column. In the CUSTOMERS table, for example, you might want to prevent two or more people from having an identical age.
here in the below table age can be left blank in multiple cases it doesnt throw any error  (unique can have multiple null values) (better to define it as NOT NULL UNIQUE)
CREATE TABLE CUSTOMERS(
   ID   INT              NOT NULL,
   NAME VARCHAR (20)     NOT NULL,
   AGE  INT              UNIQUE,
   ADDRESS  CHAR (25) ,
   SALARY   DECIMAL (18, 2),       
   PRIMARY KEY (ID)
);

ALTER TABLE CUSTOMERS
   MODIFY AGE INT NOT NULL UNIQUE;

You can also use the following syntax, which supports naming the constraint in multiple columns as well.
ALTER TABLE CUSTOMERS
   ADD CONSTRAINT myUniqueConstraint UNIQUE(AGE, SALARY); 
   
ALTER TABLE CUSTOMERS
   DROP CONSTRAINT myUniqueConstraint;   


**)PRIMARY KEY  (unique me ek null allowed hai but primary cant be null)
A primary key is a field in a table which uniquely identifies each row/record in a database table. Primary keys must contain unique values. A primary key column cannot have NULL values.
A table can have only one primary key, which may consist of single or multiple fields. When multiple fields are used as a primary key, they are called a composite key.
If a table has a primary key defined on any field(s), then you cannot have two records having the same value of that field(s).

CREATE TABLE CUSTOMERS(
   ID   INT              NOT NULL,
   NAME VARCHAR (20)     NOT NULL,
   AGE  INT              NOT NULL,
   ADDRESS  CHAR (25) ,
   SALARY   DECIMAL (18, 2),       
   PRIMARY KEY (ID)
);

ALTER TABLE CUSTOMER ADD PRIMARY KEY (ID);

For defining a PRIMARY KEY constraint on multiple columns, use the SQL syntax given below.(plz note that if u defining primary key it has to be not nullable always bcaz even if u dont mention not null and try to add null value in the column defined as primary key u would error)
CREATE TABLE CUSTOMERS(
   ID   INT              NOT NULL,
   NAME VARCHAR (20)     ,
   AGE  INT              NOT NULL,
   ADDRESS  CHAR (25) ,
   SALARY   DECIMAL (18, 2),        
   PRIMARY KEY (ID, NAME)
);
ALTER TABLE CUSTOMERS 
   ADD CONSTRAINT PK_CUSTID PRIMARY KEY (ID, NAME);
   
ALTER TABLE CUSTOMERS DROP PRIMARY KEY ;

**)FOREIGN KEY
A foreign key is a key used to link two tables together. This is sometimes also called as a referencing key.
A Foreign Key is a column or a combination of columns whose values match a Primary Key in a different table.
The relationship between 2 tables matches the Primary Key in one of the tables with a Foreign Key in the second table.
CREATE TABLE CUSTOMERS(
   ID   INT              NOT NULL,
   NAME VARCHAR (20)     NOT NULL,
   AGE  INT              NOT NULL,
   ADDRESS  CHAR (25) ,
   SALARY   DECIMAL (18, 2),       
   PRIMARY KEY (ID)
);
CREATE TABLE ORDERS (
   ID          INT        NOT NULL,
   DATE        DATETIME, 
   CUSTOMER_ID INT references CUSTOMERS(ID),
   AMOUNT     double,
   PRIMARY KEY (ID)
);

If the ORDERS table has already been created and the foreign key has not yet been set, the use the syntax for specifying a foreign key by altering a table.
ALTER TABLE ORDERS 
   ADD FOREIGN KEY (Customer_ID) REFERENCES CUSTOMERS (ID);
   
ALTER TABLE ORDERS
   DROP FOREIGN KEY;
   
**)CHECK CONSTRAINT
The CHECK Constraint enables a condition to check the value being entered into a record. If the condition evaluates to false, the record violates the constraint and isn't entered the table.
For example, the following program creates a new table called CUSTOMERS and adds five columns. Here, we add a CHECK with AGE column, so that you cannot have any CUSTOMER who is below 18 years.
CREATE TABLE CUSTOMERS(
   ID   INT              NOT NULL,
   NAME VARCHAR (20)     NOT NULL,
   AGE  INT              NOT NULL CHECK (AGE >= 18),
   ADDRESS  CHAR (25) ,
   SALARY   DECIMAL (18, 2),       
   PRIMARY KEY (ID)
);
ALTER TABLE CUSTOMERS
   MODIFY AGE INT NOT NULL CHECK (AGE >= 18 );

You can also use the following syntax, which supports naming the constraint in multiple columns as well −
ALTER TABLE CUSTOMERS
   ADD CONSTRAINT myCheckConstraint CHECK(AGE >= 18);

ALTER TABLE CUSTOMERS
   DROP CONSTRAINT myCheckConstraint;
   
**)INDEX CONSTRAINT
The INDEX is used to create and retrieve data from the database very quickly. An Index can be created by using a single or group of columns in a table. When the index is created, it is assigned a ROWID for each row before it sorts out the data.
Proper indexes are good for performance in large databases, but you need to be careful while creating an index. A Selection of fields depends on what you are using in your SQL queries.

you can create an index on a single or multiple columns using the syntax given below.
CREATE INDEX index_name
   ON table_name ( column1, column2.....);
CREATE INDEX idx_age
   ON CUSTOMERS ( AGE );

ALTER TABLE CUSTOMERS
   DROP INDEX idx_age;
   
**)WHEN SHOULD INDEXES BE AVOIDED?
Although indexes are intended to enhance a database's performance, there are times when they should be avoided.
The following guidelines indicate when the use of an index should be reconsidered.
Indexes should not be used on small tables.
Tables that have frequent, large batch updates or insert operations.
Indexes should not be used on columns that contain a high number of NULL values.
Columns that are frequently manipulated should not be indexed.

**)TYPES OF INDEX
Single-Column Indexes
A single-column index is created based on only one table column. The basic syntax is as follows.
CREATE INDEX index_name
ON table_name (column_name);

Unique Indexes
Unique indexes are used not only for performance, but also for data integrity. A unique index does not allow any duplicate values to be inserted into the table. The basic syntax is as follows.
CREATE UNIQUE INDEX index_name
on table_name (column_name);

Composite Indexes
A composite index is an index on two or more columns of a table. Its basic syntax is as follows.
CREATE INDEX index_name
on table_name (column1, column2);

Whether to create a single-column index or a composite index, take into consideration the column(s) that you may use very frequently in a query's WHERE clause as filter conditions.

Should there be only one column used, a single-column index should be the choice. Should there be two or more columns that are frequently used in the WHERE clause as filters, the composite index would be the best choice.

Implicit Indexes
Implicit indexes are indexes that are automatically created by the database server when an object is created. Indexes are automatically created for primary key constraints and unique constraints.
https://www.red-gate.com/simple-talk/sql/learn-sql-server/sql-server-index-basics/


**)ALTER TABLE
The basic syntax of an ALTER TABLE command to add a New Column in an existing table is as follows.
ALTER TABLE table_name ADD column_name datatype;

The basic syntax of an ALTER TABLE command to DROP COLUMN in an existing table is as follows.
ALTER TABLE table_name DROP COLUMN column_name;

The basic syntax of an ALTER TABLE command to change the DATA TYPE of a column in a table is as follows.
ALTER TABLE table_name MODIFY COLUMN column_name datatype;

The basic syntax of an ALTER TABLE command to add a NOT NULL constraint to a column in a table is as follows.
ALTER TABLE table_name MODIFY column_name datatype NOT NULL;

The basic syntax of ALTER TABLE to ADD UNIQUE CONSTRAINT to a table is as follows.
ALTER TABLE table_name 
ADD CONSTRAINT MyUniqueConstraint UNIQUE(column1, column2...);

The basic syntax of an ALTER TABLE command to ADD CHECK CONSTRAINT to a table is as follows.
ALTER TABLE table_name 
ADD CONSTRAINT MyUniqueConstraint CHECK (CONDITION);

The basic syntax of an ALTER TABLE command to ADD PRIMARY KEY constraint to a table is as follows.
ALTER TABLE table_name 
ADD CONSTRAINT MyPrimaryKey PRIMARY KEY (column1, column2...);

The basic syntax of an ALTER TABLE command to DROP CONSTRAINT from a table is as follows.
ALTER TABLE table_name 
DROP CONSTRAINT MyUniqueConstraint;

The basic syntax of an ALTER TABLE command to DROP PRIMARY KEY constraint from a table is as follows.
ALTER TABLE table_name 
DROP CONSTRAINT MyPrimaryKey;

**)SQL VIEWS
A view is nothing more than a SQL statement that is stored in the database with an associated name. A view is actually a composition of a table in the form of a predefined SQL query.
A view can contain all rows of a table or select rows from a table. A view can be created from one or many tables which depends on the written SQL query to create a view.
Views, which are a type of virtual tables allow users to do the following −
Structure data in a way that users or classes of users find natural or intuitive.
Restrict access to the data in such a way that a user can see and (sometimes) modify exactly what they need and no more.
Summarize data from various tables which can be used to generate reports.

The basic CREATE VIEW syntax is as follows −
CREATE VIEW view_name AS
SELECT column1, column2.....
FROM table_name
WHERE [condition];
You can include multiple tables in your SELECT statement in a similar way as you use them in a normal SQL SELECT query.

CREATE VIEW CUSTOMERS_VIEW AS
SELECT name, age
FROM  CUSTOMERS;
Now, you can query CUSTOMERS_VIEW in a similar way as you query an actual table. Following is an example for the same.
SELECT * FROM CUSTOMERS_VIEW;

The WITH CHECK OPTION
The WITH CHECK OPTION is a CREATE VIEW statement option. The purpose of the WITH CHECK OPTION is to ensure that all UPDATE and INSERTs satisfy the condition(s) in the view definition.
If they do not satisfy the condition(s), the UPDATE or INSERT returns an error.
The following code block has an example of creating same view CUSTOMERS_VIEW with the WITH CHECK OPTION.
CREATE VIEW CUSTOMERS_VIEW AS
SELECT name, age
FROM  CUSTOMERS
WHERE age IS NOT NULL
WITH CHECK OPTION;
The WITH CHECK OPTION in this case should deny the entry of any NULL values in the view's AGE column, because the view is defined by data that does not have a NULL value in the AGE column.

Updating a View
A view can be updated under certain conditions which are given below −
The SELECT clause may not contain the keyword DISTINCT.
The SELECT clause may not contain summary functions.
The SELECT clause may not contain set functions.
The SELECT clause may not contain set operators.
The SELECT clause may not contain an ORDER BY clause.
The FROM clause may not contain multiple tables.
The WHERE clause may not contain subqueries.
The query may not contain GROUP BY or HAVING.
Calculated columns may not be updated.
All NOT NULL columns from the base table must be included in the view in order for the INSERT query to function.
So, if a view satisfies all the above-mentioned rules then you can update that view. The following code block has an example to update the age of Ramesh.
SQL > UPDATE CUSTOMERS_VIEW
   SET AGE = 35
   WHERE name = 'Ramesh';
This would ultimately update the base table CUSTOMERS and the same would reflect in the view itself.

Inserting Rows into a View
Rows of data can be inserted into a view. The same rules that apply to the UPDATE command also apply to the INSERT command.
Here, we cannot insert rows in the CUSTOMERS_VIEW because we have not included all the NOT NULL columns in this view, otherwise you can insert rows in a view in a similar way as you insert them in a table.

Deleting Rows into a View
Rows of data can be deleted from a view. The same rules that apply to the UPDATE and INSERT commands apply to the DELETE command.
Following is an example to delete a record having AGE = 22.
SQL > DELETE FROM CUSTOMERS_VIEW
   WHERE age = 22;
   
Dropping Views
DROP VIEW view_name;

**)TRANSACTION
A transaction is a unit of work that is performed against a database. Transactions are units or sequences of work accomplished in a logical order, whether in a manual fashion by a user or automatically by some sort of a database program.
A transaction is the propagation of one or more changes to the database. For example, if you are creating a record or updating a record or deleting a record from the table, then you are performing a transaction on that table. It is important to control these transactions to ensure the data integrity and to handle database errors.
Practically, you will club many SQL queries into a group and you will execute all of them together as a part of a transaction.

Properties of Transactions
Transactions have the following four standard properties, usually referred to by the acronym ACID.
A stands for Atomicity, Atom is considered to be smallest particle which can not be broken into further pieces.database transaction has to be atomic means either all steps of transaction completes or none of them.
C stands for Consistency, transaction must leave database in consistent state even if it succeed or rollback.
I is for Isolation
Two database transactions happening at same time should not affect each other and has consistent view of database. This is achieved by using isolation levels in database.
D stands for Durability
Data has to be persisted successfully in database once transaction completed successfully and it has to be saved from power outage or other threats. This is achieved by saving data related to transaction in more than one places along with database.


Read more: http://javarevisited.blogspot.com/2011/11/database-transaction-tutorial-example.html#ixzz57kJaNc5L

Transaction Control
The following commands are used to control transactions.
COMMIT − to save the changes.
ROLLBACK − to roll back the changes.
SAVEPOINT − creates points within the groups of transactions in which to ROLLBACK.
SET TRANSACTION − Places a name on a transaction.

Transactional Control Commands
Transactional control commands are only used with the DML Commands such as - INSERT, UPDATE and DELETE only. They cannot be used while creating tables or dropping them because these operations are automatically committed in the database.

The COMMIT Command
The COMMIT command is the transactional command used to save changes invoked by a transaction to the database.
The COMMIT command is the transactional command used to save changes invoked by a transaction to the database. The COMMIT command saves all the transactions to the database
since the last COMMIT or ROLLBACK command.
The syntax for the COMMIT command is as follows.
COMMIT;
More Read here:
https://www.tutorialspoint.com/sql/sql-transactions.htm

**)MERGE QUERY
http://www.dba-oracle.com/oracle_tips_rittman_merge.htm 









**)Find nth highest salary:
Using Top Keyword :(specify N with a number)
 SELECT TOP 1 salary
    FROM (
          SELECT DISTINCT TOP N salary
          FROM employee
          ORDER BY salary DESC
          ) a
    ORDER BY salary

**)For max salary :SELECT name, MAX(salary) as salary FROM employee 

**)For second highest salary:
SELECT name, MAX(salary) AS salary
  FROM employee
 WHERE salary < (SELECT MAX(salary)
                 FROM employee);




**)NORMALIZATION
Database normalization is the process of organizing the attributes of the database to reduce or eliminate data redundancy (having the same data but at different places) .
Problems because of data redundancy
Data redundancy unnecessarily increases the size of the database as the same data is repeated in many places. Inconsistency problems also arise during insert, delete and update operations.



Read definition and its disadvantages:
https://www.essentialsql.com/get-ready-to-learn-sql-database-normalization-explained-in-simple-english/ 
1NF and 2NF:
https://www.guru99.com/database-normalization.html
3NF:
https://www.essentialsql.com/get-ready-to-learn-sql-11-database-third-normal-form-explained-in-simple-english/ 

Examples are good
https://www.javatpoint.com/dbms-normalization
https://www.tutorialspoint.com/dbms/database_normalization 

**)INDEXING
https://www.red-gate.com/simple-talk/sql/learn-sql-server/sql-server-index-basics/

**)partitioning 


**)Important questions
http://www.java67.com/2013/04/10-frequently-asked-sql-query-interview-questions-answers-database.html

https://www.geeksforgeeks.org/commonly-asked-dbms-interview-questions/
https://www.geeksforgeeks.org/commonly-asked-dbms-interview-questions-set-2/




Random Questions and Soln:
Questions:
How can you retrieve all the information from the cd.facilities table?
You want to print out a list of all of the facilities and their cost to members. How would you retrieve a list of only facility names and costs?
How can you produce a list of facilities that charge a fee to members?
How can you produce a list of facilities that charge a fee to members, and that fee is less than 1/50th of the monthly maintenance cost? Return the facid, facility name, member cost, and monthly maintenance of the facilities in question.
How can you produce a list of all facilities with the word 'Tennis' in their name?
How can you retrieve the details of facilities with ID 1 and 5? Try to do it without using the OR operator.
How can you produce a list of members who joined after the start of September 2012? Return the memid, surname, firstname, and joindate of the members in question.
How can you produce an ordered list of the first 10 surnames in the members table? The list must not contain duplicates.
You'd like to get the signup date of your last member. How can you retrieve this information?
Produce a count of the number of facilities that have a cost to guests of 10 or more.
Skip this one, no question for #11.
Produce a list of the total number of slots booked per facility in the month of September 2012. Produce an output table consisting of facility id and slots, sorted by the number of slots.
Produce a list of facilities with more than 1000 slots booked. Produce an output table consisting of facility id and total slots, sorted by facility id.
How can you produce a list of the start times for bookings for tennis courts, for the date '2012-09-21'? Return a list of start time and facility name pairings, ordered by the time.
How can you produce a list of the start times for bookings by members named 'David Farrell'?

Solutions:
1. select * from cd.facilities; 
2. select name, membercost from cd.facilities;
3. select * from cd.facilities where membercost > 0;
4. select facid, name, membercost, monthlymaintenance from cd.facilities where membercost > 0 and (membercost < monthlymaintenance/50.0);
5. select * from cd.facilities where name like '%Tennis%';
6. select * from cd.facilities where facid in (1,5);
7. select memid, surname, firstname, joindate from cd.members where joindate >= '2012-09-01';
8. select distinct surname from cd.members order by surname limit 10;
9. select max(joindate) as latest from cd.members;
10. select count(*) from cd.facilities where guestcost >= 10;
11. Skip this one.
12. select facid, sum(slots) as "Total Slots" from cd.bookings where starttime >= '2012-09-01' and starttime < '2012-10-01' group by facid order by sum(slots);
13. select facid, sum(slots) as "Total Slots" from cd.bookings group by facid having sum(slots) > 1000 order by facid;
14. select bks.starttime as start, facs.name as name from cd.facilities facs inner join cd.bookings bks on facs.facid = bks.facid where facs.facid in (0,1) and bks.starttime >= '2012-09-21' and bks.starttime < '2012-09-22' order by bks.starttime;
15. select bks.starttime from cd.bookings bks inner join cd.members mems on mems.memid = bks.memid where mems.firstname='David' and mems.surname='Farrell';


