# Setup - Ubuntu/Debian

1. Install Git **sudo apt-get install git**

2. Clone the Github repo 

    a) **git clone git://github.com/moloch--/RootTheBox.git**

    b) **cd RootTheBox**

3. Run the dependency installation script 

    a) **sudo ./setup/depends.sh**

    b) Follow on screen prompts

4. Create the database and user

    a) Login to mysql **mysql -u root -p**

    b) Create a local user **create user '\<user\>'@'localhost' identified by '\<password\>';**   where \<user\> and \<password\>, are the same as specified in **rootthebox.cfg**

    c) Create the database **create database rtb;**

    d) Make permissions **grant all on rtb.* to '\<user\>'@'localhost';**

    e) Exit MySQL **exit;**

5. Edit **rootthebox.cfg** using a text editor; change any applicable settings.

   a) Be sure to edit **domain** to your local IP or your domain name

   b) Be sure to add any IPs that need access to the admin interface to **admin_ips**

6. Create and init the database tables **python . create bootstrap**

    a) Optionally run **python . setup \<file\>** to execute a game setup script.  See **setup/game.py** for example code; if no file is specified this script will run.

8. Run the application **python . serve**

8. Open browser to _http://\<domain\>:8888_ (port/etc can be changed in .cfg file)