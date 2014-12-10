# Ubuntu/Debian

## Installing Git
1. __sudo apt-get install git__
* Clone the Github repo, __git clone git://github.com/moloch--/RootTheBox.git__
* Switch into the repo directory, __cd RootTheBox__

## Install Dependancies 
1. Run the dependency installation script, __sudo ./setup/depends.sh__ follow on screen prompts

If you are on any operating system other than Ubuntu/Debian, you will need to install the [dependancies](https://github.com/moloch--/RootTheBox/wiki/Dependancies) manually, or at least until I get around to improving the setup script. 

## Database Setup
Root the Box supports MySQL, SQLite, and Postgres. However, it is recommended that you use MySQL.

### MySQL
1.  Login to mysql **mysql -u root -p**
* Create a local user __create user '\<user\>'@'localhost' identified by '\<password\>';__   Remember your \<user\> and \<password\>, we'll need these later.
* Create the database __create database rootthebox;__
* Setup database permissions __grant all on rootthebox.* to '\<user\>'@'localhost';__

### Postgres
1. You will need to install the Python Postgres driver, this _is not_ automatically installed by the setup scripts, you can easily install it using __sudo pip install py-postgresql__
* Updated your configuration file accordingly

### SQLite
1. No setup required, just edit your .cfg file; find the __[Database]__ section and set __dialect__ to __sqlite__ a database file will be created based on the __name__ setting.

## Application Configuration
* First create a default configuration file by executing the following command:

`./rootthebox.py --save` 

This should create a file in `files/rootthebox.cfg` with the default config; please note that this the `./files/` directory is the only directory that the application user needs access to. These directories can also be optionally changed via the command line interface or thru the config file.

* Find the __[Database]__ section, and edit settings accordingly.
* Be sure to add whitelist any IP addresses that need access to the admin interface. This can be done by editing the __admin_ips__ setting, in the __[Security]__ section.
* Ensure that __domain__ is set correctly under the __[Server]__ section, this will be used for websocket connections; if any real-time features are not working properly (notifications, scoreboards, etc) this setting is most likely incorrect.
* For production deployments it is imperative to set __bootstrap__ is set to __production__ and __debug__ to __False__, it is also recommended to set the database password to __RUNTIME__.

Edit any other applicable settings, please note that you can also modify __[Game]__ settings from the administrative web interface later. For an explanation of each settings please see the [configuration details](https://github.com/moloch--/RootTheBox/wiki/Configuration-File-Details) page.

## Setup and Bootstrap
1. Create and initialize the database tables __./rootthebox.py --setup=prod__, you only need to do this once.
* Optionally run __./rootthebox.py --xml__ to import any XML file(s), you can also import/export XML files later through the web interface.
* You may also optionally recompile the Windows botnet binaries if you don't trust the ones from the repo, this can be done using the __bot/build_bot.py__ script (requires Py2Exe).
* Run the application __./rootthebox.py --start__
* Open a Web browser and go to _http://\<domain\>:\<port\>_ and you should be greeted with a splash screen.

If everything seems to be working move on to the [game setup](https://github.com/moloch--/RootTheBox/wiki/Game-Setup-Tutorial).