### Xampp setup
This page describes the webserver and database setup. This is quite universal, so make decisions as you go along on the configurable paramenters.
## Apache setup
Launch xampp control panel and configure the Apache server and MySQL:

* Set the database host.
* Set the database port (This will be configured soon... Make sure it's and available port).
* Do not set anything under "Authentication type and info" yet. this will come later.

![image](https://github.com/AlecRobinGould/AntennasQRcodes/assets/95220293/16eaaa42-5428-4670-b4ca-a85f818f5221)

* Press config, on the xampp control panel.
* Tick checkboxes under Autostart of modules: "Apache" and "MySQL".
* Press "Service and Port Settings".
* Set Apache and My SQL ports.

![image](https://github.com/AlecRobinGould/AntennasQRcodes/assets/95220293/4ccfc54c-cf7a-41f3-8800-730d82d4a039)

## Database setup

Run the Apache and MySQL services. Login to phpmyadmin by clicking on the Admin button adjacent to the MySQL actions. This will auto login to the settings defined for your database.

On phpmyadmin:
* add a database called qrcode
* edit the password for the "root" user with localhost hostname. (hold onto this password for the next step)

![image](https://github.com/AlecRobinGould/AntennasQRcodes/assets/95220293/e4bb7991-a418-4acf-9fb4-31bffbdcb980)

Back on xampp control panel, click on the config button for Apache and edit the phpMyAdmin config file. (See first figure - underlined in red)
* Set the database user.
* Set the database password. And make sure this is a good password!
* set "AllowNoPassword" to false.

Now stop Apache and MySQL, and rerun it. Login into phpmyadmin to see if everything works.
