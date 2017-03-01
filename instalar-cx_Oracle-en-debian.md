Para poder trabajar con Oracle en python, se necesita una librería llamada cx_Oracle
Antes de instalar esa librería, se necesita instalar el cliente de oracle instantclient. Se necesita porque en realidad la librería cx_Oracle lo que hace es usar instantclient para realizar todas las operaciones.

Para conseguir instalar cx_Oracle hice muchos intentos y realmente no sé qué de todo lo que hice, fue lo que dio resultado.

Primero, instalé instantclient_11_2 (instalando dos paquetes, instantclient-basic-linux.x64-11.2.0.4.0.zip e instantclient-sqlplus-linux.x64-11.2.0.4.0.zip)

Cuando corría ´pip install cx_Oracle´, seguía sin encontrar instantclient, por eso después de buscar casos similares, encontré que había que usar instantclient_12_1, así que lo instalé también.

como todavía no funcionaba, probé con 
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