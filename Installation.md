Steps:  sudo apt-get update

                 sudo apt-get upgrade // updating to newest version
                 
                 sudo apt-get install apache2 -y //install apache 
                 
                 sudo apt-get install php7.0 // install php 
                 
                 sudo apt-get install mysql-server // install mysql server
                 
                 sudo apt-get install mysql-client // install mysql client
                 
                 sudo apt-get default-libmysqlclient-dev // install dev-tools for using mysql
                 
                 command : sudo mysql -u root for entering mysql database.
                 
                 create new user as 'pi' in database:
                 
                          mysql> USE mysql;
                          mysql> CREATE USER 'pi'@'localhost' IDENTIFIED BY '';
                          mysql> GRANT ALL PRIVILEGES ON *.* TO 'pi'@'localhost';
                          mysql> UPDATE user SET plugin='mysql_native_password' WHERE User='pi';
                          mysql> FLUSH PRIVILEGES;
                          mysql> exit;
                          
                 service mysql restart //restart the service.
                 
                 now you can directly enter mysql by typing 'mysql' in the prompt.
                 
                 creating a database for raspberry pi 
                 
                          mysql>create database sensor; 
                          mysql>use sensor; 
                          mysql>create table accounts(name char(20) not null primary key,value float(10,2) not null, value2 float(10,2); 
                          mysql>exit;

                 copy html folder from github to local directory /var/www/html
                 
                 create a file in the directory: .config/autostart/testboot.desktop  //for boot script
                 
                          [Desktop Entry]

                          Type=Application

                          Name=testboot

                          NoDisplay=true

                          Exec=/var/www/html/ ./thread_t
                 
                 open web browser type IP address start the system.
