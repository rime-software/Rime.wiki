# Rime Framework Installation
Many of the server dependencies for the Rime framework as as simple as installing and configuring PHP with Apache. Support and guides for getting your environment up and running is abundant. Here we will provide you some resources to get you started. 
## HHVM and FastCGI
There are many guides on how to install your preferred web server with the HHVM. A general installation for Debian, Ubuntu, and "Other" distributions can be found at http://hhvm.com/blog/1817/fastercgi-with-hhvm
If you get errors referring to the Hack Lang typechecker not being activated, you will find the binaries located within the bin of the compiled source for the HHVM. 
You could then set up a service or simply run a command such as 

_/usr/local/bin/hh_client /var/www/my_file.hh_

to have your files execute properly when editing.

Another, not recommended, solution is to simply disable the typechecker in your hhvm/php.ini 

_hhvm.hack.lang.auto_typecheck = false_

A sample config file for the HHVM can be found in Config/server.ini file in the Rime Framework.

## Running PHPUnit with the HHVM
To run PHPUnit tests with the HHVM, you simply have to specify the full path to the PHPUnit binary (or set up a shortcut). Running _hhvm phpunit --testsuite Dependencies_ will generally not work.

The proper syntax is _hhvm /usr/local/bin/phpunit --testsuite Dependencies_ (paths will vary based on installation)

## Routing Requests to HHVM (Apache)
You can specify how requests can be handled in Apache config files. Rime is configured by default to use an .htaccess file (you may need to enable this in your Apache httpd.config file).

`Options +FollowSymLinks`

`RewriteEngine On`

`RewriteCond %{REQUEST_URI} \.(php|hh)$`

`RewriteRule ^(.*)$ fcgi://127.0.0.1:9000/var/www/public_html/ [L,P,QSA]`

`RewriteCond %{REQUEST_FILENAME} !-f`

`RewriteCond %{REQUEST_URI} !\.(css|js|jpg|png)$`

`RewriteRule ^(.*)$ fcgi://127.0.0.1:9000/var/www/public_html/index.hh?/ [L,P,QSA]`


This will route all files excluding a few types of assets to the CGI server (HHVM) and route all requests through index.hh (unless a file like index.hh/php was requested). You may have to change the port (9000) and path (/var/www...) to your configurations.

## Run Tests
* Dependencies -  _hhvm /usr/local/bin/phpunit --testsuite Dependencies_

** TODO: Add test suite names for included packages