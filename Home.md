# LinesToDB
## Overview
Getting unstructured data and transforming them into structured database tables is the problem attacked here. This is a complex issue, and the solution here is only for the simple case. The simple case is a text file containing data that conforms to the following:
1. It is line delimited.
2. The fields are extractable using Regular Expressions

## Algorithm
1. Create a structure for each type of line in the file containing:
   * A regex expression containing groups with each group being a column to be captured.
   * A comma separated list of column names
   * A list of predefined column values with column names
   * The table name where the data should be inserted.

2. Use this structure to parse the input line by line and create database insert statements.

![LinesToDB_Diagram](http://45.55.0.197:88/images/regex.PNG)Welcome to the regex wiki!

## Sample Applications:

1. Convert healthcare ANSI 834 data into a database.
2. Convert netscaler config files into a database.

