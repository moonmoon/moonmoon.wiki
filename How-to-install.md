# How to install

## On a shared hosting

* Fetch a copy of the sources:
  - The last version, by downloading https://github.com/moonmoon/moonmoon/archive/master.zip 
    (warning, it may be instable!);
  - The last release, by going on https://github.com/moonmoon/moonmoon/releases and 
    downloading the last stable one.
* Extract the zip file on your computer
* Upload the extracted files your shared hosting server using your FTP client. 
  If your hosting provider offers FTP and SFTP, prefer the last one, as the connection 
  will be established over a secure channel.
* Make the following files / folders writable by the user executing the web server 
  (most of the time, `www-data`):
    - custom/people.opml
    - custom/config.yml
    - admin/inc/pwd.inc.php
    - cache
* Go to `http(s)://yourdomain.tld/install.php` with your browser
* Remove the file `install.php`
* Profit!

## On a dedicated server (where a web server is already installed)

* Download composer: `wget https://getcomposer.org/composer.phar`
* Fetch a copy of the sources:
  - The last version, by downloading a copy of `master`: `wget https://github.com/moonmoon/moonmoon/archive/master.zip` (warning, it may be instable!);
  - The last release, by going on https://github.com/moonmoon/moonmoon/releases and downloading the last stable one.
* Extract the files by running: `unzip <thefile.zip>`
* Make the following files / folders writable by the user executing the web server 
  (most of the time, `www-data`):
    - custom/people.opml
    - custom/config.yml
    - admin/inc/pwd.inc.php
    - cache
* Install the package `php-xml` (as root):
    - On Debian and derivatives (Ubuntu): `apt-get install php-xml`
    - On CentOS / Red Hat : `yum install php-xml`
* Inside the extracted repository, run ` php composer.phar install --no-dev`
* Go to `http(s)://yourserver.tld/install.php` with your browser
* Remove the file `install.php`
* Profit!