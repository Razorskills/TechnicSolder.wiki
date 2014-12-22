December 22nd 2014 - Initial run through and learning the process, I will run through it again multiple times and update this page tomorrow, it is time for bed and I haven't had time to use this process on my personal solder server and do some real testing to make sure this is the right procedure. I have only gotten it up and running on a virtual box successfully using this method, more updates, better wording and test to come in the next week or so. - Razors

###How To Install TechnicSolder l4port

**Notice:** This tutorial has been copied and edited from Tommsy64 Raspberry Pi tutorial specifically for the l4port branch. Almost all of the documentation here is his and I do not claim it as my own. I have just figured out how to get it working step by step. I am sure there may be a few parts that could have been done in a better way. I am also expecting there to be slight changes in the install process, so if there is any problems let me know. Feel free to contribute to making the install process and documentation easier to understand and better so that the devs do not have to be helping new users.

***
This is a tutorial on how to install the new TechnicSolder l4port for anyone who has not had any previous experience setting up web servers. The top part is the Tutorial install with explanations, at the bottom there will be a set of instructions as minimal as possible and meant for the experienced users to make a quick copy and paste install and generally already know what they are doing. Use at your own risk.

It is recommended that you have previous experience with any command line. (Microsoft Dos, Terminal)

Even though this tutorial is written for Linux, and should be similiar for the Raspberry Pi, although I am sure some addition steps will need to be done.

---------------
###Setting up SSH

Need linux SSH Tutorial Here

----------------------------

Now that you have a way to interact with the server, we need to install the programs needed for TechnicSolder.

###Setting up the Nginx web server

Nginx (pronounced "engine-ex") is an extremely lightweight web server that hosts html, php, and a wide variety of other things. Nginx excels in serving static content, with only 1 megabyte of RAM used for 6,500 requests per second. With Nginx, your Raspberry Pi could handle tens of thousands of requests with no problems! Since all we are going to be doing is serving static content, Nginx is exactly what we need.

####Installing and Configuring Nginx

Running a web server is one of the most common uses for the Raspberry Pi. In this part of the tutorial I am going to show you how to setup Nginx for serving PHP files, which probably is the most popular server-side scripting language used on Linux.

The first thing we're going to do is update our software sources and install Nginx.

With this command we are going to tell APT to update the lists of available packages, or software. APT requires super user privileges to run, so we will use the command "sudo" (Super User do) to run it. Any command after "sudo" is run with super user privileges. Sudo will ask for a password to make sure you indeed want this program to have super user access. For security reasons, the password will not be shown as you type.

```
sudo apt-get update
```
Type this command to upgrade all the software on the Pi to their newest versions according to the new list of software obtained above.

```
sudo apt-get upgrade
```
After this is done, type this

```
sudo apt-get install nginx
```
to install Nginx. Type 'y' and press enter when it asks if you would like to use up x amount of disk space to isntall.

Now that Nginx is installed, we need to start it with this.

```
sudo service nginx start
```
With the service running, go ahead and navigate to your Server's IP adress in a web browser. If everything was done correctly you should see a "Welcome to Nginx" page. This is the default page for Nginx. So if we see this, then we know it's working.

By default Nginx serves its static content out of the /usr/share/nginx/www directory. However, the convention among the Linux community is to serve these files out of /var/www since this is commonly how Apache (Another popular but more heavy web server) is configured.

This folder doesn't exist by default so we're going to create it.

```
sudo mkdir /var/www
```
Before we proceed I should explain how Nginx virtual host configurations are organized. Nginx configuration files allow for a person to specify multiple sites that can be hosted by a single server. The convention is that each of these virtual host configurations is stored in its own file. Within /etc/nginx you'll see a sites-available folder, this is where these the virtual host files are stored. When Nginx actually starts up it looks at another folder, sites-enabled, to see if there are any configuration files enabled. To enable a new virtual host configuration you just make a symlink in the sites-enabled that points to the configuration file in the sites-available folder. And likewise if you wanted to stop serving a site you just remove the symlink for it in the sites-enabled folder.

So the process I just described is exactly what we're going to go through right now. If you look in the sites-enabled folder you'll just see a file called default. This is Nginx's default virtual host file that serves out /usr/share/nginx/www. I always like to start fresh, so we're going to go ahead and disable that one.

First we stop the Nginx server

```
sudo service nginx stop
```
Then we unlink the symbolic link from the site-enabled folder pointing to the default site configuration on the sites-available folder

```
sudo unlink /etc/nginx/sites-enabled/default
```
Now we want to make our own configuration. So let's navigate to the configuration directory and make an empty file with the "touch" command

```
cd /etc/nginx/sites-available/
sudo touch technicSolder
```
Now we open up the technicSolder file with a text editor. I like to use "nano"

```
sudo nano technicSolder
```
Type this as the configuration. Anything starting with a # doesn't need to be added. Those are just comments.

```
server {
        # The port to listen on. By default, any webserver is on port 80
        listen 80 default_server;

        # The location for the root of your web server
        root /var/www/TechnicSolder/public/;
        # The files to look for to open when no file is specified. For example, 192.168.1.111 will open the index.php page
        index index.php index.html index.htm;

        # Forward all requests to the TechnicSolders main file
        location / {
             try_files $uri $uri/ /index.php$is_args$args;
        }

        # Pass the PHP scripts to FastCGI server listening on /var/run/php5-fpm.sock
        location ~ \.php$ {
                try_files $uri /index.php =404;
                fastcgi_pass unix:/var/run/php5-fpm.sock;
                fastcgi_index index.php;
                fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
                include fastcgi_params;
        }
}
```

Press control+x to save and exit. When it asks if you want to modify storage buffer press 'y'. And press enter for the save name. If you get a permission denied message, it is because you left out to "sudo" in front of the command.

Now we will create a symbolic link to the TechnicSolder config in the sites-enabled directory

```
cd /etc/nginx/sites-enabled
sudo ln -s ../sites-available/technicSolder
```
And turn Nginx back on

```
sudo service nginx start
```
Nginx merely handles the web requests and will send the request over to PHP if PHP code needs to executed. Once PHP is done it returns the response back to Nginx. There are several different technologies for handling this communication between PHP and the web server. Aside from Apache, most web servers use one called FastCGI. So we're actually going to be installing PHP-FPM which is a FastCGI interface that will allow Nginx to send requests to PHP. Along with that we're also going to install a PHP extension called APC that greatly helps accelerate PHP's performance. Let's install them with the following command.

```
sudo apt-get install php5-fpm php-apc
```
After that the service should automatically be started and running. But we'll want to restart it to make sure that the APC extension got loaded.

```
sudo service php5-fpm restart
```
###Setting up TechnicSolder

####Downloading dependencies

Now we install the php extensions that TechnicSolder requires

```
sudo apt-get install php5 php5-cli php5-curl php5-gd php5-mcrypt php5-mysql
```
This might take a while. Then you will need Composer a PHP Dependency Manager.
(Ps. I am going to test but I think the curl install can be added with the others ^)

```
sudo apt-get install curl
```

After this is all done, we want to get the actual TechnicSolder. For that we will need git. It might already be installed.

```
sudo apt-get install git
```
Now we will go to /var/www with the change directory command where all of Nginx's server stuff are put.

```
cd /var/www
```
####Downloading Technic Solder

With git installed, we can now clone TechnicSolder to our server with the git clone command.

```
sudo git clone -b l4port https://github.com/TechnicPack/TechnicSolder.git
```

####Setting up the MySql database

Now that we have TechnicSolder installed, we need to create the database in which TechicSolder will store its information. For a database, we need to install mysql.

```
sudo apt-get install mysql-server
```
During the installation it will ask for a root password. Type in a password.

Now we launch the mysql shell on the root user.

```
mysql -u root -p
```
Type in the same password that you typed in during the installation of mysql

Now we create the technicSolder database. Don't forget the semicolon.

```
create database solder;
```
Now we select the database.

```
use solder;
```
Now we create a user that will be used to access the solder database by TechnicSolder. Replace "CHANGE THIS TO YOUR OWN PASSWORD" with another password

```
create user 'technicUser'@'localhost' IDENTIFIED BY 'CHANGE THIS TO YOUR OWN PASSWORD';
```
Then we give that user access to the solder database.

```
grant all privileges on solder.* to 'technicUser'@'localhost';
```
Then we reload the permissions system.

```
flush privileges;
```
And exit the mysql shell.

```
quit
```
To test the new user type

```
mysql -u technicUser -p
```
Type in the password you made for technicUser. If you get no errors than the database is setup fine.

Type quit to exit the mysql shell.

```
quit
```
####Configing TechincSolder

Now we navigate to the TechnicSolder application directory

```
cd /var/www/TechnicSolder/app
```
We can now copy the sample configs into the configs directory

```
sudo cp -r config-sample config
cd config
```
Then, we open database.php with nano to set up the database connection options.

```
sudo nano database.php
```
Go down to the connections array. In it there will be a mysql array

```php
/*
|--------------------------------------------------------------------------
| Database Connections
|--------------------------------------------------------------------------
|
| All of the database connections used by your application. Many of your
| applications will no doubt only use one connection; however, you have
| the freedom to specify as many connections as you can handle.
|
| All database work in Laravel is done through the PHP's PDO facilities,
| so make sure you have the PDO drivers for your particular database of
| choice installed on your machine.
|
*/

'connections' => array(

        'sqlite' => array(
                'driver'   => 'sqlite',
                'database' => 'application',
                'prefix'   => '',
        ),

        'mysql' => array(  # <<<<<==================== The Mysql array
                'driver'   => 'mysql',
                'host'     => '127.0.0.1',
                'database' => 'database',
                'username' => 'username',
                'password' => '',
                'charset'  => 'utf8',
                'prefix'   => '',
        ),

        'pgsql' => array(
                'driver'   => 'pgsql',
                'host'     => '127.0.0.1',
                'database' => 'database',
                'username' => 'root',
                'password' => '',
                'charset'  => 'utf8',
                'prefix'   => '',
                'schema'   => 'public',
        ),
```
We need to change the
1. Username to "technicUser"
2. Password to the password you created for the technicUser

Press control+x, 'y' to confirm save, and then finally enter to accept file name location.

Now we open up the solder.php with nano

```
sudo nano solder.php
```
Change the repo_location to this. Do not leave out the slash at the end.

(I still need to verify the repo location steps - Razors)
--------------- From here

/var/www/TechnicSolder/public/modpack/
Then change the mirror url to http://255.255.255.255/modpack/ where 255.255.255.255 is your networks raspberry pi's external ip. This is not the same as an internal ip. To get your raspberry pi's external ip type "curl ifconfig.me". If you need to, you can temporarily exit your nano session by pressing control+z. Then you type the command.

```
curl ifconfig.me
```
Copy down the external ip somewhere and then type

```
fg
```
to resume your nano session.

Then press control+x to exit, 'y' to save, and enter to confirm.
--------------- To here

```
sudo nano app.php
```
Change:
'key' => 'YourSecretKey!!!'
to a random 32 character string, if you do not change it, it will cause an error later. just make something up.
(Since this is used for the hash for encryption it is important for it to be random and not the same as other peoples. I took my solder api key and took 32 char of the 64 and pasted them there, its already random and unique, or you can make your own!)

example key only! do not use this one! 
'key' => '3k6j2l5l7k4l2k5k7j3n7m5k3l2k7h4c',

Type

```
cd ../../public
```
To go back 2 directories and into the public directory.

Now we create the modpack directory that we referenced in the solder.php config

```
sudo mkdir modpack
```
Then we give permissions to the resources folder. (If 775 does not work use 777)

```
sudo chmod -R 775 resources
```
Then we give the modpack folder permissions.

```
sudo chmod 775 -R modpack
```
Then we give the permission for Solder to store data.

```
cd ../app
sudo chmod 777 -R storage
```

```
cd ..
curl -sS https://getcomposer.org/installer | php
sudo chmod 775 composer.phar
php composer.phar update
```

####Migrating the database

Go to your TechnicSolder directory

```
cd /var/www/TechnicSolder
```
Type these two commands to set up composer, migrate and instantiate your TechnicSolder database.

```
php artisan migrate:install
php artisan migrate
```
If you get any errors, make sure your database.php configuration is correct.

####Configing users

Go to http://your_server_ip_adress.com/ You will be presented with a login page. Login with the email

```
admin@admin.com
```
and password
```
admin
```

Go to the configure solder>user management tab

Click edit for the default admin account.

Change the password and email to your own password and email.

From here, you can also add any other account that you wish to add.

####Webmin Setup:
If you want use webmin to help monitor your server information here are the steps, otherwise you may ignore this step.

```
sudo apt-get install perl libnet-ssleay-perl openssl libauthen-pam-perl libpam-runtime libio-pty-perl apt-show-versions python
```

```
wget http://prdownloads.sourceforge.net/webadmin/webmin_1.720_all.deb
dpkg --install webmin_1.720_all.deb
```

(If there are problems use: apt-get -f install)

to connect to webmin, go to:
``` 
https://your_server_ip_adress:10000
```

--------------------------------------------
If you need to be able to use webmin in ssl mode, do this:

```
sudo nano /etc/webmin/miniserv.conf
```

Change ssl=1 to ssl=0

then use:
```
/etc/init.d/webmin restart
```
then connect to https://your_server_ip_adress:10000