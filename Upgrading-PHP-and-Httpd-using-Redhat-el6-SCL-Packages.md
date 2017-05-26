Redhat documentation for SCL is available

https://access.redhat.com/documentation/en-US/Red_Hat_Developer_Toolset/1/html-single/Software_Collections_Guide/#sect-Enabling_Support_for_Software_Collections

Add the software repository

Log into rhn.usask.ca and add the Redhat software collection repository

First make sure server is up to date then install the packages from the SCL repository

    yum update

    yum install rh-php56-php rh-php56-php-pdo rh-php56-php-mysqlnd rh-php56-php-xml rh-php56-php-gd rh-php56-php-mbstrings httpd24-httpd

Edit php settings to allow larger file transfers

/etc/opt/rh/rh-php56/php.ini

    post_max_size = 2048M
    upload_max_file_size = 2048M
    memory_limit = 2048M

Edit httpd24-httpd settings we block some bots to reduce server load

cd /opt/rh/httpd24/root/etc/httpd/conf/httpd.conf adding

    <Directory "/opt/rh/httpd24/root/var/www/html/drupal">
    RewriteEngine on 
    RewriteBase /
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteRule ^(.*)$ index.php?q=$1 [L,QSA]
    SetEnvIfNoCase User-Agent "SemrushBot" bad_user
    SetEnvIfNoCase User-Agent "AhrefsBot" bad_user
    SetEnvIfNoCase User-Agent "bingbot" bad_user
    SetEnvIfNoCase User-Agent "Baiduspider" bad_user
    SetEnvIfNoCase User-Agent "Googlebot" bad_user
    SetEnvIfNoCase User-Agent "Yahoo! Slurp" bad_user
    SetEnvIfNoCase User-Agent "YandexBot" bad_user
    SetEnvIfNoCase User-Agent "YandexImages" bad_user
    SetEnvIfNoCase User-Agent "DotBot" bad_user

    Options Indexes
    FollowSymLinks                                                                                                        
    AllowOverride none                                                                                                            
    Require all granted
    </Directory>

    ProxyRequests Off
    ProxyPreserveHost On
    <Proxy *>
       AddDefaultCharset off
       Order deny,allow
       Allow from all
    </Proxy>
    ProxyPass /adore-djatoka http://yourserver.com:8080/adore-djatoka
    ProxyPassReverse /adore-djatoka http://yourserver.com:8080/adore-djatoka

 
Turn off old apache
    
    /etc/init.d/httpd stop

Disable automatic httpd start
    
    chkconfig httpd off 345

Copy drupal to new apache directory

    cp /var/www/html/drupal /opt/rh/httpd24/root/var/www/html/

Enable httpd24-httpd

    chkconfig httpd24-httpd on 345