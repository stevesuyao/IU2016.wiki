Welcome to the IU2016 wiki!

**1. Server info:**

address: 52.23.91.16

port: 22

username: ubuntu

Please use [PuTTY](www.putty.org) to remotely access server console.

Private key file for authentication is .ppk file. 

Project Repository location is /var/www/html/cake/app

**2. FTP info:**

You can use [WinSCP](winscp.net) or other ftp client.

File protocol: SFTP

Host Name: 52.23.91.16

Port： 22

User name: ubuntu

Private key file for authentication is .ppk file. 


**3. Database info:**

You could use [MySQL Workbench](dev.mysql.com/downloads/workbench) to remotely access the database.

SSH Hostname: 52.23.91.16:22

SSH Username: ubuntu

SSH Key File:  is .pem file

MySQL Hostname: 127.0.0.1

MySQL Server Port: 3306

Username: root

Password: can be found in file 'server_info.txt' on google drive.

## CakePHP MVC Structure

Model Folder: Model classes represent data and are used in CakePHP app for data access.

_learning materials: http://book.cakephp.org/2.0/en/models.html_

Controller Folder: Define app controllers extend the **AppController** calss which provide a number of methods that handle data requests.

_learning materials: http://book.cakephp.org/2.0/en/controllers.html_

View Folder: We will not use this to build our front-end page.



## How to rewrite REST API

Please read https://github.com/hantsy/angularjs-cakephp-sample/wiki/2-rest-api

## API List

1. Read stars: http://52.23.91.16/cake/Stars

   Restful: http://52.23.91.16/cake/Stars.json


##Todo List:
1. File upload and storage: manage user files on server

2. Reward system:  sign tasks to user and give rewards

3. Content privacy setting: 

4. Rocket controller
