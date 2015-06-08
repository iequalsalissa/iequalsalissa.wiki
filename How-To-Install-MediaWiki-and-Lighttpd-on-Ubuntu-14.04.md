# How To Install MediaWiki and Lighttpd on Ubuntu 14.04

### Introduction

MediaWiki is a popular open source wiki platform that can be used for public or internal collaborative content publishing. MediaWiki is used for many of the most popular wikis on the internet including Wikipedia, which also happens to be the site that the project was originally designed to serve.

In this guide, we will be setting up the latest version of MediaWiki on an Ubuntu 14.04 server. We will use the Lighttpd web server to make the actual content available, PHP-FPM to handle dynamic processing, and MySQL to store our wiki's data.

### Important information about Lighttpd:

* Default document root: `/var/www`
* Default Directory: `index.html`
* Config files: `/etc/lighttpd`
* Main Config file: `/etc/lighttpd/lighttpd.conf`

### Prerequisites

* To complete this guide, you should have access to a clean Ubuntu 14.04 server instance. On this system, you should have a non-root user configured with `sudo` privileges for administrative tasks. You can learn how to set this up by following our [Ubuntu 14.04 initial server setup guide](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-14-04).

* If you need help with connecting to your droplet using SSH, please visit the [How To Connect To Your Droplet with SSH](https://www.digitalocean.com/community/tutorials/how-to-connect-to-your-droplet-with-ssh) tutorial.

* Throughout this article we will be using the GNU nano text editor to view files.

>Example command:

```command
nano /etc/lighttpd/lighttpd.conf
```

* This tutorial uses Lynx as the example browser. To install Lynx, please type the following command:

```command
sudo apt-get install lynx-cur
```

* We will be using `111.111.111.111` as the generic IP address in the examples - if you see this IP address throughout the tutorial, remember to replace it with your own server’s IP address.

* It is always a good idea to make sure your system is up to date before making any changes. Run the following commands to get any updates you might have missed:

```command
sudo apt-get update
sudo apt-get upgrade
```
When you are ready to continue, log into your server with your `sudo` user and get started below.

**Note:** When working with your `sudo` user, you may be prompted to enter your password to complete certain tasks.


## Step 1 — Installing MySQL

First we will install MySQL and set-up our root account. We will be configuring MySQL later in the tutorial.
Install `mysql-server` and `php5-mysql` by running the following command:

```command
sudo apt-get install mysql-server php5-mysql
```

Accept prompt by typing in `y`.

During the installation, you will be prompted to set your root password for MySQL. When setting up a password, always remember to follow [best practices for secure passwords](https://www.digitalocean.com/community/questions/how-do-i-choose-a-secure-password):

![First MySQL Password prompt - enter password for root user.](http://i.imgur.com/5fWnCVG.png)

You will be asked to type in the password again to confirm your password:

![Repeat password for the MySQL root user (Confirm Password)](http://i.imgur.com/N6P1S5E.png)

**Note:** Make sure to remember this password - you will need it later in the tutorial when we set up MediaWiki.

Use the following command to initialize the MySQL data directory and create tables:
```command
sudo mysql_install_db
```
Run this installation script to configure your MySQL security settings.

This script allows you to:

* Set root user passwords.
* Remove anonymous user accounts.
* Remove test databases and users.
* Remove outside accounts.

```command
sudo /usr/bin/mysql_secure_installation
```
Since we just set up the root password, there isn’t any reason to reset it - answer `n` to the first prompt.
For increased security, answer `y` to the rest of the prompts in the configuration.

## Step 2 - Installing the Lighttpd Web Server

In this step we are going to install our web server and then verify that it has installed correctly by viewing the placeholder page in the browser.
First we need to install Lighttpd:

```command
sudo apt-get install lighttpd
```
Accept the prompt by typing in `y`.
If you would like to verify that Lighttpd was successfully installed, point your browser to your IP address:

```command
lynx http://111.111.111.111
```

**Note:** If the Placeholder page is not displaying, try adding `index.lighttpd.html` to the end of your IP address:


```command
lynx http://111.111.111.111/index.lighttpd.html
```
Type `q` to quit the browser and then `y` when asked if you would like to exit.

![Lightt-d Placeholder page](http://i.imgur.com/ACaBZCl.png)

## Step 3 - Installing and Enabling PHP-FPM

We are going to install PHP-FPM and then edit the config files so PHP-FPM and Lighttpd are able to communicate.
### Installing PHP-FPM

```command
sudo apt-get install php5-fpm php5
```
### Configuring PHP-FPM for Lighttpd

We are going to use a TCP connection to configure PHP-FPM and Lighttpd. First we need to configure PHP-FPM to listen on port `:9000` on the `localhost`.

```command
sudo nano /etc/php5/fpm/pool.d/www.conf
```
Comment the line `listen = /var/run/php-fpm.sock` and then add `listen = 127.0.0.1:9000`. Once this is complete, do a `CTRL`+`x`, type `y` to save, and then `Enter`.
**Original text in** `/etc/php5/fpm/pool.d/www.conf`:

```
listen = /var/run/php5-fpm.sock
```
**Replace with:**

```
;listen = /var/run/php5-fpm.sock
listen = 127.0.0.1:9000
```
Next reload PHP-FPM to finalize changes:

```command
sudo service php5-fpm reload
```
### Configuring Lighttpd for PHP-fpm

Now that we’ve edited the PHP-FPM configuration, we will need to update the Lighttpd configuration to look for PHP-FPM.

We will be editing the Lighttpd config file, but before we do it is generally a good idea to make a backup - this way if something goes wrong, we will still have the original `config` file.

Change the directory to `/etc/lighttpd/conf-available/`:

```command
cd /etc/lighttpd/conf-available/
```

Create a backup `config` file:

```command
sudo cp 15-fastcgi-php.conf 15-fastcgi-php.conf.bak
```

Open the Lighttpd config file using `nano`:

```command
sudo nano 15-fastcgi-php.conf
```

Replace the `socket` line with `host` and `port` lines:

**Original text in** `/etc/lighttpd/conf-available/15-fastcgi-php.conf`:

```

“socket” => “/var/run/php5-fpm.sock”
“broken-scriptfilename” => “enable”

```

**Replace with:**

```

“host” => “127.0.0.1”
“port” => “9000”
“broken-scriptfilename” => “enable”

```

**Warning:** Use a different port number if `:9000` is already in use.

Once this is complete, do a `CTRL`+`x`, type `y` to save, and then `Enter`.

Reload Lighttpd to finalize changes:

```command
sudo service lighttpd force-reload
```
Enable `fastcgi` and `fastcgi-php`:

```command
sudo lighttpd-enable-mod fastcgi fastcgi-php
```
Reload Lighttpd one more time to finalize changes:

```command
sudo service lighttpd force-reload
```
### Installing and Configuring Optional PHP Modules for MediaWiki

To view the optional `php` modules available, type the following command:

```command
apt-cache search php5
```
We recommend the following `php` modules when installing MediaWiki:

```command
sudo apt-get install php5-intl php5-gd texlive php5-xcache
```

Accept prompt by typing in `y`.
* `php5-intl` -
Increases the ease of internalization.

* `php5-gd`-
Allows the handling of graphics directly from `php` scripts.

* `texlive` -
Typesetting & mathematical formulas.

* `php5-xcache` -
Increases speed and efficiency.
Reload to finalize changes:

```command
sudo service lighttpd force-reload
```

## Step 4 - Configuring MySQL for MediaWiki

Earlier in the tutorial we installed MySQL, now we will be configuring it to store our information for our wiki. This is where you will set-up your database and user log-in information.

Log into MySQL using the root password we set up earlier in the tutorial:

```command
mysql -u root -p
```
Once logged in, your prompt will change to:

![Imgur](http://i.imgur.com/Hvm1WBX.png)

Create the database for your wiki (ex. my_database):

```custom_prefix(mysql>)
CREATE DATABASE my_database;
```
After every command besides `exit`, you should see the following output:

`Query OK, 1 row affected (0.00 sec)`
Configure the database and create credentials for MediaWiki - `my_database` is the database name we set up in the last step, `my_user` is the username you or your user will log-in with, and then replace `password` with the user’s secure password.

```custom_prefix(mysql>)
GRANT INDEX, CREATE, SELECT, INSERT, UPDATE, DELETE, ALTER, LOCK TABLES ON my_database.* TO 'my_user'@'localhost' IDENTIFIED BY 'password';
```
Reload privileges to confirm changes:

```custom_prefix(mysql>)
FLUSH PRIVILEGES;
```
Exit MySQL and return to the normal prompt:

```custom_prefix(mysql>)
exit
```

## Step 5- Downloading MediaWiki

In Step 5 we will be downloading and extracting the latest version of MediaWiki. To make sure you are getting the most up-to-date version, we recommend downloading MediaWiki directly from [wikimedia.org](http://releases.wikimedia.org/mediawiki/) and updating the address in the command below.

Download MediaWiki:

```command
sudo curl -O http://releases.wikimedia.org/mediawiki/1.24/mediawiki-1.24.2.tar.gz
```
After the file has been downloaded it will need to be extracted:

```command
sudo tar xvzf mediawiki-*.tar.gz
```
Then all of the associated mediawiki files will need to be moved to Lighttpd’s root directory:

```command
sudo mv mediawiki-1.24.2/* /var/www/
```

## Step 6 - Installing MediaWiki

After MediaWiki has been downloaded, it needs to be configured and installed. In this step we will also be setting up a wiki user account that we will use to log-in.

Open the MediaWiki set-up in your browser:

```command
sudo lynx http://111.111.111.111
```
Type in `A` to accept all cookies.

Your screen will read **LocalSettings.php not found** - don't be alarmed - that's perfectly fine because we haven't downloaded it yet.

Move your cursor to **set up the wiki** and then press the `right arrow` key.

![MediaWiki screen - LocalSettings.php not found. Please set up the wiki first.](http://i.imgur.com/bjSPrbb.png)

Change the language if needed by moving the cursor to the setting and pressing the `right arrow` key.
Move the cursor to **Continue*( and press the `right arrow` key.

![MediaWiki Language Configuration + Continue](http://i.imgur.com/u38lnJR.png)

The next screen will show the results of the Environment check and the Terms of Service. The screen should read that the environment has been checked and you can install MediaWiki.

![MediaWiki Environment Check](http://i.imgur.com/LzIxzTq.png)

Make sure **MySQL** is selected as the database.

Move the cursor to first line and fill in `localhost`.

In the next line, type in the name of the database you created when you configured MySQL - we used `my_database` in this tutorial.

Leave the next line empty.

Leave the next line autofilled as `root`.

Enter the root password that you set up when you configured MySQL.

Move the cursor to **Continue** and press the `right arrow` key.

![MediaWiki MySQL setup page - localhost, database name, root login information.]
(http://i.imgur.com/N6gvML1.png)

Leave **Use the same account as for installation** checked.

Leave the **Database Username** and **Database Password** fields blank.

Check **Create the account if it does not already exist** by pressing the `right arrow` key.

Leave **InnoDB** checked.

Leave **Binary** checked.

Move the cursor to **Continue** and press the `right arrow` key.

![MediaWiki Account Settings configuration](http://i.imgur.com/ZnJZ7vi.png)

Type in what you would like your Wiki to be called - ex. `StinkyCheese Wiki`.

Select the **Project Namespace** option.

Enter the username you would like to use to log into the Wiki - ex. `cheeseuser`.

![MediaWiki wiki setup - Name your wiki, project namespace, Username and password](http://i.imgur.com/QqbzCjW.png)

Enter the password you would like your user to provide when logging in.

Confirm the password by entering it again.

Enter the email address of the user (this step is optional, but recommended - if the user forgets their password, they will need this filled out to request a new one).

If you would like to further configure your wiki, then select **Ask me more questions**. If you would like to skip directly to installing your wiki, select **I’m bored already, just install the wiki**.

For this tutorial, we are going to select **I’m bored already, just install the wiki** so we can proceed to the next step.

Move the cursor to **Continue** and press the `right arrow` key to install.

![MediaWiki account setup - confirm password, enter email address, subscribe, continue or skip remaining configuration](http://i.imgur.com/0pHXup3.png)

Move the cursor to **Continue** and press the `right arrow` key again.

The next screen is the install checklist.

If everything looks complete, move the cursor **Continue** and press the `right arrow` key.

![MediaWiki Installation checklist](http://i.imgur.com/rnjlI2F.png)

Next, move the cursor to **Download the LocalSettings.php** and Download by pressing `Enter`, then `D`.
Move down to **Save to disk** and press `Enter`.

The prompt should ask you to enter a filename, press `Enter` to confirm `LocalSettings.php` as your filename.

**Note:** The **L** and the **S** in `LocalSettings.php` are capitalized, keep in mind that the filename is case sensitive!

Press `q` and then `y` to quit.

![MediaWiki Download LocalSettings.php](http://i.imgur.com/bFpLUzu.png)

Move the file to the Lighttpd root directory:

```command
sudo mv LocalSettings.php /var/www/
```
Point your browser to your IP address to view your wiki’s login page:

```command
lynx http://111.111.111.111
```

`A` to always accept cookies from this site.
Congrats! MediaWiki was successfully installed.

![MediaWiki has been successfully installed.](http://i.imgur.com/BHdeSXV.png)

Next we are going to click **Log in**.

![MediaWiki Log in screen](http://i.imgur.com/X9ONddI.png)

Use your username and credentials that you previously set up to log-in - we used `cheeseuser` in the example for the username.

![MediaWiki Log in screen](http://i.imgur.com/qakasoF.png)

### Conclusion
Now that you have installed & configured Lighttpd, MySQL, PHP-FPM and MediaWiki, you are ready start creating and customizing your Wiki!
### Where to go from here:

[How To Customize MediaWiki Using the LocalSettings.php File](https://www.digitalocean.com/community/tutorials/how-to-customize-mediawiki-using-the-localsettings-php-file).