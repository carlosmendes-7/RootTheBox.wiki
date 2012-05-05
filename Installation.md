# Setup - Ubuntu/Debian

1. Install Git **sudo apt-get install git-all**

2. Clone the Github repo 

    a) **git clone git://github.com/moloch--/RootTheBox.git**

    b) **cd RootTheBox**

3. Run the dependency installation script 

    a) **chmod +x ./setup/depends.sh**

    b) **sudo ./setup/depends.sh**

4. Create the database and user

    a) Login to mysql **mysql -u root -p**

    b) Create a local user **create user 'rtbUser'@'localhost' identified by 'rtbUser';** we recommend you change the user/password, if you do update the db connection string in ./models/\_\_init\_\_.py

    c) Create the database **create database rtb;**

    d) Make permissions **grant all on rtb.* to 'rtbUser'@'localhost';**

    e) Exit MySQL **exit;**

5. Create database tables **python . create**

6. Run bootstrap **python -c "import setup.auth"** if you are in a production environment open up the /setup/auth.py file and set DEV_ENVIRON to False

7. Run the application **python . serve**

8. Open browser to _http://localhost:8888_