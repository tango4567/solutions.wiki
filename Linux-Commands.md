Welcome to the solutions wiki!
Linux Commands


| Type | Command |
|----------|----------|
|Find or search file|`sudo find /etc -name "my.cnf" -or -name "mysql.conf.d"`|
|Update|`sudo apt update`|
|Check mysql status|`sudo systemctl status mysql.service`|
|Connect to host|`ssh hostname@XX.XX.XX.XX`<br>(replace with your host-name and IP address)|
|Grep mysql|`sudo netstat -tuln \| grep 3306`|
|Installing Mariadb-server<br>(replaced with mysql-server)|`sudo apt-get install mariadb-server`|
|Change file permission (ugo)<br>u=users, g=groups, o=others|`sudo chmod ugo=rwx XXXX`<br>(XXX need to replace with your file or folder name)|
|List with details|`ls -l`|
|Active Internet connections|`sudo netstat`|
|To remove|`sudo apt autoremove`|
|Installing [UFW](https://wiki.ubuntu.com/UncomplicatedFirewall)|`sudo apt install ufw`|
|All currently available<br>[UFW](https://wiki.ubuntu.com/UncomplicatedFirewall) application profiles|`sudo ufw app list`|
|Installing phpmyadmin with<br>required php packages|`sudo apt install phpmyadmin php-mbstring php-zip php-gd php-json php-curl`|
|Enable phpmyadmin|1. You need to add phpmyadmin to the apache configuration:<br>`sudo nano /etc/apache2/apache2.conf`<br> 2. Add phpmyadmin config to the file at last<br>`Include /etc/phpmyadmin/apache.conf`<br> 3. Restart Apache2<br>`sudo service apache2 restart`|
|||
|||
|||
|||
|||