1. Se recomienda desactivar el antivirus hasta que se instalen los componentes ya que puede obstaculizar la instalación.


2. Recomendable también desactivar el UAC


3. Le damos a next para empezar la instalación.


4. Para que se nos instale todo lo necesario no desactivamos ninguna casilla.


5. Seleccionamos el directorio donde se instalarán los archivos


6. Seleccionamos el idioma


7. Le damos a next para continuar la instalación


8. Volvemos a clicar en next


9. Comenzará el proceso de instalación


10. Una vez completada la instalación presionaremos next para abrir el programa


Instalación de WordPress en local
Antes de comenzar, tienes que realizar estos pasos que se encuentran en la pagina oficial de WordPress: https://wordpress.org/support/article/first-steps-with-wordpress/

Seguidamente, este manual se ha sacado a partir del manual de la pagina oficial de WordPress: https://wordpress.org/support/article/how-to-install-wordpress/

1. Entramos en localhost.com y le damos a phpMyAdmin


2. Una vez aquí le damos a Bases de datos


3. Ponemos el nombre que queramos a la base de datos


4. Entramos a cuentas de usuario y le damos a agregar cuenta de usuario


5. Ponemos el nombre de usuario y una contraseña, seleccionamos los privilegios globales y clicamos abajo del todo en continuar.


6. Por ultimo copiamos la carpeta de WordPress en el archivo de xampp que esta en el disco duro c.


Instalación de WordPress desde Xampp
1. Entramos en localhost WordPress para comenzar la instalación y ponemos la misma información que tenemos en el localhost.


2. Seguidamente tenemos que completar la información necesaria para instalar WordPress


3. Se habrá creado correctamente


4. Iniciamos sesión para acceder a WordPress


Documentación técnica
1. Requerimientos necesarios para instalar el gestor de contenidos.
Una opción sería crearlo en local sobre un servidor XAMPP o LAMPP y posteriormente subirlo a un hosting .
Otra opción que ha tenido mucho éxito es hacer uso de algunas empresas de hosting que ya proveen una lista de CMS a instalar (WordPress, Joomla) facilitándote el proceso. Ejemplo de estas empresas de hosting sería hostinger, 1&1 o cdmon. Por ejemplo, una de las ventajas de estas empresas es que ofrece en un solo clic, desde tu panel de control la posibilidad de instalar tus aplicaciones preferidas, para configurar y publicar tu web de forma fácil y rápida.
2. Identificación de las versiones utilizadas de los elementos involucrados: XAMPP (PHP, MySQL, Apache), WordPress, SO donde es descarga la aplicación.


Glosario
Back end y ruta de acceso
Para entrar al back end en localhost tendremos que poner la siguiente url con los servicios de Xampp abiertos, nos pedirá el usuario y la contraseña y seguidamente se nos abrirá la pagina de WordPress: localhost/wordpress/wp-admin/

Front end y ruta de acceso
Para entrar al front end en localhost tendremos que poner la siguiente url con los servicios de Xampp abiertos: http://localhost/wordpress/

Database de xampp
Para entrar a la base de datos tendremos que tener los servicios de xampp abiertos y entrar a la pestaña de phpMyAdmin que se encuentra arriba a la derecha de la pagina de localhost: http://localhost/phpmyadmin/server_databases.php

Htdocs
Es donde se guardan los archivos de tu localhost en tu maquina física, la ruta es en el explorador de archivos en el disco c: "xampp/htdocs"

PHP
PHP (Hypertext Preprocessor) es un lenguaje de código abierto muy popular especialmente adecuado para el desarrollo web y que puede ser incrustado en HTML.

phpMyAdmin
Es donde podemos administrar nuestras bases de datos, crear usuarios y instalar bases de datos, entre ellas WordPress: http://localhost/phpmyadmin/

Role
Los roles de WordPress son las capacidades o permisos que tiene cada perfil de usuario en este CMS. De esta manera, podrás crear diferentes perfiles de usuario en tu web de manera que no todos tengan las mismas capacidades.

Web Server
Un servidor web es un software que hace uso del HTTP (Hypertext Transfer Protocol) para almacenar los archivos que forman los sitios web y mostrarlos a los usuarios cuando estos lo solicitan. Por lo tanto, cualquier tipo de sitio web requiere de un servidor de este tipo.

Widgets
Los widgets son una parte de WordPress que realiza una función específica: agregar contenido y estructura adicional en la barra lateral o pie de página.