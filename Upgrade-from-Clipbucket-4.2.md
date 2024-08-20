# Starting situation
To see where we're going, you need to see where you come from ; here you are : 
* Using ClipBucket [4.2 RC1](https://github.com/arslancb/clipbucket/releases/tag/4974) _(Latest official release, released on 2019-01-31)_ without any specific issue relative to your system configuration
* Using PHP 5.6.X _(Latest PHP version compatible with ClipBucket [4.2 RC1](https://github.com/arslancb/clipbucket/releases/tag/4974), discontinued since 2019-01-10)_
* You want to upgrade ClipBucket to [5.X](https://github.com/MacWarrior/clipbucket-v5) ! 😄

# First situation : Upgrading your installation
1. Make a full backup of your DB
2. Make a full copy of your website
3. Upgrade your PHP to 7.0+ **(8.0+ recommended)**
4. Upgrade your MySQL to 5.6+ **(MariaDB 10.3+ recommended)**
5. Replace existing Clipbucket directory with [latest release](https://github.com/MacWarrior/clipbucket-v5/releases) or a [git clone](https://github.com/MacWarrior/clipbucket-v5.git) of this repository<br/>
**For now, git clone and usage of latest release (5.5.1-X) is more than recommended**
6. Replace _/upload/files/_ directory with your old one
7. Move all files from old _/upload/images/avatars/*_ to new _/upload/files/avatars/_ except _no_avatar*_ files
8. Copy your old _/upload/includes/**dbconnect.php**_ to new _/upload/includes/**config.php**_
9. Create new directories _/upload/files/avatars/_ , _/upload/files/cover_photos/_ and _/upload/files/logos/_ (With correct chmod and chown !)
10. Move all files from old _/upload/images/avatars/*_ to new _/upload/files/avatars/_ except _no_avatar*_ files
11. Login on /admin_area/login.php and then follow DB update instructions

Optionnal : 
* Remove php-imagick
* Remove gpac
* Remove flvtool2

# Second situation : Make a new installation
1. Make a full backup of your DB
2. Use [easy installation script](https://github.com/MacWarrior/clipbucket-v5/tree/master/utils)
3. Replace _/upload/files/_ directory with your old one
4. Create new directories _/upload/files/avatars/_ , _/upload/files/cover_photos/_ and _/upload/files/logos/_ (With correct chmod and chown !)
5. Move all files from old _/upload/images/avatars/*_ to new _/upload/files/avatars/_ except _no_avatar*_ files
6. Drop installed DB and then restore clipbucket DB with your backup
7. Login on /admin_area/login.php and then follow DB update instructions

# Finally
Welcome aboard adventurer !