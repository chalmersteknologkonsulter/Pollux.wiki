### Alter WP Database

We start by securing a wp site through replacement of all http:// to https://
We also enable switching of wp domain eg site1.ctk.se to site2.ctk.se.

We simply change the DB host by executing a few SQL statement after the user has inputted the new host, current host and root mysql pass. 
In order to understand what the SQL statements do, I recommend going through their docs: 

- OPTIONS: https://docs.microsoft.com/en-us/sql/t-sql/queries/option-clause-transact-sql?view=sql-server-ver15
- UPDATE: https://docs.microsoft.com/en-us/sql/t-sql/queries/update-transact-sql?view=sql-server-ver15
- REPLACE: https://docs.microsoft.com/en-us/sql/t-sql/functions/replace-transact-sql?view=sql-server-ver15

### Heroku script
This script allows you to deploy your express app to the web using Heroku. This script works on Linux and macOS but doesn't on Windows. To write this script, I have used the resource: https://www.freecodecamp.org/news/how-to-deploy-your-site-using-express-and-heroku/. To execute this script, you will need to have: 
-Node and npm installed on your local machine (read how to do this here: https://nodejs.org/en/download/)
-Git installed (read how to do this here: https://www.atlassian.com/git/tutorials/install-git)
-The Heroku CLI installed (read how to do this here: https://devcenter.heroku.com/articles/heroku-cli#download-and-install)
So first setup all these tools before executing the script. 