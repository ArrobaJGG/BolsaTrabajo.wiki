Colocarte en el carpeta raíz del servidor, clonar del git hub o introducir a través de ftp

Crear una base de datos llamada bolsa_trabajo

Crear en la base de datos un usuario que tenga todos los permisos en bolsa_trabajo nombre de usuario: bolsa contraseña: trabajo

1. Nos iremos a dominio/BolsaTrabajo/Instalacion y rellenaremos los campos
usuario = usuario de la base de datos con los todos los privilegios en la base de datos
contraseña  =  contraseña del usuario de la base de datos
localizacion de la base de datos = dominio en el que esta la base de datos (localhost)
![Instalador](http://farm3.staticflickr.com/2114/32626492340_b93f93aff6_b.jpg)
2. Una vez rellenado nos redirecionara a dominio/BolsaTrabajo/instalacion/backup aqui decidiremos si queremos o no realizar un backup con un archivo sql
darle a sin backup
![backup](http://farm1.staticflickr.com/775/32853813932_f88856d3e9_b.jpg)
3. Nos mandara por ultimo a esta pagina en la cual tendremos que poner nuestro nombre contraseña y el servidor smtp del correo
usuario del correo con el que quieres que se envie
contraseña
y servidor del correo
![](http://farm3.staticflickr.com/2270/32647142170_d655afcbd0_b.jpg)
*y despues poner BolsaTrabajo/test/llenar_base_datos_test*