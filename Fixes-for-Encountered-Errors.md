# Fixes for Encountered Errors

## MYSQL/MariaDB
### Error
ERROR 2002 (HY000): Can't connect to local server through socket '/tmp/mysql.sock' (2)
### Fix
If brew was used to install mariadb, run 

* `brew uninstall mariadb`
* `brew services restart httpd`
* check the homebrew folder under opt to see if MariaDB folder has been completely removed
* find and delete etc/my.cnf, my.cnf.d, my.cnf.default, var/mysql/ under homebrew folder
* `brew services restart httpd`
* `brew mariadb install`
* `brew services start mariadb`
* `MariaDB-secure-installation`

