![nuestro logo facejobs](https://s21.postimg.org/r52nsgk13/banner_graphic.png)
# ¡Bienvenido a la Wiki de FaceJobs!

##[Accede a nuestra documentación](https://github.com/IngenieriaWebUCA/iw2016-facejobs/wiki/Documentaci%C3%B3n)
##[Accede a nuestro esquema E-R](https://github.com/IngenieriaWebUCA/iw2016-facejobs/wiki/E-R)
##[Accede a información sobre nuestro proyecto](https://github.com/IngenieriaWebUCA/iw2016-facejobs/wiki/Nuestro-proyecto)

***
#Instalación
Para instalar el software necesario, ejecutamos en nuestra línea de comandos la siguiente orden:
`sudo apt-get install -y git mysql-client mysql-server  openjdk-7-jre openjdk-7-jdk tomcat7 maven2`

Si nos lo pide, introducimos nuestra contraseña de Super Usuario del sistema.

Para poder instalar satisfactoriamente la aplicación web tendremos que ejecutar las siguientes órdenes:
`git clone https://github.com/IngenieriaWebUCA/iw2016-facejobs.git`

`cd iw2016-facejobs`

`sudo chmod 777 ./facejobs.sh`

`./facejobs.sh`

Al ejecutar el script (.sh) y una vez termine la configuración sobre la Base de Datos, se iniciará el script denominado “facejobs.sh” desde el cual se lanza la aplicación web en el puerto 8080.

#Scripts de configuración
##facejobs.sh
`#! /bin/bash`

`echo "Usuario MySQL:"`

`read user`

`echo -n "Contraseña de $user de MySQL: "`

`read CLAVE`

`echo -n "Creando base de datos..."`

`if mysql -u root --password="$CLAVE" < iw2016facejobs.sql; then`

  `echo "*** Base de datos creada con exito***"`

`else`

  `echo "*** Se ha producido un error creando la base de datos ***"`

`fi`

`echo "Desplegando la aplicación... "`

`mvn clean compile tomcat7:run`

#Autoría
Editado y diseñado por:
* Jose Antonio Adriano Muñoz
    * Jefe de Proyecto
    * Arquitecto software
    * Administrador de Bases de Datos
    * Administrador de Sistemas

* Gonzalo Lamas Quintero
    * Diseñador de Interfaz de Usuario
    * Pruebas
    * Evaluador

**Esperamos que os sea útil y de vuestro agrado.**