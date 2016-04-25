Important
-----------
This wiki, especially requirements and installation parts, refers to the v2_symfony branch.

# Requirements
## PHP and webserver
QualityForms relies on PHP 5.5, with [PHP MongoDB driver](https://pecl.php.net/package/mongodb) 
The extension [php-mongo library](https://github.com/mongodb/mongo-php-library), used to work more friendly  with the driver, is automatically loaded by composer.  
This application was tested on HTTP server Apache 2.4. 

##Database
Qualityforms is made up to [MongoDB](www.mongodb.org) database, 3.0 or newer. 

##Composer
You will need to use [composer](https://getcomposer.org/download/) to install or update project's dependencies. 

# Installation
- Clone repository in your project.
- In command line interface, browse to your project folder.
- Run composer command : `composer update`.   
_At this step, if some errors occurs during composer update, please try to adjust folder writing rules_   
It will ask you a series of questions to set database connexion.
- Apache configuration : In order to allow url rewrtiting, you'll need to add the following code in your Apache sites configuration files :      
`<Directory "/you/project/path/web">
 <IfModule mod_rewrite.c>`  
            `Options -MultiViews`   
            `RewriteEngine On`    
            `RewriteCond %{REQUEST_FILENAME} !-f`    
            `RewriteRule ^(.*)$ app_dev.php [QSA,L]`    
        `</IfModule>`    
`</Directory>`



# Features

