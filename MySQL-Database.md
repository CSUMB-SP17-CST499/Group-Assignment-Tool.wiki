## MySQL and PHPMyAdmin
### Setup
MySQL will be used to store and retrieve data for the application. In order to more easily interact with the database, we can use PHPMyAdmin. To set it up, follow the instructions from this [Digital Ocean tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-phpmyadmin-on-ubuntu-12-04). Depending on the environment, more setup may be necessary before installing PHPMyAdmin. To install a LAMP stack on a server, you can use this [Digital Ocean tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-14-04).

### Remember to start up the mysql service
In order for MySQL to be accessed from the command line, you need to start the service with `sudo service mysql start`. Afterwards, you may start using the `mysql` command from the terminal, but it may need root permissions.

### Hosting PHPMyAdmin on a different port
If we want to be able to run PHPMyAmdin at the same time as the Python app, then we can change the port of either one. The following instructions assume the port number for PHPMyAdmin is port 8080.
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

