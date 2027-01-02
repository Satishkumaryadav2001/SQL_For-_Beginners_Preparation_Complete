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

SELECT * FROM EMP_DEMO;

<img width="1920" height="1080" alt="Screenshot (42)" src="https://github.com/user-attachments/assets/2d8ec2fb-7998-4e50-9d18-38de6deeb1b9" />


  **Part 1**
  Ques: Write a SQL Query to display maximum Salary from emp table
  Ans:SELECT MAX(Salary) FROM EMP_DEMO;
    <img width="1920" height="1080" alt="Screenshot (41)" src="https://github.com/user-attachments/assets/f7b55009-c698-457b-bc81-f79cfc08ed86" />

  Ques : Write a SQL Query to display Employe name who is taking maximum salary
  Ans: SELECT E_NAME from EMP_DEMO WHERE SALARY=(SELECT MAX(SALARY)from EMP_DEMO);
<img width="1920" height="1080" alt="Screenshot (40)" src="https://github.com/user-attachments/assets/19c20839-245b-4064-bcd6-18f681838b2d" />



  **Part 2**
Ques: Write a SQL Query to display Second Highest Salary from emp_demo Table
Ans :SELECT SALARY FROM EMP_DEMO WHERE SALARY <> (SELECT  MAX(SALARY) from EMP_DEMO); 
<img width="1920" height="1080" alt="Screenshot (39)" src="https://github.com/user-attachments/assets/a6370d45-3c27-429a-b53e-a9ecf48eafca" />

                                  Or
     SELECT SALARY FROM EMP_DEMO WHERE SALARY !=(SELECT  MAX(SALARY) from EMP_DEMO);  
     <img width="1920" height="1080" alt="Screenshot (38)" src="https://github.com/user-attachments/assets/e7ba2cc8-2fea-4b24-a219-a67ad47be7a6" />

     
Ans :SELECT MAX(SALARY) FROM EMP_DEMO WHERE SALARY <> (SELECT  MAX(SALARY) from EMP_DEMO); 
<img width="1920" height="1080" alt="Screenshot (37)" src="https://github.com/user-attachments/assets/af1d8edb-0fca-4e2f-9dff-33466d631ba2" />

                                  Or
     SELECT MAX(SALARY) FROM EMP_DEMO WHERE SALARY !=(SELECT  MAX(SALARY) from EMP_DEMO); 
 <img width="1920" height="1080" alt="Screenshot (36)" src="https://github.com/user-attachments/assets/fc9c91ed-5c75-435c-8c27-46f4ec57e00e" />

Ques : Write a SQL Query to display employee name who is taking Second highest salary
ANS  : SELECT E_NAME FROM EMP_DEMO WHERE SALARY IN (SELECT MAX(SALARY) FROM EMP_DEMO WHERE SALARY !=(SELECT  MAX(SALARY) from EMP_DEMO));
<img width="1920" height="1080" alt="Screenshot (35)" src="https://github.com/user-attachments/assets/6e58addd-7dee-45f2-9138-50e7f8143b7b" />


**PART 3**

QUES: Write a query to display all the dept names along with no. of emps working in that ?. 
Ans : SELECT DEPT FROM EMP_DEMO GROUP BY DEPT;
<img width="1920" height="1080" alt="Screenshot (34)" src="https://github.com/user-attachments/assets/27ff750f-e967-4541-98e0-b83233b24a9b" />

                       or
Ans   : SELECT DEPT,COUNT(*) FROM EMP_DEMO GROUP BY DEPT;
<img width="1920" height="1080" alt="Screenshot (33)" src="https://github.com/user-attachments/assets/5ceb2a80-6e16-4c00-b2f0-b12086a587fd" />

Ans   : SELECT DEPT,COUNT(DEPT) FROM EMP_DEMO GROUP BY DEPT;
<img width="1920" height="1080" alt="Screenshot (33)" src="https://github.com/user-attachments/assets/23f02342-e2e8-4555-ba99-d1a18c63a639" />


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
<img width="1920" height="1080" alt="Screenshot (32)" src="https://github.com/user-attachments/assets/6ba310c2-a902-4d26-9a56-3b5623451b14" />

Ques : 2nd Highest Salary

Ans:SELECT E_ID FROM EMP_DEMO
 WHERE SALARY=(SELECT MAX(SALARY) from EMP_DEMO
 where SALARY <(SELECT MAX(SALARY) FROM EMP_DEMO)););
<img width="1920" height="1080" alt="Screenshot (31)" src="https://github.com/user-attachments/assets/9286981f-a9e4-41cb-8210-cb61bd66e9ca" />


**Part 4**


Ques: Write a query to display all the dept names where no. of emps are less than 2
Ans:  SELECT DEPT FROM EMP_DEMO GROUP BY DEPT HAVING COUNT(*) < 2
<img width="1920" height="1080" alt="Screenshot (30)" src="https://github.com/user-attachments/assets/8c6b6b8c-a16e-470e-a6cc-b4f2d811af6b" />


Ques: Write a query to display all the dept names with E_Name where no. of emps are less than 2
Ans : SELECT E_NAME from EMP_DEMO WHERE DEPT in (SELECT DEPT FROM EMP_DEMO GROUP BY DEPT HAVING COUNT(*) < 2)

<img width="1920" height="1080" alt="Screenshot (29)" src="https://github.com/user-attachments/assets/b98175d9-e549-47af-8c26-87efe1e3e710" />


**Part 5**
Ques: Write a query to display highest salary department wise and name of emp who is taking that salary.
Ans: SELECT DEPT, MAX(SALARY) FROM EMP_DEMO GROUP BY DEPT;
<img width="1920" height="1080" alt="Screenshot (43)" src="https://github.com/user-attachments/assets/90b7f307-9daf-46e0-aa79-f51629ee8df6" />

Ques : Write a query to display highest salary department wise and name of emp who is taking that salary.
Ans: SELECT E_NAME from EMP_DEMO where SALARY in (SELECT MAX(SALARY) FROM EMP_DEMO GROUP BY DEPT);
<img width="1920" height="1080" alt="Screenshot (45)" src="https://github.com/user-attachments/assets/ccb300bc-04e0-4cb2-ae0f-96fd0d0e8188" />

**Part 6**
