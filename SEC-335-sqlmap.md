# SQLmap Usage
* Go to the site and issue a database request with php.
* Copy the url out
* Run the command
  * ```sqlmap -url="(URL with PHP)" -dbms```
* This will test that sqlmap is working
# SQLmap flags
```
-D - selects a database
-T - selects a table
-C - selects a column 
--tables - outputs tables
--columns - outputs columns 
--schema - outputs the schema (template) of the database
--dump - Dumps to the dump folder
--dump-all - Dumps everything to the dump folder
```