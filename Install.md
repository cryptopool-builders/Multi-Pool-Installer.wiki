Requires that you be under the root account for the initial setup. Some providers setup your servers with a user account already created. If this is the case and you are logged in to your server as a user, you MUST:

```
sudo su -l
```
to drop to the root user. Once you are under root you can run the following command:

```
curl https://raw.githubusercontent.com/cryptopool-builders/Multi-Pool-Installer/master/bootstrap.sh | bash
```
This will prompt you to create a new user account, it has to be a new account. It can not be any accounts already added to the system.

After the new user is created you **MUST reboot** the server and log in as that newly created user. Do NOT _su_ to the user and try to continue, the installer will not let you. 

### YiiMP Single Server

The Yiimp Single Server Install is recommend for private or very small pools. It is recommended to have at least 4GB ram in order to function properly.

