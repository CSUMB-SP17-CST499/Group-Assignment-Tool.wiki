## MySQL and PHPMyAdmin
### Setup
MySQL will be used to store and retrieve data for the application. In order to more easily interact with the database, we can use PHPMyAdmin. To set it up, follow the instructions from this [Digital Ocean tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-phpmyadmin-on-ubuntu-12-04). Depending on the environment, more setup may be necessary before installing PHPMyAdmin. To install a LAMP stack on a server, you can use this [Digital Ocean tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-14-04).

### Remember to start up the mysql service
In order for MySQL to be accessed from the command line, you need to start the service with `sudo service mysql start`. Afterwards, you may start using the `mysql` command from the terminal, but it may need root permissions.

Sometimes you may get this error: `ERROR 2002 (HY000): Can't connect to local MySQL server through socket '/var/run/mysqld/mysqld.sock' (111)`. It may be because the mysql service is not turned on. To turn it on you can run the command `sudo service mysql start`.

### Hosting PHPMyAdmin on a different port
If we want to be able to run PHPMyAmdin at the same time as the Python app. We will be following most of the instructions from this [Cloud9 tutorial](https://docs.c9.io/docs/multiple-ports).
1. Create a new configuration file in `/etc/apache2/sites-available`
```
sudo -i
cd /etc/apache2/sites-available
cp 001-cloud9.conf 002-myconfig.conf
```
2. Link the configuration in `/etc/apache2/sites-enabled`
```
cd /etc/apache2/sites-enabled
ln -s /etc/apache2/sites-available/002-myconfig.conf
```
3. Edit `002-myconfig.conf` and change the port number from 8080 to 8081. Set DocumentRoot to whatever path you'd like apache to serve when your project is accessed on port 8081 (By default it will be accessed from `/phpmyadmin`)
4. Edit `/etc/apache2/ports.conf` and add `Listen 8081` just below `Listen 8080`. Since we will be using port 8080 to run the web app, comment out the line with `Listen 8080`.
5. Restart apache with `sudo service apache2 restart` or by restarting the runner.
6. Access your new instance of apache at http://<workspacename>-<username>.c9.io:8081


1. Edit /etc/apache2/ports.conf and change the number where it says `Listen 8080` to `Listen 8081`
2. If you are using Cloud9, edit /etc/apache2/sites-available/001-cloud9.conf and change the port number where it says `<VirtualHost *:8080>` to `<VirtualHost *:8081>`.
3. Restart apache with `sudo service apache2 restart`.

These steps will make it possible to have the app use the default port, and while still making PHPMyAdmin accessible via the port 8081.


## SQLAlchemy
### Setup
SQLAlchemy allows us to make queries to the MySQL database. In order to use it, we will need to install the **sqlalchemy** and **pymysql** packages. PyMySQL is not needed by SQLAlchemy, but we will be needing it to connect to our MySQL database since it works with Python 3.4.
Here are the commands for installing them with pip:
```
pip install sqlalchemy
pip install pymysql
```

### Documentation
For more information on SQLAlchemy, you can visit this [documentation](http://flask.pocoo.org/docs/0.12/patterns/sqlalchemy/). PyMySQL is only being used to connect to the database, so we are not actually using the package to write code. Its online repository can be found [here](https://github.com/PyMySQL/PyMySQL).

## Envirnoment Variables
In order to prevent hardcoding confidential information, we will use environment variables to access the informationn from the Linux server. If you are using Cloud9 to develop you will need to add the environment variables in the ENV section. Saving a custom configuration will make the values persistent when using that configuration to run the project.

Add these environment variables to your .bashrc in your home folder. Fill in the value for `<username>` with the username you use to access mysql and fill in `<password>` with the password you use to authenticate into the database (you can find your username in the mysql.user table). 
```
export DB_USER='<username>'
export DB_USER_PASSWORD='<password>'
export DB_NAME='group_assignment_tool'
```

