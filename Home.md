Welcome to the MySQLreview wiki!

**BLOBs** are binary large object holding huge data.

In MySQL the **Joins **are used to query data from two or more tables.

**CHAR **is used to define the fixed length of the table and columns 

**VARCHAR **command is given to adjust the column and table length as required.

Basically **HEAP tables** are in-memory and used for high speed temporary storages

The maximum **limits of indexed columns** that could be created for any table is 16.

Different types of strings that can be used for database columns are **SET, BLOB, VARCHAR, TEX, ENUM, and CHAR.**

**MySQLi **is the object-oriented version of MySQL and it interfaces in PHP.

the **foreign key **is defined in a second table, but it refers to the primary key or a unique key in the first table.

Use of **ENUM **will limit the values that can go into a table

start the DB with – skip-grants-table and then change the **root** password

TRUNCATE TABLE is faster by not logging deleted row compare to DELETE table.

Join:
          Inner Join returns the rows if there is at least one match in both the tables. 
          Left Join returns all the rows form the left table even if there is no match in the right table. 
          Right Join returns all the rows from the right table even if no matches exist in left table. 
          Full Join would return rows when there is at least one match in the tables.


While both are used to enforce uniqueness of the column defined but **primary** key would create a clustered index whereas **unique **key would create non-clustered index on the column. Primary key does not allow ‘NULL’ but unique key allows it. 