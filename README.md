# SQL_For-_Beginners_Preparation_Complete

                                                                                            SQL Commands

**DDL(Data Definition Language)**      **DML(Data Manipulation Language)**       **DCL(Data Control Language)**    **TCL(Transaction Control Language)**      **Constraint**

* Create                                    * Select                                   * Grant                          * Commit                                  * Primary key
* Alter                                     * Insert                                   * Revoke                         * RollBack                                * Foreign key
* Drop                                      * Update                                                                    * Savepoit                                * Check
* Truncate                                  * Delete                                                                                                              * Unique
* Rename                                                                                                                                                          * Default
                                                                                                                                                                  * Not Null
                                                                                                                                                                   


                                                                                            


## Create tabel in SQL With Excution | Oracle Live

   
Command :1 

CREATE TABLE emp
(
    id int,
    name VARCHAR(20),
    salary NUMBER(10)

);

Table EMP created.

Elapsed: 00:00:00.012




desc emp;

Name   Null? Type         
------ ----- ------------ 
ID           NUMBER(38)   
NAME         VARCHAR2(20) 
SALARY       NUMBER(10)   



Command :2

CREATE TABLE employee_detail
(
    id int,
    name VARCHAR(20),
    address NUMBER(10)

);

Table EMPLOYEE_DETAIL created.

Elapsed: 00:00:00.010




desc employee_detail;

Name    Null? Type         
------- ----- ------------ 
ID            NUMBER(38)   
NAME          VARCHAR2(20) 
ADDRESS       NUMBER(10)   


## ALTER Command (DDL) in SQL with Implementation on ORACLE


CREATE TABLE employee
(
    id INT,
    name varchar(10)
)

Table EMPLOYEE created.




ALTER TABLE employee add address VARCHAR(10);

Table EMPLOYEE altered.

desc employee;

Name    Null? Type         
------- ----- ------------ 
ID            NUMBER(38)   
NAME          VARCHAR2(10) 
ADDRESS       VARCHAR2(10) 






ALTER TABLE employee DROP COLUMN address;

Table EMPLOYEE altered.


Name Null? Type         
---- ----- ------------ 
ID         NUMBER(38)   
NAME       VARCHAR2(10) 






ALTER TABLE employee MODIFY id VARCHAR(10);

Table EMPLOYEE altered.

Name Null? Type         
---- ----- ------------ 
ID         VARCHAR2(10) 
NAME       VARCHAR2(10) 






ALTER TABLE employee rename COLUMN id to Roll_No ;

Table EMPLOYEE altered.

SQL> desc employee

Name    Null? Type         
------- ----- ------------ 
ROLL_NO       VARCHAR2(20) 
NAME          VARCHAR2(10) 





SQL> ALTER TABLE employee Rename to emp;

Table EMPLOYEE altered.

SQL> desc emp

Name    Null? Type         
------- ----- ------------ 
ROLL_NO       VARCHAR2(20) 
NAME          VARCHAR2(10) 




ALTER TABLE emp add PRIMARY KEY (Roll_No);
Table EMP altered



SQL> desc emp

Name    Null?    Type         
------- -------- ------------ 
ROLL_NO NOT NULL VARCHAR2(20) 
NAME             VARCHAR2(10) 


                                
  **Difference between Alter and Update In SQL**

  
  **Alter**                                                                **Update**
* DDL Command                                                              * DML Command
* Structur Change                                                          * Data Change
* Column Add                                                               * 
* Column Delete
* Data type change.
* Column/Table name Change
  
   **Difference between Delete, Drop and Truncate In SQL**

**Delete**                                                                **Drop**                                                                      **Truncate**

* DML Command                                                           * DDL                                                                            *DDL
* Table Delete( Row Delete)                                             * Drop Table(All schema /structure drop )                                        * Table Delete( Row Delete)
  Ex.. Delete from table_name                                            Ex ..Drop table table_name;                                                      Ex .. Truncate table_name
* Desc Table_name                                                       * Desc Table_name                                                                *  Desc Table_name
   Ex ... Column show                                                         Ex ..Error ( Nothing (denger command) access DBA Database Admin)               Ex .. Column Show /Truncate No Show                   * Delete One Time One by One Row Delete..                                                                                                                 * Truncate One Time All Row Delete..
* Rollback Working                                                                                                                                        * Roll back not Possible (log not create)
* Slower                                                                                                                                                  * Faster

Exmple:                                                                   Example:                                                                                    Example

DELETE FROM EMP_DEMO WHERE E_ID = 1;                                    DROP TABLE Emp_demo;
SELECT * FROM EMP_DEMO                                                 SELECT * FROM EMP_DEMO                                                                       TRUNCATE TABLE Emp_demo;
                                                                                                                                                                     SELECT * FROM EMP_DEMO;



  **Constraints IN SQL**
  
  * Unque
  * Not Null
  * Primary key = Unque + Not Null
  * Check Constrants
  * Foreign key
  * Default


**SQL Queries and Subqueries**

CREATE TABLE Emp_demo (
    E_id INT,
    E_name VARCHAR(30),
    Dept VARCHAR(20),
    Salary INT
)


INSERT INTO EMP_DEMO( E_ID,E_NAME,DEPT,SALARY)VALUES (1,'Ram','HR',1000),(2,'Amrit','MRKT',2000),(3,'Ravi','HR',3000),(4,'Nitin','MRKT',4000),(5,'Varun','IT',5000)
5 rows inserted.

Elapsed: 00:00:00.016


  **Part 1**
  Ques: Write a SQL Query to display maximum Salary from emp table
  Ans:SELECT MAX(Salary) FROM EMP_DEMO;

  Ques : Write a SQL Query to display Employe name who is taking maximum salary
  Ans: SELECT E_NAME from EMP_DEMO WHERE SALARY=(SELECT MAX(SALARY)from EMP_DEMO);



  **Part 2**
Ques: Write a SQL Query to display Second Highest Salary from emp_demo Table
Ans :SELECT SALARY FROM EMP_DEMO WHERE SALARY <> (SELECT  MAX(SALARY) from EMP_DEMO); 
                                  Or
     SELECT SALARY FROM EMP_DEMO WHERE SALARY !=(SELECT  MAX(SALARY) from EMP_DEMO);  
     
Ans :SELECT MAX(SALARY) FROM EMP_DEMO WHERE SALARY <> (SELECT  MAX(SALARY) from EMP_DEMO); 
                                  Or
     SELECT MAX(SALARY) FROM EMP_DEMO WHERE SALARY !=(SELECT  MAX(SALARY) from EMP_DEMO); 
 
Ques : Write a SQL Query to display employee name who is taking Second highest salary
ANS  : SELECT E_NAME FROM EMP_DEMO WHERE SALARY IN (SELECT MAX(SALARY) FROM EMP_DEMO WHERE SALARY !=(SELECT  MAX(SALARY) from EMP_DEMO));


**PART 3**

QUES: Write a query to display all the dept names along with no. of emps working in that ?. 
Ans : SELECT DEPT FROM EMP_DEMO GROUP BY DEPT;
                       or
Ans   : SELECT DEPT,COUNT(*) FROM EMP_DEMO GROUP BY DEPT;
Ans   : SELECT DEPT,COUNT(DEPT) FROM EMP_DEMO GROUP BY DEPT;

**With Clause (Common Table Expression )**
It is used to reuse result of subquery multiple times.
Ques: 1st Highest Salary
Ans:
WITH t1 AS (
    SELECT MAX(salary) AS x 
    FROM emp_demo
)
SELECT * 
FROM emp_demo 
WHERE salary = (SELECT x FROM t1);

Ques : 2nd Highest Salary

Ans:SELECT E_ID FROM EMP_DEMO
 WHERE SALARY=(SELECT MAX(SALARY) from EMP_DEMO
 where SALARY <(SELECT MAX(SALARY) FROM EMP_DEMO)););


**Part 4**


Ques: Write a query to display all the dept names where no. of emps are less than 2
Ans:  SELECT DEPT FROM EMP_DEMO GROUP BY DEPT HAVING COUNT(*) < 2

Ques: Write a query to display all the dept names with E_Name where no. of emps are less than 2
Ans : SELECT E_NAME from EMP_DEMO WHERE DEPT in (SELECT DEPT FROM EMP_DEMO GROUP BY DEPT HAVING COUNT(*) < 2)

<img width="1920" height="1080" alt="Screenshot (29)" src="https://github.com/user-attachments/assets/b98175d9-e549-47af-8c26-87efe1e3e710" />
