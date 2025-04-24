# Easy installation script
*Easy installation scripts are only made for local / dev environments setup, be aware of your system security if going live !*
## Available scripts
Easy installation scripts are available for : 
- [Debian 10 to 12](https://github.com/MacWarrior/clipbucket-v5/blob/master/utils/install_debian-ubuntu.sh)
- [Ubuntu 22.04 to 24.04](https://github.com/MacWarrior/clipbucket-v5/blob/master/utils/install_debian-ubuntu.sh)
- CentOS 7 with [Apache 2, MariaDB & PHP 7.3](https://github.com/MacWarrior/clipbucket-v5/blob/master/utils/install_centos7-apache.sh) or with [Apache 2, MySQL 8 & PHP 7.4](https://github.com/MacWarrior/clipbucket-v5/blob/master/utils/install_centos7-mysql8-php74-apache.sh)
- [Windows 10 & 11](https://github.com/MacWarrior/clipbucket-v5/blob/master/utils/install_windows.bat) with Nginx, MariaDB & PHP 8.3
## How-to
*These scripts are made to run on clean systems, and must be launched with root user*
- Download raw script, then run it, it's that easy

# Manual installation
- Install Apache2 or Nginx [Nginx recommended]
- Install MySQL or MariaDB [MariaDB recommended]
- Install FFMpeg, FFProbe & MediaInfo
- Install PHP [At least 8.0, 8.3+ recommended ; PHP-FPM recommended]
- Use git to clone repository : 
`git clone https://github.com/MacWarrior/clipbucket-v5.git`
- Create your vhost pointing to /upload/ sub-directory
- Open website and follow installation process

***

# Nginx
When using Nginx, you have to specify Vhost rules ; here is our [default vhost](https://github.com/MacWarrior/clipbucket-v5/blob/master/upload/docs/nginx_vhost)