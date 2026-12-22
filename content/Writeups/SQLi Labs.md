---
aliases:
  - 
draft: false
tags:
  - portswigger_labs
  - writeups
  - SQL
  - SQLi
---
## SQLi Union Attack
### Finding a Column Containing Text
### Retrieving Data from Other Tables
### Retrieving Multiple Values in a Single Column
## SQLi Querying the Database Type and Version
### On Oracle
>This lab contains a SQL injection vulnerability in the product category filter. You can use a UNION attack to retrieve the results from an injected query.
>
>To solve the lab, display the database version string.

We immediately see the category filters, where the vulnerability is. Intercepting the request shows:
```
GET /filter?category=Pets
```
>[!Note] 
>This is part of the url, so everything should be **url-encoded**. Burpsuite has an option to url-encode as we type.

Before starting, we must:
1. Determine the number of columns returned.
2. Determine the data types of the columns.

>[!Tip]- How to Determine Column Number
>Sometimes columns aren't immediately obvious, so we can use `' ORDER BY 1--` to quickly tell how many columns there are.
>``` SQL
>GET /filter?category=Pets'+ORDER+BY+1--
>```
>The above should return `200 OK` since there's at least 1 column. Same if we did `ORDER BY 2`. If we did 3, it'd fail because there are only 2 columns and returning the wrong number of columns gives us error.

>[!Tip]- How to Determine Data Types
>We can use `' UNION SELECT 'a', 'a'--` to test if string data type is accepted. On Oracle, it must be `' UNION SELECT 'a', 'a' FROM dual--` instead.

Trying `Pets' UNION SELECT  banner FROM v$version--` gives us an internal server error. Going back to the default filter, we see it returns **two visible columns**, the title and the description.

![[SQLi Querying the Database Type and Version on Oracle.png]]

So the payload should return two columns instead, like so.
``` 
GET /filter?category='+UNION+SELECT+banner,+NULL+FROM+v$version--
```
This successfully outputs a string of the database version.

>[!Warning] Must have FROM table in Query
>On Oracle databases, every `SELECT` statement must specify a table to select `FROM`. Even if our `UNION SELECT` attack doesn't query from a table, we still need to include the `FROM` keyword followed by a valid table name.
>
>There is a built-in table on Oracle called `dual` which we can use for this purpose. For example: `UNION SELECT 'abc' FROM dual`.
>
>Inversely, if we get an error because we don't have the `FROM {table}`, then we know it's an Oracle database.
### on MySQL and Microsoft
Essentially the same as [[#On Oracle|last lab]] but with MySQL and Microsoft instead, so I'll make this short.

First, we try a basic SQLi and immediately get an error.
``` 
GET /filter?category=Corporate+gifts'-- HTTP/2
```
We change it instead to:
``` 
GET /filter?category=Corporate+gifts'--+ HTTP/2
```
This confirms that the database is *MySQL* (rather than Microsoft) since there must be a **space after --** for the comment to work.

After verifying column number and data type, we craft the payload:
```
GET /filter?category='+UNION+SELECT+%40%40version,+null--+ HTTP/2
```
Voila, we're done and it returns the database version `8.0.42-0ubuntu0.20.04.1`.
## SQLi Listing the Database Contents
### On Non-Oracle Databases
### On Oracle
## SQLi with Filter Bypass via XML encoding
### Scenario
> This lab contains a SQL injection vulnerability in its stock check feature. The results from the query are returned in the application's response, so you can use a UNION attack to retrieve data from other tables.
> 
> The database contains a `users` table, which contains the usernames and passwords of registered users. To solve the lab, perform a SQL injection attack to retrieve the admin user's credentials, then log in to their account.

### Finding the Vuln
Click "view Details" on any product, then click on "Check stock".
This returns the number of units for the product.

![[SQLi XML Bypass Check Stock.png|400]]

Manipulate `storeid` value (like changing to 1+1) to see if there's a detectable response. There is, so SQLi is possible. Examining the request in burpsuite shows that it takes input in *XML* format.

![[SQLi XML Bypass Finding the Vuln.png|400]]
### Bypassing WAF FIlter
Try doing SQLi by adding `UNION SELECT * FROM users`, the response will say `attack detected` due to WAF defense.

We bypass WAF filter by XML encoding the SQLi. Here we use the Hackvertor extension. We get `0 units`, something's still wrong.

![[SQLi XML Bypass Bypassing WAF Filter.png]]
### One Column Only
Through trial and error, we deduce that `0 units` is returned when we try to get **more than one** column. 

To avoid this, we concatenate the columns we want, `username` and `password` from the `users` table, through the `||` operator, like below:
``` 
<storeId>
1 <@hex_entities>UNION SELECT username || ' - ' || password FROM users</@hex_entities>
</storeId>
```
This yields the username and password pairs for each user.
![[SQLi XML Bypass One Column Only.png]]
# References
https://portswigger.net/web-security/all-labs#sql-injection
   
