-Work in progress-
### Installation with shell access
1. First thing is first, clone Solder into a directory on your web box. You will want to setup Apache, nginx, or whatever you are using to use the "public" folder as the document root. This way the main Solder operating files are not publicly available through the web.
2. Copy application/config-sample to application/config and public/.htaccess-sample to public/.htaccess. Edit the files in the config directory to your liking. The only two files that currently require editing are database.php and solder.php. You will also want to give your box permissions to write to the storage folder. You can do this with a chmod or whatever you prefer.
3. Modify the following values in solder.php
   * repo_location: This points to the location of your repository files either locally or remotely. If your Solder install is on the same server as your mod repository, you can fill in the absolute path to those files. This will greatly increase the speed in which md5's are calculated for your database. If your mod repository is hosted elsewhere, you can simply put the web accessible URL in for this value. Make sure to include a trailing slash in both cases.
   * mirror_url: This is the web accessible URL to your mod repository. If you are using a URL for repo_location you can just fill in the same value here.
4. Run the following commands from the root solder folder:
   * php artisan migrate:install
   * php artisan migrate
5. Log in to solder at the URL you installed it to. ## The default username and password is "admin@admin.com" and "admin".

### Installation without shell access (e.g. Shared hosting)
The instructions for this is identical to the instructions above, but instead of doing the installation directly on a remote server, you install it to a local server on your computer and run the commands.
After that, you copy the MySQL database to your remote server.

You can also run a cron job in the main solder directory (Not the public folder!) to execute the commands if possible.

Some hosts will execute the commands if you just ask them to (Make sure to have them execute the commands in the main solder folder, not your Public_html or something!)