LAMP

Instalar y configurar LAMP

yum install httpd mariadb-server mariadb php php-mysql php-gd php-pear php-cli php-common
Configuramos Apache para Linux Centos LAMP

-Activamos el servicio de apache y lo ejecutamos

systemctl enable httpd.service
systemctl start httpd.service
-Verificamos configuración de apache

apachectl configtest
-Abrimos un browser y navegamos a la ip de nuestro servidor



Configuramos Mariadb para Linux Centos LAMP

-Activamos el servicio mariadb y lo ejecutamos

systemctl enable mariadb.service
systemctl start mariadb.service
-Aseguramos nuestra configuración de mariadb. La contraseña de root de mariadb apenas instalamos no existe, por ello damos Enter, después dejamos los valores por default y escribimos una contraseña cuando se nos pida

/usr/bin/mysql_secure_installation


Set root password? [Y/n] 
New password: 
Re-enter new password: 
Remove anonymous users? [Y/n]
Disallow root login remotely? [Y/n]  pulsamos NO
Remove anonymous users? [Y/n] 
Disallow root login remotely? [Y/n] 
Remove test database and access to it? [Y/n] 
Reload privilege tables now? [Y/n] 
-Ahora que ya tenemos asegurada nuestra instalación de MariaDB la probamos con el usuario root y la contraseña que acabamos de colocarle. Podemos verificar las bases de datos que tiene en este momento y salimos con el comando quit



mysql -u root -p
Enter password: 
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 10
Server version: 5.5.37-MariaDB MariaDB Server
Copyright (c) 2000, 2014, Oracle, Monty Program Ab and others.
Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.
MariaDB [(none)]> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
+--------------------+
3 rows in set (0.00 sec)
MariaDB [(none)]> quit;
Bye


Verificamos PHP

-Siguiente paso, verificar si nuestro apache tiene bien configurados php y con que módulos esta ejecutando. Para esto creamos un archivo php

nano /var/www/html/test.php
<?php phpinfo(); ?>
Y comprobamos desde navegador



Finalmente instalamos phpMyAdmin

Cargamos el repositorio 

yum install epel-release
yum install phpmyadmin
Por defecto phpmyadmin solo deja acceder desde la propia ip

nano /etc/httpd/conf.d/phpMyAdmin.conf
<IfModule mod_authz_core.c>
     # Apache 2.4
     <RequireAny>
       #Require ip 127.0.0.1
       #Require ip ::1
       Require all granted
     </RequireAny>
   </IfModule>