Technic Solder is a server-side PHP application based on the Laravel Framework. It's main goal is to provide delta encoded files for the Technic Launcher to process. This can include any type of file. Another goal is to process file checksums to ensure the receiver is obtaining unaltered files.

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

`composer create-project solder/solder`

_Note: If a stable release is not found or you prefer to test dev changes, add `-sdev`._

Composer will download the latest stable release tag from the GitHub repo, read the provided composer.json file, and install all necessary dependencies required by Solder.

**This will take a considerable amount of time. Be Patient.**

***
### Manual Installation

You can still install solder manually by cloning the GitHub repository and running a composer command.

HTTP: `git clone https://github.com/TechnicPack/TechnicSolder.git`
SSH: `git clone git@github.com:TechnicPack/TechnicSolder.git`

_Note: If you prefer to test dev changes, add `-b dev` to the clone command._

Next step is to copy the `app/config-sample` folder to `app/config` and make the nesscary changes to suit your needs.

Now install the PHP dependencies from the root of the solder folder.

`composer install`

***
### Database Setup

Solder already comes pre-setup and configure to use SQLite. If you wish to use a different database, please make the necessary changes to app/config/database.php and run the DB migrations. 

`php artisan migrate:install`
`php artisan migrate`