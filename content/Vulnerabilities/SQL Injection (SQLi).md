---
aliases:
  - SQLi
draft: true
tags:
  - vulnerabilities
  - SQL
  - SQLi
  - Pothole
---
## SQLi Definition
As the name implies, SQL injection is a vulnerability where attackers can ==manipulate the query== the application makes to the database (which is in the SQL language).
## SQLi Impact
- Access and manipulate sensitive database data.
- Escalate into compromising underlying server or other back-end infrastructure.
- Enable Denial-of-Service attacks.
- Persistent backdoor into an organisation's systems for long-term compromise.
## Detecting SQLi Vulnerabilities
Manually, you can use a systematic set of tests against *every* entry point in the app:
- The single-quote character `'`, look for errors.
- Some SQL-specific syntax, one that evaluates to the **base (original) value** of the entry point, and another to a **different value**, look for any difference in response.
- Boolean condition such as `OR 1=1` and `OR 1=2` and once again look for difference.
- Payloads designed to trigger **time delays** when executed within a SQL query, see if it takes longer.
- OAST payloads designed to trigger an out-of-band network interaction when executed within a SQL query.
## SQLi Vulns in Different Parts of the Query
Most SQLi vulns occur at the `WHERE` clause of a `SELECT` query. 

That being said, they can still occur at **any location** in the query, and with different query types. Some other common ones are:
- `UPDATE` statements, within the updated values or the `WHERE` clause.
- `INSERT` statements, within the inserted values.
- `SELECT` statements, within the table or column name.
- `SELECT` statements, within the `ORDER BY` clause.
## SQLi Examples
### Retrieving Hidden Data
Imagine a shopping app that displays products in different categories. When the user clicks on the **Gifts** category, the browser requests the URL:
``` 
https://insecure-website.com/products?category=Gifts
```
Which the app then translates to an SQL query. 
``` SQL
SELECT * FROM products WHERE category = 'Gifts' AND released = 1
```
This query essentially returns:
- All details
- From the `PRODUCT` table
- But only if the `category` is `Gifts` and `released` is `1`.

This means that products that don't belong to `Gifts` or have `released=0` are hidden from us. 

We can change this by adding `'--` after `Gifts` to our request.

``` 
https://insecure-website.com/products?category=Gifts'--
```
Translates to:
``` SQL
SELECT * FROM products WHERE category = 'Gifts'--' AND released = 1
```
Note that `--` is a **comment** indicator, meaning the original query about only including released products gets skipped completely, so now all products under Gifts are displayed.

A similar attack that includes all products **regardless of categories** is:
``` SQL
SELECT * FROM products WHERE category = 'Gifts' OR 1=1--' AND released = 1
```
Because 1=1 is always true, the statement will always be true no matter the category, effectively becoming `SELECT * FROM products`, returning all items.

>[!Warning] Be Careful with OR 1=1
>Take care when injecting the condition `OR 1=1` into a SQL query. Even if it appears to be harmless in context, it's common for applications to use data from a single request in **multiple different queries**.
>
>If your condition reaches an `UPDATE` or `DELETE` statement, for example, it can result in an accidental loss of data.
### Subverting Application Logic
Imagene that an app checks for valid logins by submitting an SQL query like the following:
``` SQL
SELECT * FROM users WHERE username = 'wiener' AND password = 'bluecheese'
```
~~you won't believe me but wiener is the actual example~~

If the SQL query is successful, then the user is logged in successfully.

What an attacker can do here is **login as any user** without needing a password. By adding a `'--` after the username of the account we want to hijack, we remove the password requirement. Like the following query:
``` SQL
SELECT * FROM users WHERE username = 'wiener'--' AND password = 'bluecheese'
```
Tada, you're now logged in as wiener without having wiener's password. (Let's be real it was probably `yomom123` anyway).
### Retrieving Data from Other Tables
In cases where the application shows you the results of the SQL query, the attacker can use the keyword `UNION` to **append additional results** to the original query.

FOr example, let's say the user inputs `Gifts`, resulting in:
``` SQL
SELECT name, description FROM products WHERE category = 'Gifts'
```
An attacker can change their input to `Gifts' UNION SELECT username, password FROM users--`, which translates to:
``` SQL
SELECT name, description FROM products WHERE category = 'Gifts' UNION SELECT username, password FROM users--
```
The first result is the original Gift products, but the 2nd will give us the username and passwords of all accounts. This is a basic example, [[#UNION Attacks]] goes into more detail.
### Blind SQL Injection
Many instances of SQL injection are blind, which means that we **don't see the results** of the query or the details of any database errors. This makes injection a bit more difficult.

Some related techniques (though they're a little abstract) include:
- Changing the logic of the query to trigger a **detectable difference** in the application's response depending on the truth of a single condition.
  This might involve injecting a new condition into some Boolean logic, or conditionally triggering an error such as a divide-by-zero.
- Conditionally trigger a **time delay** in the processing of the query. This enables you to infer the truth of the condition based on the time that the application takes to respond.
- Trigger an **out-of-band network interaction**, using OAST techniques. This is powerful and works in situations where the other techniques do not. 
  Often, you can directly exfiltrate data via the out-of-band channel. For example, you can place the data into a DNS lookup for a domain that you control.
## Second Order SQLi

| First Order SQLi                                                                                                    | Second Order SQLi                                                                                           |
| ------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Application processes user input from an HTTP request and incorporates the input into a SQL query in an unsafe way. | aka *stored SQL injection*, application takes user input from an HTTP request and stores it for future use. |

Second Order SQLi is usually done by placing the input into into a database, but no vulnerability has occured yet. It's only later, when handling a **different HTTP request**, that the application retrieves & uses the stored data for a SQL query in an unsafe way.

It often occurs in situations where developers are aware of SQL injection vulnerabilities, but only safely handle the *initial* placement of the input into the database. 

Because all data within the database is implicitly trusted, there's no check when processing internal data, so the data gets handled unsafely.
## Examining the Database
Because core features of SQL are consistent across popular database platforms, SQLi *generally* works identically regardless of the database type. 

But generally is doing a lot of heavy lifting in that sentence. Hence, there are still differences we need to keep in mind when finding SQLi vulns on different platforms, like:
- String Concatenation Syntax
- Comments
- Batched (or stacked) queries
- Platform-specific APIs
- Error messages

This is also why after finding a SQLi vuln, it's useful to ==get info about the database itself== to help exploit it. 

We can query the version details for the database. Keep in mind that different methods work for different database types, so if an attack works we can then **infer** the database type from it.

For instance, on *Oracle* you can execute:
``` SQL
SELECT * FROM v$version
```
It also helps if you identify what database tables exist, and the columns they contain. On most databases you can execute the following query to list the tables:
```  SQL
SELECT * FROM information_schema.tables
```
>[!Tip]
>The [[SQLi Cheatsheet]] can come in handy for this.

## SQLi in Different Contexts
While we commonly see the query being used to inject malicious SQL payload, SQL injection attacks can be delivered using **any controllable input** that is processed as a SQL query by the application. For example, some websites take input in *JSON* or *XML* format and use this to query the database.

Different formats may provide different ways for you to **obfuscate attacks** that are otherwise blocked due to WAFs and other defense mechanisms. Weak implementations often only look for common SQL injection keywords within the request, so we might bypass these filters by **encoding or escaping characters** of the prohibited keywords. For example, the following XML-based SQL injection uses an XML escape sequence to encode the `S` character in `SELECT`:

``` 
<stockCheck> <productId>123</productId> <storeId>999 &#x53;ELECT * FROM information_schema.tables</storeId> </stockCheck>
```

This will be decoded server-side before being passed to the SQL interpreter as:
``` SQL
SELECT * FROM information_schema.tables
```

For detailed methods, see [[Attack Obfuscation using Encodings]].
## UNION Attacks
~~to be filled in~~
## BLind SQLi
## SQLi Prevention
# References
[Portswigger Academy SQL Injection](https://portswigger.net/web-security/sql-injection)