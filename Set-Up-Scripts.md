## Docker MySql script

This script pulls from the DockerHub a MySql docker container with the newest version of MySql. If you want to have other versions, you can simply go to the code and change "Latest" to the version you want on line 11. You input the container name and mysql root password as variables then pull and run the container, then finally expose the mysql server on port 3306.

**Resources:** https://hub.docker.com/_/mysql/

## Express installation script
This script allows you to build an express app. This script works for all 3 operating systems: Windows, macOS, and Linux. 
To write this script, we use: https://expressjs.com/en/starter/generator.html that allows you to quickly create an application skeleton by using the application generator tool, express-generator. If what you see in the link doesn't correspond anymore to the script, you must update the script with the corresponding changes. 

It uses npm, on line 18 you can choose to install npm if you don't have it. You install the application generator as a global npm package and then launch it. Once npm installed, you can install the application generator as a global npm package. You input the app name as a variable "app_name" on line 36 then you create an Express app named "app_name". The app will be created in a folder named "app_name" in the current working directory and the view engine will be set to Pug. 
You can see the directory structure of the generated app in the above link. When in the "app_name" folder, you install the dependencies, you might get some vulnerabilities so you can choose to fix them on line 52. 
Finally, you expose the express app on port 3000 and you can access it by loading http://localhost:3000/ in your browser.

## Create React App Template Script
This script installs Node.js and npm for you with ease, regardless of your operating system (Windows, Mac or Debian based Linux). It then creates a React application template.

This script was written using the [official React Documentation](https://reactjs.org/docs/create-a-new-react-app.html) if it ceases to work, please refer to that documentation for updates.

If you are running Windows, you may occasionally have to run the script three times in order for it to be successful, this is due to Windows failing to reload environmental variables. (Please feel free to improve this, if you know of a way to do so.)

After running the script, you can change to the new project directory, and then use ```npm start``` to run the application.

## React Native installation
The script sets up a React Native app for Windows, Linux or Mac and installs all the necessary components. On Windows and Linux, React Native can be used to develop only for Android but with Mac, you also have the option to develop for iOS. Also the script automatically starts the app after the installation process is done. If the scripts stops working or you want to customize, refer to the documentation page below.

**Resource:** https://reactnative.dev/docs/0.5/getting-started