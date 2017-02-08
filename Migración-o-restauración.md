1. 	Colocarte en el carpeta raíz del servidor, clonar del git hub o introducir a través de ftp 

2. 	Crear una base de datos llamada bolsa_trabajo 

3.  Crear en la base de datos un usuario que tenga todos los permisos en bolsa_trabajo nombre de usuario: bolsa contraseña: trabajo

4.   Si es un traslado de la base de datos dominio/backup arrastrar archivo sql esperar a que se cargue y realizar el paso 5

5.   Eliminar archivos contenidos en application/controllers/backup.php y el archivo en application/model/Restaurar_model.php y el archivo contenido en application/views/restaurar_view.php

6.   Ejecutar en un navegador web dominio de la aplicación/BolsaTrabajo/migrate y después dominio de la aplicación/ BolsaTrabajo/test/llenar_base_datos_test en la cual se creara el administrador
