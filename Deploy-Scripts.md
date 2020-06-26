### Alter WP Database

We start by securing a wp site through replacement of all http:// to https://
We also enable switching of wp domain eg site1.ctk.se to site2.ctk.se.

We simply change the DB host by executing a few SQL statement after the user has inputted the new host, current host and root mysql pass. 
In order to understand what the SQL statements do, I recommend going through their docs: 

- OPTIONS: https://docs.microsoft.com/en-us/sql/t-sql/queries/option-clause-transact-sql?view=sql-server-ver15
- UPDATE: https://docs.microsoft.com/en-us/sql/t-sql/queries/update-transact-sql?view=sql-server-ver15
- REPLACE: https://docs.microsoft.com/en-us/sql/t-sql/functions/replace-transact-sql?view=sql-server-ver15

### Heroku script
