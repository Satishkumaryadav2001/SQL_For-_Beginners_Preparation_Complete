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


  **Constraints IN SQL**
  
  * Unque
  * Not Null
  * Primary key = Unque + Not Null
  * Check Constrants
  * Foreign key
  * Default
    
