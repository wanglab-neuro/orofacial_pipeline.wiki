#### Setup the database
On the computer that will be used as server:
* Install [Docker](https://www.docker.com/products/docker-desktop)
* Install [MySQL Community Server](https://dev.mysql.com/downloads/mysql/)

From a terminal, install the [container with MySQL server for datajoint pre-installed](https://tutorials.datajoint.io/setting-up/local-database.html):  
`docker run -p 3306:3306 -e MYSQL_ROOT_PASSWORD=notmypassword datajoint/mysql`

To list active containers, use `docker ps` or `docker container ls`. This will list only active container. To see all previously running, add option `-a`. See list of options for [docker ps](https://docs.docker.com/engine/reference/commandline/ps/) and [docker container](https://docs.docker.com/engine/reference/commandline/container/).  
To make the container (and the database) restart at launch, add `--restart unless-stopped` or update policy:  
`docker update --restart unless-stopped <container ID>`

#### Install the pipeline
Follow the [same procedure](https://github.com/wanglab-neuro/orofacial_pipeline/wiki/%5Busers%5D-Install-and-Connect) as any user. 
At that point you can connect to the database as root (just modify the `dj_local_conf.json` file accordingly).  
Test class declaration (creating tables):  
From a Python console, run `from pipeline import experiment`. That should create pipelineprefix_lab and pipelineprefix_experiment tables.  

#### Create [user accounts](https://docs.datajoint.io/python/admin/3-accounts.html)
For local database access, use `mysql -h localhost -u root -p` with the password defined during installation.  
For remote database access, use  `mysql -h <server IP address> -P 3306 -u root -p`, or connect through [MySQL Workbench](https://dev.mysql.com/downloads/workbench/).  
Once in MySQL console, create the user:  
`CREATE USER 'newuser'@'%' IDENTIFIED BY 'userpassword';  `   
Grant all privileges to the new user to the pipeline schema:   
`GRANT ALL PRIVILEGES ON `pipelineprefix\_%`.* TO 'newuser'@'%';`   
Grant more limited privileges to other tables:   
`GRANT SELECT, INSERT ON `common\_%`.* TO 'newuser'@'%';`    
See grants for user:   
`SHOW GRANTS FOR 'newuser'@'%';`   
See user list:   
`SELECT user, host from mysql.user;`   

Now the new user can install the pipeline, modify `dj_local_conf.json` and connect to the database with the new credentials. 



