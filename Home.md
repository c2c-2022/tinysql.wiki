# TinySql wiki

download the code -- https: **`https://github.com/c2c-2022/tinysql.git`**  
download the code -- ssh: **`git@github.com:c2c-2022/tinysql.git`**

## Overview

The initial commit has only two files.  One defines a class, and the other, `commmits_demo.py` is a "client" of that class -- it uses it to get the results of sql statements.   The database that is used is sqlite3, which installs with python.  It is capable of handling reasonably complex queries -- the demos show it using grouping, row numbering, etc.

The two big conveniences with SQLite are: 1) It doesn't need a database server and 2) You can create tables without bothering to set datatypes

Those are both also drawbacks -- not having a server means you can't share your data or persist stuff beyond your python session, and in a real application you always care about datatypes.  But for an environment  to quickly stage data and practice SQL syntax, they don't matter.

Feel free to edit this wiki, just click the "edit" button and go to town.

## Features to add

- Add a column name to the output (medium).  Main insight: the cursor will have an attribute `description`, which is a list of tuples.  The first item in each tuple is a column name.  The others would be information about data type, size, precision, nullability in a traditional database
- Add an option to return results of a sql query as a pipe-separated string (medium/easy)
- Move the functionality in `commits_demo.str_to_table` into the TableMaker class (easy)
- Change the `TableLoader.__init__` method to detect if it has received a string or a list of lists, and, if it is a string, convert it to a list of lists using the `str_to_table` logic
- write a function that can populate tables by reading files in the "scenarios" folder (medium)
- change it so that the user can pass in a text file with no header - make an option to auto-generate headers
- change it so that it can take user-defined function that generates headers based on the content of the data (e.g. maybe detects dates, or ints, or the count of distinct values, and names the column accordingly) (advanced)
- change it so that it can take a list of python iterables

## SQL Patterns
[Deduping](sql_deduping)

## SQL Exercises
Problems I am adding problems in the "scenarios" folders
Video:  [how to use the scenario folder -- placeholder ]
### agency-1.tables
### office-contact.tables
