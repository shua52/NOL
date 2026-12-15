---
aliases:
  - MySQL
  - SQL
tags:
  - cybersecurity
  - build
  - offensive
---
2026-11-10 -> intro to syntax
here we will discuss alot about databases and SQL. a bit of injection techniques...

```table-of-contents
```
# General Info + Syntax

a good place to start is [always the docs](https://dev.mysql.com) 
thats for MySQL 
## Select and Where
```sql 
SELECT name FROM customers WHERE status == 'pending';
-- is the a common form of touchimg a database using both SELECT and WHERE
```

you define the tables categories like status and customer names email adresses etc etc...

than you query using the correct methods

this is a huge simplification but is the groynd understanding for SQL Injection which is a great skill to have in the belt.... more to come later 

## using broken '' & -- - 

news flash 1 = 1 

so if we trick the machine into saying since 1 = 1 OR some other logic like all names after Tom in the database need to be queried... we can abuse the 
```sql
Name' OR 1=1 -- -' 
```

here its all commented but will query some things or throw and error if the field is vunerable... so now we have a method of trying everyones last name. I'm sure there's a tool that can automate the scraping of this stuff... and then FFUF it into the feild till we get a confermation 

# MySQL

will use it for the [[Pure Focus Foundation]]


# MariaDB

#
