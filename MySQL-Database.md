## MySQL and PHPMyAdmin
### Setup
MySQL will be used to store and retrieve data for the application. In order to more easily interact with the database, we can use PHPMyAdmin. To set it up, follow the instructions from this [Digital Ocean tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-phpmyadmin-on-ubuntu-12-04). Depending on the environment, more setup may be necessary before installing PHPMyAdmin. To install a LAMP stack on a server, you can use this [Digital Ocean tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-14-04).

### Hosting PHPMyAdmin on a different port
If we want to be able to run PHPMyAmdin at the same time as the Python app, then we can change the port of either one. Follow these instructions to change the port for PHPMyAdmin:
1. 
2. 
3. 


***

## SQLAlchemy
### Setup
SQLAlchemy allows us to make queries to the MySQL database. In order to use it, we will need to install the **sqlalchemy** and **pymysql** packages. PyMySQL is not needed by SQLAlchemy, but we will be needing it to connect to our MySQL database since it works with Python 3.4.
Here are the commands for installing them with pip:

    pip install sqlalchemy
    pip install pymysql

### Documentation
For more information on SQLAlchemy, you can visit this [documentation](http://flask.pocoo.org/docs/0.12/patterns/sqlalchemy/). PyMySQL is only being used to connect to the database, so we are not actually using the package to write code. Its online repository can be found [here](https://github.com/PyMySQL/PyMySQL).

