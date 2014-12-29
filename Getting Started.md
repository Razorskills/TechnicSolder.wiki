Technic Solder is a server-side PHP application based on the Laravel Framework. It's main goal is to provide delta encoded files for the Technic Launcher to process. This can include any type of file. Another goal is to process file check-sums to ensure the receiver is obtaining unaltered files.

## Before you begin...

You will need to setup your server with a proper software stack. Technic recommends a "LEMP" stack. This stands for Linux OS, (E)Nginx web server, MySQL database server, and dynamic content processor PHP. Here are some great guides from Digital Ocean.

Ubuntu 14.04: https://www.digitalocean.com/community/tutorials/how-to-install-linux-nginx-mysql-php-lemp-stack-on-ubuntu-14-04

Debian 7: https://www.digitalocean.com/community/tutorials/how-to-install-linux-nginx-mysql-php-lemp-stack-on-debian-7

Arch Linux: https://www.digitalocean.com/community/tutorials/how-to-install-lemp-nginx-mysql-php-stack-on-arch-linux

CentOS 7: https://www.digitalocean.com/community/tutorials/how-to-install-linux-nginx-mysql-php-lemp-stack-on-centos-7

##Installing

New to Solder v0.7 is Composer. Composer is a tool for dependency management in PHP. It allows you to declare the dependent libraries your project needs and it will install them in your project for you.

Linux/Unix/Mac OS X: https://getcomposer.org/doc/00-intro.md#installation-linux-unix-osx

Windows: https://getcomposer.org/doc/00-intro.md#installation-windows

Installing the program globally is recommended to ensure proper execution.

Before using Composer make sure to check for updates.

`sudo composer self-update`

***
### Installing using Composer

Composer allows for you to create the Solder application with a single command.

`composer create-project solder/solder <directory> --keep-vcs`

_Note: specifying <directory> will rename the folder composer installs solder to, otherwise the default is the project name, 'solder'.

_Note: If you prefer to test dev changes, please see the Manual installation below._

_Note: If you encounter the message "enter your GitHub credentials to go over the API rate limit" invoke composer with 'composer create-project solder/solder --prefer-source --no-interaction' to force it to use git for downloads instead of the api, this will require git to be installed (typically 'sudo apt-get install git')._

Composer will download the latest stable release tag from the GitHub repo, read the provided composer.json file, and install all necessary dependencies required by Solder.

**This will take a considerable amount of time. Be Patient.**

***
### Manual Installation

You can still install solder manually by cloning the GitHub repository and running a composer command.

HTTP: `git clone https://github.com/TechnicPack/TechnicSolder.git`

SSH: `git clone git@github.com:TechnicPack/TechnicSolder.git`

_Note: If you prefer to test dev changes, add `-b dev` to the clone command._

Next step is to copy the `app/config-sample` folder to `app/config` and make the necessary changes to suit your needs.

Now install the PHP dependencies from the root of the solder folder.

`composer install`

***
### Database Setup

Solder already comes pre-setup and configure to use SQLite. 

If you wish to use a different database, please make the necessary changes to app/config/database.php and run the DB migrations. 

`php artisan migrate:install`
`php artisan migrate`

***
### Platform Linking

`app/config/solder.php` has 2 values that need to be filled in:

* **repo_location:** This points to the location of your repo files either locally or remotely. If your Solder install is on the same box as your mod repository, you can fill in the absolute path to those files. This will greatly increase the speed in which md5's are calculated for your database. If your mod repository is hosted elsewhere, you can simply put the web accessible URL in for this value. Make sure to include a trailing slash in *both* cases.
* **mirror_url:** The mirror url is the web accessible url to your mod repository. If you are using a URL for repo_location you can just fill in the same value here.

Platform API Keys are now handled through the application itself. See "Configure Solder -> API Key Management"

***
### Log in!

Once you have Solder configured, just access it at the url you set it up on and log in.

The default user information is:

> Email: admin@admin.com

> Password: admin

Change this information as soon as you log in!