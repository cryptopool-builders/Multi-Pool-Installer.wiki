The following minimal hardware requirements are suggested for production deployments:

## YiiMP Single Server Install with or without WireGuard

Role | OS Version | Recommended RAM | Disk Space
:--|:--|:--|:-:
 Single Server | Ubuntu 16.04 | 2-8+ GB | 55+ GB

## YiiMP Multi Server Install with or without WireGuard
 
Role | OS Version | Recommended Ram | Disk Space
:--|:--|:--|:-:
Web Server | Ubuntu 16.04 | 2GB | 20 GB
DB Server | Ubuntu 16.04 | 2GB+ | 25 GB
Stratum Server | Ubuntu 16.04 | 2GB | 20 GB 
Daemon Server | Ubuntu 16.04 only | 8GB+ | 55+ GB





Requires that you be under the root account for the initial setup. Some providers setup your servers with a user account already created. If this is the case and you are logged in to your server as a user, you MUST:

```
sudo su -l
```
to drop to the root user. Once you are under root you can run the following command:

```
curl https://raw.githubusercontent.com/cryptopool-builders/Multi-Pool-Installer/master/bootstrap.sh | bash
```
This will prompt you to create a new user account, it has to be a new account. It can not be any accounts already added to the system.

