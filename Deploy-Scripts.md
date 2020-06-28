## Alter WP Database Script

We start by securing a wp site through replacement of all http:// to https://
We also enable switching of wp domain eg site1.ctk.se to site2.ctk.se.

We simply change the DB host by executing a few SQL statement after the user has inputted the new host, current host and root mysql pass. 
In order to understand what the SQL statements do, I recommend going through their docs: 

- OPTIONS: https://docs.microsoft.com/en-us/sql/t-sql/queries/option-clause-transact-sql?view=sql-server-ver15
- UPDATE: https://docs.microsoft.com/en-us/sql/t-sql/queries/update-transact-sql?view=sql-server-ver15
- REPLACE: https://docs.microsoft.com/en-us/sql/t-sql/functions/replace-transact-sql?view=sql-server-ver15

## Heroku Script
This script allows you to deploy your express app to the web using Heroku. This script works on Linux and macOS but doesn't on Windows. To write this script, I have used the resource: https://www.freecodecamp.org/news/how-to-deploy-your-site-using-express-and-heroku/.

To execute this script, you will need to have: 

- Node and npm installed on your local machine (read how to do this here: https://nodejs.org/en/download/)
- Git installed (read how to do this here: https://www.atlassian.com/git/tutorials/install-git)
- The Heroku CLI installed (read how to do this here: https://devcenter.heroku.com/articles/heroku-cli#download-and-install) 
You also need to have a free Heroku account.
Once, the setup of these tools done, you input the name of your project directory name and your GitHub repository as variables. You will log into your Heroku account via the command line. Once logged in, you will choose the name of your new Heroku project and then create it. 

**Naming your project:**
- Heroku will generate a random name for your project if you don't specify one in the command.
- The name will form part of the URL you can use to access your project, so choose the one you like.
- This also means that you need to choose a unique project name that no one else has used.
- It is possible to rename your project later (so don't worry too much about getting the perfect name right now).

The next step is to initialize a new npm project by creating a package.json file and then install express.
You input the name of your express app as a variable, this app has to be in project directory you have inputted earlier and it has to have been created via the "express_installation.py" script because it contains lines that are important for deploying your app successfully. You can choose to launch the app or not, if you want to launch it you can visit it at the localhost:3000 in your browser. 
The next step is to create your static files. These are the HTML, CSS, and JavaScript files you will serve up whenever a user visits your project. You can edit them the way you want, for some examples look at the link above.

Now, it is time for deploying. You create a Procfile that will tell Heroku how to run your app. Before you deploy to Heroku, you make sure to add all the relevant files and commit them. And finally, you deploy the app by pushing to Heroku master. You should see the command line print out a load of information as Heroku builds and deploys your app.
The line to look for is: Verifying deploy... done. This shows that your build was successful.
Now you can open the browser and visit your-project-name.herokuapp.com. Your app will be hosted on the web for all to visit!

## PM2
This scripts installs PM2 and runs the start up file of your app. For further commands, check https://pm2.keymetrics.io/docs/usage/quick-start/. To run the script correctly, please specify the whole path to the start up file. Also make sure to use python3 so you don't get an error with input().

**Resource:** https://pm2.keymetrics.io/docs/usage/pm2-doc-single-page/