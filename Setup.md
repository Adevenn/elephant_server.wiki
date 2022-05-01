On this page, I will explain how to set up my_netia.

The whole app is divided in 3 parts. Database, Server App and Client app.\
I personally use a raspberry to host my server and database.
I don't recommend this.\
The best way is to separate database and server and secure your network as much as possible (look at network segmentation e.g.).

I suggest to add a CRON task on each server to start the app when the server boot.

#  Database:

Install PostgreSQL on your database server. https://www.postgresql.org/download/ \
(configure users, password, access, rules, ...)\

Once your server is ready, import config file from https://github.com/Adevenn/my_netia_server
\
Check if psql is in the PATH, then type this command to import the schemas inside your database
>`psql -d database_name -f backup_my_netia_database`

https://www.postgresql.org/docs/9.1/backup-dump.html \
(DON'T modify the config file, just import it)

Add a CRON task in your server to make the app start on reboot\
>`crontab -e`\
>`@reboot ./path/to/your/file`

Once done, your database is ready to store your datas !


# Server:

Copy, paste the my_netia_server_<Your_OS>.exe file from https://github.com/Adevenn/my_netia_server to your server.\
Start the server and add args needed [AuthUsername, AuthPassword, DataUsername, DataPassword]

And please, give hackers some stuff and secure your server ...\
(add new user, delete pi user, auto updates, firewall with ufw, ...)

# Client:

> https://github.com/Adevenn/my_netia_client/wiki/Setup