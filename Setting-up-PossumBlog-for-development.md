# Setting up PossumBlog for development

Requirements: 
* PHP 8.0.10 or later
* MySQL 10.4.21-MariaDB
* Apache _latest version recommended_

PossumBlog has been developed using XAMPP. You can use it with no issues. 


# Setting up MySQL

Import the database file located in /database/website.sql

A new database named "website" will be created, and contains a PossumBlog user "admin" with the password zaq1@WSX.

Next up create a user with full permissions to the database website, keep the username and password at hand, as it's going to get stored in Apache variables in the next step.

The admin_create.php file in the possumadmin directory can also create a user, and should be deleted should you want to put PossumBlog online (you shouldn't at the moment)


# Setting up Apache
Outside of the standard installation, add the following variables to the *****httpd-vhosts.conf***** config file. 

`SetEnv  POSSUMBLOGDATABASESRV "MySQL Server goes here" `

`SetEnv  MYSQL_USER     "MySQL user goes here"`

`SetEnv  MYSQL_PASSWORD "User password goes here"`

`SetEnv  POSSUMBLOGDATABASE "website"`

Make sure no one but you can access the **possumadmin** directory. 


From now you can navigate to /localhost/website/admin_login.php and log in to the test account.


Now navigate to localhost/website/blog.php, and you should see placeholder posts, If you see this - PossumBlog has been set up correctly.