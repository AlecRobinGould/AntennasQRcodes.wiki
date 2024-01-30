# Website config
Once the webserver is setup, now we need to create the database tables (There is a template for this), and move the website code into the applicable repo.

Clone the QR code repo into htdocs folder of the xampp file structure.
example: 

* ```cd C:\xampp\htdocs```
* ```git clone https://github.com/AlecRobinGould/AntennasQRcodes```

On the Xampp control panel, set the default folder for the website. Edit the httpd.conf. cntl+f and search for "DocumentRoot". Replace it with DocumentRoot "C:/xampp/htdocs/AntennasQRcodes/src", or whichever is relevant to you.

In "C:\xampp\htdocs\QRCode\src\config" edit the "environment.php" file with the database info you set in the previous section.

stop the Apache and MySQL services if they are running. On the command prompt:

* ```cd C:\xampp\htdocs\QRCode\src\install``` (or similar)
* ```php setup.php```

Restart the Apache and MySQL service. Test your website! 

Highest authority user: superadmin password: superadmin (or whatever password you want to set it. Set this is phpmyadmin)