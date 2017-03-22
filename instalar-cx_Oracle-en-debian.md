Para poder trabajar con Oracle en python, se necesita una librería llamada cx_Oracle
Antes de instalar esa librería, se necesita instalar el cliente de oracle instantclient. Se necesita porque en realidad la librería cx_Oracle lo que hace es usar instantclient para realizar todas las operaciones.

Para conseguir instalar cx_Oracle hice muchos intentos y realmente no sé qué de todo lo que hice, fue lo que dio resultado.

Al final supogo que sólo necesité esto:

    instalar instantclient_12_1: instalando dos paquetes, instantclient-basic-linux.x64-12[...].zip e instantclient-sqlplus-linux.x64-12[...].zip).
    $ORACLE_HOME apuntando a /opt/oracle/instantclient_12_1
    $LD_LIBRARY_PATH apuntando a /opt/oracle/instantclient_12_1 (mismo directorio que $ORACLE_HOME)
    pip install --user cx_Oracle

**Para establecer la variable de entorno LD_LIBRARY_PATH:**

1. crear el archivo `/etc/ld.so.conf.d/oracle.conf` conteniendo esta línea: `/opt/oracle/instantclient_12_1` (el path hacia el directorio donde está instantclient).
1. correr `sudo ldconfig -v` para que haga efecto la configuración.

## Lo que tuve que hacer
Primero, instalé instantclient_11_2 (instalando dos paquetes, instantclient-basic-linux.x64-11.2.0.4.0.zip e instantclient-sqlplus-linux.x64-11.2.0.4.0.zip).

También puse la variable de entorno $ORACLE_HOME apuntando a /opt/oracle/instantclient_12_1 (donde puse el contenido de los dos .zip que descargué de la página de oracle)

Cuando corría `pip install cx_Oracle`, seguía sin encontrar instantclient, por eso después de buscar casos similares, encontré que había que usar instantclient_12_1, así que lo instalé también.

como todavía no funcionaba, probé instalando el RPM con alien.
[http://stackoverflow.com/questions/11245985/easy-install-cx-oracle-python-package-on-windows]: 
	$ sudo alien -i ~/Downloads/sw/oracle/cx_Oracle-5.2.1-12c-py27-1.x86_64.rpm 
	dpkg --no-force-overwrite -i cx-oracle_5.2.1-2_amd64.deb
	Selecting previously unselected package cx-oracle.
	(Reading database ... 177261 files and directories currently installed.)
	Unpacking cx-oracle (from cx-oracle_5.2.1-2_amd64.deb) ...
	Setting up cx-oracle (5.2.1-2) ...
	intalación en:
		/usr/share/doc/cx_Oracle-5.2.1
		/usr/lib64/python2.7/site-packages/cx_Oracle-5.2.1-py2.7.egg-info
		/usr/lib64/python2.7/site-packages/cx_Oracle.so

Después de varios días de ocuparme en otras cosas (y de olvidar parte de lo que había hecho), lo intenté de nuevo. Esta vez agregué también la variable de entorno $LD_LIBRARY_PATH apuntando a /opt/oracle/instantclient_12_1 (mismo directorio que $ORACLE_HOME) y ejecuté 
`pip install --user cx_Oracle`
Era necesaria la opción `--user` porque estaba tratando de copiar archivos a directorios del sistema, también porque con sudo, me daba otro error y además leí que hay riesgo de seguridad corriendo pip con sudo ya que uno podría ejecutar código malicioso de setup.py con permisos de root.

Para establecer la variable de entorno LD_LIBRARY_PATH en mi sistema (Debiam 7.9 wheezy)
tenía que correr `export LD_LIBRARY_PATH=/opt/oracle/instantclient_12_1` manualmente antes de correr python porque poner la variable en /etc/environment no funcionaba (resulta que es un bug https://bugs.launchpad.net/ubuntu/+source/xorg/+bug/366728 ). Al final que para que funcionara, sólo me faltaba correr `sudo ldconfig -v`.

### Instalar en un virtualenv

Para instalarlo en un entorno virtual con virtualenv, hice lo que dice en esta página
https://perpetualprogrammers.wordpress.com/2016/04/30/installing-cx_oracle-in-a-virtualenv/
en ella se explica cómo hacerle en windows, pero en debian es básicamente lo mismo: instalarlo en el sistema (de manera global) (cosa que ya hice) y copiar los archivos instalados al virtualenv.

Para saber en dónde está instalado, en una terminal de python `import cx_Oracle` y después `cx_Oracle.__file__`.