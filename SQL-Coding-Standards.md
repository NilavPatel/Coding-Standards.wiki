1\. Naming Conventions  
>    1\. Table : Pascal case, end with 's'.    
>       `Example: Products, Employees`  
>    2\. Stored Procedure: sp< table>__Action     
>       `Example: spProducts_GetProductDetails, spEmployees_GetActiveEmployeesList`  
>    3\. Column: If column is reference to another table then <anotherTable>ID     
>       `Example: Employees table contains reference key of table Departments then add column DepartmentID in Employees
>       table.`  
>    4\. Triggers: TR_< table>_Actions    
>       `Example: TR_Employees_Update`   
***
2\. Every table must contains one primary key which has data type int or bigint.
***
3\. Every table primary column key name should be < table>ID.  
`Example: Employees table has EmployeeID column and Products table has ProductID column as primary key`
***
4\. Use column names in select query instead of *.
***
5\. Use table alias in queries.  
   `Example: SELECT emp.EmployeeID, emp.Name FROM EMPLOYEES as emp`  
   Alias name should be 3 characters long.
